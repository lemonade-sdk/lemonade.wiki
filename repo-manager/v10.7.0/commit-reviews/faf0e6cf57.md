# faf0e6cf57

Verdict: **Clean**
Author: @ramkrishna2910
PR: #2129

## Summary

Follow-up to #2076: teaches the auto-labeling prompt about a new area::ci label and adds an explicit rule that test-coverage items are never labeled documentation.

## Verdict Rationale

A small, well-scoped 8-line prompt fix with one collaborator approval and no post-approval changes.

## Evidence

- **Review:** PR #2129 received one APPROVED review from @fl0rianr (COLLABORATOR) on 2026-06-07. The reviewer confirmed the code change is clean and noted a minor rollout wording nuance: schedule and issue_comment runs are priority-only and won't exercise the updated prompt for existing items — this is a documentation accuracy note, not a code concern. No inline review comments were filed.
- **Post Approval Commits:** No post-approval commits. The single commit (1fdd5dd) was approved before merging; the merge commit (faf0e6c) is the squashed/merge result.
- **Tests:** PR author performed local parser verification covering 5 cases (area::ci admission, at-most-one-area enforcement, co-occurrence with engine/type labels). The change adds 8 lines of prompt text and one label name to KNOWN_LABELS in .github/scripts/auto_label.py — no existing logic was modified. The change is small enough that local verification is adequate.
- **Manual Release Testing:** Not applicable. This is an internal GitHub Actions automation script change affecting issue/PR auto-labeling behavior. No CLI commands, GUI changes, or user-facing shipped behavior.
- **Api Compatibility:** No API changes. The change modifies an internal prompt string and adds a label name to a KNOWN_LABELS list in a GitHub Actions Python script.
- **Security:** No security concerns. The change only adds prompt text and a label name to an internal automation script. No credential handling, network calls, or code execution paths are affected.
- **Documentation:** The change updates the SYSTEM_PROMPT inside auto_label.py (internal LLM prompt documentation). No user-facing documentation updates are needed.
