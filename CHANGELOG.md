# Changelog

## 1.0.0 — 2026-12-26

First release.

- Web app (`app/index.html`): single offline file, drag-and-drop PNG / JPEG / WebP / SVG, canvas encoder (WebP, JPEG, PNG), before/after compare slider, 1:1 zoom, single download and ZIP download, presets Web / Email / SNS / Avatar / ≤ 500 KB / ≤ 1 MB, 3 files a day on the free trial.
- CLI (`bin/crisp-shrink.mjs`): `compress`, `inspect`, `presets`, `watch`, `--status` / `--activate` / `--deactivate`, JSON output, folder recursion (Pro), `--max-kb` target search (Pro), `--strip-meta` (Pro).
- Embedded WebAssembly codecs: mozjpeg (JPEG), libwebp (WebP), squoosh PNG, oxipng, Lanczos3 resize. No native modules, no global install.
- SVG optimizer in pure JavaScript: strips prolog, comments, metadata, Inkscape/Sodipodi data, rounds numbers to 2 decimals, shortens colours, drops default attributes and unreferenced ids.
- PDF: Ghostscript or Python PyMuPDF when on PATH (image resampling), built-in pdf-lib structural pass otherwise.
- GIF and video: ffmpeg palette rebuild / H.264 MP4 encode when ffmpeg is on PATH.
- Local stdio MCP server (`mcp/server.mjs`): `inspect_media`, `compress_image`, `optimize_svg`, `list_presets`; single bundled file; license flags.
- Polar license keys (`CSHR-…`): activate / validate / deactivate, 5 devices per key, 24-hour revalidation cache, 7-day offline grace, mode-0600 `~/.crisp-shrink/license.json`.
- Free tier: 3 files a day, 10 MB per file, `web` and `lossless` presets.
