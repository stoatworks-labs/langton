# langton

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. In Resolume on macOS it has only been
> driven through Arena's REST API: v0.1.1 loads in Arena 7.29, both plugins' controls are read
> back, and their eleven presets are listed, recalled exactly and drawn there as stills on a test
> picture, never watched moving. The other host it has met on macOS is
> [oxbow](https://github.com/stoatworks-labs/oxbow), a real FFGL host that is not Resolume. On
> Windows v0.1.0 loads and renders in Resolume Arena 7.27.1 under software rendering (see
> Status); v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 11 presets exactly; the gate passed 15 checks and failed none (2 skipped). Everything below is measured by an offline harness that drives
> the real plugin classes in a headless GL context, on this Mac's GPU at two rasters and
> again on Apple's software renderer. `lntest --literature` finds Langton's ant on an empty
> grid **settling into its highway at step 9977** and repeating a 104-step cycle that moves
> it (−2, −2) every time, Turk and Propp's LLRR and RLLR ants **mirror-symmetric at every
> one of their 697 and 533 returns home** (RL at 1 of 15), and LRRRRRLLR **filling a
> square**. `--engine` holds the plugin's walk to the harness's own, cell for cell, for
> every rule, and `--highway` reads the GPU's state texture back after every frame and
> finds it is that walk. `--reverse` runs every rule out and back to its seed **exactly**.
> `lntest --negative` re-runs eighteen checks against deliberately wrong models, and
> `tools/mutate.sh` changes one character of the shipped shaders and code; every one is
> caught. A control sweep fails if any parameter does nothing.

Langton's ant for Resolume Arena/Avenue, as two FFGL plugins: **SW Langton**, a source
in which one ant (or up to eight, and twelve-colour rules) walks an empty grid or a soup,
and **SW Langton Over**, an effect in which the ants walk your clip: its brightness is
the ground they read and repaint.

![Langton's ant after 13,000 steps: a ragged blob of black and white cells, and from its lower-left edge a straight diagonal highway running away](docs/hero.png)

<sub>The source's defaults after 21.7 seconds (12,990 steps): ten thousand steps of
chaos, then the highway. Pale cells are the ant's colour 1; the darker cells are where it
has walked recently (the trail); the red cell is the ant. Rendered by the plugin's
offline harness (`lntest`), not captured from Resolume.</sub>

<!-- downloads:start -->

## Download

**[v0.1.0](https://github.com/stoatworks-labs/langton/releases/tag/v0.1.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`langton-0.1.0-macos-universal.dmg`](https://github.com/stoatworks-labs/langton/releases/download/v0.1.0/langton-0.1.0-macos-universal.dmg) | 435 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`langton-macos-universal.zip`](https://github.com/stoatworks-labs/langton/releases/latest/download/langton-macos-universal.zip) | 383 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`langton-0.1.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/langton/releases/download/v0.1.0/langton-0.1.0-windows-x86_64-setup.exe) | 235 KB |
| x64 · .zip archive | [`langton-windows-x86_64.zip`](https://github.com/stoatworks-labs/langton/releases/latest/download/langton-windows-x86_64.zip) | 234 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/langton/releases](https://github.com/stoatworks-labs/langton/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

[![Langton: Langton's ant, as a source and an effect for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=ON92sKL4vmU)

## The one idea

**An ant on a grid of black and white cells. On a white cell it turns right, on a black
one left; it flips the colour of the cell and steps forward.** That is the whole rule
(Christopher Langton, 1986), and nothing in the plugin draws a picture of an ant's walk:
the walk is the rule, run exactly, one step at a time, and what you see falls out of it.

- For about **ten thousand steps** the ant makes what looks like noise: a growing blob
  with no order anyone has found.
- Then, at step 9977 (from an empty grid), it starts building a **highway**: the same 104
  steps over and over, each cycle carrying it two cells diagonally, for ever.
- Give the colours more letters and you get **Turk and Propp's ants**: a rule like LLRR
  says turn left on colour 0, left on 1, right on 2, right on 3, then step the colour on.
  Rules whose letters pair off into equal pairs, read round in a circle (LLRR, and
  RLLR, whose last R pairs with its first), **grow symmetrically**; LRRRRRLLR
  **fills a square**; others make convoluted highways or stay chaotic.
- **The walk runs backwards exactly.** Each step can be undone (step back, colour back,
  turn back), so with Reverse on, ten thousand steps of chaos un-happen into the empty
  grid they came from.

In **SW Langton Over** the clip is the ground. When the field is seeded, each cell takes
the clip's brightness, cut into as many levels as the rule has colours, and the ants walk
it, turning by what the picture says and repainting it as they go; the clip shows through
behind.

![The Over effect on the harness's test card: four ants have walked a night-street card, their paths drawn as pale cells and highways crossing the picture](docs/over.png)

<sub>SW Langton Over on the harness's test card (a lit skyline, a ring, a saturated blue
sign) after five seconds: four ants at 3000 rounds a second (12,000 steps). Rendered by
`lntest`.</sub>

![LRRRRRLLR after 40,000 steps: a square of pale cells with a chaotic core and a short highway inside it](docs/square.png)

<sub>Turk and Propp's LRRRRRLLR, Heat palette, after 40,000 steps: it fills a square.</sub>

## Controls

- **Ants:** Rule (*Langton (RL)*, *LLRR*, *RLLR*, *LRRRRRLLR*, *LLRRRLRLRLLR*,
  *RRLLLRLLLRRR*, *RLR*: Wikipedia's examples of many-coloured ants), Ants (1–8; more ants
  take turns, the first in the middle facing up, the rest round it).
- **Time:** Speed (0 pauses; 1 to a million rounds a second, a round being one step for
  each ant),
  Reverse (time runs backwards), Step (one round, by hand).
- **Seeding:** Pattern (*Empty*, *Soup*; the Over adds *Clip*), Density, Seed, Reseed.
- **Audio:** Audio (Resolume's FFT buffer), Audio Burst (rounds per onset, 10–100,000:
  the ants run on the beat), Audio Reverse (each onset turns time round).
- **Look:** Cell Size (16 rows to a cell per pixel at 1080p; the walk keeps its cells
  when you change it), Gap (dark space round each cell), Palette (*Phosphor*, *Heat*,
  *Ice*, *Mono*, *Spectrum*), Trail (how long a cell glows after an ant has stood on it, in
  ant steps), Show Ants; the Over adds Clip Colour (cells take the clip's colour), Backdrop
  (the clip behind the cells) and Mix.

The source is transparent where nothing is painted, so it layers over the composition
below it. Colour 0 is never drawn.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the panel) has six
presets for SW Langton and five for SW Langton Over. Neither plugin has a Preset control,
so all eleven are Arena-only. Each sets Rule, Ants, Speed, Pattern, Density, Cell Size, Gap,
Palette, Trail and Show Ants; the Over's also set Clip Colour and Backdrop, and all five
use Pattern *Clip*.

SW Langton, among the sources:

- **Highway on Cue**: the classic RL ant on an empty grid at 1,000 steps a second with a
  300-step trail, so the highway arrives about ten seconds (10,000 steps) after a reseed.
- **Square**: LRRRRRLLR at 10,000 steps a second on 377 rows, in Ice: the square for a
  big wall.
- **Eight Ants Soup**: eight LLRR ants on a 30% soup, 2,000 rounds a second on 180 rows,
  in Heat with a 10,000-step trail.
- **Braided Road**: LLRRRLRLRLLR at 4,000 steps a second on 180 rows, in Spectrum: a knot,
  then the wide braided highway.
- **Triangle**: RRLLLRLLLRRR at 2,000 steps a second on 180 rows, in Heat: the filled
  triangle that grows and moves.
- **Fine Mono**: four RLR ants, which grow chaotically, at 30,000 rounds a second on 720
  rows, in Mono with no Gap and no ant markers.

SW Langton Over, among the effects:

- **Logo Nibble**: the guide's recipe. Four RL ants at 500 rounds a second chew into the
  clip, its own colours kept (Clip Colour 1, Backdrop 0), with a 10,000-step trail.
- **Windows**: eight LLRR ants, Mono, no trail and no ant markers, the cells windows onto
  the clip (Clip Colour 1) with a wider Gap.
- **Heat Map**: LRRRRRLLR, nine levels of the clip in the Heat palette, over a 20%
  Backdrop.
- **Spectrum Levels**: two LLRRRLRLRLLR ants on 250 rows: twelve levels of the clip round
  the hue wheel.
- **Ghost**: four LLRR ants with long Ice trails (30,000 steps), half the clip's colour in
  the cells, over an 80% Backdrop.

`presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does. A preset changes the field
the way moving those controls by hand does: a new Rule carries on over the field as it is,
a new Ants count puts the ants back at their start places, a new Cell Size re-grids round
the middle (bigger cells crop the field), and Pattern reseeds only if it differs from the
one you're on, so press **Reseed** after a preset for a fresh start. Density only acts with
Pattern *Soup*.

There's nothing to install: the first time Arena or Avenue loads Langton, it writes them
into `Documents/Resolume Arena/Presets/Sources/SW Langton/` and
`Documents/Resolume Arena/Presets/Video Effects/SW Langton Over/` (Avenue's own folders in
Avenue) before Resolume reads those folders. Loaded anywhere but Resolume, it writes
nothing. No preset touches Audio (the FFT source picker), Audio Burst, Audio Reverse, Seed
(which soup) or Reverse (a live direction), and SW Langton Over's also leave Mix and Arena's
Opacity alone. Step and Reseed are buttons, so no preset presses them. Langton only replaces
a preset it wrote and you haven't changed: edit one and yours stays, delete one and it stays
gone. Delete the `SW Langton` or `SW Langton Over` folder to get them back, or set
`STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.1, and honestly early.** v0.1.0 came out on 20 October 2026. There is a
[user guide](https://stoatworks-labs.com/software/langton/guide/)
([PDF](docs/USER-GUIDE.pdf)), a [project page](https://stoatworks-labs.com/software/langton/)
and a [browser demo](https://langton-demo.stoatworks-labs.com/) (below). No OpenFX port.
v0.1.1 adds the presets above, and:

- Preview, output and thumbnails show the same ants at the same moment. Resolume draws each
  frame more than once, and in the first frames, while the plugin works out whether
  Resolume's clock counts seconds or milliseconds, every extra draw moved the reference it
  measures against. With the extra draws late in a frame it never decided and stayed on
  its own clock, where a later draw of the same moment walked further. Now an extra draw
  only redraws the field; more than eight in a row is taken for a stopped clock.
- Audio Burst and Audio Reverse fire on the beats, not on almost any rise in the music (as
  often as every 80 ms). On a draw with no time in it the onset detector dropped its floor
  to zero. Now no time passed moves nothing; only the very first frame may snap.
- SW Langton layered over other content: a trail on an empty cell fades at the rate Trail
  says, and soft cell edges have no dark rim. Resolume reads a source's colour as straight,
  and the plugin wrote it already multiplied by its alpha, so the alpha counted twice.
- SW Langton Over reads a keyed clip's soft edges at their real brightness. Resolume hands
  an effect its clip already multiplied by its alpha, and the plugin multiplied by it again.
  (Its output at Mix 1 is still opaque whatever the clip's alpha, as the guide says.)
- Both plugins give Resolume's drawing state back as they found it, when they load, every
  frame and when they're removed. Before, loading left Resolume's vertex array and array
  buffer unbound and a texture of the plugin's bound, and every frame unbound Resolume's
  program, its read framebuffer and its textures on the first two units.
- The log folder is made directly, not by a shell command: that took 4.6 ms when the
  plugin set up its graphics, and an apostrophe in your home folder's name stopped the log
  being written.

**macOS, v0.1.1 in Resolume Arena 7.29**: this is the first time either plugin has been in
Resolume on macOS, and Resolume has only driven them through its REST API. Both load, their
controls are read back, and every one of the eleven presets is listed under SW Langton or
SW Langton Over and recalls exactly the values `presets/arena.json` asks for, read back
through the API. Each was drawn there as a still on a test picture; none was watched moving,
nobody has looked at either plugin in Arena's own window, and neither has been in a show, so
the walk and the fixes above are proven by the harness, not in Resolume.

Built and measured on macOS (Apple Silicon, M4 Max). Apart from Arena's REST API, the only
host it has met on macOS is oxbow: `oxbow probe` reads the bundles as a host does (`SW
Langton` / `LA01` / source, `SW Langton Over` / `LA02` / effect) and `oxbow selftest` renders
120 frames through each.

**v0.1.0 on Windows, in Resolume Arena 7.27.1** (win-lab: a virtual machine, Mesa llvmpipe,
no GPU, no sound device), the x64 build loads, registers and renders: both plugins, every
control as declared (22 and 26 with Arena's Opacity), Arena's log clean, all of the fleet's
Arena checks that can run there passed (15 passed, 2 skipped: audio), twice: once on the
registered tree from just before the Rule-change and Audio Reverse fixes, and again on
v0.1.0's own `langton-windows-x86_64.zip`. The gate measures each control against a still
picture, and both runs gave the same verdicts: in the source all 12 it could measure changed
the picture; in the Over 15 did and Reverse was too close to call, as the ants never stand
still. The three audio controls could not be tested without a sound device. The expectation
is `plugin-bench/arena/expect/langton.json`. Software rendering says nothing about a GPU or
about speed. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 11 presets exactly; the gate passed 15 checks and failed none (2 skipped).

What is measured, on this machine, at 1280x720 and 320x180 on the GPU and at 320x180 on
Apple's software renderer:

| | |
| --- | --- |
| the literature | on a 512x512 grid, the plugin's own walk: Langton's ant's turns repeat every 104 steps from step 9977 to 12,000, 19 whole cycles, each moving it (−2, −2); 720 black cells at step 10,000 and 834 at 11,000; LLRR and RLLR mirror-symmetric at all 697 and 533 of their returns home facing up in 20,000 steps (RL: 1 of 15); LRRRRRLLR's visited cells a square, 95.6–100% filled, from 20,000 to 160,000 steps; all seven rules 20,000 steps out and back to an empty grid |
| the engine | all 7 rules × 1, 8, and 4 ants started on the edges × 3000 rounds of a soup on a 157x93 torus: identical to the harness's own walk (written separately, with direction vectors) at 36 checkpoints, every cell's colour, visit and time of visit, and every ant; 234–701 edge crossings each; 3000 rounds back and every cell and ant is where it started |
| the GPU's texture | Langton's ant to 12,000 steps through the plugin, 500 a frame: the state texture read back after every frame is the harness's walk, texel for texel |
| Reverse | every rule, a soup and four ants: 3000 rounds out by the clock, 1500 back by the clock and the rest by hand, and every cell and ant is back at the seed; out again, and it is where it was; Langton's ant 12,000 steps into the highway and back to an empty grid |
| clock | from a host clock at 499,000,000 ms (a float resolves 32 ms there) every frame's dt is within 6×10⁻¹¹ s, and the step count is floor( Speed × elapsed ) at every checkpoint; the clock law holds over 36,000 frames at 60, 23.976 and jittered rates |
| coverage | each pixel is the painted area it covers: worst 3×10⁻⁵ at 8-px cells with a gap, 1.9×10⁻⁴ at 7.42-px cells, 0 at half-pixel cells, each inside its bound from float edges |
| the look | every cell its palette colour plus the trail's glow at exp( −steps since / Trail ), and each ant its colour, to 7.5×10⁻⁶; after a switch from a twelve-colour rule to LLRR, every cell the colour the ants now read it as (its colour modulo 4) |
| Over | the seed is the clip's brightness in the rule's levels, cell for cell (Langton's 2 levels and LLRR's 4, a saturated blue counted, 0 cells wrong), not mirrored; Mix 0 returns the clip bit for bit |
| resize | a resize of the same shape keeps the walk bit-identical; 16:9 → 4:3 → 16:9 keeps the middle cell for cell and empties the margins |
| audio | the first frame after a clip trigger, loud, fires nothing; the next beat does (Audio Burst: 25 rounds an onset, exactly); with Audio Reverse an onset turns time round, and switching Audio Reverse off hands time back to Reverse; from v0.1.1 a frame with no time in it moves the analyser not at all: 10 s of music (a beat every half second under a hi-hat wash) drawn twice a frame fires the same 24 onsets on the same frames as drawn once (v0.1.0: 112) |
| repeat draws (v0.1.1) | Resolume's clock in milliseconds, 24.5 hours in, the unit vote live, every instant drawn three times (in a burst, or with the repeats late in the frame), music into Audio Burst and Step pressed: all 450 draws of each plugin are the frame one draw makes, byte for byte, with the same rounds and onsets (v0.1.0: 372–446 of 450 differed, the source walked 3,245–3,264 rounds against 2,048 and fired 28 onsets against 9, and with the repeats late the unit was never decided); every GL check passes again at three draws an instant; 240 frames of each plugin with music into Audio Burst (and Audio Reverse on, in the source) are the same bytes at one draw an instant and three (v0.1.0: 36,809 and 1,748,167 bytes differed) |
| alpha (v0.1.1) | SW Langton writes straight alpha, as Resolume reads a source: a Mono soup's 272,374 soft-edged pixels at 1280x720 are white within 6×10⁻⁸ (v0.1.0: up to 1.0 off, a dark rim), and an empty cell's trail is the trail colour at alpha exp( −age / Trail ) within 6.3×10⁻⁶ (v0.1.0: 0.58 off); in SW Langton Over a keyed clip's white at alpha 0.6 seeds the same level as an opaque 0.6 grey, and blue 0.6 at alpha 0.5 the same as an opaque 0.3 blue (v0.1.0 read both a level darker), and Mix 0 still returns the keyed clip bit for bit |
| GL state | from v0.1.1 a host with its own program, vertex array, array buffer, draw and read framebuffers and textures gets every one back, with its viewport, blend, scissor, clear colour, colour mask, pixel alignments, active unit and ten texture units, from InitGL, six frames (an allocation, a re-grid, a reseed among them) and DeInitGL, both plugins (v0.1.0's InitGL changed the vertex array, the array buffer and a texture unit, and every frame the program, the read framebuffer and units 0–1) |
| log (v0.1.1) | the first constructors take microseconds (bound 2 ms) and make no log folder; the folder is made through a path with a quote, double quotes and a `$` in it, in under a millisecond (v0.1.0's shell command took 4.6 ms and made nothing there) |
| Arena presets (v0.1.1) | the preset XML compiled into both plugins is what `presets/arena.json` says (the preset kit's `build . --check`) |
| negative controls | **18** deliberately wrong models, **all 18** detected (from v0.1.1: no repeat guard, an analyser that snaps on a frame with no time in it, the source written premultiplied, and the Over's clip multiplied by its alpha again) |
| mutants | **7** one-character changes (three GLSL, four C++), **all 7** caught |
| dead controls | **35** parameters over both plugins, all live |

Render cost (`lntest --bench`, the median frame): **SW Langton 0.28 ms at 720p, 0.36 at
1080p, 0.34 at 4K; SW Langton Over 0.17, 0.27 and 0.68 ms** — 1–4% of a 60 fps frame.
The walk itself runs on the CPU, so the cost grows with Speed and Ants: at a million rounds
a second with eight ants on 1080 rows it is **3.4–4.3 ms a frame** (20–26% of a 60 fps
frame), on this machine. v0.1.1's run of `tools/verify.sh` measured much the same: 0.20–0.36
ms for SW Langton, 0.18–0.72 for SW Langton Over, and 3.7–4.7 ms at the worst case.

What is **not** verified, and is the honest limit of this build:

- **In Resolume on macOS, only driven through Arena's REST API** (v0.1.1 loads, and its
  presets list, recall and draw as stills); nobody has watched the ants walk in Arena's own
  window, neither plugin has been in a show, and the v0.1.1 fixes are proven by the harness,
  not in Resolume. On Windows, v0.1.0 only under software rendering with no sound device
  (v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins with every control as declared and listed and recalled all 11 presets exactly; the gate passed 15 checks and failed none (2 skipped)): the FFT bins and real audio are untested in a host.
- **The grid is a torus.** Langton's highway runs off one edge and comes back on the
  other, and when it reaches its own chaos it starts new chaos. On the default 120-row
  grid that happens within a minute.
- **Reverse is exact for the walk as it stands.** A Rule change, an Ants change, a
  Cell Size change that cuts cells off, or a reseed is not undone: run back past one and
  the ants walk the new field backwards. Run back past the seed and they walk on into a
  past that never happened, by the same exact rule.
- **The Over reads the clip once**, when the field is seeded (and again on Reseed or a
  Pattern change): after that the ants repaint it, and the clip shows through only as
  Backdrop and Clip Colour.
- **The walk is on the CPU**, at most 100,000 rounds a frame: at a million rounds a second
  below 10 fps the ants run slower than Speed rather than bursting.
- The colours and palettes are chosen by eye.

## Browser demo

**<https://langton-demo.stoatworks-labs.com/>** — both plugins, their own controls and
defaults. The sample and composite passes are the plugin's own GLSL, spliced unedited
into `demo/shaders.js` (`demo/tools/check_shaders.py`, run by `tools/verify.sh`, fails on
a changed character). The walk is the plugin's CPU half, so the page runs a JavaScript
port of it — the rules, the step and its inverse, the torus, the soup, the re-grid, the
hash, the step clock and the conversions — and `demo/tools/crosscheck/` holds that port
to the plugin's own `Ant.cpp` and `Controls.cpp`, every cell and every ant over every
rule, out and back (verify.sh runs it too). The frame logic around the walk is a port
that was compared with the plugin once, frame for frame through `lntest`, and is
otherwise **only a reader's to check**. There is no audio in a browser, so Audio, Audio
Burst and Audio Reverse are absent; Step and Reseed are toggles the page releases; Ants
and Seed are dropdowns (1–8, 0–99). The Over runs on the page's generated clips. The page's
canvas is premultiplied, so from v0.1.1 it asks the plugin's composite for premultiplied
colour where the plugin's source writes straight alpha for Resolume; it draws each frame
once, so v0.1.1's repeat guard never arises there; and the presets are Resolume's menu, not
a control, so the page doesn't have them. It is a demo, not the plugin, and the page says
what it does not reproduce.

## Build

C++17 + GLSL 4.10, CMake, FFGL 2.1 (SDK vendored as a submodule). macOS builds are
universal (arm64 + x86_64); Windows needs GLEW via vcpkg.

    git clone --recursive https://github.com/stoatworks-labs/langton
    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build
    cmake --install build          # both bundles into Resolume's Extra Effects

## Building and testing

The offline harness renders the real plugin classes headlessly:

    ./build/lntest --out /tmp/ant.png --frames 1300   the source, into its highway
    ./build/lntest --over --out /tmp/over.png         the effect, on a night-street card
    ./build/lntest --literature   the published behaviour, of the plugin's walk (no GL)
    ./build/lntest --engine       the walk against the harness's own, every rule (no GL)
    ./build/lntest --highway      the GPU's texture is the walk, every frame
    ./build/lntest --reverse      every rule out and back to its seed, exactly
    ./build/lntest --clock        Resolume's 499 million ms clock, in double
    ./build/lntest --coverage     each pixel is the painted area it covers
    ./build/lntest --look         the palette, the trail and the ants, cell by cell
    ./build/lntest --over-check   the clip's levels, not mirrored; Mix 0
    ./build/lntest --prime        no audio event on the trigger frame
    ./build/lntest --resize       the walk survives a resize
    ./build/lntest --state        a host's own GL state handed back by InitGL, six frames and DeInitGL
    ./build/lntest --repeats      three draws an instant, Resolume's ms through the unit vote: one draw's frames
    ./build/lntest --alpha        the source writes straight alpha; the Over reads a keyed clip as it is
    ./build/lntest --diag         constructors in microseconds; the log through a quoted path (no GL; run it first)
    ./build/lntest --follower     the audio analyser holds still when no time has passed (no GL)
    ./build/lntest --clock-law --cues --names   (no GL)
    ./build/lntest --negative     every check above, against a wrong model (18)
    ./build/lntest --offline      the no-GL subset and its five negative controls (what CI runs)
    ./build/lntest --repeat 3 ... any check or render with every instant drawn three times, as Resolume does
    ./build/lntest --music ...    beats and a hi-hat wash into the Audio buffer (--pipe, --film, --out)
    tools/mutate.sh               one character changed, a check must fail
    python3 tools/sweep.py        no control is silently dead
    ./build/lntest --bench        720p through 4K, both plugins
    tools/verify.sh               all of it, the software renderer too, in about a minute and a half

CI runs only `--offline` and the shaders through glslc. `--offline` now takes in `--diag`
and `--follower`, which need no GL, but none of v0.1.1's GL checks (`--repeats`, `--alpha`,
the rewritten `--state`, every check again at `--repeat 3`) or verify.sh's Repeats and Arena
presets steps runs there: they need a GL context, or the preset kit, and run in
`tools/verify.sh` on this Mac.

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under `presets/arena/`, which
is committed and compiled into both plugins, and `tools/verify.sh` checks it is current.

Filming uses the fleet's frame format and cue sheets:

    ./build/lntest --pipe --frames 1800 --size 1280x720 --script cues.txt \
      | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - ant.mp4
    ffmpeg -i clip.mov -vf fps=60 -f rawvideo -pix_fmt rgba -s 1280x720 - \
      | ./build/lntest --over --pipe --size 1280x720 \
      | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - over.mp4

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT.

Langton's ant is Christopher Langton's (1986); the many-coloured ants are Greg Turk's and
Jim Propp's. Implemented from the rule's definition; nothing is copied from anyone's
source.
