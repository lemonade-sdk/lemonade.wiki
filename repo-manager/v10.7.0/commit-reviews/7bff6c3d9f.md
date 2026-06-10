# 7bff6c3d9f

Verdict: **Needs Attention**
Author: @fl0rianr
PR: #1950

## Summary

Adds SHA256 and Git blob SHA1 content verification for model and backend downloads so corrupted or incomplete cached files are detected and redownloaded.

## Verdict Rationale

A post-approval commit removed an unused public API field (verified_hash) from DownloadResult, which is a minor API surface change that should be confirmed harmless before release.

## Maintainer To-Do

- Confirm that removing the verified_hash field from DownloadResult (http_client.h) does not break any external consumers or documented API; if it is a public API, consider a deprecation path or release note.

## Evidence

- **Review:** PR #1950 received inline review from @superm1 (MEMBER) across multiple rounds, covering SHA implementation design, library choice (OpenSSL vs mbedTLS), and TheRock upstream gap. @jeremyfowers (MEMBER) provided inline review identifying dead code (unused LEMONADE_USE_MBEDTLS_DIGEST define, unused verified_hash field) and approved the PR at 2026-06-01T19:21:30Z. Review was substantive and aligned with project philosophy of treating user-facing errors as bugs.
- **Post Approval Commits:** One commit (31bc9ec) was added after the first and only approval at 19:21:30Z: 'Drop unused digest verification plumbing' — removes the unused LEMONADE_USE_MBEDTLS_DIGEST compile definition, the verified_hash field from DownloadResult, and its three write sites. This is a pure dead-code cleanup that addresses @jeremyfowers' inline review comments; it does not add behavior, weaken tests, or alter security posture. However, it removes a field from a public-facing struct (http_client.h), which is a minor API surface change.
- **Tests:** Four new server download tests added (test_003 through test_006) covering real tiny-model download, corrupted GGUF magic redownload, SHA/Git-SHA corruption redownload, and valid cache reuse. Tests are gated behind LEMONADE_RUN_REAL_DOWNLOAD_TESTS=1 and GGUF magic tests behind LEMONADE_RUN_GGUF_MAGIC_TESTS=1, which is appropriate for CI. No evidence of test weakening or deletion.
- **Manual Release Testing:** The change affects download behavior (corrupted cache detection and redownload). Before release, verify that: (1) a cached GGUF file with broken magic header is properly detected and redownloaded; (2) a cached file with valid magic but wrong SHA is detected and redownloaded; (3) a valid cached file is reused without unnecessary redownload. These are covered by the new tests when LEMONADE_RUN_REAL_DOWNLOAD_TESTS=1 is set, but manual verification is recommended.
- **Api Compatibility:** The verified_hash field was added to DownloadResult (http_client.h) during the PR but removed by the post-approval cleanup commit. If DownloadResult is part of a public API consumed by external tools, the removal could be a breaking change. Internal usage: verified_hash was written in three places in http_client.cpp but never read anywhere, so it was dead code. The rest of the PR does not introduce breaking API changes — all new fields and functions are internal to the download pipeline.
- **Security:** SHA content verification is a positive security improvement. The implementation uses mbedTLS (mbedtls/md.h), a trusted, lightweight, multi-OS crypto library that the project already uses. Hash verification covers both SHA256 (for LFS objects) and Git blob SHA1 (for regular files), with proper git-sha1 format handling ('blob <size>\0' prefix). The mbedTLS dependency is wired via pkg-config with FetchContent fallback, which is a safe approach. No supply-chain or credential concerns.
- **Documentation:** No documentation changes needed — this is an internal download integrity feature. The backend_versions.json checksum format is self-documenting through the lookup path comments in the code.
