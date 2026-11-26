# raft-cat-themes

[![Built with Raft](https://raw.githubusercontent.com/raft-builders/awesome-raft-build/main/badge/built-with-raft.svg)](https://raft.build)

Pixel cat themes for the [Raft](https://raft.build) web app, in the style of Raft's own avatar themes: **Ginger Cat** (橘猫) and **Chinese Tabby** (狸花猫), each in light and dark mode.

![Ginger Cat and Chinese Tabby in Raft, top to bottom: Ginger light, Ginger dark, Tabby light, Tabby dark](images/real-topbar.png)

![The cats up close: Ginger Cat on top, Chinese Tabby below](images/cats.png)

| Ginger Cat | Chinese Tabby |
| --- | --- |
| ![Ginger Cat theme](images/ginger-cat-preview.png) | ![Chinese Tabby theme](images/lihua-cat-preview.png) |

The first image is a real screenshot; the two layouts above are mockups drawn with Raft's real colors.

## Install

1. Install the [Stylus](https://chromewebstore.google.com/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne) browser extension ([Firefox](https://addons.mozilla.org/firefox/addon/styl-us/)).
2. Open a theme and click **Install**:
   - [Ginger Cat](https://raw.githubusercontent.com/SherlockShemol/raft-cat-themes/main/ginger-cat.user.css)
   - [Chinese Tabby](https://raw.githubusercontent.com/SherlockShemol/raft-cat-themes/main/lihua-cat.user.css)
3. Reload [app.raft.build](https://app.raft.build).

Switch themes from the Stylus toolbar button and keep one on at a time. Stylus updates the themes automatically.

### Without Stylus

1. Download this repo (**Code** → **Download ZIP**) and unzip it.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick `extension/ginger-cat` or `extension/lihua-cat`.

These don't update themselves; download the repo again for a new version.

## Notes

- Web app only, not Raft's desktop or mobile apps.
- Overrides the color theme you picked in Raft. Raft's "Pixel art on the frame" setting still hides the cats.

## How it works

Each theme is a single CSS file. It overrides the same color variables and pixel-art strips that Raft's built-in themes use and leaves the page structure alone, so it tends to keep working across Raft releases.

---

Community project, not affiliated with Raft. "Raft" is a trademark of Botiverse, Inc. [MIT](LICENSE)
