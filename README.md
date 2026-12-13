# House Price Prediction in Bahria Town, Rawalpindi

How closely can a model estimate the asking price of a house from its basic details, and which regression model does it best?

We collected 347 house records, cleaned them down to 289, and compared linear, polynomial, KNN and decision tree regression. **Linear regression on the log of price was the most reliable**, with an average R² of 0.85 over 40 random splits.

**[Try the live calculator](https://bahria-house-price-predictor.vercel.app)** | [Notebook](HousePrice_Prediction.ipynb) | [Report (PDF)](report/HousePrice_Report.pdf) | [Slides (PDF)](report/HousePrice_Slides.pdf)

![The price calculator](images/calculator.png)

## Results

Scores on 60 test houses that were not used for training or tuning. Prices are in crore PKR (1 crore = 10 million).

| Model | MAE | RMSE | MAPE | R² |
|---|---|---|---|---|
| **Linear regression (chosen)** | **0.71** | **0.91** | **14.8%** | **0.90** |
| Polynomial, degree 2 | 0.71 | 0.92 | 14.8% | 0.90 |
| Polynomial, degree 3 | 0.71 | 0.93 | 14.5% | 0.90 |
| Decision tree, depth 5 | 0.78 | 1.12 | 15.7% | 0.85 |
| KNN, k = 3 | 1.17 | 1.72 | 21.5% | 0.65 |
| Baseline (average price) | 2.35 | 2.93 | 53.9% | -0.01 |

One test set can be lucky. Over 40 random splits, linear regression averaged **R² 0.85 with a 14.1% error**, which we think is the fairer number.

![Predicted against actual prices, and the spread of the errors](images/predicted_vs_actual.png)

## What we found

- **Plot size matters most**, with a correlation of 0.87 with price. Phase comes next: the median price per marla is 0.64 crore in Phase 5 and 0.42 crore in Phase 8.
- **More complex models did not help.** Higher polynomial degrees lowered the training error but raised the validation error, which is over-fitting.
- **One feature was leaking the answer.** Adding a "finishing level" raised R² to 0.93, but that level had been worked out from the price itself. We rejected it.
- **Similar houses still differ by about 14% in price**, so better features, such as finish quality, should help more than a bigger model.

![Effect of each feature on price in the linear model](images/feature_effects.png)

## Data

| Step | Houses |
|---|---|
| Records collected | 347 |
| Removed, each with a written reason | 56 |
| Kept aside as unseen houses | 2 |
| **Used for modelling** | **289** |

Of the 347 records, 299 come from online listings on Zameen.com and Lamudi.pk. The other 48 come from an earlier file whose source was not recorded. Distances were estimated with OpenStreetMap data.

- [`BahriaTown_HousePrice_Dataset_Enhanced.xlsx`](data/BahriaTown_HousePrice_Dataset_Enhanced.xlsx): cleaned data and data dictionary
- [`BahriaTown_Houses_Best.xlsx`](data/BahriaTown_Houses_Best.xlsx): raw data, removed rows with reasons, and checks
- [`Data_Collection_Form.xlsx`](data/Data_Collection_Form.xlsx): the form for recording a house

## How it works

1. **Clean:** convert sizes to marla and prices to crore, remove repeat ads and unfinished houses, and check outliers with the IQR rule.
2. **Prepare:** fill blanks with the training median, scale the numbers and one-hot encode the phase, all inside one scikit-learn pipeline.
3. **Train:** learn the log of price, because prices are strongly skewed.
4. **Tune:** choose the degree, k and tree depth with 5-fold cross-validation on the training houses only.
5. **Choose:** compare the models over 20 random splits of the training houses, then score once on the test set.

Houses that could be the same one advertised twice always stay on the same side of a split.

## Run it

```bash
git clone https://github.com/hassanuwu/bahria-town-house-price-prediction.git
cd bahria-town-house-price-prediction
pip install -r requirements.txt
jupyter notebook HousePrice_Prediction.ipynb
```

Then choose **Run All**. To use Google Colab, upload the notebook there and select the files it asks for.

To predict one house, run the notebook and call:

```python
predict_price(plot_marla=10, phase='Phase 8', bedrooms=5, bathrooms=6,
              floors=2, age=0, condition='Excellent')
# Predicted price: 4.21 crore PKR
```

The calculator also works offline: download [`app/HousePrice_Predictor.html`](app/HousePrice_Predictor.html) and open it in a browser. Its main price uses a version of the model with a few extra features, so it can differ slightly from the notebook.

## Project structure

```
├── HousePrice_Prediction.ipynb   full analysis, from raw data to predictions
├── app/                          price calculator (one HTML file)
├── data/                         raw and cleaned data, data dictionary, form
├── images/                       charts used in this README
├── report/                       report and slides (PDF)
└── requirements.txt
```

## Limitations

- These are **asking prices**, not final sale prices. A local dealer told us houses may sell for about 10% less.
- The model has no information on finish quality, furniture, exact block or street width.
- Phase 8 has 136 of the 289 houses, while Safari Villas has 8 and Phase 1 has 9.
- It only covers finished houses of 5 to 20 marla, up to 20 crore, in the phases we studied.
- Prices change, so the data needs regular updates.

Use it as a first estimate, not as a valuation.

## Team

Group 7, BEE-61, Military College of Signals (MCS), NUST. Made for CS-471 Machine Learning.

M. Hassan, Ali Abdullah, Husnain Ali, Abubakar
