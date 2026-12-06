+# Detecting Scientific Conflicts with Prompting

Assignment 1 · Engineering with Generative AI · Rasika Manoj Ware

## Method

Three pairs of disagreeing papers. Each call gets both abstracts plus PDF-extracted sections carrying the disagreement (6000 chars/paper) and returns JSON: the conflicting claim, one of six conflict types, a 2–4 sentence explanation. Gold labels were written before any run. The only variable below is the prompt — `zero_shot` is the instruction block alone (290 w); `few_shot` adds two worked examples (639 w) whose label types are absent from the gold set, so they cannot leak an answer. Model `openai/gpt-oss-120b` via Groq, temperature 0.0, JSON mode, single seed.

## Results

| Pair | Strategy | Gold conflict type | Model conflict type | Type | Expl. |
|---|---|---|---|---|---|
| 1 | zero_shot | `methodological_disagreement` | `methodological_disagreement` | yes | 2 |
| 1 | few_shot | `methodological_disagreement` | `methodological_disagreement` | yes | 3 |
| 2 | zero_shot | `definition_scope_mismatch` | `contradictory_results` | no | 2 |
| 2 | few_shot | `definition_scope_mismatch` | `definition_scope_mismatch` | yes | 2 |
| 3 | zero_shot | `replication_failure` | `contradictory_results` | no | 2 |
| 3 | few_shot | `replication_failure` | `contradictory_results` | no | 3 |

Exact type accuracy 1/3 → 2/3; mean explanation 2.00 → 2.67. Few-shot also fixed every format violation: zero-shot broke the "claim as a proposition" rule on pairs 2 and 3.

## LLM observation vs. our conclusion

| Pair | What the LLM reported | What we concluded |
|---|---|---|
| 1 · Emergent abilities | Jumps vanish under continuous metrics and finer resolution — metric artifacts, not model behaviour. Correct label, both strategies. | Same mechanism, plus what the model never reaches: no raw numbers conflict, so both papers could be reproduced exactly and still disagree. |
| 2 · Attention | Zero-shot: the papers reach opposite conclusions on attention's explanatory value. Few-shot: different notions of explanation and distinct designs. | Paper A tests an exclusive criterion — attention explains only if no alternative distribution yields the same output — with the model frozen; Paper B allows plural explanations and retrains the adversary end to end. |
| 3 · NCF vs dot product | Opposite empirical findings on the same datasets, from different configurations and tuning. Both strategies. | Same data, protocol and metrics, re-run: the headline dies once the dot-product baseline is tuned with equal care. An under-tuned baseline, not a different question. |

## What this shows

- **Systematic, not random.** When unsure the model falls back on `contradictory_results` — 3 of 6 runs, correct in none; our gold set never uses it, since in all three disputes the raw measurements reproduce.
- **It stops one level short** — naming what two papers disagree about, not where the disagreement lives. Pair 3 is clearest: both runs state that Paper B re-ran the same experiments, then ignore their own evidence.
- **Few-shot teaches a habit, not a label:** declining the obvious choice and naming a mechanism. That transferred to pair 2, not pair 3, where Paper A's extraction gave 1571 characters against Paper B's 6000.

## Conclusion

Few-shot is worth its 2.2× prompt cost, but the gain is shallow. Next: fix the pair 3 extraction and re-run, which tests the context-asymmetry explanation for free; add a tie-break rule for the colliding label pair (later paper re-runs the earlier protocol on the earlier data → `replication_failure`); run three seeds, since six runs on one seed cannot separate a prompt effect from noise.

---

**Results:**

| Pair | Topic | Gold type | Zero-shot | Few-shot |
|---|---|---|---|---|
| 1 | Emergent abilities | `methodological_disagreement` | ✓ (expl. 2) | ✓ (expl. 3) |
| 2 | Attention as explanation | `definition_scope_mismatch` | ✗ `contradictory_results` (2) | ✓ (2) |
| 3 | NCF vs dot product | `replication_failure` | ✗ `contradictory_results` (2) | ✗ `contradictory_results` (3) |

**Type accuracy 1/3 → 2/3. Mean explanation 2.00 → 2.67.** Few-shot also fixed all format violations: zero-shot broke the "phrase the claim as a proposition" rule on pairs 2 and 3.

**Key finding:**

The model's default when unsure is `contradictory_results` — the most generic label, chosen in 3 of 6 runs and correct in none. It reliably identifies *what* two papers disagree about and stops one level short of *where* the disagreement lives (metric choice, definitional scope, baseline tuning). See `report.docx`.
