# EV Routing with Neuro-Fuzzy Logic — Exploratory Project

**Short description**  
This repository contains the exploratory project I developed under Amrita Mam on Electric Vehicle (EV) routing using a hybrid neuro-fuzzy / neuro-fuzzy-logic approach (neuro + fuzzy). The materials below include the raw and processed datasets, the exploratory Jupyter notebook, a runnable Python script, and the final report.

---

## Files in this folder
(Exact filenames as uploaded)

- `ElectricCarData.csv`  
  Raw dataset containing the EV/charging and route-related records used in this project.

- `ElectricCarDataProcessed.csv`  
  Cleaned / preprocessed dataset derived from `ElectricCarData.csv` (features engineered, missing values handled, ready for modeling).

- `Exploratory_Project (1).ipynb`  
  Jupyter notebook with exploratory data analysis (EDA), visualizations, feature engineering examples, and model experiments (interactive).

- `Exploratory_Project_Code.py`  
  Python script version of the main pipeline: data loading, preprocessing, model training/evaluation, and generation of final metrics/plots. Useful for reproducing results without running the notebook.

- `Exploratory_Project_Report_Final.pdf`  
  Final written report: problem statement, literature context, methodology (neuro-fuzzy architecture and training), experiments, results, discussion and conclusions.

- `Optimizing_the_Selection_of_Intermediate_Charging_Stations.pdf`  
  Supplementary/related document (optimization formulation and results) used to support the routing/charging-station selection decisions in the project.

---

## Project overview

This project studies routing strategies for electric vehicles that jointly consider route distance, battery levels, charging station placement and waiting/charging time. A neuro-fuzzy / hybrid model was used to capture nonlinearities and human-interpretable fuzzy rules, blending machine learning with fuzzy inference to improve routing/charging decisions.

Primary objectives
- Clean and preprocess EV trip and charging data.
- Explore features that matter for EV routing (range, energy consumption, station availability, etc.).
- Design and evaluate a neuro-fuzzy model for route/charging decisions.
- Propose an optimization approach for selecting intermediate charging stops.

See `Exploratory_Project_Report_Final.pdf` for the full methodology and results.

---

## Quick setup & run

1. Clone or unzip the repository and place the CSV files next to the code/notebook.

2. (Recommended) create and activate a virtual environment:

```bash
python -m venv venv
# macOS / Linux
source venv/bin/activate
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
```

3. Install dependencies (example `pip` list). If you want, create a `requirements.txt` with these packages:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
scikit-fuzzy      # for fuzzy membership / inference
networkx          # if graph routing is used
geopandas         # optional: if geographic data used
folium            # optional: mapping/visualization
jupyterlab
```

Install with:

```bash
pip install -r requirements.txt
# or individually
pip install numpy pandas matplotlib seaborn scikit-learn scikit-fuzzy networkx jupyterlab
```

4. Open and run the notebook:

```bash
jupyter lab
# then open "Exploratory_Project (1).ipynb" and run cells in order
```

5. Or run the script for a headless reproducible run:

```bash
python Exploratory_Project_Code.py
```

> Note: the script expects `ElectricCarData.csv` (or `ElectricCarDataProcessed.csv`) in the same folder. Modify file paths at the top of the script if necessary.

---

## Reproducibility tips

- If you re-run experiments, set a random seed at the top of the notebook / script (e.g., `np.random.seed(42)` and set seeds for model libraries).
- The notebook includes exploratory plots — reduce plotting when running long batch experiments.
- If you only want to use the processed dataset, point the script/notebook to `ElectricCarDataProcessed.csv` to skip preprocessing steps.

---

## Structure & recommended workflow

1. Inspect raw data (`ElectricCarData.csv`) to understand columns and missingness.
2. Run preprocessing (either notebook cell or `Exploratory_Project_Code.py`) to generate `ElectricCarDataProcessed.csv`.
3. Explore features and visualize relationships (in the notebook).
4. Train/evaluate neuro-fuzzy models (notebook + script contain experiments).
5. Read the optimization supplement (`Optimizing_the_Selection_of_Intermediate_Charging_Stations.pdf`) for station selection methodology, and integrate if you wish to run advanced routing/optimization.

---

## Notes on the model & implementation

- The neuro-fuzzy component combines fuzzy rule inference (for interpretability) with a trainable neural component (for adaptiveness). Implementation details, hyperparameters and performance metrics are documented in the final report.
- `scikit-fuzzy` was used for membership functions and fuzzy rules; additional custom code in `Exploratory_Project_Code.py` implements the hybrid training loop.
- If you want to extend: convert the model to a lightweight on-device form (e.g., TFLite) or link it with a routing library (NetworkX) for large-scale graphs.

---

## Results summary

Please consult `Exploratory_Project_Report_Final.pdf` for detailed quantitative results, plots and discussion. The report contains:
- EDA and feature importance findings
- Model architecture and training setup
- Comparative results vs simple baselines
- Practical recommendations for charging station placement and routing policies

---

## Acknowledgements & citation

This work was carried out under the supervision of **Amrita Mam** as part of an exploratory project. If you use this code or data, please cite the project and acknowledge the guidance received.

Suggested citation (example):

> Atul Kumar Pandey, *EV Routing through Neuro-Fuzzy Logic — Exploratory Project*, supervised by Amrita, 2025.

---

## License

This repository is released under the **MIT License** — feel free to reuse or modify for research / educational purposes. (Replace with your preferred license.)

---

## Contact

If you have questions or want to collaborate / reproduce experiments, contact:

- Atul Kumar Pandey — atul.kpandey.cse23@itbhu.ac.in  
- LinkedIn: https://www.linkedin.com/in/atul-kumar-pandey-4a4633289/
