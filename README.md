# TMDB Data Integration

A small data engineering project using Apache Spark in Databricks to
explore the TMDB 5000 credits dataset.

## What it does

-   Loads and cleans the movie credits data.
-   Extracts cast and crew details from JSON fields.
-   Builds movie, cast and crew tables and joins them by movie ID.
-   Uses Spark SQL for basic analysis.
-   Creates visualisations and saves the results as Parquet files.

## Tools

-   Databricks
-   Apache Spark (PySpark)
-   Python
-   Spark SQL

## Dataset

TMDB 5000 Movie Dataset:
https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata?hl=en-IN 

The project uses the `tmdb_5000_credits.csv` file.

## Project file

Import the `.dbc` archive into a Databricks workspace to view and run
the notebook.
