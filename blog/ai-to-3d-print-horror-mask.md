# From AI Geometry to a 23.3-Hour Wearable 3D Print: Open-Releasing the Demon Skull Mask (`CC BY 4.0`)

**Model:** [`horror mask` on MakerWorld](https://makerworld.com/en/models/2861107-horror-mask#profileId-3192866) · **Creator:** [`moha`](https://makerworld.com/en/@user_749703789) · **License:** [Creative Commons Attribution 4.0 (`CC BY 4.0`)](https://creativecommons.org/licenses/by/4.0/)  
**Studio Context:** [Mewlayer Labs](https://mewlayerlabs.netlify.app/) & [ThinkXYZ Prints](https://thinkxyz.in/)

---

## Why I Built and Shared This

Most of my hands-on work lives at the intersection of **3D printing fabrication** and **AI-assisted digital tooling**. Through my 3D printing studio (**[Mewlayer Labs](https://mewlayerlabs.netlify.app/)**) and custom fabrication service (**[ThinkXYZ Prints](https://thinkxyz.in/)**), I spend much of my time turning digital concepts—wearable masks, decorative lamps, collectibles, and architectural scale models—into reliable physical prints.

Raw AI-generated 3D meshes rarely survive contact with a real FDM print bed: they fail on thin non-manifold shells, bad overhangs, broken normals, and uncomfortable wearable proportions. When I designed the **Demon Skull / Horror Mask**, I pushed it all the way through mesh prep, physical print-farm verification, and community release under **`CC BY 4.0`** so anyone with a desktop printer could download, print, and remix it freely with attribution.

---

## Production Pipeline: AI Concept → Physical Print

```mermaid
flowchart LR
    A[AI Concept & Base Geometry] --> B[Wearable Proportioning & Ergonomics\nEye Relief + Shell Thickness]
    B --> C[Mesh Repair & Slicing Prep\nManifold Check + Support Orientation]
    C --> D[Print Farm Validation\n0.16mm Layer · 2 Walls · 15% Infill]
    D --> E[Public CC BY 4.0 Release\nMakerWorld Verified 3MF Profile]
```

### Verified Print Profile Specifications
| Parameter | Setting | Why It Matters |
| :--- | :--- | :--- |
| **Layer Height** | `0.16 mm` | Preserves sharp horn ridges, brow contours, and dental detail without excessive print time. |
| **Wall Loops** | `2 walls` | Balances structural rigidity for wearable handling with lightweight comfort. |
| **Infill** | `15%` | Keeps filament mass practical (`338 g` PLA) while supporting curved skull overhangs. |
| **Build Layout** | `1 plate` (`23.3 h`) | Single-plate print profile tested across Bambu Lab ecosystems (`A1`, `P1P`, `P1S`, `X1`, `X1 Carbon`, and newer series). |

---

## Community Traction & Real-World Prints

Since releasing the model on **2026-05-29**, real makers around the community have downloaded, saved, and physically printed it:

- **247 Collects / Bookmarks**
- **69 Downloads**
- **28 Verified Prints**
- **64 Likes**
- **5.0 / 5.0 Print Profile Rating** across community print reviews (including maker photos of completed physical prints)

View the model, print profile, and community make photos directly at:  
👉 **https://makerworld.com/en/models/2861107-horror-mask#profileId-3192866**

---

## Connecting 3D Fabrication With Open-Source Software

The same workflow challenges I hit running a print farm and experimental design studio drove the software tools I recently open-sourced under MIT on [`github.com/MaximuZbot`](https://github.com/MaximuZbot):

- **[`website-extractor`](https://github.com/MaximuZbot/website-extractor)** — Playwright + OCR desktop tool for archiving structured site data, assets, and design specs.
- **[`philono-ocr-yolo`](https://github.com/MaximuZbot/philono-ocr-yolo)** — Browser-native ONNX Runtime Web + Tesseract.js computer-vision extraction pipeline.
- **[`workpulse-tracker`](https://github.com/MaximuZbot/workpulse-tracker)** — Local-first Windows telemetry & project tracking in FastAPI + SQLite WAL.
- **[`ai-video-studio`](https://github.com/MaximuZbot/ai-video-studio)** — Programmatic Remotion 4 + GLSL + FFmpeg audio/video studio used to produce product reels and explainers.
- **[`ops-companion`](https://github.com/MaximuZbot/ops-companion)** — Local-first operational memory and follow-up assistant for custom orders and studio workflows.

### What's Next
I am expanding my **Mewlayer Labs** fabrication pipeline (`CC BY 4.0` 3D print releases + custom lamps/masks/collectibles) alongside open-source automation utilities for mesh prep, studio media generation, and order-ops tooling.
