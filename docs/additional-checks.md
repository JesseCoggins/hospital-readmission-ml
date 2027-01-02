# Additional checks

[Project overview](../README.md)

## Continuous-only comparison

The final section of the [clustering notebook](../notebooks/readmission_clustering_pca.ipynb) repeats the grouping with the five continuous measurements. On a fixed 2,000-record sample, two clusters had the highest silhouette score among two through six (0.350 versus 0.320 for three). Keeping three for comparison produces groups of 1,107, 4,648 and 4,245 records. That check uses different inputs, so the group numbers do not identify the same patients as in the original profiles.
