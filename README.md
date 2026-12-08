<div align="center">

# Contask

**A calm spatial task desk.**<br>
Cards with tasks on one desk, frames that group them, connections between them,<br>
an inbox for catching thoughts, and a board by date, type or card.

[![Latest release](https://img.shields.io/github/v/release/yuvalperry43/contask-releases?label=latest&color=3b82f6)](https://github.com/yuvalperry43/contask-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/yuvalperry43/contask-releases/total?color=10b981)](https://github.com/yuvalperry43/contask-releases/releases)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows%20%7C%20Android%20%7C%20iPhone-lightgrey)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/desk-dark.png">
  <img src="assets/desk-light.png" alt="The Contask desk: cards with tasks, frames and connections, with the inbox at the left">
</picture>

</div>

> **Status:** early and moving fast, with frequent releases. Your desks carry over from version to version.

## What it does

Contask is a desk for the things you're working on: lay them out where you can see them, catch new thoughts
without stopping, and sort them when you're ready.

<p align="center"><img src="assets/catch-and-sort.gif" width="820" alt="Catching a thought in the sidebar, then dragging it onto a card, where it becomes a task"></p>

- **Cards on a desk.** Each card holds its tasks, notes and links. Drag cards where they make sense to you,
  group them in **frames**, and draw **connections** between them.
- **Catch, then sort.** Press **N** anywhere to catch a thought into the **inbox**. Later, drag it onto a card
  and it becomes a task, or let Contask suggest where it fits.
- **Ideate, then Organise.** Ideate clears the screen so you can pour ideas out, one card per Enter;
  Organise is where you arrange, frame and sort them.
- **Board.** The same tasks in columns by when they're due (with *Overdue* and *Done this week*), by type, or by
  card. Drag between columns to reschedule.
- **Keyboard first.** Nearly everything has a key; press **?** for the sheet.
- **Links that read well.** Notion pages, GitHub and GitLab issues, pull and merge requests show as tidy chips on
  their task.

## Download

| Platform | Get it | Notes |
|---|---|---|
| **macOS** (Apple silicon) | [`.dmg`](https://github.com/yuvalperry43/contask-releases/releases/latest) | Open it and drag Contask to Applications |
| **Linux** (x86-64) | [`.AppImage`](https://github.com/yuvalperry43/contask-releases/releases/latest) · [`.deb`](https://github.com/yuvalperry43/contask-releases/releases/latest) | AppImage runs anywhere; `.deb` for Debian and Ubuntu |
| **Windows** (x64) | [`-setup.exe`](https://github.com/yuvalperry43/contask-releases/releases/latest) | Run it; it installs for you only, no administrator needed |
| **Android** | [contask.online/phone/](https://contask.online/phone/) in Chrome | Pair it from Settings › Desks & devices › *Add a device…* on your computer, then Chrome's menu › *Install app* |
| **iPhone** | [contask.online/phone/](https://contask.online/phone/) in Safari | Pair it the same way, then Share › *Add to Home Screen* |

All files are on the [latest release](https://github.com/yuvalperry43/contask-releases/releases/latest) page,
with what's new in that version.

**Requirements:** macOS 11 or newer on Apple silicon (M1 or later; Intel Macs aren't supported yet). Linux
x86-64 with glibc 2.35 or newer, such as Ubuntu 22.04 or Debian 12. Windows 10 or 11, 64-bit. Phones: a
recent Chrome on Android or Safari on iPhone.

### First launch on a Mac

Contask isn't signed by Apple yet, so macOS asks before opening it the first time. Right-click Contask in
Applications › **Open** › **Open**. Or, in Terminal:

```sh
xattr -dr com.apple.quarantine /Applications/Contask.app
```

### First launch on Windows

Contask isn't signed by Microsoft yet, so Windows SmartScreen may say it doesn't recognise the installer. Click
**More info** › **Run anyway**.

### Linux

```sh
chmod +x Contask_*.AppImage && ./Contask_*.AppImage
# or
sudo apt install ./Contask_*_amd64.deb
```

## Updates

Contask updates itself. A little after it opens it checks this page for a new version, downloads it quietly and
starts it the next time it opens (on Windows, when you click **Restart**). **Settings › Updates** shows what's happening, checks by hand, or turns it off.

## Your desks, your devices

<table>
<tr>
<td width="62%"><img src="assets/board-dark.png" alt="The board, grouped by when tasks are due"></td>
<td width="38%"><img src="assets/phone-inbox.png" alt="The phone app's inbox"></td>
</tr>
</table>

- **Local first.** Each desk is a file on your computer: `~/Library/Application Support/Contask` on a Mac,
  `~/.local/share/contask` on Linux, `%APPDATA%\Contask` on Windows. Daily backups are kept for 14 days; Settings › Backup
  exports everything as JSON. A phone keeps its desk in the browser's storage, and can save a backup too.
- **No account.** Pair another computer or a phone with a one-time code from Settings › Desks & devices.
- **End-to-end encrypted sync.** Devices sync through a small relay that only holds sealed data: each field is
  encrypted (AES-256-GCM) with a key that only your devices have. The relay sees ids, sizes and timing, never
  names, notes or any other content.
- **Works offline.** Every device keeps the whole desk and catches up when it's back online.

## FAQ

**Is it free?** Yes, Contask is free to use.

**Is it open source?** Not yet: this repository holds the releases, and the source is developed privately for
now.

**Can I get my data out?** Yes. Settings › Backup › *Export…* saves everything as one JSON file, and each desk is
a plain SQLite file on your computer.

**Does it work offline?** Yes, fully. Every device keeps the whole desk and syncs when it's back online.

**What happens if I lose my phone?** Remove it from Settings › Desks & devices on another device, and the relay
refuses it from then on. Your desk stays on your other devices.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/yuvalperry43/contask-releases/issues/new/choose).
For a bug, the version (Settings › Updates) and your OS help a lot.

---

<sub>This repository holds Contask's releases; installed apps update from it. The source is developed separately.</sub>
