# Hi, I'm Davis Wilson

**Data Analyst** · B.Tech CSE (AI & ML), Class of 2026 · Madhya Pradesh, India

I'm a fresher who loves the moment a messy dataset finally starts to make sense. I'm from Pandhurna, Madhya Pradesh, and I finished my B.Tech in CSE (AI & ML) in 2026. I work mostly in SQL, Python and Power BI, and I practise on HackerRank every day to keep my skills sharp. I treat each project as a real business question, wrong turns included. In one of them I almost counted 1,292 on-time orders as late before I caught it. I also check whether the data itself makes sense before I believe what it says. My projects cover air pollution, online shopping and deliveries. Have a look at what I've built and what I found.

**Open to Data Analyst roles and internships.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/datawithdavis)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:davis.wilson.analytics@gmail.com)

### Skills

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Data cleaning · Exploratory data analysis (EDA) · KPI analysis · Hypothesis testing · Data modelling (star schema) · Data visualisation · Dashboard development**

---

## Projects

### [India Air Quality and the 2020 Lockdown](https://github.com/DataWithDavis/India-Air-Quality-Lockdown) · Python + SQL + Power BI

Everyone said the 2020 lockdown cleaned India's air. I wanted to check, so I compared PM2.5 (very small dust and smoke particles) in 18 cities with the same dates in 2019.

- **The air did get cleaner.** PM2.5 fell 36% on average, and a paired t-test says a drop this big is very unlikely to be chance.
- **But it was already 16% lower before the lockdown started.** So the lockdown can't explain the whole drop.
- **I can't prove the lockdown caused the rest.** I ran the same check on 2018 and 2019, and the numbers moved almost as much with no lockdown.
- **Mumbai hardly changed.** Its PM2.5 stayed at about 20, even though NO2, a gas that comes mostly from vehicles, fell by 54%.

[![Air quality Power BI dashboard](https://github.com/DataWithDavis/India-Air-Quality-Lockdown/raw/main/images/dashboard_lockdown.png)](https://github.com/DataWithDavis/India-Air-Quality-Lockdown)

### [Olist E-commerce Analysis](https://github.com/DataWithDavis/Olist-Ecommerce-Analysis) · SQL + Python + Power BI

I wanted to know why customers of a Brazilian online marketplace leave bad reviews, so I went through about 100,000 of their orders in MySQL and Python and built a Power BI dashboard from it.

- **Late deliveries are a big problem.** The average review drops from 4.3 stars to 2.3 when an order comes late. I ran a chi-square test to make sure this wasn't luck (p below 0.001).
- **It's not just far-away customers.** I compared orders inside the same state and the gap was still there.
- **Hardly anyone comes back.** Only 3% order a second time, and it's even less likely if their first order was late.
- **I almost got the late orders wrong.** The promised date was saved as midnight, so 1,292 orders that arrived on the right day looked late. I caught it and fixed it.

[![Olist Power BI dashboard](https://github.com/DataWithDavis/Olist-Ecommerce-Analysis/raw/main/images/dashboard_delivery.png)](https://github.com/DataWithDavis/Olist-Ecommerce-Analysis)

### [DataCo Supply Chain Analysis](https://github.com/DataWithDavis/DataCo-Supply-Chain-Analysis) · Python + SQL + Power BI

Over half of DataCo's orders arrive late, and I wanted to know why. I cleaned 180,000 order lines in Python, split them into a star schema in MySQL and built a 3-page Power BI dashboard on top.

- **The promises are the problem, not the trucks.** First Class promises 1 day and takes 2. Second Class promises 2 and takes 4. With honest promises, late orders would drop from 57% to 34%, and that costs almost nothing.
- **10 products bring in almost 90% of the profit.** Only 2 of the 118 products lose money overall.
- **Three "findings" turned out to be how the data was made.** All the suspected fraud was bank transfer, new customers seemed to stop, and the markets sold in turns. When I dug in, each one came from how the dataset was built, so I left them out of my recommendations.

[![DataCo Power BI dashboard](https://github.com/DataWithDavis/DataCo-Supply-Chain-Analysis/raw/main/images/dashboard_overview.png)](https://github.com/DataWithDavis/DataCo-Supply-Chain-Analysis)

### [E-commerce Sales Analysis](https://github.com/DataWithDavis/Ecommerce-sales-analysis) · Python + Power BI

1 million sales lines from an online shop in Bangladesh (2014-2021), cleaned and analysed in Python, then turned into a 3-page Power BI dashboard.

- **Dhaka sells the most only because it has the most stores.** Every store earns about 145K wherever it is. An ANOVA test agreed: the small differences between divisions are just chance (p = 0.31).
- **1,130 customers have gone quiet for 45-90 days.** They aren't small customers. They spent 11.4K each, about the same as the average customer, so a reminder is worth sending.
- **This data probably isn't from a real shop.** Every one of the 9,191 customers bought in every single year, and sales are flat to within 1%. Real shops don't look like that, so I treated the time patterns as "nothing found" instead of making up a story about them.
- **I caught a cleaning bug** (a hidden space splitting one category in two) because my Python numbers and my Power BI numbers didn't match.

[![E-commerce dashboard](https://raw.githubusercontent.com/DataWithDavis/Ecommerce-sales-analysis/main/images/powerbi_dashboard.png)](https://github.com/DataWithDavis/Ecommerce-sales-analysis)

---

## Daily practice

| Repo | What's inside |
|---|---|
| [hackerrank-sql](https://github.com/DataWithDavis/hackerrank-sql) | My HackerRank SQL solutions, each with a short explanation |
| [hackerrank-python](https://github.com/DataWithDavis/hackerrank-python) | My HackerRank Python solutions, each with a short explanation |

---

## Tools I use

| Area | Tools |
|---|---|
| Data & queries | SQL (MySQL), Excel |
| Analysis | Python, pandas, NumPy, SciPy (t-test, chi-square, ANOVA), Jupyter |
| Charts & dashboards | Power BI, DAX, Matplotlib, Seaborn |
| Workflow | Git, GitHub |
