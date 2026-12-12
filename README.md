<p align="center">
  <img src="./.github/assets/banner.webp" alt="meFilm Studio Banner" width="100%" />
</p>
<div align="center">
  <img src="./.github/assets/icon.png" alt="meFilm Studio Icon" width="84" height="84" />
  <h1>meFilm Studio</h1>
  <p><strong>Multi-Track Timeline Video Editor & Lossless Slicer</strong></p>
  <p>ตัดต่อวิดีโอหลายเลเยอร์ Non-Linear, ใส่ Transition และเรนเดอร์ MP4 ด่วน</p>
  <p>
    [![Status](https://img.shields.io/badge/Status-Preview%20Shell%20v1.0.0-f59e0b?style=for-the-badge)](https://mecrafts.vercel.app/mefilm/)
    <a href="https://mecrafts.vercel.app/mefilm/"><img src="https://img.shields.io/badge/Web%20Studio-Open%20App-6366f1?style=for-the-badge&logo=vercel&logoColor=white" alt="Web Studio" /></a>
    <a href="https://github.com/methastrategy/meCraft"><img src="https://img.shields.io/badge/Portal-methastrategy%2FmeCraft-0f172a?style=for-the-badge&logo=github" alt="Portal" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-eab308?style=for-the-badge" alt="MIT License" /></a>
  </p>
</div>

> [!NOTE]
> **Preview Shell:** Currently a UI/UX workbench built on `@mecraft/studio-shell` and `@mecraft/ui-tokens`. Standalone Windows installers are not yet published for this preview studio.

---

## 📌 Overview

Non-linear multi-layer video cutting, transitions, hardware-accelerated MP4 rendering, and clip sequencing.

ตัดต่อวิดีโอ Non-linear หลายเลเยอร์, Transition, เรนเดอร์ MP4 เร่งด้วย Hardware และจัดลำดับ Clip

### ✨ Capabilities

| English | ภาษาไทย |
| :--- | :--- |
| Multi-Track Non-Linear Timeline Slicer | ตัดต่อวิดีโอหลายแทร็กบนไทม์ไลน์อิสระ |
| Lossless Keyframe Trimming Without Re-encode | ตัดซอยคลิปตาม Keyframe โดยไม่เสียคุณภาพ |
| GPU Hardware-Accelerated 4K MP4 Export | เรนเดอร์ 4K MP4 ด้วยฮาร์ดแวร์ GPU |
| Multi-Layer Transitions & Color LUTs | ใส่ทรานซิชันและเกรดสีภาพยนตร์ด้วย LUTs |
| Multi-Audio Track Mixing & Waveforms | ซิงค์แทร็กเสียงหลายช่องสัญญาณ |

- **Supported Formats:** `MP4` · `MOV` · `WEBM` · `MKV` · `WAV` · `AAC`
- **Privacy Standard:** 100% In-Device RAM Execution — zero cloud uploads, zero telemetry.
- **Source repository:** [meFilm](https://github.com/methastrategy/meFilm).

---

## 🛠️ Build & Development

This repository includes the shared workspace packages. Install dependencies from the repository root:

```bash
git clone https://github.com/methastrategy/meFilm.git
cd meFilm
npm install

# Run Web Dev Server
npm run dev

# Typecheck
npm run typecheck
```

---

## 📄 License

Licensed under the **[MIT License](LICENSE)** — Copyright (c) 2026 Metha / methastrategy.
