```json
{
  "run_id": "20261228-01",
  "task_id": "missav",
  "status": "no_change",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "commit_sha": "4b8b8827d2163c06831f8c6b3e1efd2313114fda",
  "commit_sha_role": "Earlier immutable evidence-report commit, not the tested source or current PR head.",
  "previous_report_head_sha": "fcc9f9d2ccacafc8a3483028a712a1c20b06e419",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/1",
  "pr_head_note": "The PR head moves with report edits; read it from the linked PR. The SHAs recorded here are historical.",
  "claims": [
    "No ordinary empty-card or basic page-navigation regression was reproduced on the pinned 0.0.19 adapter.",
    "Registry and pinned adapter both report 0.0.19."
  ],
  "evidence": {
    "adapter": "assets/sources/missav.js:12-15,225-257",
    "registry": "assets/sources/index.json:316-325",
    "list_contract": "docs/SOURCE_API.md:421-433",
    "historical_android": "tests/site-report.md:3-7,42; the 0.0.17 pass was on b3fa37e9eee5-dirty, not on base_sha."
  },
  "changed_paths": [
    "docs/agent-handoff/runs/20261228-01/missav.md"
  ],
  "tests": [
    {
      "kind": "historical_offline",
      "runtime": "Node.js v24.24.0",
      "scope": "Cards and listing methods with an in-memory page provider; registry metadata.",
      "cases": {
        "no_cards": "No items.",
        "missing_card_link": "No items.",
        "empty_link_target": "No items.",
        "single_page": "Page 1 of 1; no next page.",
        "next_page": "Page 1 of 2; next page present.",
        "last_page": "Page 2 of 2; no next page.",
        "omitted_page": "Defaults to page 1 of 1; no next page.",
        "registry_parity": "Source key and adapter version matched the registry."
      },
      "passed": 8,
      "total": 8,
      "exit_code": 0
    }
  ],
  "limitations": [
    "No successful nonempty card was exercised. No live site, HTTP, playback, account or device checks; current availability is unknown.",
    "This follow-up edits the report only; the adapter checks were not rerun."
  ],
  "artifact_policy": "AGENTS.md:13 keeps runnable harnesses and fixtures in the git-ignored root test/ directory. This report contains only the case descriptions and recorded outcomes.",
  "conflicts": [],
  "next_action": "No adapter change proposed. Reopen if a sanitized reproducible ordinary-parser regression becomes available."
}
```
