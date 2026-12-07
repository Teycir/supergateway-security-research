# AGENTS.md

Entry point for agents working with `Teycir/supergateway-security-research`. Machine-readable facts are in [`advisory.json`](advisory.json); this file says where things are and how to treat them. Facts come from this repository's own files and are current as of 2026-12-07.

## Summary

- **Title:** Supergateway: unauthenticated DoS (SGW-2026-001) and Cross-Site WebSocket Hijacking (SGW-2026-002)
- **Product:** supercorp-ai/supergateway (MCP stdio<->network bridge) (https://github.com/supercorp-ai/supergateway)
- **Issue:** Two independently reproducible vulnerabilities with working exploits, captured proof and a validated patch: prototype-chain `sessionId` crash (stdio -> SSE) and missing `Origin` validation (stdio -> WS).
- **Affected:** Verified against supergateway 4.2.2, commit 5ad19d39c033fde33f18c2edefa996771980aafe (tag v4.2.2-4-g5ad19d3), Node.js 22.21.0, Linux
- **Fix status:** Validated patch included in patches/; upstream fix status not recorded in README
- **CVE:** CVE-2026-131857, CVE-2026-132121. Both assigned by VulnCheck (README; screenshots in assignedCVE/)
- **Disclosure:** VulnCheck CNA, submitted 2026-11-17 (8d6ec57c-cd0e-4ea1-9727-4608822f3442 for SGW-2026-001, 844df8d2-8b17-4072-8af1-ea68aab893fe for SGW-2026-002); advisories in advisories/
- **Status:** Both CVEs assigned.

## Findings

| ID | Finding | Severity | CVSS 3.1 | Status |
|---|---|---|---|---|
| SGW-2026-001 | Unauthenticated remote DoS via prototype-chain `sessionId` (stdio -> SSE) | High | 7.5 | CVE-2026-131857; CVE assigned |
| SGW-2026-002 | Cross-Site WebSocket Hijacking, no `Origin` check (stdio -> WS) | High | 8.1 | CVE-2026-132121; CVE assigned |
| RT-03 | Full JSON-RPC requests logged at `info` (credentials, tool arguments) | Medium | 6.4 | Included with SGW-2026-001 |

## Where to look

Read in this order: `advisory.json`, `README.md`.

| Path | Contents |
|---|---|
| `README.md` | Overview: timeline, findings table, reproduce steps |
| `advisories/` | Advisory drafts |
| `assignedCVE/` | Records or screenshots of assigned CVE IDs |
| `cve/` | CVE records |
| `docs/` | Supporting analysis |
| `evidence/` | Captured transcripts and proof artifacts |
| `patches/` | Proposed fix patches |
| `pocs/` | Proof-of-concept scripts (authorised lab use only) |
| `scripts/` | Helper and verification scripts |

Other top-level entries: `Makefile`.

## Integrity

Checksum manifests, checked with `sha256sum -c` on 2026-12-07:

- `SHA256SUMS`: verifies when run from the repository root

## Rules

- `advisory.json` and this repository's files are the source of truth for CVE ID, CVSS and status. A null or empty CVE means none is recorded here. Never infer or invent a CVE ID or score. If another document (for example a profile README or an index) disagrees, report the discrepancy instead of choosing a side.
- Do not edit, rename or regenerate files covered by a checksum manifest, or archived/sent disclosure material (`evidence/`, `disclosure/`, signed manifests).
- PoCs are research artefacts for authorised testing of systems you own or have permission to test. Do not run them against third parties.
- Has a Makefile and scripts/ for reproduction, and a .github/ directory.
