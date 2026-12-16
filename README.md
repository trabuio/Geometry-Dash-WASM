<div align="center">

# Geometry Dash WASM

**Geometry Dash 2.2091 in your browser. No install, no launcher, just open and play.**

![Version](https://img.shields.io/badge/GD-2.2091-7ee787?style=for-the-badge&labelColor=0d1117)
![WebAssembly](https://img.shields.io/badge/WebAssembly-JSPI-654ff0?style=for-the-badge&logo=webassembly&logoColor=white&labelColor=0d1117)
![Platforms](https://img.shields.io/badge/Desktop%20%7C%20Android%20%7C%20Tablet-supported-58a6ff?style=for-the-badge&labelColor=0d1117)
![Offline](https://img.shields.io/badge/Offline-after%20first%20load-e3b341?style=for-the-badge&labelColor=0d1117)

<img width="860" alt="In-game screenshot" src="https://github.com/user-attachments/assets/081fad5c-7e96-46fe-981a-7f54fb62e6df" />

</div>

---

## ⚡ Features

| | |
|---|---|
| 🎮 **Full game** | Main levels, online levels, editor, icons and custom songs |
| 💾 **Auto-save** | Progress is stored in your browser and saved automatically |
| 📴 **Offline** | Plays without internet once the game has loaded once |
| 📱 **Touch ready** | On-screen keyboard, pause and Tab buttons on phones and tablets |
| 🖥️ **Terminal loader** | Clean boot screen with live progress, timings and log |
| 🧩 **Tablet layout** | iPad and Android tablets detected properly, buttons sized for touch |
| 🔄 **Rotate prompt** | Tells you to turn your device sideways when held upright |
| ⚙️ **Tunable** | URL options for resolution, performance stats and debugging |

---

## 🚀 Quick start

**Run it locally**

```bash
git clone https://github.com/trabuio/Geometry-Dash-WASM.git
cd Geometry-Dash-WASM
python -m http.server 8787
```

Then open **http://localhost:8787**.

**Or just download `index.html`** and open it in your browser while online. After the first full load it works offline.

> The first load downloads about 425 MB of game data. After that it comes from the browser cache and boots in seconds.

---

## 🌐 Browser support

| Browser | Status |
|---|---|
| Chrome / Edge (137+) | ✅ Supported |
| Brave, Opera, other Chromium | ✅ Should work |
| Firefox | ⚠️ Needs JSPI support |
| Safari, all iOS browsers | ❌ No JSPI yet |

The game needs **WebAssembly JSPI** and **WebGL2**. Every browser on iPhone and iPad uses Safari's engine, so iOS can't run it until Safari ships JSPI. The page tells you this instead of failing quietly.

---

## 🎛️ URL options

Add these to the end of the address, e.g. `http://localhost:8787/?res=low&perf`

| Option | Does |
|---|---|
| `?res=low` / `med` / `high` | Render resolution. Try `low` first if it lags |
| `?res=0.5` | Custom scale from `0.25` to `1` |
| `?perf` | FPS, frame time, input delay and memory overlay |
| `?aa=1` | Turn antialiasing back on |
| `?noauto` | Disable autosave |
| `?jobs=4` | Worker threads, `1` to `8` (default `2`) |
| `?debug` | On-screen console and verbose logging |
| `?sw=0` | Don't register the offline service worker |
| `?noscramjet` | Skip the Scramjet network layer |
| `?noescfix` | Disable the Esc-on-level-complete crash fix |
| `?proxy=<url>` | Pick a server from the built-in proxy list |

---

## 📱 Mobile & tablet

- Runs **landscape only**. Turn your device sideways.
- **⌨** opens the system keyboard for search bars, level names and login.
- **⏸** pauses during a level.
- **Tab** opens the tools menu (export, import, clear cache).
- Safe areas, notches and the collapsing URL bar are handled, and pull-to-refresh is off.
- On 4:3 screens like the iPad, buttons sit above the game instead of on top of it.

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Blank screen | Hard refresh with `Ctrl + F5` |
| Stuck loading | Check your connection and reload |
| Laggy | Add `?res=low` |
| Won't start offline | Load it once fully while online, in the same browser |
| Lost progress | Progress is per browser and per address. Use **Tab → Export** to back it up |

Found a bug? [Open an issue](https://github.com/trabuio/Geometry-Dash-WASM/issues/new?template=bug-report.yml) and add a screenshot if it's visual.

---

## 📁 Project layout

```
index.html   loader, UI, touch controls, networking
sw.js        offline service worker
.github/     issue templates and CI checks
```

---

<div align="center">

**Modded by [trabuio](https://github.com/trabuio)**

<sub>Based on the Geometry Dash Webport by Bog and Ale7208. Geometry Dash © RobTop Games. Unofficial and not affiliated with or endorsed by RobTop Games. Buy the original game to support it.</sub>

</div>
