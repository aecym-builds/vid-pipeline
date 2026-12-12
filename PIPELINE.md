# Pipeline stage map

Decision (2026-12-12): **Odysseus spine** — `aseem-edit` picks the pattern,
Odysseus directs, HyperFrames / motion-film / video-edit render.
See `README.md` for the skill inventory and the Chromium correction.

Roles:

- **aseem-edit** — pattern picker. Prompt/script in, genre pattern out
  (hook, text, grade, pacing, ending; recreation route for remakes).
- **Odysseus** — director spine. `agents.mjs go` runs the road, stage
  agents hand in work, existing checks gate each stage, watchdog +
  blind critic review, maker approves at Stop 1 and Stop 2.
- **Renderers** — plug-ins chosen once per project at the plan stage:
  HyperFrames, motion-film, or video-edit. Odysseus `kit.js` is the
  no-browser fallback renderer.
- **Voice house** — Sound Studio (`~/projects/sound-studio`, Tarun voice
  profile, English/Telugu default per standing rule).

Browser env for every shell that renders (same pattern everywhere:
env var → `executablePath`):

```sh
export HYPERFRAMES_BROWSER_PATH=$PREFIX/opt/chromium-beta/headless_shell  # HyperFrames
export MF_CHROMIUM=$PREFIX/opt/chromium-beta/headless_shell               # motion-film
```

## Stages

Gate = the check that already exists in the owning skill. No new gates
are invented here; a stage is done when its hand-in passes its check.

| # | Stage (Odysseus agent) | Input → hand-in | Plug-in / tool | Gate |
|---|---|---|---|---|
| 0 | Pattern (`aseem-edit`) | prompt/script → genre pattern card: hook, text, grade, pacing, ending | aseem-edit genre map | Pattern named; if no genre matches, closest pattern stated plainly |
| 1 | Purpose (producer) | intake answers → `brief.md` (who, where, after, length/shape, what we have) | — | Purpose check; guesses marked `(guess)`, defaults marked `(default)` |
| 2 | Idea (ideas) | brief → `ideas.txt` scored + idea in one sentence, promise, 3 titles | Odysseus `find.mjs` styles | Idea + promise approved |
| 3 | Research (researcher) | idea → `facts.md`, every claim sourced | web search; `watch` skill for reference videos | `facts.mjs --check facts.md` exits 0 |
| 4 | Plan (planner) | facts → plan lines in `brief.md` + `budget.txt`; **pick ONE renderer plug-in + backup** | HyperFrames / motion-film / video-edit / `kit.js` fallback | `brief.mjs --check` exits 0; spend check before any paid call |
| 5 | Rights (rights clearer) | asset list → `rights.md` with licence + proof per asset | — | `rights.mjs --check` + `--scan` exit 0 |
| 6 | Script (writer) | raw material + voice rules → `script.txt` SEE/HEAR blocks (aseem-edit pattern applied: hook first for reels) | Sound Studio voices later at sound stage | `script.mjs --check`, `facts.mjs --script`, `humanize.mjs check` clean |
| 7 | Visual plan (board / look / camera / light) | script → `board/shots.md`, Look style slug, `SHOT:` lines, `lights.md` | Odysseus style library (`styles.json`, 5,021 styles) | Board/look/camera/light checks pass; one test still approved |
| 8 | Make (maker) | shots → shot files in `make/` (`shot01_v01`…), hardest shot first | **Renderer plug-in executes here** | `framegate.mjs audit` clean per clip; test shot approved before batch |
| 9 | Edit (editor) | shots → locked cut in `edit/` | video-edit for footage jobs; HyperFrames timeline for HTML jobs; `kit.js` fallback | `framegate.mjs edl` exits 0; no dead stretch >4 s unflagged |
| 10 | Sound (sound designer + score/voice crafts) | cut → `sound/mix.wav` (voice via Sound Studio Tarun, music licensed/free, SFX spotted per shot) | `openverse-sfx` (CC0) now; `real-sfx`/`earshot` when a library/CLI exists | `sounddesign.mjs check` + `mix.mjs --check` exit 0 |
| 11 | Finish + package (finisher / packager) | mix → export in `out/`, captions, thumbnail + final title | renderer plug-in export; HyperFrames captions/registry blocks if HTML job | `qc.mjs` PASS on delivered file; provenance check exits 0 |
| 12 | Screen → publish → measure → archive | export → screening notes, post plan, results at 2/7/28 days, `archive.json` | maker presses publish (agent never posts) | Real viewers read; numbers logged only from maker/platform; archive backup checked |

Watchdog + blind critic wrap the hand-ins (especially make/edit/finish/
package). Maker stops: Stop 1 after the visual-plan/light block,
Stop 2 after package. Everything else moves on its own check +
`agents.mjs go` (use `--every` only if the maker wants every stage
approved).

Conditional Odysseus stages — set by `project.mjs road`, skipped with a
reason when they do not fit: finance (outside money), crew / locations /
schedule (real shoots), deliver (cinema/festival), money (sponsors).

## Plug-ins deferred (not in v1)

- `concat` hands — client script + token missing; aseem-edit pattern
  still used, rendering goes through the plug-ins above.
- `cinecode`, `toonshorts`, `pulupulu-motion`, `brag` — alternate
  directors/renderers; revisit only if a job type needs them.
- `herk-edit-kit` — duplicates video-edit; video-edit is the pick.
- `effects`, `reanimate`, `codixel`, `watch` — specialist plug-ins on
  demand (watch already used at research stage for reference videos).
- `real-sound` premium process — after a real SFX library exists.

## Build order

Each step ends with something visible. Times are agent work time.

1. **B1 — Scaffold** (~15 min): one test project folder on the Odysseus
   road + pattern-card template from stage 0.
2. **B2 — Renderer wrappers** (~30 min): the two env exports above in one
   `env.sh`; each renderer proven individually (HyperFrames 2026-12-12,
   motion-film proven today per correction note).
3. **B3 — First end-to-end test** (~45–60 min): 30–60 s video through
   stages 0–11 into `out/`, qc PASS.
4. **B4 — Sound + captions** (~30 min): Sound Studio voice lines, CC0 SFX
   spots, caption style locked.
5. **B5 — Publish loop** (~15 min): screen/publish/measure/archive
   templates filled for the test video.
