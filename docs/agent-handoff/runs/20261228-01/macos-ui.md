# macos-ui · 20261228-01

The independently reviewed changes are on the personal fork in draft. This handoff follows the code commit identified below. Native build and runtime verification remain outstanding.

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
      "finding": "The original change adds a freely resizable macOS main window and moves comic and novel chapters into their own native window. Source observations do not establish a runtime root cause for the reported resize symptom.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/e9df6b43783740a534580d86b00b71020ef22a54/clients/apple/App/ParkApp.swift#L62-L76",
        "https://github.com/kurisumakis3/Hentai-Park/blob/c12e36398e3f432899c12e749dd68366cbd866ed/clients/apple/App/ParkApp.swift#L154-L280"
      ]
    },
    {
      "finding": "The nil history notification is not a unique restore signal. Routine content-blocking and content-rule changes send it too. Details respond to nil with a refresh; only the restore UI call gates native readers.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/c12e36398e3f432899c12e749dd68366cbd866ed/clients/apple/Sources/ParkCore/BackupImport.swift#L105-L106",
        "https://github.com/kurisumakis3/Hentai-Park/blob/c12e36398e3f432899c12e749dd68366cbd866ed/clients/apple/Sources/ParkCore/HistoryActions.swift#L21-L31",
        "https://github.com/kurisumakis3/Hentai-Park/blob/c12e36398e3f432899c12e749dd68366cbd866ed/clients/apple/Sources/ParkCore/ContentRuleSettings.swift#L150-L157",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/App/SourceDirectory.swift#L2131-L2136"
      ]
    },
    {
      "finding": "The restore UI guard stops new readers, closes existing windows, cancels tracked comic saves and waits for native sessions plus already-accepted novel writes. Backup import on macOS advances the reader/playlist epoch around the native transaction and balances the gate on success or failure. The Actor method that checks and commits reader turns is synchronous. A restore can merge records; stale resume data was a possible race, not observed data loss.",
      "refs": [
        "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/App/ParkApp.swift#L363-L375",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/App/ParkApp.swift#L3513-L3543",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/App/NovelReader.swift#L884-L890",
        "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/Sources/ParkCore/BackupImport.swift#L89-L106",
        "https://github.com/kurisumakis3/Hentai-Park/blob/c12e36398e3f432899c12e749dd68366cbd866ed/clients/apple/Sources/ParkCore/AuthorPlaylists.swift#L96-L108"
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
      "disposition": "Addressed in source with explicit restore-call gate and macOS-only serialized epoch fence. Does not equate nil with restore or weaken privacy. Existing session/position queues are joined before the transaction; accepted earlier position saves may finish first. Future UI callers should use the same gate. No AppKit/store race reproduced.",
      "reference": "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/App/ParkApp.swift#L363-L375"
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
      "disposition": "Addressed in source. Unprotected user close is deferred through NovelReader.leave and rechecks the route token. Lock, protected inactive windows and restore bypass the user prompt. Apple documents that close() bypasses windowShouldClose; command and retry behavior have not been tested on hardware.",
      "reference": "https://github.com/kurisumakis3/Hentai-Park/blob/f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f/clients/apple/App/ParkApp.swift#L327-L351",
      "api": "https://developer.apple.com/documentation/AppKit/NSWindow/close%28%29"
    }
  ],
  "changed_paths": [
    "clients/apple/App/ParkApp.swift",
    "clients/apple/App/SourceDirectory.swift",
    "clients/apple/App/NovelReader.swift",
    "clients/apple/Sources/ParkCore/BackupImport.swift",
    "docs/agent-handoff/runs/20261228-01/macos-ui.md"
  ],
  "tests": [
    {
      "name": "Pinned fork and Git identities",
      "status": "passed",
      "result": "Draft #5 remained open on the expected branch and old head before the update. Four original and four new blobs matched independently calculated Git identities, and the GitHub compare reported just the four approved production files."
    },
    {
      "name": "Follow-up structural source audit",
      "status": "passed",
      "command": "python3 - c12e36398e3f432899c12e749dd68366cbd866ed f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f (test program below)",
      "result": "Nine checks passed. The iOS preprocessor paths of the three app files are byte-identical to the prior draft revision. The iOS restore transaction stayed the same via a forwarding wrapper. These tests are lexical/predicate checks, not Swift syntax/type checking."
    },
    {
      "name": "Follow-up diff added-line whitespace",
      "status": "passed",
      "command": "git apply --whitespace=error-all --numstat -",
      "result": "The audit feeds complete local diffs to that command and requires all four expected paths."
    },
    {
      "name": "Apple compiler and interactive macOS/iOS",
      "status": "not_run",
      "reason": "Managed host is Linux; swiftc, Xcode and Apple SDK/hardware not available. No owner machine, live source, video player or CI launch used."
    }
  ],
  "limitations": [
    "No Apple compile or runtime evidence of resizing, scroll/editor state, entry focus, keyboard/Cmd-W/red-close retry, permission obscuration, offline behavior or Application Support/backup concurrency.",
    "Prior draft had ten source assertions; the original standalone harness was not retained in that draft. The current repeatable source audit below supersedes that evidence for this revision.",
    "Only comic/novel reader presentation changed; unrelated media and app UI remain out of scope. AppKit may manage focus/visibility differently than the source model; verify on target macOS versions."
  ],
  "conflicts": [],
  "previous_head": "c12e36398e3f432899c12e749dd68366cbd866ed",
  "commit_sha": "f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/5",
  "next_action": "On a separately authorized Apple/Xcode environment, build macOS and iOS. With local fixtures only, resize the main window with unsaved Network input; reopen the same chapter from downloads vs source; verify fresh chapter navigation after edit/restore; close the last library window while the reader owns a queue client; exercise delayed and failed novel save through red/Cmd-W, secure/inactive close and forced backup restore. Repeat on macOS 12 and 13+ where possible and verify iPhone/iPad still use their original route. Do not integrate yet."
}
```

## Repeat the offline follow-up audit

From a checkout containing the two named commits, run the audit below. The same predicates ran against the exact GitHub blob bytes in the managed Linux environment. It makes no network calls and does not launch the app. Treat its output as source evidence only.

```sh
python3 - c12e36398e3f432899c12e749dd68366cbd866ed f6a68fdfe319745fc8e31d73b0b0629e52eb5a2f <<'PY'
import difflib, hashlib, json, re, subprocess, sys


