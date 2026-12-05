# Published run of the synthetic example

These files are the committed output of

```
python examples/synthetic_guru/run_example.py --out examples/synthetic_guru/published
```

Anyone can check them with one command, which reruns everything from scratch in a temporary
folder and compares the results byte for byte (about 15 seconds, no data download, no API key):

```
pip install -r requirements.txt
python examples/synthetic_guru/run_example.py --verify
```

The market is a synthetic random walk generated from a fixed seed (`fuffaguru.synthetic`), so
no rule can have a real edge on it. That is the point: the example shows a backtest that looks
good and a check that correctly says it is luck plus selection.

## Where to find each piece

| Question | File | What is in it |
|---|---|---|
| Source trades | `trades_development.csv` (214 trades), `trades_confirmation.csv` (664 trades) | One row per trade: entry time (UTC), side, entry, stop and target price, risk, outcome, gross R, cost R, net R |
| Null / random-entry baseline | same CSV files, columns `flipped_gross_r` and `flipped_net_r`; summary in `REALITY_CHECK.md`, section *Null tests* | The same trade at the same instant in the opposite direction, used for the random-direction test (sign flips at the same entry times). A second null moves the levels to fake prices (0.5-3 ATR away) |
| Transaction costs | column `cost_r`; `recipe.frozen.json` → `costs` | Round trip of 0.25 price units (spread + commission), about 0.06 ATR, charged on every trade and on every null trade. Mean cost: 0.044 R per trade |
| Test specified before evaluation | `recipe.frozen.json`, `trials.jsonl`, `checksums.json` | See below |

## How the test is fixed before it is evaluated

1. **All variants tried are logged.** The fictional guru tries 48 parameter combinations on the
   development period; every one is written to `trials.jsonl` with its fingerprint and result.
   The p-values in the report are adjusted for those 48 trials (Šidák).
2. **The chosen rules are frozen before the confirmation data are used.** `recipe.frozen.json`
   holds the rules, costs, controls and the closing rules (when the idea is declared dead),
   with a sha256 fingerprint of all of it:
   `1fd40f3d9f64e1b6eba848082aac58ae1139a0969d1325ce687d9caafc7a9379`.
   In the script the freeze happens first; the confirmation period (three times longer,
   never used for the choice) is generated and evaluated only after it.
3. **The published freeze is enforced.** `--verify` recomputes the fingerprint and stops
   *before* running the confirmation period if the rules differ from the published ones, so
   the confirmation result cannot be produced with rules changed after the fact.
4. **The closing rules decide, not the author.** They were written in the frozen recipe before
   the confirmation: dead if the confirmation mean is not above zero, if it does not beat
   random direction (adjusted p ≤ 0.05), or if real levels do not beat fake levels (p ≤ 0.05).

For real (non-synthetic) use, the same tool freezes the recipe with `fuffaguru freeze`, and the
commit time of the frozen file in git is the public proof that it came before the results.

## Result

| | Development (chosen here) | Confirmation (new data) |
|---|---|---|
| Trades | 214 | 664 |
| Mean result after costs | +0.220 R | −0.007 R |
| Beats random direction? | yes, adjusted p = 0.024 (it was chosen on these data) | no, p = 0.088 |
| Beats fake levels? | no, adjusted p = 1.000 | no, p = 0.608 |

Verdict: **NO EVIDENCE OF EDGE**, as it must be on a random walk. Full report: `REALITY_CHECK.md`.

Tested with Python 3.12, numpy 2.5 and pandas 3.0 on Windows; the random generator is numpy's
PCG64 with fixed seeds. If `--verify` reports a difference on your machine, please open an issue
with your versions: that would be a bug.
