# Ibadan delivery time estimator

A small web app that estimates how long a delivery takes between areas in Ibadan.

**Live site:** https://chelsea911716.github.io/ona-delivery-eta/

## What it does

- Pick a pickup and a drop-off area (or type a road distance in km).
- Choose a vehicle: motorbike, tricycle (keke) or car.
- Set the departure time, the wait at pickup, and whether it is raining.
- Get an estimated time in minutes, an arrival time, a likely range, and a breakdown of where the time goes (waiting, riding, traffic, rain).

## How the estimate works

1. Straight-line distance between the two places (haversine formula).
2. Road distance = straight line x 1.35.
3. Riding time = road distance / vehicle speed (motorbike 30 km/h, tricycle 22 km/h, car 26 km/h).
4. Traffic delay = riding time x (traffic factor - 1), where the factor depends on the hour (about 1.7 to 1.8 in rush hours, 1.0 late at night), scaled down on weekends.
5. Rain adds 25% of riding and traffic time.
6. Total = wait at pickup + riding + traffic + rain. The likely range is 15% below to 20% above.

This is a rule-based estimate, not a trained machine learning model. The speeds, traffic factors and place coordinates are rough assumptions and can be tuned in `index.html`.

## Run it locally

Open `index.html` in a browser. There is nothing to install.

## Deploy

Hosted with GitHub Pages from the `main` branch, root folder.

## Limits

- Place coordinates are approximate points, not exact addresses.
- No live traffic, road works or accident data.
- Treat results as guidance, not a guarantee.
