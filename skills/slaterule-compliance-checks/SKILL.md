---
name: slaterule-compliance-checks
description: Run pre-deploy compliance, web-trust, link-safety, and authenticity checks with the single hosted SlateRule remote MCP server (combined suite check, DMARC/SPF/DKIM, EU EAA and WCAG 2.2 AA accessibility, PCI DSS 4.0.1 script integrity, Trust Center posture, EU CRA SBOM readiness, BreachRate security grade, URLTruth link safety, Proofwyn web trust grade). Use before shipping a release, landing page, checkout, or transactional email setup, or when the user asks for a compliance, accessibility, email-authentication, security.txt, security-grade, suspicious-link, or website-trust check.
---

# SlateRule compliance checks

Use the connected `slaterule` remote MCP server (`https://slaterule.com/mcp`) to check a domain, URL, or repository the user names. One connection covers all 8 SlateRule instruments. Only check targets the user owns or is authorized to assess.

## Which tool to use

| Goal | Tool | Input |
|:--|:--|:--|
| Overall compliance and web-trust snapshot for a domain | `suite_check_domain` | `domain` |
| DMARC / SPF / DKIM / BIMI / MX email authentication | `check_dmarc_spf` | `domain` |
| EU European Accessibility Act and WCAG 2.2 AA pre-audit | `check_eaa_accessibility` | `url` |
| PCI DSS 4.0.1 Req. 6.4.3 / 11.6.1 script integrity and CSP | `check_pci_scripts` | `url` |
| Trust Center, security.txt, TLS and header posture | `check_trust_room` | `domain` |
| EU Cyber Resilience Act SBOM and CISA KEV readiness | `check_cra_sbom` | `repo` (`owner/repo`) or `sample` |
| External exposure / breach-readiness grade (0–950) | `check_security_grade` | `domain` |
| Suspicious link, phishing, homoglyph, redirect chain, domain risk | `check_url_truth` | `url` |
| Website trust grade and authenticity signals (HTTPS, redirects, attestation) | `check_proofwyn_provenance` | `url` |

## How to report results

1. Summarize the grade, verdict, or status first, then list findings from most to least severe.
2. For each finding, give the concrete fix (record value, header, attribute, or file) the tool returned.
3. Include the report link the tool returned, when present.
4. Present results as automated technical pre-checks, not as legal advice or a certification.
5. If the server is unavailable, say so and link the matching web checker at https://slaterule.com instead of guessing results.
