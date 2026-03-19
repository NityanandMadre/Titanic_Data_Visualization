#  Titanic Data Visualization Dashboard

##  Overview

This project presents a mini data visualization dashboard built using the Titanic dataset.
The objective is to perform data cleaning, feature engineering, and create meaningful visualizations to uncover insights about passenger survival.


##  Objectives

* Perform data preprocessing and handle missing values
* Create new meaningful features
* Build multiple visualizations for analysis
* Communicate insights clearly using charts and markdown


##  Tech Stack

* Python 
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook


##  Dataset

* Titanic dataset (CSV format)
* Contains information about passengers such as Age, Sex, Fare, Class, and Survival status


##  Data Preprocessing

* Filled missing **Age** values using median
* Filled missing **Embarked** values using mode
* Dropped **Cabin** column due to excessive missing values


##  Feature Engineering

Created new features to improve analysis:

* **FamilySize** = SibSp + Parch
* **AgeGroup** = Categorized age into groups (Child, Teen, Adult, etc.)


##  Visualizations

The dashboard includes the following charts:

1. **Histogram** – Age distribution of passengers
2. **Bar Chart** – Survival rate by gender
3. **Boxplot** – Fare distribution across passenger classes
4. **Scatter Plot** – Age vs Fare (colored by survival)
5. **Heatmap** – Correlation between numerical features


##  Key Insights

* Female passengers had a higher survival rate than males
* Passengers in higher classes had better chances of survival
* Fare is positively correlated with survival
* Most passengers were between 20–40 years old


##  Conclusion

This project demonstrates how data visualization can help identify patterns and relationships in data.
Socio-economic factors like gender and passenger class played a major role in survival outcomes.

## ⭐ If you like this project

Give it a star ⭐ on GitHub!
