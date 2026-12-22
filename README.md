# IT Job Market Analysis

Diploma project, Singidunum University, 2026.

## Goal
To find the most in-demand technologies, compare Associate and Mid-Senior job ads, and look at remote, hybrid and on-site work.

## Data
LinkedIn Jobs & Skills dataset (snapshot from 25 December 2023): 9,367 job ads after cleaning, from the US, UK, Canada and Australia.

## Tools
Python (pandas, seaborn, scikit-learn), Google Colab, Power BI

## Key findings
- Python (3,554), Java (3,181) and JavaScript (2,691) are the most frequent technologies.
- 86% of the ads are Mid-Senior and 14% are Associate.
- Remote work is more common in Mid-Senior ads (25.6%) than in Associate ads (19.0%).
- The UK has the highest share of hybrid ads (46.2%).

## Model
A Random Forest model predicts the job level from the listed skills. Its accuracy is 76%, which is lower than always guessing Mid-Senior (86%). This suggests that the selected skills alone do not separate the two levels well.

## Dashboard (Power BI)
![Overview](Grafikon_1.png)
![Technologies by level](grafikon_2.png)
![Work model](Grafikon_3.png)
![Geography and positions](Grafikon_4.png)
