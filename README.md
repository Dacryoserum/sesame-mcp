# Sésame MCP server for desktop app licensing

Create a test license for a SwiftUI, Electron or Tauri app and get the matching SDK configuration from your coding assistant. The hosted [Sésame](https://sesamekeys.dev/en) server supports license keys, device limits, trials, checkout links and sales reports.

This repository contains the [registry manifest](server.json) and client configuration examples for the hosted service. No local server install is needed.

| Setting | Value |
| --- | --- |
| Transport | Streamable HTTP |
| URL | `https://api.sesamekeys.dev/mcp` |
| Authorization header | `Bearer <your Sésame secret API key>` |
| Registry name | `io.github.Dacryoserum/sesame` |

## Connect in test mode

Create a scoped test key in the [Sésame dashboard](https://app.sesamekeys.dev/) and set `SESAME_API_KEY` in the environment where your MCP client starts. Use the raw `sk_test_…` key, without the Bearer prefix, in that variable. Keep the key out of prompts, source control and the app binary. Use a separate key per client.

### Codex

Add this to `~/.codex/config.toml` and restart Codex with the variable set.

```toml
[mcp_servers.sesame]
url = "https://api.sesamekeys.dev/mcp"
bearer_token_env_var = "SESAME_API_KEY"
```

### Claude Code

Merge this entry into your project's `.mcp.json`. Claude Code expands the environment variable when it starts.

```json
{
  "mcpServers": {
    "sesame": {
      "type": "http",
      "url": "https://api.sesamekeys.dev/mcp",
      "headers": { "Authorization": "Bearer ${SESAME_API_KEY}" }
    }
  }
}
```

### First request

> Use Sésame's whoami tool. Tell me the organization and whether this is test or live mode. If it is test mode, list my products. Make no changes.

With a test key that can write products and licenses, try the following in a test organization.

> Check whoami and stop unless the mode is test. Create a macOS product called Palette with a two-device limit. Create a license for a developer at example.com without sending email. Get the Swift integration guide and show the public configuration for the app.

## Tools available over HTTP

| Task | Tools |
| --- | --- |
| Check the organization, mode, products and prices | `whoami`, `list_products` |
| Set device limits and a trial when creating a product | `create_product` |
| Define prices and generate checkout URLs | `create_plan`, `create_checkout_link` |
| Issue or locate a license | `create_license`, `find_license` |
| Inspect activated devices | `list_machines` |
| Revoke a license with explicit confirmation | `revoke_license` |
| Get app integration instructions | `get_integration_guide` |
| Review revenue, licenses and activations | `get_stats` |

Every call uses the mode and permissions of your API key. Tool results may include customer details and newly issued license keys. Review your client's data handling settings before using real customer data. Live revocation also requires the `live:destructive` scope. File upload through `publish_release` is available only in the local CLI.

[Integration guide](https://sesamekeys.dev/en/docs/agents) · [Swift SDK](https://github.com/Dacryoserum/sesame-swift) · [API reference](https://sesamekeys.dev/openapi.yaml)
