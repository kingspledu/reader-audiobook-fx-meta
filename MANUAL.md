# Reading Page Audiobook FX — Reproducible Meta-Playbook & Resource Kit

> **Reference Live Implementation:** [Bellerophon and the Flying Horse — Illustrated Dual-Edition Audiobook Reader](https://kingspledu.github.io/bellerophon-reader/)
> **Verified Scale:** 11 Chapters · 244 Cinematic 1-Sentence Scenes · 41 Ruby Phonetic Words · 2 Editions (`Charon` British Posh RP & `Sadachbia` African American Storyteller) · 22/22 Chapters · 532 Leveled 192kbps MP3 Clips · Avg Whisper Word Coverage 95.7% / 93.2% · 44.5 MB Offline PWA Cache

---

## 1. End-to-End 8-Stage Pipeline

| Stage | Goal | Key Artifact / Tool |
|---|---|---|
| **01. Audition Studio** | Test 6 voice candidates × 5 representative beats in 1 Gemini Canvas HTML; export auto-generated casting JSON | `resources/build_unified_audition.py` & `resources/build_audition_player.py` |
| **02. Ultra-Light Master Canvas HTML** | Deduplicate shared sentences, pronunciations, and edition profiles into 1 lightweight (~147 KB) Gemini Canvas HTML with pure-JS CRC32 store-mode ZIP & `lamejs` 192k MP3 | `resources/build_dual_master_canvas.py` |
| **03. Sequential Per-Chapter MP3 ZIPs** | Generate 1 chapter at a time with 3× retry, auto-download `*_C01..C11_V01_MP3.zip` sequentially, release PCM memory, keep per-chapter re-download link | Browser Canvas Sandbox (`gemini-2.5-flash-preview-tts`, no API key) |
| **04. Verified ZIP Ingest & Speaker RMS Leveling** | Check ZIP CRC & `complete==true`, decode at 24kHz via PyAV, compute median active-speech RMS per edition, apply constant speaker gain (`target = min(-20.0, baseline - 0.1)`), output content-hashed 192kbps mono MP3s | `resources/ingest_dual_audio.py` |
| **05. Grounded Whisper Word Alignment** | Run `faster-whisper` (`base`, `int8`, CPU, `word_timestamps=True`), greedily align spoken tokens to printed English words, leave unmatched words `null` (never interpolate uniformly), compute paragraph-boundary `trim_start`/`trim_end` | `resources/ingest_dual_audio.py` → `timing.json`, `catalog.json`, `editions.json` |
| **06. Ruby-Safe & Vocab-Safe Karaoke UI** | Wrap ONLY non-`<rt>`/`<rp>` text nodes in `.audio-word` spans; preserve `.vocab-word` click popovers; highlight `.is-spoken` & `.is-past` with flicker-free timing window; click any sentence to start playback from that exact line | `resources/audio-player.js`, `resources/audio-player.css` |
| **07. Landscape Auto-Flip & Unified Bars** | Expose `window.READER_GO_TO_SCENE` / `READER_GO_TO_PAGE` so Landscape Mode flips illustrations/scenes automatically on every sentence and across chapter boundaries; unify topbar (1 row) + bottom dock (1 non-overlapping bar) | `resources/audio-player.js`, `resources/audio-player.css` |
| **08. Offline PWA Cache & Fast Pages Deploy** | Register `sw.js` with proper HTTP `206 Partial Content` Range handling for cached MP3 seeking; generate `offline-manifest.json` with SHA-256 hashes; add `.nojekyll` for fast GitHub Pages deploys | `resources/sw.js`, `offline-manifest.json`, `.nojekyll` |

---

## 2. Six Production Lessons & Hard-Won Bug Fixes

1. **19× Canvas HTML Compression (2.77 MB → 147 KB):**
   Never duplicate full `dramatic-tts-2` segment metadata across multiple editions in a Canvas HTML. Store shared chapter sentences + cues once, store edition cast/accent/pronunciation profiles once, and assemble prompts dynamically in JS. Use a 50-line pure-JS CRC32 store-mode ZIP builder instead of external ZIP CDNs.
2. **`scene_id` Filename Fallback:**
   Always extract `scene_id` from `seg.scene_id || seg.filename` using `_(s\d{3})_` in both the Python ingest script and `audio-player.js` so karaoke & landscape auto-flip never silently fail on empty `scene_id`.
3. **Never Cache Wrapping State on Re-Rendered Containers:**
   In Landscape Spread Mode, `#spreadVerse` is reused across every scene via `innerHTML = ...`. Check `!containerEl.querySelector('.audio-word')` instead of `dataset.audioWrapped === '1'` so every scene is freshly wrapped on render.
4. **Ruby (`<rt>`) & Vocabulary Popover Coexistence:**
   Skip `node.tagName === 'RT' || node.tagName === 'RP'` in the DOM text-node walker so Ruby phonetic guides stay crisp above highlighted words and never shift Whisper word indices. In click-sentence-to-play, ignore clicks on `.vocab-word` when vocabulary help is active.
5. **Landscape `goToScene()` State Mutation + Chapter-Boundary Auto-Advance:**
   Ensure `goToScene(n)` actually updates `state.currentScene = idx` before re-rendering, call `syncLandscapeScene()` on every playback tick, and guard `MutationObserver` with `internalNavigating = true` during automatic chapter transitions (`Ch.N → Ch.N+1`).
6. **Zero Overlapping Top/Bottom Bars:**
   Hide redundant `.spread-nav` when `.ab-bar` is active, lock `.topbar` to `flex-wrap: nowrap`, and hide `.ab-bar` in fullscreen until `body.fs-menu-open` is toggled via `☰ 메뉴`. Always add `.nojekyll` at the GitHub Pages root.

---

## 3. Quick Start Reproduction Steps

1. Download `resources/reproduction-kit.zip` (or individual files from `resources/`).
2. Add `<link rel="stylesheet" href="audio-player.css">` and `<script src="audio-player.js"></script>` to your reader's `index.html`, and stamp `data-scene-id="s001"` on each `.scene-block` plus `window.READER_GO_TO_SCENE` / `window.READER_GO_TO_PAGE` in `app.js`.
3. Run the 1-file Audition Studio in Gemini Canvas to lock your voice casting.
4. Build the deduplicated Master Canvas HTML with `build_dual_master_canvas.py` and download sequential per-chapter MP3 ZIPs.
5. Run `python ingest_dual_audio.py` (requires `Python 3.12`, `faster-whisper`, `av`, `numpy`, `imageio-ffmpeg`) to level audio, align words, and generate `timing.json`, `catalog.json`, `editions.json`, and `offline-manifest.json`.
6. Commit `audio/`, `audio-player.*`, `sw.js`, `offline-manifest.json`, and `.nojekyll` and push to GitHub Pages.
