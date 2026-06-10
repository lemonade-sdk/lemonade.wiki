# f7b5cadc52

Verdict: **Clean**
Author: @noamsto
PR: #2044

## Summary

Adds a LEMONADE_GGML_HIP_PATH environment variable to let non-FHS installs (NixOS, Guix, custom prefixes) locate the GGML HIP plugin for ROCm acceleration on AMD GPUs.

## Verdict Rationale

Well-scoped change with thorough review, complete test coverage (C++ unit test and Python regression tests), and documentation updated.

## Evidence

- **Review:** PR #2044 was reviewed by @fl0rianr (COLLABORATOR/maintainer). The reviewer raised three concrete follow-ups: use the non-throwing filesystem overload for user-controlled input, add regression tests in the system-backend test file, and document the new env var. The author addressed all three in a follow-up commit (d9f7861). The reviewer confirmed all concerns were addressed and approved. The reviewer has subject-matter expertise in the system/backend area. The review aligns with the project philosophy of treating user error as a bug — the env var provides an escape hatch so non-FHS packagers aren't blocked.
- **Post Approval Commits:** No post-approval commits. The second commit (d9f7861, hardening + tests) was the tip of the PR when @fl0rianr approved at 2026-05-31T20:52:39Z. The merge commit (f7b5cad) is the squash/merge into main.
- **Tests:** Two test files added/modified: (1) test/cpp/test_ggml_hip_path.cpp — a standalone C++ unit test exercising basename matching, versioned sonames, case-insensitivity, non-throwing behavior on malformed paths, and directory rejection. (2) test/test_llamacpp_system_backend.py — two gated Python regression tests (test_005a valid override, test_005b invalid path/directory) against the system backend's observable HIP-plugin message. Tests are gated on /sys/class/kfd so they skip on non-AMD CI, which is appropriate. No existing tests weakened or deleted.
- **Manual Release Testing:** LEMONADE_GGML_HIP_PATH is an opt-in environment variable; default behavior on Debian/Ubuntu/Arch is unchanged. No manual release testing required.
- **Api Compatibility:** No breaking changes. A new environment variable is added; existing behavior is preserved. The variable is scoped to Linux (#ifdef __linux__) and only affects the HIP-plugin availability gate.
- **Security:** The implementation uses the non-throwing fs::is_regular_file(path, ec) overload to safely handle user-controlled paths without exceptions. A basename sanity check (libggml-hip*.so*, case-insensitive) prevents accidental false-positive availability. The path is explicitly not forwarded to ggml's loader, so it cannot be used to inject arbitrary libraries. No security concerns.
- **Documentation:** docs/guide/configuration/llamacpp.md updated with a new subsection in the System backend section documenting LEMONADE_GGML_HIP_PATH, including the filename rule, the Linux-only scope, and the caveat that it only affects availability detection (not the actual loader path).
