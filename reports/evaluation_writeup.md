# Evaluation: Telco Churn

## 1. Goal
Decide which customers should get a retention offer to make the most profit.

## 2. Assumptions
- Value saved: $74.86 average churner bill × 30% margin × 6 months ≈ $135
- Cost per offer: 20% of one month's bill ≈ $15
- Save rate: 30% of contacted churners stay (a guess, not measured)
- Break-even threshold: 0.370

## 3. Method
- 80/20 stratified split; models compared on train with 5-fold CV
- Chose `rf` as the one model to carry forward, because it had the highest out-of-fold profit at the 15% and 45% save rates
- Kept `logreg` as the runner-up from a different model type, for the locked test comparison only
- Probabilities were close to the diagonal, so no extra calibration

## 4. Test results
| Strategy | Contacted | Profit |
|---|---|---|
| Contact nobody | 0 | $0 |
| Contact everyone | 1,409 | -$5,977 |
| `logreg` | 472 | $3,565 |
| **`rf`** | **450** | **$3,611** |

- `rf` profit 95% CI: $2,729 to $4,481
- `rf` - `logreg` 95% CI: -$305 to $389, so no reliable winner
- Riskiest 10%: 76.4% churned, 2.88x the average rate

## 5. If the assumptions are wrong
`rf` profit is $124 at a 15% save rate and $9,587 at 45%, adjusting the threshold each time.

## 6. Limitations
- The save rate, margin and extra months are not in the data.
- I revised the assumptions after first seeing test results. The model choice did not change.

## 7. Recommendation
Use `rf` at the 0.370 threshold. `logreg` stays the runner-up from the test comparison; it is not a second deployment choice. Run a small pilot to measure the save rate before a full rollout.