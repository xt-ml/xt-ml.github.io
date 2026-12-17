# Distributions, Starter Templates & Knowledge Hubs

> Standalone distributions, content-only site starters, headless CLI pipelines, and interactive documentation hubs powered by ShadowClaw.

---

## [ShadowClaw Single File](https://xt-ml.github.io/shadow-claw-single-file/)

- **Repo**: <https://github.com/xt-ml/shadow-claw-single-file>
- **README**: <https://xt-ml.github.io/shadow-claw-single-file/README.md>

Zero-install, zero-build standalone HTML distribution implementing ShadowClaw's **Tier 1 / Tier 3 architecture**:

- **CDN Modular ESM**: Resolves `shadow-claw` via `<script type="importmap">` and `<meta name="shadow-claw-asset-base">` from `unpkg`, falling back automatically to `esm.sh` and `cdn.jsdelivr.net`.
- **Tier 1 Seeding & Self-Healing**: Embeds `pages/main/*.md` and `MEMORY.md` inside `<script type="text/markdown" data-shadow-claw-page="...">`, with client-side dedenting and OPFS self-healing on boot.
- **Full Client Runtime**: Off-main-thread Web Worker, OPFS + IndexedDB, `just-bash`, WebMCP, Transformers.js (WebGPU/WASM), Prompt API, and cloud providers—compiled via `npx shadow-claw build --single-file` (with optional `--service-worker`, `--cdn`, and `--base-path`).

---

## WebVM Kiosk Appliances

### [xeyes](https://xt-ml.github.io/xeyes/)

- **Repo**: <https://github.com/xt-ml/xeyes>
- **LLM Context**: <https://xt-ml.github.io/xeyes/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/xeyes/AGENTS.md>

The classic X11 eye-tracking demo as an enforced, frameless ShadowClaw WebVM appliance.

### [xcalc](https://xt-ml.github.io/xcalc/)

- **Repo**: <https://github.com/xt-ml/xcalc>
- **LLM Context**: <https://xt-ml.github.io/xcalc/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/xcalc/AGENTS.md>

The classic X11 calculator as an enforced, frameless ShadowClaw WebVM appliance.

### [LibreOffice](https://xt-ml.github.io/libreoffice/)

- **Repo**: <https://github.com/xt-ml/libreoffice>
- **LLM Context**: <https://xt-ml.github.io/libreoffice/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/libreoffice/AGENTS.md>

Native LibreOffice in a frameless ShadowClaw WebVM kiosk (persistent `libreoffice` disk namespace). Initial package downloads and installation may take several minutes. Supports `--headless` conversions (`--convert-to`, `--cat` with `-env:UserInstallation=file:///tmp/lo-cli`) in the VM terminal.

### [Scribus](https://xt-ml.github.io/scribus/)

- **Repo**: <https://github.com/xt-ml/scribus>
- **LLM Context**: <https://xt-ml.github.io/scribus/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/scribus/AGENTS.md>

Native Scribus desktop publishing suite in a frameless ShadowClaw WebVM kiosk (persistent `scribus` disk namespace). Initial package downloads and installation may take several minutes. Supports `scribus -g -py script.py` Python-scripted automation in the VM terminal alongside the running X11 `DISPLAY`.

### [GIMP](https://xt-ml.github.io/gimp/)

- **Repo**: <https://github.com/xt-ml/gimp>
- **LLM Context**: <https://xt-ml.github.io/gimp/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/gimp/AGENTS.md>

Native GIMP 3 raster image editor in a frameless ShadowClaw WebVM kiosk (persistent `gimp` disk namespace). Initial package downloads and installation may take several minutes. Includes `gimp-console` (`--batch-interpreter=python-fu-eval` / Script-Fu `-b ... --quit`) for headless batch execution in the VM terminal.

### [Inkscape](https://xt-ml.github.io/inkscape/)

- **Repo**: <https://github.com/xt-ml/inkscape>
- **LLM Context**: <https://xt-ml.github.io/inkscape/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/inkscape/AGENTS.md>

Native Inkscape vector graphics editor in a frameless ShadowClaw WebVM kiosk (persistent `inkscape` disk namespace). Initial package downloads and installation may take several minutes. Supports headless `--export-type`, `--query-*`, `--actions`, and `--shell` pipelines in the VM terminal.

### [PowerShell & .NET](https://xt-ml.github.io/pwsh-dotnet/)

- **Repo**: <https://github.com/xt-ml/pwsh-dotnet>
- **LLM Context**: <https://xt-ml.github.io/pwsh-dotnet/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/pwsh-dotnet/AGENTS.md>

