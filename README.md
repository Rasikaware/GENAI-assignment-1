# Assignment 1 - Detecting Scientific Conflicts with Prompting


Three pairs of papers that disagree. For each pair the model gets both abstracts plus the
sections carrying the disagreement, and returns JSON with three fields: the conflicting
claim, a `conflict_type` from a closed list of six, and a 2–4 sentence explanation.
**Zero-shot** and **few-shot** prompting are compared against gold labels written *before*
any model was run.

## Method

| Step | What happens |
|---|---|
| 1 · Fetch | Abstracts from the arXiv API; section text from the PDF by heading regex, capped at 6000 chars/paper, bibliography dropped |
| 2 · Gold labels | Written by hand after reading the papers, before any run — so the reference is not graded against the model's own output |
| 3 · Prompts | One shared instruction block (role, six conflict types, 4 rules, schema). `zero_shot` = block alone (290 w). `few_shot` = block + 2 worked examples (639 w) using two label types absent from the gold set, so they cannot leak an answer |
| 4 · Run | 3 pairs × 2 strategies = 6 calls. Paper text is identical across strategies, so the examples are the only variable |
| 5 · Score | `type_correct` automatic; `claim_correct` and `explanation_score` (1–5) by hand |

Model: `openai/gpt-oss-120b` via Groq · `temperature=0.0` · `max_completion_tokens=5000` ·
JSON response mode · single seed.

## How to run

```bash
pip install groq pypdf                 # cell 2 does this
export GROQ_API_KEY=...                # or paste at the prompt in cell 3
jupyter notebook Assignment_1_Prompting_V1.ipynb
```

Run cells top to bottom. The first run downloads six PDFs (network required); later runs
read `outputs/cache/`. If a paper prints `NOTHING - widen the keywords`, add terms to its
`sections` list in `PAIRS`. To rescore, edit `outputs/results.csv` and re-run the last cell.

## Outputs

| Path | Content |
|---|---|
| `gold_labels/*.json` | one gold-label file per pair |
| `outputs/model_outputs/<strategy>/<pair>.json` | 6 model outputs |
| `outputs/prompts/*.txt` | both prompts verbatim, for the appendix |
| `outputs/results.csv` · `results_table.md` | the comparison table |

## Results

| Pair | Topic | Gold type | Zero-shot | Few-shot |
|---|---|---|---|---|
| 1 | Emergent abilities | `methodological_disagreement` | ✓ (expl. 2) | ✓ (expl. 3) |
| 2 | Attention as explanation | `definition_scope_mismatch` | ✗ `contradictory_results` (2) | ✓ (2) |
| 3 | NCF vs dot product | `replication_failure` | ✗ `contradictory_results` (2) | ✗ `contradictory_results` (3) |

**Type accuracy 1/3 → 2/3. Mean explanation 2.00 → 2.67.** Few-shot also fixed all format
violations: zero-shot broke the "phrase the claim as a proposition" rule on pairs 2 and 3.

## Key finding

The model's default when unsure is `contradictory_results` — the most generic label,
chosen in 3 of 6 runs and correct in none. It reliably identifies *what* two papers
disagree about and stops one level short of *where* the disagreement lives (metric choice,
definitional scope, baseline tuning). See `report.docx`.
