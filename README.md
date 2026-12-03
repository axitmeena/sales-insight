# 📊 Sales Insights – Business Intelligence & Data Analytics

### Transforming Sales Data into Actionable Business Insights Using MySQL & Tableau

<p align="center">
  <img src="https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Tableau-Data%20Visualization-orange?style=for-the-badge&logo=tableau&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-Data%20Analysis-blue?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Business-Intelligence-green?style=for-the-badge" />
</p>

---

## 📌 Project Overview

The **Sales Insights Project** is a Business Intelligence and Data Analytics project focused on analyzing the sales performance of AtliQ Hardware, a computer hardware and peripheral manufacturing company operating across multiple markets.

The company was experiencing declining sales and facing challenges in understanding its business performance. The sales management team needed a centralized and interactive way to monitor sales trends, evaluate market performance, and identify opportunities for business growth.

To address this challenge, I used **MySQL for data extraction and analysis** and **Tableau for interactive data visualization**, transforming raw sales data into meaningful business insights.

## 🎯 Business Problem

AtliQ Hardware was facing several business challenges:

- Declining sales performance across different markets.
- Difficulty tracking sales trends and revenue performance.
- Limited visibility into customer and product performance.
- Challenges in identifying high-performing and low-performing markets.
- Dependence on manually analyzing large volumes of sales data.

**Objective:** Develop a data-driven solution that helps management understand sales performance and make informed business decisions.

## 🎯 Project Objectives

- Analyze historical sales transaction data.
- Identify revenue trends across different markets.
- Evaluate customer and product performance.
- Analyze sales distribution across geographical regions.
- Use SQL queries to extract meaningful business insights.
- Develop an interactive Tableau dashboard.
- Support strategic decision-making through data visualization.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| MySQL | Database management and querying |
| SQL | Data extraction, transformation, and analysis |
| Tableau | Interactive dashboards and visualization |
| Tableau Desktop | Dashboard development |
| Git & GitHub | Version control and project management |

## 🔄 Project Workflow

```mermaid
flowchart TD
    A["Raw Sales Data"] --> B["MySQL Database"]
    B --> C["SQL Data Analysis"]
    C --> D["Data Preparation"]
    D --> E["Tableau"]
    E --> F["Interactive Dashboard"]
    F --> G["Business Insights & Decisions"]

    style A fill:#4472C4,color:#fff
    style B fill:#00758F,color:#fff
    style C fill:#00758F,color:#fff
    style E fill:#E97627,color:#fff
    style F fill:#E97627,color:#fff
    style G fill:#218838,color:#fff
```

## 🗄️ Database & SQL Analysis

MySQL was used to explore and analyze the sales database.

The SQL scripts included in this repository are:

- `database1.sql`
- `database2.sql`

The analysis focuses on exploring sales transactions and extracting information required for business reporting.

### Key Areas of SQL Analysis

1. **Sales Performance Analysis**
   - Analyze overall sales performance.
   - Identify revenue trends.
   - Compare sales across different periods.

2. **Customer Analysis**
   - Explore customer-level sales performance.
   - Identify valuable customers.
   - Understand customer contribution to revenue.

3. **Product Analysis**
   - Analyze product-wise sales.
   - Identify top-performing products.
   - Understand product contribution to overall sales.

4. **Market Analysis**
   - Compare sales performance across markets.
   - Identify high-performing geographical regions.
   - Evaluate market-level revenue contribution.

## 📊 Tableau Dashboard

The Tableau workbook is available in this repository:

`Sales.twb`

The dashboard is designed to convert sales data into interactive visual reports that make business performance easier to understand.

### Dashboard Analysis Areas

- Overall sales performance.
- Revenue trends.
- Market-wise sales performance.
- Customer contribution.
- Product performance.
- Business performance comparisons.

**Note:** The Tableau workbook requires the corresponding data source and connection configuration to display the dashboard correctly.

## 📂 Repository Structure

```text
sales-insight/
│
├── Sales.twb
│
├── database1.sql
│
├── database2.sql
│
└── README.md
```

## 🚀 How to Run This Project

### Prerequisites

Install the following tools:

- MySQL Server
- MySQL Workbench
- Tableau Desktop
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/axitmeena/sales-insight.git
```

Navigate to the project directory:

```bash
cd sales-insight
```

### Step 2: Set Up the Database

Open MySQL Workbench and connect to your MySQL Server.

Execute the SQL files:

```text
database1.sql
database2.sql
```

Run the scripts in the appropriate order based on their database dependencies.

### Step 3: Connect Tableau to MySQL

1. Open Tableau Desktop.
2. Select MySQL from the Connect panel.
3. Enter your MySQL server credentials.
4. Select the relevant database and tables.
5. Open the `Sales.twb` workbook.
6. Configure the data connection if required.

### Step 4: Explore the Dashboard

Once the data source is connected, explore the available visualizations and analyze sales performance across different business dimensions.

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

- SQL-based data analysis.
- MySQL database management.
- Writing analytical SQL queries.
- Business Intelligence concepts.
- Tableau dashboard development.
- Sales and revenue analysis.
- Customer and product performance analysis.
- Data visualization and storytelling.
- Converting business problems into analytical solutions.

## 🔮 Future Enhancements

- Add advanced sales forecasting.
- Develop more detailed customer segmentation.
- Introduce year-over-year revenue comparisons.
- Implement additional interactive Tableau filters.
- Integrate automated data refresh.
- Expand KPI-based business performance monitoring.

## 👨‍💻 Author

**Axit Meena**

Aspiring Data Analyst | SQL Developer | Business Intelligence Enthusiast

- **GitHub:** [@axitmeena](https://github.com/axitmeena)
- **Project:** [Sales Insights – GitHub Repository](https://github.com/axitmeena/sales-insight)

---

<p align="center">
  ⭐ If you find this project interesting, don't forget to star the repository!
  <br/><br/>
  <b>Turning Data into Insights, and Insights into Decisions. 🚀</b>
</p>
