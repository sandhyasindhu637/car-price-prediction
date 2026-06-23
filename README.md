# Car Price Prediction using Machine Learning

predicting the selling price of a car based on its specifications like engine size, horsepower, fuel type, brand, and more.

---

## about the project

i built this as a beginner machine learning project to understand how regression models work on real data.

the dataset has 205 real car listings with features like engine size, horsepower, fuel type, body style, brand, and more.

i trained two models and compared them to find which one predicts price better.

---

## dataset

- **source:** CarPrice.csv
- **rows:** 205 cars
- **columns:** 26 features
- **target:** price (in USD)
- loaded directly from github — no manual download needed

---

## models used

| model | MAE | R2 score |
|---|---|---|
| linear regression | ~$1,795 | ~0.90 |
| random forest | ~$1,249 | ~0.96 |

random forest performed better with **96% accuracy** and an average error of only $1,249.

---

## what i found

the two features that affected price the most were:
- **engine size** — bigger engine = more expensive
- **curb weight** — heavier car = more expensive

this makes real world sense and the model confirmed it through feature importance scores.

---

## steps in the notebook

1. import libraries
2. load the dataset
3. check data types and missing values
4. feature engineering — extract brand name from car name
5. exploratory data analysis (4 charts)
6. prepare data for training
7. preprocessing and train test split
8. train both models
9. evaluate and compare models
10. visualize actual vs predicted prices
11. pick best model and save it
12. feature importance chart
13. predict price of a new car

---

## tools used

- python
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- google colab

---

## how to run

1. open google colab at colab.new
2. click file → upload notebook
3. upload the car_price_prediction.ipynb file
4. click runtime → run all
