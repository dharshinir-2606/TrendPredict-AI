# TrendPredict AI – Technology Trend Analysis and Prediction

## Project Overview
TrendPredict AI is an AI-based technology trend analysis and forecasting project developed using Python and Machine Learning.

The project analyses Stack Overflow Developer Survey data from 2021 to 2024 to identify increasing and decreasing technology usage trends and estimate future usage percentages for selected programming languages.

## Objectives
- Collect historical technology usage data.
- Clean and preprocess datasets.
- Analyse technology usage trends.
- Identify increasing and decreasing technologies.
- Train and compare machine learning models.
- Generate future technology usage estimates.

## Technologies Used
- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## Dataset
Source: Stack Overflow Developer Survey

Years covered: 2021, 2022, 2023 and 2024.

Categories analysed:
- Programming Languages
- Databases
- Cloud Platforms
- Web Frameworks

## Machine Learning Models
- Baseline Model
- Linear Regression
- Decision Tree Regression

### Model Evaluation

| Model | MAE | RMSE |
|---|---:|---:|
| Baseline | 1.89 | 1.89 |
| Linear Regression | 1.55 | 1.55 |
| Decision Tree | 1.89 | 1.89 |

Linear Regression achieved the lowest error in the preliminary 2024 test.

## Key Findings
Some technologies showing increased reported usage from 2021 to 2024:
- PostgreSQL
- TypeScript
- FastAPI
- Rust
- SQL

Some technologies showing decreased reported usage:
- Heroku
- jQuery
- MySQL
- Express
- Angular

## Forecasting
The project generates estimated technology usage percentages for 2025, 2026 and 2027 using Linear Regression.

These are model estimates, not guaranteed outcomes.

## Project Deliverables
- Google Colab notebook
- Cleaned dataset
- Corrected trend analysis
- Forecast results
- Model comparison
- Data source documentation
- Technical report

## Limitations
- Survey responses represent developer-reported usage, not direct commercial demand.
- Only four years of historical data were analysed.
- Model evaluation uses one test year and is preliminary.
- Forecasts should not be treated as guaranteed predictions.

## Conclusion
TrendPredict AI demonstrates the use of Python, data analysis and machine learning to study historical technology usage patterns and generate preliminary future estimates.

## Author
Developed as part of the AI Internship – Task 2 at BASIXERA TECH.
