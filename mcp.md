# MobSF MCP Server

MobSF includes an embedded **Model Context Protocol (MCP)** server at `/mcp` (Streamable HTTP, JSON-RPC 2.0) that exposes all 75 MobSF REST API endpoints as MCP tools, along with an optional `mobsf-mcp` stdio-to-HTTP bridge CLI for local stdio-only MCP clients.

## Authentication

The `/mcp` endpoint uses the same MobSF API key as the REST API, verified in constant time. You can find your API key in MobSF under **API Docs** (`/api_docs`) or configure a static key with `MOBSF_API_KEY` / `MOBSF_API_KEY_FILE`.

Supported authentication headers:

- `Authorization: Bearer <YOUR_MOBSF_API_KEY>` (recommended for MCP clients)
- `X-Mobsf-Api-Key: <YOUR_MOBSF_API_KEY>`
- `Authorization: <YOUR_MOBSF_API_KEY>`

Unauthenticated requests are rejected with `401 Unauthorized` and `WWW-Authenticate: Bearer realm="MobSF MCP"`.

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

All 75 `/api/v1/*` endpoints are exposed with strict JSON schemas and MCP tool annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`):

- **Static Analysis & Suppressions (16 tools)**: `mobsf_upload`, `mobsf_scan`, `mobsf_recent_scans`, `mobsf_search`, `mobsf_scan_logs`, `mobsf_tasks`, `mobsf_delete_scan`, `mobsf_download_pdf`, `mobsf_report_json`, `mobsf_view_source`, `mobsf_compare`, `mobsf_scorecard`, `mobsf_suppress_by_rule`, `mobsf_suppress_by_files`, `mobsf_list_suppressions`, `mobsf_delete_suppression`.
- **Android Dynamic Analysis & Frida (19 tools)**: `mobsf_dynamic_get_apps`, `mobsf_dynamic_start_analysis`, `mobsf_dynamic_stop_analysis`, `mobsf_dynamic_report_json`, `mobsf_dynamic_view_source`, `mobsf_android_logcat`, `mobsf_android_mobsfy`, `mobsf_android_adb_command`, `mobsf_android_root_ca`, `mobsf_android_global_proxy`, `mobsf_android_activity_tester`, `mobsf_android_start_activity`, `mobsf_android_tls_tests`, `mobsf_frida_instrument`, `mobsf_frida_api_monitor`, `mobsf_frida_get_dependencies`, `mobsf_frida_logs`, `mobsf_frida_list_scripts`, `mobsf_frida_get_script`.
- **iOS Corellium Dynamic Analysis (27 tools)**: Corellium instance lifecycle (`mobsf_ios_corellium_*`), environment setup, app control (`mobsf_ios_run_app`, `mobsf_ios_stop_app`, `mobsf_ios_remove_app`), screenshots, network capture & PCAP download, SSH execution, file upload/download, Frida instrumentation (`mobsf_frida_ios_instrument`), and dynamic reports (`mobsf_dynamic_ios_report_json`).
- **iOS Jailbroken Device Dynamic Analysis (13 tools)**: `mobsf_ios_device_dynamic_analysis`, `mobsf_ios_device_get`, `mobsf_ios_device_install_ipa`, `mobsf_ios_device_dynamic_analyzer`, `mobsf_ios_device_file_upload`, `mobsf_ios_device_ssh_execute`, `mobsf_ios_device_instrument`, `mobsf_ios_device_system_logs`, `mobsf_ios_device_ps`, `mobsf_ios_device_file_download`, `mobsf_ios_device_api_monitor`, `mobsf_ios_device_download_app_data`, `mobsf_ios_device_report_json`.

### File Uploads, Binary Downloads, and Logcat

- **File uploads** (`mobsf_upload`, `mobsf_ios_file_upload`, `mobsf_ios_device_file_upload`) accept `filename` (basename only) and `file_base64` (bounded by `DATA_UPLOAD_MAX_MEMORY_SIZE`) rather than server filesystem paths.
- **Binary downloads** (`mobsf_download_pdf`, `mobsf_ios_live_pcap_download`, `mobsf_ios_file_download`, `mobsf_ios_device_file_download`) return a JSON summary text block plus an MCP `resource` block containing base64 `blob` data and `mimeType`.
- **Logcat streaming** (`mobsf_android_logcat`) captures a bounded snapshot controlled by `max_lines` (1–1000, default `200`) and `timeout_seconds` (1–30, default `5`) and closes the underlying stream on completion.

## Configuration

### Server Environment Variables

- **`MOBSF_MCP_ENABLED`**: Enables or disables the embedded `/mcp` endpoint (default `1`). Set to `0` to disable (`/mcp` returns `404`).
- **`MOBSF_MCP_ALLOWED_ORIGINS`**: Optional comma-separated list of additional `Origin` values allowed to call `/mcp` (for example, `https://inspector.example.com`). By default, requests without an `Origin` header, requests from `localhost` / `127.0.0.1` / `[::1]`, and same-host origins are allowed.

### Stdio Bridge Environment Variables

- **`MOBSF_URL`**: Base URL of the MobSF server (default: `http://127.0.0.1:8000`). Must be `http://` or `https://`.
- **`MOBSF_API_KEY`**: MobSF API key (required).
- **`MOBSF_MCP_TIMEOUT`**: Request timeout in seconds for the bridge (default: `300`).

## Security Notes

- **DNS rebinding protection**: Requests to `/mcp` with an untrusted `Origin` header are rejected with `403 Forbidden`, and `/mcp` does not emit wildcard CORS headers.
- **Destructive tool annotations**: Tools that delete data or execute commands/instrumentation on devices (`mobsf_delete_scan`, `mobsf_delete_suppression`, `mobsf_android_adb_command`, `mobsf_frida_instrument`, `mobsf_ios_ssh_execute`, `mobsf_ios_device_ssh_execute`, `mobsf_ios_corellium_destroy_instance`, `mobsf_ios_remove_app`, etc.) are marked with `destructiveHint: true` so MCP clients can require user confirmation.
- **REST API-only mode**: `/mcp` remains available when `MOBSF_API_ONLY=1` is set unless explicitly disabled with `MOBSF_MCP_ENABLED=0`.
