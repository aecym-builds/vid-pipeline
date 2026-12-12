# vid-pipeline

Video-making pipeline — inventory first, build second.

Audit date: 2026-12-12. Read-only audit of everything installed for video
making on this machine (Android / Termux environment), before designing
the pipeline. No pipeline code exists yet — this repo starts as the
inventory + decision log.

## Status

- [x] Inventory of all video skills, code, and projects
- [ ] Pick the pipeline spine (see Decision needed below)
- [ ] Build the pipeline

## Machine ground truth

Works:

- ffmpeg 9.1, Node 26, Python 3.14
- Pillow, numpy, scipy, faster-whisper, edge-tts
- Odysseus `doctor.mjs` passes for the no-browser `kit.js` renderer
  (`@napi-rs/canvas`): MP4 works for 2D `kit.js` films, not for WebGL
  `film.mjs` pages

Not available / not running at audit time:

- Chrome / Chromium (blocks browser-rendered pipelines)
- `hyperframes`, `pulupulu`, `earshot`, `yt-dlp` binaries in PATH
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
| hyperframes | Paused-timeline HTML rendered frame-exact to video. CLI runs via `node …/hyperframes/scripts/plugin-cli.mjs`. |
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
rest to plug-ins, constrained by what runs on Android without a browser.

## Decision needed: pipeline spine

1. **Odysseus spine (recommended in audit)** — proven on this phone,
   other skills as stage plug-ins.
2. **Lean custom pipeline** — build only what is needed, skip big kits.
3. **HyperFrames spine** — install Chromium first (~20–40 min setup),
   then build on HyperFrames.

## Next steps

1. Pick spine: reply `1`, `2`, or `3`.
2. Design stages around the spine (what runs, what is a plug-in, what is dropped).
3. Build stage by stage, each ending in something visible.
