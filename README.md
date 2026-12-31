<div align="center">
  <img src="assets/icon-rounded.png" width="96" alt="Tick Icon" />
  <h1>Tick</h1>
  <p><strong>Clean, zero-flicker Lock Screen clock customizer for iOS 12+ with iOS 26-style live on-screen editing and wallpaper blur.</strong></p>
  <p><code>v1.0.0</code> &nbsp;·&nbsp; <code>iOS 12.0–14.x</code> &nbsp;·&nbsp; <code>arm64 (rootful)</code> &nbsp;·&nbsp; <code>Free</code></p>
  <p>
    <a href="https://tenchiift.github.io/">Add Repo (Free)</a> &nbsp;·&nbsp;
    <a href="https://tenchiift.github.io/depictions/tick.html">Depiction</a> &nbsp;·&nbsp;
    <a href="assets/showcase.mp4">Demo Video (MP4)</a> &nbsp;·&nbsp;
    <a href="mailto:akmalizzat160@gmail.com">Support</a>
  </p>
</div>

<div align="center">
  <img src="assets/showcase.gif" width="320" alt="Tick Live Editor Demo" />
</div>

## Screenshots

<table>
  <tr>
    <td align="center" width="33%"><img src="poster/01-hero.jpg" alt="Tick — Big Time. Zero Flicker." /></td>
    <td align="center" width="33%"><img src="poster/02-editor.jpg" alt="Tick — Edit Live Without Respring." /></td>
    <td align="center" width="33%"><img src="poster/03-drag-pip.jpg" alt="Tick — Resize & Tuck Away." /></td>
  </tr>
</table>

## Install (Free)

Add my APT repository to **Sileo**, **Cydia**, or **Zebra**:

```text
https://tenchiift.github.io/
```

- [Add to Sileo](sileo://source/https://tenchiift.github.io/)
- [Add to Cydia](cydia://url/https://cydia.saurik.com/api/share#?source=https://tenchiift.github.io/)
- [Add to Zebra](zbra://sources/add/https://tenchiift.github.io/)

> Note: This repository is a **public showcase only** (no source code or `.deb` hosted here). Install **Tick** directly from `https://tenchiift.github.io/`.

## Features

- **Triple-tap the Lock Screen clock** to enter Live Edit Mode (locks swipe-up unlock & scrolling while editing).
- **Full-width draggable panel** with **PiP-style hide** — swipe left/right to tuck it into an edge tab while customizing.
- **iOS 26-style drag-to-resize & pinch-to-resize** via the bottom pill handle on the dashed selection box (capped at half-screen / `260pt`).
- **7 font styles** with Eastern & Urdu numeral variants, **8 color swatches**, automatic drop shadow for light colors, and **Alpha** slider.
- **Shortform date (`Tue 9 Jan`)** above the clock with **Bold** toggle, **Date-Clock Gap** slider (`-12pt` to `+40pt`), and **Left / Center / Right** alignment.
- **Wallpaper Blur slider (`0–100%`)** placed strictly behind the clock (zero GPU cost at `0%`).
- Automatically hides the charging subtitle (`"XX% Charged"`).
- Clean **Axon & notification clearance** with zero flickering.

## Compatibility

- Tested on **iPhone 5s — iOS 12.5.8** (supports iOS 12.0–14.x, `arm64`, rootful `iphoneos-arm`)
- Depends on `mobilesubstrate` / `ellekit`, `preferenceloader`, `firmware (>= 12.0)`
- Optimized for legacy A7 / 1GB RAM devices (early-return dirty checks, cached legibility settings, cached date strings, lazy font loading).

## Settings

Configure everything live without respringing under **Settings → Tick**.

---

<p align="center">© 2026 <strong>tenchiift</strong>. All rights reserved.</p>
