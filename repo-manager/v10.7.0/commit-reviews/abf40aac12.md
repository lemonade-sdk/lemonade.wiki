# abf40aac12

Verdict: **Needs Attention**
Author: @superm1
PR: #1997

## Summary

Removes hardcoded /tmp and predictable paths across CI workflows, server backends, and CLI tools to mitigate TOCTOU attacks, and adds proper XDG_RUNTIME_DIR setup in CI environments.

## Verdict Rationale

The macOS tray plist now logs to /Users/Shared/ which is a user-visible behavior change that should be manually tested before release.

## Maintainer To-Do

- Manually test macOS tray launcher startup and logging to /Users/Shared/ on a real macOS system before release.
- Verify that the Docker container smoke test works end-to-end with the new XDG_RUNTIME_DIR=/run/lemonade setup inside the container.

## Evidence

- **Review:** PR #1997 was reviewed by @fl0rianr who provided substantive inline comments on the get_runtime_dir() fallback behavior (noting it partially reintroduced shared-temp-root risk) and flagged a macOS regression where launchd-started lemond would fail without XDG_RUNTIME_DIR set. The author addressed all concerns, and @fl0rianr approved on the final commit (5eb19ed) at 2026-05-23T23:39:32Z. The review applied sound security reasoning consistent with the project's design tenets.
- **Post Approval Commits:** No commits were added after the first and only approval. The PR had 8 commits total, all authored by @superm1, with the final commit (5eb19ed) being 'Correct documentation and go back to temp path for mac'.
- **Tests:** Tests in test/server_env_vars.py and test/utils/test_models.py were updated to use temp directories instead of hardcoded /tmp paths. The CI ran all workflows successfully including cpp_server_build_test_release, linux_distro_builds, server_download_registry, docker-smoke-test, and platform-specific tests (macOS, Windows, Linux). No evidence of test weakening or deletion.
- **Manual Release Testing:** The macOS tray plist (com.lemonade.tray.plist.in) now logs to /Users/Shared/lemonade-tray.out.log and /Users/Shared/lemonade-tray.err.log instead of /tmp/. This is a user-visible change on macOS that should be verified before release. The Dockerfile also now sets XDG_RUNTIME_DIR=/run/lemonade inside the container.
- **Api Compatibility:** The get_runtime_dir() function behavior changed: on macOS it now creates a lemonade subdirectory in the system temp path; on Unix it throws instead of falling back to /tmp. This is a behavioral change but does not constitute a documented API breaking change. The path_utils.h header doc was updated to reflect the new throw-on-failure behavior.
- **Security:** This is a security improvement commit. It replaces hardcoded /tmp paths with randomized, private subdirectories using std::random_device and steady_clock nonces across recipe_import.cpp, sd_server.cpp, and whisper_server.cpp. CI workflows now use $RUNNER_TEMP with private XDG_RUNTIME_DIR directories. The changes reduce TOCTOU attack surface by eliminating predictable shared paths.
- **Documentation:** docs/dev/getting-started.md was updated to reflect that runtime files on Linux use $XDG_RUNTIME_DIR/lemonade when set, and on macOS the per-user temporary directory is used. The header doc in path_utils.h was corrected to match the new throw behavior.
