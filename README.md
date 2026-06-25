# Mental Health in the Tech Industry Data Analysis Project

## Project overview
This project contains a comprehensive exploratory data analysis of the Mental Health in the Tech Industry dataset. The goal is to uncover patterns, biases in the data and provide statistical analysis based insights. 

## Files included
- 'mental_health_notebook.ipynb' - main Jupyter notebook with complete analysis
- 'README_mental_health.md' - this file with project instructions
- 'mental_health.sqlite' - dataset

## Getting Started

### Step 1: (optional but recommended) Create virtual environment:
    python -m venv venv

Once created, you need to activate it:

    source venv/bin/activate  # for macOS / Linux
    venv\Scripts\activate     # for Windows

You should now see somehting like this in your terminal: (venv) your-username@your-computer:~/project-directory$

Any Python packages installed now will only be available inside this environment, keeping the project dependencies isolated.

### Step 2: Install Required Packages:

1. Jupyter
2. ipykernel
3. Numpy
4. Pandas
5. Matplotlib
6. Seaborn

For Jupyter notebook:

### Step 3: Register the venv as a Jupyter kernel:
    python -m ipykernel install --user --name imdb_project_venv --display-name "Python (mental_health_project)"

This makes your venv visible to Jupyter & VS Code so the notebook uses the correct environment.

### Step 4: Open the Notebook
- Navigate to `mental_health_notebook.ipynb` in the Jupyter interface

### Step 5: Select the kernel in VS Code
### Step 6: Run the Analysis

You can run all cells at once by clicking on 'Run All' in the notebook menu bar at the top. 

## Notebook Structure

The notebook is organised into the following setions:

1. **Objectives** - outlines objectives of the notebook
2. **Imports** - import necessary packages for data analysis
3. **Data Loading** - load and read the csv file 
4. **Data Exploration** -  reviews data structure
5. **Data Cleaning** - cleans the dataset to enable productive analysis
6. **Overview of the Respondents** - review the sample data for multiple key variables 
7. **Exploratory Data Analysis** - answers business questions with visualisations where applicable
8. **Prevalence and CI Calculations** - provides prevalence rate, CI calculations and interpretations
9. **Key Findings** - summary of insights, recommendations
10. **Areas For Further Research** - Suggestions for further research to enhance the analysis
