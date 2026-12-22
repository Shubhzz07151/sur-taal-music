# 🎵 SurTaal — Open Source Music Player

A beautiful, premium-looking music player that runs entirely in the browser.
No build step, no dependencies, no sign-up — just open `index.html` and press play.
Live: https://shubhzz07151.github.io/sur-taal-music/

![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)
![No dependencies](https://img.shields.io/badge/dependencies-none-pink.svg)

## ✨ Features (v14)

- **Sab tarah ke gaane, legal sources se** — real songs stream from
  [Audius](https://audius.co), where independent artists share their music free.
  20 genre collections: Trending, Hip-Hop, Electronic, Pop, Rock, Lo-Fi, R&B,
  Jazz, Metal, Classical, Country, Folk, Latin, Reggae, Punk, Alternative,
  Dance, World, Devotional and Comedy.
- **Mood / language collections** — Hindi, Punjabi, Bollywood Mix, Romantic,
  Party, Workout, Chill and Sad. These are independent-artist collections found
  via Audius search — **not** an official Bollywood/film catalog, and SurTaal
  does not stream YouTube/YouTube Music or any copyrighted catalog.
- **Aur Gaane Load Karo** — load the next page of songs for the current genre,
  collection or search, without duplicates.
- **Search from anywhere** — type 3+ letters in any view and SurTaal searches
  Audius for matching songs.
- **My Playlists** — ♥ your favorite songs, tap **＋ Playlist Banao** to save
  them as a named playlist, then play the whole playlist or delete it.
  Playlists are stored in your browser (localStorage) and survive refresh.
- **8 built-in demo beats** — original loops generated live with the Web Audio
  API (Midnight Drive, Monsoon Morning, Gym Mode, Lo-fi Chai, Neon City,
  Focus Flow, Punjabi Tadka, Romantic Rain). Nothing copyrighted.
- **Add your own MP3s** — pick files from your device and play them instantly.
  Your files never leave your device; there is no server and no upload.
- **Lyrics** (synced where available, via LRCLIB), **queue**, **sleep timer**,
  **recently played**, **favorites**, **dark mode**.
- **Android APK** — download `SurTaal.apk` from this repo and install it
  (Android may ask to allow installs from your browser — "unknown apps" —
  allow it once, then tap Install). The APK contains the full app; songs
  stream live from Audius, so internet is needed for real tracks.
- **Fast & smooth** — one list per screen, small artwork, no heavy blur;
  if a song fails to load, SurTaal retries once and then auto-skips to the
  next song with a message instead of hanging.
- **Installable app (PWA)** — add SurTaal to your home screen; it opens like a
  real app. Songs stream live, so internet is needed for Audius tracks.
- **Shuffle, repeat, next/previous**, seek bar, volume, and `Space` to
  play/pause.


- **Apple Music-style home + player (v13)** — clean Listen Now home with
  Recently Played and Trending horizontal rows, colorful collection tiles,
  a tidy mini player, and a full-screen Now Playing sheet (big artwork,
  scrubber, shuffle/repeat, volume, lyrics, queue). Faster scrolling:
  limited cards, small artwork, no heavy shadows/blur on lists.
- **Easy install** — prominent **⬇ App Install Karo** button on the home
  screen. Android/Chrome shows the native install prompt; iPhone shows a
  simple 3-step sheet. The button hides itself once the app is installed.

## 📲 App install karo (easy steps)

**Android (Chrome):** SurTaal kholo → **⬇ App Install Karo** dabao →
**Install** dabao. Bas, icon home screen par aa jayega.
Agar button se prompt na aaye toh Chrome ke ⋮ menu mein **Install app**
chuno.

**iPhone (Safari):** SurTaal kholo → neeche **Share** button (⬆️) dabao →
**Add to Home Screen** chuno → **Add** dabao. Bas, icon home screen par
aa jayega.

Install ke baad SurTaal asli app ki tarah full-screen khulta hai. Gaane
stream hote hain, isliye internet chahiye.

## 🎼 Where the music comes from (honest note)

SurTaal only plays music from legal sources:

1. **Audius** — independent artists who chose to share/stream their tracks free.
2. **Your own MP3 files** — played locally from your device.
3. **Built-in demo beats** — original loops synthesized in your browser.

It does **not** include Bollywood/film songs or any label catalog, and it does
not rip or re-stream YouTube/YouTube Music. Big commercial songs need licences
from the labels, which a free open-source player cannot include.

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

Plain **HTML + CSS + JavaScript** in a single file (`index.html`), plus a small
service worker (`sw.js`) and `manifest.json` for the installable app.
Demo music is synthesized with the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API);
Audius songs and your own files play through the standard `<audio>` element.

## 🤝 Contributing

Issues and pull requests are welcome — new demo loops, themes, or features.

## 📄 License

[MIT](LICENSE) — free to use, copy, and modify.

---

Made by [Shubham (@Shubhzz07151)](https://github.com/Shubhzz07151) 🎧
