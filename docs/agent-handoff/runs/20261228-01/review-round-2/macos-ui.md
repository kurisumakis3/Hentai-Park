# Independent review, round 2: macos-ui

```json
{
  "run_id": "20261228-01",
  "task_id": "macos-ui",
  "round": 2,
  "status": "review_evidence",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/5",
  "head_sha": "7a39933659776e94c23e8189515558044ce3280a",
  "verdict": "request_changes",
  "severity": "medium",
  "agree": [
    "Confirmed downloaded novel B inherits online-only A's library on chapter navigation from history. Direct B already selects offline; A must load first, then the directory is reachable but previous/next is not. Do not generalize to comics, which try local store first.",
    "Confirmed external same-work B replacement may discard A's retry state if the pending save fails. Successful save persists and the stale close guard protects B; no general reading-history loss proved.",
    "Tracked report includes runnable harness."
  ],
  "disagree": [
    "Round 1 high severity reduced to medium for the first issue, while the need for a correction is confirmed."
  ],
  "evidence": [
    "native/park-ffi/src/offline/catalog.rs:270-292,342-345",
    "clients/apple/App/HistoryShelf.swift:598-600,812-819",
    "clients/apple/App/ParkApp.swift:193-204,296-301,422-440,1133-1138,1901-1908",
    "clients/apple/App/NovelReader.swift:250-267,353-369,470-475,639-650,726-735,802-811,839-867,893-910",
    "clients/apple/Sources/ParkCore/SourceLibrary.swift:615-642",
    "native/park-ffi/src/source_service/novel.rs:13-20,37-50",
    "AGENTS.md:13; docs/DEVELOPMENT.md:151; macos-ui.md:136-268"
  ],
  "checks": "10 fresh source predicates; independent in-memory controls for offline selection and failure/retry, not native runtime.",
  "unknown": "Apple build, timing, UI/accessibility and device behavior.",
  "next_action": "Resolve chapter availability per destination, preserve pending-save retry in the window owner or gate replacement, and add separately delivered neutral test cases."
}
```
