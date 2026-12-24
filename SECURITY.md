# Security

## Reporting a vulnerability

Please do not open a public issue for a security problem. Email **karim@247midlar.is** with "SlateRule plugin security" in the subject, a description, and steps to reproduce. We aim to acknowledge reports within 3 business days.

## Scope

- This repository: the plugin manifest, `mcp.json`, the bundled skill, and docs.
- The MCP servers it starts: [verisbom-mcp](https://github.com/karimdjermoun-svg/verisbom-mcp), [dmarcpulse-mcp](https://github.com/karimdjermoun-svg/dmarcpulse-mcp), [eaapulse-mcp](https://github.com/karimdjermoun-svg/eaapulse-mcp), [scriptvouch-mcp](https://github.com/karimdjermoun-svg/scriptvouch-mcp), [signetroom-mcp](https://github.com/karimdjermoun-svg/signetroom-mcp).

## Design notes

- The plugin declares no variables and stores no secrets or tokens.
- The MCP servers have zero runtime dependencies and make only read-only HTTPS GET requests to public, keyless SlateRule APIs for the target passed to a tool.
- `npx -y <package>` runs the latest published version of each package from npm.
