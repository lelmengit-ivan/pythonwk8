CORD-19 Metadata Analysis Project
📌 Overview

This project explores the CORD-19 metadata dataset, focusing on research papers related to COVID-19.
The workflow includes data exploration, cleaning, analysis, visualization, and deployment in a Streamlit app.

🛠️ Steps Completed

Data Exploration

Loaded metadata.csv

Inspected missing values, columns, and structure

Data Cleaning & Preparation

Dropped columns with excessive missing values (>70%)

Filled missing abstracts with empty strings

Converted publish_time to datetime and extracted publish_year

Added new features like abstract word count & author count

Data Analysis & Visualization

Counted papers by publication year

Identified top journals publishing COVID-19 research

Extracted most frequent words from paper titles

Created visualizations:

Line chart: publications over time

Bar chart: top journals

Word cloud: paper titles

License/source distribution

Streamlit Application

Interactive dashboard with filters for year, journal, license

Visualizations dynamically update based on user filters

Data sample viewer included

📊 Key Findings

Research publications spiked after 2020 with COVID-19.

Top journals include BMJ, Lancet, Nature, PLoS ONE.

Frequent keywords in titles: covid, coronavirus, sars, health, outbreak.

Most papers are published under open access licenses.

💡 Reflection

Challenges:

Handling missing values (abstracts, journals).

Large dataset size required efficient filtering.

Deploying visualizations inside Streamlit required some debugging.

What I Learned:

Practical workflow for real-world data science projects.

Importance of data cleaning before analysis.

How to build and deploy an interactive dashboard with Streamlit.

✅ Evaluation Criteria

Complete implementation (40%): All parts completed (Exploration → Cleaning → Analysis → Visualization → App).

Code quality (30%): Clean, modular, well-commented code.

Visualizations (20%): Line chart, bar chart, word cloud, and distribution chart created.

Streamlit app (10%): Functional with filters and interactive elements.