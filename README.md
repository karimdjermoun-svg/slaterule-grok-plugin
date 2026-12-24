# SlateRule Compliance Checks — plugin for Grok Bot, Grok Build and Cursor

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Pre-deploy compliance and web-trust checks inside your agent. This plugin bundles five MIT-licensed, zero-dependency stdio MCP servers plus one skill that tells the agent which tool to call.

| MCP server | npm package | What it checks | Tools |
|:--|:--|:--|:--|
| `verisbom` | [`verisbom-mcp`](https://github.com/karimdjermoun-svg/verisbom-mcp) | EU Cyber Resilience Act (CRA) SBOM readiness, OpenVEX, Annex VII checklist | `check_repo_cra_readiness`, `generate_openvex_statement`, `get_cra_annex_vii_checklist` |
| `dmarcpulse` | [`dmarcpulse-mcp`](https://github.com/karimdjermoun-svg/dmarcpulse-mcp) | DMARC, SPF 10-lookup limit, DKIM; DMARC record drafts | `check_domain_dmarc`, `check_spf_lookups`, `generate_dmarc_record` |
| `eaapulse` | [`eaapulse-mcp`](https://github.com/karimdjermoun-svg/eaapulse-mcp) | WCAG 2.2 AA and EU European Accessibility Act pre-audits | `check_url_wcag`, `check_eaa_readiness`, `generate_eaa_statement_outline` |
| `scriptvouch` | [`scriptvouch-mcp`](https://github.com/karimdjermoun-svg/scriptvouch-mcp) | PCI DSS 4.0.1 Req. 6.4.3 / 11.6.1 script inventory, CSP, SRI | `check_pci_scripts`, `generate_csp_report_only`, `get_sri_guidance` |
| `signetroom` | [`signetroom-mcp`](https://github.com/karimdjermoun-svg/signetroom-mcp) | Trust Center posture, security.txt, subprocessor RSS | `check_trust_posture`, `generate_subprocessor_rss`, `get_trust_center_checklist` |

No account, sign-up, or API key is required. Requires Node.js 18 or newer (for `npx`).

## Install

Once listed, add **SlateRule Compliance Checks** from the marketplace in Grok Bot (Settings → Plugins) or in Grok Build / Cursor (Customize → Marketplace).

Until then, or to test locally, use the local plugin folder:

```sh
mkdir -p ~/.cursor/plugins/local
git clone https://github.com/karimdjermoun-svg/slaterule-grok-plugin.git ~/.cursor/plugins/local/slaterule
```

Then restart the app or run **Developer: Reload Window**, open **Customize**, and confirm the five MCP servers and the `slaterule-compliance-checks` skill are listed. (The Grok Build Terminal UI loads local plugins from `.grok/plugins/` or `~/.grok/plugins/` instead.)

### Manual MCP config (any MCP client)

```json
{
  "mcpServers": {
    "verisbom":   { "command": "npx", "args": ["-y", "verisbom-mcp"] },
    "dmarcpulse": { "command": "npx", "args": ["-y", "dmarcpulse-mcp"] },
    "eaapulse":   { "command": "npx", "args": ["-y", "eaapulse-mcp"] },
    "scriptvouch":{ "command": "npx", "args": ["-y", "scriptvouch-mcp"] },
    "signetroom": { "command": "npx", "args": ["-y", "signetroom-mcp"] }
  }
}
```

## Try it

Ask the agent, for example:

- "Check DMARC, SPF and DKIM for example.com."
- "Run a WCAG 2.2 AA / EAA pre-audit on https://example.com."
- "Check the payment page scripts on https://example.com against PCI DSS 6.4.3."
- "Is github.com/owner/repo ready for EU CRA SBOM requirements?"
- "Check the Trust Center posture and security.txt for example.com."

Only check domains, URLs, and repositories you own or are authorized to assess. Results are automated technical pre-checks, not legal advice or certification.

## Layout

```text
.
├── .cursor-plugin/plugin.json          # plugin manifest
├── mcp.json                            # five stdio MCP servers (npx -y <package>)
├── skills/slaterule-compliance-checks/ # SKILL.md: which tool to use, how to report
├── assets/logo.svg, assets/logo.png    # 512x512 logo on a solid dark plate
├── PRIVACY.md  TERMS.md  SECURITY.md
└── LICENSE                             # MIT
```

## Coming later: BreachRate and the SlateRule suite check

BreachRate and the combined SlateRule suite check are not part of this plugin yet. They will be added as a hosted Streamable HTTP server (`{ "type": "http", "url": "https://slaterule.com/mcp" }`) once that endpoint is deployed and returns a working MCP response. It is not listed in `mcp.json` today because `https://slaterule.com/mcp` is not live yet.

## Privacy, terms, security

- [PRIVACY.md](PRIVACY.md) · [SlateRule privacy policy](https://slaterule.com/privacy)
- [TERMS.md](TERMS.md) · [SlateRule terms](https://slaterule.com/terms)
- [SECURITY.md](SECURITY.md)

## License

MIT © 2026 SlateRule. See [LICENSE](LICENSE).
