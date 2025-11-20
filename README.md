# ind708test
ind708test


📊 IND 708: Time Series Forecasting Expert System

Project Overview

This repository hosts the code for an academic project developed for the IND 708 Information Systems course. The objective is to build a robust, object-oriented system capable of handling the entire pipeline for multistep time series forecasting on business data.

The system is designed with modularity in mind, separating responsibilities into dedicated Python classes for data management, modeling, and presentation.

🚀 Key Features

Modular OOP Design: Utilizes classes (DataProcessor, ModelManager, ForecastGUI) to ensure maintainability, scalability, and clean code separation.

Complete Forecasting Pipeline: Automated workflow from raw CSV data to final visualization.

High-Performance Engine: Leverages LightGBM (Light Gradient Boosting Machine) for accurate, efficient multistep time series prediction.

Data Preparation: Includes custom functions for cleaning, such as handling and dropping data from closed days (zero volume) and performing MinMax Scaling for normalization.

Model Evaluation: Calculates and reports key regression metrics like MAE (Mean Absolute Error) and RMSE (Root Mean Square Error).

Interactive GUI: A user-friendly interface built with PyQt5 to control the entire process and visualize results using pyqtgraph.

🛠️ Technology Stack

Category

Component

Description

Language

Python 3.8+

Primary development language.

Data Science

pandas, numpy

Data manipulation and numerical operations.

Machine Learning

LightGBM

Core forecasting model (Regressor).

Preprocessing

scikit-learn

Used for data scaling (MinMaxScaler).

GUI & Viz

PyQt5, pyqtgraph

Framework for the graphical user interface and interactive plotting.

⚙️ Setup and Installation

Prerequisites

You must have Python 3.8 or higher installed on your system.

1. Clone the Repository

git clone [YOUR_REPOSITORY_URL]
cd [your-project-directory]


2. Install Dependencies

Install all required Python libraries using the following pip command:

pip install pandas numpy scikit-learn lightgbm PyQt5 pyqtgraph


3. Run the Application

The application is launched by executing the main file that initializes the GUI class.

python main.py


(Ensure your entry point file, e.g., main.py, imports and calls the ForecastGUI class.)

📚 Core Modules at a Glance

The application is structured around the following classes:

Class

Responsibility

Key Methods

DataProcessor

Prepare Data

load_data(), drop_closed_days(), normalize()

ModelManager

ML Lifecycle

train_model(), test_model(), forecast(), plot_feature_importance()

ForecastGUI

User Interface

Manages interactive elements, connects user actions to DataProcessor and ModelManager.

📝 Conceptual Workflow

The user workflow in the GUI proceeds as follows:

Load Data: Select a CSV file. The DataProcessor handles ingestion and initial cleaning.

Train Model: Initiate training, where ModelManager takes the prepared data, fits the LightGBM model, and prints the MAE/RMSE results.

Visualize Analysis: View plots of Feature Importance to understand model drivers.

Generate Forecast: Input the number of future steps to predict and view the results plotted against historical data.

🛑 Known Issues and Future Enhancements

Missing Data Strategy: The current drop_closed_days is a simple approach. Future development should incorporate advanced imputation techniques (e.g., mean, median, or time series specific methods).

Model Agnosticism: Allow dynamic selection and comparison of other time series models (ARIMA, Prophet, or other ensemble methods) instead of being hardcoded to LightGBM.

Error Handling: Enhance GUI feedback with specific messages for file loading errors or model training failures.
