# titanic-data-analysis
Data cleaning and analysis of the Titanic dataset using Pandas and Matplotlib
# Titanic Data Analysis

Cleaning and analyzing the Titanic passenger dataset with Python and Pandas.

## What I did
1. Loaded the dataset (891 passengers) with Seaborn
2. Checked for missing values and duplicates
3. Cleaned the data:
   - Dropped `deck` (about 77% missing)
   - Filled missing `age` with the median
   - Filled missing `embarked` and `embark_town` with the most common value
4. Answered 5 questions using Pandas
5. Made 3 charts with Matplotlib

## Key findings
- About 38% of passengers survived
- Women survived far more often than men
- First-class passengers survived more often than third-class
- Children under 12 survived more often than other passengers

## Note
177 missing ages were filled with the median, so age results are partly estimated.

## Tools used
Python, Pandas, Matplotlib, Seaborn, Google Colab
