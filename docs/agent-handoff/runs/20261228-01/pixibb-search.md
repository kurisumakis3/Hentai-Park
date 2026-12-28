# PixiBB search: the archived UNAVAILABLE was not reproduced offline

The old Android report covers a different build. On the pinned fork, nine synthetic cases ran through the public plugin entry point. A usable result survived one unavailable detail; an unavailable-only listing did not become a false success. Neither a listing-level nor a card-level access denial was ignored. This is **not** a claim that the live site works.

**Reproduction notes.** Start with the pinned `assets/runtime/park_runtime.js` and `assets/sources/pixibb.js` in a fresh JS VM per case. Inject a stub for `Park.__native.request` that only accepts mapped native GET requests and returns a synthetic body/status; reject all unexpected requests. Use a keyword with leading/trailing spaces and `+ & /?`; vary page and category. For a hit, the fixture has a `.featured__post-single .post-title a[href]` card and a synthetic article with a recognized category, an `h1`, and an `.entry-content` placeholder. No images are fetched. Use `body.search-no-results` for an explicit miss and an unmarked body for malformed input. The test matrix below states expected outcomes. No fixture files or logs are committed.

`commit_sha` identifies the exact source revision exercised (no product-code changes). The draft PR records the report branch head separately.

```json
{
  "run_id": "20261228-01",
  "task_id": "pixibb-search",
  "status": "not_reproduced_offline",
  "repository": "kurisumakis3/Hentai-Park",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "branch": "dota/20261228-01/pixibb-search",
  "claims": [
    "Exclusive changed file: docs/agent-handoff/runs/20261228-01/pixibb-search.md",
    "No ordinary search parser defect was reproduced on version 0.0.13 with the synthetic fixtures below. No plugin or shared manifest changes are justified by these results."
  ],
  "evidence": [
    {
      "path": "tests/site-report.md",
      "lines": "4,24",
      "note": "The historical Android site audit records pixibb 0.0.12/search UNAVAILABLE on b3fa37e9eee5-dirty, not on the tested base. That result is not a current diagnosis."
    },
    {
      "path": "assets/sources/pixibb.js",
      "lines": "289-368,443-446,459-462",
      "note": "Manifest and registered source at this base are 0.0.13; ordinary search delegates to htmlSearch then pixiListing. Listing/card errors are distinct."
    },
    {
      "path": "tools/source-templates/pixibb-pages.js",
      "lines": "74-130,151-153",
      "note": "The template keeps usable results through a transient per-card server error only if other entries can be returned; when none survive, it propagates that error."
    },
    {
      "path": "tests/android/src/SiteSuite.kt",
      "lines": "308",
      "note": "UNAVAILABLE is an Android audit failure class, not evidence about a specific selector or an HTTP response at this base."
    }
  ],
  "changed_paths": [
    "docs/agent-handoff/runs/20261228-01/pixibb-search.md"
  ],
  "tests": [
    {
      "name": "Offline public search invocation",
      "command": "node -e '<in-memory fixture runner>'",
      "versions": "Node v24.24.0; fork runtime and generated plugin pinned to base_sha",
      "entry": "Park.setup('pixibb', {}); Park.invoke('pixibb', 'search', [{keyword, page, filters}])",
      "result": "9/9 passed, exit 0; no remote requests. HTTP transport was a strict fixture map; an unexpected URL/mode/method fails the case.",
      "cases": [
        "trim + encode a keyword containing space, plus, ampersand, slash, question mark; duplicate card and out-of-origin link ignored; one valid synthetic detail survives one 503; next link retained",
        "recognized empty-results marker yields empty and no next",
        "unrecognized blank layout returns PARSE",
        "all candidate details return 503: HTTP 503 propagates",
        "403 on the listing stays denied",
        "page 2 listing 404 yields terminal empty page, preserving the keyword in the request",
        "page 1 listing 404 propagates NOT_FOUND",
        "category-filtered page 2 keeps archive origin, page and encoded term",
        "403 on a candidate detail propagates"
      ]
    }
  ],
  "limitations": [
    "Synthetic HTML parsed in memory using lxml (network disabled) plus a DOM/CSS adapter restricted to exercised selectors; not a real Android WebView, full browser DOM, or live-site contract.",
    "No live site, media, account, cookies, Android, or private logs. Site availability, real markup and the reason for the old UNAVAILABLE remain unknown.",
    "No production or release changes; an independent live checker was deliberately not run."
  ],
  "conflicts": [],
  "commit_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/4",
  "next_action": "Only revisit if new, non-sensitive evidence reproduces a specific ordinary search failure; an access restriction or server outage alone is not a parser regression.",
  "report_snapshot_sha": "f73640fc820ea9c61e8fb3dcae223312f6785c3d"
}
```
