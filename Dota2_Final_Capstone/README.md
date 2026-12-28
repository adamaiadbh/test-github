# Dota 2 Win Predictor

**[Open the live web app](https://dota2-win-predictor-270d.jokeyzebu8.chatgpt.site/)**

How early can we predict which team will win a Dota 2 match? I tested four models using the heroes each team picked and each player’s gold, experience points (XP) and last hits.

**Minute 20 was the first checkpoint to reach my 75% macro precision target.** Logistic Regression predicted the winner correctly in 7,624 of 9,914 test matches. It achieved **76.85% macro precision** and **76.90% accuracy**.

## Project files

| File | What it contains |
| --- | --- |
| [Technical report](Dota2_Final_Capstone_Technical_Report.ipynb) | Jupyter Notebook with the data checks, training code, plots and results |
| [PowerPoint presentation](Dota2_Final_Capstone_Presentation.pptx) | Project findings, model comparisons and a demonstration on slide 23 |
| [Example match](Dota2_Gameplay_Example.csv) | Player statistics for the demonstration |
| [Blank template](gameplay_template.csv) | A CSV to fill in with your own match statistics |
| [match.csv](match.csv) | Match start times, durations and winners |
| [players.csv](players.csv) | Each player’s slot and hero selection, used to reconstruct both teams |
| [player_time.csv](player_time.csv) | Each player’s gold, XP and last hits at each minute of the match |

## Reproduce the example on slide 23

1. Save the [example CSV](Dota2_Gameplay_Example.csv) to your computer. On GitHub, open the file and select **Download raw file**.
2. Open the [predictor](https://dota2-win-predictor-270d.jokeyzebu8.chatgpt.site/) and choose **minute 20**.
3. Select these heroes in slot order. The CSV contains the player statistics. You enter the hero picks separately.

| Slot | Radiant | Dire |
| ---: | --- | --- |
| 1 | Anti-Mage | Axe |
| 2 | Bane | Drow Ranger |
| 3 | Bloodseeker | Earthshaker |
| 4 | Crystal Maiden | Mirana |
| 5 | Juggernaut | Morphling |

4. Select **Import CSV** and choose the example file.
5. Select **Predict match outcome**. The model gives **Dire a 74% chance of winning** and Radiant a 26% chance. These probabilities describe this one match.

For your own match, fill in the 30 values on the selected minute’s row in the [blank template](gameplay_template.csv). Keep the column headings and player order. Enter a zero where the actual value is zero.

## Test results

| Minute | Selected model | Test matches | Macro precision | Accuracy |
| ---: | --- | ---: | ---: | ---: |
| 5 | Linear SVM | 9,991 | 65.90% | 65.93% |
| 10 | Logistic Regression | 9,986 | 69.41% | 69.50% |
| 15 | Logistic Regression | 9,972 | 73.79% | 73.86% |
| **20** | **Logistic Regression** | **9,914** | **76.85%** | **76.90%** |
| 25 | Linear SVM | 9,619 | 79.82% | 79.85% |

Macro precision gives equal weight to how often Radiant predictions and Dire predictions are correct. Accuracy measures the share of all matches the model got right. Later checkpoints include fewer matches because some games have already ended.

## How I trained the models

I started with 50,000 historical matches and kept 49,965 after checking the match records and team lineups. Each model uses 140 features. The 110 hero columns record who picked each hero (+1 for Radiant, −1 for Dire and 0 for unpicked heroes). The other 30 features summarize both teams’ gold, XP and last hits at the chosen minute. At minute 20, the relative XP lead mattered most to Logistic Regression.

I reserved roughly the most recent 20% of matches for testing. On the earlier matches, I used three-fold cross-validation to compare Logistic Regression, Linear SVM, Random Forest and an artificial neural network. The data come from 2015, so performance may change on newer game patches.

## Run the notebook

The three training files are in the same folder as the notebook. Leave `DATA_DIR = Path(".")` in section 4.1 if you run the notebook from this folder. The example CSV and blank template are for the web app.

The training data come from [Dota 2 Matches by Devin Anzelmo on Kaggle](https://www.kaggle.com/datasets/devinanzelmo/dota-2-matches). If a file is missing or incomplete, download a fresh copy from Kaggle. Before cleaning, the notebook reads 50,000 rows from `match.csv`, 500,000 from `players.csv` and 2,209,778 from `player_time.csv`.

From the project folder, run the following commands in a Python environment.

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn joblib shap
python -m jupyter lab Dota2_Final_Capstone_Technical_Report.ipynb
```

Run the cells in order. The saved notebook also includes the results and figures for readers who want to review the analysis without retraining.

**Adam Ameer Isa Ali**  
General Assembly × Tamkeen, Data Science Bootcamp DSB-4
