# data-analytics-version-control
DA
📄 Overview

This project demonstrates data cleaning using Python and pandas on the classic Titanic dataset
.
The goal is to preprocess and prepare the dataset for further data analysis or machine learning by handling missing values, outliers, and inconsistent formatting.

🧠 What the Script Does

The script datacleaning.py performs the following steps:

Downloads the dataset automatically if not present locally.

Removes duplicate entries.

Handles missing values:

Fills missing ages with the median age.

Fills missing embarkation ports with the mode.

Drops the Cabin column (too many missing values).

Standardizes column names (e.g., PassengerId → passengerid).

Converts categorical columns (Sex, Embarked, Pclass) to the category data type.

Removes outliers in Age and Fare (values beyond 3 standard deviations).

Saves the cleaned dataset as cleaned_titanic.csv.

🧰 Requirements

Make sure you have the following installed:

python >= 3.8
pandas


To install pandas:

pip install pandas

🚀 How to Run

Clone or download this repository.

Place the datacleaning.py file in your working directory.

Run the script:

python datacleaning.py


The script will:

Download the Titanic dataset (if not already downloaded).

Clean it and create a new file called cleaned_titanic.csv in the same directory.