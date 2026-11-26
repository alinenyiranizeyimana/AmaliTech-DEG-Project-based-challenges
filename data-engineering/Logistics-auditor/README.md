# The "Last Mile" Logistics Auditor — Veridi Logistics

## A. Executive Summary

Across **96,470 delivered orders**, **6.8% arrived late** (3.9% more than 5 days late). The problem is **both regional and time-related**: the Northeast is late **12.7%** of the time vs 6.2% elsewhere (and still about 9% in normal months), and in the three worst months (Nov 2017, Feb 2018, Mar 2018, chosen because they were the worst, cause unknown) the late rate was **15.1% vs 4.5%** in all other months, in every region. The CEO's "over-promising" hunch is only partly right: **92% of orders beat the estimate** (median 12 days early), but the cushion is not adjusted per state, so in states like AL the typical promise (32 days) is shorter than what the slowest 10% of orders take (39 days). Lateness drives reviews: average score is **4.29 on time vs 2.99 late vs 1.74 super late**, and the drop shows up in all 21 states with enough reviews to compare. Most late orders (72%) follow an on-time seller hand-off, so seller delays are a smaller but real lever; the delay mostly happens after hand-off or in a too-short promise (the data does not identify carriers).

## B. Project Links

| Deliverable | Link |
|---|---|
| Notebook (GitHub) | [last_mile_logistics_audit.ipynb](https://github.com/alinenyiranizeyimana/AmaliTech-DEG-Project-based-challenges/blob/main/data-engineering/Logistics-auditor/last_mile_logistics_audit.ipynb) |
| Notebook HTML export (GitHub) | [View rendered with all charts](https://htmlpreview.github.io/?https://github.com/alinenyiranizeyimana/AmaliTech-DEG-Project-based-challenges/blob/main/data-engineering/Logistics-auditor/last_mile_logistics_audit.html) · [File on GitHub (download)](https://github.com/alinenyiranizeyimana/AmaliTech-DEG-Project-based-challenges/blob/main/data-engineering/Logistics-auditor/last_mile_logistics_audit.html) |
| Dashboard (Streamlit Community Cloud) | https://last-mile-logistics.streamlit.app/ |
| Presentation (slides) | [Presentation on Google Drive](https://drive.google.com/file/d/1ePC3HyDf-O6tGJhyx_dd7kwu9HRmPHAX/view?usp=sharing) |

## C. Technical Explanation

### Data cleaning
* **Joins without duplicate rows (Story 1).** The reviews table has 547 orders with more than one review, so a plain `orders` + `reviews` join grows from 99,441 to 99,992 rows. I keep the **latest review per order** and use **left joins** from orders. The notebook then checks that the master table has the same number of rows as orders and that `order_id` is unique.
* **Missing / undelivered orders (Story 2).** I only analyse orders with `order_status == 'delivered'` **and** a delivery date (96,470 orders). The 2,971 left out are counted by status in the notebook (shipped 1,107, canceled 625, unavailable 609, invoiced 314, processing 301, created 5, approved 2, and 8 "delivered" orders with no delivery date).
* **Dates, not timestamps.** The estimated date has no time (midnight) while the delivery has a time, so a parcel delivered at 3 pm on the promised day would count as late. `Days_Difference` compares dates only. (Checked separately: using raw timestamps gives about 8% late instead of 6.8%.)
* **Labels:** On Time = 0 or more days early; Late = 1 to 5 days late; Super Late = more than 5 days late.
* **Small states.** The state bar chart shows the number of orders next to each bar, because states like RR (41 orders) or AP (67) have very few. Category charts only use categories with 300+ orders. The review check by state only uses the 21 states with at least 30 late and 30 on-time reviews.
* **Translation gaps (Bonus).** The supplied translation file misses `pc_gamer` and `portateis_cozinha_e_preparadores_de_alimentos`, so I translated those two by hand. 610 products have no category and are labelled `unknown`. An order is counted once per category it contains.
* **Furniture vs electronics.** "Furniture" = the 6 categories with "furniture" in the name (8,327 orders). "Electronics" = 6 categories put together: `electronics`, `computers`, `computers_accessories`, `telephony`, `fixed_telephony`, `audio` (13,862 orders). Result: 7.2% vs 6.9% late. Using only the `electronics` category gives 7.6%, which leads to the same conclusion.
* **Geography.** State centers are the average coordinates from the geolocation file (points outside Brazil removed). The distribution hub is Sao Paulo, which has about 60% of the sellers. Across the 27 states, distance to the hub has almost no correlation with late % (Spearman 0.07): AM, AP and AC are further than any Northeast state and RO is about as far as CE and RN, yet all four have the lowest late rates.
* **Reproducibility.** Relative paths only, tested in an empty folder containing just the 8 CSV files. The map downloads Brazil's state borders from GitHub (needs internet); the saved HTML export already shows it.

### Candidate's Choice: seller hand-off vs delay after hand-off
**What:** each order's lead time is split into *before hand-off* (purchase → handed to the logistics partner, i.e. the seller's part) and *after hand-off* (hand-off → delivery). Orders handed over after the seller's `shipping_limit_date` are flagged, and a what-if estimates how many late orders would disappear if every seller met that deadline.

**Why it matters to the business:** "State X is late" does not say what to fix. If sellers hand over late, Veridi can use deadlines and penalties; if the delay happens after hand-off, the problem is in shipping or in a promise that is too short.

**Findings:** when the seller misses the deadline, an order is about 4× as likely to be late (20.9% vs 5.4%), but only 28% of late orders involve a late seller; if every seller met its deadline, about **12% of late orders (760)** would disappear (roughly 11–13% depending on how partial days are rounded). In the worst Northeast states, only 14–22% of late orders involve a late seller, so the delay mostly happens after hand-off or in a too-short promise. The dataset has no carrier field, so it cannot say which carrier. The recommended next step is to get carrier and tracking data for those states.

## D. The Streamlit dashboard

`app.py` is a Streamlit dashboard with a region filter and a purchase-month filter in the sidebar, and KPI cards on top (orders, late %, super late %, promised vs actual days, review on time vs late).

| Tab | What it shows |
|---|---|
| Summary | The answer to the CEO's question, with numbers calculated from all the data |
| Delay (Story 2) | Distribution of `Days_Difference`, On Time / Late / Super Late counts, promised vs actual days by state |
| Where (Story 3) | Map and bar chart of late % by state, distance to the hub vs late %, region table, late % by month |
| Reviews (Story 4) | Average review and 1-star share by status, review score for each day of delay |
| Categories (Bonus) | Hardest and easiest product categories (English names), furniture vs electronics |
| Seller vs after hand-off | The extra analysis: seller hand-off deadline vs the time after hand-off |
| About | Method and limits |

The dashboard does **not** read the raw Olist files. It reads six small summary tables (about 400 KB in total) in `dashboard_data/`, created by section 8 of the notebook. Each table keeps sums and counts, so the percentages are recalculated correctly after filtering. The map uses `dashboard_data/brazil_states.geojson` (state borders from the open-source `click_that_hood` project, simplified to a small file).

**Run it on your computer**
```
pip install -r requirements.txt
streamlit run app.py
```

**Live dashboard:** https://last-mile-logistics.streamlit.app/ (hosted on Streamlit Community Cloud; if the app has been idle, it may take a few seconds to wake up).

### Limitations
* **No carrier information.** "After hand-off" time includes everything after the seller hands over; late orders spend longer there partly by definition (they took longer overall).
* **Spike months were chosen as the 3 worst months**, so their share of late orders (48% of lates in 22% of orders) is partly built in; the rate gap (15.1% vs 4.5%) is the better evidence. I do not know what happened in those months (Nov 2017 is Black Friday, but Feb and Mar are not an obvious retail peak).
* **Cushion vs late %** (Spearman −0.70) is partly built in, since late % is by definition the share of orders past the promise. The AL example above is better evidence than the correlation.
* Observational data: the review penalty is consistent across states and promise lengths, but it is not an experiment.
* `order_delivered_carrier_date` is one timestamp per order, so multi-seller orders use the latest seller deadline.

## Files you need to run the notebook (8 CSVs from Kaggle, same folder as the notebook)
`olist_orders_dataset.csv`, `olist_order_reviews_dataset.csv`, `olist_customers_dataset.csv`, `olist_products_dataset.csv`, `product_category_name_translation.csv`, and three that are not in the brief's list: `olist_order_items_dataset.csv`, `olist_sellers_dataset.csv`, `olist_geolocation_dataset.csv`. (`olist_order_payments_dataset.csv` is not used.)

## Repository contents
* `last_mile_logistics_audit.ipynb` — executed notebook (all outputs included)
* `last_mile_logistics_audit.html` — HTML export of the same notebook
* `app.py` — the Streamlit dashboard
* `dashboard_data/` — small tables (about 400 KB) that the dashboard reads, created by section 8 of the notebook. Commit this folder.
* `requirements.txt` — packages for the dashboard (what Streamlit Cloud installs)
* `requirements-notebook.txt` — packages for running the notebook locally
* `.gitignore`

**To run:** download the Olist dataset from Kaggle, put the CSVs next to the notebook, then run all cells.