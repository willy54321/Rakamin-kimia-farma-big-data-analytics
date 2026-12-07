# Kimia Farma Performance Analytics (2020–2023)

---

## 👤 Author
- **Nama:** Willy Galuh P
- **Program:** Rakamin Academy x Kimia Farma Big Data Analytics Virtual Internship Program

---

## 📌 Project Overview
This project is part of the **Rakamin Academy x Kimia Farma Big Data Analytics Virtual Internship Program**. The goal is to evaluate Kimia Farma's business performance from 2020 to 2023 using Google BigQuery and Google Data Studio.

---

## 📂 Dataset
Four datasets were provided and imported into Google BigQuery:

| Table | Description |
| :--- | :--- |
kf_final_transaction | data transaksi & rating transaksi
kf_inventory | ketersediaan stok produk per cabang
kf_kantor_cabang | informasi cabang, kota, provinsi, & rating cabang
kf_product | detail produk & harga

---

## 📊 Dashboard
🔗 [[Kimia Farma Performance Analytics Dashboard](https://datastudio.google.com/reporting/ac943487-c6b0-4976-957a-1467e6eeba55)

## Link Video Presentasi
🔗 https://drive.google.com/file/d/12A4NyB8HApNqpuzwBtZn11FqDJHyr_Pk/view?usp=sharing

---

## 📈 Key Findings
Total transactions: 672.5K across 2020–2023
Total profit: Rp 91.2M
Total revenue: Rp 321,2 M
West Java province holds the top ranking in terms of revenue and number of transactions.
Revenue peaked in 2022 and slightly declined in 2023
79.9% of profit comes from products priced above Rp 500K

---

## 📈 Summary
1. **Centralized Data Consolidation:** Four source tables in BigQuery (kf_final_transaction, kf_inventory, kf_kantor_cabang, and kf_product) were integrated into an analysis table (tabel_analisa) using CTE and (LEFT JOIN) operations, incorporating tiered profit margin rules (10% - 30%) as well as calculations for (nett_sales) and (nett_profit).
2. **Relatively Stable Revenue Trend:** Annual revenue has hovered between IDR 80.04 billion and IDR 80.58 billion (peaking in 2022, with a slight decline in 2023), following a quarterly pattern that tends to be stronger in the second half of the year (Q3 - Q4) compared to the beginning of the year (Q1).
3. **Dominance of High-Priced Products:** The price segment of ≥ IDR 500K accounts for 79.9% of total profit, followed by the IDR 300K - 500K range (15.6%); consequently, profitability is heavily dependent on high-value products.
4. **Regional Concentration & Branch Satisfaction:** West Java leads by a significant margin in both revenue (IDR 94.9 million) and transaction volume (795,000), while other regions such as the Special Region of Yogyakarta continue to make a tangible contribution to profit (IDR 1.16 million, as shown in the tooltip). Furthermore, cities including Balikpapan, Sibolga, Ambon, Padang, and Tasikmalaya have recorded solid transaction ratings per branch.

---

## 💡 Recommendations
1. **Maintain Stock Availability & Promote High-Tier Products:** Prioritize inventory control and bundling/promotional programs for products priced at ≥ IDR 300K (especially those ≥ IDR 500K), as these are the primary drivers of profit.
2. **Optimize Early-Year Strategy (Q1):** Prepare seasonal campaigns, health focused promotions, or operational efficiency initiatives for Q1 to balance out performance, which typically tends to be slower during this period compared to Q3–Q4.
3. **Sustain Dominance in West Java & Develop High-Potential Regions:** Protect market share and ensure a smooth supply chain in West Java key hub for revenue and transactions while replicating the service practices of top-rated branches (such as those in Ambon, Balikpapan, and other leading cities) across lower-rated branches.
4. **Continuous Monitoring via Dashboards:** Regularly utilize Looker Studio dashboards to track profit shifts across provinces, the impact of discounts on margins, and the performance of priority branches.

---

## 🛠️ Tools
- **Google BigQuery** : Data storage and SQL querying
- **Data Studio** : Interactive dashboard visualization
- **GitHub** : Version control and project documentation
