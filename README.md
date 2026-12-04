# Netflix Catalog Analysis & Simulated Rating Prediction

An academic Python and Amazon SageMaker notebook exploring the Netflix title catalog and prototyping rating prediction. The [notebook](netflix-analysis.ipynb) covers missing values, title metadata, feature encoding, XGBoost training, and exploratory questions about catalog additions, genres, and listed durations.

## Data and interpretation

The input is a Netflix title catalog named `netflix_titles.csv`. Place your own copy beside the notebook before running it. Catalog ratings are content classifications. The notebook creates **simulated user ratings** for regression and classification, so those models cannot establish real viewer preferences. Dates and durations describe catalog entries. Individual viewing histories and watch time are outside the dataset.

## Running the notebook

The original workflow targets a SageMaker notebook environment with an execution role and Python packages including SageMaker SDK, boto3, pandas, NumPy, scikit-learn, joblib, matplotlib, and seaborn. Review each cell before running it. Training and endpoint cells can create billable AWS resources. This portfolio copy has cleared saved outputs and has not been rerun on AWS.

## Report and figures

- [Project report and original notebook figures](docs/project-report.md)
- [Netflix Movies and TV Shows catalog on Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
