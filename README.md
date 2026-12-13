# PRALAYA

PRALAYA is India's monsoon digital twin that answers "what if?" questions.

The goal is to give it three days of real weather and it forecasts the next ten days.
Then, we can also poke the atmosphere, that is - making the Bay Of Bengal  2°C warmer, or dump extra rain over Kerala, and a second forecast branches off.
We can see different realities drifting apart day by day on a map.


![PRALAYA dashboard showing the difference between two forecasts](brief/dashboard_diff_day6.jpg)

## Why I built it

I built this during Scaler School Of Technology's Hackathon Yugaantar.
Building a forecasting model seemed very interesting to try, that too in 24 hours.
I liked practically applying the concepts that I had learnt in my 12th grade about models and AI.

## How it works

We trained a small neural network on 15 years of real weather over India
(2005–2019). India is split into a grid of squares, each about 100 km wide.
Six parameters are tracked: rain, temperature, wind
(two directions (NS and EW)), air pressure and water vapour.

The model learns one simple thing..... look at the last three days and guess
tomorrow. 
To forecast ten days, it does that ten times, each time feeding its
own guess back in as the newest day.


## What was hard

We took the decision to average out three models as it gave the best scores overall, but it hurt rain.
Averaging it out smoothened everything, so the biggest downpour got watered down and so the model got worse at predicting heavy rain.
It also partly cancelled the shock. In the end, we let the average handle the normal forecast but took the shock's effect from a single model.

## Try it

To run it yourself, see [SETUP.md](SETUP.md).
There's a two-page write-up in [brief/PRALAYA_brief.pdf](brief/PRALAYA_brief.pdf).

## Credits

Built by Team CodeFather - Aadarsh, Hridhin and Jarvis. 

The weather data is ERA5 from Copernicus (CC BY 4.0),
accessed through WeatherBench 2. Full attribution is in SETUP.md.
