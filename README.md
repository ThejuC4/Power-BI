# 📊 Data Professional Survey Breakdown — Power BI Dashboard

## 📌 Project Overview
This project features an interactive **Power BI** dashboard analyzing survey responses from **630 data professionals**. The report provides an executive overview of average compensation by job title and gender, geographic distribution of respondents, programming language preferences, and overall work-life balance satisfaction.

---

## 📸 Dashboard Preview
![Data Professional Survey Breakdown Dashboard](dashboard-preview.png)
*(Save your dashboard screenshot as `dashboard-preview.png` in the root folder to display it here.)*

---

## 📁 Repository Structure
```text
├── Data_Professional_Survey_Breakdown.pbix   # Interactive Power BI report file
├── Data_Professional_Survey.csv              # Raw survey dataset (630 records)
├── dashboard-preview.png                     # Exported dashboard screenshot
└── README.md                                 # Project documentation
```

---

## 📈 Key Metrics & Visual Breakdown
The single-page report is organized into **8 core visuals**:

1. **Report Header:** Displays the dashboard title (*Data Professional Survey Breakdown*).
2. **Average Salary by Job Title (Clustered Bar Chart):** Compares mean annual compensation (in thousands USD) across roles:
   - **Data Scientist:** `$94K`
   - **Data Engineer:** `$65K`
   - **Data Architect:** `$64K`
   - **Other:** `$60K`
   - **Data Analyst:** `$55K`
   - **Database Developer:** `$33K`
   - **Student/Looking/None:** `$27K`
3. **Country of Survey Takers (Treemap):** Visualizes respondent distribution across the **United States**, **India**, **United Kingdom**, **Canada**, and **Other** countries.
4. **Count of Survey Takers (KPI Card):** Highlights the total sample size of **630** participants.
5. **Average Age of Survey Taker (KPI Card):** Shows the mean respondent age of **29.87 years**.
6. **Count of Voters by Favorite Programming Language & Job Title (Clustered Column Chart):** Demonstrates that **Python** is the dominant language across roles (led by **255** Data Analysts), followed by **R** (led by **61** Data Analysts), **Other**, **C/C++**, **JavaScript**, and **Java**.
7. **Average Salary by Gender (Donut Chart):** Displays an overall average salary of **$53.90K**, comparing compensation between **Female** (`$55K`) and **Male** (`$53K`) respondents.
8. **Happy with Work-Life Balance (Gauge Visual):** Tracks average work-life balance satisfaction at **5.61 out of 10**.

---

## 🛠️ Data Cleaning & Transformation (Power Query)
To prepare the raw CSV/Excel survey data (`28` initial columns) for reporting, the following transformations were applied:
- **Column Pruning:** Removed empty and non-analytical metadata fields (`Email`, `Browser`, `OS`, `City`, `Country`, and `Referrer`).
- **Category Standardization:** Split and cleaned `"Other (Please Specify):"` text responses across job titles, countries, and programming languages so entries grouped properly.
- **Salary Calculation:** Parsed salary range brackets (e.g., `41k-65k`, `106k-125k`, `225k+`) into numeric minimum and maximum bounds to compute the average salary per respondent.

---

## 🔍 Key Takeaways
- **Highest-Paid Roles:** Data Scientists lead compensation at an average of **$94K**, earning nearly **$30K** more on average than Data Engineers (**$65K**) and Data Architects (**$64K**).
- **Python Leads the Stack:** Python is the top programming language across virtually every job title, outpacing R by more than 4-to-1 among Data Analysts.
- **Work-Life Balance:** Respondents report a moderate average work-life balance score of **5.61 / 10**, with an overall survey-wide average salary of **$53.90K**.

---

## 🚀 How to Use
1. Clone this repository or download the `.pbix` and `.csv` files directly:
   ```bash
   git clone https://github.com<your-username>/<your-repo-name>.git
   ```
2. Open `Data_Professional_Survey_Breakdown.pbix` in **Microsoft Power BI Desktop**.
3. Click any bar, treemap tile, or donut segment to cross-filter the dashboard dynamically.

---

## 🧰 Tools Used
- **Microsoft Power BI Desktop** (Data Visualization & Modeling)
- **Power Query** (ETL & Data Cleaning)

---

## 📬 Connect & Contact
- **GitHub:** [@ThejuC4](https://github.com)
- **LinkedIn:** Theju Ajith (https://www.linkedin.com/in/theju-ca)
- **Email:** thejucajith@gmail.com
