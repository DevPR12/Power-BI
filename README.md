# 📊 Hotel Booking Analytics: Power BI Dashboard

An interactive **Power BI** dashboard for a hotel ("Velora Hotel") that turns raw booking data into decisions: how many guests book, how far ahead, on which days, through which loyalty tier, and how much revenue it brings in.

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-measures-blue?style=flat-square)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-green?style=flat-square)

![Dashboard preview](assets/dashboard.png)

## 📈 KPIs at a glance

| KPI | Value |
|---|---|
| Booking count | **5K** |
| Cancellation rate | **28.7%** |
| Total revenue | **$1M** |
| Total room nights | **9K** |
| Average room rate | **$147.8** |

## 🔍 Visuals and what they answer

| Visual | Business question |
|---|---|
| Booking count by stay date (line) | When are the peaks and dips? Bookings spike in early October 2024 |
| Booking count by day name (bar) | Which weekdays fill up? Thursday and Friday lead |
| Bookings by lead time (column) | How far ahead do guests book? Most book **less than a week** before arrival |
| Bookings by loyalty level (bar) | Which tiers matter? Non-members dominate, so there's room to grow the loyalty programme |
| Loyalty level × booking channel (matrix) | Which channels does each tier use (app, at the hotel, connected wholesale)? |
| Stay-date slicer | Filter every visual to any date range |

The side navigation links to further report pages: **Room report**, **Occupancy** and **F&B report**.

## 🛠️ Built with

- **Power BI Desktop** for data modelling and report design
- **Power Query** for cleaning and transforming the booking data
- **DAX** for measures such as cancellation % and average room rate
- Slicers, drill-through and tooltips for interactivity

## 📄 Documentation

A full written report covering objectives, features, insights and benefits is in [`Traditional_PowerBI_Report.txt`](Traditional_PowerBI_Report.txt).

## 📄 License

[MIT](LICENSE) © Devashish Rahate
