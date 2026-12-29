# FedEx Logistics: Delivery and Cost Analysis (EDA)

**Author:** Pralhad Jitendra Rajbhar

## Objective
Find what is linked with late deliveries and high logistics cost in FedEx supply chain records.

## Files
- `FedEx_EDA_Pralhad.ipynb`: cleaning, 15 charts, insights and conclusion
- `SCMS_Delivery_History_Dataset.csv`: 10,324 rows, 33 columns (add this file to the repository)
- `requirements.txt`: Python libraries

## How to run
- **Google Colab:** open the notebook, upload the CSV, then choose Runtime > Run all.
- **Local:** `pip install -r requirements.txt notebook`, keep the CSV in the same folder, then run `jupyter notebook`.

## Key findings
- 11.5% of line items were late (median delay of late items: 12 days).
- Late rate: From RDC 17.2%, Direct Drop 5.3%.
- Late rate: Ocean 17.5%, Truck 16.1%, Air Charter 11.5%, Air 9.6%.
- Highest among countries with 100+ records: Congo DRC, Mozambique, Zambia.
- Insurance follows line item value more closely than weight.

## Limitations
These are associations, not proof of cause. Many weight and freight values are not recorded as numbers, and missing insurance values were estimated.
