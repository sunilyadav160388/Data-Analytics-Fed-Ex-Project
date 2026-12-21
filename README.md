# FedEx Logistics: Supply Chain Delivery Performance (SCMS) - EDA

Exploratory data analysis of 10,324 health-commodity shipments (2006-2015) to find out **what drives on-time delivery and freight/insurance cost**, and where the supply chain should be improved.

## Business Objective

Raise the on-time delivery rate (currently **88.5%**) while controlling freight and insurance cost. The analysis answers six questions from the project brief:

1. Are shipments managed by specific teams (e.g. PMO - US) more likely to be on time?
2. Does the shipment mode influence the likelihood of meeting the scheduled delivery date?
3. Do shipments to certain countries experience more delays?
4. Is delivery performance different based on the time between PO sent to vendor and the scheduled delivery date?
5. Does the INCO term impact vendor delivery performance?
6. Are heavier shipments more likely to have higher insurance cost?

## Repository Contents

| File | Description |
|---|---|
| `FedEx_SCMS_EDA_Project.ipynb` | Main Colab/Jupyter notebook with full EDA, 23 charts, statistical tests and recommendations |
| `FedEx_SCMS_EDA_Presentation.pptx` | 13-slide presentation of the findings |
| `Video_Presentation_Script.md` | Script for the video walkthrough |
| `SCMS_Delivery_History_Dataset.csv` | Dataset (10,324 rows, 33 columns) |

## Dataset

Each row is one line item of a shipment: purchase order details, fulfilment route (Direct Drop / From RDC), vendor INCO term, shipment mode, scheduled and actual delivery dates, product details, quantity, value, weight, freight cost and insurance cost, for 43 destination countries.

## Methodology

1. **Know the data**: head/tail, shape, info, duplicates (none), missing values, data dictionary.
2. **Data wrangling**
   - Converted 5 date columns; text placeholders such as *Pre-PQ Process*, *Date Not Captured*, *N/A - From RDC* became missing dates.
   - 2,445 Weight/Freight cells held references like `See ASN-93 (ID#:1281)`; these were resolved by looking up the referenced row (about 2,300 weights and freight values recovered).
   - Shipment Mode (360 missing) set to *Unknown*, Dosage to *Not Applicable*, and 287 missing insurance values imputed from the median insurance rate per product group (flagged in `Insurance_Imputed`).
   - Weight/Freight that were genuinely billed elsewhere were left missing rather than invented.
   - Engineered features: `Delay_Days`, `On_Time`, `Delivery_Status` (early / on the day / late), `Lead_Time_Days`, `Year`, `Insurance_Rate_%`.
   - Outliers were reported with the IQR rule but kept; skew handled with log scales.
3. **Visualisation (23 charts)**: univariate, bivariate and multivariate, each with *why this chart*, *insight* and *business impact*.
4. **Statistical validation**: chi-square with Cramer's V, Mann-Whitney U, Spearman correlation, Kruskal-Wallis.
5. **Recommendations and conclusion.**

## Key Findings

- **88.5%** of shipments arrive on or before the scheduled date: 61.3% exactly on the day, 27.3% early, 11.5% late. Late shipments average 21.4 days late.
- **Fulfilment route is the biggest driver:** Direct Drop 94.7% on time vs From RDC 82.8%. RDC causes 927 of 1,186 late deliveries (78%) and is early 44.6% of the time, which suggests padded scheduled dates.
- **Shipment mode:** Air 90.4%, Air Charter 88.5%, Truck 83.9%, Ocean 82.5%. Truck and Ocean cost about 5x less per kg than Air (about $1.6-1.8 vs $9.35).
- **INCO terms:** CIP (99.6%) and FCA (99.0%) beat EXW (95.0%) and DDP (92.0%).
- **Countries:** Vietnam is best (99.1%); Congo DRC (75.1%), Mozambique (81.6%) and Zambia (84.2%) are the weakest large corridors. Weakest lanes are Truck routes into Rwanda, Mozambique and Tanzania.
- **Managing team** does not explain delays: PMO - US manages 99.4% of shipments.
- **Lead time:** delayed Direct Drop orders had a longer planned lead time (median 107 vs 92 days), but the relationship is weak.
- **Insurance** follows cargo value (Spearman 0.995, about 0.16% of value), not weight (0.675).
- **Trend:** on-time rate fell from about 98% (2007-2009) to 76.5% in 2011 as volume grew, then recovered unevenly.

## Recommendations

1. Recalibrate RDC scheduled dates and track both early and late deliveries.
2. Prefer FCA/CIP contracts; review DDP contracts and add delay penalties.
3. Target weak corridors and Truck lanes (DRC, Mozambique, Zambia, Rwanda, Tanzania).
4. Use Truck/Ocean for predictable, non-urgent heavy ARV volume with longer lead times and safety stock; keep Air for urgent orders and test kits.
5. Budget insurance by value (about 0.16%), not weight.
6. Monitor a dashboard: on-time %, early %, average days late, freight per kg by corridor and mode.

## How to Run

**Google Colab (recommended)**
1. Open `FedEx_SCMS_EDA_Project.ipynb` in Colab.
2. Run the cells in order; when prompted, upload `SCMS_Delivery_History_Dataset.csv`.

**Locally**
```bash
pip install pandas numpy matplotlib seaborn plotly scipy jupyter
jupyter notebook FedEx_SCMS_EDA_Project.ipynb
```
Keep the CSV in the same folder as the notebook.

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy.

## Limitations

- Data ends in 2015.
- Weight and freight values resolved from references are shipment-level and shared by all line items of that shipment.
- Three product groups, five INCO terms and many small countries have too few rows for reliable conclusions.
- The analysis shows association, not causation.

## Author

**<Your Name>** - <your email / LinkedIn>
