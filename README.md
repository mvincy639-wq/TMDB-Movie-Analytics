<img width="485" height="267" alt="image" src="https://github.com/user-attachments/assets/77d3c15f-2a36-44b2-9791-c98f936690fd" />**🎬 Project 1 – TMDB Movie Analytics Project**

📌 Project Overview

The TMDB Movie Analytics Project focuses on analyzing movie-related data to discover meaningful insights about movies, genres, cast, crew, keywords, ratings, popularity, revenue and budget.

This project involves data cleaning, exploratory data analysis (EDA), SQL querying and interactive data visualization using Python and its libraries.

The objective is to transform raw movie datasets into structured and meaningful information that helps understand movie industry trends and performance.

**🎯 Project Objectives**

Clean and preprocess raw movie datasets.

Identify and handle missing values and duplicate records.

Perform exploratory data analysis using Pandas.

Analyze relationships between movies, genres, cast, crew and keywords.

Write SQL queries to retrieve meaningful insights from the database.

Create visualizations to identify patterns and trends.

Develop an interactive dashboard using Streamlit.

**📂 Dataset Description**

The project uses six datasets containing movie-related information.

Movie details such as title, release date, budget, revenue, runtime and ratings

Genres

Movie Genres

Movie Keywords

Cast

Crew


Cleaned Datasets

The following cleaned datasets are used in the analysis:

movies_cleaned.csv

genres_cleaned.csv

movie_genres_cleaned.csv

movie_keywords_cleaned.csv

cast_cleaned.csv

crew_cleaned.csv

🧹 **1. Data Cleaning Using Python and Pandas**

Data cleaning was performed using Python in Google Colab.

Major data preprocessing activities include:

Understanding dataset structure using head(), info() and describe().

Identifying and handling missing values.

Checking and removing duplicate records.

Handling zero values in budget and revenue fields.

Replacing zero budget values using the median of positive budget values.

Converting date columns into appropriate datetime formats.

Creating additional analytical columns such as release year, profit and ROI.

Cleaning and preparing datasets for further analysis.

📊 2. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed using Pandas to understand the characteristics and distribution of movie data.

The analysis includes:

Total number of unique movies, genres, cast members and crew members.

Movie distribution across different years.

Analysis of movie budgets and revenues.

Movie ratings and popularity analysis.

Genre-wise movie analysis.

Cast and crew analysis.

Identifying top-performing movies.

🗄️**** 3. SQL Analysis****

SQL was used to extract meaningful information from the cleaned movie datasets.

The project includes SQL operations such as:

SELECT and WHERE

DISTINCT

COUNT and AVG

GROUP BY and HAVING

ORDER BY and LIMIT

INNER JOIN and other JOIN operations

Aggregate functions

**Key SQL Analysis**

Some of the analytical questions explored include:

Identifying the highest-grossing movies.

Finding movies released after a particular year.

Analyzing average popularity by genre.

Finding the most frequently appearing actors.

Analyzing movie ratings and genres.

Identifying movies with the highest number of keywords.

Comparing movie budgets and revenues.

**📈 4. Data Visualization**

Data visualization was performed using Matplotlib and Seaborn to represent analytical findings through charts and graphs.

The visualizations cover different aspects of movie performance and industry trends.

Key visualization areas include:

Movie distribution by release year.

Genre-wise movie count.

Average movie ratings by genre.

Average popularity by genre.

Budget and revenue analysis.

Top 10 highest-grossing movies.

Cast and crew analysis.

Revenue trends across release decades.

**🖥️ 5. Interactive Dashboard Using Streamlit**

An interactive dashboard was developed using Streamlit to present the movie analysis and visualizations in a user-friendly format.

The dashboard allows users to select different analytical questions and explore the corresponding results and visualizations.

Features include:

Interactive navigation using Streamlit.

Dynamic selection of analytical questions.

Data presentation using Pandas.

Charts and graphs using Matplotlib and Seaborn.

SQL-based movie analysis.

🛠️ **Technologies and Tools Used**

Technology	            Purpose
Python	                Programming language
Pandas	                Data cleaning and manipulation
NumPy	                  Numerical operations
Matplotlib	            Data visualization
Seaborn	                Statistical visualization
SQL	                    Database querying and analysis
SQLite                	Database management
Google Colab	          Data cleaning and analysis
Streamlit	              Interactive dashboard
GitHub                	Project version control and documentation


**🔄 Project Workflow**

Import and understand the raw datasets.

Perform data cleaning and preprocessing using Pandas.

Conduct exploratory data analysis.

Prepare cleaned datasets for database analysis.

Perform SQL queries to extract insights.

Create visualizations using Matplotlib and Seaborn.

Develop an interactive dashboard using Streamlit.

Document and publish the project on GitHub.

**💡 Key Learning Outcomes**

Through this project, I gained practical experience in:

Data cleaning and preprocessing.

Handling missing values and duplicates.

Data manipulation using Pandas.

Performing exploratory data analysis.

Writing SQL queries and joining multiple tables.

Understanding relationships between datasets.

Creating meaningful data visualizations.

Building interactive dashboards using Streamlit.

Working with real-world datasets.

**👩‍💻 Project Details**

Project Name: TMDB Movie Analytics Project

Domain: Data Analytics

Programming Language: Python

Database: SQLite

Visualization: Matplotlib, Seaborn and Streamlit

Development Environment: Google Colab and VS Code
