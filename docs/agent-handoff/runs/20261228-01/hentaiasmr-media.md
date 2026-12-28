```json
{
  "run_id": "20261228-01",
  "task_id": "hentaiasmr-media",
  "status": "draft_pr_open_review_fix_verified_offline",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "claims": [
    "assets/sources/hentaiasmr.js",
    "assets/sources/index.json",
    "docs/agent-handoff/runs/20261228-01/hentaiasmr-media.md"
  ],
  "evidence": [
    "tests/site-report.md:4,14 records a dirty historical v0.0.6 run with media UNSUPPORTED; the pinned base is v0.0.7. f2a772dab54 changed default sorting and blank cover handling. No current upstream cause is established.",
    "At the pinned base, assets/sources/hentaiasmr.js:157–175 skipped an explicitly empty single-file placeholder only when it was the sole playlist entry; a bare placeholder could hide another, supported entry. Both orders reproduced in neutral fixtures.",
    "Review of 9c3a11badc4615c1e00f85fbc21e2abb8c44acc9 found that its file-match count alone also skipped objects containing a second null file or a numeric subtitle file. We reproduced those regressions, and analogous numeric subtitle and extra-metadata cases.",
    "assets/sources/hentaiasmr.js:163–172 now retains the existing single-entry compatibility, while mixed lists only skip a fully matched bare blank-file object (optional whitespace/trailing comma). Multiproperty blanks retain the baseline rejection. Empty-only playlists remain UNSUPPORTED. No URL, permissions, fallback or access change.",
    "docs/SOURCE_API.md:366 defines stable voice directory nodes, track playback via videos, and associated resource resolution via voiceResource. Script and catalog retain v0.0.8; the catalog was not rewritten for this review."
  ],
  "changed_paths": [
    "assets/sources/hentaiasmr.js",
    "assets/sources/index.json",
    "docs/agent-handoff/runs/20261228-01/hentaiasmr-media.md"
  ],
  "tests": [
    {
      "environment": "OpenAI cloud Linux, Node v24.24.0. No external content, player, or device contacted.",
      "setup": "From a local checkout of this draft branch with its commit history and Node 24+, run the command below with bash from the repository root. All three revisions are immutable ancestors of the report; no checkout switch or dependency installation. To replay directly from this report, run replay_from_report instead.",
      "replay_from_report": "python3 -c 'import json; p=\"docs/agent-handoff/runs/20261228-01/hentaiasmr-media.md\"; s=open(p,encoding=\"utf-8\").read(); print(json.loads(s.split(\"\\n\",1)[1].rsplit(\"\\n\",2)[0])[\"tests\"][0][\"command\"])' | bash",
      "command": "set -euo pipefail\nrun_fixture() {\n  git show \"$1:assets/sources/hentaiasmr.js\" |\n    node --permission --input-type=commonjs -e 'const assert = require(\"node:assert/strict\");\nconst {readFileSync} = require(\"node:fs\");\nconst vm = require(\"node:vm\");\nconst profile = process.argv[1];\nassert.ok([\"base\", \"review\", \"fixed\"].includes(profile));\nlet source, title = \"Neutral fixture\", transportCalls = 0;\nclass OfflineURL extends URL {\n  constructor(value, base) {\n    if (base) {\n      assert.match(value, /^(?:$|\\/[a-z]+\\.[a-z0-9]+)$/);\n      super(value, \"https://fixture.invalid/\");\n    } else {\n      super(value);\n    }\n    assert.equal(this.hostname, \"fixture.invalid\");\n  }\n}\nconst Park = {\n  register(value) { source = value; },\n  error(code) { return Object.assign(new Error(code), {code}); },\n  html: {\n    parse() { return {querySelector(s) { return s.startsWith(\"h1\") ? title : null; }, querySelectorAll() { return []; }}; },\n    text(value) { return value || \"\"; },\n  },\n  crypto: {md5Hex(values) { return values.map((_, i) => String(i).padStart(32, \"0\")); }},\n};\nvm.runInNewContext(readFileSync(0, \"utf8\"), {Park, URL: OfflineURL},\n  {timeout: 1000, codeGeneration: {strings: false, wasm: false}});\nsource.http = Object.freeze({\n  get() { transportCalls++; throw new Error(\"Transport is disabled\"); },\n});\nconst key = \"fixture\", row = fields => \"playlist.push({\" + fields + \"});\";\nconst blank = row('\\''file:\"\"'\\''), tone = row('\\''file:\"/tone.mp3\"'\\'');\nconst captioned = row('\\''file:\"/tone.mp3\",tracks:[{file:\"/caption.vtt\"}]'\\'');\nconst codes = {\n  ok: \"OK\", captions: \"OK_WITH_CAPTION\", parse: \"PARSE\", unsupported: \"UNSUPPORTED\",\n};\nconst {ok, captions, parse, unsupported: unsup} = codes;\n// Expected product outcome, plus any known deviation on the pinned/reviewed blobs.\nconst samples = [\n  {name:\"single-supported\", html:tone, fixed:ok},\n  {name:\"empty-before-track\", html:blank+tone, fixed:ok, base:unsup},\n  {name:\"empty-after-track\", html:tone+blank, fixed:ok, base:unsup},\n  {name:\"two-empties-before-track\", html:blank+blank+tone, fixed:ok, base:unsup},\n  {name:\"blank-with-quoted-caption\", html:row('\\''file:\"\",tracks:[{file:\"/caption.vtt\"}]'\\'')+tone, fixed:unsup},\n  {name:\"unsupported-with-valid\", html:row('\\''file:\"/tone.bin\"'\\'')+tone, fixed:unsup},\n  {name:\"malformed-and-valid\", html:row('\\''title:\"missing file\"'\\'')+tone, fixed:parse},\n  {name:\"one-empty\", html:blank, fixed:unsup, detail:true},\n  {name:\"two-empty\", html:blank+blank, fixed:unsup},\n  {name:\"no-blocks\", html:\"\", fixed:unsup},\n  {name:\"captioned\", html:captioned, fixed:captions},\n  {name:\"captioned-after-empty\", html:blank+captioned, fixed:captions, base:unsup},\n  {name:\"blank-plus-null-file\", html:row('\\''file:\"\",file:null'\\'')+tone, fixed:unsup, review:ok},\n  {name:\"blank-plus-numeric-track-file\", html:row('\\''file:\"\",tracks:[{file:7}]'\\'')+tone, fixed:unsup, review:ok},\n  {name:\"blank-plus-numeric-subtitle-field\", html:row('\\''file:\"\",subtitle:7'\\'')+tone, fixed:unsup, review:ok},\n  {name:\"bare-whitespace-trailing-comma\", html:row('\\''\\n file  :  \"\" , \\n'\\'')+tone, fixed:ok, base:unsup},\n  {name:\"single-blank-with-metadata\", html:row('\\''file:\"\",title:\"pending\"'\\''), fixed:unsup, detail:true},\n  {name:\"mixed-blank-with-metadata\", html:row('\\''file:\"\",title:\"pending\"'\\'')+tone, fixed:unsup, review:ok},\n  {name:\"unnamed-page\", html:blank+tone, fixed:parse, noTitle:true},\n  {name:\"single-player-placeholder\", html:'\\''jwplayer(\"player\").setup({file:\"\"});'\\'', fixed:unsup, detail:true},\n];\nasync function observe(fixture) {\n  title = fixture.noTitle ? \"\" : \"Neutral fixture\";\n  source.page = async () => fixture.html;\n  let directory;\n  try { directory = await source.voiceDirectory(key, key); }\n  catch (error) {\n    if (!error.code) throw error;\n    await assert.rejects(source.videos(key, \"\"), e => e.code === error.code);\n    if (fixture.detail) assert.equal((await source.detail(key)).voiceRoot.type, \"directory\");\n    return error.code;\n  }\n  assert.equal(directory.hasNext, false);\n  const audio = directory.items.filter(item => item.type === \"audio\");\n  const subtitles = directory.items.filter(item => item.type === \"subtitle\");\n  assert.equal(audio.length, 1);\n  assert.equal(directory.items.length, 1 + subtitles.length);\n  assert.ok(subtitles.length <= 1);\n  assert.equal(audio[0].subtitleIds.length, subtitles.length);\n  const resources = await source.videos(key, audio[0].id);\n  assert.equal(resources.length, 1);\n  assert.equal(resources[0].format, \"mp3\");\n  if (!subtitles.length) return ok;\n  assert.equal(audio[0].subtitleIds[0], subtitles[0].id);\n  assert.equal((await source.voiceResource(key, subtitles[0].id)).format, \"vtt\");\n  return captions;\n}\n(async () => {\n  let productOK = 0, verified = 0;\n  for (const fixture of samples) {\n    const actual = await observe(fixture), expected = fixture[profile] || fixture.fixed;\n    if (actual === fixture.fixed) productOK++;\n    if (actual === expected) verified++;\n    console.log(fixture.name + \": \" + actual + (actual === expected ? \"\" : \" (expected \" + expected + \")\"));\n  }\n  console.log(profile + \": \" + productOK + \"/\" + samples.length +\n    \" desired outcomes; \" + verified + \"/\" + samples.length +\n    \" profile checks; transport calls \" + transportCalls);\n  assert.equal(verified, samples.length);\n  assert.equal(transportCalls, 0);\n})().catch(error => { console.error(error.name); process.exitCode = 1; });' \"$2\"\n}\nrun_fixture e9df6b43783740a534580d86b00b71020ef22a54 base\nrun_fixture 9c3a11badc4615c1e00f85fbc21e2abb8c44acc9 review\nrun_fixture 565510cb4a57f8277ccaf1ac91794cc26bd9c23f fixed\n",
      "method": "Reads pinned source bytes from Git; the cloud check passed each matching blob to the same program over stdin. VM captures Park.register, stubs the page and title/DOM, and exposes no network API. Any plugin transport call throws and is counted. Only a reserved, non-resolving test origin and inert relative file names enter the URL mock. No media bytes or identifiers are printed.",
      "result": {
        "pinned_base": "15/20 desired outcomes; 20/20 expected profile outcomes; zero transport calls.",
        "reviewed_head": "16/20 desired outcomes; 20/20 expected profile outcomes; zero transport calls. A blank object with a null file, numeric track file, numeric subtitle field, or extra metadata incorrectly returned its valid neighbor.",
        "corrected_commit": "20/20 desired outcomes; 20/20 expected profile outcomes; zero transport calls. All four mixed malformed/extra-field objects retain UNSUPPORTED; valid tracks and subtitle associations resolve in the neutral mock; legacy empty details stay available."
      }
    },
    {
      "command": "git show 565510cb4a57f8277ccaf1ac91794cc26bd9c23f:assets/sources/hentaiasmr.js | node --check -",
      "result": "Patched source syntax passed via stdin."
    },
    {
      "command": "git diff --no-index --check (pinned and corrected sources, plus source index, using in-memory file descriptors)",
      "result": "Exit 0, zero whitespace diagnostics; generated fenced JSON parsed and replay shell syntax checked."
    },
    {
      "command": "JSON.parse and compare every parsed manifest entry",
      "result": "Only the hentaiasmr version differs from the pinned base (0.0.7 → 0.0.8). The review correction did not modify the manifest."
    }
  ],
  "limitations": [
    "Local neutral fixtures only. The previous live UNSUPPORTED report is not attributed to this edge case. An empty or unavailable title may correctly return UNSUPPORTED.",
    "No live-site sweep, media playback or full client build; this does not claim to restore live playback."
  ],
  "conflicts": [
    "Independent review #2 reopened malformed and additional-field blank objects at 9c3a11badc4615c1e00f85fbc21e2abb8c44acc9. The reported behavior was reproduced and addressed in the corrected commit above; independent recheck remains pending."
  ],
  "commit_sha": "565510cb4a57f8277ccaf1ac91794cc26bd9c23f",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/2",
  "next_action": "Independently replay the offline regression cases and review the draft. No merge, upstream action or release."
}
```
