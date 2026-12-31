# Hospital readmission and patient segmentation

**How much does completed length of stay explain the readmission result?** I trained a Random Forest on 7,000 of 10,000 hospital records. It classified **97.9%** of the 1,500 test records correctly. Its ROC-AUC fell from **0.999 to 0.492** when I removed completed length of stay.

![Two ROC curves show the effect of excluding stay length. The full model caught 539 readmissions, missed 11 and flagged 21 other records.](assets/readmission-model-evaluation.png)

[Inspect the classification notebook](notebooks/readmission_classification.ipynb) · [Explore patient groups](notebooks/readmission_clustering_pca.ipynb) · [Read the data definitions](data/README.md)

## Results

The course dictionary defines `ReAdmis` as readmission within a month of release. Both models used the same 7,000 training, 1,500 validation and 1,500 test records. The full model identified 539 of 550 positive labels on the test set.

| Test metric | Full forest | Without completed stay |
|---|---:|---:|
| Accuracy | 97.9% | 63.1% |
| Precision for readmissions | 96.3% | 43.5% |
| Recall for readmissions | 98.0% | 1.8% |
| F1 for readmissions | 0.971 | 0.035 |
| ROC-AUC | 0.999 | 0.492 |

I compared 216 settings with five-fold cross-validation on the training data. The selected model used 800 trees, unrestricted depth, `max_features='log2'`, a minimum split size of 2 and a minimum leaf size of 1. Its mean cross-validation ROC-AUC was 0.99817. The sensitivity check kept these settings.

## Additional validation (feature timing)

The evaluation uses completed stays, so it represents a retrospective discharge scenario. Ranking the same test records by `Initial_days` alone gives ROC-AUC 0.99881. The full forest scores 0.99878. Both round to 0.999. The high headline score says little about the additional value of the other inputs.

The check without stay length still includes physician visits and the primary service during hospitalization. Decisions at admission would need a separate evaluation using information available then. Neither analysis tested whether follow-up reduced readmissions.

## What the clustering adds

I standardized seven numeric features, including a physician visit count, and encoded seven yes/no indicators. I used the elbow plot to choose three groups, fitted K-Means on all 14 inputs, and used PCA to display the groups in two dimensions.

- One group averaged **9 days** in hospital and **$3,212** in charges per day. Another averaged **60 days** and **$7,401** per day.
- The oldest group averaged **74 years**. High blood pressure was recorded for **95%** of that group.

The clustering excluded readmission. This version preserves the revised analysis, which uses a count and binary flags alongside continuous measurements. The original prompt requested continuous inputs. These profiles describe the course records. Assessing future risk would require a separate outcome analysis.

### Continuous-only comparison

The final notebook section repeats the grouping with the five continuous measurements. On a fixed 2,000-record sample, two clusters had the highest silhouette score among two through six (0.350 versus 0.320 for three). Keeping three for comparison produces groups of 1,107, 4,648 and 4,245 records. That check uses different inputs, so the group numbers do not identify the same patients as in the original profiles.

## Run it yourself

1. From the repository root, install the [requirements](requirements.txt) in a Jupyter kernel environment with `python -m pip install -r requirements.txt`. See the [tested versions](requirements-verified.txt).
2. Run either notebook from the repository root or `notebooks/`. The classifier evaluates the recorded settings by default. The saved numbers are rounded and can vary slightly across platforms.
3. To repeat the full search, set `RUN_FULL_SEARCH = True` in the classification notebook’s loading cell. This adds 1,080 fold fits and a refit. The test comparison still uses the recorded configuration.

The classification notebook displays plots without overwriting the published chart. Optional `SAVE_CHART` and `EXPORT_CSV` switches write to the ignored `outputs/` folder. Keep row-level exports local.

*WGU M.S. in Data Analytics coursework, D603 Machine Learning.*
