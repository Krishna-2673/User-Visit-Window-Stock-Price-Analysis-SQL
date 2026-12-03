# 📈 User Visit Window Stock Price Analysis SQL Project

An analytical SQL case study connecting user visit intervals (`UserVisits`) and market price records (`stockprices`) alongside domain queries covering payment share, patient risk scoring, delivery SLAs, salary ranking, workforce gender mix, and cricket player milestones.

---

## 📌 Executive Summary & Key Insights

- **Visit-to-Market Windowing:** Uses `LEAD()` window functions to define visit intervals (`visit_date` to `next_visit`, defaulting to `'2021-01-01'`) and measures visit day gaps (`DATEDIFF`) as well as stock price movement across user visit windows.
- **Monthly OHLC Extremes:** Ranks opening prices (`openprice`) per stock `ticker` and month-year using `ROW_NUMBER()` to isolate monthly highs and lows.
- **Payments & Risk Scoring:** Computes 2024 `PayPal` share of total `TransactionAmount` and aggregates `CBC`, `RBC`, and `LBH` test scores into `High`, `Medium`, and `Low` risk bands.
- **Operations, HR & Sports Metrics:** Measures delayed delivery counts per partner via `TIMESTAMPDIFF`, extracts third-highest salary levels, calculates gender percentage shares, and filters cricket players with at least two 50-plus scores and zero ducks.

---

## 🛠️ Tech Stack & Analytical Workflow

- **Database & Querying:** SQL (MySQL-style syntax) using Common Table Expressions (`WITH`), window functions (`LEAD`, `ROW_NUMBER`), conditional aggregations (`SUM(CASE WHEN ...)`), date/time functions (`DATEDIFF`, `TIMESTAMPDIFF`, `YEAR`, `DATE_FORMAT`), and joins.
- **User Visit & Stock Market Analysis:** Builds visit intervals per `user_id`, computes maximum inter-visit gaps, extracts monthly high/low open prices, and maps stock prices across visit windows.
- **Cross-Domain Business Queries:** Covers transaction share percentages, clinical test risk tiers, delivery SLA delays, salary tiers, gender distribution, and player milestone filtering.

---

## 📈 Step-by-Step Questions & SQL Queries

### 1. User Visit & Stock Price Analysis

- **Q1 — Maximum Days Between Consecutive User Visits (`UserVisits`):** Find the maximum number of days between consecutive visits for each `user_id`, treating `'2021-01-01'` as the next visit date when no later visit exists.
  ```sql
  WITH VisitGaps AS (
      SELECT 
          user_id,
          visit_date,
          LEAD(visit_date, 1, '2021-01-01') OVER (PARTITION BY user_id ORDER BY visit_date) AS next_visit,
          DATEDIFF(LEAD(visit_date, 1, '2021-01-01') OVER (PARTITION BY user_id ORDER BY visit_date), visit_date) AS gap_days
      FROM UserVisits
  ),
  RankedGaps AS (
      SELECT 
          user_id,
          MAX(gap_days) AS max_gap
      FROM VisitGaps
      GROUP BY user_id
  )
  SELECT * FROM RankedGaps 
  ORDER BY user_id;
  ```

- **Q2 — Monthly Highest and Lowest Open Prices (`stockprices`):** Find, for each stock `ticker` and month-year, the highest and lowest opening prices (`openprice`). *(Note: In MySQL, use `DATE_FORMAT(CAST(stock_date AS DATE), '%b-%Y')` rather than `FORMAT(..., 'MMM-yyyy')`.)*
  ```sql
  WITH highest_prices AS (
      SELECT
          ticker,
          DATE_FORMAT(CAST(stock_date AS DATE), '%b-%Y') AS month_year,
          openprice AS highest_openprice,
          ROW_NUMBER() OVER (PARTITION BY ticker, DATE_FORMAT(CAST(stock_date AS DATE), '%b-%Y') 
                             ORDER BY openprice DESC) AS desc_rnk
      FROM stockprices
  ),
  lowest_prices AS (
      SELECT
          ticker,
          DATE_FORMAT(CAST(stock_date AS DATE), '%b-%Y') AS month_year,
          openprice AS lowest_openprice,
          ROW_NUMBER() OVER (PARTITION BY ticker, DATE_FORMAT(CAST(stock_date AS DATE), '%b-%Y') 
                             ORDER BY openprice ASC) AS asc_rnk
      FROM stockprices
  )
  SELECT 
      h.ticker,
      h.month_year,
      h.highest_openprice,
      l.lowest_openprice
  FROM highest_prices h
  INNER JOIN lowest_prices l
      ON h.ticker = l.ticker AND h.month_year = l.month_year
  WHERE h.desc_rnk = 1 AND l.asc_rnk = 1
  ORDER BY h.ticker, h.month_year;
  ```

