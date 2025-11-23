# CS5228 Project (Group 60)

This repository contains a set of Jupyter notebooks originally developed as Kaggle Notebooks for the CS5228 project. The code and data workflow have been adapted to run in a local environment.

## Project Structure

- `cs5228-1-preprocessing-eda.ipynb`
- `cs5228-2-baseline.ipynb`
- `cs5228-3-random-forest.ipynb`
- `cs5228-4-xgboost.ipynb`
- `cs5228-5-xgboost-improved.ipynb`
- `cs5228-6-stacking.ipynb`
- `data/` (contains all input and output data files)

## Data Folder

## Folder Structure

The repository is organized as follows:

- **Notebooks**:
  - `cs5228-1-preprocessing-eda.ipynb`
  - `cs5228-2-baseline.ipynb`
  - `cs5228-3-random-forest.ipynb`
  - `cs5228-4-xgboost.ipynb`
  - `cs5228-5-xgboost-improved.ipynb`
  - `cs5228-6-stacking.ipynb`
- **Data Folder**:
  - **Input Data**:
    - `example-submission.csv`, `test.csv`, `train.csv`
  - **Enriched Data**:
    - `test_full.csv`, `test_improved.csv`, `train_full.csv`, `train_improved.csv`
  - **Auxiliary Data**:
    - Located in `auxiliary-data/` (e.g., `sg-gov-hawkers.csv`, `sg-mrt-stations.csv`)
  - **Outputs**:
    - Located in `output/` (e.g., plots and submission files)
- **Dependencies**:
  - `requirements.txt` — Python dependencies for running all notebooks.

Ensure all required datasets are placed in the appropriate locations within the `data/` directory before running the notebooks.

## Running the Notebooks

1. **Install dependencies**
   - Recommended: Use a virtual environment (e.g., `venv` or `conda`).
   - Install required packages:
     ```bash
     pip install -r requirements.txt
     ```
   - If `requirements.txt` is not present, install the following manually:
     ```bash
     pip install numpy pandas scikit-learn matplotlib seaborn category_encoders xgboost shap lightgbm
     ```

2. **Run notebooks in order**
   - The notebooks are designed to be run sequentially:
     1. `cs5228-1-preprocessing-eda.ipynb` (generates processed data in `data/`)
     2. `cs5228-2-baseline.ipynb`
     3. `cs5228-3-random-forest.ipynb`
     4. `cs5228-4-xgboost.ipynb`
     5. `cs5228-5-xgboost-improved.ipynb`
     6. `cs5228-6-stacking.ipynb`
   - Some notebooks may generate intermediate files in the `data/` folder that are used by subsequent notebooks.

3. **How to run**
   - Open each notebook in Jupyter or VS Code and run all cells in order.
   - Ensure the `data/` folder is present and populated as described above.

## Notes
- This project was originally developed for Kaggle and has been adapted for local execution. All file paths and outputs have been mapped to the `data/` directory.
- If you encounter missing package errors, install the required package using `pip install <package>`.
- For any issues, check that all data files are in the correct location and that you are running the notebooks in the correct order.
