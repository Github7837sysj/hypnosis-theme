Disclaimer
This repository and its contents are provided for educational, personal, and non-commercial use only. It is a fan-made project and does not claim ownership, endorsement, or affiliation with any third-party assets (e.g., Wuthering Waves or Sickick's music). All external content is used under fair use principles for transformative purposes, such as creating a custom browser theme.
No Redistribution Without Credits: If you fork, modify, or share this project, retain the full Credits & Copyright section above.
User Responsibility: You are solely responsible for ensuring compliance with applicable copyrights, trademarks, and terms of service. If any content violates rights, remove it immediately.
No Liability: The creator(s) disclaim all liability for misuse, legal issues, or takedowns. Use at your own risk—GitHub may remove content per their policies.
Support Originals: Always credit and support the original creators through official channels.
For concerns, contact via GitHub issues or the original asset owners.



# Dark Hypnosis Realm - Custom New Tab Theme for Kiwi Browser

![Dark Hypnosis Wallpaper Preview](https://github7837sysj.github.io/hypnosis-theme/wallpaper.mp4) <!-- Replace with your actual thumbnail or screenshot URL -->

A maxed-out, aesthetic custom new tab page for **Kiwi Browser** (Android), inspired by dark anime vibes. Features a looping video background with audio, glitchy text animations, floating particles, mouse trails, click ripples, and a searchable void portal. Built with pure HTML/CSS/JS—no frameworks, lightweight, and responsive for mobile.

- **Live Demo**: [View on GitHub Pages](https://github7837sysj.github.io/hypnosis-theme/theme.html)
- **Files**: `theme.html` (main page), `wallpaper.mp4` (background video—replace with your own for customization).
- **Compatibility**: Kiwi Browser (v120+ recommended), works on Android 8+. Supports audio after first tap (browser policy).

## Features
- **Hypnotic Video BG**: Full-screen looping MP4 with toggleable audio (🔊/🔇 button).
- **Crazy Aesthetics**: Glitch title, waving subtitle, spinning accents, upward-floating particles.
- **Interactivity**: Custom cursor, mouse trails, click ripples, hover-glow search bar.
- **Search Integration**: Enter key redirects to DuckDuckGo (privacy-focused).
- **Performance**: Optimized for mobile—under 50KB code, video preload for smooth loops.
- **Customization**: Edit colors, text, or swap video in `theme.html`.

## Prerequisites
- **Kiwi Browser** installed on Android (download APK from [GitHub Releases](https://github.com/kiwibrowser/src.next/releases) if not on Play Store—latest stable v137+).
- A GitHub account (free) for hosting.
- Optional: PC for easy GitHub setup; phone Files app for local testing.

## Quick Start (Local Testing)
1. **Download Files**:
   - Clone/fork this repo or download ZIP from GitHub.
   - Extract to your phone's `/Download/` folder (or any accessible dir).

2. **Open in Kiwi**:
   - In Files app: Navigate to folder > Long-press `theme.html` > **Open with** > Kiwi Browser.
   - Or, in Kiwi address bar: `file:///storage/emulated/0/Download/theme.html` (adjust path).
   - Tap screen for video/audio init—enjoy the void!

## Step-by-Step: Make It Permanent (New Tab Page)
To load automatically on every new tab, use the **New Tab Redirect** extension (Kiwi supports Chrome extensions).

### 1. Install Extension in Kiwi
- Open Kiwi > Address bar: `chrome.google.com/webstore`.
- Search **"New Tab Redirect"** (by 101 Internet Tools—free, 4.5+ stars).
- Click **Add to Chrome** > **Add extension**.
- Confirm in puzzle icon (top-right menu) > Extensions > New Tab Redirect.

### 2. Host Online (Recommended—Bypasses Local File Quirks)
Local `file://` paths can glitch in extensions; host on GitHub Pages for a stable URL.

#### On PC (Easiest):
1. **Create Repo**:
   - [github.com](https://github.com) > **New** (green button) > Repo name: `hypnosis-theme` > Public > **Create repository**.

2. **Upload Files**:
   - **Add file** > **Upload files** > Drag `theme.html` and `wallpaper.mp4` > **Commit changes** (green).

3. **Deploy Pages**:
   - **Settings** tab (top) > Left sidebar: **Pages** (under "Code and automation").
   - **Source** dropdown > **Deploy from a branch** > Branch: **main** > Folder: **/ (root)** > **Save** (green button).
   - Wait 1-3 mins > Refresh Pages tab > Copy green banner URL (e.g., `https://yourusername.github.io/hypnosis-theme/theme.html`).

#### On Phone (GitHub App/Browser):
- GitHub app > **+** > **New repository** > Name: `hypnosis-theme` > Public > Create.
- Upload: Tap **Add file** > **Upload files** > Select from Downloads > Commit.
- Settings > Pages > Source: Deploy from branch > main > / (root) > Save.
- Wait > Copy URL from Pages.

**Test**: Paste URL in Kiwi new tab—full theme loads.

### 3. Set as New Tab
- Kiwi menu (3 dots) > **Extensions** > New Tab Redirect > Gear icon (settings).
- Toggle **Enabled** on.
- **New Tab URL**: Paste your GitHub URL (e.g., `https://github7837sysj.github.io/hypnosis-theme/theme.html`).
- **Save** > Close/reopen Kiwi > New tab (+ icon or Ctrl+T)—theme loads directly!

## Customization
- **Swap Video/Audio**: Replace `wallpaper.mp4` > Re-upload/commit > Redeploy (auto-updates in 1 min).
- **Colors/Text**: Edit `theme.html`:
  - Title: Change `<h1>Dark Hypnosis Realm</h1>`.
  - Colors: Update CSS vars like `#000000` (bg) or `#ffffff` (text).
- **Add Features**: In `<script>`: E.g., `video.volume = 0.5;` for quieter audio.
- **Static Fallback**: If video heavy, swap `<video>` to `<img src="wallpaper.png" style="...">` (add `background-size: cover;`).

## Troubleshooting
- **404 Error**: Ensure URL includes `/theme.html` (not root). Files uploaded? Repo public? Redeploy via Pages > Save.
- **No Audio/Video**: Browser policy—tap screen/button on first load. Check Kiwi Settings > Site settings > Media > Autoplay: Allow.
- **Extension Not Working**: Restart Kiwi > Re-add extension. If local path: Use full `file:///storage/emulated/0/Download/theme.html` (copy from Files long-press).
- **Slow Load**: Compress MP4 (<10MB) at [clideo.com](https://clideo.com/compress-video). Or use PNG fallback.
- **Kiwi Outdated**: Download latest APK from [GitHub](https://github.com/kiwibrowser/src.next/releases) > Install (overwrites old version).
- **Migrate from Kiwi**: Switch to **Quetta Browser** (Play Store) for updates—same setup, better performance.

## Credits & Copyright
This is a fan-made, non-commercial project for personal use only. Not affiliated with the original creators. All assets are used under fair use for transformative, aesthetic purposes (e.g., browser theme). If you redistribute, include these credits intact.
Video Footage: Sourced from Wuthering Waves (© 2024 Kuro Games. All rights reserved. Character: Camellya. Official site: wutheringwaves.kurogames.com). Developed and published by Kuro Games.
Music: "Mind Games" by Sickick (© 2017 SICK UNIVERSE CORP. Released: November 17, 2017. Producer/Composer: Sickick. Original audio: YouTube). This uses a slowed remix version for thematic enhancement—stream original on SoundCloud.
Respect the Creators: Support by playing Wuthering Waves and streaming Sickick's music. If this violates terms, remove assets and use originals.
## Contributing
Fork > Edit > PR! Ideas: Audio-reactive particles, dark mode toggle, or more anime themes.

## License
MIT—free to remix. Credit if you share.

---

*Made with ❤️ by Github7837sysj | Questions? Open an issue.*  
*Current as of Oct 2025—Kiwi archived; consider Quetta for future-proofing.*