- **Q3 — Stock Price Range Across User Visit Windows (`UserVisits` & `stockprices`):** For each user's visit window (`visit_date` up to `next_visit`, defaulting to `'2021-01-01'`) and each stock `ticker`, retrieve the highest and lowest opening and closing prices during that window.
  ```sql
  WITH VisitWindows AS (
      SELECT
          user_id,
          visit_date,
          LEAD(visit_date, 1, '2021-01-01') OVER (
              PARTITION BY user_id
              ORDER BY visit_date
          ) AS next_visit
      FROM UserVisits
  )
  SELECT
      vw.user_id,
      vw.visit_date,
      vw.next_visit,
      sp.ticker,
      MAX(sp.openprice) AS max_open_in_window,
      MIN(sp.openprice) AS min_open_in_window,
      MAX(sp.closeprice) AS max_close_in_window,
      MIN(sp.closeprice) AS min_close_in_window
  FROM VisitWindows vw
  JOIN stockprices sp
      ON CAST(sp.stock_date AS DATE) >= vw.visit_date
     AND CAST(sp.stock_date AS DATE) < vw.next_visit
  GROUP BY
      vw.user_id,
      vw.visit_date,
      vw.next_visit,
      sp.ticker
  ORDER BY
      vw.user_id,
      vw.visit_date,
      sp.ticker;
  ```

### 2. Payments & Patient Risk Scoring

- **Q4 — 2024 PayPal Transaction Volume Share (`Transactions`):** Calculate the percentage of total transaction volume in `2024` processed via `PayPal`, rounded to 2 decimal places.
  ```sql
  WITH paypal_transactions_2024 AS (
      SELECT
          SUM(TransactionAmount) AS PaypalTotal
      FROM Transactions
      WHERE YEAR(TransactionDate) = 2024
      AND PaymentMethod = 'PayPal'
  ),
  total_transactions_2024 AS (
      SELECT
          SUM(TransactionAmount) AS TotalAmount
      FROM Transactions
      WHERE YEAR(TransactionDate) = 2024
  )
  SELECT 
      ROUND(
          (PaypalTotal / TotalAmount) * 100,
          2
      ) AS PaypalPercentage
  FROM paypal_transactions_2024, total_transactions_2024;
  ```

- **Q5 — Patient Risk Classification (`insurance` & `test`):** Compute each patient's combined score across `CBC`, `RBC`, and `LBH` tests and assign `High` (score greater than 20), `Medium` (score between 16 and 20), or `Low` otherwise.
  ```sql
  WITH risk_scores AS (
      SELECT
          t.Patient_id,
          i.Insurance_id,
          i.Insurance_Name,
          SUM(CASE WHEN t.Test_type = 'CBC' THEN t.Test_score ELSE 0 END) AS CBC,
          SUM(CASE WHEN t.Test_type = 'RBC' THEN t.Test_score ELSE 0 END) AS RBC,
          SUM(CASE WHEN t.Test_type = 'LBH' THEN t.Test_score ELSE 0 END) AS LBH
      FROM test t
      JOIN insurance i ON t.Patient_id = i.Patient_id
      GROUP BY t.Patient_id, i.Insurance_id, i.Insurance_Name
  )
  SELECT
      Patient_id,
      Insurance_id,
      Insurance_Name,
      CBC + RBC + LBH AS Total_Score,
      CASE
          WHEN (CBC + RBC + LBH) > 20 THEN 'High'
          WHEN (CBC + RBC + LBH) BETWEEN 16 AND 20 THEN 'Medium'
          ELSE 'Low'
      END AS Risk_Level
  FROM risk_scores;
  ```

