```json
{
  "run_id": "20261228-01",
  "task_id": "missav",
  "status": "no_change",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "claims": [
    {
      "scope": "assets/sources/missav.js:225-257",
      "result": "No regression reproduced in neutral empty-card handling or basic page navigation."
    },
    {
      "scope": "assets/sources/index.json:316-325",
      "result": "Registry entry and pinned adapter both advertise 0.0.19."
    }
  ],
  "evidence": [
    {
      "path": "assets/sources/missav.js",
      "lines": "12-15,225-257",
      "observation": "Only the two selected ordinary methods were evaluated. The page provider was replaced with an in-memory function."
    },
    {
      "path": "docs/SOURCE_API.md",
      "lines": "421-433",
      "observation": "List response fields include items, page, totalPages and hasNext."
    },
    {
      "path": "tests/site-report.md",
      "lines": "3-7,42",
      "observation": "Historical Android sampling on b3fa37e9eee5-dirty marked 0.0.17 passed; it is not a runtime result for this revision."
    }
  ],
  "changed_paths": [
    "docs/agent-handoff/runs/20261228-01/missav.md"
  ],
  "tests": [
    {
      "kind": "offline",
      "runtime": "Node.js v24.24.0",
      "scope": "8 checks: no cards, missing link, empty href, one page, next page, last page, omitted page, registry parity.",
      "command": "node --input-type=commonjs -e 'const fs=require(\"node:fs\"),vm=require(\"node:vm\"),assert=require(\"node:assert/strict\");let f;if(process.env.CASE)f=JSON.parse(process.env.CASE);else{const s=fs.readFileSync(\"assets/sources/missav.js\",\"utf8\").split(\"\\n\");const m=JSON.parse(fs.readFileSync(\"assets/sources/index.json\",\"utf8\")).sources.find(x=>x.key===\"missav\");f={methods:s.slice(224,257).join(\"\\n\"),versionLine:s[13],entry:m};}const a=vm.runInNewContext(\"({\"+f.methods+\"})\",Object.create(null),{codeGeneration:{strings:false,wasm:false}});const doc=(cards=[],links=[])=>({querySelectorAll:q=>q===\".thumbnail\"?cards:q===\"a[href]\"?links.map(h=>({getAttribute:()=>h})):[]});(async()=>{const passed=[];for(const [k,c] of [[\"no_cards\",[]],[\"no_link\",[{querySelector:()=>null}]],[\"empty_href\",[{querySelector:s=>s.startsWith(\"a\")?{getAttribute:()=>\"\"}:{}}]]]){assert.equal(a.cards(doc(c)).length,0,k);passed.push(k);}for(const [k,p,h,e] of [[\"single\",1,[],[1,1,false]],[\"next\",1,[\"?page=2\"],[1,2,true]],[\"last\",2,[\"?page=1\",\"?page=2\"],[2,2,false]],[\"default\",undefined,[],[1,1,false]]]){a.getPage=async()=>({doc:doc([],h)});const r=await a.listing(\"\",{page:p});assert.deepEqual([r.page,r.totalPages,r.hasNext],e,k);assert.equal(r.items.length,0,k);passed.push(k);}assert.equal(f.entry.key,\"missav\");assert.equal(f.entry.file,\"missav.js\");assert.equal(f.entry.version,\"0.0.19\");assert.ok(f.versionLine.includes(\"version: \"+String.fromCharCode(39)+f.entry.version+String.fromCharCode(39)));passed.push(\"manifest\");console.log(JSON.stringify({passed:passed.length,checks:passed}));})().catch(e=>{console.error(e);process.exitCode=1});'",
      "input": "At execution, CASE supplied the exact pinned source lines and registry metadata in memory. To replay from the base checkout, leave CASE unset.",
      "exit_code": 0,
      "result": {
        "passed": 8,
        "checks": [
          "no_cards",
          "no_link",
          "empty_href",
          "single",
          "next",
          "last",
          "default",
          "manifest"
        ]
      }
    }
  ],
  "limitations": [
    "No live site, HTTP, playback, account, or device checks.",
    "No identifiers or successful full-card fixtures used; nonempty results and current service availability are unverified.",
    "No production code or shared registry changes."
  ],
  "conflicts": [],
  "commit_sha": "4b8b8827d2163c06831f8c6b3e1efd2313114fda",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/1",
  "next_action": "No adapter change proposed. Reopen if a sanitized reproducible ordinary-parser regression becomes available.",
  "commit_sha_role": "Immutable evidence-report commit before adding PR coordinates; not an implementation change."
}
```
