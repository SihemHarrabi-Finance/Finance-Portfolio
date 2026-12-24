# Canadian National Railway (CNR): capital structure and dividend policy

How much debt should CN carry, and is it paying out too much? Research project done for the course FIN8620 of the Master's in Applied Finance at ESG UQAM, winter 2026.
Author: Sihem Harrabi (project done in a team of two). The files are in French.

## Files

| File | Content |
|---|---|
| [Report](CNR_Rapport.pdf) | Full analysis: company, capital structure, dividend policy |
| [Presentation](CNR_Presentation.pdf) | Slides |
| [Excel model](CNR_Modele.xlsx) | WACC at 10 debt levels, sensitivity tables, regressions, buyback projection, payout analysis (download to open) |

## Results (2025 data)

| Question | Method | CN today | Model |
|---|---|---|---|
| Optimal debt ratio, market value | WACC simulation from 0% to 90% debt | 19.8% | 50% |
| Optimal debt ratio, book value | OLS regression, 49 TSX 60 firms, 726 observations | 48.9% | 44.1% |
| Payout ratio | OLS regression, 694 observations | 46.8% | 50.3% |
| Dividend yield | OLS regression, 694 observations | 2.62% | 2.43% |

- Moving to 50% debt would lower the WACC from 6.12% to 5.82%, but it means debt of 5.9x EBITDA against CN's own 2.5x target. We treat it as a theoretical limit, not a goal.
- In 2025, dividends and buybacks equalled 101% of free cash flow to equity, and 128% without new borrowing.
- The gap between ROIC and WACC fell from 12.7 points in 2021 to 6.6 points in 2025.

**Recommendation:** slow the buybacks, keep the dividend growing at about 3% a year, and keep borrowing room for growth.

## Limits

The WACC model ignores indirect bankruptcy costs, so it overstates debt capacity. With standard errors grouped by firm, profitability is no longer significant in the leverage regression.

## Data

CN annual results, Compustat (WRDS), NetAdvantage, FP Advisor. Full data exports are not included for licensing reasons. The WACC model is adapted from Aswath Damodaran's capital structure spreadsheet.
Academic work, not investment advice.
