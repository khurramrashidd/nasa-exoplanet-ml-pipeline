# 🌌 NASA Cloud Pipeline & Astro-Informatics ML Engine

> **New version: [DoosriDharti](https://github.com/khurramrashidd/DoosriDharti)**
> This project continues as **DoosriDharti**, a Streamlit app by [Ibtidaa Tech](https://ibtidaatech.com): every confirmed
> planet from NASA in English, Hindi and Urdu, a 3D star map, tonight's sky from your city, and a "planet or false alarm"
> model trained on NASA's own verdicts, with a public prediction record.
> **Try it: [doosridharti.streamlit.app](https://doosridharti.streamlit.app)** · Code: [github.com/khurramrashidd/DoosriDharti](https://github.com/khurramrashidd/DoosriDharti)
>
> **Correction:** the model in this notebook was trained on labels made by a habitable-zone formula, so it learned the
> formula instead of nature, and it found 0 of the 2 positives in its test. Please do not use its habitability
> predictions. The notebook stays here as a record.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This project is an end-to-end Astro-Informatics data pipeline that connects directly to the NASA Caltech Exoplanet Archive via a Cloud API. It dynamically downloads telemetry data on thousands of confirmed alien planets and applies astrophysical feature engineering to calculate stellar luminosity and orbital habitability zones.

Finally, an imbalanced Machine Learning architecture (Random Forest) is deployed to classify and predict the rare existence of "Earth-like" habitable exoplanets based on raw telescope observation data.

## 🛠️ Technologies & Core Competencies
* **Cloud Data Ingestion:** Querying live scientific databases via NASA's IPAC Table Access Protocol (TAP) REST API.
* **Domain-Specific Feature Engineering:** Translating physical laws (Kepler's Third Law, Gutenberg-Richter) into Python logic to engineer features like `Orbital Distance (AU)` and `Stellar Luminosity`.
* **Imbalanced Machine Learning:** Training predictive models on highly skewed datasets (where the target variable represents < 1% of the data) using stratified splitting and algorithmic class balancing.
* **Data Visualization:** Developing high-contrast, dark-theme visual analytics suited for astronomical data presentation.

## 🏗️ Technical Architecture

### 1. The NASA Data Ingestion Engine
Instead of utilizing static CSVs, this project uses an HTTP-based SQL query to pull the most up-to-date exoplanetary metrics directly from the servers at the California Institute of Technology.

### 2. The Astrophysics Analytics Layer
Raw data is processed to determine if a planet sits in the "Goldilocks Zone":
* Derived the host star's relative luminosity using its radius and effective surface temperature.
* Approximated planetary distance using orbital period and stellar mass.
* Established a strict binary target variable: `Is_Habitable` (Planet must be rocky AND fall within the calculated thermal boundary).

### 3. The Predictive Model
A `RandomForestClassifier` is utilized to find complex non-linear relationships. Because habitable planets are incredibly rare ("needles in a haystack"), the model is engineered with `class_weight='balanced'` and evaluated using Precision/Recall matrices rather than standard accuracy metrics to prevent false positives.

## 🚀 How to Run the Pipeline
1. Open a blank environment within **Google Colab**.
2. Copy and paste the provided Python script.
3. Run the cell. The script will automatically ping NASA, crunch the physics, train the AI, and map out the galaxy directly inside your notebook.
