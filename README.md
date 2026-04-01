# Netflix Data Analysis

This project involves an exploratory data analysis (EDA) of a movie dataset, specifically focusing on answering key questions related to popularity, genres, and release years.

## Overview

The analysis is performed using a Jupyter Notebook (`Netflix.ipynb`) on the dataset (`mymoviedb.csv`). It involves data cleaning, type conversion, and categorization of variables to extract meaningful insights.

## Dataset

- **File:** `mymoviedb.csv`
- **Original Features:** Release_Date, Title, Overview, Popularity, Vote_Count, Vote_Average, Original_Language, Genre, Poster_Url.

## Key Questions Addressed

1. What is the most frequent genre of movies released?
2. Which movies have the highest vote average?
3. What movie got the highest popularity, and what is its genre?
4. What movie got the lowest popularity, and what is its genre?
5. Which year had the most released movies?

## Data Cleaning & Preprocessing

- Dropped less useful columns (`Overview`, `Original_Language`, `Poster_Url`) to focus on key metrics.
- Removed null values to ensure data integrity.
- Converted relevant data types (e.g., extracting the release year from `Release_Date`).
- Categorized `Vote_Average` into four segments for easier analysis: `not_popular`, `below_average`, `average`, `popular`.

## Technologies Used

- **Python** for core logic
- **Pandas** & **NumPy** for Data Manipulation
- **Matplotlib** & **Seaborn** for Data Visualization

## How to Run

1. Clone this repository.
2. Ensure you have Jupyter Notebook installed, along with `pandas`, `numpy`, `matplotlib`, and `seaborn`.
3. Open the `Netflix.ipynb` file in Jupyter Notebook.
4. Run the cells sequentially to reproduce the data cleaning and analysis steps.