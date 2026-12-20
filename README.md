# British Airways Data Science Job Simulation: Customer Reviews and Booking Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Classification-orange)
![Status](https://img.shields.io/badge/Forage-Completed-success)

Completed on Forage, December 2026. This is a self-directed job simulation, not employment with British Airways. The scenario and data come from the simulation.

## Business problem
The client wanted to know how which flight were getting less booking and what business decision they could make from insights.

## Task 1: Customer review analysis

- **Source:** Forage
- **What I did:** I reviewed the columns and transformed the columns for my models to use.

## Task 2: Predicting booking behavior

### Data

- **Size:** 50000 rows × 14 columns
- **Target:** Booking_complete
- **Class balance:** about 15% positive in the test set (2,458 of 16,500)
- **Main features:** route_ICNLGK, route_HKTICN, route_ICNSYD, route_BKIICN, route_ICNMLE

### Approach

1. **Preparation.** [What you cleaned, encoded or transformed.]
2. **Model.** [Model name, train/test split, main parameters.]
3. **Handling class imbalance.** [One sentence on why you changed class weights.]

### Results

Same test set (16,500 customers), before and after switching to balanced class weights.

| | Default model | Balanced class weights |
|---|---|---|
| Accuracy | 85% | 69% |
| Recall (class 1) | 0.13 | 0.73 |
| Precision (class 1) | 0.47 | 0.28 |
| F1 (class 1) | 0.21 | 0.41 |

Classification report for the final model:

```
              precision    recall  f1-score   support

           0       0.94      0.68      0.79     14042
           1       0.28      0.73      0.41      2458

    accuracy                           0.69     16500
   macro avg       0.61      0.71      0.60     16500
weighted avg       0.84      0.69      0.73     16500
```

**Why accuracy dropped on purpose:** 
Due to the dataset being a 85/15 on who completed their booking and who didn't my model just picked 'no booking' on everything and still got an high score but with balanced weights my model actually try predicted more on who did completed and with that info i could see the most important features for my model to see which flights customers were must likely to complete their booking on. 

### Key factors

Seoul Incheon → Langkawi, Malaysia + 2.5
Phuket, Thailand → Seoul Incheon -2.36
Seoul Incheon → Sydney, Australia -2.32
Kota Kinabalu, Malaysia → Seoul Incheon +2.08

The positive number means that clients that are
checking this flight destinations and departures are
more likely to complete the booking.
And the negatives are for the clients that check the
flight out but are less likely to complete booking


## Limitations and next steps

- Precision for the booking class is low (0.28), so many predicted buyers will not actually book.

## Tools

Python, pandas, NumPy, scikit-learn.
