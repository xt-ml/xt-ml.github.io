# ShadowClaw Deep Dive

> Multi-runtime AI assistant uniting a browser PWA / Electron frontend client, a host-native headless Node.js CLI agent participant (`shadow-claw agent`), and an Express control plane (`shadow-claw server`).

- **Live App**: <https://xt-ml.github.io/shadow-claw/>
- **Source**: <https://github.com/xt-ml/shadow-claw>
- **Upstream Docs**: <https://xt-ml.github.io/shadow-claw/docs/README.md>
- **LLM Context**: <https://xt-ml.github.io/shadow-claw/llms.txt>

## What You Can Build: Use Cases & Demos

- **Linux & Desktop GUI Apps Inside Any Browser (Even on Mobile)**: Boot Alpine Linux via Unkernel WebVM and forward rootless X11 apps into browser windows—from `xeyes` in mobile Safari on an iPad to launching Chromium inside Firefox and running ShadowClaw inside ShadowClaw—while agents inspect and drive windows via `x11_screenshot` and `x11_interact` ([xeyes Kiosk](https://xt-ml.github.io/xeyes/) · [xcalc Kiosk](https://xt-ml.github.io/xcalc/) · [LibreOffice Kiosk](https://xt-ml.github.io/libreoffice/) · [Scribus Kiosk](https://xt-ml.github.io/scribus/) · [GIMP](https://xt-ml.github.io/gimp/) · [Inkscape](https://xt-ml.github.io/inkscape/) · [PowerShell & .NET](https://xt-ml.github.io/pwsh-dotnet/) · [YouTube Demo](https://www.youtube.com/watch?v=hZX_M7Sge_I) · [WebVM Docs](https://xt-ml.github.io/shadow-claw/docs/subsystems/vm.md)).
- **Peer-to-Peer Multi-Agent Swarms & Scheduled Loops**: Coordinate browser-native and headless CLI instances over WebRTC DataChannels in response to scheduled cron tasks—each agent evaluating prompts with its own tools, spawning parallel sub-agents (`spawn_subagent`), replying in Peer Rooms, transferring files, and writing to isolated workspaces ([YouTube Demo](https://www.youtube.com/watch?v=h1les1A3gcg) · [Channels Docs](https://xt-ml.github.io/shadow-claw/docs/subsystems/channels.md)).
- **Unified Smart Home & Local-Network IoT Command Centers**: Connect multiple local-network Streamable HTTP MCP servers (such as Matter multi-color lights/plugs and Belkin WeMo UPnP switches) to custom Web Component dashboards with debounced brightness/RGB/color-temperature sliders, scene presets, group addressing, in-chat A2UI v1.0 switchboards, `BroadcastChannel` worker-to-DOM sync, and declarative slash commands served over local HTTPS (`shadow-claw serve --https`) ([Remote MCP Docs](https://xt-ml.github.io/shadow-claw/docs/subsystems/remote-mcp.md) · [A2UI Docs](https://xt-ml.github.io/shadow-claw/docs/subsystems/a2ui.md)).
- **Static Personal Blogs, Portfolios & Interactive Knowledge Hubs**: Publish multi-year personal blogs, portfolios, and documentation hubs with zero JS required—Declarative Shadow DOM SSR (`CLS < 0.02`), RSS 2.0 / Atom 1.0 / RDF 1.0 syndication feeds with route allow/deny lists, automatic SEO/Open Graph metadata, `llms.txt` + `AGENTS.md` + `sitemap.xml` generation, optional hidden-sidebar reader mode (`sidebar.*Hidden: true`), and custom-element Knowledge Hubs ([Template](https://xt-ml.github.io/shadow-claw-template/) · [Pages Docs](https://xt-ml.github.io/shadow-claw/docs/subsystems/pages.md)).
- **Local-First Offline AI & Headless Unix Pipelines**: Run private Transformers.js (`Qwen3-0.6B-ONNX`, `gemma-4-E2B-it-ONNX`), Llamafile, or Ollama agents offline in the browser or terminal (`shadow-claw agent`) with Unix stdin/stdout piping, `-f` file attachments, Shared Model Cache, and automated briefings ([YouTube Demo](https://www.youtube.com/watch?v=zVxPGHipdvU) · [CLI Weather](https://xt-ml.github.io/shadow-claw-agent-cli-weather/) · [News Summary](https://kherrick.github.io/news-summary/)).
- **Agent-Controlled Creative Studios & Physical BLE Hardware**: Turn Web Audio, Web MIDI, SVG/Canvas 2D, and Web Bluetooth GATT into agent-controllable workbenches via WebMCP ([ShadowClaw DAW](https://xt-ml.github.io/shadow-claw-daw/) with live WebVM bus capture via shared `AudioHost`, [ShadowClaw Draw](https://xt-ml.github.io/shadow-claw-draw/), [TinyDuino LightMeter](https://xt-ml.github.io/shadow-claw-light-meter/)).
- **Cross-Platform Generative UI (A2UI v1.0) & External MCP Bridge**: Author interactive agent surfaces once for browser `<shadow-claw-a2ui>` components and zero-dep CLI terminals (`shadow-claw a2ui`), and expose live browser tabs, OPFS files, and WebMCP tools to external coding agents (Claude Desktop, Cursor, Goose) over Stateless MCP ([A2UI Docs](https://xt-ml.github.io/shadow-claw/docs/subsystems/a2ui.md) · [MCP Server Docs](https://xt-ml.github.io/shadow-claw/docs/subsystems/mcp-server.md)).
- **Portable Single-File Workspaces & URL-Shared Apps**: Package an entire AI assistant, custom theme, inline Markdown pages, and memory into a single standalone HTML file (`npx shadow-claw build --single-file`), or share complete project state via compressed `#file=` / `?file=` URLs with zero backend required ([ShadowClaw Single File](https://xt-ml.github.io/shadow-claw-single-file/) · [CLI Publishing Docs](https://xt-ml.github.io/shadow-claw/docs/subsystems/cli.md)).

## Dual-Runtime Architecture

Both the interactive frontend and the headless CLI execute the same shared agentic core (`handleInvoke`, `executeTool`, `discoverSkills`, `executeToolChain`), backed by polymorphic storage dispatch (`ShadowClawDatabase`):

| Layer             | Interactive Frontend (Browser PWA & Electron)             | Headless CLI (`shadow-claw agent`)                                |
| :---------------- | :-------------------------------------------------------- | :---------------------------------------------------------------- |
| **UI / Entry**    | Native Web Components + TC39 Signals (`signal-polyfill`)  | CLI commands (`init`, `run`, `model`, `tools`, `skill`, `import`) |
| **Orchestration** | Off-main-thread Web Worker (`br:main`)                    | In-process Node.js participant (`server:main`)                    |
| **Storage**       | OPFS workspaces + IndexedDB                               | `node:sqlite` (`DatabaseSync`) + `NodeFsDirectoryHandle`          |
| **Shell**         | `just-bash` POSIX emulator or optional WebVM Alpine Linux | Native OS `node:child_process` scoped to workspace                |

See [System Overview](https://xt-ml.github.io/shadow-claw/docs/architecture/overview.md), [Orchestrator & State Machine](https://xt-ml.github.io/shadow-claw/docs/architecture/orchestrator.md), and [Headless CLI Agent Participant](https://xt-ml.github.io/shadow-claw/docs/decisions/headless-cli-agent-participant.md).

## Providers, Local Models & Shared Model Cache

ShadowClaw resolves providers and models through a strict precedence cascade (`CLI flags` → `SHADOW_CLAW_PROVIDER`/`SHADOW_CLAW_MODEL` env vars → DB config → `shadow-claw.config.json` → runtime defaults):

- **Browser Default**: Transformers.js (`transformers_js_browser` with `onnx-community/Qwen3-0.6B-ONNX`), WebGPU (`shader-f16` probing) with automatic CPU/WASM (`q4`) fallback. Supports Chrome Built-in AI Prompt API (`window.LanguageModel`) + polyfills and LiteRT-LM WebGPU.
- **Headless CLI Default**: OpenRouter (`openrouter/free`), plus in-process Transformers.js ONNX (`onnx-community/gemma-4-E2B-it-ONNX`) and `LocalBinaryDriver` (`.llamafile`, `.agentfile`).
- **Cloud & Local Engines**: OpenRouter, OpenAI, Anthropic, Google Gemini, AWS Bedrock, Vertex AI, Ollama, Llamafile, Agentfile, Mesh LLM.
- **Shared Model Cache**: Opt-in `CacheStorage` migration across same-origin scopes, local shared folders, `/model-cache/hf/*` HTTP mirror endpoints, and `shadow-claw agent model migrate`.

See [Providers & Model Registry](https://xt-ml.github.io/shadow-claw/docs/subsystems/providers.md) and [Local Models & Hugging Face](https://xt-ml.github.io/shadow-claw/docs/subsystems/local-models.md).

## WebVM Alpine Linux, Floating Terminal & X11 GUI

- **Backends & Boot**: `just-bash` runs by default; WebVM defaults to `disabled` and boots on demand when set to `auto` in **Settings → Environment → WebVM**, using **Unkernel** (default) or **v86** (compatibility).
- **Offline & Persistence**: `CacheStorage` runtime caching (**Download for Offline** / **Clear Runtime Cache**), configurable guest RAM, persistent `kwdata` ext4 disk in IndexedDB (`ephemeral`/`off` options), and digest-tracked bidirectional 9p↔OPFS sync.
- **Floating Terminal & Networking**: Non-modal `<dialog popover="manual">` `@xterm/xterm` console across all views (8-edge resize, minimize/maximize/fullscreen, light/dark sync, PTY resize, 64 KiB rolling buffer, special-key toolbar). Outbound networking defaults to deny and is gated by **Settings → Networking → Allow full internet access** via `/api/vm/net-capabilities`, `/ws/wisp`, and `/ws/gateway` (with post-DNS IPv4 SSRF protection) plus zero-server Alpine fallback and v86 relay fallback.
- **Rootless X11 GUI & Tools**: Over Unkernel `vsock`, X11 apps (`xeyes`, `xclock`, `xcalc`) render into `<shadow-claw-x11-window>` `<dialog>` `<canvas>` windows (plus chromeless X11 popups with coordinate sync, Pointer Events touch support, viewport clamping, ARIA live status, and optional desktop backdrop). Agents interact via `vm_status`, `x11_list_windows`, `x11_screenshot`, `x11_interact`, `x11_wait_for_window`, `terminal_read`, `terminal_send`, and `vm_preview_port`, guided by the bundled `webvm-alpine` skill.
- **Enforced Kiosk Appliances**: [xeyes](https://xt-ml.github.io/xeyes/), [xcalc](https://xt-ml.github.io/xcalc/), [LibreOffice](https://xt-ml.github.io/libreoffice/), [Scribus](https://xt-ml.github.io/scribus/), [GIMP](https://xt-ml.github.io/gimp/), [Inkscape](https://xt-ml.github.io/inkscape/), and [PowerShell & .NET](https://xt-ml.github.io/pwsh-dotnet/) boot directly into frameless X11 kiosks. Each recipe allows network access only for Alpine package provisioning and uses a persistent VM disk with guest runtime networking off. Kiosk mode can be exited with `Ctrl+Shift+Alt+K` or `?kiosk=0`.

See [WebVM Subsystem](https://xt-ml.github.io/shadow-claw/docs/subsystems/vm.md).

## Shared Web Audio Host & VM Sound

- Shared `AudioHost` coordinates named buses (`system`, `vm`, `daw`), lifecycle signals, PCM streaming, terminal sound controls, and notification audio routing.
- Connects Unkernel sound and v86 Sound Blaster 16 / PC speaker audio through worker bridges, and integrates directly with downstream audio apps such as [ShadowClaw DAW](https://xt-ml.github.io/shadow-claw-daw/).

## A2UI v1.0 Interactive Surfaces

- DOM-free `A2UIMessageProcessor` (`version: "1.0"`, `@path`, `@call`, `@accessibility`, `@checks`, `@catalogId`) with vendored JSON Schema validation and indefinite legacy read compatibility.
- **Renderers**: `<shadow-claw-a2ui>` Web Component (18 Basic + 4 ShadowClaw extensions: `CodeBlock`, `FileLink`, `DataTable`, `Badge`) and zero-dependency `A2UITtyRenderer` (`shadow-claw a2ui validate|render|send`, `shadow-claw agent run --a2ui tty`).
- **Transports**: Control Plane HTTP/SSE (`render-a2ui`, `GET /api/control/a2ui/events`), WebRTC DataChannel (`application/a2ui+json`), A2A HTTP (`--a2a`), MCP (`org.a2ui/ui`), and AG-UI (`ACTIVITY_SNAPSHOT`).

See [A2UI Interactive Surfaces](https://xt-ml.github.io/shadow-claw/docs/subsystems/a2ui.md) and [A2UI v1.0 Wire & Transports](https://xt-ml.github.io/shadow-claw/docs/decisions/a2ui-v1-wire-and-transports.md).

## Agent Tools, WebMCP, MCP & Skills

- **50+ Built-in Tools**: Files, Shell, WebVM & X11, Built-in AI (`summarize_text`, `write_text`, `rewrite_text`, `proofread_text`, `detect_language`, `translate_text`), Git, Web (`fetch_url`, `fetch_file`, `web_search`), Compute (`javascript`), Agents (`spawn_subagent`, `prompt_peer`, `list_peers`, `ask_user`), Time, Tasks, UI, Context (`update_memory`), Remote MCP, Email, Peer Rooms, and A2UI.
- **WebMCP & Stateless MCP**: Registers tools on `document.modelContext` (Chrome 160+ `Tool` interface + `@w3c/webmcp-polyfill`, multimodal `normalizeWebMcpToolResult`). Exposes an official Stateless MCP server via Streamable HTTP (`POST /mcp`) and STDIO (`shadow-claw mcp`) with tri-tier naming (`shadowclaw_server_*`, `shadowclaw_local_*`, `shadowclaw_client_*`).
- **Skills & Channels**: Supports Open Agent Skills (`npx shadow-claw skills` / `skills.sh` / `skills-lock.json`), RFC v0.2.0 remote import (`shadow-claw agent import`, `skills:index`), and four messaging channels (`br:`, `im:`, `peer:`, `tg:`).

## Developer Platform & Static Publishing

- **Monaco File Viewer**: Opt-in lazy-loaded same-origin Monaco editor (`assets/monaco/`) supporting JSON, CSS, HTML, SVG/XML, Markdown, and Mermaid with Trusted Types (`shadowclaw-monaco`) and mobile-first options.
- **Modular ESM & URL Sharing**: `/lib/` exports (`.`, `./components`, `./signals`, `./utils`) with local `<script type="importmap" data-shadow-claw-importmap="local">` injection (including iframe `srcdoc`), Node-safe `ShadowClawElement`, and shared `#file=`/`?file=` URL parameter loading.
- **DSD SSR & Syndication**: Pre-rendered Declarative Shadow DOM (`CLS < 0.02`), pretty paths, resolved `<base href>`, Yoast-style SEO metadata, RSS 2.0 / Atom 1.0 / RDF 1.0 feeds, `optimizeImgTags`, `.br`/`.gz` pre-compression, and `npx shadow-claw icons`.

See [CLI & Static Publishing](https://xt-ml.github.io/shadow-claw/docs/subsystems/cli.md), [Monaco Editor](https://xt-ml.github.io/shadow-claw/docs/subsystems/monaco-editor.md), and [Reactive UI & Component Library](https://xt-ml.github.io/shadow-claw/docs/subsystems/reactive-ui.md).
