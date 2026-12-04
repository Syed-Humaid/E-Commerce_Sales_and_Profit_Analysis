[README.md](https://github.com/user-attachments/files/35867242/README.md)
# Sales & Operations Dashboard (Power BI)

An interactive Power BI dashboard that analyzes **$12.64M in sales** and **$1.47M in profit** (11.61% margin) across 25.7K orders from 2012 to 2015. It covers product categories, markets, customers and shipping performance. A PowerPoint deck summarizes the key insights and recommendations.

> A learning project built while studying Power BI with Full Stack Academy.

---

## Dashboard Pages

| Page | What it shows |
|---|---|
| **Executive Overview – 1** | Sales mix by category, sub-category, market and region, plus profit by sub-category |
| **Executive Overview – 2** | 2014 vs 2015 KPIs and the monthly sales and profit trend |
| **Product & Profitability** | Top products, profit by sub-category, profit vs discount, margin by region |
| **Customer & Market** | Segments, top customers, market performance, category × region heatmap |
| **Shipping & Operations** | Delay by ship mode and market, shipping cost, order priority |

**Interactive filters:** Year, Segment, Market and Category.

### Screenshots

<!-- Update these paths to match where you save the images in the repo -->
| | |
|---|---|
| ![Executive Overview 1](images/executive-overview-1.png) | ![Executive Overview 2](images/executive-overview-2.png) |
| ![Product & Profitability](images/product-profitability.png) | ![Customer & Market](images/customer-market.png) |
| ![Shipping & Operations](images/shipping-operations.png) | |

---

## Key Insights

- **Growth:** 2015 sales rose 26.1% to $4.30M and profit rose 23.9% to $504K, but margin eased slightly (11.9% to 11.7%).
- **Categories:** Technology leads with 37.5% of sales and 45% of profit. Furniture earns only a 6.9% margin because **Tables lose $64K**.
- **Markets:** Asia Pacific is the largest market ($4.04M) but has the lowest margin among the big markets (9.97% vs Europe's 13.68%).
- **Discounts:** Average profit turns negative beyond roughly a 20% discount.
- **Regions:** Western Asia, Western Africa and Central Asia are loss-making (margins of −17% to −38%).
- **Shipping:** Delays depend on ship mode, not geography. Standard Class averages a 5.0-day delay, and Same Day averages about 0.
- **Customers:** The top 10 customers account for only 2.7% of sales, so concentration risk is low.

The full analysis with charts and recommendations is in the presentation below.

---

## Presentation

📄 [`Sales_Operations_Dashboard_Analysis.pptx`](Sales_Operations_Dashboard_Analysis.pptx): a 16-slide deck covering category, market, region, product, discount, customer and shipping analysis, with recommendations and data notes.

---

## Skills Demonstrated

- Data cleaning and transformation
- Data modelling and table relationships
- DAX measures and KPIs
- Interactive dashboard design (slicers, drill-downs, navigation buttons)
- Turning data into business insights and recommendations

---

## Tools

- **Power BI Desktop** for the dashboard
- **PowerPoint** for the insights deck

---

## Repository Structure

```
├── Sales_Operations_Dashboard_Analysis.pptx   # Insights presentation
├── <your-report-file>.pbix                    # Power BI report
├── images/                                    # Dashboard screenshots
└── README.md
```

<!-- Replace <your-report-file>.pbix with the actual file name, or remove the line if you are not uploading it. -->

---

## How to Use

1. Download or clone this repository.
2. Open the `.pbix` file in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. Use the page buttons at the top to navigate and the slicers to filter by year, segment, market and category.

---

## Notes

- Figures in the presentation come from the dashboard. Values marked "≈" were read visually from charts.
- Shipping cost is shown without a currency in the dashboard.

---

## Acknowledgements

Thanks to **Syed Adeeb** for his guidance and support, and to **Full Stack Academy** for the platform and learning environment.

---

`#PowerBI` `#DataAnalytics` `#DataVisualization` `#BusinessIntelligence` `#FullStackAcademy`
