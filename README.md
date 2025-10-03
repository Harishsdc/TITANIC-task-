# TITANIC-task-
Dataset

File used: train.csv

Path: D:\python\train.csv

Dataset Source: Likely from the Kaggle Titanic: Machine Learning from Disaster
 competition.

 Libraries Used
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

 Workflow Summary
1. Loading and Inspecting the Data

The dataset is loaded using pandas.read_csv().

Basic dataset structure is explored using:

df.info() — data types and non-null counts.

df.describe() — statistical summary of numeric columns.

2. Identifying Categorical Features

df.nunique() is used to count unique values in each column.

Columns with fewer than 10 unique values are identified and converted to category type to optimize memory and processing.

3. Data Type Conversion

Columns identified as low-cardinality (less than 10 unique values) are explicitly converted to the category type.

Data types are printed for verification.

 Visualizations
 1. Pairplot

sns.pairplot(df) is used to visualize pairwise relationships in the dataset. Helps to observe clusters and outliers.

 2. Heatmap of Correlation

A heatmap of correlation values is created using sns.heatmap() to identify linear relationships between numeric features.

 3. Histograms

Distribution of all numeric columns is visualized using df.hist(). This helps to understand skewness, normality, and spread.

 4. Boxplots

Boxplots for each numeric column (both float and int) help identify outliers and compare distributions.

 5. Scatterplot

A basic scatterplot is created using the first two columns of the dataset as a placeholder example.

 Observations Possible from This Analysis

Understand distributions of age, fare, and other numeric fields.

Spot outliers using boxplots.

Examine pairwise relationships with pairplots.

Discover correlated features using the heatmap.

Identify which categorical fields might be useful for modeling (e.g., Pclass, Sex, Embarked, etc.).

 Next Steps

Handle missing values (e.g., in Age, Cabin, Embarked).

Engineer new features (e.g., FamilySize, Title from Name).

Encode categorical variables for machine learning.

Build and evaluate predictive models.
