# PixiBB search: the archived UNAVAILABLE was not reproduced offline

The old Android report covers a different build. On the pinned fork, nine synthetic cases ran through the public plugin entry point. A usable result survived one unavailable detail; an unavailable-only listing did not become a false success. Neither a listing-level nor a card-level access denial was ignored. This is **not** a claim that the live site works.

**Historical run (9/9, ephemeral harness).** The executed command was `node -e` with the pinned source text and a temporary in-memory fixture runner as its program argument. The historical runner was not committed. It started with the pinned `assets/runtime/park_runtime.js` and `assets/sources/pixibb.js` in a fresh JS VM per case and injected a stub for `Park.__native.request` that only accepts mapped native GET requests and returns a synthetic body/status; the stub rejected all unexpected requests. The keyword had leading/trailing spaces and `+ & /?`; page and category varied. For a hit, the fixture had a `.featured__post-single .post-title a[href]` card and a synthetic article with a recognized category, an `h1`, and an `.entry-content` placeholder. No images were fetched. It used `body.search-no-results` for an explicit miss and an unmarked body for malformed input. The JSON records the test outcomes; the command below is a separate check you can rerun. No fixture files or logs are committed.

`commit_sha` identifies the exact source revision exercised (no product-code changes). The draft PR records the report branch head separately.

## Focused offline replay

Run this from a Git checkout that already has the pinned commit and its two blobs, with Node.js installed. This command reads only those Git objects; the Node invocation receives exactly their bytes on stdin. Its native transport is a synthetic fixture that rejects any unexpected method, mode or URL. Nothing is sent to the source. I ran the same Node invocation with the pinned bytes read via the GitHub connector. Expected result: `PASS 4/4 focused offline replay`. This checks listing errors and request shape only; it does not rerun the nine-case HTML matrix.

```bash
set -o pipefail
base_sha=e9df6b43783740a534580d86b00b71020ef22a54
{
  GIT_NO_LAZY_FETCH=1 git cat-file blob "$base_sha:assets/runtime/park_runtime.js" &&
    GIT_NO_LAZY_FETCH=1 git cat-file blob "$base_sha:assets/sources/pixibb.js"
} | node --input-type=commonjs -e 'const fs = require("node:fs"), vm = require("node:vm");
const assert = require("node:assert/strict");
const scripts = fs.readFileSync(0, "utf8");
const keyword = "  Demo + & /?  ", query = "?s=Demo+%2B+%26+%2F%3F";
const host = "https://hub.pixibb.com";
const cases = [
  {page: 1, status: 403, path: "/", error: "HTTP", errorStatus: 403},
  {page: 1, status: 503, path: "/", error: "HTTP", errorStatus: 503},
  {page: 1, status: 404, path: "/", error: "NOT_FOUND"},
  {page: 2, status: 404, path: "/page/2/"}
];
(async () => {
  for (const c of cases) {
    const seen = [];
    const sandbox = vm.createContext({ URL, URLSearchParams, Park: { __native: {
      async request(o) {
        const call = [o.method, o.mode, o.url];
        seen.push(call);
        assert.deepEqual(call, ["GET", "native", host + c.path + query]);
        return {status: c.status, headers: {}, body: "Fixture HTTP response", url: o.url};
      }
    } } });
    vm.runInContext(scripts, sandbox);
    assert.equal((await sandbox.Park.setup("pixibb", {})).version, "0.0.13");
    const r = await sandbox.Park.invoke("pixibb", "search", [{keyword, page: c.page}]);
    assert.deepEqual(seen, [["GET", "native", host + c.path + query]]);
    if (c.error) {
      assert.equal(r.ok, false);
      assert.equal(r.error.code, c.error);
      if (c.errorStatus) assert.equal(r.error.status, c.errorStatus);
    } else {
      assert.equal(r.ok, true);
      assert.deepEqual(JSON.parse(JSON.stringify(r.value)), {items: [], page: 2, hasNext: false});
    }
    console.log("PASS", c.page, c.status, c.error || "terminal page");
  }
  console.log("PASS 4/4 focused offline replay (" + process.version + ")");
})().catch(error => { console.error(error); process.exitCode = 1; });'
```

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
      ],
      "execution": "Historical run: Node v24.24.0 executed with -e and a temporary in-memory HTML fixture runner (Node VM, lxml with network disabled plus a limited DOM adapter). The full historical runner was not committed. The focused replay is a separate check, not a replay of these nine cases."
    },
    {
      "name": "Focused offline listing replay",
      "command": "Copy and run the full Bash block under Focused offline replay; its Node command was executed locally using the two pinned file contents from GitHub instead of the equivalent git cat-file stdin preparation.",
      "versions": "Node v24.24.0; no packages, DOM, browser, or site connection needed",
      "result": "4/4 passed, exit 0. Public runtime search path received one synthetic GET response per case; no real requests.",
      "cases": [
        "page 1: 403 remains HTTP 403",
        "page 1: 503 remains HTTP 503",
        "page 1: 404 returns NOT_FOUND",
        "page 2: 404 returns an empty terminal page"
      ],
      "assertions": "Every case checks the exact trim/encoded keyword, page path, native mode and one-request count. The focused replay does not exercise HTML parsing."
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
  "report_snapshot_sha": "c6a149fbca799fedf58a244731ac9b727b344b81"
}
```
