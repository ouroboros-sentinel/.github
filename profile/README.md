# Ouroboros Sentinel

**Layer-1 MCP & AI-Agent Security Verification Authority** — [ouroboros-sentinel.dev](https://ouroboros-sentinel.dev)

Ouroboros Sentinel provides deterministic static verification, offline-verifiable `DSSE / in-toto v1` (`ES256`, RFC 7517 JWKS) Trust Passports, and runtime tool-schema pinning for Model Context Protocol (MCP) servers.

## Public Verification Surfaces

| Surface | Canonical Endpoint | Purpose |
|---|---|---|
| **Live MCP Security Index** | https://ouroboros-sentinel.dev/index | 1,016+ source-verified public MCP repositories |
| **Zero-Signup Repo / PR Scanner** | https://ouroboros-sentinel.dev/scan | Instant deterministic 16-rule static posture audit |
| **Trust Center & Independence Charter** | https://ouroboros-sentinel.dev/trust-center | Anti-Pay-to-Play charter, disputes & key rotation SLA |
| **Public ES256 JWKS Root of Trust** | https://ouroboros-sentinel.dev/.well-known/jwks.json | Offline verification keyset (`RFC 7517`) |
| **Signed Revocation Registry** | https://ouroboros-sentinel.dev/.well-known/revocations.json | ES256-signed fail-closed revocation ledger |

## Pinned Open-Source Repositories (MIT)

1. **[`ouroboros-sentinel/mcp-security-bench`](https://github.com/ouroboros-sentinel/mcp-security-bench) (`MIT`)** — 80-fixture adversarial MCP exploit & hard-negative safe corpus (`100% F1 / 0% FPR` vs. Bandit `60.4%` & Semgrep `28.6%` in public CI), plus zero-dependency `tools/verify_offline.py` and `tools/remote_mcp_posture.py`.
2. **[`nedjmekqr/ouroboros-sentinel`](https://github.com/nedjmekqr/ouroboros-sentinel) (`MIT` · PyPI `ouroboros-sentinel`)** — Open-source thin-client CLI, local zero-telemetry `sentinel-proxy` (stdio & loopback Streamable HTTP rug-pull firewall), and pinned SARIF 2.1.0 GitHub Action (`OpenSSF Scorecard 7.0/10`).

---

*Security, Controlled Pilots & Enterprise OEM Feeds: `security@ouroboros-sentinel.dev`*
