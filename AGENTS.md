# SlickOS Website — Agent Guide

Read `DESIGN_SYSTEM.md` and `tokens.css` before writing any UI or styles.

## What is SlickOS?

SlickOS is an independent `x86_64` Linux distribution built around `systemd`, `Wayfire` (Wayland), and a cohesive suite of native **Rust + GTK4** desktop applications. It is **not** an Ubuntu or Arch reskin — its goal is a lightweight, fast, user-friendly desktop with a unified macOS-inspired **Dark Glass** aesthetic.

- **Organization:** `https://github.com/slick-os`
- **Main repo:** `https://github.com/slick-os/slickos`
- **Package repo:** `https://repo.slickos.org` (`.ynk` packages + `repo.json`)
- **Website domain:** `https://slickos.org`
- **Logo asset:** `assets/logo.png`

## Core Native Ecosystem (Rust + GTK4)

Highlight these real, implemented components on the site:

- **`yoink`** — custom fast package manager written in Rust, pulling `.ynk` packages from `repo.slickos.org`.
- **`slick-shell` & `slick-lock`** — Wayland bottom bar, app launcher, Quick Settings / Control Center, desktop, and unified greeter/lockscreen.
- **`slick-files` & `slick-portal`** — native file manager with thumbnail previews and built-in XDG `FileChooser` portal for Flatpak apps.
- **`slick-store`** — Flatpak / Flathub GUI app store.
- **`slick-settings`** — native system settings (Network, Bluetooth, Sound, Power, Appearance, About).
- **`slick-notify`** — native D-Bus notification daemon with progress-bar OSD for volume and brightness.
- **`slick-shot`** — native `zwlr-screencopy` screenshot tool (region selection & full screen, clipboard + notification).
- **`slick-media`** — native viewer for images, animated GIFs (with drag-to-pan), and videos.
- **`slick-idle`** — native Wayland idle DPMS, auto-lock, and `systemd-logind` sleep handler.
- **`slick-theme`** — shared GTK4 theme engine supporting Dark Glass, Light, Catppuccin Mocha, Nord, Gruvbox, and custom `~/.config/slickos/themes/*.css`.
- **`slick-install` / `slick-install-gui`** — native CLI and GTK4 graphical installer.

## Visual & Copy Guidelines

- Strictly use the Dark Glass palette and components defined in `DESIGN_SYSTEM.md` and `tokens.css` (`#0b1120` canvas, `rgba(15, 23, 42, 0.78)` frosted glass, `#38bdf8` accent, `22px` card radius, `999px` pill buttons).
- Keep copy concise, technical-yet-accessible, and honest — do not invent unimplemented features or generic marketing buzzwords.
