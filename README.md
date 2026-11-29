# SolarRT · Solar Real Time

SolarRT is a free web app for deciding when and where to look for the aurora. It brings together NOAA’s aurora forecast, geomagnetic activity, and local viewing conditions in one dashboard.

**[Open SolarRT](https://www.solarrt.com/)** · [Read the launch story](https://www.solarrt.com/static/blog/a-little-closer-to-the-skies) · [Privacy policy](https://www.solarrt.com/static/privacy)

![SolarRT dashboard with the auroral oval, satellite cloud imagery, local conditions, and ISS position](screenshots/aurora-dashboard.webp)

*The main dashboard brings together the global aurora forecast, satellite clouds, and the live ISS position.*

## What you can do

| Use case | How SolarRT helps |
| --- | --- |
| Decide whether to go aurora watching | Search for a place or pick a point on the map, then compare aurora probability, darkness, and cloud cover. |
| See where activity is strongest | Explore the live forecast map and compare regional activity in both hemispheres. |
| Follow space weather | Check the current Kp estimate alongside recent observations and the forecast. |
| Track the International Space Station | Turn on the ISS layer to see its position, altitude, visibility footprint, and ground track. |
| Watch for changes | Set your own aurora alert thresholds while the dashboard is open. |

## Screenshots

These screenshots are from the [SolarRT launch article](https://www.solarrt.com/static/blog/a-little-closer-to-the-skies). Forecast values reflect the time each image was captured.

### Geomagnetic activity

![Kp chart with observed, estimated, and forecast activity and the G1 storm threshold](screenshots/kp-index.webp)

The Kp chart shows recent observations, the current estimate, and the forecast alongside the G1 storm threshold.

### Local aurora forecast

![Aberdeen forecast showing aurora probability, daylight, and the next 24 hours of cloud cover](screenshots/aberdeen-forecast.webp)

The Aberdeen forecast shows how daylight and cloud cover affect viewing conditions at a specific location.

### Aurora alerts

![SolarRT alert settings for aurora probability, horizon visibility, geomagnetic activity, and sky conditions](screenshots/aurora-alerts.webp)

Choose alert thresholds and decide whether to alert in any conditions, only in darkness, or only when it is dark and clear.

### International Space Station tracker

![ISS tracker showing the station's position and projected orbit on the map](screenshots/iss-tracker.webp)

The tracker shows the ISS ground track, altitude, speed, and distance from the selected observing location.

### Landing page

![SolarRT landing page with the aurora-themed introduction](screenshots/landing-page.webp)

The browser app opens with an aurora-themed introduction before revealing the dashboard.

## Try it

1. Open the [dashboard](https://www.solarrt.com/) in your browser.
2. Search for a place or select one on the map.
3. Compare the overhead aurora probability, activity near the horizon, and the next dark, clear period.

## About the project

SolarRT began as a Python application for monitoring solar and geomagnetic activity and grew into a browser dashboard for aurora watchers and anyone curious about space weather. The app uses NOAA Space Weather Prediction Center forecasts, Open-Meteo weather, and EUMETSAT cloud imagery.

Developed by [Sankha Subhra Debnath](https://github.com/sankhasubhra1234). This repository is the public project showcase. Application development and source code are private.

## Apps and feedback

The browser app is free to use. Android and Windows apps are in development, and release details will be announced. To report a problem or suggest a feature, use the feedback form on the [SolarRT dashboard](https://www.solarrt.com/).
