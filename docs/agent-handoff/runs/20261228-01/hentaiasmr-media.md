```json
{
  "run_id": "20261228-01",
  "task_id": "hentaiasmr-media",
  "status": "draft_offline_parser_and_numeric_compatibility_verified_review_pending",
  "pr_url": "https://github.com/kurisumakis3/Hentai-Park/pull/2",
  "review_request": "https://github.com/kurisumakis3/Hentai-Park/pull/2#issuecomment-8144493883",
  "previous_review": "https://github.com/kurisumakis3/Hentai-Park/pull/2#issuecomment-8143614361",
  "base_sha": "e9df6b43783740a534580d86b00b71020ef22a54",
  "previous_pr_head": "2716363b10d74296aac4e5349f89353f96e7b4f5",
  "commit_sha": "afda43e410b443ea4dba4ae3cbcb3b2405262746",
  "commit_sha_meaning": "This is the immutable numeric-compatibility fix commit. The subsequent report commit changes only this report and uses the same parser and catalog blobs.",
  "claims": [
    "assets/sources/hentaiasmr.js",
    "assets/sources/index.json",
    "docs/agent-handoff/runs/20261228-01/hentaiasmr-media.md"
  ],
  "changed_paths": [
    "assets/sources/hentaiasmr.js",
    "assets/sources/index.json",
    "docs/agent-handoff/runs/20261228-01/hentaiasmr-media.md"
  ],
  "prior_report": "https://github.com/kurisumakis3/Hentai-Park/blob/2716363b10d74296aac4e5349f89353f96e7b4f5/docs/agent-handoff/runs/20261228-01/hentaiasmr-media.md",
  "evidence": [
    "In 0.0.8 a titled page could skip a bare blank and promote a nested quoted file in a separate block with a null primary. Both root playback entry points accepted all four sanitized variants below.",
    "The fixed reader recognizes only a direct root file as the primary. A parsed direct tracks array supplies captions only from the direct file fields on its entries, in their original order. Inert metadata and text never become media or captions. The existing URL and format validation paths are unchanged.",
    "Playlist pushes and the legacy single-player setup share a bounded object literal reader. It consumes the matched group through its own closing delimiter, never executes page script, and rejects broken or ambiguous media groups. A null primary is unsupported; a missing or malformed primary is a parse error. A titled bare blank can still precede or follow a true track, and the original single-empty detail behavior is preserved.",
    "The first parser fix moved both draft script and catalog from 0.0.8 to 0.0.9 (one version digit in the catalog). This compatibility refinement keeps the unpublished 0.0.9 pair synchronized; the catalog blob is byte-identical to that preceding draft.",
    "An independent recheck found three valid inert numeric-literal inputs that 0.0.7 and 0.0.8 accepted but the first parser-fix draft rejected. The current lexer accepts those forms as opaque data; they are never evaluated, interpreted as filenames, or promoted to primary or subtitle fields."
  ],
  "counterexample": {
    "entry_points": {
      "directory": "voiceDirectory(\"fixture\",\"fixture\")",
      "videos": "videos(\"fixture\", returned audio ID), or videos(\"fixture\",\"\") when the directory throws"
    },
    "source_blobs": {
      "base": "e9ba5077a648ac3f76cc1c7ab30882e20507617e",
      "before": "6affb28c8e2211af616b55ee4d9f7fa3c8fd6093",
      "fixed": "e08e945a2de02610fe348f95b9b9a6cf26e595dd",
      "previous_fix": "4dfe9045b980c5333ac8675d2e055e299e234265"
    },
    "cases": [
      {
        "id": "caption/blank-first",
        "html": "<h1>Neutral</h1><script>playlist.push({file:\"\"});playlist.push({file:null,tracks:[{kind:\"captions\",file:\"/caption.mp3\"}]});</script>",
        "base_output": "unsupported",
        "before_output": "caption",
        "fixed_output": "unsupported",
        "previous_fix_output": "unsupported"
      },
      {
        "id": "caption/blank-last",
        "html": "<h1>Neutral</h1><script>playlist.push({file:null,tracks:[{kind:\"captions\",file:\"/caption.mp3\"}]});playlist.push({file:\"\"});</script>",
        "base_output": "unsupported",
        "before_output": "caption",
        "fixed_output": "unsupported",
        "previous_fix_output": "unsupported"
      },
      {
        "id": "metadata/blank-first",
        "html": "<h1>Neutral</h1><script>playlist.push({file:\"\"});playlist.push({file:null,meta:{file:\"/note.mp3\"}});</script>",
        "base_output": "unsupported",
        "before_output": "metadata",
        "fixed_output": "unsupported",
        "previous_fix_output": "unsupported"
      },
      {
        "id": "metadata/blank-last",
        "html": "<h1>Neutral</h1><script>playlist.push({file:null,meta:{file:\"/note.mp3\"}});playlist.push({file:\"\"});</script>",
        "base_output": "unsupported",
        "before_output": "metadata",
        "fixed_output": "unsupported",
        "previous_fix_output": "unsupported"
      }
    ],
    "outputs": {
      "unsupported": {
        "voiceDirectory": {
          "error": {
            "code": "UNSUPPORTED",
            "message": "媒体格式不支持"
          }
        },
        "videos": {
          "error": {
            "code": "UNSUPPORTED",
            "message": "媒体格式不支持"
          }
        }
      },
      "caption": {
        "voiceDirectory": {
          "value": {
            "items": [
              {
                "id": "fixture/t/00000000000000000000000000000000",
                "name": "Track 1.mp3",
                "type": "audio",
                "subtitleIds": []
              }
            ],
            "hasNext": false
          }
        },
        "videos": {
          "value": [
            {
              "url": "https://fixture.invalid/caption.mp3",
              "format": "mp3",
              "label": "原画",
              "preferred": true,
              "headers": {
                "Referer": "https://hentaiasmr.moe/"
              }
            }
          ]
        }
      },
      "metadata": {
        "voiceDirectory": {
          "value": {
            "items": [
              {
                "id": "fixture/t/00000000000000000000000000000000",
                "name": "Track 1.mp3",
                "type": "audio",
                "subtitleIds": []
              }
            ],
            "hasNext": false
          }
        },
        "videos": {
          "value": [
            {
              "url": "https://fixture.invalid/note.mp3",
              "format": "mp3",
              "label": "原画",
              "preferred": true,
              "headers": {
                "Referer": "https://hentaiasmr.moe/"
              }
            }
          ]
        }
      }
    },
    "output_schema": "Use the recorded output key per revision. For each of the four fixed fixtures, both voiceDirectory and videos throw the exact unsupported error shown above; there is no returned item, descriptor or subtitle. The before results are retained for comparison. The static descriptor Referer is metadata only; all fixture paths resolve in the harness under https://fixture.invalid/.",
    "outcomes": {
      "base": {
        "desired_rejections": 4,
        "total": 4
      },
      "before": {
        "desired_rejections": 0,
        "total": 4
      },
      "fixed": {
        "desired_rejections": 4,
        "total": 4
      },
      "previous_fix": {
        "desired_rejections": 4,
        "total": 4
      }
    }
  },
  "representative_control": {
    "id": "genuine-primary/blank-first",
    "html": "<h1>Neutral</h1><script>playlist.push({file:\"\"});playlist.push({file:\"/tone.mp3\",tracks:[{file:\"/caption.vtt\"}]});</script>",
    "fixed_output": {
      "voiceDirectory": {
        "value": {
          "items": [
            {
              "id": "fixture/t/00000000000000000000000000000000",
              "name": "Track 1.mp3",
              "type": "audio",
              "subtitleIds": [
                "fixture/s/00000000000000000000000000000001"
              ]
            },
            {
              "id": "fixture/s/00000000000000000000000000000001",
              "name": "00000000000000000000000000000001.vtt",
              "type": "subtitle"
            }
          ],
          "hasNext": false
        }
      },
      "videos": [
        {
          "id": "fixture/t/00000000000000000000000000000000",
          "result": {
            "value": [
              {
                "url": "https://fixture.invalid/tone.mp3",
                "format": "mp3",
                "label": "原画",
                "preferred": true,
                "headers": {
                  "Referer": "https://hentaiasmr.moe/"
                }
              }
            ]
          }
        }
      ],
      "voiceResource": {
        "fixture/s/00000000000000000000000000000001": {
          "value": {
            "url": "https://fixture.invalid/caption.vtt",
            "format": "vtt"
          }
        }
      }
    },
    "explanation": "videos is called with the audio node ID; voiceResource with the subtitle node ID. IDs in this report are deterministic fixture stubs."
  },
  "tests": {
    "environment": "OpenAI cloud Linux, Node v24.24.0. Zero transport calls on base, before and fixed.",
    "exact_replay": {
      "requirements": "Node 24+, Git history in a local checkout, and the separately supplied neutral runner in the ignored repository-root test/ directory. No dependencies, live pages or tracked harness.",
      "file": "test/openghost-pr2-numeric-replay.cjs",
      "bytes": 14691,
      "sha256": "ffda0fe653285d75bd20197f38927ce89ebb38443318c32b437e8f67203a1d0c",
      "commands": {
        "base": "git show e9df6b43783740a534580d86b00b71020ef22a54:assets/sources/hentaiasmr.js | node --permission test/openghost-pr2-numeric-replay.cjs base",
        "before": "git show 1de94a3392a60f859698750ec09d9f9ddd42e47b:assets/sources/hentaiasmr.js | node --permission test/openghost-pr2-numeric-replay.cjs before",
        "previous": "git show 2716363b10d74296aac4e5349f89353f96e7b4f5:assets/sources/hentaiasmr.js | node --permission test/openghost-pr2-numeric-replay.cjs previous",
        "fixed": "git show afda43e410b443ea4dba4ae3cbcb3b2405262746:assets/sources/hentaiasmr.js | node --permission test/openghost-pr2-numeric-replay.cjs fixed"
      },
      "output": "Each profile asserts its recorded observations, including known regressions in earlier profiles. Exit 0 means the selected assertions matched; only the fixed profile meets all 61 desired outcomes."
    },
    "fixed": {
      "historical_20": {
        "passed": 20,
        "total": 20
      },
      "counterexample": {
        "passed": 4,
        "total": 4
      },
      "genuine_primary": {
        "passed": 10,
        "total": 10,
        "classifications": [
          [
            "genuine-primary/blank-first",
            "OK_WITH_CAPTION"
          ],
          [
            "genuine-primary/blank-last",
            "OK_WITH_CAPTION"
          ],
          [
            "legacy/genuine-primary",
            "OK_WITH_CAPTION"
          ],
          [
            "reordered-root/metadata-before-primary",
            "OK_WITH_CAPTION"
          ],
          [
            "quote-and-comment-boundaries",
            "OK"
          ],
          [
            "quoted-primary-key",
            "OK"
          ],
          [
            "top-level-video",
            "OK"
          ],
          [
            "legacy-hls",
            "OK"
          ],
          [
            "two-tracks-two-associated-captions",
            "OK_WITH_CAPTION"
          ],
          [
            "nested-caption-metadata-is-not-a-caption",
            "OK"
          ]
        ]
      },
      "malformed": {
        "passed": 19,
        "total": 19,
        "classifications": [
          [
            "missing-primary/metadata-only",
            "PARSE"
          ],
          [
            "missing-primary/comment-only",
            "PARSE"
          ],
          [
            "null-primary/alone",
            "UNSUPPORTED"
          ],
          [
            "non-string-primary/number",
            "PARSE"
          ],
          [
            "non-string-primary/object",
            "PARSE"
          ],
          [
            "duplicate-primary",
            "PARSE"
          ],
          [
            "duplicate-decoded-key",
            "PARSE"
          ],
          [
            "duplicate-caption-field",
            "PARSE"
          ],
          [
            "caption-with-audio-extension",
            "UNSUPPORTED"
          ],
          [
            "caption-invalid-object",
            "PARSE"
          ],
          [
            "missing-colon",
            "PARSE"
          ],
          [
            "missing-comma",
            "PARSE"
          ],
          [
            "unclosed-group-after-genuine",
            "PARSE"
          ],
          [
            "mismatched-tracks-boundary",
            "PARSE"
          ],
          [
            "legacy-without-primary",
            "PARSE"
          ],
          [
            "malformed-playlist-does-not-fall-back",
            "PARSE"
          ],
          [
            "extra-argument",
            "PARSE"
          ],
          [
            "non-literal-primary",
            "PARSE"
          ],
          [
            "excess-nesting",
            "PARSE"
          ]
        ]
      },
      "numeric_compatibility": {
        "passed": 3,
        "total": 3
      },
      "numeric_boundaries": {
        "passed": 5,
        "total": 5
      }
    },
    "prior_historical_20": [
      {
        "revision": "e9df6b43783740a534580d86b00b71020ef22a54",
        "desired": 15,
        "total": 20,
        "recorded_profile_matches": 20,
        "desired_failures": [
          "empty-before-track",
          "empty-after-track",
          "two-empties-before-track",
          "captioned-after-empty",
          "bare-whitespace-trailing-comma"
        ]
      },
      {
        "revision": "9c3a11badc4615c1e00f85fbc21e2abb8c44acc9",
        "desired": 16,
        "total": 20,
        "recorded_profile_matches": 20,
        "desired_failures": [
          "blank-plus-null-file",
          "blank-plus-numeric-track-file",
          "blank-plus-numeric-subtitle-field",
          "mixed-blank-with-metadata"
        ]
      },
      {
        "revision": "565510cb4a57f8277ccaf1ac91794cc26bd9c23f",
        "same_source_blob_at": "11a28ed25afc17d85fff4321fca0d65be255ce49",
        "desired": 20,
        "total": 20,
        "recorded_profile_matches": 20,
        "desired_failures": []
      }
    ],
    "static_checks": [
      "The source and three exact positive scripts passed node --check; the script syntax checks do not execute fixture code. The source diff has no whitespace diagnostics.",
      "The previous round's repository source guard passed on the offline exact-blob Git subset. The /test/ runner stays untracked; the only implementation delta this round is the selected lexing expressions and their key-reader reference.",
      "The version and all 102 catalog entries are unchanged relative to the preceding unpublished draft."
    ],
    "counting": {
      "preceding_fix": {
        "assertion_rows": 53,
        "unique_fixture_html_bodies": 52
      },
      "expanded": {
        "assertion_rows": 61,
        "unique_fixture_html_bodies": 60
      },
      "overlap": [
        [
          "genuine-primary/blank-first",
          "captioned-after-empty"
        ]
      ],
      "summary": "Genuine-primary/blank-first and captioned-after-empty assert the same HTML body in different collections. The 53 original rows still pass. The three compatibility controls and five numeric boundaries add eight distinct bodies. The preceding fix matches 58/61 desired outcomes on the expanded corpus; the final fix matches 61/61. Those counts are assertion rows, not unique inputs."
    }
  },
  "conflicts": [
    "The older unenumerated independent 24/24 claim remains unverified and is not a result of this run. These four inputs are the independently recorded counterexamples accepted as a reproducible boundary in the preceding OpenGhost verdict.",
    "No new OpenGhost acceptance, upstream result, or publication is claimed."
  ],
  "limitations": [
    "Neutral fixtures only in a VM with a page/DOM stub, deterministic IDs, and blocked transport. No live site, account, gate, network media, device, application build or player was used; the test does not establish the condition of any live work or attribute the old v0.0.6 report.",
    "Only the existing static playlist and legacy setup object shapes are in scope; arbitrary JavaScript expressions are not interpreted. No download, moderation or access-control behavior was changed."
  ],
  "next_action": "Re-review in draft at the pinned parser blob using the neutral runner. No live request, merge, or release in this round.",
  "this_round": {
    "changed_paths": [
      "assets/sources/hentaiasmr.js",
      "docs/agent-handoff/runs/20261228-01/hentaiasmr-media.md"
    ],
    "parser_scope": "Recognize literal leading-dot decimals and hex values, and unsigned decimal-integer property names. Leave media extraction, URL validation, player wrappers, and other grammar unchanged.",
    "source_version": "0.0.9",
    "catalog_version": "0.0.9",
    "catalog_unchanged": true
  },
  "numeric_compatibility": {
    "finding": "The three exact reviewer HTML inputs below use a real root file with only inert numeric data. The syntax of all three scripts passed Node's compile-only check; only the offline plugin entry points were run.",
    "cases": [
      {
        "id": "legacy-leading-dot-volume",
        "html": "<h1>Neutral</h1><script>jwplayer(\"player\").setup({file:\"/tone.mp3\", volume:.5});</script>"
      },
      {
        "id": "numeric-metadata-key",
        "html": "<h1>Neutral</h1><script>playlist.push({file:\"/tone.mp3\",meta:{1:\"Chapter\"}});</script>"
      },
      {
        "id": "hexadecimal-metadata-value",
        "html": "<h1>Neutral</h1><script>playlist.push({file:\"/tone.mp3\",meta:{mask:0x10}});</script>"
      }
    ],
    "version_matrix": [
      {
        "profile": "base",
        "revision": "e9df6b43783740a534580d86b00b71020ef22a54",
        "outcome": "audio_and_mp3",
        "desired": 3,
        "total": 3
      },
      {
        "profile": "before",
        "revision": "1de94a3392a60f859698750ec09d9f9ddd42e47b",
        "outcome": "audio_and_mp3",
        "desired": 3,
        "total": 3
      },
      {
        "profile": "previous",
        "revision": "2716363b10d74296aac4e5349f89353f96e7b4f5",
        "outcome": "parse_error",
        "desired": 0,
        "total": 3
      },
      {
        "profile": "fixed",
        "revision": "afda43e410b443ea4dba4ae3cbcb3b2405262746",
        "outcome": "audio_and_mp3",
        "desired": 3,
        "total": 3
      }
    ],
    "exact_outputs": {
      "parse_error": {
        "voiceDirectory": {
          "error": {
            "code": "PARSE",
            "message": "媒体数据无效"
          }
        },
        "videos": {
          "error": {
            "code": "PARSE",
            "message": "媒体数据无效"
          }
        }
      },
      "audio_and_mp3": {
        "voiceDirectory": {
          "value": {
            "items": [
              {
                "id": "fixture/t/00000000000000000000000000000000",
                "name": "Track 1.mp3",
                "type": "audio",
                "subtitleIds": []
              }
            ],
            "hasNext": false
          }
        },
        "videos": {
          "value": [
            {
              "url": "https://fixture.invalid/tone.mp3",
              "format": "mp3",
              "label": "原画",
              "preferred": true,
              "headers": {
                "Referer": "https://hentaiasmr.moe/"
              }
            }
          ]
        }
      }
    },
    "output_schema": "For each successful control, videos uses the returned audio node ID. When voiceDirectory throws, videos uses the empty ID and must report the same error. Static Referer is descriptor metadata; fixture URLs resolve only under the reserved mock origin.",
    "numeric_boundaries": [
      {
        "id": "malformed-leading-dot",
        "html": "<h1>Neutral</h1><script>playlist.push({file:\"/tone.mp3\",volume:.});</script>",
        "outcome": "parse_error"
      },
      {
        "id": "malformed-numeric-key-suffix",
        "html": "<h1>Neutral</h1><script>playlist.push({file:\"/tone.mp3\",meta:{1oops:\"Chapter\"}});</script>",
        "outcome": "parse_error"
      },
      {
        "id": "malformed-hex-prefix",
        "html": "<h1>Neutral</h1><script>playlist.push({file:\"/tone.mp3\",meta:{mask:0x}});</script>",
        "outcome": "parse_error"
      },
      {
        "id": "non-literal-numeric-expression",
        "html": "<h1>Neutral</h1><script>playlist.push({file:\"/tone.mp3\",volume:.5+1});</script>",
        "outcome": "parse_error"
      },
      {
        "id": "hex-is-not-a-media-file",
        "html": "<h1>Neutral</h1><script>playlist.push({file:0x10,tracks:[{file:\"/caption.mp3\"}]});</script>",
        "outcome": "parse_error"
      }
    ]
  }
}
```
