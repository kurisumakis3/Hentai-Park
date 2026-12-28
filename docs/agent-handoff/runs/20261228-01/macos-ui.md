# macos-ui · 20261228-01

Draft on the personal fork. This handoff follows the implementation commit named below. It incorporates both independent review rounds; all Apple build and runtime checks are still outstanding.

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
    "clients/apple/App/NovelReader.swift",
    "clients/apple/Sources/ParkCore/BackupImport.swift",
    "docs/agent-handoff/runs/20261228-01/macos-ui.md"
  ],
  "evidence": [
    {
      "finding": "Draft keeps a flexible main window and independent native comic/novel windows. The source does not reproduce the reported resize; all shared Apple API calls still require an Apple build.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/ParkApp.swift#L74-L79",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/ParkApp.swift#L1055-L1080"
      ]
    },
    {
      "finding": "The old revision's restore fence touched unrelated authorization. The restored base BackupImport transaction does not mutate AuthorPlaylistFiles epochs or active Tavern turns, so a failed backup attempt no longer invalidates unrelated permissions. Any privacy state actually imported still reloads and follows normal privacy checks.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/e2a4553a2b288cafb0885e03c3ac5194d6abf12c/clients/apple/Sources/ParkCore/BackupImport.swift#L91-L102",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/Sources/ParkCore/BackupImport.swift#L89-L109",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/Sources/ParkCore/AuthorPlaylists.swift#L79-L91",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/MovieReader.swift#L300-L309",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/Sources/ParkCore/TavernTurns.swift#L41-L50"
      ]
    },
    {
      "finding": "Native restore isolation does not rely on a global privacy epoch: no new windows or stale detached submissions may start; closing invalidates request/session callbacks, tracked comic work is cancelled and joined, and accepted novel tails are awaited. Nil history notifications still refresh details without triggering a restore gate.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/ParkApp.swift#L260-L279",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/ParkApp.swift#L363-L379",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/NovelReader.swift#L884-L892",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/SourceDirectory.swift#L2131-L2137"
      ]
    },
    {
      "finding": "The async novel close completion now checks current request and identical native session before touching the actual window. Chapter A may finish saving without closing a new chapter B in the same window.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/ParkApp.swift#L422-L437",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/NovelReader.swift#L802-L815"
      ]
    }
  ],
  "independent_review": [
    {
      "finding": "Reopening a same-key offline download could leave the old online reader, or retain stale chapter options.",
      "disposition": "Addressed in source. Retain window identity for the work, refresh reader identity when SourceLibrary identity/presence, chapter key, ordered id/title snapshot, explicit page, or privacy mode changes. Ordinary focus uses existing reader. Native behavior not run.",
      "reference": "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/App/ParkApp.swift#L133-L139"
    },
    {
      "finding": "A retained native session or captured novel writer could affect library/reading state after restore; the nil history notification was ignored in SiteDetails.",
      "disposition": "Addressed for detached native readers in source with the explicit restore-call gate only. The previous global privacy-epoch fence was removed after re-review. Current restore call closes native readers, retires sessions and waits accepted position tails before opening the backup transaction; no 'history changed' notification is misclassified as restore. No native/store race reproduced.",
      "reference": "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/ParkApp.swift#L363-L378"
    },
    {
      "finding": "The active Mine network settings panel changes structural view identity on resize and could reload an unsaved DNS-over-HTTPS draft.",
      "disposition": "Addressed in source with a single destination branch inside a stable detail slot. The sidebar and header change separately; editor/draft preservation needs native verification.",
      "reference": "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/App/ParkApp.swift#L1047-L1076"
    },
    {
      "finding": "Closing the last primary library window while a detached reader remains could remove the last download/recording client.",
      "disposition": "Addressed in source. Native reader attaches exactly one queue client and detaches when that entry closes; shutdown still occurs for truly last client. Queue and recording continuity not run.",
      "reference": "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/App/ParkApp.swift#L321-L363"
    },
    {
      "finding": "Closing a novel with the red button or Cmd-W could bypass the pending-save/retry path.",
      "disposition": "Addressed in source with NovelReader.leave for normal unprotected user close, plus a request/session check at final callback after the async save. Force-close for protected windows/restore still does not go through the user gate. Untested on native macOS.",
      "reference": "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/ParkApp.swift#L422-L435",
      "api": "https://developer.apple.com/documentation/AppKit/NSWindow/close%28%29"
    }
  ],
  "changed_paths": [
    "clients/apple/App/ParkApp.swift",
    "clients/apple/App/SourceDirectory.swift",
    "clients/apple/App/NovelReader.swift",
    "docs/agent-handoff/runs/20261228-01/macos-ui.md"
  ],
  "tests": [
    {
      "name": "Verified GitHub base and current draft code/diff",
      "status": "passed",
      "result": "Code parent equals the expected previous draft head. Native close guard and exact base BackupImport revert are the only code paths in the follow-up; both blobs were read back and compared. Complete GitHub diff added lines passed whitespace checks; an injected trailing-space control was rejected. No unlisted path changed."
    },
    {
      "name": "Repeatable follow-up source audit",
      "status": "passed",
      "command": "node --input-type=module - e2a4553a2b288cafb0885e03c3ac5194d6abf12c f5467340088f6a0a924044f64531916406e5f904 e9df6b43783740a534580d86b00b71020ef22a54 (program below)",
      "result": "Nine assertions passed; tests inspect source or a model of the source comparison. Two negative controls (restore the older global mutation, and remove a route-bound back argument) failed as expected."
    },
    {
      "name": "Apple compile, live native keyboard, backup, rendering and persistence",
      "status": "not_run",
      "reason": "Available managed environment is Linux without Swift/Xcode or Apple runtime; no owner machine, CI execution, player or live source involved."
    }
  ],
  "limitations": [
    "Native readers close when a restore attempt is prepared, even if the password or file is later rejected. The gate is for the app's present restore UI path. A legacy inline or future caller not wired into the native reader/session scope could still admit late writes; the older global epoch fence no longer changes unrelated permissions.",
    "The original iOS backup implementation is restored exactly. The iOS executable projection of the two app edits is unchanged from the previous draft; no Apple build verified.",
    "No observed proof of denied restore, successful restore, command dispatch, native privacy behavior, resize/editor state or data loss on an Apple runtime; tests are source checks and a model."
  ],
  "conflicts": [],
  "previous_head": "e2a4553a2b288cafb0885e03c3ac5194d6abf12c",
  "commit_sha": "f5467340088f6a0a924044f64531916406e5f904",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/5",
  "next_action": "On authorized Apple hardware with disposable local demo data, build macOS and iOS. Open an unrelated author playlist and Tavern conversation, test wrong password/invalid file and retry, then a valid restore; verify no pre-restore native progress is replayed. With a delayed novel save, request close in A then open B and confirm B stays open. Also verify same-route save error preserves retry, direct protected/restore close, resize/unsaved settings, queue, offline reopen and iOS transitions.",
  "followup_changed_paths": [
    "clients/apple/App/ParkApp.swift",
    "clients/apple/Sources/ParkCore/BackupImport.swift",
    "docs/agent-handoff/runs/20261228-01/macos-ui.md"
  ],
  "independent_re_review": [
    {
      "finding": "The preceding attempt began and ended a global privacy epoch around even wrong-password/invalid backups. Existing author video and Tavern sessions can retain that epoch.",
      "disposition": "Removed rather than broadened. BackupImport.swift is byte-identical to main. The app starts the reader-only barrier, awaits it before invoking restore, and releases it on success or failure. The failed restore path cannot reach the post-success cache notifications or didRestore. Reader-only windows may still close before archive validation; this is a bounded UX tradeoff.",
      "reference": "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/ParkApp.swift#L3521-L3551"
    },
    {
      "finding": "A pending native close registered for chapter A could close chapter B chosen in the same retained window while A awaited save.",
      "disposition": "Compare the actual captured reader request ID and session at user-close completion, not only before calling leave. Original forced restore close stays direct. Source audit plus a predicate-model scenario verified the distinction, not AppKit timing.",
      "reference": "https://github.com/kurisumakis3/Hentai-Park/blob/f5467340088f6a0a924044f64531916406e5f904/clients/apple/App/ParkApp.swift#L422-L436"
    }
  ]
}
```

## Repeat the offline source audit

From a checkout with the named commits, run the checks below. These predicates ran on exact blob bytes; the delayed-close scenario models the source predicate and does not execute Swift. The test itself makes no network calls.

```sh
node --input-type=module - e2a4553a2b288cafb0885e03c3ac5194d6abf12c f5467340088f6a0a924044f64531916406e5f904 e9df6b43783740a534580d86b00b71020ef22a54 <<'JS'
import { execFileSync } from "node:child_process";
const APP = "clients/apple/App/ParkApp.swift";
const BACKUP = "clients/apple/Sources/ParkCore/BackupImport.swift";
const DETAIL = "clients/apple/App/SourceDirectory.swift";
const NOVEL = "clients/apple/App/NovelReader.swift";
const FFI = "native/park-ffi/src/backup.rs";
const PROGRESS = "clients/apple/Sources/ParkCore/ProgressSession.swift";
const PLAYLISTS = "clients/apple/Sources/ParkCore/AuthorPlaylists.swift";
const MOVIE = "clients/apple/App/MovieReader.swift";
const TAVERN = "clients/apple/Sources/ParkCore/TavernTurns.swift";
const TAVERN_SESSIONS = "clients/apple/Sources/ParkCore/TavernSessions.swift";
const stable = [DETAIL, NOVEL, PROGRESS, PLAYLISTS, MOVIE, TAVERN, TAVERN_SESSIONS, FFI];

