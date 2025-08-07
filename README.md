# 🏥 Hospital Encounter Analytics Dashboard

A healthcare-focused data analytics project designed to analyze and visualize hospital encounters using SQL, PostgreSQL (via Supabase), and Metabase.

---

## 📌 Project Summary

This project leverages a simulated hospital Electronic Health Record (EHR) dataset provided by **Maven Analytics** to explore patterns in patient visits, insurance coverage, billing, demographics, and seasonal trends.

Using powerful SQL queries and interactive dashboards in **Metabase**, the goal is to uncover business insights that can help improve operational efficiency, patient care, and financial performance.

---

## 🛠 Tech Stack

- **PostgreSQL (Supabase):** Cloud-based database to host and query data
- **SQL:** Extensive use of CTEs, aggregations, window functions, and filters
- **Metabase:** Open-source BI tool for building dynamic, interactive dashboards

---

## 📊 Key Dashboards & Insights

The final Metabase dashboard is divided into **6 major tabs**, each focusing on a specific domain:

### 1. **Care Overview**
- KPIs on total encounters, avg. base cost, claim cost, and coverage %
- High-level summary of hospital activity

### 2. **Encounter Insights**
- Breakdown of encounter types (inpatient, emergency, outpatient, etc.)
- Trends by day of week, hour of day, and encounter durations

### 3. **Insurance Breakdown**
- Most-used payers and total payer coverage
- Payer-wise and encounter-type-wise billing patterns

### 4. **Cost Analysis**
- Avg. base cost, total claim cost, out-of-pocket expenses
- Insurance vs. out-of-pocket distribution

### 5. **Patient Demographics**
- Patient counts by gender, marital status, race, and city
- Readmission patterns

### 6. **Trend Analysis**
- Quarterly & monthly shifts in encounter cost, claim vs. coverage
- Hourly, daily, and seasonal trends across encounter classes



"# hospital-encounter-dashboard" 
