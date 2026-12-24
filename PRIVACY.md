# Privacy

This plugin runs five open-source MCP servers locally on your machine through `npx`. They need no account, sign-up, or API key.

## What leaves your machine

- **Installing or starting a server:** `npx` downloads the package from the public npm registry, which sees the download like any other npm install.
- **Check tools:** when the agent calls a live check, the MCP server sends a read-only HTTPS GET request to the matching public, keyless SlateRule API, carrying the domain, URL, or repository you (or the agent on your behalf) passed, plus a `ref=mcp` marker that identifies the request as coming from the MCP server:
  - `verisbom-mcp` → `https://verisbom.com/api/check`
  - `dmarcpulse-mcp` → `https://getdmarcpulse.com/api/audit`
  - `eaapulse-mcp` → `https://eaapulse.com/api/check`
  - `scriptvouch-mcp` → `https://scriptvouch.com/api/check`
  - `signetroom-mcp` → `https://signetroom.com/api/check`
- **Generator and checklist tools** such as `generate_dmarc_record`, `generate_openvex_statement`, `generate_eaa_statement_outline`, `generate_subprocessor_rss`, and the checklist tools build their output locally. `generate_csp_report_only` and `get_sri_guidance` in `scriptvouch-mcp` call the ScriptVouch API only when you give them a URL to inspect.

Those API requests are handled under the [SlateRule privacy policy](https://slaterule.com/privacy). Like any web request, they expose standard connection data such as your IP address to the receiving server and its hosting provider.

The plugin does not ask for credentials, and it does not read your files except where you pass a target to a tool. Your AI app (Grok Bot, Grok Build, or Cursor) handles prompts and tool results under its own privacy terms.

Do not pass private URLs, internal hostnames, or confidential repository names to these tools unless you are comfortable sending them to the public APIs above.

Questions: open an issue at [github.com/karimdjermoun-svg/slaterule-grok-plugin/issues](https://github.com/karimdjermoun-svg/slaterule-grok-plugin/issues) or see [slaterule.com](https://slaterule.com).
