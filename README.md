# DMP Labor Market Lab

Interactive, browser-based simulations of two extensions of the Diamond–Mortensen–Pissarides (DMP) search and matching model in continuous time. Based on Macroeconomic Theory A, Problem Set 5: DMP Extensions — Capital and Endogenous Separation, Tel Aviv University.

## Open the models

- [Main menu](index.html)
- [Part 1 — DMP with capital](dmp-capital.html): optimal capital per worker, wage bargaining, job creation, unemployment, Beveridge curve and labor share. Compare the reference interest rate of 5% with the experiment rate (initially 6%) and the no-capital benchmark.
- [Part 2 — DMP with endogenous separation](dmp-endogenous-separation.html): retention costs, optimal separation, wages and unemployment. Compare the reference retention-cost scale of 0.10 with the experiment (initially 0.20) and the fixed-separation benchmark.

## How to use

Open `index.html` in any modern browser, choose a model and move a slider. Change one parameter at a time to isolate its economic effect. The equilibrium and comparison tables update automatically. Reset restores the initial exercise scenarios. Both wage graphs use common axes; fixed-axis mode avoids automatic contraction of the scale during experiments.

Suggested experiments:

- Capital: increase the global interest rate, vary depreciation or worker bargaining power, and compare movement along the Beveridge curve with a change in the separation rate.
- Endogenous separation: double the retention-cost scale; examine the job creation and wage curves, the separation rate, and the distinction between job-finding and vacancy-filling rates.

## Model assumptions

Both simulations use continuous-time transition rates, free entry of vacancies, Nash wage bargaining and the matching specification `q(theta) = theta^(-1/2)`. Equilibrium is computed numerically by bisection. Individual value functions are not a complete measure of social welfare. These are teaching models, not empirical forecasts or policy recommendations.

## Files and deployment

| File | Purpose |
| --- | --- |
| `index.html` | Public landing page with model selection and project information |
| `dmp-capital.html` | Part 1 simulator |
| `dmp-endogenous-separation.html` | Part 2 simulator |
| `README.md` | GitHub repository documentation |

All pages are self-contained HTML, CSS and JavaScript. No dependencies, server or installation are required. The simulator interface is in Hebrew; standard economic notation is retained.

For GitHub Pages, upload all four files to the publishing folder (normally the root of the `main` branch). In **Settings → Pages**, select **Deploy from a branch**, `main`, and `/(root)` if not already configured. The existing public URL will open the new main menu. File names are case-sensitive.
