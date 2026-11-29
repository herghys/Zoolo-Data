# Zoolo Remote Animal Data

Static asset mirror used as GitHub Raw fallback for Zoolo's on-demand animal pack downloads.

## Structure
- `catalog.json` — Manifest of animals, localization names, SHA-256 content hashes, byte sizes, and outline/audio overrides.
- `images/*.png` — Cropped animal artwork (up to 512 px).
- `audio/*.mp3` — Mono 44.1 kHz animal sound effects.

## Setup GitHub Remote
Attach your GitHub repository remote and push `main`:
```bash
git remote add origin https://github.com/<owner>/Zoolo-Data.git
git push -u origin main
```

In Unity, open **Tools -> Zoolo -> Content Delivery & Build Mode** and click **Detect GitHub Raw URL from Local Git Repo** to populate:
```
https://raw.githubusercontent.com/<owner>/Zoolo-Data/main
```
