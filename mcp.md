# MobSF MCP Server

MobSF includes an embedded **Model Context Protocol (MCP)** server at `/mcp` (Streamable HTTP, JSON-RPC 2.0) that exposes MobSF's REST API endpoints as MCP tools, along with an optional `mobsf-mcp` stdio-to-HTTP bridge CLI for local stdio-only MCP clients.

## Authentication

The `/mcp` endpoint uses the same MobSF API key as the REST API. You can find your API key in MobSF under **API Docs** (`/api_docs`) or configure a static key with `MOBSF_API_KEY` / `MOBSF_API_KEY_FILE`.

Supported authentication headers:

- `Authorization: Bearer <YOUR_MOBSF_API_KEY>` (recommended for MCP clients)
- `X-Mobsf-Api-Key: <YOUR_MOBSF_API_KEY>`
- `Authorization: <YOUR_MOBSF_API_KEY>`

## Client Configuration

### Streamable HTTP (Cursor, Claude Code, MCP Inspector)

Point your MCP client directly at MobSF's `/mcp` endpoint:

```json
{
  "mcpServers": {
    "mobsf": {
      "url": "http://127.0.0.1:8000/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_MOBSF_API_KEY>"
      }
    }
  }
}
```

### Stdio Bridge (`mobsf-mcp` for Claude Desktop and stdio-only clients)

If your MCP client only supports stdio transport, use the bundled `mobsf-mcp` CLI bridge (or `poetry run mobsf-mcp`). It reads `MOBSF_API_KEY` and `MOBSF_URL` from environment variables and forwards JSON-RPC messages to `{MOBSF_URL}/mcp` with `Authorization: Bearer <MOBSF_API_KEY>`:

```json
{
  "mcpServers": {
    "mobsf": {
      "command": "mobsf-mcp",
      "env": {
        "MOBSF_URL": "http://127.0.0.1:8000",
        "MOBSF_API_KEY": "<YOUR_MOBSF_API_KEY>"
      }
    }
  }
}
```

### Quick Verification with `curl`

```bash
curl -s -X POST http://127.0.0.1:8000/mcp \
  -H "Authorization: Bearer <YOUR_MOBSF_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}'
```

List all available tools:

```bash
curl -s -X POST http://127.0.0.1:8000/mcp \
  -H "Authorization: Bearer <YOUR_MOBSF_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

## Available Tool Categories

The MCP server exposes MobSF's REST API across:

- **Static Analysis & Suppressions**: uploading binaries/source archives, running scans, fetching JSON/PDF reports, scorecards, comparisons, source views, scan logs, task queue, and managing suppressions.
- **Android Dynamic Analysis & Frida**: starting/stopping dynamic analysis, ADB/proxy/CA setup, activity and TLS tests, Frida instrumentation and scripts, logcat snapshots, and dynamic reports.
- **iOS Dynamic Analysis (Corellium & Jailbroken Devices)**: VM/device management, app installation and control, SSH execution, file transfers, network capture, Frida instrumentation, and dynamic reports.

Query `tools/list` on `/mcp` for the complete list of tool names, descriptions, and input schemas.

### File Uploads, Binary Downloads, and Logcat

- **File uploads** accept `filename` (basename) and `file_base64` rather than server filesystem paths.
- **Binary downloads** (such as PDF reports, PCAPs, and device files) return a JSON summary text block plus an MCP `resource` block containing base64 `blob` data and `mimeType`.
- **Logcat** captures a bounded snapshot controlled by `max_lines` and `timeout_seconds`.

## Configuration

### Server Environment Variables

- **`MOBSF_MCP_ENABLED`**: Enables or disables the embedded `/mcp` endpoint (default: `1`). Set to `0` to disable (`/mcp` returns `404`).
- **`MOBSF_MCP_ALLOWED_ORIGINS`**: Optional comma-separated list of additional `Origin` values allowed to call `/mcp` (for example, `https://inspector.example.com`). By default, requests without an `Origin` header, requests from `localhost` / `127.0.0.1` / `[::1]`, and same-host origins are allowed.

### Stdio Bridge Environment Variables

- **`MOBSF_URL`**: Base URL of the MobSF server (default: `http://127.0.0.1:8000`).
- **`MOBSF_API_KEY`**: MobSF API key (required).
- **`MOBSF_MCP_TIMEOUT`**: Request timeout in seconds for the bridge (default: `300`).
