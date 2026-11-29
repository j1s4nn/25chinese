# 25Chinese

Windows desktop app for HSK study.

## Latest release — 4.3.9

Download: https://github.com/j1s4nn/25chinese/releases/latest/download/25Chinese-Setup-4.3.9.exe

SHA-256: `edb4bb0a05e6019b8ac31cb8712dfb3beeb956e9364b7655cc727b6015b3b42d`
Size: 98,495,216 bytes (93.93 MB)

### What changed in 4.3.9

- The Legion **Meaning table** no longer shows only the header. Word rows are normalized when the AI returns `word` / `pinyin` / `meaning` instead of `w` / `p` / `en`, and an empty detail section falls back to the rows from the sentence explanation. If both are empty, a clear empty-state row is shown.
- Verified in the Buying clothes scenario: 17 body rows with character, pinyin, English meaning and Note.
- No server logic changed. Production remains on 4.3.7 and supports this client.
- No other page or assistant changed.

The installer is not code-signed yet, so Windows may show an "Unknown publisher" SmartScreen prompt once. The app updates itself from the signed update feed.

Free accounts get the free daily mission, 10 AI requests per week and 10 minutes of Smart Video per day. Extra study, extra grammar, extra correction exams and longer video tiers are Premium.

Older installers stay on the Releases page for rollback. Every release ships a checksum file so you can verify the download before installing.

Source code is not published in this repository.
