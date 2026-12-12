# vid-pipeline

Video-making pipeline — inventory first, build second.

Audit date: 2026-12-12. Read-only audit of everything installed for video
making on this machine (Android / Termux environment), before designing
the pipeline. No pipeline code exists yet — this repo starts as the
inventory + decision log.

## Status

- [x] Inventory of all video skills, code, and projects
- [x] Pick the pipeline spine: **Odysseus** (see Decision log below)
- [x] Draft stage map: [`PIPELINE.md`](PIPELINE.md)
- [ ] Build the pipeline

## Machine ground truth

Works:

- ffmpeg 9.1, Node 26, Python 3.14
- Pillow, numpy, scipy, faster-whisper, edge-tts
- Odysseus `doctor.mjs` passes for the no-browser `kit.js` renderer
  (`@napi-rs/canvas`): MP4 works for 2D `kit.js` films, not for WebGL
  `film.mjs` pages
- Chromium **is** installed (correction, 2026-12-12): `chromium-beta` from
  the x11/tur Termux repos. The binary is `headless_shell` at
  `$PREFIX/opt/chromium-beta/headless_shell` — it is just not named
  `chromium`/`chrome` in PATH, so `which chromium` finds nothing. Version
  prints `Chromium 160.0.8195.7`. Proven by motion-film's render
  (1920×1080, exit 0) via `MF_CHROMIUM` → `executablePath`, and by the
  HyperFrames render test below.
- HyperFrames CLI 0.10.37 installed globally (`npm install -g
  hyperframes@0.10.37`, 74 packages). On Termux its `/usr/bin/env` shebang
  was patched to `$PREFIX/bin/node`, after which plain
  `hyperframes --version` prints `0.10.37`. Point it at the browser above
  with `HYPERFRAMES_BROWSER_PATH=$PREFIX/opt/chromium-beta/headless_shell`
  (its own env → `executablePath` mechanism, same pattern as motion-film's
  `MF_CHROMIUM` patch). `hyperframes doctor --json` then reports Chrome
  `"ok": true`, detail `env: …/opt/chromium-beta/headless_shell`.
- HyperFrames smallest render test passed (2026-12-12, blank example,
  draft, 15 fps, `--end 1`, 1 worker): `Browser: env`, `Render complete`,
  `9.8 KB · 1.0s video · rendered in 10.4s`, `screenshot capture · software
  gpu`; ffprobe confirms 1920×1080, 15 frames, 1.000000 s.

Not available / not running at audit time:

- `pulupulu`, `earshot`, `yt-dlp` binaries in PATH
- Concat client script + token (missing)
- Sound Studio TTS server on port 3900 (not responding; start script exists)
- `real-sfx` library paths (config empty)

## Skills installed

Skills live in `~/.antigem/skills/` (some are symlinks to
`~/.agents/skills/`, `~/.claude/skills/`, or `~/Developer/`).

### End-to-end directors (idea → finished film)

| Skill | Size / files | What it does |
|---|---|---|
| odysseus | 31 MB, 487 files, ~100 `.mjs` scripts, 5,021 styles in `styles.json` | Full production road: idea → research → script → board → make → sound → edit → package → publish → measure. Stage agents via `agents.mjs`, brain in `~/.odysseus/`. |
| cinecode | 30 MB, 197 files, ~40 Python scripts | Code-only short film / ad / music video. Quick mode (one HTML file, ≤3 min) or Film mode (6 gated steps, three.js). Mastered MP4 (−14 LUFS). |
| motion-film | 79 MB, 1,126 files, `engine/`, ~50 scripts | Voice-led 30 s–4 min film/explainer, 16:9 + 9:16, headless Chromium `seek(t)`. |
| make-the-film | 16 KB, docs only | Working method for open one-line briefs. No code of its own. |
| toonshorts | 73 MB, 4,060 files, 17 style kits, 200-idea bank | Vertical 1080×1920 animated Shorts/Reels in code: topic → script → film → sound → posting pack. |
| brag | 17 MB, 290 files | Project website/app → short HyperFrames launch video. |
| pulupulu-motion | 4.8 MB, 271 files | HTML + GSAP rendered frame-by-frame in headless Chrome via its own CLI (missing here). Includes stick-figure performance route. |

### Editing existing footage

| Skill | What it does |
|---|---|
| video-use | Conversational edit from transcript (Sarvam verbatim): confirm plan → cut / grade / subtitles / overlays. Code in `~/Developer/video-use`. |
| video-edit | Talking-head word-accurate cuts + GSAP cards locked to spoken words; also long video → Reels/Shorts. |
| herk-edit-kit | Separate kit in `~/workspace/`, 15 sub-skills (`edit-video`, `cut-silences`, `cut-mistakes`, `make-a-video`, …). Overlaps video-edit / video-use — pick one. |
| aseem-edit + concat | `aseem-edit` = editing brain (genre map from 49 example reels). `concat` = hands (Concat fork app API, port 7420). Client + token missing at audit time. |

