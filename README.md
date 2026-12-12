# DRAIN OUT – Street-level urban flood nowcast for Chennai

**SIH 2025 · Problem Statement SIH26085 · Team Tech Sprints**

> ### 🔴 Live prototype: **https://street-level-flood-forecasting.vercel.app**
> 💻 Code: this repository, **https://github.com/QuantaBoy/DrainAge**
>
> The link in our submitted PPT points to an earlier build.
> **Please use the live prototype above: it is the latest, complete version.**

---

## The problem

Chennai floods every north-east monsoon (2015, 2021, Cyclone Michaung 2023). Warnings today stop at
the ward level or come from pre-computed scenarios. People need to know **which street** will be under
water, **how deep**, **when**, and **how to get around it**.

## What it does

A web dashboard that forecasts, street by street, where Chennai floods over the next **0–3 hours**.
Rain runs off the terrain into the storm-water drains. The drains carry what they can, and the water
they cannot take surcharges out of the manholes and spreads over the streets. For every street the
page shows when it goes under, how deep it gets, when it clears, and a **flood-safe route** that
avoids the water.

| Tab | What you see |
|---|---|
| **Overview** | Live weather, rain forecast, storm-water drain network (10,257 drains) |
| **Route** | Flood-safe route between two places, leaving now or up to 2.5 h later (A* / Dijkstra) |
| **Alerts** | Streets expected to flood in the next 3 h, with depth and time |
| **What-if** | Any storm (15–100 mm/h) with drains at full, half, quarter or no capacity |
| **Streets** | Depth on every street over time |

Available in **English, தமிழ், हिन्दी**.

## Innovation

1. **Street by street, not ward by ward.** Depth in centimetres on each street stretch, every 5 minutes, for the next 3 hours.
2. **Rain, ground and drains in one live model.** SCS curve-number runoff, a 30 m terrain model, Manning drain capacity and manhole surcharge, all coupled.
3. **Paper maps turned into a working drain network.** 92 scanned GCC ward sheets digitised into 7,951 manholes and 12,566 drains, joined with the city's 10,257-drain survey.
4. **Terrain corrected to the street.** The satellite DEM is checked against 1,644 surveyed points; rivers and canals are cut in so they carry water.
5. **Drain condition as a control.** See which streets flood when drains are silted to half, a quarter or nothing.
6. **Flood-safe routes for any trip.** An open API that navigation apps and emergency services can call.

## AI rain nowcast: ConvLSTM vs time-series models

Five models were trained on **hourly ERA5 rainfall, September–December 2005–2025** (7 × 7 grid over
Chennai and the sea, 0.25°), including the 2015 floods. Each reads the last 6 h and forecasts the next 3 h.
They were scored on the **2021 and 2023 monsoons** (the November 2021 floods and Cyclone Michaung), which no model trained on:

| Model | Rain error (mm/h) ↓ | City 3-h total error (mm) ↓ | Rain caught ≥0.5 mm/h ↑ | Heavy rain caught ≥2 mm/h ↑ |
|---|---|---|---|---|
| **ConvLSTM (live model)** | **0.631** | **0.63** | **0.515** | **0.388** |
| LSTM | 0.675 | 0.72 | 0.466 | 0.343 |
| GRU | 0.677 | 0.73 | 0.468 | 0.345 |
| Linear autoregression (ridge) | 0.684 | 0.73 | 0.489 | 0.333 |
| Persistence (baseline) | 0.763 | 0.83 | 0.484 | 0.364 |

ConvLSTM wins every metric. It runs live as an **ensemble of 5**, and its rain drives the flood simulation.

## Validation

Tested against the real **December 2015** flood record:

- At 60 mm/h, **91%** of recorded flood spots are predicted wet.
- At 100 mm/h, **94%**.

## Architecture

```
Rain (ConvLSTM nowcast / Open-Meteo / OpenWeather)
        │
        ▼
SCS-CN runoff ──► 2D surface zones (DEM, 30 m) ◄──► 1D drain graph (Manning) ◄── manhole surcharge
        │
        ▼
Street depth every 5 min, 0–3 h ──► Alerts · What-if · Flood-safe routing (A* / Dijkstra)
```

**Hosting (free, always on):** GitHub Actions runs the model on a schedule and publishes forecasts
and route data to GitHub Pages. The website runs on Vercel (FastAPI). GitHub's free scheduler can run
hours late; when the last live forecast has ended, the dashboard says it is out of date instead of live.

**Stack:** Python, FastAPI, NumPy/SciPy, PyTorch (training only), Leaflet, GitHub Actions, Vercel.

## Data sources

GCC storm-water drain survey · GCC/SECON ward base maps (92 sheets) · GEDTM30 and Copernicus COP30 DEM ·
OpenStreetMap roads, waterways and buildings · Chennai basin drainage maps · ERA5 reanalysis ·
Open-Meteo · OpenWeather · Chennai historical flood records (2015).
Details: [DATA_SOURCES.md](DATA_SOURCES.md).

## Run it locally

```sh
git clone https://github.com/QuantaBoy/DrainAge
cd DrainAge
pip install -r requirements.txt
python app/main.py          # http://localhost:8000
```

Settings go in `.env` (copy `.env.example`):

| Variable | Needed for |
|---|---|
| `OPENWEATHER_API_KEY` | Current weather and weather map tiles |
| `OPENTOPOGRAPHY_API_KEY` | `scripts/fetch_dem.py` only |
| `DEM_SOURCE` | Optional: `GEDTM30`, `COP30` or `tiles` |

The first start builds the drain network, terrain and coupled model (a few minutes). After that, starts take seconds.

## Tests

```sh
pip install -r requirements-dev.txt
pytest              # formulas, synthetic terrain, the web layer
pytest -m city      # against the real Chennai data
```

---

**Live prototype:** https://street-level-flood-forecasting.vercel.app
