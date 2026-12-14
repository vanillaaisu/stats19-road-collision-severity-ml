# Analysis and Classification of Road Collision Severity in Great Britain

This project analyses road collision severity in Great Britain using the Department for Transport (DfT) STATS19 2025 Collision Dataset. It uses statistical analysis and supervised machine learning to investigate collision patterns and classify collision severity, with particular attention to Fatal collisions.

## Project Overview

- **Dataset:** DfT STATS19 2025 Collision Dataset
- **Records:** 101,525
- **Attributes:** 44
- **Target variable:** `collision_severity` (Fatal, Serious, Slight)
- **Machine learning models:** Logistic Regression and Decision Tree
- **Dataset source:** [DfT Road Safety Open Data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)
- **Dataset licence:** Open Government Licence v3.0. See `DATASET-LICENSE.md`.

## Research Questions

1. How does collision severity vary across different road types?
2. How does collision severity differ between daylight and darkness?
3. To what extent do class weighting and hyperparameter tuning improve the identification of Fatal collisions?

## Repository Structure

```text
.
├── README.md
├── DATASET-LICENSE.md
├── requirements.txt
├── notebooks/
│   └── MukulSharma_23133534_AIML.ipynb
└── data/
    └── dft-road-casualty-statistics-collision-2025.csv
```

## Methodology

- Explored the dataset, checked missing values, duplicates and special codes.
- Selected 11 predictor features, including road, lighting, weather and time-related information.
- Used an 80:20 stratified train-test split, with 81,220 training records and 20,305 test records.
- Applied preprocessing pipelines using imputation, scaling and one-hot encoding.
- Compared a majority-class baseline with Logistic Regression and Decision Tree models.
- Tested balanced class weights and hyperparameter tuning using five-fold stratified cross-validation.
- Evaluated models using accuracy, macro F1, balanced accuracy, Fatal precision, Fatal recall and Fatal F2.
- Used permutation feature importance and 2,000 bootstrap resamples to support model interpretation and comparison.

## Running the Notebook

### Google Colab

1. Open `notebooks/MukulSharma_23133534_AIML.ipynb` in Google Colab using **File → Open notebook → GitHub**.
2. Ensure the 2025 collision CSV is available in the Colab runtime. The notebook provides a file-upload option if the dataset cannot be found.
3. Select **Runtime → Run all** and execute the notebook from beginning to end.

### Running Locally

Python 3.11 or later is recommended.

Clone the repository:

```bash
git https://github.com/vanillaaisu/stats19-road-collision-severity-ml.git
cd stats19-road-collision-severity-ml
```

Create a virtual environment and install the requirements:

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
source .venv/bin/activate
```

Install dependencies and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/MukulSharma_23133534_AIML.ipynb`. Ensure the dataset in the `data/` folder is accessible using the path configured in the notebook.

For reproducibility, randomised operations use `RANDOM_STATE = 42`.

## Results Summary

### Collision Severity Distribution

| Severity | Records | Percentage |
|---|---:|---:|
| Fatal | 1,453 | 1.43% |
| Serious | 25,191 | 24.81% |
| Slight | 74,881 | 73.76% |

### Final Independent Test Results

| Model | Accuracy | Macro F1 | Fatal Precision | Fatal Recall | Fatal F2 |
|---|---:|---:|---:|---:|---:|
| Majority baseline | 73.76% | 0.2830 | 0.00% | 0.00% | 0.0000 |
| Logistic Regression | 47.42% | 0.3259 | 3.15% | 56.70% | 0.1290 |
| Decision Tree | 45.89% | 0.3109 | 2.88% | 61.51% | 0.1214 |
| Threshold-adjusted Logistic Regression | 51.15% | 0.3486 | 3.78% | 43.30% | 0.1402 |

Class weighting improved Fatal detection compared with the unweighted Logistic Regression baseline, which identified no Fatal collisions. Threshold adjustment produced the highest macro F1 and Fatal precision, while reducing Fatal recall. Fatal precision remained low across the trained models.

## Limitations

- The dataset contains police-reported personal injury collisions, not every road incident.
- Traffic exposure measures, such as journeys and distance travelled, are unavailable.
- The analysis uses one year of data and a selected set of collision-level features.
- Fatal collisions are rare, resulting in low Fatal precision.
- The models classify recorded collisions; they do not predict whether a future collision will occur.
- Further testing using different years or regions would help assess generalisability.

## Data Attribution

The DfT dataset is provided under the Open Government Licence v3.0.

Required attribution:

> Contains public sector information licensed under the Open Government Licence v3.0.

See [DfT Road Safety Open Data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data) and `DATASET-LICENSE.md` for licence information.