# Release Review: v10.7.0

Verdict: **Needs Attention**

Two open maintainer todos from PR #2100 require manual verification of the /internal/* endpoint security model before release; all other release-surface changes have their maintainer todos completed.

## Prioritized To-Do

- P1: Verify the /internal/* endpoint security model: confirm startup warning fires on non-loopback bind with no key, admin-only key, and regular key; confirm two-key auth hierarchy works for remote clients.
- P1: Verify systemd RuntimeDirectory=/RUNTIME_DIRECTORY fallback in a deployed lemond service.
- P2: Smoke-test the new /metrics endpoint with API key and admin key configurations on AMD hardware.
- P2: Verify multi-model `lemonade bench` preflight, deduplication, and comparison mode with a real model.
- P2: Spot-check updated Docker and Debate Arena docs for config.json accuracy after LEMONADE_* env var removal.

## Evidence

- **Commit Coverage:** 72 PRs reviewed between v10.6.0 and v10.7.0 (52 Clean, 20 Needs Attention). Review coverage is strong with substantive maintainer engagement from @fl0rianr, @jeremyfowers, @kenvandine, @bitgamma, and others. Most PRs received adequate review; a few documentation-only PRs merged without formal approval which is acceptable for their scope.
- **Blockers:** No P0 blockers. The two open items from PR #2100 (/internal/* endpoint security verification) are P1 manual checks, not code defects. No unresolved commit reviews with Blocker or critical security findings.
- **Manual Release Testing:** All PR-specific manual testing todos are completed except the two from PR #2100 (internal endpoint security) and one from PR #2167 (systemd runtime dir). The release benefits from extensive CI coverage across Linux, macOS, Windows, ARM64, Docker, and multiple distros.
- **Api Compatibility:** Several behavioral defaults changed: WebSocket binding now defaults to 127.0.0.1 (PR #2034), /pull defaults to cache-first (PR #2065), `lemonade list` output is now two-sectioned (PR #2086), and LEMONADE_* env var migration was removed (PR #2106). All breaking changes are documented and have completed maintainer verification. The /internal/* endpoint security model change (PR #2100) is the most significant API-adjacent change and requires pre-release verification.
- **Security:** Multiple security fixes shipped this release: prompt injection guard in MarkdownMessage (PR #2016), NPU cache path traversal fix (PR #2017), Tauri openExternal URL validation (PR #2019), /web-app/ path traversal fix (PR #2084), and WebSocket localhost default (PR #2034). The /internal/* endpoint security model shift (PR #2100) relaxes loopback restriction in favor of key-based auth and needs manual verification. SHA256 download verification (PR #1950) adds integrity protection. Overall security posture improved significantly.
- **Documentation:** Documentation updates are comprehensive: Fedora install guide (PR #2029), Debian 13 NPU instructions (PR #2114), working groups charters (PR #2079), auto-tune roadmap (PR #2138), API doc model name updates (PR #2087), and Docker/Debate Arena config.json migration (PR #2106). All doc changes received adequate review.
