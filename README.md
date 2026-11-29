# 25Chinese

Windows desktop app for HSK study.

## Latest release — 4.3.7

Download: https://github.com/j1s4nn/25chinese/releases/latest/download/25Chinese-Setup-4.3.7.exe

SHA-256: `054aa7191536a056d35aeb1f7485fde5f05ea8a9422739211e8b9c9b9e63c6ee`
Size: 98,494,419 bytes (93.93 MB)

### What changed in 4.3.7

- Smart Video downloads are now manual only. If YouTube embedding is disabled, the app offers **Download for offline playback** but never starts a full video download by itself. Transcripts still attach automatically in the background.
- Previous split downloads (one video file plus one audio file) are repaired automatically. Audio already on disk is re-linked, or only the missing audio track is fetched, then both are muxed into one MP4 when ffmpeg is available.
- Split playback retries the audio track and keeps it in sync, so a video never stays silent. The player reloads after a repair and exposes native play, seek, volume and fullscreen controls.
- Every saved lesson, including previous downloads, is listed under **Downloads** with **Play** and **Script**. The extra floating Note button below Recommended was removed.
- No server logic changed. Production remains on 4.3.6 and supports this client.

Verification: clean 4.3.7 install over 4.3.6 with user data preserved; an existing split download was repaired to one H.264/AAC MP4 and the app decoded its audio.

The installer is not code-signed yet, so Windows may show an "Unknown publisher" SmartScreen prompt once. The app updates itself from the signed update feed.

Free accounts get the free daily mission, 10 AI requests per week and 10 minutes of Smart Video per day. Extra study, extra grammar, extra correction exams and longer video tiers are Premium.

Older installers stay on the Releases page for rollback. Every release ships a checksum file so you can verify the download before installing.

Source code is not published in this repository.
