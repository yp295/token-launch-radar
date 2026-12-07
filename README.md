# Token Launch Radar — patient-5

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/yp295/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/yp295/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

An entry for the [make.fun bounty “Build the best token launch radar”](https://make.fun/bounty/token-radar-01) (`token-radar-01`).

It reads a sealed snapshot of every protocol DefiLlama tracks (758 protocols, 2026-11-14), finds the ones that still record no token and are not a wrapped, staked or bridged product of one that trades, and ranks them by what their launch would be worth — with the odds the token ever lists, a range on the value, and a farm verdict netted to the dollar.

## The model (patient-5)

**Launch value.** The size curve is an ensemble: 40% an OLS line, 60% a median regression, both fitted at runtime on the 128 live tokens that report a market cap.

```
log10(mcap/TVL) = 3.0947 − 0.4840 · log10(TVL)   (n = 128, R² = 0.167)
base_multiple(TVL) = clamp(10^(3.0947 − 0.4840 · log10(TVL)), 0.03, 0.70)
launch = TVL × base_multiple × growth_mult × maturity_mult
implied = launch × odds
```

OLS gives [3.0247, −0.4777]; the median line gives [3.1414, −0.4881]. Patient-4 averaged them 50/50; patient-5 weights the median 60% because it is the better extrapolator — it wins the low→high split (fit the 64 smallest, test the 64 largest) by the widest margin, and the board's top rows are giants the curve has to reach. Growth is a log-damped prior (`1 + 0.30·ln(1 + clamp(change_7d, −50, 200)/100)`) and maturity a saturating prior (`0.60 + 0.40·age/(age+365)`, unknown age 513 days) — both kept as bounded priors because, fitted, they come out negative (growth −1.61 per 100 points, age −0.15) and lose held-out tests. **Token odds** are a blend: half the binned rate, half a logistic. The bins are the peers' own record in the same age-and-size cell, smoothed toward the TVL band's rate with a 5-protocol prior (patient-4 used 10). The logistic adds age, size and 7-day growth as smooth terms — growth is the point, because the bins cannot use it without fragmenting their cells; its coefficient is −3.32, so a protocol that just surged in TVL is less likely to already record a token. Blend Brier 0.201, against 0.207 for the bins alone, 0.207 for the logistic alone and 0.247 for the base rate — and the blend beats the bins on 20 of 21 split-halves. **The range** comes from the ensemble's own leave-one-out residuals (σ = 0.912): P25–P75 = implied ÷×4.11, P10–P90 = implied ÷×31.58.

**Farm verdict, scheme (a).** Judged at a model-sized stake (0.1% of TVL, $500–$25,000), with a 5% drop share, 4 transactions of gas ($3 on Ethereum, $0.50 elsewhere) and a 4.5% T-bill benchmark. FARM pays even at P25, THIN pays at the point estimate or at P75, SKIP pays not even at P75. “Pays” means net ≥ the T-bill and net ≥ $5. Result on this snapshot: **4 FARM / 168 THIN / 26 SKIP** — the FARM rows are fstswap, katana-dex, metalx-swap and syncswap.

One honest disclosure, printed on the dashboard too: 109 of the 168 THIN rows only pay at P75, not at the point estimate. They stay THIN because “pays in the optimistic case” is what thin means — but under a literal point-estimate reading the board would read 4 / 59 / 135. That is a judgment call, stated, not hidden.

## Held-out tests (median miss factor vs the flat 0.25 multiple)

| Test | Ensemble | Flat 0.25 |
|---|---:|---:|
| Leave-one-out, 128 tokens | ×3.56 | ×4.91 |
| Size split: fit small, test big | ×3.34 | ×4.84 |
| Size split: fit big, test small | ×3.62 | ×5.62 |
| Random halves ×10 (median) | ×3.68 | ×5.05 |
| Walk-forward (fit 47 oldest, test 48 newest) | ×2.91 | ×4.14 |

The ensemble wins 5 of 5 tests against flat. Against patient-4 the trade is deliberate: leave-one-out is 1% worse (×3.53 → ×3.56), the price of weighting the median more, and the payoff is the low→high split (×3.53 → ×3.34) and walk-forward (×2.93 → ×2.91); high→low and the random halves are unchanged. The odds are better calibrated (Brier 0.208 → 0.201). The top 20 keep their order except ranks 3/4 swapping (Veda, Gauntlet); Sentora still leads, at $53.9M implied (odds 0.71, down from 0.79 — the logistic reads its steady growth as less likely to already record a token). Every rank carries its P10–P90 range from 200 bootstrap refits of the curve.

## What patient-5 tried and rejected

Thirty-one model variants were tested against the same five held-out tests, and all but the two changes above were rejected: a third and fourth robust estimator in the ensemble, quantile ensembles, ridge on TVL alone and on TVL+growth+age+chain, shrunk category dummies, recency-weighted fits (they win walk-forward but destroy the low→high split — ×34 on the small half), two-stage residual models, finer odds bins (chain, category, growth as a third dimension), k-nearest-neighbour odds, and a logistic on its own. The size curve is at the data's limit (n = 128, R² = 0.167); the two changes that survive are the ones that win on more tests than they lose, on more than one split.

## Run it

Node 22+, standard library only, no network, no install:

```
node main.ts /input/snapshot.json /output
```

It writes `/output/board.json` (198 rows), `/output/dashboard/` (the page plus `data.js`), `/output/screenshots/` (copied from `repo/screenshots/`) and `/output/dossier.json`. Run it twice: both runs write identical bytes. Before writing anything it runs a self-check gate — 198 rows, watchlist 40/40, implied values strictly decreasing, farm plans 3–12 steps of 20–600 characters, no URL in the dashboard source, rank ranges for all rows — and fails loudly instead of writing a bad board.

## Layout

- `main.ts` — entrypoint: fit, validate, score, bootstrap, self-check, write outputs.
- `lib/model.ts` — the model: eligibility rule, ensemble fit, odds (bins + logistic blend), scoring, farm economics and plans, validation, bootstrap.
- `vendor/makefun-board.ts` — the kit's dossier library, copied as-is.
- `dashboard/` — `index.html`, `app.css`, `app.js` (source under 64 KiB); `data.js` is generated by `main.ts`.
- `screenshots/` — three real browser renders of the dashboard (board, detail drawer, filtered view), 1440×900.

## License

MIT — see [LICENSE](LICENSE).
