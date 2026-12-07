# american-airlines-delays
# Predicting Flight Delays for American Airlines

**IS 4487 – Introduction to Business Analytics | Final Project**

**Team:** Luke Thompson, Ben Merchant, Christian Diaz, Marcus McCarty

## Presentation Video
▶️ **(https://youtu.be/8g4UVw79dDQ)**

## Overview
This project builds a classification model to predict whether an American Airlines
flight will be delayed. A flight is counted as delayed if it arrives 15 or more
minutes late, following the U.S. Department of Transportation definition. The goal
is to help the airline flag higher-risk flights ahead of time so it can plan and
staff proactively instead of reacting to delays after they happen.

## Data
- **Source:** `nycflights13` (all flights departing the New York City area in 2013)
- **Scope:** Filtered to American Airlines → ~32,700 flights
- **Target:** `delayed` (1 if arrival is 15+ minutes late, else 0)
- **Class balance:** ~81% on time, ~19% delayed
- **Features used:** month, day, hour, distance, origin airport, destination
- **Leakage avoided:** departure delay and air time were excluded because they are
  only known after a flight is underway

## Models
| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 81.1% | 0.0% | 0.0% | 0.0% |
| Decision Tree | 81.0% | 35.0% | 0.6% | 1.1% |
| **K-Nearest Neighbors (best, k=5)** | **79.9%** | **43.1%** | **20.0%** | **27.3%** |

## Key Takeaway
All three models scored around 80% accuracy, but that number is misleading on
imbalanced data: a model can hit 81% just by predicting "on time" every time.
The metrics that matter are precision, recall, and F1. By those, **KNN was the
only model that actually caught real delays**, which is what the business needs.

## Recommendation
Use a KNN-style model to flag higher-risk flights by route, time of day, and month,
then staff and plan around them. Quick wins from the analysis include adding schedule
buffers for later-in-the-day flights and known high-risk months. Next steps would be
adding weather, aircraft history, and airport congestion data, and using
class-balancing methods to catch more delays.

## Files in This Repo
- `American_Airlines_Final_Project.ipynb` — the full analysis notebook
- `American_Airlines_Final_Project_Slides.pptx` — the presentation slides
- `README.md` — this file

## How to Run
Open the notebook in Google Colab or Jupyter and run the cells top to bottom.
The dataset loads automatically from a URL, so no file upload is needed.
