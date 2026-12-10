# FootballIQ App
Interactive app for the FootballIQ capstone project (Sol Plaatje University).

**Live app:** [Try FootballIQ here](https://capstone-project-prototype-footballiq.streamlit.app/)

## What it does
- **Match Predictor:** win/draw/loss probabilities and predicted corners and fouls for Premier League fixtures
- **Player Dashboard:** search a player to see their profile, playing style and per-90 stats against the league average
- **Sentiment Tracker:** fan sentiment timeline for Qatar 0-2 Ecuador (World Cup 2022) and a chat assistant that reads the mood of any tweet

## Run locally
    pip install -r requirements.txt
    streamlit run app.py

## Notes
Match prediction accuracy is about 55% against a 47% baseline, so treat the predictions as probabilities, not certainties. Full methods and results are in the [capstone repo](https://github.com/Lesego7997/capstone-project-).
