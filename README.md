# 🏏 TATA IPL Comprehensive Analytics Dashboard

An end-to-end interactive Power BI dashboard analyzing multi-season TATA IPL team performance, match outcomes, venue statistics, player records, and 2024 auction data.

## 📊 Dashboard Preview
![IPL Dashboard Preview](Screenshot%202026-12-13%20190327.png)

## 🎯 Project Overview
This project transforms raw ball-by-ball, match, and auction datasets into an interactive reporting suite designed for sports analytics. It enables users to explore historical trends across seasons, compare team dominance, evaluate venue scoring patterns, and track IPL auction spending.

## 🗂️ Data Architecture
The data is structured using a clean **Star Schema** stored in optimized `.parquet` and `.csv` formats:
* **Fact Tables:**
  * `fct_matches.parquet` – Match-level results, toss decisions, and winners.
  * `fct_deliveries.parquet` – Ball-by-ball scoring, boundaries, and dismissal details.
* **Dimension Tables:**
  * `dim_players.parquet`, `dim_teams.parquet`, `dim_venues.parquet` – Standardized player, franchise, and stadium metadata.
* **Aggregated Data Marts & Auction Data:**
  * `mart_batter_season_stats.parquet` & `mart_batter_match_stats.parquet`
  * `mart_bowler_season_stats.parquet` & `mart_bowler_match_stats.parquet`
  * `auction_all_years.parquet` & `IPL 2024 SOLD PLAYER DATA ANALYSIS.csv`

## 🛠️ Tools & Technologies
* **Power BI Desktop:** Data modeling, DAX measures, and interactive dashboard design.
* **Power Query:** ETL, data cleaning, and appending historical and 2024 auction datasets.
* **Parquet / CSV:** High-performance columnar storage for fast data loading.

## 💡 Key Dashboard Pages & Features
* **Tournament Overview:** Multi-season champions, most dominant teams, boundary trends, and toss impact analysis.
* **Batting & Bowling Analytics:** Season-by-season and match-level performance metrics, including strike rates, economy rates, and dot-ball percentages.
* **Venue & Match Insights:** First-innings vs. second-innings scoring comparisons and stadium-level win rates.
* **IPL Auction Tracker:** Player valuation breakdowns by role, franchise spending, and Indian vs. Overseas player comparisons.

## 🚀 How to Use
1. Download the `complete ipl analysis.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Use the interactive slicers (Season, Team, Venue, Match Phase) to filter and explore the visuals.
