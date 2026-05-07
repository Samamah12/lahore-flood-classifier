# Lahore Flood Classifier

A machine learning model that classifies flood events in Lahore, Pakistan 
using 23 years of NASA rainfall data (2000-2023).

## Why I built this

In 2025 I was in Lahore during the floods. By the time anyone said 
anything, the water was already at the stairs. Nobody had been warned.

I read a research paper about flood classification using machine learning 
and decided to build something real for my own city.

## What it does

- Downloads real rainfall data for Lahore from NASA
- Identifies 407 flood events across 23 years
- Uses K-Means clustering to group them into 5 flood types
- Trains a Random Forest classifier with 96% accuracy
- Given a weather forecast, predicts which flood type is coming

## The 5 flood types discovered

| Type | Events | Avg Duration | Avg Total Rain | Risk |
|------|--------|-------------|----------------|------|
| 0 | 115 | 2 days | 27mm | Moderate |
| 1 | 205 | 1 day | 9mm | Low |
| 2 | 15 | 5 days | 152mm | CATASTROPHIC |
| 3 | 35 | 5 days | 71mm | High |
| 4 | 37 | 2 days | 53mm | Flash flood risk |

Type 2 events are the ones that break riverbanks.

## Data source

NASA POWER API — daily rainfall for Lahore (31.5N, 74.3E)

## How to run

Open lahore_flood_classifier.ipynb in Jupyter and run each cell in order.
