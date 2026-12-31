# AGENTS.md — `tiktok-video-hq` Product Vault Constitution

This repository (`tiktok-video-hq`) is a lightweight, public **Product Vault**. It stores ONLY product folders (`products/<product-slug>/`), lossless 9:16 keyframes, `project.json` v1 configs, and the thin GitHub Actions caller workflow pinned to `syfqrshdn/video-studio-engine@v1`.

## Non-Negotiable Rules
1. **Zero Engine Code Here:** Never add Remotion components, Python cutout scripts, FFmpeg pipelines, theme code, or Web Studio code into this repository. All engine logic belongs strictly in `syfqrshdn/video-studio-engine`.
2. **Smart Track `@v1` Pinning:** `.github/workflows/render.yml` MUST call `syfqrshdn/video-studio-engine/.github/workflows/render-product.yml@v1` (never `@main` unless explicitly testing an unreleased engine feature).
3. **One Product = One Clean Folder:** Every physical product lives under `products/<kebab-case-slug>/` containing:
   - `project.json` (valid against `video-studio-engine` schema v1.0)
   - `slides/` (lossless, text-free 9:16 keyframes keeping physical product details 100% authentic and unaltered)
4. **100% Faceless & TikTok Safe-Zone Clean:** Keyframes must remain text-free, unbranded/faceless, and framed so key product details sit cleanly inside the 1080x1920 TikTok Shop safe zone (avoiding top status tabs, right icon rail, and bottom-left yellow basket / caption area).
5. **Atomic Commits:** When adding or updating a product, commit `project.json` and its keyframes in a single commit so GitHub Actions triggers one clean parallel render run.
6. **Raw MP4 Releases Only:** Finished videos are published automatically to GitHub Releases as raw, direct-download `.mp4` files for iPhone/iPad saving. Never commit rendered `.mp4` files into git history.
