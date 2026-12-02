## Nairobi Flood Hotspot Finder

### A Data-Driven Approach to Identifying Flood-Prone Areas in Nairobi, Kenya

## 1. Project Overview

The **Nairobi Flood Hotspot Finder** is a data science and machine learning project designed to identify and map areas in Nairobi that are potentially vulnerable to flooding.

Flooding is a recurring challenge in Nairobi, particularly during periods of heavy rainfall. It affects homes, businesses, infrastructure, transportation and livelihoods. Identifying areas that are more susceptible to flooding can support better urban planning, preparedness and disaster risk reduction.

This project uses geospatial data, exploratory data analysis and machine learning techniques to distinguish between flooded and non-flooded locations and identify potential flood hotspots across Nairobi.

## 2. Problem Statement

Nairobi experiences recurrent flooding, especially during heavy rainfall. However, identifying vulnerable locations and understanding the geographical factors associated with flooding remain important challenges.

Without accessible, data-driven information about flood-prone areas, communities and decision-makers may face difficulties preparing for and responding to flood events.

This project seeks to address this challenge by developing a machine learning-based approach to flood susceptibility classification and a map-based tool for visualising potential flood hotspots.

## 3. Project Objectives

The main objectives are to:

- Analyse geographical and environmental factors associated with flooding in Nairobi.
- Identify patterns and relationships between flooded and non-flooded locations.
- Develop and evaluate machine learning models for flood classification.
- Identify areas with higher potential flood susceptibility.
- Visualise predicted flood hotspots using interactive geospatial maps.
- Provide insights that can support flood preparedness and urban planning.

## 4. Technologies and Tools

The project uses the following technologies:

| Technology | Purpose |
|---|---|
| Python | Data processing and model development |
| Pandas & NumPy | Data manipulation and numerical analysis |
| Matplotlib & Seaborn | Exploratory data analysis and visualisation |
| Scikit-learn | Machine learning and model evaluation |
| GeoPandas | Geospatial data processing |
| Folium | Interactive map visualisation |
| Streamlit | Interactive application development |
| Jupyter Notebook | Analysis and experimentation |
| Git & GitHub | Version control and collaboration |

## 5. Methodology

The project follows a structured data science workflow:

### 5.1 Data Collection and Preparation
Relevant geographical and flood-related datasets are collected, examined and prepared for analysis.

### 5.2 Data Cleaning and Preprocessing
The datasets are cleaned and prepared by handling missing values, examining data types, removing unnecessary variables and preparing the features required for modelling.

### 5.3 Exploratory Data Analysis (EDA)
Exploratory analysis is conducted to understand the distribution of flooded and non-flooded observations, investigate relationships between geographical features and identify patterns associated with flooding.

### 5.4 Feature Engineering and Selection
Relevant geographical features are selected and prepared for machine learning. These features help capture spatial characteristics that may influence flood susceptibility.

### 5.5 Model Development
Classification models are developed and evaluated to distinguish between flooded and non-flooded locations.

The project includes model comparison, hyperparameter tuning and spatial cross-validation to assess model performance.

### 5.6 Model Evaluation
Models are assessed using appropriate classification metrics, including:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Particular attention is given to recall for flooded locations because failing to identify a flood-prone location can have serious consequences.

### 5.7 Geospatial Visualisation
Predictions are used to support the visualisation of potential flood hotspots through interactive maps and the project's application.

## 6. Machine Learning

The project explores supervised classification techniques to predict whether a location is flooded or not flooded.

The modelling process includes:

- Baseline model development.
- Model comparison.
- Spatial cross-validation.
- Hyperparameter tuning.
- Final model evaluation on held-out test data.

The final modelling workflow includes a tuned Random Forest classifier.

## 7. Project Structure

The repository contains the following key project files:

```text
Nairobi-Flood-Hotspot-Finder/
│
├── main_flood_hotspot.ipynb
├── jermaine_WEEK_2.ipynb
├── jermaine_week1_grid.ipynb
│
├── data_dictionary.csv
├── feature_list.csv
├── final_feature_list.csv
├── modelling_table.csv
│
├── final_tuned_random_forest.joblib
│
├── flood_distribution_map.html
├── flood_hotspot_analysis.png
│
├── .gitignore
└── README.md
```

*Additional project files and datasets may be included as development progresses.*

## 8. Getting Started

### Prerequisites

Ensure you have Python installed, preferably Python 3.10 or later.

### Clone the Repository

```bash
git clone https://github.com/Nairobi-Flood-Hotspot-Finder/Nairobi-Flood-Hotspot-Finder.git
```

### Navigate to the Project Directory

```bash
cd Nairobi-Flood-Hotspot-Finder
```

### Switch to the Development Branch

```bash
git checkout development
```

### Install Dependencies

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn geopandas folium streamlit joblib jupyter
```

Additional dependencies may be required depending on the specific notebook or application component.

### Run the Notebook

```bash
jupyter notebook main_flood_hotspot.ipynb
```

Run the notebook cells sequentially to explore the analysis and modelling workflow.

## 9. Expected Output

The project aims to provide:

- Insights into geographical characteristics associated with flooding.
- A classification model for distinguishing flooded and non-flooded locations.
- Identification of areas with higher predicted flood susceptibility.
- Geospatial visualisations of flood-related patterns.
- An interactive interface for exploring potential flood hotspots.

## 10. Limitations

- Predictions depend on the quality, coverage and accuracy of the available datasets.
- Flood susceptibility classifications do not guarantee that flooding will occur at a particular location.
- Environmental and weather conditions can change over time.
- Model predictions should support, not replace, official flood warnings and professional disaster management decisions.

The tool is intended as a decision-support resource rather than a real-time flood forecasting or emergency warning system.

## 11. Future Improvements

Potential future enhancements include:

- Integrating real-time rainfall and weather information.
- Incorporating additional historical flood records.
- Expanding geographical coverage.
- Improving model performance through additional data and feature engineering.
- Enhancing the interactive application for easier public access.

## 12. Team Members

This project was developed collaboratively by a team named **Chaos to Clarity** of five Moringa School Data Science students:

- **Joy Wambua**
- **Owen**
- **Clement**
- **Jermaine**
- **Claire K**

## 13. Acknowledgements

We acknowledge Moringa School for providing the learning environment and opportunity to develop this project as part of our Data Science capstone.

We also acknowledge the sources of geographical and flood-related data used in developing this solution.

---

**Project:** Nairobi Flood Hotspot Finder  
**Programme:** Moringa School – Data Science  
**Repository:** [Nairobi Flood Hotspot Finder](https://github.com/Nairobi-Flood-Hotspot-Finder/Nairobi-Flood-Hotspot-Finder)

*Using data to better understand flood vulnerability and support more resilient communities in Nairobi.* Nairobi-Flood-Hotspot-Finder
