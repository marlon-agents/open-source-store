<div align="center">

# Open Source Store (OpenStore)

🇺🇸 **English** · 🇧🇷 [Português (BR)](README.pt-BR.md)

[![CI](https://github.com/marlonferreira1800-hue/open-source-store/actions/workflows/ci.yml/badge.svg)](https://github.com/marlonferreira1800-hue/open-source-store/actions/workflows/ci.yml)
[![Pages](https://github.com/marlonferreira1800-hue/open-source-store/actions/workflows/pages.yml/badge.svg)](https://github.com/marlonferreira1800-hue/open-source-store/actions/workflows/pages.yml)
[![Release](https://img.shields.io/github/v/release/marlonferreira1800-hue/open-source-store)](https://github.com/marlonferreira1800-hue/open-source-store/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/marlonferreira1800-hue/open-source-store/total)](https://github.com/marlonferreira1800-hue/open-source-store/releases)
[![Stars](https://img.shields.io/github/stars/marlonferreira1800-hue/open-source-store?style=flat)](https://github.com/marlonferreira1800-hue/open-source-store/stargazers)
[![License](https://img.shields.io/github/license/marlonferreira1800-hue/open-source-store)](LICENSE)
[![Web Demo](https://img.shields.io/website?url=https%3A%2F%2Fmarlonferreira1800-hue.github.io%2Fopen-source-store%2F&label=web%20demo)](https://marlonferreira1800-hue.github.io/open-source-store/)

**A centralized cross-platform open-source app store built directly on top of GitHub Releases.**  
Instead of hunting repository by repository, search, verify SHA-256 checksums, install, and update **204+ curated FOSS desktop apps** (or any public GitHub repo) from one fast native client.

**100% Rust backend** powered by [Tauri 2.0](https://tauri.app) + modular Vite & vanilla JavaScript frontend.

[**Live Web Demo**](https://marlonferreira1800-hue.github.io/open-source-store/) · [**Official Landing Page**](https://marlonferreira1800-hue.github.io/open-source-store-landing/) · [**Download Desktop (v0.1.3)**](https://github.com/marlonferreira1800-hue/open-source-store/releases/latest) · [**Architecture Post (Dev.to)**](https://dev.to/marlonferreira1800hue/i-built-an-open-source-app-store-on-top-of-github-releases-using-rust-and-tauri-20-1f1i)

</div>

---

## Why OpenStore?

- **No central package registry required:** pulls releases directly from upstream GitHub repositories (`/repos/{owner}/{repo}` + `/releases/latest`).
- **204 curated open-source apps + live GitHub search:** browse pre-vetted tools (`yt-dlp`, `uv`, `LocalSend`, `Logseq`, `Ollama`, etc.) via [`data/curated.json`](data/curated.json) or live-search any repository on GitHub.
- **Smart OS & architecture matching:** [`platform.rs`](src-tauri/src/platform.rs) scores release assets to pick the right binary for your machine (`.exe`/`.msi` on Windows, `.AppImage`/`.deb`/`.rpm` on Linux, `.dmg`/`.app.tar.gz` on macOS).
- **SHA-256 verification & Catalog Score:** streaming downloads in Rust with real-time progress events (`download-progress`), GitHub SHA-256 digest checks, and a 5-gate curation policy ([`data/curation-policy.json`](data/curation-policy.json)). The **Catalog Score** summarizes GitHub release metadata signals (OSI license, activity, release assets, native SHA-256 digest, `SECURITY.md`, GitHub organization account) — it is **not** a security audit or guarantee of trustworthiness.
- **One-click updates & zero bloat:** tracks installed apps in `installed.json`, checks for newer GitHub Releases, and runs cleanly without Electron overhead.
- **Try in browser first:** full catalog & live GitHub search available on [GitHub Pages](https://marlonferreira1800-hue.github.io/open-source-store/) without installing anything.

## Demo

![Open Source Store Demo](docs/assets/demo.gif)

**Full 60fps MP4 recordings:** [1080p](brag/brag-hq-1080p.mp4) · [1440p](brag/brag-hq-1440p.mp4) · [Vertical 9:16](brag/brag-hq-vertical.mp4) — stored in [`brag/`](brag/).

## Screenshots

Real UI screenshots captured from the web build (`npm run dev` on `localhost:1420`) querying the live GitHub API ([`docs/screenshots/`](docs/screenshots/)).

![OpenStore App Catalog and Search](docs/screenshots/01-catalogo-busca.png)

**Catalog & Live Search**: Browse 204 curated FOSS apps with latest release version, asset size, install readiness, and Catalog Score (a GitHub release metadata summary, not a security audit) — or live-search any open-source repository on GitHub (live-search results are marked *Not rated*).

![OpenStore App Details Modal](docs/screenshots/02-detalhes-app.png)

**App Details & Metadata Signals**: Inspect release metadata, license, GitHub stars, Catalog Score, integrity status (GitHub SHA-256 digest, unverified checksum/signature files, or not provided), metadata/override flags, tags, and direct actions.

![OpenStore Categories Sidebar](docs/screenshots/03-menu-categorias.png)

**Categories & GitHub Token Settings**: Filter by category (Development, Utilities, Internet, Multimedia, etc.) and optionally save a personal GitHub token to raise API rate limits.

![OpenStore Installed Apps Tab](docs/screenshots/04-aba-instalados.png)

**Installed Apps Manager**: In the native Tauri desktop client, manage installed apps with **Open**, **Update**, and **Uninstall** actions. (Web mode clearly notifies that local installation requires the desktop app.)

![OpenStore Mobile Responsive View](docs/screenshots/05-mobile.png)

**Responsive Layout**: Adapts cleanly to mobile viewports (`390px`), keeping tabs, live search, and single-column cards accessible.

## Download (Desktop App)

Grab the installer for your OS from [GitHub Releases (`v0.1.3`)](https://github.com/marlonferreira1800-hue/open-source-store/releases/latest):

| Platform | Asset | Size |
|---|---|---|
| Windows (x64 NSIS) | [`OpenStore_0.1.3_x64-setup.exe`](https://github.com/marlonferreira1800-hue/open-source-store/releases/download/v0.1.3/OpenStore_0.1.3_x64-setup.exe) | 2.4 MB |
| Windows (x64 MSI) | [`OpenStore_0.1.3_x64_en-US.msi`](https://github.com/marlonferreira1800-hue/open-source-store/releases/download/v0.1.3/OpenStore_0.1.3_x64_en-US.msi) | 3.1 MB |
| macOS (Apple Silicon) | [`OpenStore_0.1.3_aarch64.dmg`](https://github.com/marlonferreira1800-hue/open-source-store/releases/download/v0.1.3/OpenStore_0.1.3_aarch64.dmg) | 2.8 MB |
| Linux (AppImage) | [`OpenStore_0.1.3_amd64.AppImage`](https://github.com/marlonferreira1800-hue/open-source-store/releases/download/v0.1.3/OpenStore_0.1.3_amd64.AppImage) | 78.4 MB |
| Linux (Debian / Ubuntu) | [`OpenStore_0.1.3_amd64.deb`](https://github.com/marlonferreira1800-hue/open-source-store/releases/download/v0.1.3/OpenStore_0.1.3_amd64.deb) | 3.4 MB |
| Linux (Fedora / RHEL) | [`OpenStore-0.1.3-1.x86_64.rpm`](https://github.com/marlonferreira1800-hue/open-source-store/releases/download/v0.1.3/OpenStore-0.1.3-1.x86_64.rpm) | 3.4 MB |

Full release notes are tracked in [`CHANGELOG.md`](CHANGELOG.md) and [Releases](https://github.com/marlonferreira1800-hue/open-source-store/releases).

## Web Version (Zero Install)

Try it directly in your browser: **https://marlonferreira1800-hue.github.io/open-source-store/**

Deployed automatically to **GitHub Pages** on every push to `main` via [`.github/workflows/pages.yml`](.github/workflows/pages.yml). The web mode loads the initial snapshot from [`data/catalog-seed.json`](data/catalog-seed.json) (zero GitHub API rate-limit hit on startup) and supports live GitHub repository search. Downloading and installing binaries requires the [desktop app](#download-desktop-app).

## How It Works

1. The Rust backend queries the **GitHub API** (`/repos/{owner}/{repo}` + `/releases/latest`) for curated repositories in [`data/curated.json`](data/curated.json).
2. For each release, [`platform.rs`](src-tauri/src/platform.rs) **selects the matching asset** for your OS and CPU architecture (`.msi`/`.exe`, `.AppImage`/`.deb`/`.rpm`, `.dmg`).
3. Catalog metadata is cached locally (`catalog_cache.json`, 30-minute TTL) to stay well within GitHub API limits.
4. Streaming downloads run in Rust with **real-time progress events** (`download-progress`) and **SHA-256 verification** when digests are published.
5. Installed binaries are tracked in `installed.json`, enabling **Installed**, **Available**, **Open**, **Update**, and **Uninstall** workflows.
6. Live search queries any public open-source GitHub repository on demand (`search_apps`).

## Repository Structure

```text
open-source-store/
├── .github/
│   ├── ISSUE_TEMPLATE/             # Bug report, feature request, app suggestion templates
│   ├── workflows/                  # ci.yml, pages.yml, release.yml, pr-governance.yml
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── SECURITY.md
│   └── FUNDING.yml
├── data/
│   ├── categories.json             # Store categories
│   ├── curated.json                # 204 curated repositories (owner/repo)
│   ├── catalog-seed.json           # Pre-built catalog snapshot for instant startup
│   └── curation-policy.json        # 5-gate curation & catalog scoring policy
├── docs/
│   ├── ARCHITECTURE.md             # Technical architecture overview
│   ├── CATALOG_AUDIT.md            # Automated catalog audit report
│   ├── assets/                     # Demo GIF & cover
│   └── screenshots/                # Desktop & mobile UI screenshots
├── scripts/
│   ├── copy-assets.mjs             # Copies static icons into dist/
│   ├── fetch-top100.mjs            # Updates curated.json & catalog-seed.json via GitHub API
│   └── gen-icons.py                # Generates app icons
├── src-tauri/                      # Desktop backend (Tauri 2.0 + Rust)
│   ├── src/
│   │   ├── main.rs                 # App setup, plugins & command registration
│   │   ├── commands.rs             # #[tauri::command] IPC handlers
│   │   ├── catalog.rs              # GitHub API client + local cache
│   │   ├── downloader.rs           # Streaming downloads, progress events & SHA-256
│   │   ├── platform.rs             # OS/architecture asset matcher + unit tests
│   │   ├── store.rs                # Local JSON persistence
│   │   └── models.rs               # Serde models
│   ├── Cargo.toml
│   └── tauri.conf.json
├── web/                            # WebView frontend (Vite + modular JS)
│   ├── src/
│   │   ├── api/client.js           # Tauri IPC + pure-browser GitHub API fallback
│   │   ├── state/store.js          # Reactive state, filters & sorting
│   │   ├── styles/style.css        # UI theme & layout
│   │   ├── ui/render.js            # Cards, modals & sidebar rendering
│   │   ├── utils/format.js         # XSS sanitization, safe URLs & formatters
│   │   └── main.js                 # Entrypoint & event delegation
│   └── index.html
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── NOTICE
├── package.json
├── README.md
└── README.pt-BR.md
```

## Running Locally

Prerequisites: **Rust** (stable `>= 1.77`), **Node.js** (`20.19+` or `22+`), and the [Tauri 2.0 system prerequisites](https://v2.tauri.app/start/prerequisites/).

```bash
npm install
npm run tauri:dev      # Desktop dev mode (Vite + Tauri)
npm run tauri:build    # Build native executable & installers
```

### Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Run Vite frontend only on `localhost:1420` (web demo mode) |
| `npm run build` | Build frontend into `dist/` and copy static assets |
| `npm run tauri:dev` | Launch full Tauri desktop app in development mode |
| `npm run tauri:build` | Build production binary and platform installers |
| `npm run catalog:update` | Refresh `data/curated.json` & `data/catalog-seed.json` (200+ apps) |
| `npm run icons:generate` | Regenerate `icon.png`, `icon.ico`, and `app_default.png` |

### Rust Backend Tests

```bash
cd src-tauri
cargo test
```

## Tauri IPC Commands (Frontend → Rust)

| Command | Description |
|---|---|
| `get_catalog(force_refresh)` | Load catalog from local cache or GitHub |
| `search_apps(query)` | Live search across public GitHub repositories |
| `get_categories()` | List store categories |
| `get_app_by_id(app_id)` | Fetch detailed app metadata |
| `download_app(app_id)` | Stream download with `download-progress` events & SHA-256 check |
| `cancel_download(app_id)` | Cancel active download |
| `get_installed()` | List locally installed apps |
| `get_apps_to_update()` | Detect newer GitHub Releases for installed apps |
| `open_installed(app_id)` | Launch an installed application |
| `uninstall_app(app_id)` | Remove downloaded binary and registry entry |
| `open_url(url)` | Open external link in the default system browser |
| `save_github_token(token)` | Store optional GitHub token for higher API rate limits |
| `get_downloads_path()` | Return local downloads directory path |

## Acknowledgments

- **[RamonUnch](https://github.com/RamonUnch)** (AltSnap maintainer) — for thanking us for adding AltSnap to OpenStore and saying he will add it to the AltSnap wiki ([discussion #794](https://github.com/RamonUnch/AltSnap/discussions/794#discussioncomment-20177624)).

- **[Andrew Ziem (`@az0`)](https://github.com/az0)** (BleachBit maintainer) — for the [detailed audit in `bleachbit/bleachbit#2582`](https://github.com/bleachbit/bleachbit/discussions/2582#discussioncomment-20061317) that led to the Catalog Score redesign ([PR #31](https://github.com/marlonferreira1800-hue/open-source-store/pull/31)) and roadmap issues ([#28](https://github.com/marlonferreira1800-hue/open-source-store/issues/28), [#29](https://github.com/marlonferreira1800-hue/open-source-store/issues/29), [#30](https://github.com/marlonferreira1800-hue/open-source-store/issues/30)).
- **[julyx10 (`@julyx10`)](https://github.com/julyx10)** (Lap author) — for welcoming Lap's listing in OpenStore after our outreach ([julyx10/lap#617](https://github.com/julyx10/lap/discussions/617)).
- **[`@qishibo`](https://github.com/qishibo)** (Another Redis Desktop Manager author) — for explicitly approving the app's display in OpenStore ([qishibo/AnotherRedisDesktopManager#1434](https://github.com/qishibo/AnotherRedisDesktopManager/discussions/1434)).
- Thanks to [`@serhii-londar`](https://github.com/serhii-londar) and the maintainers of [`open-source-mac-os-apps`](https://github.com/serhii-londar/open-source-mac-os-apps) for adding Open Source Store to the list ([PR #2729](https://github.com/serhii-londar/open-source-mac-os-apps/pull/2729)).
- **[`@Byron`](https://github.com/Byron)** (dua-cli author) — for approving dua's listing and for the kind words about OpenStore: "Thanks! Looks great to me! The store looks good as well 👏" ([Byron/dua-cli#441](https://github.com/Byron/dua-cli/discussions/441#discussioncomment-20097701)).
- **[`@nukeop`](https://github.com/nukeop)** (Nuclear maintainer) — for the feedback in [`nukeop/nuclear#2274`](https://github.com/nukeop/nuclear/discussions/2274#discussioncomment-20183293) that led to custom app icon overrides and native SHA-256 digest resolution in web search ([PR #44](https://github.com/marlon-agents/open-source-store/pull/44)).

## Approved by App Authors

App authors who reviewed and publicly welcomed their OpenStore listing. Apps whose author publicly approves the listing also show an "Author approved" badge in the store (see [`data/author-approvals.json`](data/author-approvals.json)).

> "Thanks for adding Lap to OpenStore! The listing looks good from my side."
>
> — [julyx10](https://github.com/julyx10), author of [Lap](https://github.com/julyx10/lap) · [source](https://github.com/julyx10/lap/discussions/617)

> "Thank you for your support. You can display it on your OpenStore"
>
> — [qishibo](https://github.com/qishibo), author of [Another Redis Desktop Manager](https://github.com/qishibo/AnotherRedisDesktopManager) · [source](https://github.com/qishibo/AnotherRedisDesktopManager/discussions/1434)

## Documentation & Contributing

- Technical architecture: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- Contributing guide: [`CONTRIBUTING.md`](CONTRIBUTING.md) · [Português (BR)](CONTRIBUTING.pt-BR.md)
- Suggest a new app: [Open an app suggestion](https://github.com/marlonferreira1800-hue/open-source-store/issues/new?template=suggest_app.yml)
- License: [MIT](LICENSE)

---

<div align="center">
If you find OpenStore helpful, please consider leaving a ⭐ Star — it helps more developers discover the project!
</div>
