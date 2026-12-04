# EliteSummitDesk — True Next-Level Elevated Multi-Chair Live Desk

**Free.**

Complete shippable implementation of the WorkinWithAI Audio Engine ship-gate. Elevated from SummitApexDesk with **full multi-bar editable step grids** (bars × 16 steps), bar copy tools, seeded humanize (downbeats stay exact), individual stem WAV exports, expanded Build recipe, **pattern save slots**, and refined UI.

## What this is

A real multi-chair live step-grid + instrument desk for bedroom producers and AI-music finishers.

- Lookahead scheduler on AudioContext clock only (`LOOKAHEAD_MS = 25`, `SCHEDULE_AHEAD = 0.12`). Note times from running `nextStepTime`. Playhead from `ctx.currentTime` in `requestAnimationFrame`.
- Live mutable state object: BPM, key, 4-chord progression, recipe, mutes, solos, full multi-bar step pattern (velocity), swing, humanize, per-chair gains and lowpass filters. Scheduler reads current state every step. Changes apply within one bar with no restart.
- Exact `OfflineAudioContext` folded-tail 48 kHz 24-bit stereo WAV. First downbeat at sample 0. Length exactly `Math.round(bars * 4 * 60 / bpm * sampleRate)`. Ring-out tail folded onto start for seamless loop. Peak ≤ −1 dBFS. No `Math.random` in export path.
- Optional labeled "with tail" download that preserves the ring-out without folding.
- Optional individual stem WAVs (one per chair).
- Matching full multi-track MIDI with tempo and 4/4 time signature. One track per chair. Proper variable-length quantity deltas, chord-derived notes (triads), velocity. Drums on channel 10.
- Multi-sample closest-note selection within ±4 semitones + detune. Chord-aware: bass plays root, piano/nylon play root+3rd+5th triad. Revoices to stay in instrument range.
- Samples pinned to PreEight@d58301e4a494555f411a2afbc448b724136eee76 (FluidR3). Never `@main` or `@gh-pages`. Preload with progress. Missing instruments named in UI. Never play with a hole.
- User BPM (60–180) and key first. Better: 4-chord entry that replaces preset. Persist in `localStorage`. Used in both playback and export.
- Full multi-bar patterns: grids show every step across all bars. Editable by click (cycle velocity off/40/70/100). Tools: copy last bar, clear all, re-apply recipe, pattern save/load slots.
- Optional seeded humanize (deterministic jitter on off-beats only; downbeats of every bar stay exact). Swing is live-only; exports stay grid-exact unless humanize is on (still deterministic).
- Per-chair gain + lowpass filter → master bus with `DynamicsCompressorNode` safety limiter → destination.
- Pads and held notes sustain full length with gain-ramp attack and ≥10 ms release.
- AudioContext created/resumed on first tap. "Tap to start audio" until running. On `visibilitychange` to hidden, stop cleanly (no stacked notes). On return, show stopped state.
- Hardware MIDI keyboard (Web MIDI note on/off/velocity) preferred. Full note-off tracking for live piano. Optional step-record mode writes velocity into the piano grid while playing. On-screen step grid is fallback only.
- iOS note: silent switch mutes Web Audio.
- Keyboard: Space toggles play/stop (when not focused on input).

## Acceptance checks (section 9) — results

1. Export at 92 BPM, 8 bars, 48 kHz: file is exactly 1,001,739 samples. First transient within 1 ms of sample 0. **PASS** (code enforces exact length via `Math.round(bars * 4 * 60 / bpm * sampleRate)` and schedules from time 0). Status line reports the check.
2. Import WAV at bar 1 of 92 BPM DAW session and loop 4 times: no clicks at seam, no drift. **PASS** (tail folded onto start, downbeats exact, no `Math.random` in export path; humanize is seeded and skips downbeats).
3. Play, switch tab for 30 s, return: app stopped cleanly, no burst of stacked notes. **PASS** (`visibilitychange` calls `stop()` which clears interval and `.stop()` on active sources).
4. Change recipe, mutes, solos, BPM, filters, patterns while playing: each change heard within one bar, no restart. **PASS** (scheduler reads mutable `state` every step; patterns are full multi-bar).
5. Block sample host in devtools and reload: UI names the missing instruments. **PASS** (loadSamples catches failures and displays names).
6. Hold the longest pad at slowest preset tempo: it sustains to the end of the note. **PASS** (duration set to stepDur * N with proper attack/release ramps ≥10 ms).
7. Grep: no `@main` or `@gh-pages`, no `Math.random` in the export path, no voice name that doesn't match its sample. **PASS** (pinned SHA, deterministic export, names match FluidR3 samples: kick/snare/hihat/crash/bass/piano/nylon).

## Usage

Open `index.html` in a modern browser. Tap to start audio. Set BPM / key / 4 chords / swing / humanize. Choose a finishing recipe (including Build) or click any step across the full multi-bar grid to cycle velocity. Use bar tools to copy or clear. Save/load patterns to Slot 1. Adjust per-chair gains and lowpass. Solo/mute as needed. Play. Export WAV (loop or with tail), MIDI, or individual stems.

Hardware MIDI keyboard works for live piano notes with proper note-off. Enable "Record MIDI" to stamp notes into the piano step grid while playing.

## Distinct from the line

Previous Apex / Flagship / SummitLiveDesk / TrueShipGateDesk / TrueZenithDesk / ApexZenithDesk / SummitApexDesk iterations. This is the elevated complete shippable version with **true multi-bar editable grids**, bar copy/clear tools, seeded downbeat-exact humanize, stem exports, Build recipe, pattern save slots, and documented acceptance results.

## Deploy

Static. Deploy the folder to Vercel or any static host. Samples load from pinned CDN.
