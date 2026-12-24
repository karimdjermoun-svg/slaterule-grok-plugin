---
name: slaterule-compliance-checks
description: Run pre-deploy compliance and web-trust checks with the SlateRule MCP servers (EU CRA SBOM readiness, DMARC/SPF/DKIM, EU EAA and WCAG 2.2 AA accessibility, PCI DSS 4.0.1 script integrity, Trust Center posture). Use before shipping a release, landing page, checkout, or transactional email setup, or when the user asks for a compliance, accessibility, email-authentication, or security.txt check.
---

# SlateRule compliance checks

Use the connected SlateRule MCP servers to check a domain, URL, or repository the user names. Only check targets the user owns or is authorized to assess.

## Which tool to use

| Goal | MCP server | Tool |
|:--|:--|:--|
| EU Cyber Resilience Act SBOM readiness for a public repo | `verisbom` | `check_repo_cra_readiness` |
| Draft an OpenVEX statement | `verisbom` | `generate_openvex_statement` |
| CRA Annex VII checklist | `verisbom` | `get_cra_annex_vii_checklist` |
| DMARC / SPF / DKIM for a domain | `dmarcpulse` | `check_domain_dmarc` |
| SPF 10-DNS-lookup limit | `dmarcpulse` | `check_spf_lookups` |
| Draft a DMARC record | `dmarcpulse` | `generate_dmarc_record` |
| WCAG 2.2 AA findings for a URL | `eaapulse` | `check_url_wcag` |
| EU European Accessibility Act readiness | `eaapulse` | `check_eaa_readiness` |
| Accessibility statement outline | `eaapulse` | `generate_eaa_statement_outline` |
| PCI DSS 4.0.1 Req. 6.4.3 / 11.6.1 script inventory | `scriptvouch` | `check_pci_scripts` |
| Draft a CSP Report-Only header | `scriptvouch` | `generate_csp_report_only` |
| SRI guidance | `scriptvouch` | `get_sri_guidance` |
| Trust Center / security.txt posture | `signetroom` | `check_trust_posture` |
| Subprocessor RSS feed draft | `signetroom` | `generate_subprocessor_rss` |
| Trust Center checklist | `signetroom` | `get_trust_center_checklist` |

## How to report results

1. Summarize the grade or status first, then list findings from most to least severe.
2. For each finding, give the concrete fix (record value, header, attribute, or file) the tool returned.
3. Present results as automated technical pre-checks, not as legal advice or a certification.
4. If a server is unavailable, say so and link the matching web checker instead of guessing results.
