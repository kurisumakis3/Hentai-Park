```json
{
  "run_id": "20261228-01",
  "task_id": "pixibb-search",
  "status": "not_reproduced_offline",
  "repository": "kurisumakis3/Hentai-Park",
  "branch": "dota/20261228-01/pixibb-search",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "commit_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "commit_sha_role": "Tested source commit (same as base_sha), not the report or current PR head.",
  "report_snapshot_sha": "c6a149fbca799fedf58a244731ac9b727b344b81",
  "report_snapshot_role": "Earlier nine-case report; the separate four-case replay was documented later in previous_report_head_sha.",
  "previous_report_head_sha": "473ba2be3ccc6f19de3df0aa6379cbd676423dab",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/4",
  "pr_head_note": "The PR head moves with report edits; read it from the linked PR. The SHAs recorded here are historical.",
  "claims": [
    "No ordinary 0.0.13 search-parser defect was reproduced in the synthetic scenarios. These results do not justify changing the adapter or shared manifest."
  ],
  "evidence": {
    "archived_android": "tests/site-report.md:4,24 at base_sha; 0.0.12 search was UNAVAILABLE on b3fa37e9eee5-dirty.",
    "adapter": "assets/sources/pixibb.js:289-368,443-446,459-462 at base_sha; pinned version 0.0.13; listing and detail errors are distinct.",
    "template": "tools/source-templates/pixibb-pages.js:74-130,151-153 at base_sha; a transient detail failure propagates if no usable result remains.",
    "audit_class": "tests/android/src/SiteSuite.kt:308 at base_sha; UNAVAILABLE does not identify a selector or HTTP response."
  },
  "changed_paths": [
    "docs/agent-handoff/runs/20261228-01/pixibb-search.md"
  ],
  "tests": [
    {
      "kind": "author_reported_historical_offline",
      "name": "Public search entry point",
      "runtime": "Node.js v24.24.0; fork runtime and adapter at base_sha. In-memory synthetic requests rejected any unexpected URL, mode or method.",
      "cases": [
        "A trimmed and encoded keyword, duplicate and out-of-origin cards, a usable detail beside a 503, and a next link: the usable result and next link survived.",
        "Explicit empty-results marker: empty page, no next link.",
        "Unmarked blank layout: PARSE.",
        "All candidate details returned 503: HTTP 503 propagated.",
        "Listing returned 403: denial propagated.",
        "Page 2 listing returned 404: terminal empty page; request retained the keyword.",
        "Page 1 listing returned 404: NOT_FOUND.",
        "Category-filtered page 2: archive origin, page and encoded keyword retained.",
        "Candidate detail returned 403: denial propagated."
      ],
      "passed": 9,
      "total": 9,
      "exit_code": 0
    },
    {
      "kind": "historical_offline",
      "name": "Focused listing response comparison",
      "cases": [
        "Page 1, 403: HTTP 403",
        "Page 1, 503: HTTP 503",
        "Page 1, 404: NOT_FOUND",
        "Page 2, 404: terminal empty page"
      ],
      "scope": "One synthetic request per case; checked keyword trimming/encoding, page path and native mode. No HTML parsing. Separate from the nine-case run.",
      "passed": 4,
      "total": 4,
      "exit_code": 0
    }
  ],
  "limitations": [
    "The nine-case run used an in-memory lxml DOM adapter limited to the tested selectors; not a full browser DOM or Android WebView.",
    "No live site, media, account, cookies, Android or private logs. Current availability, real markup and the reason for the old UNAVAILABLE remain unknown.",
    "Report only. Neither historical matrix was rerun; no production or release changes."
  ],
  "artifact_policy": "AGENTS.md:13 keeps runnable harnesses and fixtures in the git-ignored root test/ directory. This report contains only the case descriptions and recorded outcomes.",
  "conflicts": [],
  "next_action": "Only revisit if new, non-sensitive evidence reproduces a specific ordinary search failure; an access restriction or server outage alone is not a parser regression."
}
```
