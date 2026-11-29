# 25Chinese

Windows desktop app for HSK study.

## Latest release — 4.3.8

Download: https://github.com/j1s4nn/25chinese/releases/latest/download/25Chinese-Setup-4.3.8.exe

SHA-256: `9c3d5819a8ad250179af29c03d190c7129605ae8c517b0567e6b57e738021a28`
Size: 98,494,829 bytes (93.93 MB)

### What changed in 4.3.8

- Transcripts now open. The PDF store and the voice-take store shared one IndexedDB database at different versions, so stored transcripts could not be read. Both now open version 2.
- Attached media plays with sound. A saved video plus its separate audio file is merged into one MP4 before playback, or played with a synced audio track when ffmpeg is unavailable. Older media rows whose file was renamed are re-linked to the audio already on disk.
- Previous downloads are repaired on open. A video-only copy is checked for audio; only the missing audio is fetched, or a matching audio file on disk is reused, then both are muxed.
- The player reloads after repair, has native play, seek, volume and fullscreen controls, and keeps split audio in sync.
- Full video downloads are manual only. When embedding is disabled the app offers **Download for offline playback** but never starts it automatically. Transcripts still attach automatically.
- Every saved lesson, including previous downloads, is listed under **Downloads** with **Play** and **Script**. The extra floating Note button below Recommended was removed.
- No server logic changed. Production remains on 4.3.7 and supports this client.

Verification: clean 4.3.8 install over 4.3.7 with user data preserved; a transcript PDF opened and the editor loaded; the main player decoded audio; an attached video with a separate audio file was merged to one H.264/AAC MP4 and played with audio.

The installer is not code-signed yet, so Windows may show an "Unknown publisher" SmartScreen prompt once. The app updates itself from the signed update feed.

Free accounts get the free daily mission, 10 AI requests per week and 10 minutes of Smart Video per day. Extra study, extra grammar, extra correction exams and longer video tiers are Premium.

Older installers stay on the Releases page for rollback. Every release ships a checksum file so you can verify the download before installing.

Source code is not published in this repository.
