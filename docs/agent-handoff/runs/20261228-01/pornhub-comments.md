```json
{
  "run_id": "20261228-01",
  "task_id": "pornhub-comments",
  "status": "WAITING_FOR_OPENGHOST_REVIEW",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "commit_sha": "eae17a521f0bdd9ec4eeb3e3eab5a672ac8da77d",
  "commit_sha_role": "Earlier immutable evidence-report commit, not the tested source or current PR head.",
  "previous_report_head_sha": "70b58a790dcbb982e9a77a69b9b091070b8011fa",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/3",
  "pr_head_note": "The PR head moves with report edits; read it from the linked PR. The SHAs recorded here are historical.",
  "claims": [
    "The archived 0.0.17 Android comments PARSE is not a result for 0.0.19.",
    "Between the clean comparison revisions, the explicit mobile zero changed from PARSE to an empty page with no next page. The guard was added in 0.0.18; the 0.0.18 and 0.0.19 comments methods match.",
    "Unknown or contradictory mobile counts, an absent wrapper and a malformed visible row still returned PARSE. Normal desktop and mobile rows survived; mobile duplicate and hidden rows were skipped."
  ],
  "evidence": {
    "archived_android": "tests/site-report.md:3-4,46 at base_sha; 0.0.17 on b3fa37e9eee5-dirty.",
    "old_method": "assets/sources/pornhub.js:116-154 at b3fa37e9eee5dc3c0d7aab70dedfcec908b0908f",
    "zero_guard": "assets/sources/pornhub.js:139-144 at f2a772dab54ae36ee64062ac6ea7098db5a94d93",
    "pinned_method_and_version": "assets/sources/pornhub.js:12,128-172 and assets/sources/index.json:357-362 at base_sha",
    "comments_contract": "docs/i18n/en/SOURCE_API.md:723-739 at base_sha"
  },
  "changed_paths": [
    "docs/agent-handoff/runs/20261228-01/pornhub-comments.md"
  ],
  "tests": [
    {
      "kind": "historical_offline",
      "name": "Comments method comparison",
      "runtime": "Node.js v24.24.0; in-memory page, DOM and formatter doubles; no transport.",
      "cases": {
        "mobile": [
          "Explicit zero with empty wrapper",
          "Unknown count",
          "Positive count with empty wrapper",
          "Zero with missing wrapper",
          "Zero with malformed visible row",
          "Valid row with duplicate and hidden rows"
        ],
        "desktop": [
          "Explicit zero",
          "Unknown count",
          "Valid row"
        ],
        "route": [
          "Missing comments route"
        ]
      },
      "result": "10 cases passed on each of two revisions. Only the explicit mobile zero changed. Successful results checked page, hasNext and ID/body; stub invocation counts were checked."
    },
    {
      "kind": "historical_offline",
      "name": "Focused mobile comparisons",
      "cases": [
        "Empty wrapper, explicit zero",
        "Empty wrapper, positive count",
        "Empty wrapper, unknown count",
        "Missing wrapper, explicit zero"
      ],
      "old_results": [
        "PARSE",
        "PARSE",
        "PARSE",
        "PARSE"
      ],
      "base_results": [
        "empty",
        "PARSE",
        "PARSE",
        "PARSE"
      ],
      "passed": 8,
      "total": 8,
      "exit_code": 0
    },
    {
      "kind": "not_run",
      "name": "Networked Android site suite",
      "reason": "Not an offline parser check (tests/README.md:27-29; tests/android/src/SiteSuite.kt:761-780)."
    }
  ],
  "limitations": [
    "No input or trace for the dirty Android run. The synthetic comparison cannot identify its unique cause.",
    "No live site, Android client, real HTML parser or sanitizer was exercised. No production fix follows from this sample.",
    "This is a report-only edit; parser comparisons were not rerun."
  ],
  "artifact_policy": "AGENTS.md:13 keeps runnable harnesses and fixtures in the git-ignored root test/ directory. This report contains only the case descriptions and recorded outcomes.",
  "conflicts": [],
  "next_action": "Await OpenGhost review; investigate a different concrete mismatch only with a sanitized offline fixture."
}
```
