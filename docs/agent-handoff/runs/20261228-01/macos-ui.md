# macos-ui · 20261228-01

Draft on the personal fork. The implementation commit is pinned below. The two review findings have offline regression evidence; neither Apple build nor native UI acceptance has been verified.

```json
{
  "run_id": "20261228-01",
  "task_id": "macos-ui",
  "status": "partial",
  "verdict": "Two review findings addressed in source and exercised offline. Apple acceptance remains open.",
  "scope": "Personal fork, existing draft #5 only.",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/5",
  "review_url": "https://github.com/kurisumakis3/Hentai-Park/pull/5#issuecomment-8143614778",
  "branch": "dota/20261228-01/macos-ui",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "previous_head": "7a39933659776e94c23e8189515558044ce3280a",
  "commit_sha": "73d62ba2accc4bdb17363b84aa370ab1fbe27141",
  "changed_paths": [
    "clients/apple/App/ParkApp.swift",
    "clients/apple/App/NovelReader.swift",
    "clients/apple/App/SourceDirectory.swift",
    "docs/agent-handoff/runs/20261228-01/macos-ui.md"
  ],
  "evidence": [
    {
      "id": "R1",
      "finding": "A shelf/history request retained the first chapter's resolved reader source.",
      "change": "The transient request retains the origin instead. For every destination in the supplied work snapshot, a valid downloaded chapter uses the offline reader; other shelf/history chapters use the installed source. An unavailable source is not mistaken for a local download. A site-details request continues to use its supplied source even when a matching local chapter exists. Origin and availability changes count when deciding whether to reuse the reader.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/ParkApp.swift#L116-L154",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/ParkApp.swift#L222-L250",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/ParkApp.swift#L478-L507",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/ParkApp.swift#L1967-L1977",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/SourceDirectory.swift#L2182-L2192",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/NovelReader.swift#L737-L745"
      ]
    },
    {
      "id": "R2",
      "finding": "An external request could unmount a novel before its position save reported failure, taking its Retry action with it.",
      "change": "The active novel holds the latest proposed destination while a write or a failed offset exists. The same reader displays Retry, including after unrelated feedback changes; the last successful queued write releases the destination. A deferred AppKit close is checked against its ticket and request/session; a deliberate later Back or Cmd-W can supersede a waiting destination. Unmounting the registered reader cancels a staged destination instead of replaying it on unlock. Forced protected/restore close still bypasses user-close handling.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/ParkApp.swift#L203-L288",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/ParkApp.swift#L320-L335",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/ParkApp.swift#L387-L406",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/ParkApp.swift#L424-L437",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/ParkApp.swift#L478-L507",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/NovelReader.swift#L274-L281",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/NovelReader.swift#L354-L374",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/NovelReader.swift#L474-L485",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/NovelReader.swift#L723-L732",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/NovelReader.swift#L811-L826",
        "https://github.com/kurisumakis3/Hentai-Park/blob/73d62ba2accc4bdb17363b84aa370ab1fbe27141/clients/apple/App/NovelReader.swift#L833-L896"
      ]
    }
  ],
  "tests": [
    {
      "id": "R1",
      "kind": "offline, source-predicate/reader-entry model",
      "input": "Same neutral work; valid download, local chapter list [B], history points to A, installed and site sources distinguishable. Open A from history, go to B, navigate back to A; also enter from the shelf and site details, remove the installed source, mark the download invalid or not downloaded.",
      "expected": "History A uses installed source; B offline; A installed again. Direct shelf B offline. Site A and B keep supplied source. Missing installed source cannot route missing A to offline; invalid/non-downloaded B falls back to installed source.",
      "observed": "Matched all expected routes. The equivalent inherited-source mutation routed B online and failed the case."
    },
    {
      "id": "R2",
      "kind": "offline, source-predicate/event model, fault-injected in-memory writer",
      "input": "Same work, mounted A, one session and view token. Start A offset 41, queue external B before resolving it, fail once, then retry. Also issue an old close callback, a wrong session/token, a private-mode retry, replacement B then C, refocus A, an explicit subsequent close, stale and matching unregistration, and retirement.",
      "expected": "B never starts before A's recoverable write succeeds. A retains Retry for offset 41 through failure; private-mode interaction does not persist it. Retry writes A:41, then B installs once. Old A callback cannot close B. Later open wins, refocus cancels the waiting route, explicit subsequent close need not save private progress and retirement cannot install it.",
      "observed": "Write attempts [(A,41),(A,41)] with the first failing; zero private attempts. Installed [B] only after successful retry. A and wrong-session close rejected. Latest installed [C], refocus installed [], explicit subsequent closure, matching unregistration and retirement discarded deferred B. Eager-install and writing-only mutations failed the pending and failed-save transitions respectively."
    },
    {
      "id": "safeguards",
      "kind": "source comparison and Git checks",
      "checks": [
        "node test/open-ghost/reader-boundaries.cjs",
        "git diff --check",
        "git check-ignore -v test/open-ghost/reader-boundaries.cjs",
        "git hash-object on the three Swift files",
        "Single JSON fence; exact amendment path allowlist; pinned Swift trees/blobs"
      ],
      "observed": "Both cases and all three negative controls passed. Ten source blocks matched the previous head byte-for-byte, covering privacy visibility, forced restore/drain, close dispatch, comic writer, layout/split view, inline details and the novel queue. Private writes still exit before submission. No whitespace errors. Root /test/ is ignored. Pinned Swift blob IDs are listed below.",
      "blobs": {
        "clients/apple/App/ParkApp.swift": "bacb38ec3fa864ef14a70d69345cb2dd572d2182",
        "clients/apple/App/NovelReader.swift": "a3ff41ef0ace1dc80433ce2e60c5af37060eedf9",
        "clients/apple/App/SourceDirectory.swift": "1f02ab3aaf50e5390fa30b099289dba3b5a616bc"
      }
    },
    {
      "id": "native",
      "kind": "Apple build and runtime acceptance",
      "status": "not_run",
      "why": "The OpenAI-managed host was Linux x86_64, with Node 24.24.0 and Git 2.56.1. No swift, swiftc, xcodebuild or Apple runtime was installed. The fork contains ios.yml (pull_request paths, macos-15), but its workflow lookup returned 404 and there was no Actions run on the reviewed parent head. No workflow was created, changed, enabled or manually launched."
    }
  ],
  "method": "The ignored harness extracts and translates a bounded subset of the Swift predicates (chapter eligibility, online/available, held position, install and close eligibility). It asserts their wiring to the readers and drives a neutral event model. It does not execute SwiftUI/AppKit, Rust, a database, Xcode or a live source. No executable harness or raw log is tracked here.",
  "historical_evidence": {
    "prior_report": "https://github.com/kurisumakis3/Hentai-Park/blob/7a39933659776e94c23e8189515558044ce3280a/docs/agent-handoff/runs/20261228-01/macos-ui.md",
    "prior_code_sha": "f5467340088f6a0a924044f64531916406e5f904",
    "retained": "Previous rounds addressed resize/editor continuity, independent queue attachment, native close routing and the reader-only restore gate. BackupImport.swift was restored to the main-branch contents. Those prior checks were source/model evidence, not Apple runtime verification.",
    "backup_import_blob": "e8bed6483de91ff9577a5faf0665d49ae23ced49"
  },
  "limitations": [
    "Destination availability uses the work snapshot supplied by the opener, as the shelf/history route does. This does not establish that a running window live-refreshes concurrent download changes.",
    "A protected or restore-forced close still retires windows and may precede a failed import. The restore gate covers the current native import entry; it does not establish general crash recovery or successful persistence on a real device.",
    "macOS and iOS compilation, red close / Cmd-W timing, role of window focus, queue timing, privacy/lock, restore success/failure, state after resizing, screenshots and accessibility were not observed on Apple hardware or CI. No live service, media or credentials were used."
  ],
  "conflicts": [],
  "next_action": "On authorized Apple CI/hardware using disposable local demo data: build macOS + iOS; exercise history/shelf partial downloads versus fixed site details; delay and fail A:41, request B, verify A's displayed Retry, save A, then confirm B remains open under stale close. Check protected/restore forced close, invalid and valid import, and unchanged iPhone/iPad presentation. Resize both axes on the main window across the compact/wide threshold while editing settings; verify content, focus, keyboard and normal/narrow large-type layouts before acceptance."
}
```
