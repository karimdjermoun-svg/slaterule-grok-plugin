# SlateRule Compliance Checks — plugin for Grok Bot, Grok Build and Cursor

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Pre-deploy compliance and web-trust checks inside your agent. This plugin connects to one hosted, keyless remote MCP server, `https://slaterule.com/mcp` (Streamable HTTP, protocol `2025-06-18`), and bundles one skill that tells the agent which tool to call. Nothing is installed or started locally: no `npx`, no Node.js.

| Tool | What it checks | Input | Powered by |
|:--|:--|:--|:--|
| `suite_check_domain` | Combined SlateRule suite check: composite score and grade across the six instruments below | `domain` | SlateRule hub |
| `check_dmarc_spf` | DMARC, SPF, DKIM, BIMI and MX email authentication posture | `domain` | DMARCPulse |
| `check_eaa_accessibility` | EU European Accessibility Act and WCAG 2.2 AA technical pre-audit | `url` | EAAPulse |
| `check_pci_scripts` | PCI DSS 4.0.1 Req. 6.4.3 / 11.6.1 script integrity and CSP headers on a payment or checkout page | `url` | ScriptVouch |
| `check_trust_room` | External buyer trust posture: TLS, security headers, security.txt, Trust Center readiness | `domain` | SignetRoom |
| `check_cra_sbom` | EU Cyber Resilience Act SBOM and CISA KEV readiness for a public GitHub repository | `repo` (`owner/repo`) or `sample` | VeriSBOM |
| `check_security_grade` | Deterministic external exposure and breach-readiness grade (0–950) | `domain` | BreachRate |

No account, sign-up, or API key is required. All tools are read-only public checks.

## Install

Once listed, add **SlateRule Compliance Checks** from the marketplace in Grok Bot (Settings → Plugins) or in Grok Build / Cursor (Customize → Marketplace).

Until then, or to test locally, use the local plugin folder:

```sh
mkdir -p ~/.cursor/plugins/local
git clone https://github.com/karimdjermoun-svg/slaterule-grok-plugin.git ~/.cursor/plugins/local/slaterule
```

Then restart the app or run **Developer: Reload Window**, open **Customize**, and confirm the `slaterule` remote MCP server and the `slaterule-compliance-checks` skill are listed. (The Grok Build Terminal UI loads local plugins from `.grok/plugins/` or `~/.grok/plugins/` instead.)

### Manual MCP config (any MCP client that supports remote Streamable HTTP)

```json
{
  "mcpServers": {
    "slaterule": { "url": "https://slaterule.com/mcp" }
  }
}
```

### Command-line check

```sh
curl -s https://slaterule.com/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Try it

Ask the agent, for example:

- "Run the SlateRule suite check for example.com."
- "Check DMARC, SPF and DKIM for example.com."
- "Run a WCAG 2.2 AA / EAA pre-audit on https://example.com."
- "Check the payment page scripts on https://example.com against PCI DSS 6.4.3."
- "Is github.com/owner/repo ready for EU CRA SBOM requirements?"
- "Check the Trust Center posture and security.txt for example.com."
- "What is the BreachRate security grade for example.com?"

Only check domains, URLs, and repositories you own or are authorized to assess. Results are automated technical pre-checks, not legal advice or certification.

## Standalone options

If you prefer a local stdio server, or want one product on its own, these MIT packages run through `npx` (Node.js 18+):

| Product | npm package | Source |
|:--|:--|:--|
| VeriSBOM | `npx -y verisbom-mcp` | [karimdjermoun-svg/verisbom-mcp](https://github.com/karimdjermoun-svg/verisbom-mcp) |
| DMARCPulse | `npx -y dmarcpulse-mcp` | [karimdjermoun-svg/dmarcpulse-mcp](https://github.com/karimdjermoun-svg/dmarcpulse-mcp) |
| EAAPulse | `npx -y eaapulse-mcp` | [karimdjermoun-svg/eaapulse-mcp](https://github.com/karimdjermoun-svg/eaapulse-mcp) |
| ScriptVouch | `npx -y scriptvouch-mcp` | [karimdjermoun-svg/scriptvouch-mcp](https://github.com/karimdjermoun-svg/scriptvouch-mcp) |
| SignetRoom | `npx -y signetroom-mcp` | [karimdjermoun-svg/signetroom-mcp](https://github.com/karimdjermoun-svg/signetroom-mcp) |

Each product also hosts its own keyless remote Streamable HTTP endpoint:

| Product | Remote MCP URL |
|:--|:--|
| DMARCPulse | `https://getdmarcpulse.com/mcp` |
| EAAPulse | `https://eaapulse.com/mcp` |
| ScriptVouch | `https://scriptvouch.com/mcp` |
| SignetRoom | `https://signetroom.com/mcp` |
| VeriSBOM | `https://verisbom.com/mcp` |
| BreachRate | `https://breachrate.com/mcp` |

## Layout

```text
.
├── .cursor-plugin/plugin.json          # plugin manifest
├── mcp.json                            # one remote MCP server: https://slaterule.com/mcp
├── skills/slaterule-compliance-checks/ # SKILL.md: which tool to use, how to report
├── assets/logo.svg, assets/logo.png    # 512x512 logo on a solid dark plate
├── PRIVACY.md  TERMS.md  SECURITY.md
└── LICENSE                             # MIT
```

## Privacy, terms, security

- [PRIVACY.md](PRIVACY.md) · [SlateRule privacy policy](https://slaterule.com/privacy)
- [TERMS.md](TERMS.md) · [SlateRule terms](https://slaterule.com/terms)
- [SECURITY.md](SECURITY.md)

## License

MIT © 2026 SlateRule. See [LICENSE](LICENSE).
