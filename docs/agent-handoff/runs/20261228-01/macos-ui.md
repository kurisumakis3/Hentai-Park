# macos-ui · 20261228-01

Draft for review on the personal fork. The implementation commit is identified below; this handoff itself is a later commit. Native verification is outstanding.

```json
{
  "run_id": "20261228-01",
  "task_id": "macos-ui",
  "status": "partial",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "branch": "dota/20261228-01/macos-ui",
  "claims": [
    "clients/apple/App/ParkApp.swift",
    "clients/apple/App/SourceDirectory.swift",
    "docs/agent-handoff/runs/20261228-01/macos-ui.md"
  ],
  "evidence": [
    {
      "finding": "Pinned source: history nested a reader sheet on macOS. The main library and site details also replaced their existing content to show a chapter. The main WindowGroup did not specify a flexible launch/minimum size. These source observations do not establish the cause of a native resize symptom.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/e9df6b43783740a534580d86b00b71020ef22a54/clients/apple/App/ParkApp.swift#L61-L76",
        "https://github.com/kurisumakis3/Hentai-Park/blob/e9df6b43783740a534580d86b00b71020ef22a54/clients/apple/App/ParkApp.swift#L709-L725",
        "https://github.com/kurisumakis3/Hentai-Park/blob/e9df6b43783740a534580d86b00b71020ef22a54/clients/apple/App/SourceDirectory.swift#L2142-L2168"
      ]
    },
    {
      "finding": "Independent resizable AppKit comic/novel reader with its own session; one window per work. Original library/reader state is not transferred through disk or a public route. App foreground and lock follow the app delegate. Library, history and detail entry points retain chapter, source mode and explicit preview page.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/38b148667a566cfababd6860e174dc772e6db25f/clients/apple/App/ParkApp.swift#L154-L280",
        "https://github.com/kurisumakis3/Hentai-Park/blob/38b148667a566cfababd6860e174dc772e6db25f/clients/apple/App/ParkApp.swift#L1715-L1734",
        "https://github.com/kurisumakis3/Hentai-Park/blob/38b148667a566cfababd6860e174dc772e6db25f/clients/apple/App/SourceDirectory.swift#L2180-L2190"
      ]
    },
    {
      "finding": "Main window has flexible size along both axes. On macOS 13+ its system split view is retained through resizing, and the settings split uses the width of the detail pane. macOS 12 keeps a native sidebar fallback. The iPhone/iPad and non-reading media presentation paths remain in place.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/38b148667a566cfababd6860e174dc772e6db25f/clients/apple/App/ParkApp.swift#L62-L79",
        "https://github.com/kurisumakis3/Hentai-Park/blob/38b148667a566cfababd6860e174dc772e6db25f/clients/apple/App/ParkApp.swift#L887-L926"
      ]
    }
  ],
  "changed_paths": [
    "clients/apple/App/ParkApp.swift",
    "clients/apple/App/SourceDirectory.swift",
    "docs/agent-handoff/runs/20261228-01/macos-ui.md"
  ],
  "tests": [
    {
      "name": "Pinned base and uploaded source identity",
      "status": "passed",
      "result": "Both original source blobs matched their pinned Git identities and both written blobs matched the locally calculated identities."
    },
    {
      "name": "Full two-file code diff/whitespace",
      "status": "passed",
      "command": "git apply --whitespace=error-all --numstat -",
      "result": "Exit 0 on the complete published code diff: ParkApp.swift +290/-35, SourceDirectory.swift +25/-5. A negative-control patch with trailing spaces failed with exit 128."
    },
    {
      "name": "Source-contract assertions",
      "status": "passed",
      "result": "platform-guards; iphone-stack-ipad-split-and-history-cover; untouched-ios-reader-and-native-player; main-window-both-axes-flexible; mac-12-13-navigation-and-local-detail-breakpoint; independent-native-and-deduplicated; library-and-history-guard-precedes-old-routes; four-online-reader-entry-points-and-initial-preview; lock-consent-inactive-and-fresh-session; preserves-progress-and-refreshes-own-work. These ten checks inspect source, not runtime behavior."
    },
    {
      "name": "Swift/Xcode compile and interactive macOS / iPhone / iPad",
      "status": "not_run",
      "reason": "OpenAI-managed Linux environment; no swiftc, xcodebuild or Apple SDK/runtime was available. No owner machine or CI run was used."
    }
  ],
  "limitations": [
    "Cannot confirm the reported resize failure, actual minimum size or stability of visible focus/scroll state without running the app on macOS.",
    "Cannot confirm visual appearance, VoiceOver, focus/Cmd-W, red-button close while progress is pending, privacy unlock or both-platform compilation. No live media sites or players were used.",
    "Only comic/novel readers moved: video, audio, bundle viewers, unrelated detail/settings dialogs and iOS presentations were intentionally left alone."
  ],
  "conflicts": [],
  "commit_sha": "38b148667a566cfababd6860e174dc772e6db25f",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/5",
  "next_action": "On a separately authorized macOS/Xcode environment, build the native macOS and iOS targets. With safe local offline sample data check narrow/wide, short/tall, resizing across 740/1024 points and actual post-sidebar width, library/history/detail entry, duplicate focus, chapter/preview/progress, app lock and both close paths. Recheck iPhone/iPad presentations before any integration."
}
```
