# Singapore HDB Rental Trends & Graduate Affordability Dashboard

An interactive Streamlit dashboard analyzing HDB flat rental percentage changes across Singapore towns and flat types from 2025 Q1 to 2026 Q3, alongside rental affordability based on fresh graduate starting salaries.

## Project Structure

Ensure all of the following files are in the same directory before running the application:

* `app.py` – Full Streamlit dashboard application code
* `RentingOutofFlatsfromJan2021.csv` – HDB rental dataset
* `GraduateEmploymentSurveyNTUNUSSITSMUSUSSSUTD.csv` – Graduate employment survey dataset
* `map.png` – Reference map visual used in the dashboard
* `requirements.txt` – Python dependencies required to run the project
* `README.md` – Project overview and setup instructions

*(Note: Include your `.ipynb` analysis notebook in this folder as well for submission).*

## How to Run the Dashboard

### 1. Prerequisites
Make sure you have **Python 3.8+** installed on your computer.

### 2. Set Up the Project Folder
Download or clone all repository files into a single folder on your machine, then open your terminal or command prompt and navigate into that folder:
```bash
cd path/to/your-project-folder
```

### 3. Install Required Libraries
Run the following command to install the necessary dependencies from `requirements.txt`:
```bash
pip install -r requirements.txt
```

### 4. Launch the Streamlit App
Start the dashboard by running:
```bash
streamlit run app.py
```

Your default web browser will automatically open a new tab displaying the dashboard (typically at `http://localhost:8501`).
