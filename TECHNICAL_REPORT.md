# Delayed advertising labels and executable agent decisions

Technical report · AURORA-Ads

AURORA-Ads v1 evaluates two separate problems. The prediction study asks how well a frozen score anticipates an observed outcome. The agent study asks whether a proposed action can complete an executable workflow. Neither endpoint measures incremental advertising revenue.

## Outcome availability

The R3 final population contains 286,467 rows. Of these, 286,381 have known labels and 86 remain unknown. Preserve unknowns in the population ledger. Treating every pending event as a negative would change both prevalence and the training target.

For a binary label $y$ and probability $p$, the loss is $-y\log p-(1-y)\log(1-p)$. The table uses the published aggregate scores. The final column subtracts the mature logistic reference before rounding.

| Frozen model | Log loss | Excess over D1 |
| --- | ---: | ---: |
| D1 | 0.251955 | 0 |
| D2 | 0.252963 | 0.001008 |
| D4 | 0.254828 | 0.002873 |

D1 has the lowest observed loss. Its mean forecast of 9.031% still exceeds the observed 7.973% by about 1.06 percentage points. The post hoc calibration slope was 0.948. Ranking performance (AUROC 0.738) does not resolve that level error. Refitting a correction on this split would consume its value as a final comparison.

## Agent outcomes

The 192 admitted development observations cover prompting, supervised fine-tuning, DPO and IPO. All four family-macro success means were zero. The tie-break selected DPO. In the supplemental held-out data, 43 prompt-only and 44 DPO observations yielded 43 matches. The unmatched observation contributes no paired contrast. The planned confirmation remained incomplete, and the evidence cannot establish a DPO advantage in success or safety.

## Audit procedure

Check the label ledger and recalculate the loss differences from the result CSV. Run `python -m pytest -q` for the source tests. Reproducing the original fits requires inputs and execution artifacts outside the public package. The post hoc diagnostics describe this release and cannot be treated as a second independent trial.

## Source record

- [Project documentation at 53f8d9dbb](https://github.com/ReviveCoding/AURORA-Ads/blob/53f8d9dbb2f553e68cc6661220718c3f66e225b5/README.md)
- [docs/results/v1/RESULTS.csv](https://github.com/ReviveCoding/AURORA-Ads/blob/53f8d9dbb2f553e68cc6661220718c3f66e225b5/docs/results/v1/RESULTS.csv)
- [docs/results/v1/CLAIMS.md](https://github.com/ReviveCoding/AURORA-Ads/blob/53f8d9dbb2f553e68cc6661220718c3f66e225b5/docs/results/v1/CLAIMS.md)
- [docs/results/v1/MODEL_RISK.md](https://github.com/ReviveCoding/AURORA-Ads/blob/53f8d9dbb2f553e68cc6661220718c3f66e225b5/docs/results/v1/MODEL_RISK.md)
