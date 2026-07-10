# Staff Wellbeing & Stress Reduction — Data Analysis

A short, self-contained data-analysis project exploring whether a music-listening
intervention is associated with reduced stress and heart rate among healthcare staff.

It walks through a complete, realistic health-data workflow: loading data, cleaning it,
creating derived measures, visualising results, and running a simple statistical test.

> **Note on the data:** The dataset in this project is **fully synthetic** — randomly
> generated for demonstration purposes only. It contains no real people, patients, or study
> data. It is loosely modelled on the type of data collected in my MSc dissertation project
> (HealthTunes), but uses no real participant information.

## What this project demonstrates

- Loading and inspecting a dataset with **Pandas**
- **Data cleaning:** removing duplicates, standardising inconsistent category labels, and
  handling missing values
- **Feature engineering:** calculating change scores for stress and heart rate
- **Exploratory analysis:** grouped summary statistics
- **Visualisation** with **Matplotlib**
- A basic **statistical test** (independent-samples t-test) using **SciPy**

## Files

| File | Description |
|------|-------------|
| `analysis.ipynb` | The main notebook — open this to see the full analysis with charts |
| `data/staff_wellbeing_synthetic.csv` | The synthetic dataset |
| `make_data.py` | Script used to generate the synthetic dataset |
| `figures/` | Charts saved by the notebook |
| `requirements.txt` | Python packages needed to run the notebook |

## Example output

![Average stress reduction by group](figures/stress_reduction_by_group.png)

## How to run it

1. Install the requirements:
   ```
   pip install -r requirements.txt
   ```
2. Open `analysis.ipynb` in Jupyter, VS Code, or Google Colab and run the cells top to bottom.

## About me

MSc Health Informatics student and qualified dentist, focused on healthcare data analysis and
digital health. This project is part of a small portfolio demonstrating practical data skills.