APP = "clients/apple/App/ParkApp.swift"
DETAIL = "clients/apple/App/SourceDirectory.swift"
NOVEL = "clients/apple/App/NovelReader.swift"
BACKUP = "clients/apple/Sources/ParkCore/BackupImport.swift"
CORE = "clients/apple/Sources/ParkCore/AuthorPlaylists.swift"
PATHS = (APP, DETAIL, NOVEL, BACKUP)

def platform(source, name):
    keep, frames, result = True, [], []
    def enabled(expr):
        values = re.findall(r"os\((\w+)\)", expr)
        assert values and re.sub(r"os\(\w+\)|\s+|\|\|", "", expr) == "", expr
        return name in values
    for line in source.splitlines(keepends=True):
        match = re.fullmatch(r"\s*#(if|elseif|else|endif)(?: ([^\n]+))?\n?", line)
        if not match:
            if keep: result.append(line)
            continue
        action, expr = match.groups()
        if action == "if":
            use = enabled(expr)
            frames.append((keep, use))
            keep = keep and use
        elif action in ("elseif", "else"):
            previous, taken = frames.pop()
            use = action == "else" or enabled(expr)
            keep = previous and not taken and use
            frames.append((previous, taken or use))
        elif action == "endif":
            keep, _ = frames.pop()
    assert not frames
    return "".join(result)

def block(source, begin, end):
    return source[source.index(begin):source.index(end, source.index(begin) + len(begin))]

def ordered(source, *parts):
    cursor = 0
    for part in parts:
        cursor = source.index(part, cursor) + len(part)

