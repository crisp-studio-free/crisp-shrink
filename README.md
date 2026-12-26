# Crisp Shrink

**Zero-upload media compressor for your own machine — a single-file web app, a Node CLI and a local stdio MCP server.**

Version 1.0.0 · CS Crisp Studio

[![Crisp Shrink — measured on the 1.0.0 build](assets/card.png)](https://crisp-studio-free.github.io/crisp-shrink/)

Files are decoded, re-encoded and written locally. Nothing is sent to any server: no accounts, no telemetry, no server logs.

- **Try the free web app:** https://crisp-studio-free.github.io/crisp-shrink/ (or download [`app/index.html`](app/index.html) and open it in any browser, offline)
- **Pro — US$29 one-time, lifetime, up to 5 devices:** https://buy.polar.sh/polar_cl_g87fihRVx2rSi1ccVBp4MAlq6Vd65nrPklpsc2gMREc
- **Store:** https://crisp-studio-hub.pages.dev/
- **Support:** a27685608@gmail.com

## What's in this repository (free)

| Path | What it is |
| --- | --- |
| `app/index.html` | Offline web app. Drag PNG / JPEG / WebP / SVG in, compare before and after with a slider, download one file or a ZIP. No build step, no network. |
| `docs/index.html` | The same web app, published with GitHub Pages at https://crisp-studio-free.github.io/crisp-shrink/ |
| `assets/card.png` · `assets/app-desktop.png` | Product card and app screenshot |
| `README.md` · `CHANGELOG.md` · `LICENSE` | Documentation and license |

The free web app compresses **3 files a day** (counter kept in `localStorage`, resets at local midnight), up to **10 MB** each, PNG / JPEG / WebP / SVG. It works from `file://` with no internet connection.

**Not in this repository:** the Pro build — `bin/crisp-shrink.mjs` (Node CLI), `mcp/server.mjs` (local stdio MCP server), the embedded WebAssembly codecs, PDF / GIF / AVIF / video support and the Polar license checks. Pro is delivered as `crisp-shrink-1.0.0.zip` by Polar after purchase and includes the same web app plus the full CLI and MCP server.

## Measured on the 1.0.0 build

Real output from the CLI on this build (PDF, GIF and video use ffmpeg or PyMuPDF when they are on `PATH`):

| Input | Preset / backend | Before | After | Saved |
| --- | --- | --- | --- | --- |
| 800×600 PNG | `web` (WebP q78) | 1,080,482 B | 92,112 B | 91.5% |
| 1600×1200 JPEG | `web` (WebP q78) | 271,639 B | 27,026 B | 90.1% |
| 240×120 SVG (Inkscape) | `lossless` | 1,746 B | 580 B | 66.8% |
| 341 KB PDF (photo) | `web` via PyMuPDF | 341,310 B | 59,833 B | 82.5% |
| 1.69 MB PDF (photo) | `web` via PyMuPDF | 1,691,314 B | 119,087 B | 93.0% |
| 800×600 PNG | `--max-kb 20` | 1,080,482 B | 19,956 B | 98.2% |
| 2.02 MB GIF | `web` via ffmpeg | 2,114,128 B | 1,779,428 B | 15.8% |
| 4.32 MB MP4 | `web` via ffmpeg (CRF 27) | 4,532,441 B | 1,248,942 B | 72.4% |

If a re-encode comes out larger than the original, Crisp Shrink keeps the original bytes and says so (`kept_original: true`).

## Free vs Pro

**Free** — single files (PNG, JPEG, WebP, SVG), 3 files a day, up to 10 MB each. The web app offers all six presets within that limit; the CLI and MCP server run without a license key on the `web` and `lossless` presets.

**Pro — US$29 one-time, lifetime, 5 devices per key** — unlimited files, folder recursion, watch mode, every preset, `--max-kb`, `--format`, `--strip-meta`, PDF / GIF / AVIF / video compression, unlimited CLI and MCP use.

Buy: https://buy.polar.sh/polar_cl_g87fihRVx2rSi1ccVBp4MAlq6Vd65nrPklpsc2gMREc

License keys look like `CSHR-1C285B2D-6CE6-4BC7-B8BE-ADB6A7E304DA`. Activation happens on first use and is stored in `~/.crisp-shrink/license.json` (mode 0600). The license is re-validated at most once every 24 hours and keeps working offline for 7 days. Release a device with `--deactivate` or from the Polar customer portal.

## Web app (free)

Open `app/index.html` (or the [GitHub Pages copy](https://crisp-studio-free.github.io/crisp-shrink/)) in Chrome, Edge, Firefox or Safari.

- Pick a preset (Web, Email, SNS, Avatar, ≤ 500 KB, ≤ 1 MB), drop files, press **Compress**.
- Each result card shows the exact bytes before and after, the saving percentage and a before/after slider; **1:1 zoom** shows real pixels.
- **Download** saves one file, **Download all (.zip)** packs the batch.
- The free trial allows 3 files a day and files up to 10 MB.

The page re-encodes with the browser canvas encoder. The CLI and MCP server use the embedded mozjpeg, WebP, PNG and oxipng WebAssembly builds instead.

![Crisp Shrink web app — three files compressed, before/after slider](assets/app-desktop.png)

## CLI (Pro download)

Requires Node 18 or newer. Single bundled file with embedded WebAssembly codecs — no native modules, no global install.

```bash
node bin/crisp-shrink.mjs compress photo.png                    # Web preset → photo.min.webp
node bin/crisp-shrink.mjs compress photo.png --preset 500kb --out dist
node bin/crisp-shrink.mjs compress ./public --preset web        # folder (Pro) → ./public/crisp-shrink-out
node bin/crisp-shrink.mjs inspect ./public                      # sizes, dimensions, estimated savings
node bin/crisp-shrink.mjs inspect photo.png --json
node bin/crisp-shrink.mjs presets
node bin/crisp-shrink.mjs watch ./assets --preset web --out ./assets/min   # Pro: compress new files as they appear
node bin/crisp-shrink.mjs --activate CSHR-XXXX-XXXX-XXXX-XXXX
node bin/crisp-shrink.mjs --status
node bin/crisp-shrink.mjs --deactivate
```

`npm link` inside the unzipped folder installs the `crisp-shrink` command globally.

### `compress` options

| Option | What it does |
| --- | --- |
| `--preset <id>` | `web` (default), `email`, `sns`, `appstore`, `500kb`, `avatar`, `lossless` |
| `--format <fmt>` | `webp`, `jpeg`, `png`, `avif` — overrides the preset format |
| `--max-kb <n>` | Target a maximum size. Quality is searched first, then dimensions are scaled down. Pro. |
| `--strip-meta` | Remove EXIF / XMP / comments. For JPEG this is a lossless byte-level strip (no re-encode). Pro. |
| `--quality <n>` | Encoder quality 1–100. Pro. |
| `--max-width <n>` | Longest-edge cap in pixels. Pro. |
| `--out <dir>` | Output folder. Default: `<name>.min.<ext>` next to the input. Originals are never modified. |
| `--json` | Machine-readable result: `files[]` with `bytes_in`, `bytes_out`, `saved_percent`, `output`, `note`. |

`watch` accepts `--preset`, `--out`, `--interval <ms>`, `--now` (also process files already in the folder) and `--json` (one JSON line per file). Stop it with Ctrl+C.

Exit codes: `0` success, `1` refused or failed (JSON output carries `code`, e.g. `pro_required`, `free_limit`, `file_too_large`), `2` usage error.

## MCP server (Pro download)

A local stdio [Model Context Protocol](https://modelcontextprotocol.io) server — one bundled `mcp/server.mjs`, zero runtime dependencies — for Claude Code, Cursor, Claude Desktop and VS Code.

Claude Code, one line:

```bash
claude mcp add crisp-shrink -- node /absolute/path/to/crisp-shrink/mcp/server.mjs
```

With a Pro key in the environment:

```bash
claude mcp add crisp-shrink -e CRISP_SHRINK_LICENSE_KEY=CSHR-XXXX-XXXX-XXXX-XXXX -- node /absolute/path/to/crisp-shrink/mcp/server.mjs
```

Cursor, Claude Desktop and VS Code configs are in the Pro archive's `examples/` folder.

| Tool | What it does |
| --- | --- |
| `inspect_media` | `{ path }` → format, dimensions, bytes, estimated output and advice for a file or folder. Read-only, works on Free. |
| `compress_image` | `{ path \| paths[], preset?, format?, max_kb?, strip_meta?, out_dir?, quality?, max_width? }` → real compression with `bytes_in / bytes_out / saved_percent` per file. Folders, PDF, GIF, video and every Pro option need a Pro key. |
| `optimize_svg` | `{ path \| paths[], out_dir? }` → cleans SVG markup, reports bytes saved and the cleanup rules that fired. |
| `list_presets` | Presets, which ones the current license unlocks, and the Free vs Pro summary. |

Example `compress_image` response:

```json
{
  "ok": true,
  "tier": "free",
  "preset": "web",
  "files": [
    {
      "input": "/home/me/site/hero.png",
      "output": "/home/me/site/out/hero.webp",
      "kind": "image", "format_in": "png", "format_out": "webp",
      "bytes_in": 1080482, "bytes_out": 92112,
      "saved_bytes": 988370, "saved_percent": 91.5,
      "width": 800, "height": 600, "out_width": 800, "out_height": 600,
      "quality": 78, "preset": "web", "kept_original": false
    }
  ],
  "summary": { "files": 1, "bytes_in": 1080482, "bytes_out": 92112, "saved_bytes": 988370, "saved_percent": 91.5, "kept_original": 0 },
  "usage": { "used_today": 1, "daily_limit": 3 },
  "checkout_url": "https://buy.polar.sh/polar_cl_g87fihRVx2rSi1ccVBp4MAlq6Vd65nrPklpsc2gMREc"
}
```

Server flags: `--status`, `--activate <KEY>`, `--deactivate`, `--version`, `--help`.

Environment:

| Variable | Purpose |
| --- | --- |
| `CRISP_SHRINK_LICENSE_KEY` | Pro key (`CSHR-…`). `CRISP_SHRINK_MCP_LICENSE_KEY` is accepted as an alias. |
| `CRISP_SHRINK_HOME` | Config folder for `license.json` and `usage.json` (default `~/.crisp-shrink`). |
| `CRISP_SHRINK_OFFLINE=1` | Never contact the license server; use the cached license inside its 7-day grace. |

## Presets

`Tier` is the CLI / MCP tier: without a license key the CLI and MCP server accept `web` and `lossless` only. The web app's free trial lets you pick any preset on this page within the 3-files-a-day limit.

| id | Tier | Output | Quality | Size cap |
| --- | --- | --- | --- | --- |
| `web` | Free | WebP | 78 | 1920 px longest edge |
| `lossless` | Free | same format | — | PNG via oxipng, SVG cleanup, other formats kept as-is |
| `email` | Pro | JPEG | 74 | 1280 px, target 300 KB |
| `sns` | Pro | WebP | 80 | 1080 px |
| `appstore` | Pro | JPEG | 86 | 1290 px wide |
| `500kb` | Pro | WebP | auto | target 500 KB |
| `avatar` | Pro | WebP | 82 | 512 px |

## Privacy

- Compressing never touches the network. No uploads, no telemetry, no accounts.
- Media files are only read from the paths you give and written next to them (or to `--out`). Originals are never overwritten.
- The only network request the CLI or MCP server can make is the Polar license check (activate / validate / deactivate), and only when a key is present and the 24-hour cache has expired.
- The web app makes no network requests at all — the interaction test asserts zero external requests.

## Optional local tools

The image and SVG engines are embedded WebAssembly and need nothing else. Three external tools are used only when they are on `PATH`:

- **ffmpeg** — GIF palette rebuild, H.264 MP4 encode, AVIF encode/decode. Without it, GIF/video/AVIF files are refused with `ffmpeg_required`.
- **Ghostscript (`gs`)** or **Python 3 with PyMuPDF** (`pip install pymupdf`) — PDF image resampling. Without either, PDFs get a built-in structural pass (metadata removed, object streams recompressed) which only saves a few percent on image-heavy files.

## License

See [LICENSE](LICENSE). The free web app in `app/index.html` may be used as-is; the license text also covers the Pro distribution archive. Bundled third-party components (jSquash / Squoosh codecs, pdf-lib, Model Context Protocol SDK, Zod) remain under their own open-source licenses.

## Support

CS Crisp Studio · a27685608@gmail.com · https://crisp-studio-hub.pages.dev/
