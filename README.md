# `tiktok-video-hq` — Product Vault

Lightweight, public **Product Vault** connected to the reusable 60fps TikTok Shop rendering engine at [`syfqrshdn/video-studio-engine@v1`](https://github.com/syfqrshdn/video-studio-engine).

## Quick Links

- **iPhone / iPad Web Studio PWA:** https://syfqrshdn.github.io/video-studio-engine/
- **Download Finished MP4s (GitHub Releases):** https://github.com/syfqrshdn/tiktok-video-hq/releases

---

## Folder Convention

Each physical product lives in its own kebab-case folder under `products/`:

```text
products/
└── <product-slug>/
    ├── project.json       # Valid against video-studio-engine schema v1.0
    └── slides/            # Lossless, text-free 9:16 keyframes (1080x1920)
        ├── 01-hero.png
        ├── 02-callouts.png
        └── ...
```

Use [`templates/project.template.json`](templates/project.template.json) as a universal v1.0 starting point covering all five modular layouts (`hero_hook`, `callout_pointers`, `comparison_split`, `spec_pills`, `outro`).

---

## How to Trigger a Render

### 1. Push via Web Studio PWA (Recommended)
1. Open the [Web Studio PWA](https://syfqrshdn.github.io/video-studio-engine/) on iPhone, iPad, or desktop and connect this repository (`syfqrshdn/tiktok-video-hq`).
2. Upload text-free 9:16 keyframes and edit copy, theme, motion preset, and layout settings.
3. Tap **Push & Render** to create a single atomic commit under `products/<product-slug>/` on `main`.
4. GitHub Actions automatically runs **Render Product Videos** via `syfqrshdn/video-studio-engine/.github/workflows/render-product.yml@v1` and publishes raw direct-download `.mp4` files to [GitHub Releases](https://github.com/syfqrshdn/tiktok-video-hq/releases).

### 2. Manual Re-Render (`workflow_dispatch`)
1. Go to **Actions → Render Product Videos → Run workflow**.
2. Enter `product_slug` (e.g. `my-product-slug`) and optionally pick `render_mode_override` (`draft` or `final`; leave blank to use `project.json`).
3. Click **Run workflow** and download the resulting raw `.mp4` files from [GitHub Releases](https://github.com/syfqrshdn/tiktok-video-hq/releases).

---

## Vault Rules

See [`AGENTS.md`](AGENTS.md) for the Product Vault Constitution (zero engine code in this repo, `@v1` Smart Track pinning, TikTok Shop safe-zone compliance, atomic commits, and raw MP4 Releases only).