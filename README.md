AI Programming Foundations Project — NYC Airbnb Data Workflow

Project Description

This project implements a structured Python data workflow for exploring New York City Airbnb listings (AB_NYC_2019.csv) using Pandas, Matplotlib, and Seaborn inside a Jupyter Notebook (data_workflow.ipynb). It covers data ingestion, reusable data cleaning functions, exploratory data analysis (EDA), labeled visualizations, and a summary section. Version control is managed through Git and GitHub on the dev branch.

What built: data_workflow.ipynb containing library setup, dataset loading, reusable cleaning and EDA functions with docstrings, labeled visualizations, and a summary and interpretation section.

Dataset used: New York City Airbnb Open Data (AB_NYC_2019.csv) — Kaggle: New York City Airbnb Open Data. NYC Airbnb Listings (pricing and listing characteristics) https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data

How to Run the Project

Clone the repository and switch to the dev branch:

git clone git@github.com:MohMost87/ai-programming-foundations-project.git
cd ai-programming-foundations-project
git checkout dev


Create and activate a virtual environment (recommended):

python -m venv .venv
## Windows PowerShell:
.\.venv\Scripts\Activate.ps1
## macOS / Linux:
source .venv/bin/activate


Install dependencies and generate/update requirements.txt:

pip install -r requirements.txt
pip freeze > requirements.txt


Open and run data_workflow.ipynb:

Open the project folder in VS Code or launch JupyterLab (jupyter lab).

