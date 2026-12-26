# Security

## Reporting a vulnerability

Please do not open a public issue for a security problem. Email **security@slaterule.com** with "SlateRule plugin security" in the subject, a description, and steps to reproduce. We aim to acknowledge reports within 3 business days.

## Scope

- This repository: the plugin manifest, `mcp.json`, the bundled skill, and docs.
- The remote MCP server it connects to: `https://slaterule.com/mcp`, operated by SlateRule.
- The server manifest: `https://slaterule.com/.well-known/mcp/server.json`.

## Design notes

- The plugin declares no variables and stores no secrets or tokens. The remote server is keyless.
- The remote server is stateless and exposes only read-only public compliance and security checks over HTTPS (Streamable HTTP). `GET` and `DELETE` on `/mcp` return `405`.
- Nothing from this plugin runs locally.
