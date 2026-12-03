# Netflix project report

The coursework notebook builds a content-catalog workflow and demonstrates SageMaker training and inference with simulated labels.

| Phase | Implementation |
| --- | --- |
| Preparation | Read the title catalog, inspect missing values, impute selected fields, and encode categorical features. |
| Training | Export sparse LIBSVM features and demonstrate XGBoost regression for a one-to-five score and classification for a simulated like. |
| Inference | Serialize model inputs for a SageMaker endpoint and inspect predictions and logs. |
| Visualization | Examine genre indicators and compare classification outputs with simulated labels. |

## Original notebook visuals

![Genre indicators for selected catalog rows](figures/genre-encoding.png)

The original figure labels the example rows as users. They are sampled catalog rows.

![Classification predictions compared with simulated labels](figures/classification.png)

The saved classification chart comes from the historical coursework run. The notebook was not rerun for this publication. The regression scatter plot is excluded because the original code can substitute actual labels when predictions have a different length.

## Interpretation

The catalog has content ratings, title details, and listed durations. Simulated ratings and viewing-related fields are useful for demonstrating a pipeline. A real viewing-trend analysis would require viewing logs, and model validity would require independently collected ratings and an appropriate holdout.
