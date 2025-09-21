# CORD-19 Data Explorer

This project is an analysis of the CORD-19 research dataset. It includes a Python script for data cleaning and visualization, and a simple interactive web app built with Streamlit to display the findings.

This was created for the "Frameworks_Assignment".

## 🚀 Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Data Setup

> **Important**
> The `metadata.csv` data file is not included in this repository due to its large size.
> You must download it separately.

1.  Download the `metadata.csv` file from the [Kaggle CORD-19 Challenge](https://www.kaggle.com/allen-institute-for-ai/CORD-19-research-challenge).

    ![Kaggle download location](SCR-20250922-bbjh.png)

2.  Place the downloaded `metadata.csv` file in the root of this project directory.

### 3. Run Data Analysis

This script will process the data and save several plots as PNG files.

```bash
python3 cord19_analysis.py
```

### 4. Launch Interactive Web App

```bash
streamlit run streamlit_app.py
```

## 📊 Findings & Visualizations

The analysis script generates the following visualizations, which are also displayed in the Streamlit app:

1.  **Publications by Year**: A bar chart showing the volume of research over time.
2.  **Top Journals**: A horizontal bar chart of the most frequent publishers.
3.  **Word Count Distributions**: Histograms showing the length of abstracts and titles.
4.  **Source Distribution**: A pie chart showing the breakdown of publication sources.

The analysis shows a significant increase in publications in 2020 and 2021, with PLoS One being one of the most active journals.

## 🛠️ Tools Used

- Python 3.7+
- pandas
- matplotlib
- seaborn
- streamlit
- wordcloud
- numpy
- plotly