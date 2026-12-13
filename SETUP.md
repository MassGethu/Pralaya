# Setting up PRALAYA

This guide gets the forecast server and dashboard running on your machine. The trained weights are already in `model/bundle/`, so you don't need to train anything.

## What you need

- Python 3.12 (the version we tested with)
- Node.js 20 or later
- The organizer's dataset `india_climate_train.nc`, the weather history the demo starts from. Download it from the [organizer's v1.0.0 release](https://github.com/OfficialAbhinavSingh/yug-monsoon-kit/releases/tag/v1.0.0) and keep it **outside** this repository.

## 1. Install

From the repo root:

```sh
python -m pip install torch numpy fastapi uvicorn pydantic xarray netCDF4
cd dashboard && npm ci && cd ..
```

## 2. Start the services

Open three terminals in the repo root:

```sh
python serve.py --port 8000                      # forecast server
```

```sh
python -m scripts.scenario_service --port 8001   # scenario search (Scenarios tab)
```

```sh
cd dashboard && npm run dev                      # dashboard at http://localhost:5317
```

## 3. Make a starting state

The dashboard needs three days of real weather to start from. Make one from the dataset:

```sh
python dashboard/tools/make_demo_input.py --nc /path/to/india_climate_train.nc --last-day 2021-07-22 --out ~/monsoon_2021-07-22.json
```

`2021-07-22` is the wettest monsoon day of 2021, a year the model never trained on. The tool refuses to write inside the repo, so the weather data stays out of git.

## 4. Use it

Open http://localhost:5317, then:

1. **Setup → Load state** and pick the JSON file.
2. **Run Prime** for the normal ten-day forecast.
3. Press ⌘K (Ctrl+K) and pick a shock, or draw your own box on the map.
4. **Run Branch** and switch between Prime, Branch and Difference.

The [dashboard guide](dashboard/README.md) explains every view, the Impact tab and the Scenarios demo.

## Run the tests

```sh
python -m pip install pytest
python -m pytest tests
cd dashboard && npm test && npm run typecheck
```

## Going further

- **Retrain the model:** [docs/TRAINING.md](docs/TRAINING.md) has the full recipe and `requirements-train.txt` the pinned versions.
- **Refit the calibration:** [docs/CALIBRATION.md](docs/CALIBRATION.md#refit-the-calibration).
- **Check the server against the organizer's API contract and scoring:** install the kit wheel from the same release, then run `python -m monsoon_r1.schema_validator http://localhost:8000` and `python scripts/check_inference.py http://localhost:8000 --stats /path/to/stats.json`. Payloads and units are in [docs/CONTRACTS.md](docs/CONTRACTS.md).
- **Rebuild the brief:** `python brief/build_brief.py` (needs Chrome, Chromium or Brave; `--no-pdf` writes only `brief/brief.html`).

## Data attribution

`india_climate_train.nc` and `stats.json` contain modified Copernicus Climate Change Service information (ERA5, Hersbach et al. 2020), accessed through Google WeatherBench 2 (Rasp et al. 2024). ERA5 is licensed under CC BY 4.0. The fields were aggregated into daily values and regridded to a 32 × 36 grid with 1° spacing covering 6.5°N–37.5°N and 65.5°E–100.5°E.