def audit(read):
    old = {p: read("before", p) for p in PATHS}
    new = {p: read("after", p) for p in PATHS}
    assert all(platform(old[p], "iOS") == platform(new[p], "iOS") for p in (APP, DETAIL, NOVEL))
    print("PASS exact iOS app/detail/novel traces", flush=True)
    restore_impl = ("        let reviewGeneration=", "    public func bundledRestoreCandidate(")
    assert block(platform(old[BACKUP], "iOS"), *restore_impl) == block(platform(new[BACKUP], "iOS"), *restore_impl)
    assert "changingPrivacy" not in platform(new[BACKUP], "iOS")
    print("PASS original iOS restore transaction", flush=True)

    mac = platform(new[APP], "macOS")
    dedup = block(mac, "func needsNewReader(", "private struct DesktopReaderActionKey")
    for term in ("key != old.key", "library !== old.library", "work.chapters.elementsEqual",
                 "$0.id == $1.id && $0.title == $1.title", "initialPage != nil", "incognito != old.incognito"):
        assert term in dedup, term
    ordered(mac, "guard !closed, request.needsNewReader", "novelAnchor = nil", "self.request = request")
    ordered(mac, "if let entry = entries[id]", "entry.selection.replace(from: request)", "entry.window.makeKeyAndOrderFront(nil)")
    print("PASS reader reuse separates offline/online and chapter metadata", flush=True)

    layout = block(mac, "private func desktopDetail(", "private var libraryLayout:")
    assert layout.count("detail(showBack:") == 1 and "detailCanvas(" not in layout
    ordered(layout, "pane.size.width >=", "if splitSettings", "if destination != nil", "detail(showBack: !splitSettings, hideSettingsHeader: splitSettings)")
    print("PASS one active settings detail slot", flush=True)

    launch = block(mac, "func open(_ request: DesktopReaderRequest", "private func userCloseHandler")
    assert launch.count("downloads.attach(client)") == 1 and "guard !restoring" in launch
    will_close = block(mac, "func windowWillClose(", "func prepareForBackupRestore()")
    ordered(will_close, "entries.removeValue(forKey: id)", "entry.selection.retire()", "retiring[client] = stopped", "entry.downloads.detach(client)")
    assert will_close.count("entry.downloads.detach(client)") == 1
    print("PASS queue registration balanced with reader lifecycle", flush=True)

    gate = block(mac, "func prepareForBackupRestore()", "func finishBackupRestore()")
    ordered(gate, "restoring = true", "window.close()", "await stopped.value", "await NovelReader.finishPendingDesktopPositions()")
    assert "window.performClose" not in gate
    launcher = block(mac, "private func restore(_ url: URL", "private func refresh()")
    ordered(launcher, "prepareForBackupRestore()", "defer { readers?.finishBackupRestore() }",
            "session.restoreBackup(from:", "await didRestore()")
    ordered(mac, "func retire()", "starting?.cancel()", "for write in writes { write.cancel() }",
            "await opened?.close()", "await starting?.value", "await write.result")
    ordered(mac, "guard isCurrent(requestID), let session", "let write = Task", "comicWrites[id] = write")
    print("PASS no native-reader launch during UI restore; tracked work closes and joins", flush=True)

    backup = block(platform(new[BACKUP], "macOS"), "func restoreBackup(from url: URL, library: SourceLibrary, browser:", "private func restoreBackupSnapshot(")
    assert backup.count("begin: false") == 2
    ordered(backup, "await AuthorPlaylistFiles.shared.changingPrivacy(directory, begin: true)",
            "try await restoreBackupSnapshot(", "begin: false", "return missing", "catch {", "begin: false", "throw error")
    writer = block(read("before", CORE), "func commitReaderTurn(", "private func read(")
    assert " async " not in writer
    ordered(writer, "Task.checkCancellation()", "guard try allows", "store.turnPage(")
    perms = block(read("before", CORE), "func changingPrivacy(", "func setDeleteAfterRead(")
    assert "epochs[root] = UUID()" in perms and "p.generation == epochs[root]" in perms
    assert "changing[root, default: 0] == 0" in perms
    print("PASS macOS restore epoch is balanced; reader commit is synchronous under the epoch check", flush=True)

    close = block(mac, "private func userCloseHandler", "func windowWillClose(")
    ordered(close, "settings.adultConfirmed == true", "settings.onboarded == true, !entry.access.locked",
            "settings.secureScreen == true || settings.appLock == true", "userCloseAction",
            "current == token", "action()", "return false")
    novel = platform(new[NOVEL], "macOS")
    leave = block(novel, "private func leave()", "private func jump(")
    ordered(leave, "guard writing else { back(); return }", "await positions.drain()", "if case .page? = error { return }", "back()")
    assert "registerClose(nativeCloseToken, leave)" in novel and "registerClose(nativeCloseToken, nil)" in novel
    assert "if desktopReaderWindowActions?.isCurrent() == false { return }" in novel
    assert "for (_, task) in Array(tails.values) { await task.value }" in novel
    print("PASS normal native close delegates to novel save/retry; restore stays forced", flush=True)

    source = platform(new[DETAIL], "macOS")
    assert "event.object == nil || (event.object as? Set<LibraryWorkID>)?.contains(work.libraryID) == true" in source
    assert ".parkHistoryChanged" not in gate
    print("PASS nil history refreshes details but does not classify restore", flush=True)

    patch = "".join("diff --git a/{0} b/{0}\n".format(p)
        + "".join(difflib.unified_diff(old[p].splitlines(keepends=True), new[p].splitlines(keepends=True), "a/" + p, "b/" + p))
        for p in PATHS)
    run = subprocess.run(["git", "apply", "--whitespace=error-all", "--numstat", "-"], input=patch.encode(), capture_output=True)
    assert run.returncode == 0, run.stderr.decode()
    assert set(line.split("\t")[-1] for line in run.stdout.decode().splitlines()) == set(PATHS)
    print(run.stdout.decode().strip(), flush=True)
    for p in PATHS:
        def identity(value):
            blob = value.encode()
            return hashlib.sha1(b"blob " + str(len(blob)).encode() + b"\0" + blob).hexdigest()
        print(p, identity(old[p]), identity(new[p]), flush=True)

before, after = sys.argv[1:]
def read(kind, path):
    return subprocess.check_output(["git", "show", (before if kind == "before" else after) + ":" + path]).decode()
audit(read)
PY
```
