<div align="center">

# Contask

**A calm spatial task desk.**<br>
Cards with tasks on one desk, frames that group them, connections between them,<br>
an inbox for catching thoughts, and a board by date, type or card.

[![Latest release](https://img.shields.io/github/v/release/yuvalperry43/contask-releases?label=latest&color=3b82f6)](https://github.com/yuvalperry43/contask-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/yuvalperry43/contask-releases/total?color=10b981)](https://github.com/yuvalperry43/contask-releases/releases)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux-lightgrey)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/desk-dark.png">
  <img src="assets/desk-light.png" alt="The Contask desk: cards with tasks, frames and connections, with the inbox at the left">
</picture>

</div>

## Download

| Platform | Get it | Notes |
|---|---|---|
| **macOS** (Apple silicon) | [`.dmg`](https://github.com/yuvalperry43/contask-releases/releases/latest) | Open it and drag Contask to Applications |
| **Linux** (x86-64) | [`.AppImage`](https://github.com/yuvalperry43/contask-releases/releases/latest) · [`.deb`](https://github.com/yuvalperry43/contask-releases/releases/latest) | AppImage runs anywhere; `.deb` for Debian and Ubuntu |
| **Windows** | Coming | |
| **Android** | Coming | |
| **iPhone** | Coming | |

All files are on the [latest release](https://github.com/yuvalperry43/contask-releases/releases/latest) page,
with what's new in that version.

### First launch on a Mac

Contask isn't signed by Apple yet, so macOS asks before opening it the first time. Right-click Contask in
Applications › **Open** › **Open**. Or, in Terminal:

```sh
xattr -dr com.apple.quarantine /Applications/Contask.app
```

### Linux

```sh
chmod +x Contask_*.AppImage && ./Contask_*.AppImage
# or
sudo apt install ./Contask_*_amd64.deb
```

## Updates

Contask updates itself. A little after it opens it checks this page for a new version, downloads it quietly and
starts it the next time it opens. **Settings › Updates** shows what's happening, checks by hand, or turns it off.

## Your desks, your devices

<table>
<tr>
<td width="62%"><img src="assets/board-dark.png" alt="The board, grouped by when tasks are due"></td>
<td width="38%"><img src="assets/phone-inbox.png" alt="The phone app's inbox"></td>
</tr>
</table>

- **Local first.** Each desk is a file on your computer: `~/Library/Application Support/Contask` on a Mac,
  `~/.local/share/contask` on Linux. Daily backups are kept for 14 days; Settings › Backup exports everything as
  JSON.
- **No account.** Pair another computer or a phone with a one-time code from Settings › Desks & devices.
- **End-to-end encrypted sync.** Devices sync through a small relay that only holds sealed data: each field is
  encrypted (AES-256-GCM) with a key that only your devices have. The relay sees ids, sizes and timing, never
  names, notes or any other content.
- **Works offline.** Every device keeps the whole desk and catches up when it's back online.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/yuvalperry43/contask-releases/issues/new/choose).
For a bug, the version (Settings › Updates) and your OS help a lot.

---

<sub>This repository holds Contask's releases; installed apps update from it. The source is developed separately.</sub>
