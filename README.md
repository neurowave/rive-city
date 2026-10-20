# Rive City

https://github.com/user-attachments/assets/d917a871-55de-4503-94e3-45cd3c843229

A drivable, procedurally generated city built entirely with the [Rive CLI](https://rive.app/docs/cli/overview):
a 3D world rendered with Rive's GPU canvas and WGSL shaders, a hovercar cockpit whose screens and HUD are
live Rive artboards (state machines, data binding, layouts), and a skyline of animated, clickable billboards
that are also live Rive artboards.

The whole project is plain source files: RML markup for the artboards (`scene.rml`), AnimaScript for the
simulation and renderer, and WGSL for the shaders. The UI lives in `scene.rml` itself, so you can edit it by
hand, or push it to the Rive Editor, let designers work on it there, and pull their changes back. Python tools
in `tools/` build the binary assets: the city, the car and the textures.

## Run it

1. Install the Rive CLI:

   ```bash
   curl -fsSL https://releases.rive.app/cli/install.sh | sh
   ```

2. From this folder:

   ```bash
   rive . --aot
   ```

   This builds `build/rive-city.riv` and opens the preview window. `--aot` compiles the scripts ahead of
   time (much faster at runtime). The first build takes a little while; later ones are cached.

The mesh packs (`city.bin`, `props.bin`) and textures (`tex.bin`, `win.bin`) are checked in, so no Python is
needed to run it. Tested with Rive CLI 1.5.1, 1.6.0 and the 1.7 previews.

### Troubleshooting

- **`script tier: interp, no wamrc`** in the log means the ahead-of-time compiler wasn't found, so scripts
  run in the interpreter. Everything still works, just at a lower frame rate. Point `RIVE_WAMRC` at a
  `wamrc` binary to enable it.
- **`script heap grew … MB over 120 frames`** appears once while the city loads (the mesh packs are
  decompressed into memory). It's a one-off allocation, not a leak, and the warning can be ignored.

## Controls

| Input | Action |
|---|---|
| Enter / Space / click | start (title screen) |
| W A S D / arrows | drive (takes over from autopilot) |
| P | autopilot |
| F | sky lane |
| M | drive mode |
| C | camera: cockpit / chase |
| O | showroom camera |
| H | hide / show the HUD |
| N | day / night |
| T | next track |
| E | stop at the playable billboard ahead, and play it |
| Esc | leave the billboard |
| R | back to the title |
| drag | look around |
| click | interact with screens and billboards |

The quality switch (top left) trades resolution and effects for speed: HIGH, MED, LOW.

## Edit it in the Rive Editor

The project is laid out the way `rive pull` writes it (`scene.rml`, with every script, shader and asset as a
file next to it), so it round-trips cleanly between the CLI and the Rive Editor:

```bash
rive login
rive push            # first push: creates a file in your Rive account and records the link in rive.yaml
```

Designers open that file in the Rive Editor and change layouts, colors, text, animations and state machines.
Bring their work back with:

```bash
rive pull            # writes the Editor's version over scene.rml and the asset files
git diff             # review what changed
```

Keep the project in Git: a pull overwrites the local files with the Editor's version, and a push replaces the
Editor's content with yours, so commit before either one. Edits made on both sides at once are not merged.

Some code is tied to the artboards by name:

- `world.as` gets the cockpit screens, the HUD and the billboards through the script inputs on the `World`
  layout (`clusterUI`, `hudUI`, `bbRocket` and so on), and reads and writes the `Drive` view model by property
  name. The `dec_*.as` converters read their cue numbers from `Drive` too. Keep those names.
- The screens and billboards are drawn onto fixed 3D surfaces, so keep each artboard's aspect ratio.
- The HUD declutter uses the sizes of the HUD's tracker blocks and markers (`TRK_*` and `MK_*` in `world.as`).
  If a designer resizes them, update those numbers.

## How it's built

| Piece | Where |
|---|---|
| Artboards (title, cockpit screens, HUD, billboards), view models, state machines | `scene.rml` |
| Animated Rive logo, playable billboard | `logo.rml`, `silly.rml` |
| Simulation, camera, picking, renderer | `world.as` |
| Decrypt effect on the UI text (one data converter per screen) | `dec_*.as` |
| Mesh pack loader and decompressor | `pack.as`, `inflate.as` |
| Shaders | `lit.wgsl` (HDR forward pass: city, car, billboards, traffic, steam, rooms behind windows), `taa.wgsl`, `bright.wgsl`, `blur.wgsl`, `shafts.wgsl`, `final.wgsl` |
| City (street grid, towers, billboards, traffic routes) | `tools/make_city.py` -> `data/city.bin`, `cityinfo.as` |
| Hovercar exterior + cockpit (SDF modelled) | `tools/make_props.py`, `make_car.py`, `sdf.py` -> `data/props.bin`, `cabin.as` |
| Compressed mesh packs | `tools/zpack.py` -> `city.bin`, `props.bin` (decoded in-engine by `inflate.as`) |
| Facade and roof textures | `tools/make_tex.py` (from `art/src`) -> `tex.bin`, `texinfo.as` |
| Window maps for the facades | `tools/make_winmap.py` -> `win.bin` |
| Billboard images, fonts | `can.png`, `face.jpeg`, `jelly.png`, `koi.png`, `ship.jpeg`, `Inter.ttf`, `Mono.ttf`, `Orbitron.ttf` |

### Rebuilding the assets

Only needed if you change the city, the car or the textures. Python 3.9 or newer (the pinned versions in
`requirements.txt` reproduce the shipped assets byte for byte):

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python tools/make_tex.py                       # tex.bin, texinfo.as
.venv/bin/python tools/make_winmap.py                    # win.bin
.venv/bin/python tools/make_city.py                      # data/city.bin, cityinfo.as
.venv/bin/python tools/make_props.py                     # data/props.bin, cabin.as
.venv/bin/python tools/zpack.py data/city.bin city.bin
.venv/bin/python tools/zpack.py data/props.bin props.bin
rive . --aot
```

The raw packs in `data/` are not part of the project (`rive.yaml` excludes the folder); the project loads the
compressed `city.bin` and `props.bin`. The same files work for the live preview and for `rive . --publish=web`,
and the full Inter and Orbitron fonts are used for both.

## Credits

- **Silly Scroll** (the playable billboard) by [Lala](https://rive.app/@Lala/), from the Rive Marketplace:
  <https://rive.app/marketplace/23391-43763-silly-scroll/>. Licensed
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Used unchanged as a billboard (`silly.rml`).
- **Fonts**, all under the [SIL Open Font License 1.1](https://openfontlicense.org) (license texts in
  `licenses/`):
  [Inter](https://github.com/rsms/inter) by The Inter Project Authors (`Inter.ttf`),
  [Orbitron](https://github.com/theleagueof/orbitron) by The Orbitron Project Authors (`Orbitron.ttf`),
  [Iosevka](https://github.com/be5invis/Iosevka) by Renzhi Li (`Mono.ttf`, shipped as a glyph subset).
- **Billboard photos and facade textures** (`can.png`, `face.jpeg`, `jelly.png`, `koi.png`, `ship.jpeg`,
  `art/`) are AI-generated for this project.
- All brands on the billboards are fictitious.

## License

The code and tools are released under the [MIT License](LICENSE). Third-party content keeps its own
license as listed under Credits (Silly Scroll: CC BY 4.0; fonts: SIL OFL 1.1). The Rive name and logo are
trademarks of Rive Inc.
