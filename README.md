# Detto feed

Files the Detto Desktop app reads while it runs:

| File | What it is | Who keeps it |
|---|---|---|
| `server/model-manifest/model-manifest.json` | The AI models each engine offers | Synced every day |
| `announcements/releases.json` | What each version brought | Synced every day |
| `announcements/announcements.json` | Cards shown in the app | Edited here by hand |

The app also ships a copy of each file, so it works offline and falls back to that copy if this repository is unreachable.
