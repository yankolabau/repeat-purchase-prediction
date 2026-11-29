# Repeat Purchase Prediction

## Project objective

This portfolio project answers a practical CRM question: on a given date, which existing customers are most likely to place another order during the next 30 days?

The retailer can contact only 10% of eligible customers. The project therefore ranks customers and evaluates **Precision@10%**, the share of actual repeat buyers among the contacted top 10%.

Two approaches are compared:

1. a recency baseline that contacts the most recent buyers first;
2. logistic regression using recency, frequency, and monetary value.

## Data source

The project uses [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online%2Bretail%2Bii), a two-year transaction dataset from a UK-based non-store retailer.

Citation: Chen, D. (2012). *Online Retail II*. UCI Machine Learning Repository. [https://doi.org/10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D).

The original workbook contains 1,067,371 transaction lines on two sheets. Its actual columns are:

`Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer ID`, and `Country`.

The dataset is licensed under CC BY 4.0. The data file is not included in this project. The notebook downloads the official UCI archive automatically when needed.

## Files

- `repeat_purchase_prediction.ipynb`: complete analysis, model, evaluation, and chart;
- `requirements.txt`: Python dependencies.

## How to run

Python 3.11 is recommended.

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install dependencies and start JupyterLab:

```bash
pip install -r requirements.txt
jupyter lab
```

Open `repeat_purchase_prediction.ipynb` and choose **Run All**. Run Jupyter from the project root so that the notebook can use the local `data/` directory.

If automatic download is blocked, download `online_retail_II.zip` from the [UCI dataset page](https://archive.ics.uci.edu/dataset/502/online%2Bretail%2Bii), extract it, and save the workbook as:

```text
data/raw/online_retail_II.xlsx
```

## Method

### Cleaning

Cleaning is performed sequentially and recorded in an audit table:

| Step | Rows removed | Rows remaining |
|---|---:|---:|
| Raw input | 0 | 1,067,371 |
| Exact duplicate rows | 34,335 | 1,033,036 |
| Missing customer ID | 235,151 | 797,885 |
| Canceled invoices | 18,390 | 779,495 |
| Invalid or missing dates | 0 | 779,495 |
| Non-positive or missing quantity | 0 | 779,495 |
| Non-positive or missing price | 70 | 779,425 |

Canceled invoices are identified by an invoice number beginning with `C`. A valid order must have a customer ID, a valid date, positive quantity, and positive price. Exact duplicate rows are removed before revenue is calculated.

Product lines are aggregated to 36,969 unique invoices. Each invoice is counted as one order, regardless of how many product rows it contains.

### Customer snapshots

For each snapshot date, only purchases before the snapshot are used to calculate:

- `recency_days`: days since the most recent purchase;
- `frequency_orders`: number of unique invoices;
- `monetary_value`: total valid purchase value in pounds sterling.

The target is 1 if the customer places at least one valid order in the interval `[snapshot date, snapshot date + 30 days)`, and 0 otherwise.

### Time split

Training uses monthly snapshots from March 1, 2010 through August 1, 2011. The final evaluation uses October 1, 2011.

The last training label window has an exclusive end of August 31, 2011, before the final test snapshot. The final test label window has an exclusive end of October 31, 2011 and is fully covered by the source data. This prevents future purchases from leaking into model features or training labels.

## Results

The final test contains 5,438 eligible customers. Using `floor(10% × 5,438)`, the retailer contacts 543 customers.

| Approach | Contacted customers | Repeat buyers contacted | Precision@10% | Lift vs overall repeat rate |
|---|---:|---:|---:|---:|
| Recency rule | 543 | 184 | 33.9% | 1.66x |
| Logistic regression | 543 | 311 | 57.3% | 2.81x |

The overall 30-day repeat rate in the final test is 20.4%. Logistic regression ranks substantially more repeat buyers in the limited contact group than the recency rule. Frequency contributes useful information beyond recent activity, while monetary value has only a small linear coefficient in this model.

The result is predictive, not causal. It identifies customers who are likely to buy, including customers who may buy without a message. Measuring the incremental effect of a campaign requires a randomized treatment/control experiment or an uplift model.

## Limitations

- The model uses only three aggregate features.
- The same customer can appear in multiple training snapshots, so training rows are not independent.
- The historical observation window grows over time.
- Cancellations and returns are excluded rather than matched to original purchases.
- Exact duplicate lines are assumed to be recording duplicates.
- The project uses one final temporal holdout and no hyperparameter tuning.
- The data is old and represents one UK retailer, which limits generalization.
- Precision@10% does not include contact cost, profit margin, probability calibration, or causal campaign lift.

## German CV description (Eigenprojekte)

**Repeat Purchase Prediction (Python, pandas, scikit-learn):** Entwicklung eines zeitbasierten Klassifikationsmodells auf 1,07 Mio. Transaktionszeilen des UCI-Online-Retail-II-Datensatzes. Erstellung von RFM-Merkmalen, Vermeidung von Data Leakage durch zeitliche Splits und Vergleich mit einer Recency-Baseline. Die logistische Regression erreichte im finalen Holdout 57,3 % Precision@10 % gegenüber 33,9 % der Baseline.

## Interview questions and answers

### 1. Why did you use a time-based split instead of a random split?

A random split could train the model on later customer behavior and test it on earlier behavior. That would not represent the real business process and could cause leakage. I trained on earlier snapshots, ensured that every training label window ended before the final prediction date, and evaluated once on a later holdout.

### 2. Why did you evaluate Precision@10% instead of accuracy?

The store can contact only 10% of customers, so the quality of that selected group is the relevant decision metric. Accuracy evaluates all customers at a classification threshold and does not directly answer how many contacted customers will buy. Precision@10% measures exactly that share.

### 3. Does a higher Precision@10% prove that the campaign will create more purchases?

No. The model predicts purchase propensity, not incremental campaign impact. Some high-propensity customers would buy without contact. To estimate causal lift, I would randomly assign eligible customers to treatment and control groups, measure incremental purchases or profit, and later consider uplift modeling.