### HTML → video engines

| Skill | What it does |
|---|---|
| hyperframes | Paused-timeline HTML rendered frame-exact to video. CLI 0.10.37 installed globally; set `HYPERFRAMES_BROWSER_PATH` to the `headless_shell` binary above (see Machine ground truth). |
| hyperframes-cli | `init / check / snapshot / render / timeline` commands and recovery. |
| hyperframes-registry | ~450 ready blocks/components (transitions, captions, charts, grain). Search offline, install needs network. |
| media-use | Get/make media (footage, voice, music, LUTs/grades) — HeyGen or free local tools. |
| figma | Figma assets/tokens/components/storyboards → HyperFrames. Needs a Figma token. |

### Sound

| Skill | What it does |
|---|---|
| earshot | Make/listen to sounds in code (922 designs: foley, UI, ambience). CLI missing here. |
| real-sfx | Real-recording SFX mixer: look → find moments → cues → mix → critique. Library config empty at audit time. |
| real-sound | Premium licensed soundtrack process (Freesound/Mixkit sourcing, licence audit, deterministic mixer, measured QA). |
| openverse-sfx | Free CC0 sound search (Openverse/Freesound API, no key). |
| sound-studio | Own code in `~/projects/sound-studio`: local TTS server, port 3900, eSpeak offline + Sarvam voice profile. Default voice house. |

### Specialists and utilities

| Skill | What it does |
|---|---|
| effects | 56 face-tracked talking-head effects. Python engine needs an Android fallback (Pillow + ffmpeg). |
| watch | Analyse a reference video: scene frames, pacing metrics, 0–10 s hook microscope, `report.md`. |
| reanimate | Clone an animation frame-by-frame. First run downloads browser tooling (~250 MB). |
| codixel | Pixel-art sprites/characters from a reference image, rigged and animated (`core/pixel.js`). |
| credit-handoff | Git milestone handoffs: `HANDOFF.md` + `LEDGER.md` after every milestone. |
| i-have-adhd | Output shaping for an ADHD reader: next action first, numbered steps, state restated, time estimates. |

## Code and projects already on disk

- `~/projects/flute-dry-river`, `potter-caught-moon`, `straw-refraction` —
  Odysseus `kit.js + film.html + makevoice.mjs` pattern, finished MP4s,
  English (+ Telugu caption) experiments.
- `~/projects/ink-dragon` — pure-Python Pillow renderer → MP4 + score.
- `~/projects/mpt-colab` — MoneyPrinterTurbo-style stock-footage assembly.
- `~/projects/sound-studio` — TTS server (above).
- `~/films/my-first-film` — motion-film / cinecode style project.
- `~/projects/video-editor` — skeleton only (`AGENTS.md`, `SETUP.md`).

## Key finding

There is no shortage of tools — there are 4–5 competing tools per stage:
directing (odysseus / cinecode / motion-film), rendering
(hyperframes / pulupulu / motion-film / kit.js), sound
(earshot / real-sfx / real-sound / openverse), editing footage
(video-use / video-edit / herk / concat), and voice (every skill ships
its own TTS).

Building the pipeline is mostly choosing one spine and demoting the
rest to plug-ins.

## Decision log

### 2026-12-12 — Spine: Odysseus (option 1)

- **Pattern picker: aseem-edit** — picks the editing pattern/genre for a
  reel from the prompt or script.
- **Director: Odysseus** — runs the whole road (idea → … → publish →
  measure) as the spine; stage agents, brain, and gates come from here.
- **Renderers (plug-ins, chosen per job):**
  - **HyperFrames** — HTML timeline renders (now proven here, see above).
  - **motion-film** — voice-led films via `MF_CHROMIUM` → `executablePath`.
  - **video-edit** — talking-head / footage edits locked to spoken words.
- Chromium correction recorded above: `chromium-beta` `headless_shell` was
  installed all along, just not named `chromium`/`chrome` in PATH.

Rejected for now: lean custom pipeline (option 2) and HyperFrames-as-spine
(option 3). HyperFrames stays a renderer plug-in under the Odysseus spine,
not the director.

## Next steps

1. ~~Design stages around the Odysseus spine~~ — done: [`PIPELINE.md`](PIPELINE.md).
2. Build stage by stage (B1–B5 in `PIPELINE.md`), each ending in something visible.
