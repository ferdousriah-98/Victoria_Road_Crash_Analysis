# Victoria Road Crash Analysis

Statistical analysis and Tableau dashboard on Victorian road crash patterns and risk factors.

![Dashboard](Victoria%20Crash%20Analysis.png)

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/janatul.ferdous/viz/VictoriaRoadCrashAnalysis_17960919436310/VictoriaCrashAnalysis)

## Business question
When and where do road crashes happen in Victoria, and which road and speed conditions are linked to more severe crashes?

## Key findings
Based on 152,445 recorded crashes:

- **Time of day:** Afternoons had the most crashes (64,980), followed by mornings (45,302), evenings (26,108) and nights (16,055).
- **Hour of day:** Crashes peak in the mid-afternoon to early evening (hours 15 to 17), with up to 12,544 crashes in a single hour.
- **Day of week:** Friday had the most crashes (24,359).
- **Road type:** About 39% of crashes on arterial roads were severe, compared with about 22% on local roads.
- **Speed zone:** The 60 km/h zone had the most crashes (54,938).

## Approach
1. Cleaned and structured the raw crash data in R, resolving inconsistencies before analysis.
2. Documented each cleaning step in a data cleaning record.
3. Analysed crash frequency and severity by time of day, day of week, road type and speed zone.
4. Built an interactive Tableau dashboard and a presentation that tell the story for a non-technical audience.

## Tools
R, R Markdown, Tableau

## Repository contents
| File | Description |
|---|---|
| `Data Cleaning.Rmd` | R code for cleaning the data |
| `Data-Cleaning.html` | Knitted report of the cleaning process (download to view in a browser) |
| `Data Cleaning Record.pdf` | Step-by-step record of cleaning decisions |
| `Victoria_Road_Crash_Presentation.pptx` | Presentation of the findings |
| `Victoria Crash Analysis.png` | Dashboard screenshot |

## Data
Victoria Road Crash Data (2012-2023), Kaggle: https://www.kaggle.com/datasets/jaspreetkhokhar/victoria-road-crash-data-2012-2023. Originally published by the Victorian Department of Transport and Planning as open data.

The raw data file is not included because of its size. To re-run the code, download the dataset from the source above and save it in the same folder as `Data Cleaning.Rmd`.

## My role
Completed for the Data Storytelling unit in the UWA Master of Data Science. I carried out the data cleaning, analysis and Tableau dashboard.

## Author
Janatul Ferdous | Master of Data Science, UWA | Perth, Australia
