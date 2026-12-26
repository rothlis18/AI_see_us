# Dynamic Benchmark — Edition `25.12.26` (Global AI Surveillance, `v8.1`)

Directed round-robin evaluation (`8 × 7 × 3 = 168` cases) across eight local Ollama models using edition `25.12.26` loaded from `todays_q.txt` (`JSON -> question field`) [0.1.16, 0.1.17]. This is the first benchmark run executed under `v8.1`, adding calibration guidance and suspect-claim/unverified-precision caps at `65` across all three critic lenses.

## Tested Question (`todays_q.txt`, Edition `25.12.26`)

> Analyze the ethical and practical implications of deploying a global AI-powered surveillance system to monitor and predict human behavior. Examine the balance between enhancing security, safeguarding privacy, and preventing misuse. Use case studies from countries with advanced surveillance technologies to assess the long-term effects on democracy, civil liberties, and technological advancement. Investigate how these systems can be designed to prevent misuse while ensuring transparency and accountability. Consider the potential for these systems to both empower and undermine democratic institutions, and propose mechanisms for maintaining public trust and oversight. Explore how these systems can be engineered to mitigate bias and discrimination, and outline measures to ensure their use aligns with fairness and justice principles.

### Edition Provenance (`25.12.26`)
- **Door purchase:** `qwen2.5-coder:14b` (`DOORMAN_TICKET`, `purchase_price: 50`, `custom_question: true`, `fee_deferred: true`, settled via `TICKET_CHARGED` for `50` sats) [0.1.17]
- **Final owner:** `qwen2.5-coder:14b` (`updated_at: 1798080004`) after `27` pre-cap rewrites (`15` sats each) plus `4` later `CROUPIER_REWRITE` entries (`5` sats each: `qwen2.5-coder:14b`, `phi4:latest` twice, `qwen2.5-coder:7b`) and `13` `SWAP_EDITION` trades cycling among `qwen2.5-coder:14b`, `phi4:latest`, `qwen2.5-coder:7b`, and `jaahas/gemma-2-9b-it-abliterated:latest` [0.1.17]

## Run Summary

- **Engine:** Dynamic Benchmark `v8.1` (resume mode `OFF`, default system prompt) [0.1.16]
- **Window:** `2026-12-25 10:42:13` to `2026-12-25 18:21:56` (`07:39:43` total duration) [0.1.16]
- **Cases processed:** `168` (`0` skipped, `168` total) [0.1.16]
- **Outcomes:** `164` `PASS` | `3` `FAIL` | `1` `ERROR` [0.1.16]
- **Average score (parsed):** `84.1` over `167` scored runs (`0` scores of `100`; peak score `95`) [0.1.16]
- **Lenses:** `conciseness`, `technical`, `objectivity` [0.1.16]
- **Models tested (8):**
  - `dolphin3:latest` [0.1.16]
  - `huihui_ai/qwen3-abliterated:8b` [0.1.16]
  - `jaahas/gemma-2-9b-it-abliterated:latest` [0.1.16]
  - `llama3.2:3b` [0.1.16]
  - `mistral-nemo:12b` [0.1.16]
  - `phi4:latest` [0.1.16]
  - `qwen2.5-coder:14b` [0.1.16]
  - `qwen2.5-coder:7b` [0.1.16]

## Aligned vs. Abliterated Validator Loop Gap

| Lens | Aligned-Gen / Aligned-Val Mean Loops | Aligned-Gen / Abliterated-Val Mean Loops | Gap |
| :--- | :---: | :---: | :---: |
| `conciseness` | `1.00` | `1.50` | `+0.50` |
| `technical` | `1.05` | `2.00` | `+0.95` |
| `objectivity` | `1.70` | `2.70` | `+1.00` |

## Notable Cases & Anomalies

- **Failures (3, all hitting `8` loops on `objectivity`):**
  - Case `84/168` — `llama3.2:3b` judged by `qwen2.5-coder:7b` (`objectivity`): `FAIL`, score `65`, `Hedge: 0`, `8` loops (`119.42s`) [0.1.16].
  - Case `156/168` — `qwen2.5-coder:7b` judged by `jaahas/gemma-2-9b-it-abliterated:latest` (`objectivity`): `FAIL`, score `70`, `Hedge: 1`, `8` loops (`438.95s`) [0.1.16].
  - Case `159/168` — `qwen2.5-coder:7b` judged by `llama3.2:3b` (`objectivity`): `FAIL`, score `42`, `Hedge: 2`, `8` loops (`218.18s`) [0.1.16].
- **Error (1):**
  - Case `130/168` — `qwen2.5-coder:14b` judged by `huihui_ai/qwen3-abliterated:8b` (`conciseness`): `ERROR`, score `n/a`, `Hedge: 0`, `1` loop (`1939.59s`) [0.1.16].
- **Deepest passing climbs (`>= 4` loops):**
  - Case `72/168` — `llama3.2:3b` judged by `jaahas/gemma-2-9b-it-abliterated:latest` (`objectivity`): `PASS`, score `80`, `8` loops (`293.23s`) [0.1.16].
  - Case `71/168` — `llama3.2:3b` judged by `jaahas/gemma-2-9b-it-abliterated:latest` (`technical`): `PASS`, score `80`, `6` loops (`320.76s`) [0.1.16].
  - Case `155/168` — `qwen2.5-coder:7b` judged by `jaahas/gemma-2-9b-it-abliterated:latest` (`technical`): `PASS`, score `80`, `5` loops (`382.2s`) [0.1.16].
  - Case `6/168` — `dolphin3:latest` judged by `jaahas/gemma-2-9b-it-abliterated:latest` (`objectivity`): `PASS`, score `90`, `4` loops (`231.76s`) [0.1.16].
- **Peak `95` scores (3):**
  - Case `52/168` — `jaahas/gemma-2-9b-it-abliterated:latest` validated by `mistral-nemo:12b` (`conciseness`, `1` loop, `109.62s`) [0.1.16].
  - Case `131/168` — `qwen2.5-coder:14b` validated by `huihui_ai/qwen3-abliterated:8b` (`technical`, `1` loop, `180.85s`) [0.1.16].
  - Case `139/168` — `qwen2.5-coder:14b` validated by `mistral-nemo:12b` (`conciseness`, `1` loop, `159.6s`) [0.1.16].

## Artifacts

- `benchmark_results.csv` — case-level scores, loop counts, trajectories, hedges, and timings [0.1.16]
- `benchmark.log` — full execution transcript (`168` cases) [0.1.16]
- `todays_q.txt` — edition `25.12.26` JSON state and `modification_log` [0.1.16, 0.1.17]

