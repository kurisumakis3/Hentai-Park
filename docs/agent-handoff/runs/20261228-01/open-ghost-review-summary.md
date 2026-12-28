# OpenGhost: current evidence index

```json
{
  "run_id": "20261228-01",
  "task_id": "openghost-review",
  "status": "refreshed_followup_index_awaiting_openghost_verdict",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "rounds_completed": 2,
  "historical_evidence_index": "https://github.com/kurisumakis3/Hentai-Park/blob/7295915ff6df4574e8140ec40c9f2c38dc696d74/docs/agent-handoff/runs/20261228-01/open-ghost-review-summary.md",
  "historical_evidence": [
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
  "review_comments": [
    "https://github.com/kurisumakis3/Hentai-Park/pull/2#issuecomment-8144493883",
    "https://github.com/kurisumakis3/Hentai-Park/pull/5#issuecomment-8144494194",
    "https://github.com/kurisumakis3/Hentai-Park/pull/6#issuecomment-8144494966"
  ],
  "current_prs": [
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/1",
      "head_sha": "1286414b31df98c44b9526a467d6db6236acf2a8",
      "draft": true,
      "report_url": "https://github.com/kurisumakis3/Hentai-Park/blob/1286414b31df98c44b9526a467d6db6236acf2a8/docs/agent-handoff/runs/20261228-01/missav.md",
      "disposition": "Report-only scoped no-change finding; not live-site, Android or playback validation."
    },
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/2",
      "head_sha": "40b560a9850277b37f6181f8ae64422511a767be",
      "draft": true,
      "report_url": "https://github.com/kurisumakis3/Hentai-Park/blob/40b560a9850277b37f6181f8ae64422511a767be/docs/agent-handoff/runs/20261228-01/hentaiasmr-media.md",
      "disposition": "Target false-primary and compatibility fix verified offline; keep draft pending OpenGhost."
    },
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/3",
      "head_sha": "74b79d4a16c62bbeb94c0679badd7c8f280f9f3f",
      "draft": true,
      "report_url": "https://github.com/kurisumakis3/Hentai-Park/blob/74b79d4a16c62bbeb94c0679badd7c8f280f9f3f/docs/agent-handoff/runs/20261228-01/pornhub-comments.md",
      "disposition": "Report-only scoped no-change finding; not live-site, Android or playback validation."
    },
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/4",
      "head_sha": "28b82b99bda046de6681026d1e7bd00e6fe358d0",
      "draft": true,
      "report_url": "https://github.com/kurisumakis3/Hentai-Park/blob/28b82b99bda046de6681026d1e7bd00e6fe358d0/docs/agent-handoff/runs/20261228-01/pixibb-search.md",
      "disposition": "Report-only scoped no-change finding; not live-site, Android or playback validation."
    },
    {
      "pr": "https://github.com/kurisumakis3/Hentai-Park/pull/5",
      "head_sha": "d9ae9a0333303aa5cc37a0446e377646d69c7fd1",
      "draft": true,
      "report_url": "https://github.com/kurisumakis3/Hentai-Park/blob/d9ae9a0333303aa5cc37a0446e377646d69c7fd1/docs/agent-handoff/runs/20261228-01/macos-ui.md",
      "disposition": "OpenGhost found no new source blocker. Apple builds, native AppKit/UI, accessibility, resize, runtime partial-download and save/retry: not_run."
    }
  ],
  "tests": {
    "parser": {
      "implementation_sha": "afda43e410b443ea4dba4ae3cbcb3b2405262746",
      "catalog_version": "0.0.9",
      "implemented": "Nested/missing primary rejection; valid top-level and literal compatibility controls.",
      "independently_verified": "4 false-primary cases rejected at both APIs, 3 numeric compatibility examples restored; full portable replay 61 assertion rows / 60 distinct HTML inputs, zero transport."
    },
    "native_apple": "not_run; no authorized exact-head native environment",
    "ci": {
      "observation": "Exact-head combined status and workflow queries, not a green CI claim.",
      "entries": [
        {
          "pr": 1,
          "combined_status_entries": 0,
          "workflow_runs": 0
        },
        {
          "pr": 2,
          "combined_status_entries": 0,
          "workflow_runs": 0
        },
        {
          "pr": 3,
          "combined_status_entries": 0,
          "workflow_runs": 0
        },
        {
          "pr": 4,
          "combined_status_entries": 0,
          "workflow_runs": 0
        },
        {
          "pr": 5,
          "combined_status_entries": 0,
          "workflow_runs": 0
        }
      ]
    }
  },
  "limitations": [
    "Offline fixture evidence only; no live sites/players/device checks.",
    "Source PRs remain open drafts. No approvals, merges or releases."
  ],
  "next_action": "OpenGhost final decision for #2, native Apple evidence required for #5 before acceptance."
}
```
