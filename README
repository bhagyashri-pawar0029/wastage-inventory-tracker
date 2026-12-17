# Wastage & Inventory Tracker

Tracks daily stock, fruit wastage and storage temperature for 5 products across 4 warehouses (July-December 2025).

**Live dashboard:** https://bhagyashri-pawar0029.github.io/wastage-inventory-tracker/

![Dashboard overview](screenshots/01-overview.png)

## Questions it answers
- Which warehouse and product waste the most?
- How much money is lost to wastage?
- What are the biggest causes of waste?
- Which products need reordering soon?
- Is storage temperature drifting from the ideal?

## What I did in Power BI
- **Power Query:** trimmed text, filled blank waste reasons with "No major waste", and added `Waste_Value_INR`, `Ideal_Temp_C` and `Temp_Breach`.
- **Date table and model:** built a calendar table and linked it to the inventory data.
- **DAX measures:** Total Wasted Kg, Waste Value INR, Waste %, Closing Stock, Avg Daily Dispatch, Days of Cover, Reorder Flag, Breach Count, Breach %.
- **Visuals:** KPI cards, waste by warehouse, money lost by product, waste reasons, temperature trend, reorder table.

![Power Query steps](screenshots/02-power-query-steps.png)

## Rules I used
- `Waste %` = wasted kg / (opening stock + received kg)
- `Days of Cover` = closing stock on the last day / average daily dispatch
- **Reorder** when stock covers fewer than 5 days (my assumption for practice)
- **Temperature breach** when the reading is more than 2 C away from the product's ideal (Grapes 0, Pomegranate 6, Banana 13, Mango 12, Onion 2)

## Live tracking
The web page reads `data/inventory_clean.csv` when it opens and again every 60 seconds. Add rows to the CSV on GitHub and the dashboard updates after GitHub Pages rebuilds (1-2 minutes).

## Key insights
1. [Warehouse with the highest waste, with its number]
2. [Product with the highest money lost]
3. [Number of products that need reordering]

## Data note
Synthetic practice dataset, not real company data.

## Tools
Power BI, Power Query, DAX, HTML, JavaScript, Chart.js, GitHub Pages. The web page was built with AI assistance (Claude).

**Author:** Bhagyashri Satish Pawar, B.Voc. Agri Business Management