### 3. Operations & Workforce Analytics

- **Q6 — Delayed Orders by Delivery Partner (`order_details`):** Count delayed orders for each delivery partner (`del_partner`) where actual delivery minutes (`TIMESTAMPDIFF(minute, order_time, deliver_time)`) exceed `predicted_time`.
  ```sql
  WITH cte AS (
      SELECT del_partner,
      TIMESTAMPDIFF(minute, order_time, deliver_time) AS actual_delivery_time,
      predicted_time
      FROM order_details
  ),
  cte_2 AS (
      SELECT del_partner,
      SUM(CASE WHEN actual_delivery_time > predicted_time THEN 1 END) AS delayed_orders_cnt,
      SUM(CASE WHEN actual_delivery_time <= predicted_time THEN 1 END) AS on_time_orders_cnt
      FROM cte
      GROUP BY del_partner
  )
  SELECT del_partner, delayed_orders_cnt
  FROM cte_2;
  ```

- **Q7 — Third Highest Salary (`Employees_records`):** Find the 3rd highest salary (`ThirdHighestSalary`) from `Employees_records`. *(Note: Select `MAX(Salary)` alone rather than pairing it with an ungrouped `EmployeeName`.)*
  ```sql
  SELECT MAX(Salary) AS ThirdHighestSalary
  FROM Employees_records
  WHERE Salary < (
      SELECT MAX(Salary)
      FROM Employees_records
      WHERE Salary < (SELECT MAX(Salary) FROM Employees_records)
  );
  ```

- **Q8 — Gender Distribution Percentage (`employ`):** Calculate the percentage share of each `gender` in the `employ` table.
  ```sql
  SELECT
      gender,
      COUNT(*) * 100.0 / (SELECT COUNT(*) FROM employ) AS gender_percentage
  FROM employ
  GROUP BY gender;
  ```

### 4. Cricket Player Performance & Milestones

- **Q9a — Player Match Summary (`matches` & `players`):** Return each player's name, total runs scored, matches played, count of matches scoring more than 50 runs, and a flag (`Yes`/`No`) indicating whether they scored more than 50 runs in at least one match.
  ```sql
  WITH player_stats AS (
      SELECT 
          p.name AS player_name,
          SUM(m.runs_scored) AS total_runs,
          COUNT(m.match_id) AS matches_played,
          SUM(CASE WHEN m.runs_scored > 50 THEN 1 ELSE 0 END) AS matches_with_50_or_more
      FROM matches m
      INNER JOIN players p ON m.player_id = p.id
      GROUP BY p.name
  )
  SELECT 
      player_name,
      total_runs,
      matches_played,
      matches_with_50_or_more,
      CASE 
          WHEN matches_with_50_or_more > 0 THEN 'Yes'
          ELSE 'No'
      END AS scored_more_than_50_in_any_match
  FROM player_stats;
  ```

- **Q9b — Players With Two-Plus 50+ Scores and Zero Ducks (`matches` & `players`):** Return the names and total runs of players who scored more than 50 runs in at least 2 matches and recorded zero ducks (`runs_scored = 0`).
  ```sql
  WITH cte AS (
      SELECT name,
      SUM(runs_scored) AS total_runs,
      COUNT(CASE WHEN runs_scored > 50 THEN 1 END) AS fifty_plus_count,
      COUNT(CASE WHEN runs_scored = 0 THEN 1 END) AS total_duck
      FROM matches AS t1
      INNER JOIN players AS t2
      ON t1.player_id = t2.id
      GROUP BY name
  )
  SELECT name, total_runs
  FROM cte
  WHERE fifty_plus_count >= 2 AND total_duck = 0;
  ```

---

## 📋 Conclusion

This SQL project combines **User Visit Window Stock Price Analysis** with applied queries across payments, healthcare risk tiers, delivery delays, compensation, workforce demographics, and player statistics. Using CTEs, window functions, and conditional aggregation turns raw relational tables into clear operational and analytical outputs.
