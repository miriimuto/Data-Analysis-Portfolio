# Mirii Muto Harayama - Data Analysis Portfolio

# About

Hi, I'm Mirii! I am a junior data analyst graduated from Royal Statistical Society (RSS)-accredited program at Datamix data science school located in Tokyo, Japan.

I have an analytical background in political science and economics. I have developed a strong foundation in political science and economics and a passion for using data to uncover meaningful insights. I am excited to bring my technical and analytical skills to the field of social sciences.

During my studies, I especially worked on data analysis on social matters such as economic development and poverty alleviation, and honed my ability to work with complex data and developed a keen eye for identifying patterns and trends. I believe data analytics to be a powerful tool to uncover the facts and lead to effective countermeasures to solve social problems. I am always looking for opportunities to expand my knowledge and skills.

In my free time, I enjoy cooking, doing Japanese tea ceremonies, reading comic books, and watching anime!

[My CV](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/Mirii%20Muto%20Harayama%20CV.pdf) in pdf.

This is a repository to showcase skills, share projects and track my progress in Data Analytics / Data Science related topics.


## Table of Contents
- [About](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#about)
  
- [Portfolio Projects](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#portfolio-projects)
  - Python
    - [Critical Factors for Financial Resilience of Low-income Households in Kenya](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/Kenya_Financial_Resilience_Factors.ipynb)
  - R
    - [Factors Associated with Under-Five Mortality Across Countries](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/Under_Five_Mortality_Factors.ipynb)
  - SPSS
    - [Regional Factors of Healthy Life Expectancy in Japan](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/Healthy_Life_Expectancy_Factors.pdf)
  - Excel / Google Sheets

      
- [Education](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#education)
  
- [Certificates](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#certificates)
  
- [Contact](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/README.md#contacts)
  


## Portfolio Projects
In this section I will list data analytics projects briefly describing the technology stack used to solve cases.

### Critical Factors for Financial Resilience of Low-income Households in Kenya
**English Code:** [`Kenya_Financial_Resilience_Factors.ipynb`](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/Kenya_Financial_Resilience_Factors.ipynb)（English Code is AI-translated from Japanese Code : [`ケニア低所得者の金融レジリエンス分析.ipynb`](https://github.com/miriimuto/Data_Analysis_Portfolio_Japanese/blob/main/%E3%82%B1%E3%83%8B%E3%82%A2%E4%BD%8E%E6%89%80%E5%BE%97%E8%80%85%E3%81%AE%E9%87%91%E8%9E%8D%E3%83%AC%E3%82%B7%E3%82%99%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B9%E5%88%86%E6%9E%90.ipynb)
)

**Goal:** To determine what factors contribute the most to the financial resilience of lower-income individuals in Kenya by logistic regression analysis.

**Description:** The project focused on analyzing 283 respondents from the bottom 60% of income in Kenya from the World Bank Global Findex database. The dataset included 20 indicators such as attribute variables including gender, age, and education, and finance related variables including mobile money use and save. 

The dependent variable was defined as the ability to cover living expenses for at least two months after losing the main source of income. 

After cleaning the data and engineering variables, I conducted exploratory data analysis (EDA) and fitted a logistic regression model. Then, assessed the final model using regression coefficients and 90% confidence intervals, identifying independent variables found to be statistically significant.

**Skills:** dataset construction, data cleaning & preprocessing, feature engineering, exploratory data analysis (EDA), hypothesis testing, data visualization, logistic regression.

**Technology:** Python, Pandas, Numpy, Seaborn, Matplotlib, Statsmodels, Sklearn.

**Results:** In the final model, remittances（sending money to family or friends), borrowing (borrowing money from family or friends), natural disaster experience, and internet use were associated with resilience.


### Tech Store Sales Analysis

**Goal:** To examine the sales history of the store and extract insights on its performance, as well as to identify potential improvements that can be implemented.

**Code:** [`Tech Store Sales Analysis.ipynb`](https://github.com/tiannaparris/PortfolioProjects/blob/main/Tech%20Store%20Sales%20Analysis.ipynb)

**Description:** The dataset contains a list of sales records.  The records include the products for sale and order information(order id, order date, price, quantity ordered and purchase address). The project includes the following steps: data loading, data cleaning and preprocessing, EDA (exploratory data analysis), analyzing sales data and hypothesis testing.

**Skills:** data cleaning, data analysis, hypothesis testing, data visualization.

**Technology:** Python, Pandas, Matplotlib.

**Results:** Python functions that calculated and visually presented the sales data by month, city, and the most commonly sold items. Additionally, the reasons for the high frequency of these items being sold were analyzed and provided as insights.



### Nashville Housing Data Cleaning
**Code:** [`Data Cleaning Project Queries: Nashville Housing.sql`](https://github.com/tiannaparris/PortfolioProjects/blob/main/Data%20Cleaning%20Project%20Queries:%20Nashville%20Housing.sql)

**Description:** The dataset contains a list of houses that have been sold in Nashville between 2013 and 2019. This project includes the following steps: data loading, data cleaning and preprocessing.


**Skills:** DML(Data Manipulation Language), DQL (Data Query Language), DDL (Data Definition Language).

**Technology:** SQL Server


### Regional Factors of Healthy Life Expectancy in Japan
**English Code:** [`Healthy_Life_Expectancy_Factors.pdf`](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/main/Healthy_Life_Expectancy_Factors.pdf)（English Code is AI-translated from Japanese Code : [`健康寿命の要因分析.pdf`](https://github.com/miriimuto/Data_Analysis_Portfolio_Japanese/blob/main/%E5%81%A5%E5%BA%B7%E5%AF%BF%E5%91%BD%E3%81%AE%E8%A6%81%E5%9B%A0%E5%88%86%E6%9E%90.pdf)
)

**Goal:** To examine the sales history of the store and extract insights on its performance, as well as to identify potential improvements that can be implemented.
To ex


**Description:** 

This project includes the following steps: investigate correlation between average life expectancy and average healthy life expectancy, then 19 indicators data cleaning and preprocessing and EDA (exploratory data analysis).
Analyzed individual-level data from Japan’s Ministry of Health, Labor and Welfare using correlation and multiple analysis to
examine factors associated with individual’s healthy life expectancy, separately by gender.
• Employment, sports participation, and vegetable intake associated with men’s healthy life expectancy; per capita income, age
at first marriage, and leisure time were significantly related to women’s.

The dataset contains records of Covid-19 cases, deaths and vaccine records by country in 2020-2021. This project includes the following steps: data loading, data cleaning and preprocessing and EDA (exploratory data analysis).

**Skills:** dataset merging, dataset construction, data cleaning, exploratory data analysis (EDA), data visualization, correlation, multiple linear regression (MLR)

**Technology:** SQL Server

**Results:** Python functions that calculated and visually presented the sales data by month, city, and the most commonly sold items. Additionally, the reasons for the high frequency of these items being sold were analyzed and provided as insights.


### Factors Associated with Under-Five Mortality Across Countries

**English Code:** [`Under_Five_Mortality_Factors.ipynb`](https://github.com/miriimuto/Data_Analysis_Portfolio_English/blob/154d18d7eb53577501fa0ba74aed9a92617cb519/Under_Five_Mortality_Factors.ipynb)（English Code is AI-translated from Japanese Code : [`世界の乳幼児死亡率の要因分析.ipynb`](https://github.com/miriimuto/Data_Analysis_Portfolio_Japanese/blob/a0599c70329a66874b4e96e1a18344bdd33d1815/%E4%B8%96%E7%95%8C%E3%81%AE%E4%B9%B3%E5%B9%BC%E5%85%90%E6%AD%BB%E4%BA%A1%E7%8E%87%E3%81%AE%E8%A6%81%E5%9B%A0%E5%88%86%E6%9E%90.ipynb)
)

**Goal:** The aim is to explore broadly which factors are associated with under-five mortality across countries.

**Description:** Using UNICEF 145 country-level data on under-five mortality from 1995–1996, this analysis examines 8 factors and identifies factors that may be associated with child mortality through simple and multiple regression analyses. The project includes the following steps: data loading, data cleaning EDA (exploratory data analysis), simple linear regression (SLR), multiple linear regression (MLR), regression diagnostics, R-squared, model selection.

**Skills:** data cleaning, data analysis, data visualization.

**Technology:** Tidyverse, ggplot, GGally.

**Results:** The final model had an adjusted R² of 0.939 and maternal literacy, polio vaccination, and access to safe water were significant
predictors of under-five mortality.





## Education
University of Colorado, Boulder: 
Master of Science - MS, Data Science,
Dec 2022 - Dec 2024

The University of the West Indies, Mona:
Bachelor's degree, Biochemistry and Molecular Biology,
2019 - 2022

Pre University School:
Associate's degree, Science and Mathematics,
2017 - 2019

## Certificates
The best way to showcase skills is by doing and sharing your job done but sometimes certificates appear to be as an indirect result. Here's a list of the ones I have (in reverse-chronological order, with the date of completion in brackets):
- [Google Data Analytics Professional Certificate](https://www.coursera.org/account/accomplishments/professional-cert/LRQ498UKBBSJ?utm_source=link&utm_medium=certificate&utm_content=cert_image&utm_campaign=sharing_cta&utm_product=prof) (Sep 2022) (Coursera - Google)
- [Tableau](https://www.coursera.org/account/accomplishments/verify/62LME4DV8CUV) (Oct 2022) (Coursera - University of California, Davis)
- [Python for Data Science](https://coursera.org/share/a16ecd3de61dd794199c452586cba90c) (Feb 2023) (Coursera - University of Colorado Boulder)

## Contacts
- LinkedIn: [@tiannaparris](https://www.linkedin.com/in/tianna-parris-9b6823176/)
- Email: parristianna@yahoo.com
