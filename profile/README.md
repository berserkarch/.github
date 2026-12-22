# 🩸 Berserk Arch

[![Berserk Arch](https://img.shields.io/badge/Berserk%20Arch-282a36?style=for-the-badge&logo=arch-linux&logoColor=blue)](https://berserkarch.org)
[![License](https://img.shields.io/badge/license-GPLv3-blue)](https://www.gnu.org/licenses/gpl-3.0.en.html)
[![ISO Release](https://img.shields.io/badge/ISO-Stable_Release-success)](https://berserkarch.org/download)
[![Downloads (SourceForge)](https://img.shields.io/sourceforge/dt/berserkarch.svg)](https://sourceforge.net/projects/berserkarch/files/latest/download)
[![Discord](https://img.shields.io/discord/1583544636150915105?logo=discord&logoColor=white&label=Discord&color=5865F2)](https://discord.gg/EmY4x2WHf8)
[![Subreddit](https://img.shields.io/reddit/subreddit-subscribers/BerserkArch?style=social)](https://reddit.com/r/BerserkArch)

**Berserk Arch** is a bleeding-edge, security-focused, performance-tuned Arch Linux-based operating system crafted for hackers, developers, and technical users. It ships a modular desktop environment selection, its own TUI installer (`falconia`), desktop shell (`berserker`) and tuned kernel, its default package manager for the system, the AUR and security tools (`berserk`), signed package infrastructure, and a minimal-by-design base — giving you full control from the first boot.

> ⚠️ **This is not a beginner-friendly distro.** You are expected to know your way around Linux.

---

## SourceForge

<img src="https://sourceforge.net/cdn/syndication/badge_img/3928536/oss-users-love-us-white?&r=https://sourceforge.net/p/berserkarch/admin/files-sf/badges" width="125" /><img src="https://sourceforge.net/cdn/syndication/badge_img/3928536/oss-rising-star-white?achievement=oss-rising-star&r=https://sourceforge.net/p/berserkarch/admin/files-sf/badges" width="125" />

---

## 🧩 What's Inside

### 🖥️ Desktop Profiles

Six pre-configured desktop environments — pick what fits your workflow:

| Profile | Notes |
|---------|-------|
| **DWM** | X11 tiling WM |
| **Hyprland** | Wayland-native, composited, fast, with the Berserker shell |
| **i3wm** | X11 tiling, battle-tested, with the Berserker shell |
| **XFCE4** | Solid GTK desktop with the Berserker shell |
| **GNOME** | Full GNOME shell |
| **KDE Plasma** | Full KDE stack |

---

### 🦅 `falconia` — The Installer

A single-binary TUI installer, run straight from the live ISO:

- Guided or manual partitioning, ext4 / btrfs / xfs, full-disk LUKS encryption
- GRUB or systemd-boot, Windows dual-boot detection
- Automatic hardware setup: CPU microcode, NVIDIA, Broadcom Wi-Fi, VM guest tools, and a desktop recommended for your machine
- `berserk-kernel` by default, with the stock kernel as a fallback
- **Resumable**: a failed install picks up from the failed step with `--resume`, even after a reboot
- `--dry-run` walks the whole install without touching a disk

```sh
sudo falconia
```

> See: [`berserkarch/falconia`](https://github.com/berserkarch/falconia)

### 🧠 `berserker` — Desktop Shell

The Berserk Arch desktop shell, built on Quickshell: bar, dock, dashboard, launcher, notifications and lockscreen in one. It runs the XFCE, i3 and Hyprland editions, and X11 is a first-class target, not an afterthought.

> See: [`berserkarch/berserker`](https://github.com/berserkarch/berserker)

---

### 🛠️ `berserk` — Package Manager

The default package manager for Berserk Arch. `berserk` manages the system, the AUR and your entire hacking toolkit from a single command — always pulling from original sources, always latest:

- **Multi-backend**: installs via `go`, `cargo`, `pipx`, `npm`, `gem`, `pacman`, and GitHub releases
- **Fallback**: anything outside the catalog comes from pacman's repos, then the AUR (always asks first)
- **Full updates**: `berserk update` covers news, the system, the AUR and your tools
- **Profiles**: install entire toolkits by use case (OSCP loadout, AD attacks, web, recon, post-exploitation...)
- **Categories**: fine-grained tagging for targeted installs
- **Docker catalog**: run pre-configured containers (Kali CLI, Tor Browser, etc.) without managing image names
- **Extensible**: the full YAML catalog is yours to fork, extend, and customize

```sh
berserk doctor                        # verify all backends
berserk sync                          # pull latest catalog
berserk list -p                       # list all profiles
berserk install --profile ad-attacks  # install a full profile
berserk install nuclei naabu          # install specific tools
berserk search bloodhound             # search the catalog
berserk run kali-cli                  # run a Docker container
berserk update                        # update the system and your tools
```

> `berserk` also installs standalone on any **Arch-based** system. (v0.2.7 was the last release for Kali, Parrot and Debian.)  
> See: [`thehackersbrain/berserk`](https://github.com/thehackersbrain/berserk)

### 📦 Package Mirrors

Four signed repos on top of the full Arch ecosystem:

- `berserkarch-core` — core distro packages
- `berserkarch-extra` — extended tooling and utilities
- `berserkarch-aur` — curated AUR packages, pre-built
- `berserkarch-kernel` — `berserk-kernel`: CachyOS base with BORE + sched-ext and Berserk tuning

The first three are served from `packages.berserkarch.org` (Cloudflare R2), with GitLab and GitHub as fallback mirrors; the kernel from `kernels.berserkarch.org`.

Using the repos on another Arch system: the [`berserkarch-core` README](https://github.com/berserkarch/berserkarch-core) has the key and `pacman.conf` setup.

---

## 🚀 Get Started

### 1. Download the ISO

| Mirror | Link |
|--------|------|
| 🔗 Direct | [berserkarch.org/download](https://berserkarch.org/download) |
| 📦 SourceForge | [sourceforge.net/projects/berserkarch](https://sourceforge.net/projects/berserkarch/files/) |
| ☁️ Google Drive | [Drive folder](https://drive.google.com/drive/folders/14sOpnU4iMUeivxWvj9rvctVFgGUbXiAq) |
| 🌊 Torrent | [berserkarch.org/torrent](https://berserkarch.org/torrent) |

Always verify with `.sig` or `sha256sum` before flashing.

---

## 📚 Documentation

Everything lives at *[berserkarch.org/wiki](https://berserkarch.org/wiki)*:

- [Installing the System](https://berserkarch.org/wiki/installation/install/)
- [berserk Package Manager](https://github.com/thehackersbrain/berserk)
- [Docker Containers](https://berserkarch.org/wiki/containers/docker/)
- Keyboard Shortcuts: [Berserker (XFCE, i3, Hyprland)](https://berserkarch.org/wiki/keyboard-shortcuts/berserker-keybinds/) · [i3wm](https://berserkarch.org/wiki/keyboard-shortcuts/i3wm-keybinds/) · [Hyprland](https://berserkarch.org/wiki/keyboard-shortcuts/hyprland-keybinds/) · [DWM](https://berserkarch.org/wiki/keyboard-shortcuts/dwm-keybinds/)
- [Changelogs](https://berserkarch.org/wiki/changelog)

---

## 🤝 Contribute

- **Tools**: add entries to the [berserk-repo](https://github.com/berserkarch/berserk-repo) catalog YAML — profiles, categories, installers, Docker containers
- **Packages**: help test and maintain `berserkarch-core`, `berserkarch-aur`, `berserkarch-extra`
- **Docs**: write guides, post configs, document use-cases on the wiki
- **Bug reports**: GitHub issues on the app's repo ([falconia](https://github.com/berserkarch/falconia/issues), [berserker](https://github.com/berserkarch/berserker/issues), ...), [berserkarch-core](https://github.com/berserkarch/berserkarch-core/issues) for packages and the ISO, or [r/BerserkArch](https://reddit.com/r/BerserkArch)

---

## 🌐 Links

| | |
|-|-|
| 🔗 Website | [berserkarch.org](https://berserkarch.org) |
| 📖 Wiki | [berserkarch.org/wiki](https://berserkarch.org/wiki) |
| 🗨️ Subreddit | [r/BerserkArch](https://reddit.com/r/BerserkArch) |
| 🧑‍💻 GitLab | [gitlab.com/berserkarch](https://gitlab.com/berserkarch) |
| 🐙 GitHub | [github.com/berserkarch](https://github.com/berserkarch) |
| 🐦 X (Twitter) | [@thehackersbrain](https://x.com/thehackersbrain) |

---

## 🩸 Final Note

Berserk Arch is not designed to be easy.  
It's designed to make **you** powerful.

> **Built by a hacker, for hackers.**
