# Netflix Movies and TV Shows Data Analysis

## Project Overview
This project involves a comprehensive analysis of the Netflix Movies and TV Shows dataset. The goal is to clean, explore, and visualize the data to uncover trends, content strategies, and key insights about Netflix's catalog from 2011 to 2020.

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Visualizations](#visualizations)
- [Technologies Used](#technologies-used)

## Dataset
The dataset used is `Netflix_Dataset.csv`, which contains information about movies and TV shows available on Netflix. Key columns include:
- `Show_Id`: Unique ID for every Movie / TV Show
- `Category`: Identifier - A Movie or TV Show
- `Title`: Title of the Movie / TV Show
- `Director`: Director of the Movie
- `Cast`: Actors involved in the movie / show
- `Country`: Country where the movie / show was produced
- `Release_Date`: Date it was released on Netflix
- `Rating`: TV Rating of the movie / show
- `Duration`: Total Duration - in minutes or number of seasons
- `Type`: Genere
- `Description`: The summary description

## Installation
To run this analysis, you need Python installed along with the following libraries:

```bash
pip install pandas numpy matplotlib seaborn wordcloud plotly
```

## Usage
1.  Clone this repository.
2.  Ensure `Netflix_Dataset.csv` is in the same directory as the notebook.
3.  Open `netlix.ipynb` in Jupyter Notebook or JupyterLab.
4.  Run the cells sequentially to perform data cleaning, analysis, and visualization.

## Results
-   **Top Directors:** Identified the directors with the most content on Netflix.
-   **Content Evolution:** Analyzed the trend of content addition over the years, showing a significant increase in recent years.
-   **Duration Analysis:**
    -   Calculated the average duration for movies (in minutes) and TV shows (in seasons).
    -   Identified the longest-running movies.
-   **Content Distribution:** Determined the ratio between Movies and TV Shows in the catalog.

## Visualizations
The notebook includes several visualizations to present the findings effectively:
1.  **Bar Chart:** Top 5 Directors by number of titles.
2.  **Line Chart:** Trend of added content over the years.
3.  **Scatter Plot:** Distribution of TV Show durations (number of seasons) over release years.
4.  **Pie Chart:** Proportion of Movies vs. TV Shows.
5.  **WordCloud:** Visual representation of the most frequent words in titles.
6.  **Interactive Bar Chart (Plotly):** Top 20 most frequent words in titles.

## Technologies Used
-   **Python:** Primary programming language.
-   **Pandas:** For data manipulation and cleaning.
-   **NumPy:** For numerical operations.
-   **Matplotlib & Seaborn:** For static data visualization.
-   **WordCloud:** For text visualization.
-   **Plotly:** For interactive visualizations.

---
*Analyzed by miguelvelezsk*