PowerShell 7, the .NET 10 SDK, and an offline C#-to-WASM compiler in a frameless ShadowClaw WebVM kiosk (persistent `pwsh-dotnet` disk namespace). Initial package downloads and setup may take several minutes. The VM terminal includes `New-CSharpApp` and `New-X11App` PowerShell helpers for starter projects.

These kiosks provision Alpine and their X11 packages with package-only networking, persist the VM disk, and then run with runtime networking disabled. The X11 window remains inspectable and controllable through the exposed `vm_status`, `x11_list_windows`, `x11_wait_for_window`, `x11_screenshot`, and `x11_interact` WebMCP tools (plus `terminal_read` and `terminal_send` on LibreOffice, Scribus, GIMP, Inkscape, and PowerShell & .NET). Press `Ctrl+Shift+Alt+K` or visit `?kiosk=0` to leave kiosk mode and reveal the fallback site.

---

## [ShadowClaw Template](https://xt-ml.github.io/shadow-claw-template/)

- **Repo**: <https://github.com/xt-ml/shadow-claw-template>
- **LLM Context**: <https://xt-ml.github.io/shadow-claw-template/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/shadow-claw-template/AGENTS.md>

Starter repository for publishing content-only sites (`pages/main/`, `pages/resources/routes.json`, `.agents/skills/`, `.agents/tools/`, `.agents/scripts/`) with GitHub Actions (`npx shadow-claw build --prod`):

- **Decoupled Architecture**: Pure ESM logic in `.agents/scripts/*.js` (zero DOM dependencies) separated from browser presentation adapters (`pages/main/*-adapter.js`).
- **Declarative Tools & Pipelines**: `execution.type: "tools"` chains with `$pipe` (`prev`, index, or tool name), `suppressToast`/`suppressOutput`, and `javascript`/`bash`/`tool` executors.
- **Security & Configuration (`shadow-claw.config.json`)**: Site branding, sidebar visibility (`pagesHidden`, `chatHidden`, `tasksHidden`, `filesHidden`, `defaultPage`), `enabledTools`, deny-by-default `customElements` allowlists/domains, skill/page purge markers, and reserved route guardrails.

