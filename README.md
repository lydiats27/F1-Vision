# 🏎️ F1 VISION
### Formula 1 Performance Analytics | 2014–2024

<p align="center">
  <img src="https://img.shields.io/badge/Project-F1%20Vision-red?style=for-the-badge&logo=formula1&logoColor=white" />
  <img src="https://img.shields.io/badge/Tool-Power%20BI-yellow?style=for-the-badge&logo=powerbi" />
  <img src="https://img.shields.io/badge/Seasons-2014--2024-blue?style=for-the-badge" />
</p>

<p align="center">
  <b>Turning Formula 1 data into insights, comparisons and performance stories.</b>
</p>

<p align="center">
  <a href="#-dashboard-preview">📊 Dashboard</a> •
  <a href="#-key-features">✨ Features</a> •
  <a href="#-data-model">🗂️ Data Model</a> •
  <a href="#-technologies-used">🛠️ Technologies</a> •
  <a href="#-repository-structure">📁 Repository</a>
</p>

---

## 🏁 About the Project

**F1 Vision** is an interactive Formula 1 performance analytics project developed using Microsoft Power BI.

Covering the Formula 1 Hybrid Era from **2014 to 2024**, this project explores driver and constructor performance through interactive dashboards and analytical measures.

From championship trends to head-to-head comparisons, F1 Vision transforms historical racing data into meaningful visual insights.

## 📊 Dashboard Preview

The report contains five interactive dashboard pages:

| Dashboard | Description |
|---|---|
| 🏠 Home | Overall dashboard overview |
| 🏎️ Race Control | Race-related performance analysis |
| 👤 Driver Insights | Individual driver performance |
| ⚔️ Driver Comparison | Head-to-head driver analysis |
| 🏆 Constructor Comparison | Head-to-head constructor analysis |

📸 **Explore the dashboard screenshots:** [Open Screenshots](screenshots/)

💻 **Power BI report:** [View PBIX folder](powerbi/)

## ✨ Key Features

- 🏆 **Performance Analysis** – Explore wins, podiums and championship points.
- 👤 **Driver Insights** – Analyse individual driver performance.
- 🏎️ **Constructor Analytics** – Compare constructor performance.
- ⚔️ **Head-to-Head Comparisons** – Compare two drivers or constructors.
- 📈 **Interactive Visualisations** – Explore data using Power BI filters and interactions.
- 📅 **Season-Based Analysis** – Examine performance across 2014–2024.

## 🗂️ Data Model

The project uses a relational data model designed to support analysis across multiple dimensions.

**Dimension Tables**
- `Dim Season`
- `Dim Driver`
- `Dim Race`
- `Dim Constructor`

**Fact Tables**
- `Fact Results`
- `Fact Qualifying`

**Calculation and Comparison Tables**
- `Measures (2)`
- `Driver A`
- `Driver B`
- `Constructor A`
- `Constructor B`

📄 [Explore the Data Model](documentation/data_model.md)

📐 [Explore DAX Measures](documentation/dax_measures.md)

## 🛠️ Technologies Used

<p>
  <img src="https://img.shields.io/badge/Power%20BI-F1C40F?style=flat-square&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=flat-square" />
  <img src="https://img.shields.io/badge/DAX-0078D4?style=flat-square" />
  <img src="https://img.shields.io/badge/CSV-6C757D?style=flat-square" />
</p>

- Microsoft Power BI – Dashboard development.
- Power Query – Data cleaning and transformation.
- DAX – Measures and analytical calculations.
- CSV – Dataset format.

## 📂 Dataset and Source

The dataset was obtained from:

🔗 [Formula One Datasets – GitHub](https://github.com/muharsyad/formula-one-datasets)

The repository contains Formula 1 datasets sourced from the Ergast Developer API, including race results, qualifying results, drivers, constructors and seasons.

**Analysis period:** 2014–2024.

📄 [Read Dataset Documentation](data/README.md)

## 📁 Repository Structure

```text
F1-Vision/
│
├── 📂 data/
│   └── README.md
│
├── 📂 documentation/
│   ├── data_model.md
│   └── dax_measures.md
│
├── 📂 powerbi/
│   └── Formula1_DPI_Dashboard.pbix
│
├── 📂 screenshots/
│   └── Dashboard screenshots
│
└── README.md
```

## 🎯 Project Objectives

- Analyse historical Formula 1 performance.
- Identify driver and constructor performance trends.
- Build an interactive analytical report.
- Apply data modelling and transformation concepts.
- Communicate insights through visual storytelling.

## ⚠️ Scope and Limitations

- Covers the 2014–2024 seasons.
- Analysis depends on the completeness and accuracy of the original dataset.
- Focuses on historical analysis and visualisation.
- This is an independent educational project and is not affiliated with Formula 1.

## 🙌 Acknowledgements

Dataset: [muharsyad/formula-one-datasets](https://github.com/muharsyad/formula-one-datasets)

Original data source: Ergast Developer API.

---

<p align="center">
  <b>🏁 F1 VISION | DATA MEETS SPEED</b>
  <br/>
  <i>Exploring the numbers behind the racing.</i>
</p>
