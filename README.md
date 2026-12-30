<div align="center">

# ototunetake

**A calm terminal player for practicing Japanese shadowing with the audio already inside your Anki collection.**

[![Download Latest](https://img.shields.io/badge/Download-Latest_Release-89b4fa?style=for-the-badge&logo=github&logoColor=1e1e2e)](https://github.com/Praveensenpai/ototunetake/releases/latest)
[![Quick Start](https://img.shields.io/badge/Quick_Start-Install-a6e3a1?style=for-the-badge&logo=linux&logoColor=1e1e2e)](#quick-start)
[![Usage](https://img.shields.io/badge/Usage-Commands-cba6f7?style=for-the-badge&logo=gnubash&logoColor=1e1e2e)](#usage)
[![Report Issue](https://img.shields.io/badge/Support-Issues-f38ba8?style=for-the-badge&logo=github&logoColor=1e1e2e)](https://github.com/Praveensenpai/ototunetake/issues)

![Release](https://img.shields.io/github/v/release/Praveensenpai/ototunetake?style=flat-square&color=cba6f7)
![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-89b4fa?style=flat-square)

</div>

---

## <img src="https://api.iconify.design/lucide/play-circle.svg?color=%23cba6f7" width="18" height="18" align="absmiddle" /> Showcase

<div align="center">
  <img src="assets/demo.gif" alt="ototunetake demo" width="820" />
</div>

---

## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%23cba6f7" width="18" height="18" align="absmiddle" /> Features

| | Feature | What it does |
| :---: | :--- | :--- |
| <img src="https://api.iconify.design/lucide/headphones.svg?color=%2389b4fa" width="16" height="16" /> | **Three Practice Modes** | Switch between Shadow, Echo (repeat after me), and Listen anytime. |
| <img src="https://api.iconify.design/lucide/lock.svg?color=%23a6e3a1" width="16" height="16" /> | **Read-Only on Anki** | Never changes your card schedules, ease, or review history. |
| <img src="https://api.iconify.design/lucide/eye-off.svg?color=%23f9e2af" width="16" height="16" /> | **Audio First** | Keeps text hidden until you toggle Japanese, readings, or English. |
| <img src="https://api.iconify.design/lucide/list-music.svg?color=%23cba6f7" width="16" height="16" /> | **Smart Playlists** | Filter by Mature, Young, deck, or tag, and search sentences live. |
| <img src="https://api.iconify.design/lucide/bookmark.svg?color=%2389b4fa" width="16" height="16" /> | **Picks Up Where You Left Off** | Remembers your playlist, position, volume, and daily practice count. |

---

## <img src="https://api.iconify.design/lucide/download.svg?color=%2389b4fa" width="18" height="18" align="absmiddle" /> Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/Praveensenpai/ototunetake/main/install.sh | bash
```

Update anytime:

```bash
ototunetake update
```

<details>
<summary>Build from source</summary>

```bash
git clone https://github.com/Praveensenpai/ototunetake.git
cd ototunetake && cargo build --release
install -Dm 755 target/release/ototunetake ~/.local/bin/ototunetake
```

</details>

---

## <img src="https://api.iconify.design/lucide/terminal.svg?color=%23a6e3a1" width="18" height="18" align="absmiddle" /> Usage

```bash
ototunetake                         # Auto-find your Anki collection
ototunetake --mode listen           # Start in continuous listening mode
ototunetake --mature --shuffle      # Shuffle mature cards only
ototunetake --deck "Japanese"       # Practice one deck
```

Keys: `Space` play/pause, `1-5` reps, `m` mode, `[` `]` gap, `t` text, `f` reading, `e` English, `P` playlists, `/` search, `q` quit.

---

## License

MIT License · [Praveensenpai](https://github.com/Praveensenpai)
