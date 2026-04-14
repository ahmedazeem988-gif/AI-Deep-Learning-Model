# Deep Learning Salary Regression

This project contains a beginner-friendly notebook that trains a small neural network to predict salary from years of experience.

## Project Structure

- `notebook2.ipynb`: Main end-to-end training and evaluation notebook
- `Datasets/salary_dataset.csv`: Input dataset
- `pyproject.toml`: Python dependencies managed with `uv`

## Requirements

- Python 3.11+
- `uv` package manager

## Setup

```powershell
uv sync
```

If you need Jupyter support in your environment:

```powershell
uv add ipykernel
```

## Run The Notebook

1. Open `notebook2.ipynb` in VS Code.
2. Select the project virtual environment kernel (`.venv`).
3. Run all cells from top to bottom.

## Notebook Workflow

The notebook follows this sequence:

1. Import libraries
2. Load and inspect dataset
3. Split into training and test sets
4. Scale feature and target values
5. Build and train a Keras regression model with early stopping
6. Evaluate model quality with:
	- `R2` score
	- `MAE` (mean absolute error)
7. Run a sample prediction (for 5 years of experience)

## Notes

- The model output layer has `Dense(1)` to match a single target value (salary).
- Evaluation is done on inverse-transformed (original salary scale) values for readability.
- Data path uses `Datasets/salary_dataset.csv`.

## Troubleshooting

- If the kernel cannot import packages, run:

```powershell
uv sync
```

- If cells were run out of order, use **Run All** to rebuild consistent state.
