---
layout: post
title: "NVIDIA Kumo Tabular against SAP's open RPT model, on a laptop"
date: 2026-12-09
image: /assets/og/kumo-tabular-vs-sap-rpt-1-oss.png
---

In October NVIDIA released Kumo Tabular, an open tabular foundation model. It works like SAP-RPT-1: you give it rows with a known result as context, and it predicts the missing value of the other rows. There is no training step.

SAP also has an open model of this type, sap-rpt-1-oss. I ran the two on the same three tables.

The short version:

- Kumo Tabular was ahead on the three tables. The difference is clear on one table and small on the other two.
- Kumo Tabular ran on the CPU of my Mac, in 1 to 3 seconds for each table. I ran sap-rpt-1-oss on a GPU.
- Both models gave better results when each date was a number of days. For Kumo Tabular this step is necessary.

## The two models

**Kumo Tabular** is in the `structured-data-models` package from NVIDIA. The code has an Apache 2.0 license and the weights have an OpenMDW 1.1 license. It has three sizes: small, medium and large.

**sap-rpt-1-oss** is the open version of SAP-RPT-1, published by SAP on Hugging Face and GitHub (it was called ConTextTab before). The license is Apache 2.0, and SAP says the weights are only intended for research purposes. The model comes from the paper [ConTextTab: A Semantics-Aware Tabular In-Context Learner](https://arxiv.org/abs/2506.10707) (Spinaci et al., NeurIPS 2025).

### Why SAP-RPT-1.6 is not here

SAP-RPT-1.6 is the current commercial version, and you can try it in the SAP-RPT playground. The terms of use of the playground do not allow you to publish benchmarks of the model without written approval from SAP. For that reason this comparison uses the open version only, and its results tell you nothing about RPT-1.6.

## The test

The three tables are public, and all three have the same task: predict a number of days.

| Table | Rows | Hidden rows | Target | Date columns |
|---|---|---|---|---|
| Customer invoices (Kaggle, Payment Date Dataset) | 2,000 | 300 | Days late | 2 |
| Supplier payments (Checkbook L.A., Port of Los Angeles) | 2,000 | 300 | Days late | 3 |
| Deliveries (Olist, Brazilian marketplace) | 2,000 | 300 | Days late against the promised date | 2 |

I hid the target of 300 random rows in each table, gave the same file to both models, and compared each prediction with the real value. The number in the results is the mean absolute error in days, so lower is better.

## Results

Mean absolute error in days, with each date as a number of days:

| Table | sap-rpt-1-oss | Kumo small | Kumo large | Always the median |
|---|---|---|---|---|
| Customer invoices | 3.14 | 2.97 | **2.54** | 3.76 |
| Supplier payments | 7.89 | 7.82 | **7.58** | 31.54 |
| Deliveries | 4.58 | 4.44 | **4.33** | 6.90 |

Kumo Tabular was ahead on the three tables, but not all the differences are clear with 300 hidden rows:

- On the customer invoices, Kumo large was 0.60 days better and had the smaller error on 71% of the rows. This difference is outside the noise of the test.
- On the deliveries, Kumo large was 0.25 days better. This is at the limit of what the test can show.
- On the supplier payments, the difference of 0.31 days is inside the noise.
- Kumo small was level with sap-rpt-1-oss on the three tables.

The last column is the reference. Both models are far better than a constant guess.

## The dates

The two models do not treat dates in the same way.

Kumo Tabular takes numbers and categories as input. It has no date type, and the documentation says so:

- Kumo Tabular declares one supported input type: numerical. Its default preparation has steps for numerical and categorical columns only.
- The guide says that types outside the supported set must be converted before they reach the model.

sap-rpt-1-oss reads column names and cell values with a language model, and its page says that no preparation is necessary.

I ran each model with the dates as text and with the dates as a number of days:

| Table | sap-rpt-1-oss, dates as text | sap-rpt-1-oss, dates as days | Kumo large, dates as text | Kumo large, dates as days |
|---|---|---|---|---|
| Customer invoices | 3.08 | 3.14 | 2.81 | 2.54 |
| Supplier payments | 12.45 | 7.89 | 25.30 | 7.58 |
| Deliveries | 5.17 | 4.58 | 5.45 | 4.33 |

With the dates as text, sap-rpt-1-oss is the better model on the supplier payments. For Kumo Tabular, a date as text becomes a category with thousands of different values, and the model cannot use it.

But the number of days helped both models. It is one line for each date column:

```python
df[c] = (pd.to_datetime(df[c]) - pd.Timestamp("2000-01-01")).dt.days
```

I also added the difference between each pair of dates (for example, days from invoice to due date) for Kumo Tabular. That did not improve the result. With the dates as numbers, the model finds that relation.

## The code for Kumo Tabular

You need Python 3.11 or later and `pip install structured-data-models pandas`. The first run downloads the weights.

The file is a table of invoices with `[PREDICT]` in the cells to predict.

```python
import pandas as pd
import sdm
import torch

df = pd.read_csv("invoices.csv", dtype={"Days late": str})
target, date_columns = "Days late", ["Invoice date", "Due date"]

for c in date_columns:  # Kumo Tabular has no date type: give it a number of days
    df[c] = (pd.to_datetime(df[c]) - pd.Timestamp("2000-01-01")).dt.days

hidden = df[target] == "[PREDICT]"  # the rows to predict
df[target] = pd.to_numeric(df[target].where(~hidden, "0"))
df = pd.concat([df[~hidden], df[hidden]])  # rows with a known value first
n = int((~hidden).sum())

table = sdm.TableTensor.from_pandas(
    df=df, stypes=sdm.infer_stypes(df, overrides={target: "numerical"}), device="cpu"
)
model = sdm.models.KumoTabular(task="regression", size="large", device="cpu")
with torch.no_grad():
    quantiles = model(
        x_context=table[:n].drop_columns(target), y_context=table[:n, target],
        x_query=table[n:].drop_columns(target),
        num_estimators=1, generator=torch.Generator().manual_seed(0),
    )

# The model returns 999 quantiles for each row. q500 is the median.
out = df.iloc[n:].assign(**{target: quantiles.to_pandas()["q500"].to_numpy().astype(float).round(1)})
print(out[["Invoice", target]].head())
```

On a Mac with an M5 chip and 32 GB of memory, the large model took 2 to 3 seconds for a table of 2,000 rows, and the small model took less than 1 second. I did not use a GPU.

## The code for sap-rpt-1-oss

The model has a scikit-learn interface. You need a Hugging Face account with access to the model, and a GPU.

```python
from sap_rpt_oss import SAP_RPT_OSS_Regressor

model = SAP_RPT_OSS_Regressor(max_context_size=2048, bagging=1)
model.fit(X_known, y_known)
predictions = model.predict(X_hidden)
```

I ran it on an NVIDIA DGX Spark, where it took about 0.5 seconds for each table. The larger configuration that SAP recommends (context of 8,192 rows and bagging of 8) gave the same numbers, because each table is smaller than the context.

## Limits of the test

- Three tables, and all three have the same type of task. This does not tell you how the models compare on classification.
- One run for each model and table, with 300 hidden rows. A difference of some tenths of a day can change with different rows.
- The tables are small. NVIDIA says it trained Kumo Tabular on tables of up to 60,000 rows and 100 columns.
- sap-rpt-1-oss is the open research version. It is not SAP-RPT-1.6.
- The two models ran on different hardware, so I do not compare their speed.

## What I take from it

For a table of numbers, categories and dates, Kumo Tabular gave the same or better accuracy than sap-rpt-1-oss, and it did not need a GPU. You give it the dates as numbers.

sap-rpt-1-oss accepts a table with less preparation, because it reads the text of the cells. It was the better model when the dates stayed as text.
