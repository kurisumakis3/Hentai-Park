# macos-ui · 20261228-01

Draft on the personal fork. This update records the second close-intent correction and the earlier reader fixes. All verification remains offline; Apple build and runtime acceptance are still outstanding.

```json
{
  "run_id": "20261228-01",
  "task_id": "macos-ui",
  "status": "partial",
  "verdict": "Both round-2 findings and two later close-intent races addressed in source and exercised offline. Apple acceptance remains open.",
  "scope": "Personal fork, existing draft #5 only.",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/5",
  "review_url": "https://github.com/kurisumakis3/Hentai-Park/pull/5#issuecomment-8143614778",
  "branch": "dota/20261228-01/macos-ui",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "previous_head": "05e59d31f4de496fb064722e4d028f7f7fc5dc30",
  "commit_sha": "cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e",
  "changed_paths": [
    "clients/apple/App/ParkApp.swift",
    "clients/apple/App/NovelReader.swift",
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
      "change": "A mounted novel still holds the latest requested destination while a write or a failed offset exists. The same reader exposes Retry; a successful save can install the waiting destination. Close shares the latest-intent rules described below.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/ParkApp.swift#L253-L264",
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/ParkApp.swift#L285-L317",
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/NovelReader.swift#L484-L497",
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/NovelReader.swift#L895-L933"
      ]
    },
    {
      "id": "L1-L5",
      "finding": "An already-dispatched close could close the same reader after an equivalent external reopen. A newer Cmd-W during the old drain could be ignored, or its deferred callback could run too late to supersede a staged destination.",
      "change": "Native close creates the generation and clears the waiting destination while the AppKit delegate is still executing; only dispatch is deferred. Equivalent refocus, newer navigation and a reader mount change invalidate that generation. The mounted novel checks its request, mount and attempt before responding and again after the write drain; the host still checks request and session. The save callback carries its original mount owner. A new close accepted before a write failure cannot silently discard that failure.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/ParkApp.swift#L232-L313",
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/ParkApp.swift#L418-L437",
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/ParkApp.swift#L508-L518",
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/NovelReader.swift#L367-L386",
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/NovelReader.swift#L821-L857",
        "https://github.com/kurisumakis3/Hentai-Park/blob/cc670e79a1615ad5d4c5e818c1abb35c9cf01d4e/clients/apple/App/NovelReader.swift#L889-L932"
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
      "kind": "offline source-linked fault model",
      "input": "Neutral local document A, offset 41. Accept close, stage external B while A writes, inject one failure, attempt a private retry, then retry A:41 successfully. Also test foreign-session close and retired route.",
      "observed": "A kept Retry and B remained waiting. Private retry did not write. There were two attempts at A:41, one persisted A:41, and B installed exactly once afterward. No stale A close closed B; a foreign session and retirement could not finish the wrong operation. A control that ignored failed position state installed B too soon and was rejected."
    },
    {
      "id": "L1-L5",
      "kind": "offline source-predicate and event model",
      "cases": [
        {
          "input": "A:51 writing → dispatch close → equivalent reopen A → save success → complete old close",
          "observed": "A stayed open; reopening the same request invalidated its close generation."
        },
        {
          "input": "A:52 writing → dispatch close → external B → second Cmd-W during drain → save success",
          "observed": "A closed and B never installed, both when second dispatch preceded the save and when deferred dispatch happened afterward."
        },
        {
          "input": "A:53 writing → first close → B → second close → later external C → save success",
          "observed": "C opened; stale scheduled close and old completion could not close it."
        },
        {
          "input": "A:54 writing → B → new Cmd-W → save failure before deferred dispatch",
          "observed": "A kept Retry and no chapters switched; a deliberate later Cmd-W after the failure could close it."
        },
        {
          "input": "A:55 writing and closing in mount 1 → mount 2 → request C → finish stale write and close",
          "observed": "Old owner did not install C or close the new mount. A matching settle callback alone could release C."
        }
      ],
      "negative_controls": "Removing refocus invalidation, dropping the post-drain generation check, moving intent acceptance into the deferred dispatch, and using the mount read at save completion each caused its matching fixture to fail."
    },
    {
      "id": "safeguards",
      "kind": "pinned source and Git checks",
      "checks": [
        "node test/open-ghost/reader-close-intents.cjs",
        "git diff --check against previous head",
        "git check-ignore for the ignored harness",
        "One JSON fence and the exact amendment path allowlist",
        "Pinned Swift blob identities"
      ],
      "observed": "R1, R2, L1–L5 and all six negative controls passed. Verified unchanged chapter policy and site details; forced restore/drain, comic writer, inline leave, layout and lock/obscure checks byte-identical; incognito still short-circuits writes. No harness is tracked.",
      "blobs": {
        "clients/apple/App/ParkApp.swift": "d9628305316c51803f4d243bbe5b028f8937a6ef",
        "clients/apple/App/NovelReader.swift": "4168260bc440c22d1da464c5c8e8be1493188e79",
        "clients/apple/App/SourceDirectory.swift": "1f02ab3aaf50e5390fa30b099289dba3b5a616bc"
      }
    },
    {
      "id": "native",
      "kind": "Apple build and runtime acceptance",
      "status": "not_run",
      "why": "Only the OpenAI-managed Linux x86_64 host was used. No Apple toolchain or runtime was available. No Apple Actions run was verified; no workflow was created, enabled, changed, rerun or manually launched."
    }
  ],
  "method": "The ignored harness extracts bounded Swift route, position, install, close-generation and request/session predicates, checks their source wiring and drives a neutral event model. It does not execute SwiftUI, AppKit, Rust, a database, Xcode or a live source. No executable program or raw log is tracked here.",
  "historical_evidence": {
    "prior_report": "https://github.com/kurisumakis3/Hentai-Park/blob/7a39933659776e94c23e8189515558044ce3280a/docs/agent-handoff/runs/20261228-01/macos-ui.md",
    "prior_code_sha": "f5467340088f6a0a924044f64531916406e5f904",
    "retained": "Previous rounds addressed resize/editor continuity, independent queue attachment, native close routing and the reader-only restore gate. BackupImport.swift was restored to the main-branch contents. Those prior checks were source/model evidence, not Apple runtime verification.",
    "backup_import_blob": "e8bed6483de91ff9577a5faf0665d49ae23ced49",
    "prior_boundary_report": "https://github.com/kurisumakis3/Hentai-Park/blob/05e59d31f4de496fb064722e4d028f7f7fc5dc30/docs/agent-handoff/runs/20261228-01/macos-ui.md",
    "prior_patch_scope": "Previous draft first resolved per-destination routes and held outgoing Retry before replacement. This amendment only changes the ownership and ordering of close intents."
  },
  "limitations": [
    "Destination availability uses the work snapshot supplied by the opener, as the shelf/history route does. This does not establish that a running window live-refreshes concurrent download changes.",
    "A protected or restore-forced close still retires windows and may precede a failed import. The restore gate covers the current native import entry; it does not establish general crash recovery or successful persistence on a real device.",
    "macOS and iOS compilation, red close / Cmd-W timing, role of window focus, queue timing, privacy/lock, restore success/failure, state after resizing, screenshots and accessibility were not observed on Apple hardware or CI. No live service, media or credentials were used."
  ],
  "conflicts": [],
  "next_action": "On authorized Apple CI/hardware with disposable local demo data: build macOS and iOS; verify partial-download routing and failed-save Retry. Exercise same-request reopen during a delayed close, two Cmd-W events around a staged chapter and a later chapter superseding those closes; test failed save, remount/lock and protected/restore-forced close. Recheck invalid and valid import, narrow/wide resize in both axes, visual and keyboard/accessibility states, and iPhone/iPad presentation before acceptance.",
  "source_fixes_commit": "73d62ba2accc4bdb17363b84aa370ab1fbe27141",
  "pr_changed_paths": [
    "clients/apple/App/ParkApp.swift",
    "clients/apple/App/NovelReader.swift",
    "clients/apple/App/SourceDirectory.swift",
    "docs/agent-handoff/runs/20261228-01/macos-ui.md"
  ]
}
```
