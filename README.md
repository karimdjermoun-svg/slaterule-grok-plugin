# SlateRule — connector plugin for Grok Bot, Grok Build and Cursor

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

One connector for the whole SlateRule suite. This plugin connects to a single hosted, keyless remote MCP server, `https://slaterule.com/mcp` (Streamable HTTP), which covers all 8 SlateRule instruments, and bundles one skill that tells the agent which tool to call. Nothing is installed or started locally: no `npx`, no Node.js. The server manifest is published at [https://slaterule.com/.well-known/mcp/server.json](https://slaterule.com/.well-known/mcp/server.json).

| Tool | What it checks | Input | Powered by |
|:--|:--|:--|:--|
| `suite_check_domain` | Combined SlateRule suite check: composite score and grade across DMARCPulse, EAAPulse, ScriptVouch, SignetRoom, VeriSBOM and BreachRate | `domain` | SlateRule hub |
| `check_dmarc_spf` | DMARC, SPF, DKIM, BIMI and MX email authentication posture | `domain` | DMARCPulse |
| `check_eaa_accessibility` | EU European Accessibility Act and WCAG 2.2 AA technical pre-audit | `url` | EAAPulse |
| `check_pci_scripts` | PCI DSS 4.0.1 Req. 6.4.3 / 11.6.1 script integrity and CSP headers on a payment or checkout page | `url` | ScriptVouch |
| `check_trust_room` | External buyer trust posture: TLS, security headers, security.txt, Trust Center readiness | `domain` | SignetRoom |
| `check_cra_sbom` | EU Cyber Resilience Act SBOM and CISA KEV readiness for a public GitHub repository | `repo` (`owner/repo`) or `sample` | VeriSBOM |
| `check_security_grade` | Deterministic external exposure and breach-readiness grade (0–950) | `domain` | BreachRate |
| `check_url_truth` | Link and phishing safety: verdict, truth score, homoglyph/punycode and mixed-script checks, redirect chain, DNS and domain age | `url` | URLTruth |
| `check_proofwyn_provenance` | Web trust and authenticity: A+ to F trust grade (0–100) across six pillars, HTTPS and redirect signals, security headers, SHA-256 scan attestation | `url` | Proofwyn |

No account, sign-up, or API key is required. All tools are read-only public checks. One SlateRule connection covers every sub-product.

## Install

Once listed, add **SlateRule** from the marketplace in Grok Bot (Settings → Plugins) or in Grok Build / Cursor (Customize → Marketplace).

### Manual MCP config (any MCP client that supports remote Streamable HTTP)

```json
{
  "mcpServers": {
    "slaterule": { "url": "https://slaterule.com/mcp" }
  }
}
```

Then restart the app or run **Developer: Reload Window**, open **Customize**, and confirm the `slaterule` remote MCP server and the `slaterule-compliance-checks` skill are listed.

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
- "Is this link safe to open: https://example.com/login?"
- "Check the web trust grade and authenticity signals for https://example.com."

Only check domains, URLs, and repositories you own or are authorized to assess. Results are automated technical pre-checks, not legal advice or certification.

## Layout

```text
.
├── .cursor-plugin/plugin.json          # plugin manifest
├── mcp.json                            # one remote MCP server: https://slaterule.com/mcp
├── server.json                         # MCP Registry manifest: com.slaterule/mcp
├── skills/slaterule-compliance-checks/ # SKILL.md: which tool to use, how to report
├── assets/logo.svg, assets/logo.png    # SlateRule Datum Monolith logo on a solid dark plate
├── PRIVACY.md  TERMS.md  SECURITY.md
└── LICENSE                             # MIT
```

## Privacy, terms, security

- [PRIVACY.md](PRIVACY.md) · [SlateRule privacy policy](https://slaterule.com/privacy)
- [TERMS.md](TERMS.md) · [SlateRule terms](https://slaterule.com/terms)
- [SECURITY.md](SECURITY.md) · security@slaterule.com

## License

MIT © 2026 SlateRule. See [LICENSE](LICENSE).
