# Developer Market Trends & Salary Drivers

I built this project to find what drives developer pay and job satisfaction, using the
Stack Overflow Developer Survey. I clean the data, explore it, build a simple model, and
report the findings, across 4 phases.

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)](https://numpy.org/) [![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/) [![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)](https://matplotlib.org/) [![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)](https://seaborn.pydata.org/) [![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/) [![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/) [![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)

[**Power BI report (.pbix)**](Phase%204/dev_market_dashboard.pbix) · [Phase 1: Wrangling](Phase%201/) · [Phase 2: EDA](Phase%202/) · [Phase 3: Modeling](Phase%203/) · [Phase 4: Dashboard](Phase%204/)

## Key Findings & Dashboard Preview

- **Pay & outliers:** 23,435 of 65,437 unique respondents reported pay. Filtering 1,723 outliers with IQR on the log scale (skewness ~53) shifts median annual pay from **$65,000** to **$70,000** (**$80K** remote vs. **$51K** in-person on the filtered dashboard sample).
- **Salary drivers:** Adding country, education, employment, and remote work to experience in a Multiple Linear Regression raises held-out test **R² from 0.169 to 0.537** on log annual pay (_n_ = 15,011).
- **Tech & satisfaction:** **Rust** leads the want-vs-have adoption gap (**+18.3 pp**), while pay alone has a weak linear link with job satisfaction (**r = 0.08**).

|                        [1. Survey Overview](Phase%204/#1-survey-overview)                        |                                  [2. Compensation](Phase%204/#2-compensation)                                   |
| :----------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------: |
|  [![Survey Overview](Phase%204/images/page1_overview.png)](Phase%204/images/page1_overview.png)  |       [![Compensation](Phase%204/images/page2_compensation.png)](Phase%204/images/page2_compensation.png)       |
|                          **[3. Tech Trends](Phase%204/#3-tech-trends)**                          |                            **[4. Job Satisfaction](Phase%204/#4-job-satisfaction)**                             |
| [![Tech Trends](Phase%204/images/page3_tech_trends.png)](Phase%204/images/page3_tech_trends.png) | [![Job Satisfaction](Phase%204/images/page4_job_satisfaction.png)](Phase%204/images/page4_job_satisfaction.png) |

> Open [`Phase 4/dev_market_dashboard.pbix`](Phase%204/dev_market_dashboard.pbix) in Power BI Desktop for full interactivity, or see [`Phase 4/`](Phase%204/) for full-size screenshots and data model notes.

## Research Questions

1. **Data quality:** Who took the survey? How reliable is the pay data (about 64% missing)?
2. **Income distribution:** How is pay spread out? How do I find outliers?
3. **Salary drivers:** How do country, experience, education, job type, and remote work affect pay?
4. **Market trends:** Which languages are most used? Most wanted? Highest paid?
5. **Income-satisfaction link:** Does job satisfaction go up with pay and experience?

## Project Phases

<table width="100%">
  <thead>
    <tr>
      <th width="25%">Phase</th>
      <th width="2000">What I do</th>
      <th width="15%">Folder</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1. Data Wrangling</td>
      <td>Clean duplicates, missing values, and text labels.<br>Encode and engineer features.</td>
      <td><a href="Phase%201/"><code>Phase&nbsp;1/</code></a></td>
    </tr>
    <tr>
      <td>2. EDA</td>
      <td>Explore the cleaned data.<br>Answer all 5 research questions with charts and stats.</td>
      <td><a href="Phase%202/"><code>Phase&nbsp;2/</code></a></td>
    </tr>
    <tr>
      <td>3. Modeling</td>
      <td>Build a Simple and a Multiple Linear Regression<br>to predict pay.</td>
      <td><a href="Phase%203/"><code>Phase&nbsp;3/</code></a></td>
    </tr>
    <tr>
      <td>4. Power BI Dashboard</td>
      <td>Bring the findings together<br>in an interactive 4-page dashboard.</td>
      <td><a href="Phase%204/"><code>Phase&nbsp;4/</code></a></td>
    </tr>
  </tbody>
</table>

Each phase folder has its own README with the full details and results. Phases 1-3 also
have a notebook. Phase 4 has a `.pbix` file instead, because I built it in Power BI.

## Data

The raw survey file is not in this repo (about 150 MB, listed in `.gitignore`). Download
it here: [survey_data_duplicates.csv](https://github.com/pxshyn/dev-market-insights/releases/download/data-v1/survey_data_duplicates.csv)

Place it at `data/survey_data_duplicates.csv` before running Phase 1.

## How to Run

Each phase's README has its own setup steps. In general: run Phase 1 first, then Phase 2,
then Phase 3, in that order. Each phase reads the file(s) the one before it saved. Phase 4
is a Power BI file ([`Phase 4/dev_market_dashboard.pbix`](Phase%204/dev_market_dashboard.pbix))
with the data already stored inside, so there is nothing to run — open it directly in
Power BI Desktop.
