# Independent review, round 1: macos-ui

```json
{
  "run_id": "20261228-01",
  "task_id": "macos-ui",
  "round": 1,
  "status": "review_evidence",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/5",
  "head_sha": "7a39933659776e94c23e8189515558044ce3280a",
  "verdict": "blocker",
  "severity": "high",
  "claims": [
    {
      "id": "R1-5-offline",
      "claim": "History can resume online-only A in a partially downloaded novel; moving to downloaded B in detached reader inherits A’s SourceLibrary and reaches plugin rather than local content. Base recomputed availability.",
      "evidence": [
        "clients/apple/Sources/ParkCore/ProgressSession.swift:636-642",
        "clients/apple/App/ParkApp.swift:1901-1908,200-204",
        "clients/apple/App/NovelReader.swift:296-300,639-648,730-735",
        "native/park-ffi/src/source_service/novel.rs:13-20,37-49",
        "base e9df6b4:clients/apple/App/ParkApp.swift:1416-1426"
      ],
      "next_action": "Resolve offline availability per destination chapter and test partial-download history against neutral local fixtures."
    },
    {
      "id": "R1-5-save",
      "severity": "medium",
      "claim": "External open B replaces A without save handler. If A save fails after replacement, B stays open but A retry state gets lost.",
      "evidence": [
        "clients/apple/App/ParkApp.swift:193-198,296-301,422-440",
        "clients/apple/App/NovelReader.swift:264-267,470-475,802-811,839-867"
      ],
      "next_action": "Defer replacement or retain retry outside the departing view; test delayed save failure and success."
    }
  ],
  "checks": "9 source/model checks reproduced, two negative controls failed as intended. Four changed paths, BackupImport.swift identical to base.",
  "limits": "Static control-flow only; Apple compilation, runtime, UI and accessibility not tested."
}
```
