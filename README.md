# Power Plant Energy Output Prediction

Machine-learning notebooks that predict the net electrical output of a combined-cycle power plant from ambient temperature, exhaust vacuum, ambient pressure, and relative humidity.

## Workflow

Run the notebooks in order:

1. `01_data_cleaning.ipynb` — clean the raw dataset and create `data/cleaned_data.csv`.
2. `02_preprocessing.ipynb` — split and scale the data.
3. `03_model_training.ipynb` — train and save five regression models.
4. `04_evaluation.ipynb` — compare the models and generate evaluation plots.

Install the dependencies with `pip install -r requirements.txt`. The notebooks expect to be run from the project root.

See [REPORT.md](REPORT.md) for the dataset description, methods, and results.
