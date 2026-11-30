# WNBA 2025 shots: does a shot-quality model need to know who took the shot?

CMAT 651-02, Clark Atlanta University. Capstone by Ty'Kuan Smith.

## Question

A shot-quality model predicts whether a shot goes in. If a model already knows the shot (distance, shot type, time left), do the shooter's **height and position** improve its predictions for players it has never seen?

- Outcome: `made_flag` (1 = made, 0 = missed). Overall make rate 0.4392 (16,926 of 38,535 shots).
- The questions rest on **160 players** (179 players, 19 with no listed height or position), not 38,535 shots. Cross-validation and resampling are by `player_id`.
- The proposal's side question on off-the-dribble shots was not pursued (see `DATA_CARD.md`, Decisions).

See `DATA_CARD.md` for the data, what is missing, and the decisions made.

## Data

- Every shot of the 2025 WNBA regular season: 38,535 shots, 286 games, 13 teams, 179 players. Pulled from stats.nba.com with `nba_api` (`shotdata.py`).
- Player bios (height, weight, position) from the `nba_api` team-roster endpoint, pulled October 31, 2026 and joined by `player_id` (`buildBiosWithShots.ipynb`). Weight is missing for 17% of shots, so height is used.
- The data come from NBA.com and are used for coursework under NBA.com's Terms of Use. **The raw and clean data files are not in this repository:** A 10,000-row sample (`wnba_sample_10k.csv`, seed 651) is included.

## Files

| File | What it is |
|---|---|
| `shotdata.py` | Pulls the raw shots (`wnba_shots_2025.csv`) |
| `freeze_notebook.ipynb`, `freeze_receipt.json` | Cleans the raw file to `wnba_clean.csv` and records a receipt. The clean file is frozen and not changed. |
| `buildBiosWithShots.ipynb` | Pulls the bios (`player_bios.csv`) and joins them to the shots (`shots_with_bios.csv`) |
| `DATA_CARD.md` | Where the data came from, how it was collected, who is missing |
| `requirements.txt` | Python packages needed to rerun |
| `notebooks/` | Capstone notebooks, listed below |
| `topics/` | Presentation Data notebooks (CLT, judging estimators, logistic regression, multivariate normal). [Check which data file each one reads.] |
| `labs/` | Lab notebooks |
| `archive/` | Earlier work on the first question (moving versus set shots) |

## Capstone notebooks

Run top to bottom, in this order. Each one ends with an AI Note. Parts 2 to 4 use all 38,535 shots. Parts 5 and 6 use the 38,203 shots (160 players) that have a height and a position. All of them read `../shots_with_bios.csv`, which exists after step 4 of "How to reproduce".

| Part | Notebook | What it does | Main result |
|---|---|---|---|
| 2. Exploration | `notebooks/exploration.ipynb` | Outcome plot, Bernoulli check, correlation matrix, PCA | Variance 0.2463 equals p(1-p), so it is Bernoulli. One pair above 0.8 (distance and `loc_y`, 0.8005). PCA needs 7 of 9 components for 90%. |
| 3. One number | `notebooks/oneNumber.ipynb` | Make rate with SE, CLT and bootstrap intervals, MLE by hand with Fisher SE, Hoeffding | 0.4392. Player SE 0.0056 against naive 0.0025. Player bootstrap interval 0.4283 to 0.4501. |
| 4. Bayesian | `notebooks/bayesian.ipynb` | Flat and informed Beta priors, posterior, credible interval, MAP versus MLE | Credible intervals about 0.428 to 0.450 under both priors. MAP equals MLE. |
| 5. One test | `notebooks/oneTest.ipynb` | Centers versus guards: permutation test, effect size with interval, power, Benjamini-Hochberg | Gap 7.4 percentage points (4.4 to 9.9), p about 0.0001. |
| 6. A model | `notebooks/myModel.ipynb` | Shot-only versus full logistic model, VIF, cross-validation by player, calibration, odds ratio | Height and position add no measurable gain for unseen players. Odds ratio per inch 1.011 (0.996 to 1.030). |

The informed prior in Part 4 is the 2024 WNBA league field-goal rate (1,196 of 2,730 per team, Basketball-Reference), with a strength of 200 shots. It uses 2024, not 2025, because the 2025 rate is these same shots.

Part 1 (question and data) is in `DATA_CARD.md` and `buildBiosWithShots.ipynb`, Part 7 (what I can and cannot claim) is the next section, and Part 8 (reproducible) is this README plus `freeze_receipt.json` and `requirements.txt`.

## What I can and cannot claim

**I can claim:** For players the model has never seen, adding height and position to a model that already knows shot distance, 3-point shot and time left does not lower log loss (gain about -0.0002, 95% interval about -0.0004 to +0.0001, counting players). So a shot-only model is enough for this decision. I can also claim that centers make a larger share of their shots than guards (7.4 percentage points), and that the standard error of the make rate must count players, not shots (0.0056, not 0.0025).

**I cannot claim**
- **Cause:** Nothing here shows that being taller or playing a position makes a shot go in. Centers take closer shots (about 9 feet against 15), and I do not see how closely a shot was guarded.
- **Anything about one player:** Results by position group describe groups. Some players have very few shots.
- **That height and position never matter:** I tested only these two columns, on one season, with 160 players, so a small effect would be hard to see. Centers versus forwards could not be separated: 20 centers cannot detect a 2-percentage-point gap.
- **That the model's probabilities are exact:** The shot-only model is not well calibrated shot by shot (shots it rates about 0.6 go in about 0.68 of the time), because it has only three shot columns.

**Who is missing:** WNBA players only, 2025 regular season only, shots only (drives that ended in a pass, turnover or foul are not recorded), no defender or shot-clock data. 19 players (332 shots) have no height or position and are left out of Parts 5 and 6. Weight is missing for 6,566 shots, so I did not use it.

## How to reproduce

1. Create the environment and install `requirements.txt`.
2. Run `shotdata.py` to pull the shots.
3. Run `freeze_notebook.ipynb` to write `wnba_clean.csv`.
4. Run `buildBiosWithShots.ipynb` to pull the bios and write `shots_with_bios.csv`.
5. Run the notebooks in `notebooks/` and `topics/` with Restart & Run All.

Seed 651 everywhere.

## AI disclosure

- **Gemini:** Helped with my code and with sorting movement shots from the `action_type` text, in my earlier work in `archive/`. I chose the rule: labels with Driving, Pullup/Pull-Up or Step Back are "off-the-dribble (by label)"; everything else is "not labeled as off-the-dribble".
- **Claude (Anthropic):** Helped write the bios script, the data card, and the capstone notebooks in `notebooks/`. I ran every notebook on my own laptop and I can explain every line.
- The question, the decision it helps with, and the claims I make are my own.