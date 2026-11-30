https://beauterre.github.io/RaagiPlayer/RaagiPlayer.html
# Raagi's Video Player

A lightweight, browser-based video player built with HTML, CSS and vanilla JavaScript.

Raagi's Video Player brings back the familiar simplicity of a desktop media player, without requiring additional software or browser extensions.

🌐 **Try it now:**

https://beauterre.github.io/RaagiPlayer/RaagiPlayer.html

## Features

- Local video playback using the browser's File API.
- Multiple file selection and playlist management.
- Drag & drop video files.
- Play / Pause.
- Seek through videos.
- Skip forward and backward 10 seconds.
- Volume control and mute.
- Playback speed (0.5× to 2×).
- Fullscreen mode.
- Picture-in-Picture.
- Keyboard shortcuts.
- Automatic playback of the next playlist item.
- Responsive layout for desktop and mobile.
- Installable as a Progressive Web App (PWA).

## Installation

Raagi's Video Player can be installed on Windows, macOS, Linux, Android and iOS.

No traditional software installer is required.

Simply visit the website using a supported browser.

### Windows

**Microsoft Edge**

1. Open Raagi's Video Player:
   https://beauterre.github.io/RaagiPlayer/RaagiPlayer.html
2. Click the three-dot menu in the top-right corner.
3. Select **Apps → Install this site as an app**.
4. Confirm the installation.
5. You can now launch Raagi from the Windows Start Menu.
6. Optionally pin it to your taskbar or desktop.

**Google Chrome**

1. Open the player in Chrome.
2. Click the three-dot menu.
3. Select **Cast, save and share → Install page as app**.
4. Confirm the installation.

Raagi will open in its own application window.

### macOS

**Safari (macOS Sonoma or newer)**

1. Open the player in Safari.
2. Select **File → Add to Dock**.
3. Confirm the name and click Add.

The player will appear in your Dock and can also be found through Spotlight.

**Google Chrome / Microsoft Edge**

Follow the same installation instructions as for Windows.

### Android

**Google Chrome**

1. Open the player in Chrome.
2. Tap the three-dot menu.
3. Select **Install app** or **Add to Home screen**.
4. Confirm.

Raagi will appear on your home screen or in your app launcher.

**Samsung Internet**

1. Open the player in Samsung Internet.
2. Open the browser menu.
3. Select **Add page to → Home screen** or the available installation option.

### iPhone and iPad

**Safari**

1. Open the player in Safari.
2. Tap the Share button.
3. Select **Add to Home Screen**.
4. If available, enable **Open as Web App**.
5. Tap Add.

Raagi will appear as an icon on your home screen and open in its own window.

## Privacy

Your videos stay on your device.

Files are accessed locally through the browser's File API and played using temporary object URLs.

- No uploads.
- No accounts.
- No tracking.
- No external video services.
- No backend or database.

## Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Play / Pause |
| ← | Back 5 seconds |
| → | Forward 5 seconds |
| M | Mute / Unmute |
| F | Fullscreen |

## Technology

- HTML5 Video API
- File API
- JavaScript (vanilla)
- CSS
- Progressive Web App manifest
- Service Workers

No frameworks, build tools, dependencies or backend required.

## Browser compatibility

Playback depends on the codecs supported by the browser and operating system.

MP4 (H.264/AAC) and WebM are generally well supported.

Other formats, such as MKV and AVI, may be selectable but are not necessarily playable in every browser.

## Project structure

```text
RaagiPlayer/
├── RaagiPlayer.html
├── manifest.webmanifest
├── sw.js
└── icon.svg
```

## Running locally

You can also run the project locally.

Clone the repository:

```bash
git clone https://github.com/beauterre/RaagiPlayer.git
cd RaagiPlayer
```

Start a local web server:

```bash
python -m http.server 8000
```

Open:

http://localhost:8000/RaagiPlayer.html

## License

MIT License.

See [LICENSE](LICENSE).

---

Made with HTML, JavaScript and a little nostalgia.

**Raagi's Video Player**
