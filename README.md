# 🎵 SurTaal — Open Source Music Player

A beautiful, premium-looking music player that runs entirely in the browser.
No build step, no dependencies, no sign-up — just open `index.html` and press play.

![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)
![No dependencies](https://img.shields.io/badge/dependencies-none-pink.svg)

## ✨ Features

- **6 built-in demo tracks** — original loops generated live with the Web Audio API
  (Midnight Drive, Monsoon Morning, Gym Mode, Lo-fi Chai, Neon City, Focus Flow).
  Nothing is downloaded and nothing is copyrighted.
- **Add your own MP3s** — pick files from your device and play them instantly.
  Your files never leave your device; there is no server and no upload.
- **Search** your playlist as you type.
- **Favorites** with the ♥ button — remembered between visits (localStorage).
- **Shuffle, repeat, next/previous**, seek bar, and volume control.
- **Animated visualizer bars** and a pulsing album cover while music plays.
- **Keyboard shortcut:** press `Space` to play/pause.
- **Glassmorphism UI** — dark, colorful, mobile-friendly, works from 360px phones
  to desktop.

## 🚀 Quick start

```bash
git clone https://github.com/Shubhzz07151/sur-taal-music.git
cd sur-taal-music
# then simply open index.html in your browser
```

Or serve it locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## 🌐 Put it online free (GitHub Pages)

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under "Build and deployment", choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save — your player will be live at `https://Shubhzz07151.github.io/sur-taal-music/`.

## 🛠 Tech

Plain **HTML + CSS + JavaScript** in a single file (`index.html`).
Demo music is synthesized with the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API);
your own files play through the standard `<audio>` element.

## 🎼 Make your own demo track

Add an entry to the `DEMOS` list in `index.html`:

```js
{ id:"d7", title:"My Loop (Demo)", artist:"Your Name", emoji:"🎸",
  hue:120, dur:32, bpm:100,
  notes:[220, 261.63, 329.63, 392],  // melody notes in Hz
  bass:110 }                          // bass note in Hz
```

## 🤝 Contributing

Issues and pull requests are welcome — new demo loops, themes, or features.

## 📄 License

[MIT](LICENSE) — free to use, copy, and modify.

---

Made by [Shubham (@Shubhzz07151)](https://github.com/Shubhzz07151) 🎧
