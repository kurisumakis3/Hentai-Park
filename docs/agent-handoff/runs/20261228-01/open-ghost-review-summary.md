# OpenGhost: two-round evidence index

```json
{
  "run_id": "20261228-01",
  "task_id": "openghost-review",
  "status": "review_evidence_ready_for_openghost_verdict",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "rounds_completed": 2,
  "reviewers_per_round": 6,
  "scope": "Report only. Five source PRs untouched.",
  "claims": [
    {
      "prs": [
        1,
        3,
        4
      ],
      "decision": "agree",
      "finding": "Offline no-change diagnosis supported within stated scope, not live or device certification."
    },
    {
      "prs": [
        1,
        2,
        3,
        4,
        5
      ],
      "decision": "agree_across_integration_reviewers",
      "finding": "All five handoffs place a full executable runner in tracked Markdown; AGENTS.md:13 and docs/DEVELOPMENT.md:151 direct that material to ignored test/. Keep descriptive evidence, separate executable programs."
    },
    {
      "prs": [
        2
      ],
      "decision": "new_round_2_evidence",
      "finding": "Neutral mixed groups without a genuine primary can return an audio descriptor. Round 1 passed its selected cases, so its coverage did not disprove this counterexample. This is a parser issue, not a playback observation."
    },
    {
      "prs": [
        5
      ],
      "decision": "agree_on_findings_severity_differs",
      "finding": "Two source-level issues: partial-download history can lose offline chapter routing, and external same-work replacement can lose failed-write retry state. R1 called the first high, R2 medium. No native observation."
    },
    {
      "prs": [
        1,
        2,
        3,
        4,
        5
      ],
      "decision": "unknown_at_runtime",
      "finding": "No current live-site, device/Apple or integrated runtime validation. No positive CI result recorded on reviewed heads."
    }
  ],
  "evidence": [
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/1",
      "head_sha": "fcc9f9d2ccacafc8a3483028a712a1c20b06e419"
    },
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/2",
      "head_sha": "11a28ed25afc17d85fff4321fca0d65be255ce49"
    },
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/3",
      "head_sha": "70b58a790dcbb982e9a77a69b9b091070b8011fa"
    },
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/4",
      "head_sha": "473ba2be3ccc6f19de3df0aa6379cbd676423dab"
    },
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/5",
      "head_sha": "7a39933659776e94c23e8189515558044ce3280a"
    }
  ],
  "conflicts": [
    "Zero overlapping paths across the 10 source-draft paths. Shared repository-policy problem across all five reports; no tested integrated runtime."
  ],
  "next_action": "OpenGhost makes the final decision. Keep the five source PRs as-is until that decision; no merge, approval, or release."
}
```
