# Discovery Endpoints & Protocols

> Machine-readable discovery directory across all 18 published `xt-ml` / `kherrick` ShadowClaw sites.

## Project Discovery Matrix

| Project                          | Live Site                                                | `llms.txt`                                                       | Agent Skills Index (RFC v0.2.0)                                                             |
| :------------------------------- | :------------------------------------------------------- | :--------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| **ShadowClaw**                   | <https://xt-ml.github.io/shadow-claw/>                   | <https://xt-ml.github.io/shadow-claw/llms.txt>                   | <https://xt-ml.github.io/shadow-claw/.well-known/agent-skills/index.json>                   |
| **xeyes**                        | <https://xt-ml.github.io/xeyes/>                         | <https://xt-ml.github.io/xeyes/llms.txt>                         | <https://xt-ml.github.io/xeyes/.well-known/agent-skills/index.json>                         |
| **xcalc**                        | <https://xt-ml.github.io/xcalc/>                         | <https://xt-ml.github.io/xcalc/llms.txt>                         | <https://xt-ml.github.io/xcalc/.well-known/agent-skills/index.json>                         |
| **LibreOffice**                  | <https://xt-ml.github.io/libreoffice/>                   | <https://xt-ml.github.io/libreoffice/llms.txt>                   | <https://xt-ml.github.io/libreoffice/.well-known/agent-skills/index.json>                   |
| **Scribus**                      | <https://xt-ml.github.io/scribus/>                       | <https://xt-ml.github.io/scribus/llms.txt>                       | <https://xt-ml.github.io/scribus/.well-known/agent-skills/index.json>                       |
| **GIMP**                         | <https://xt-ml.github.io/gimp/>                          | <https://xt-ml.github.io/gimp/llms.txt>                          | <https://xt-ml.github.io/gimp/.well-known/agent-skills/index.json>                          |
| **Inkscape**                     | <https://xt-ml.github.io/inkscape/>                      | <https://xt-ml.github.io/inkscape/llms.txt>                      | <https://xt-ml.github.io/inkscape/.well-known/agent-skills/index.json>                      |
| **PowerShell & .NET**            | <https://xt-ml.github.io/pwsh-dotnet/>                   | <https://xt-ml.github.io/pwsh-dotnet/llms.txt>                   | <https://xt-ml.github.io/pwsh-dotnet/.well-known/agent-skills/index.json>                   |
| **ShadowClaw Single File**       | <https://xt-ml.github.io/shadow-claw-single-file/>       | —                                                                | <https://xt-ml.github.io/shadow-claw-single-file/.well-known/agent-skills/index.json>       |
| **ShadowClaw DAW**               | <https://xt-ml.github.io/shadow-claw-daw/>               | <https://xt-ml.github.io/shadow-claw-daw/llms.txt>               | <https://xt-ml.github.io/shadow-claw-daw/.well-known/agent-skills/index.json>               |
| **ShadowClaw Draw**              | <https://xt-ml.github.io/shadow-claw-draw/>              | <https://xt-ml.github.io/shadow-claw-draw/llms.txt>              | <https://xt-ml.github.io/shadow-claw-draw/.well-known/agent-skills/index.json>              |
| **TinyDuino LightMeter**         | <https://xt-ml.github.io/shadow-claw-light-meter/>       | <https://xt-ml.github.io/shadow-claw-light-meter/llms.txt>       | <https://xt-ml.github.io/shadow-claw-light-meter/.well-known/agent-skills/index.json>       |
| **ShadowClaw RTL-SDR**           | <https://xt-ml.github.io/shadow-claw-rtl-sdr/>           | <https://xt-ml.github.io/shadow-claw-rtl-sdr/llms.txt>           | <https://xt-ml.github.io/shadow-claw-rtl-sdr/.well-known/agent-skills/index.json>           |
| **ShadowClaw Template**          | <https://xt-ml.github.io/shadow-claw-template/>          | <https://xt-ml.github.io/shadow-claw-template/llms.txt>          | <https://xt-ml.github.io/shadow-claw-template/.well-known/agent-skills/index.json>          |
| **ShadowClaw Agent CLI Weather** | <https://xt-ml.github.io/shadow-claw-agent-cli-weather/> | —                                                                | <https://xt-ml.github.io/shadow-claw-agent-cli-weather/.well-known/agent-skills/index.json> |
| **News Summary**                 | <https://kherrick.github.io/news-summary/>               | —                                                                | —                                                                                           |
| **Block Garden Knowledge Hub**   | <https://kherrick.github.io/block-garden-knowledge-hub/> | <https://kherrick.github.io/block-garden-knowledge-hub/llms.txt> | <https://kherrick.github.io/block-garden-knowledge-hub/.well-known/agent-skills/index.json> |
| **pwgen Knowledge Hub**          | <https://kherrick.github.io/pwgen-knowledge-hub/>        | <https://kherrick.github.io/pwgen-knowledge-hub/llms.txt>        | <https://kherrick.github.io/pwgen-knowledge-hub/.well-known/agent-skills/index.json>        |

## ShadowClaw Well-Known MCP & Catalog Endpoints

- **MCP Server Card (SEP-2127)**: <https://xt-ml.github.io/shadow-claw/.well-known/mcp.json>
- **AI Catalog (SEP-2127)**: <https://xt-ml.github.io/shadow-claw/.well-known/ai-catalog.json>
- **MCP Servers Manifest**: <https://xt-ml.github.io/shadow-claw/.well-known/mcp/servers.json>
- **OAuth Protected Resource Metadata (RFC 9728)**: <https://xt-ml.github.io/shadow-claw/.well-known/oauth-protected-resource>

## Protocol Surfaces

- **WebMCP (`document.modelContext`)**: Chrome 160+ `Tool` interface + `@w3c/webmcp-polyfill` exposing `shadow-claw`, `scdaw_*` (50), `scdraw_*` (36), `tinyduino_*` (13), and `rtl_sdr_*` (14) tools inside browser workbenches.
- **Stateless MCP Server**: Streamable HTTP (`POST /mcp`) via `shadow-claw server` and STDIO (`shadow-claw mcp`) with tri-tier tool routing (`shadowclaw_server_*`, `shadowclaw_local_*`, `shadowclaw_client_*`) plus the A2UI MCP extension (`org.a2ui/ui`).
- **A2UI v1.0 & AG-UI**: Declarative interactive surfaces (`A2UIMessageProcessor`) over Control Plane HTTP/SSE, WebRTC DataChannels, A2A HTTP (`--a2a`), MCP, and CLI TTY (`shadow-claw a2ui render`).

## Quick Discovery Commands

```bash
# Inspect any published RFC v0.2.0 skill/tool index
curl -s https://xt-ml.github.io/shadow-claw-agent-cli-weather/.well-known/agent-skills/index.json | jq .

# Import remote skills and declarative tools into a ShadowClaw workspace
npx shadow-claw agent import https://xt-ml.github.io/shadow-claw-agent-cli-weather/
npx shadow-claw agent import https://xt-ml.github.io/shadow-claw-daw/

# Generate or refresh .well-known/agent-skills/index.json in your own repo
npx shadow-claw skills:index
```
