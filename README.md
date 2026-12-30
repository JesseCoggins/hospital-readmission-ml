# Hospital readmission and patient segmentation

**What can hospital records reveal about readmission and patient groups?** I trained a Random Forest on 7,000 of the 10,000 hospital records and separately used K-Means and PCA to explore patient segments. The classifier achieved **97.9% held-out accuracy** and **0.999 ROC-AUC**. Its inputs include completed length of stay, so the result applies to discharge-time risk analysis.

![Readmission ROC curves with and without completed length of stay alongside the full-model confusion matrix](assets/readmission-model-evaluation.png)

*The full model includes completed length of stay. Removing that feature lowers held-out ROC-AUC from 0.999 to 0.492.*

[Inspect the classification notebook](notebooks/readmission_classification.ipynb) · [Open the clinical clustering notebook](notebooks/readmission_clustering_pca.ipynb)

## Results

| Held-out test metric | Random Forest |
|---|---:|
| Accuracy | 97.9% |
| Precision for readmissions | 96.3% |
| Recall for readmissions | 98.0% |
| F1 | 0.971 |
| ROC-AUC | 0.999 |

The classifier used 7,000 training, 1,500 validation and 1,500 test records. Five-fold cross-validation searched 216 parameter combinations. The saved search selected 800 trees, unrestricted depth, `max_features='log2'`, a minimum split size of 2 and a minimum leaf size of 1, with mean CV ROC-AUC **0.99817**. The [notebook](notebooks/readmission_classification.ipynb) includes the saved search summary and the held-out evaluation.

## What the clustering adds

A separate analysis groups patients by similarities in stay, charges and health history. I standardized seven continuous measures, encoded seven yes/no indicators, inspected the elbow plot, and fit a three-group K-Means model. PCA displays the groups in two dimensions.

- One group averaged **9 days** in hospital and **$3,212** in charges per day. Another averaged **60 days** and **$7,401** per day.
- The oldest group averaged **74 years**, and 95% reported high blood pressure.

I left readmission out of the clustering. These averages describe differences in the hospital population and can guide questions about service use. Assigning readmission risk to a group would require a separate outcome analysis.

## Additional validation: feature timing

Completed length of stay (`Initial_days`) is available at discharge. A sensitivity check repeats the selected-model evaluation without that feature.

| Held-out test result | With length of stay | Without length of stay |
|---|---:|---:|
| ROC-AUC | 0.999 | 0.492 |
| Accuracy | 97.9% | 63.1% |
| Recall for readmissions | 98.0% | 1.8% |

The near-chance ROC-AUC without length of stay limits the interpretation of the full model. A team deciding whom to contact at admission would need a model validated on information available then. I measured how well the model classified readmissions. I did not test whether follow-up reduced readmissions.

## Run it yourself

Install the [requirements](requirements.txt) and use `notebooks/` as the working directory. Both notebooks include saved results, plots and aggregate cluster profiles. The classification notebook retains the original model-selection summary; rerunning that cell repeats the full search. Saved outputs focus on model results and summaries; row previews and long unique-value listings are omitted to keep the notebooks readable. [Classification report figures](assets/classification-report-figures/) · [Clustering report figures](assets/clustering-report-figures/)

## Data and environment

Data: WGU hospital dataset; [source notes](data/README.md).  
Install: `python -m pip install -r requirements.txt`; [environment details](requirements-verified.txt).

*WGU M.S. in Data Analytics coursework, D603 Machine Learning.*
