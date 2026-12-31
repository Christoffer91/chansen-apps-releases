# Screenshot provenance

The two earlier PNGs are unmodified offscreen renders of real Local Dictation SwiftUI views, generated on 2026-09-08.

- `local-dictation.png`: light appearance, isolated empty state.
- `file-transcription.png`: synthetic filenames `board-meeting.m4a` and `interview-oslo.wav`; no source audio exists or was read.

Both selected render tests passed. Rendering used `NSHostingView`, isolated test preferences and temporary stores. No personal app window, recording or transcript was captured. These are illustrative offscreen test renders from the source used for version 1.0.28, not captures of an installed release app.

## Current product previews

`dictation-home.png` and `capture-home.png` show the Home view of each app in light mode at 920 × 600 points. Both are unmodified offscreen renders of the app interface using isolated test stores, simulated microphone permission and a simulated local model. Neither preview uses personal audio, transcripts or a live desktop. The interface may differ between builds.
