# langton

Langton's ant for Resolume Arena/Avenue, as two FFGL plugins from one core:
`SW Langton` (`LA01`, source: ants on an empty grid or a soup) and `SW Langton
Over` (`LA02`, effect: the clip's brightness is the ground the ants walk).
C++/GLSL, CMake MODULE → two universal `.bundle`s (macOS) + Windows `.dll`s. MIT.
Bundle ids `com.stoatworks.ffgl.langton` and `com.stoatworks.ffgl.langton.over`.

Read `AGENTS.md` before touching the walk (`Ant.h/.cpp`), the state texture's
layout, the upload, the composite or the parameter tables.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build`
- Install to Resolume: `cmake --install build` (never from `~/Projects`)
- Render the source: `./build/lntest --out /tmp/ant.png --frames 1300` (the highway)
- Render the Over effect on the harness's card: `./build/lntest --over --out /tmp/o.png`
- A frame of a real clip through it: `ffmpeg -i clip.mov -frames:v 1 -s 1280x720 -f rawvideo -pix_fmt rgba /tmp/c.rgba && ./build/lntest --over --clip /tmp/c.rgba --out /tmp/o.png`
- List parameters: `./build/lntest --list` (`--over` for the effect's)
- Set anything by name: `./build/lntest --set "Rule=3" --set "Speed=0.6"` (options by element index)
- The source as video: `./build/lntest --pipe --frames 1800 --size 1280x720 --script cues.txt | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - out.mp4`
- A clip through the effect: `ffmpeg -i in.mov -vf fps=60 -f rawvideo -pix_fmt rgba -s WxH - | ./build/lntest --over --pipe --size WxH | ffmpeg …`
  (Resolume's demo clips are 30 fps; the harness clocks every frame at 1/60 s, so
  resample with `fps=60` or the ants walk at half speed against the picture.)
  A cue line is `frame  Parameter Name  value` (`#` starts a comment), in the same
  units as `--set`. Held before the first key and after the last; a standard
  control is linear between keys, and an option, boolean, event or integer
  STEPS (holds each key until the next key's frame), so a press is three keys
  (0, 1, 0). Frame *n* is clocked at n / `--fps` (60). An unknown name exits 2
  before any frame; a partial frame at EOF ends the stream with exit 0; a reader
  that hangs up ends `--pipe`/`--film` with exit 1 (SIGPIPE is ignored), never a
  silent 141. The source's `--pipe` with no `--frames` runs until the reader
  hangs up. The source's frames are written over black: it writes straight
  alpha (transparent where nothing is painted), and the harness premultiplies
  it (`Rig::Composited()`) for `--pipe`, `--film` and `--out`.
- Any mode or check with every instant drawn N times at one SetTime, as Resolume
  does: `--repeat N`. Beats and a hi-hat wash into the Audio buffer: `--music`
  (with `--pipe`, `--film` or `--out`; `--beat` is the plain half-second pulse).
- A draft of the fleet gate's expectation from what the plugins declare:
  `./build/lntest --expect` (a draft only: its `note` fields are not the gate's).

## Verify
- Everything: `tools/verify.sh` (~1.5 min: reserved words, no unbounded trig in the
  GLSL, glslc, fresh universal build, both bundles through
  lipo/plist/codesign/oxbow probe+selftest, every check at 1280x720 and 320x180,
  the same checks on Apple's software renderer at 320x180, the Repeats step
  (`--repeats`, every GL check again at `--repeat 3`, a 240-frame `--film` of
  each plugin with `--music` byte for byte at one and three draws an instant),
  the offline set, the `--pipe` contract, the negative controls, the mutants,
  the sweep, the Arena presets, the bench)
- **The literature**: `--literature` (no GL: the plugin's walk against Langton's
  highway, Turk and Propp's symmetry and square, and reversibility), `--engine` (no
  GL: the walk against the harness's own, cell for cell).
- **Through the plugin**: `--highway` (the GPU's texture is the walk, every frame),
  `--reverse` (every rule out and back exactly), `--clock` (Resolume's 499 million
  ms), `--coverage` (the box filter), `--look` (palette, trail, ants), `--over-check`,
  `--prime`, `--resize`, `--state`; no GL: `--clock-law`, `--cues`, `--names`.
  `--state` (rewritten for v0.1.1) runs a host with its own bindings (program,
  vertex array, array buffer, draw and read framebuffers, textures) through
  InitGL, six frames (allocate, re-grid, reseed) and DeInitGL and requires every
  item back.
- **Resolume's habits (v0.1.1)**: `--repeats` (three draws an instant, in a burst
  and late in the frame, Resolume's ms from 24.5 h through the live unit vote,
  music into Audio Burst, Step pressed: every draw = the one-draw frame, byte for
  byte, both plugins; its own 160x90, GPU only), `--alpha` (the source writes
  straight alpha; the Over reads a keyed clip as it arrives; GPU and software);
  no GL: `--follower` (the analyser moves nothing at dt 0; music drawn twice
  fires the same onsets), `--diag` (the first constructors in microseconds, no
  log folder; the folder made through a path with a quote; **must see the
  process's first constructor**, so it runs first in `--offline`, or alone).
- One raster only: add `--size WxH`. The software renderer:
  `LNTEST_RENDERER=software ./build/lntest --highway --size 320x180`.
- **The checks can fail**: `--negative` (18 wrong models; v0.1.1's four are no
  repeat guard, the analyser snapping on dt 0, the source premultiplied, the
  Over's clip times alpha twice; `--offline` runs the five that need no GL),
  `tools/mutate.sh` (one character of GLSL, Ant.cpp, Langton.cpp and Clock.h).
- What CI runs: `--offline` (which now includes `--diag` and `--follower`) and
  `tools/glslc.sh`. None of v0.1.1's GL checks (`--repeats`, `--alpha`, the
  rewritten `--state`, the `--repeat 3` runs) or the Repeats and Arena presets
  steps runs in CI; only verify.sh runs them.
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with
  `ARENA_PRESETS_KIT`; skipped loudly without the backend checkout).
- No dead controls: `python3 tools/sweep.py` (35 parameters over both plugins).
- Cost: `--bench` (720p/1080p/4K, both plugins, and 1080 rows × 8 ants × 1e6/s).

## Notes
- **The walk is on the CPU, exact** (`ant::World`): no GL, so `--offline` checks
  it in CI. Each frame the rows it touched go up into an RG32UI texture: R the
  colour | 0x100 once visited, G the activity clock at the last visit. The
  composite only draws.
- **Headings are clockwise on screen from up**, and rows count UP (GL's order):
  R turns up → right. The harness's own walk uses direction vectors, not the
  heading table, so the two are separate readings of the rule.
- **The step is a bijection**: backward() moves back, steps the colour back and
  undoes that colour's turn; reversed rounds take the ants in reverse order.
- **The grid follows Cell Size and the raster's ASPECT, not its size.** A
  re-grid keeps the overlap, centred, with offsets TRUNCATED toward zero (not
  floored), so 16:9 → 4:3 → 16:9 puts every cell back. Ants keep their place
  relative to the middle and wrap.
- **A Rule change keeps the field** (colours read modulo the new length, by the
  walk AND the composite: a cell left over from a longer rule draws as the colour
  the ants take it for; before 2026-10-20 it drew as an empty palette slot,
  opaque black, and `--look` now checks it); an Ants
  change puts the ants back at their start places on the same field; a Seed
  change or a Pattern change reseeds; Density acts from the next reseed.
- **Probabilities are integer thresholds** (`ThresholdU32`): a PCG hash below
  p × 2³² fires, never a float compare.
- **Host indices are not ParamIds.** Each plugin declares its own dense list
  (`HostOrder()`), About block LAST in both (radar's shape).
- Every host parameter is 0..1 except Ants and Seed (real integers).
  An option reads back 0..1 whatever its count: map by element index.
- No sin/cos/atan in the GLSL (verify.sh greps): the hue wheel is clamped
  triangles. Randomness is PCG integer hashing, never `fract(sin(...))`.
- GLSL reserved words must not be identifiers (including `packed`, `smooth`,
  `sample`); verify.sh greps for the 4.10 list. No `M_PI`, no `far`/`near`.
- `langton_core` is an OBJECT library: the registrations are file-scope
  constructors nothing references.
- **Repeat draws (v0.1.1):** Resolume draws every instant 2+ times at one
  SetTime. `IsRepeatDraw()` runs before the clock: a host step under
  `kRepeatSeconds` (0.0005; host units until the unit is voted) is a repeat, for
  up to `kMaxRepeats` (8) in a row (more is a stopped clock), and a repeat only
  composites: no clock, **no unit vote** (a clock-unit vote must not move its
  wall-clock reference on a repeat draw: with repeats late in the frame it never
  decided), no analyser, no buttons, no walk. `SetWallClockForTest` paces the
  vote's wall clock for `--repeats`; `SetRepeatGuardForTest` is its negative
  control.
- **An audio follower must not snap when no time has passed** (v0.1.1):
  `coefficient()` in `Audio.cpp` is 0 at dt 0, 1 only on the first frame since
  construction or `Reset()`. The old rule dropped the flux floor to zero on every
  repeat and Audio Burst/Audio Reverse fired on almost any rise.
  `SetSnapOnZeroDtForTest` is the old rule.
- **Alpha (v0.1.1):** Resolume reads a SOURCE's output as straight alpha (the
  composite's `StraightAlpha`, set only by the plugin, divides the coverage back
  out) and hands an EFFECT premultiplied input (the sample pass takes the
  brightest channel as it is, never `* t.a` again: `AlphaTwiceForTest`). The
  Over writes premultiplied. **A check comparing the source's output must go
  through `Rig::Composited()`**, which premultiplies it; `--alpha` alone reads
  `Output()` raw.
- **`ScopedGLState` (`GLState.h`)** wraps InitGL, ProcessOpenGL and DeInitGL:
  viewport, clear colour, blend, depth/cull/scissor, program point size, VAO,
  array buffer, colour mask, program, draw and read framebuffers and the 2-D
  texture on units 0-7 saved and put back (the host's, not 0), unit 0 active
  while drawing. `--state` dirties the host's bindings first.
- Public at https://github.com/stoatworks-labs/langton, released v0.1.0
  (2026-10-20); v0.1.1 next (the Arena presets and the host fixes).

## Arena presets
- Six for SW Langton (`presets/arena/Sources/SW Langton/`): Highway on Cue,
  Square, Eight Ants Soup, Braided Road, Triangle, Fine Mono. Five for SW Langton
  Over (`presets/arena/Video Effects/SW Langton Over/`): Logo Nibble, Windows,
  Heat Map, Spectrum Levels, Ghost. All Arena-only (no Preset control). One
  ledger, `LA01` (`arena_presets_embed(langton_core … LA01)`).
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit
  both: the build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`.
- `keep`, both: Audio, Audio Burst, Audio Reverse, Seed, Reverse; the Over also
  Mix and Opacity. Step, Reseed and the About block are never carried.
- A preset is control changes: Rule carries the field on, Ants re-places the
  ants, Cell Size re-grids, Pattern reseeds only if it differs. Users press
  Reseed after one; the guide says so.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes: keep preset
  names stable once shipped.

## Browser demo
- `demo/` is the page at https://langton-demo.stoatworks-labs.com (Cloudflare
  Worker `langton-demo`, a ROUTE on a proxied AAAA 100:: record -- the zone's
  custom domains are full; deleting the record takes the page dark with a green
  deploy). `deploy.yml` redeploys it on a push to main; by hand:
  `cf-run npx wrangler deploy`.
- `demo/shaders.js` is GENERATED: after changing `source/Shaders.cpp` run
  `python3 demo/tools/check_shaders.py --write`; verify.sh fails on drift, on a
  new piece the check does not list, and on a change to how pieces are joined.
- The walk in `demo/plugin.js` (between the PORT markers: Ant.cpp, Hash.h,
  Clock.h, Controls.cpp) is held to the plugin's C++ by
  `demo/tools/crosscheck/crosscheck.sh` (verify.sh runs it; needs node): change
  `Ant.cpp` and the port with it. The frame logic below the markers (Langton.cpp's
  ProcessOpenGL, seed, upload, composite) only a reader checks.
- `demo/vendor/` is the shared kit: never edit it, re-vendor with
  `stoatworks-backend/resolume-demo/sync.sh`.

## Not done yet
- **In Resolume on macOS, only driven through REST**: v0.1.1 loaded in Arena 7.29
  (the first time either plugin was in Resolume on a Mac), both harvested, all
  eleven presets listed and recalled exactly (`arena_presets.py check`) and drawn
  as stills (`shots`), never watched moving or looked at in Arena's UI; otherwise
  oxbow selftest only. On Windows, v0.1.0 is gated in Arena 7.27.1 on win-lab
  (software rendering, no sound): expectation
  `~/Projects/resolume/plugin-bench/arena/expect/langton.json`.
  v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 11 presets exactly; the gate passed 15 checks and failed none (2 skipped). No OpenFX port, no Preset control (the
  eleven presets are Arena-only).
- **The demo's frame logic is v0.1.0's**: the repeat guard, the analyser's dt-0
  rule and the presets are not on the page (it draws once and has no audio);
  `StraightAlpha` is sent as 0 because its canvas is premultiplied.
- Released v0.1.0 (2026-10-20). `StoatworksAbout.h`, `ATTRIBUTIONS.md`,
  `.github/FUNDING.yml` and `.github/ISSUE_TEMPLATE/` are GENERATED by the
  backend's sync scripts: never edit them here. `docs/USER-GUIDE.md` is the only
  copy of the guide anyone edits; its PDF and the site page come from the
  website's `scripts/build_guides.py langton` (always name the slug).
- Windows builds set `-DVCPKG_APPLOCAL_DEPS=OFF`: the two plugins' applocal copy
  steps collide under `--parallel` (see release.yml).

## Diagnostics

`source/Diag.{h,cpp}` is a log file only, with no crash handler (this runs
inside Resolume). It records which shader failed to compile and the GL
vendor/renderer. InitGL opens it (`diag::init`); the folder is made by mkdir(2),
a level at a time, never a shell (v0.1.0's `std::system( "mkdir -p" )` took
4.6 ms and broke on a quote in the path). The constructors don't open it, but
inside Arena/Avenue the first constructor's preset installer can (`presetLog`
calls `diag::init`), so don't write that the constructor touches no disk.
`LANGTON_LOG_DIR` overrides the folder (`--diag` uses it).

    ~/Library/Logs/langton/langton.YYYY-MM-DD.log