function audit(read) {
  const results = [];
  function check(label, condition) { if (!condition) throw Error(label); results.push(label); }
  function block(s, begin, end) {
    const a = s.indexOf(begin);
    const b = s.indexOf(end, a + begin.length);
    if (a < 0 || b < 0) throw Error(begin + " / " + end);
    return s.slice(a, b);
  }
  function ordered(s, ...symbols) {
    let i = 0;
    return symbols.every(term => { i = s.indexOf(term, i); if (i < 0) return false; i += term.length; return true; });
  }
  function ios(s) {
    const stack = [];
    let visible = true;
    return s.match(/[^\n]*\n|[^\n]+$/g).filter(line => {
      const m = line.trim().match(/^#(if|elseif|else|endif)(?: (.+))?$/);
      if (!m) return visible;
      const on = (m[2] ?? "").includes("os(iOS)");
      if (m[1] === "if") {
        stack.push({ visible, taken: on });
        visible = visible && on;
      } else if (m[1] === "elseif" || m[1] === "else") {
        const parent = stack.at(-1);
        visible = parent.visible && !parent.taken && (on || m[1] === "else");
        parent.taken ||= on || m[1] === "else";
      } else {
        visible = stack.pop().visible;
      }
      return false;
    }).join("");
  }
  const p = read("after", APP), b = read("after", BACKUP);
  const bp = read("before", APP), bn = read("after", NOVEL);
  const core = block(b, "func restoreBackup(from url: URL, library: SourceLibrary, browser:", "public func bundledRestoreCandidate");
  const restoreUI = block(p, "private func restore(_ url: URL", "private func refresh()");
  check("BackupImport restored exactly to base, no global restore epoch",
        b === read("base", BACKUP) && !b.includes("changingPrivacy") && !core.includes("authorPlaylistPermission"));
  check("wrong-password/invalid-data: original error handling, always release reader gate, no success handling",
        ordered(restoreUI, "prepareForBackupRestore()", "defer { readers?.finishBackupRestore() }",
          "try await session.restoreBackup", "catch StorageError.InvalidBackup", "retryBackup = url", "return",
          "} catch {", "failed = true; retryBackup = url", "return", "restored = true", "await didRestore()")
        && !restoreUI.includes("changingPrivacy") && !restoreUI.includes("setIncognito"));
  check("successful restore: applies staged archive before notifications and privacy reload",
        ordered(core, "let missing = try await run", "withSnapshot(from: url)", "return try store.restoreBackup",
          "library.refreshAfterRestoreInstall", "center.post(name: .parkHistoryChanged, object: nil)", "return missing")
        && ordered(read("after", FFI), "pub fn restore_backup(", "DecodedBackup::open", "self.apply_backup("));
  check("playlist checkpoint and Tavern authorization code left untouched",
        stable.every(path => read("before", path) === read("after", path))
        && read("after", PLAYLISTS).includes("p.generation == epochs[root]")
        && read("after", MOVIE).includes("session.saveAuthorVideoPosition(value, permission: permission)")
        && read("after", TAVERN_SESSIONS).includes("!allows(session.directory, session.permission)")
        && read("after", TAVERN).includes("activeTavernTurns[turn.key]==turn.id"));
  const gate = block(p, "func prepareForBackupRestore()", "func finishBackupRestore()");
  const retire = block(p, "func retire() ->", "private final class DesktopReaderWindows");
  check("native restore admission/cancel/join order before any restore",
        ordered(gate, "restoring = true", "window.close()", "await stopped.value", "await NovelReader.finishPendingDesktopPositions()")
        && !gate.includes("performClose")
        && p.includes("guard !restoring, let settings = access.privacy")
        && ordered(retire, "closed = true", "starting?.cancel()", "write.cancel()", "session = nil",
          "await opened?.close()", "await starting?.value", "await write.result")
        && p.includes("guard isCurrent(requestID), let session else { throw CancellationError() }"));
  check("accepted novel tails joined, later detached submissions ruled out",
        bn.includes("if desktopReaderWindowActions?.isCurrent() == false { return }")
        && bn.includes("await NovelPositionQueue.drainTails()")
        && bn.includes("for (_, task) in Array(tails.values) { await task.value }")
        && ordered(bn, "await previous?.value", "while let commit = latest", "await commit(visible && active)")
        && p.includes("!closed && request.id == id"));
  const host = block(p, "private struct DesktopReaderHost: View", "// Keep one detail hierarchy");
  const leave = block(bn, "private func leave()", "private func jump(");
  check("actual delayed close checks route and session; both reader back actions use it",
        ordered(host, "let requestID = request.id", "[weak selection] in",
          "guard let selection, selection.request.id == requestID, selection.session === session else { return }", "close()")
        && host.split("back: closeCurrentReader").length === 3
        && ordered(leave, "await positions.drain()", "if case .page? = error { return }", "back()")
        && ordered(p, "func changeChapter(_ key: ChapterKey)", "let next = DesktopReaderRequest", "request = next")
        && ordered(p, "func replace(from request: DesktopReaderRequest)", "self.request = request"));
  // Behavior model of the source predicate above, not Swift/UI execution.
  const sessionA = {};
  const routeA = { request: "A", session: sessionA };
  function allowCallback(current) {
    return current?.request === routeA.request && current.session === routeA.session;
  }
  check("delayed A-close model: A closes, chapter B/replaced session/already closed do not",
        allowCallback(routeA) && !allowCallback({ request: "B", session: sessionA })
        && !allowCallback({ request: "A", session: {} }) && !allowCallback(undefined));
  check("iOS app trace byte-identical; same native resize/queue/reuse implementation",
        ios(bp) === ios(p)
        && block(p, "func needsNewReader(", "private struct DesktopReaderActionKey") ===
           block(bp, "func needsNewReader(", "private struct DesktopReaderActionKey")
        && block(p, "private func desktopDetail(", "private var libraryLayout:") ===
           block(bp, "private func desktopDetail(", "private var libraryLayout:")
        && p.includes("downloads.attach(client)") && p.includes("entry.downloads.detach(client)"));
  return results;
}
const [,, before, after, base] = process.argv;
const refs = { before, after, base };
function read(stage, path) {
  return execFileSync("git", ["show", refs[stage] + ":" + path], { encoding: "utf8" });
}
for (const result of audit(read)) console.log("PASS " + result);
for (const [negativePath, mutation, expected] of [
  [BACKUP, () => read("before", BACKUP), "BackupImport restored exactly to base, no global restore epoch"],
  [APP, () => read("after", APP).replace("back: closeCurrentReader", "back: close"), "actual delayed close checks route and session; both reader back actions use it"],
]) {
  let failed = false;
  try { audit((stage, path) => stage === "after" && path === negativePath ? mutation() : read(stage, path)); }
  catch (error) { if (error.message !== expected) throw error; failed = true; }
  if (!failed) throw Error("Negative control unexpectedly passed: " + negativePath);
  console.log("PASS rejected control for " + expected);
}
JS
```