**Pages**: [Home](https://xt-ml.github.io/shadow-claw-template/main/) · [About](https://xt-ml.github.io/shadow-claw-template/main/about/) · [Memory](https://xt-ml.github.io/shadow-claw-template/main/memory/)

---

## [ShadowClaw Agent CLI Weather](https://xt-ml.github.io/shadow-claw-agent-cli-weather/)

- **Repo**: <https://github.com/xt-ml/shadow-claw-agent-cli-weather>
- **README**: <https://github.com/xt-ml/shadow-claw-agent-cli-weather/blob/main/README.md>
- **Agent Guide**: <https://github.com/xt-ml/shadow-claw-agent-cli-weather/blob/main/AGENTS.md>

Model-agnostic headless weather station, 1–16 day forecasting engine, and outdoor operational advisor powered by `shadow-claw agent`, Open-Meteo APIs, and Unix pipelines:

- **Precision Tool Scoping & Unix Pipes**: Ingestion runs with `--tools "fetch_url"`, while downstream synthesis uses `--tools none` (`./bin/weather-now.sh | ./bin/weather-ask.sh "..."`).
- **Operational Window Scanner & Automation**: `bin/scan-window.mjs` scans 168+ forecast hours against custom criteria; GitHub Actions cron publishes briefings every 6 hours using local Transformers.js (`onnx-community/gemma-4-E2B-it-ONNX`).
- **4 Declarative Tools**: `get_current_weather`, `get_weather_forecast`, `get_air_quality`, and `lookup_location_coords`, importable into any workspace via `npx shadow-claw agent import https://xt-ml.github.io/shadow-claw-agent-cli-weather/`.

---

## [News Summary](https://kherrick.github.io/news-summary/)

- **Repo**: <https://github.com/kherrick/news-summary>
- **README**: <https://github.com/kherrick/news-summary/blob/main/README.md>

Headless news aggregation, automatic deduplication, and thematic clustering pipeline powered by `shadow-claw agent run` with local Transformers.js (`onnx-community/gemma-4-E2B-it-ONNX`) and `--tools none`:

- **Ingestion & Clustering Pipeline**: `bin/fetch-news.mjs` ingests and deduplicates remote feeds, `bin/news-update.sh` runs headless semantic clustering via `shadow-claw agent run`, and `bin/render-summary.mjs` compiles markdown snapshots (`README.md`) and a static Workbox PWA (`bin/build.sh`).

---

## [Block Garden Knowledge Hub](https://kherrick.github.io/block-garden-knowledge-hub/)

- **Repo**: <https://github.com/kherrick/block-garden-knowledge-hub>
- **Live Game**: <https://kherrick.github.io/block-garden/>
- **LLM Context**: <https://kherrick.github.io/block-garden-knowledge-hub/llms.txt>
- **Agent Guide**: <https://kherrick.github.io/block-garden-knowledge-hub/AGENTS.md>

Interactive 8-chapter documentation portal for **Block Garden**, a vanilla-Web 3D voxel sandbox exploration, building, and farming engine:

- **Engine Highlights**: 3D Simplex noise terrain with `alea` determinism, multi-threaded `terrain.worker.mjs` pool, depth-based ore distribution, volumetric BFS lighting, 20+ botanical species, printable PNG-in-PDF world-save postcards, public modding API (`BlockGarden.mjs`), and opaque-origin sandboxed iframe `postMessage` storage proxying.
- **8 Bundled Agent Skills & Tools**: `scan_for_nearby_ores`, `fireworks`, `konami_code`, `messaging`, `link`, `tic_tac_toe`, `photo`, and `video`.

**Chapters**: [Home](https://kherrick.github.io/block-garden-knowledge-hub/main/) · [Architecture](https://kherrick.github.io/block-garden-knowledge-hub/main/about/) · [Controls](https://kherrick.github.io/block-garden-knowledge-hub/main/controls/) · [Farming & Botany](https://kherrick.github.io/block-garden-knowledge-hub/main/farming-and-botany/) · [Modding API](https://kherrick.github.io/block-garden-knowledge-hub/main/api-examples/) · [Demos & Media](https://kherrick.github.io/block-garden-knowledge-hub/main/demos-and-media/) · [PDF World Saves](https://kherrick.github.io/block-garden-knowledge-hub/main/world-saves-and-pdfs/) · [Web Platform](https://kherrick.github.io/block-garden-knowledge-hub/main/web-platform-and-performance/) · [Skills & Tools](https://kherrick.github.io/block-garden-knowledge-hub/main/agent-skills-and-tools/) · [Memory](https://kherrick.github.io/block-garden-knowledge-hub/main/memory/)

---

## [pwgen Knowledge Hub](https://kherrick.github.io/pwgen-knowledge-hub/)

- **Repo**: <https://github.com/kherrick/pwgen-knowledge-hub>
- **Live Web App**: <https://kherrick.github.io/pwgen/>
- **LLM Context**: <https://kherrick.github.io/pwgen-knowledge-hub/llms.txt>
- **Agent Guide**: <https://kherrick.github.io/pwgen-knowledge-hub/AGENTS.md>

Interactive 8-chapter documentation platform for Theodore Ts'o's C-based Unix `pwgen` compiled to WebAssembly via Emscripten (`pwgen.c`, `pw_phonemes.c`, `pw_rand.c`, `sha1.c`):

- **Targets & Integration**: CLI (`npx pwgen -sy 20 1`), Node.js, ESM with Base64 WASM inlining, historical `.wbn` and Wasmer WAPM packages, and the zero-dependency `<x-pwgen>` Custom Element with `BroadcastChannel` WebMCP IPC.
- **3 Declarative Agent Tools & Slash Commands**: `pwgen` (`/pwgen`), `pwgen_help` (`/pwgen-help`), and `pwgen_entropy` (`/pwgen-entropy`).

**Chapters**: [Home](https://kherrick.github.io/pwgen-knowledge-hub/main/) · [About](https://kherrick.github.io/pwgen-knowledge-hub/main/about/) · [CLI & Flags](https://kherrick.github.io/pwgen-knowledge-hub/main/cli-and-flags/) · [C to WASM](https://kherrick.github.io/pwgen-knowledge-hub/main/wasm-and-compilation/) · [Custom Element](https://kherrick.github.io/pwgen-knowledge-hub/main/custom-element-and-web-integration/) · [Historical .wbn & WAPM](https://kherrick.github.io/pwgen-knowledge-hub/main/historical-targets-wbn-wapm/) · [Security & SHA1](https://kherrick.github.io/pwgen-knowledge-hub/main/security-entropy-and-sha1/) · [Web Platform](https://kherrick.github.io/pwgen-knowledge-hub/main/web-platform-and-performance/) · [Skills & Tools](https://kherrick.github.io/pwgen-knowledge-hub/main/agent-skills-and-tools/) · [Memory](https://kherrick.github.io/pwgen-knowledge-hub/main/memory/)
