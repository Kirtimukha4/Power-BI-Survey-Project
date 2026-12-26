# Power-BI-Survey-Project
Power BI dashboard analyzing 630 data professional survey responses: salary by job title, favorite programming languages, job satisfaction, difficulty entering the field and respondent demographics.

# Data Professional Survey Breakdown

A one-page Power BI dashboard built on 630 survey responses
collected between 10 and 26 June 2022.

## Data preparation (Power Query)
- Loaded the raw Excel sheet (630 rows, 28 columns) and set data types
- Removed 5 unused columns (Browser, OS, City, Country, Referrer)
- Split text columns to group job title, programming language,
  industry and country answers
- Converted salary ranges into a numeric "Average Salary" column
  using each range's midpoint (225k+ is treated as 225k)

## Dashboard (9 visuals, including the title)
- KPI cards: 630 respondents, average age 29.9
- Bar chart: average salary by job title
- Column chart: favorite programming language by job title
- Treemap: respondents by country
- Donut chart: difficulty of breaking into data
- Gauges: happiness with salary and work/life balance

## Key findings
- Data Scientists had the highest estimated average salary (about $93.8k,
  25 responses), followed by Data Engineers ($65.1k) and Data Architects
  ($63.7k, only 3 responses). Data Analysts averaged $55.3k.
- Data Analysts were the largest group: 381 of 630 (60.5%)
- Python was the favorite language of 420 respondents (66.7%)
- Average happiness out of 10: work/life balance 5.74, salary 4.27
- Breaking into data: 42.7% neither easy nor difficult, 31.7% difficult
  or very difficult, 25.6% easy or very easy
- Countries: United States 261, Other 224, India 73,
  United Kingdom 40, Canada 32

## Files
- `Data_Professional_Survey_Breakdown.pbix`: the dashboard
- `Power_BI_-_Final_Project.xlsx`: the source data
