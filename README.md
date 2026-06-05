# Pizza Sales Performance Dashboard

An interactive data analytics dashboard designed to monitor revenue, track order counts, and evaluate performance trends across product lines. Built entirely in Excel utilizing advanced Pivot Tables, dynamic Slicers, and customized charts to deliver actionable retail insights.

---

## Dashboard Overview
<img width="1244" height="429" alt="PIZZA DASHBOARD 2" src="https://github.com/user-attachments/assets/c6750ef8-63a1-4015-8603-7829ba8ad616" />


The dashboard translates raw transactional logs into high-level business intelligence, structured around key performance indicators (KPIs) and operational metrics:

* **Executive KPIs:** Highlights core metrics at a glance, including **Total Sales ($8,436.00)**, **Total Orders (499)**, and **Total Quantity Sold (511)**.
* **Temporal Trends:** 
    * *Monthly Total Sales:* Breaks down seasonal performance showing revenue peaks in May ($832), June ($859), and August ($858).
    * *Total Orders Per Hour:* Maps customer purchasing behavior throughout the day, showing high-volume peaks around 12:00 PM and 5:00 PM, with a steep drop-off after 9:00 PM.
* **Product Segmentation:**
    * *Order by Pizza Category:* Analyzes volume share across types, showing **Classic (30%)** and **Veggie (24%)** leading, followed by **Supreme (19%)** and **Chicken (19%)**.
    * *Sales by Pizza Size:* Breaks down customer preferences by size, highlighting a strong market preference for **Large (40%)** and **Medium (30%)** pizzas, while **Extra Large (XL)** represents only **2%** of volume.
* **Product Performance Ranking:** A top-10 horizontal bar chart identifying **The Classic Deluxe Pizza** (459 sold) and **The Four Cheese Pizza** (433 sold) as the primary volume drivers.

---

## Features

- **Interactive Dynamic Filtering:** Embedded cross-filtering Slicers for `order_date` (Timeline/Quarters), `pizza_size`, and `pizza_category` allow for instant database querying directly from the UI.
- **Advanced Excel Functions:** Leverages optimized Pivot Tables, calculated items, and explicit timeline sorting.
- **Clean UI/UX Layout:** Features a cohesive sage-green aesthetic, unified typography, explicit numeric formatting, and structured container layouts to ensure readability.

---

## Getting Started

1. Clone this repository:
```bash
   git clone [https://github.com/your-username/pizza-sales-dashboard.git](https://github.com/your-username/pizza-sales-dashboard.git)
