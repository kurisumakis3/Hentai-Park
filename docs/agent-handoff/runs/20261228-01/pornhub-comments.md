```json
{
  "run_id": "20261228-01",
  "task_id": "pornhub-comments",
  "status": "WAITING_FOR_OPENGHOST_REVIEW",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "claims": [
    {
      "fact": "The recorded Android failure is a comments PARSE on adapter 0.0.17 at a dirty revision, not a result for pinned 0.0.19.",
      "evidence": [
        "old-report",
        "current-manifest"
      ]
    },
    {
      "fact": "For the same synthetic mobile structure (explicit zero count, empty wrapper), the old parser throws PARSE; the current parser returns items:[] and hasNext:false. This guard was added in 0.0.18; the complete comments() method at 0.0.19 equals that at 0.0.18.",
      "evidence": [
        "old-method",
        "zero-guard",
        "current-method",
        "fixture"
      ]
    },
    {
      "fact": "The current parser does not treat all missing rows as a success. Unknown count, contradictory positive count, missing wrapper and malformed visible row still return PARSE in the fixture. A normal desktop or mobile comment is retained; the mobile duplicate and hidden row are skipped.",
      "evidence": [
        "current-method",
        "contract",
        "fixture"
      ]
    }
  ],
  "evidence": {
    "old-report": "tests/site-report.md:3-4,46 @ e9df6b43783740a534580d86b00b71020ef22a54",
    "current-manifest": "assets/sources/index.json:357-362; assets/sources/pornhub.js:12 @ e9df6b43783740a534580d86b00b71020ef22a54",
    "old-method": "assets/sources/pornhub.js:116-154 @ b3fa37e9eee5dc3c0d7aab70dedfcec908b0908f",
    "zero-guard": "assets/sources/pornhub.js:139-144 @ f2a772dab54ae36ee64062ac6ea7098db5a94d93",
    "current-method": "assets/sources/pornhub.js:128-172 @ e9df6b43783740a534580d86b00b71020ef22a54",
    "contract": "docs/i18n/en/SOURCE_API.md:723-739 @ e9df6b43783740a534580d86b00b71020ef22a54",
    "fixture": "tests entries below; no site requests, accounts, remote fixture or media samples."
  },
  "changed_paths": [
    "docs/agent-handoff/runs/20261228-01/pornhub-comments.md"
  ],
  "tests": [
    {
      "command": "node -",
      "stdin": "Node v24.24.0; a vm context evaluated only the exact comments() method per revision. The page/HTTP return values, DOM selectors and body formatter were in-memory doubles. Default first-page requests used no transport.",
      "matrix": [
        "mobile: explicit zero; unknown; positive but empty; zero with absent wrapper; zero with malformed visible row; valid row + duplicate + hidden",
        "desktop: explicit zero; unknown; valid row",
        "missing comments route"
      ],
      "observed": "pass: 10 cases x 2 revisions. Only the explicit mobile zero changed (PARSE -> empty). Checked page, hasNext, ID/body on success and stub invocation counts."
    },
    {
      "command": "node -e 'const fs=require(\"node:fs\"),A=require(\"node:assert/strict\"),V=require(\"node:vm\");(async()=>{for(const [v,file] of JSON.parse(fs.readFileSync(0,\"utf8\")).entries()){const m=file.match(/^  async comments\\([\\s\\S]*?^  },$/m);A.ok(m);for(const [count,wrapper] of [[\"( 0 )\",true],[\"(2)\",true],[\"\",true],[\"(0)\",false]]){const area={querySelector:()=>null,querySelectorAll:()=>[]},P={error:c=>Object.assign(Error(c),{code:c}),html:{text:x=>x||\"\",parse:()=>({querySelector:()=>wrapper?area:null})}},ctx={BASE:\"\",validId:()=>\"\",getPage:async()=>({html:\"/comment/show?id=\"+[].length,doc:{querySelector:s=>s.startsWith(\"a.\")?count:null}}),http:{get:async()=>({body:\"\"}),ensureOk:x=>x}};let out;try{const f=V.runInNewContext(\"({\"+m[0]+\"}).comments\",{Park:P});const r=await f.call(ctx,\"\",{});A.equal(r.hasNext,false);A.equal(r.items.length,0);out=\"empty\";}catch(e){if(e.code!==\"PARSE\")throw e;out=e.code;}A.equal(out,(v===1&&count===\"( 0 )\"&&wrapper)?\"empty\":\"PARSE\");console.log(v,count||\"unknown\",wrapper,out);}}})().catch(e=>{console.error(e);process.exitCode=1});'",
      "stdin": "JSON array of the two method strings. To reconstruct in an existing clone, pipe stdout of the next field into command; no network needed.",
      "input_from_existing_clone": "node -e 'const c=require(\"node:child_process\");console.log(JSON.stringify(process.argv.slice(1).map(s=>c.execFileSync(\"git\",[\"show\",s+\":assets/sources/pornhub.js\"],{encoding:\"utf8\"}).match(/^  async comments\\([\\s\\S]*?^  },$/m)[0])))' b3fa37e9eee5dc3c0d7aab70dedfcec908b0908f e9df6b43783740a534580d86b00b71020ef22a54",
      "observed": "pass, exit 0: old=[PARSE,PARSE,PARSE,PARSE], base=[empty,PARSE,PARSE,PARSE]. This focused 8-comparison replay used method bytes from the fork."
    },
    {
      "command": "python3 tests/run_sites.py --keys pornhub",
      "observed": "not_run",
      "reason": "Networked Android suite, not an offline parser test (tests/README.md:27-29; tests/android/src/SiteSuite.kt:761-780)."
    }
  ],
  "limitations": [
    "No input or per-attempt trace for the dirty historical run: the synthetic case cannot establish its unique cause.",
    "Fixtures test the adapter entry point, not the real service, HTML parser, sanitizer, Android client or current site availability. No production fix justified by this sample."
  ],
  "conflicts": [],
  "commit_sha": "eae17a521f0bdd9ec4eeb3e3eab5a672ac8da77d",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/3",
  "next_action": "Await OpenGhost review; investigate a different concrete mismatch only with a sanitized offline fixture.",
  "commit_sha_scope": "Immutable evidence commit. The current branch tip (report metadata only) is recorded in the PR body."
}
```
