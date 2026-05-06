
# Netflix Data Analysis Notebook Explanation

This notebook analyzes Netflix top 10 data and IMDb ratings to answer specific questions about titles' performance.

## Step 1: Import Libraries
- Import pandas, numpy, and matplotlib for data manipulation and visualization.

## Step 2: Install openpyxl
- Install the openpyxl package to read Excel files.

## Step 3: Load Data
- Read 'NFLX Top 10' sheet into df_nflx.
- Read 'IMDB Rating' sheet into df_rating.

## Step 4: Explore Data
- Display first few rows of df_nflx and df_rating.
- Check data types for both dataframes.

## Step 5: Data Cleaning
- Remove the outage week '2022-05-22' from df_nflx.
- Convert 'title' in df_rating to string type for merging.

## Step 6: Merge Data
- Merge df_nflx and df_rating on show_title and title to create df.

## Step 7: Answer Questions
- Find the most recent week.
- Filter for English titles in the most recent week.
- Identify the title with the highest cumulative weeks in top 10.
- Calculate the average weekly hours viewed for that title, ignoring the outage week.
- Determine the weekly rank of the lowest IMDb-rated title in the most recent week.
### 
assumptions = """
1. The 'weekly_hours_viewed' column contains accurate data for all weeks except the outage week (May 22nd, 2022), which we have excluded from our calculations.
2. The 'category' column accurately indicates whether a title is in English or not, and we have used a regex pattern to identify English titles.
3. The 'rating' column contains valid IMDb ratings, and we have excluded any titles with a rating of 0.0 from our analysis of the lowest-rated title.
"""