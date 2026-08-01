# Keybord — downloads

Public download page and release feed for **Keybord**, a macOS tool that lets you
type English by sound and recovers the word you meant.

**This repository holds no source code.** It contains only:

- `index.html` — the download page, served at <https://bcdddm.github.io/keybord-releases/>
- `latest.json` — the version feed. The app fetches it at most once a day
  (fixed URL, no query string, no identifier, and it does not send its own version).
  The page reads the same file, so publishing a build is a single upload.
- Release assets — the builds themselves, under Releases.

Bug reports are welcome in Issues. **Please do not attach exported optimisation
data here** — Issues are public. Send that by email instead; the download page
has the address and explains what the bundle does and does not contain.
