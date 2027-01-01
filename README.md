# open-powder-ml

An open-source machine-learning entry in [PowderBench](https://powderbench.com), the live
mountain-snowfall forecasting benchmark. Every day, entirely on GitHub Actions, it forecasts
every open round in every in-season league and submits through the same public pull-request
contract as any other competitor:

- team `open-powder-ml`
- an AI/ML entry
- only information available before each cutoff

| League | Truth | Cutoff | Model |
|---|---|---|---|
| stations | SNOTEL / CDEC / SNOLITE / BC snow-depth change | 00 UTC D | `nh` GBM |
| observers | GHCN-D / ECCC measured new snow | 00 UTC D | `nh` GBM |
| alps | SLF + GeoSphere measured new snow | 21 UTC D−1 | `nh` GBM |
| resorts-na | North American resort reports | 00 UTC D | `nh` (observers flavour) + online bias → own bundle |
| era5 | ERA5 at Southern Hemisphere resorts | 11 UTC D−1 | `era5` GBM |
| resorts | Southern Hemisphere resort reports | 11 UTC D−1 | `resorts` GBM |

## Standing

<!-- scoreboard:start -->
_Updated 2027-01-01 02:09 UTC from PowderBench leaderboards._

### alps — **#12** of 19 (Powder Accuracy 19.5, 56 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 43.8 | 1.30 | 0.469 | 0.041 | 41 |
| 2 | baseline-consensus | 34.4 | 1.37 | – | – | 47 |
| 3 | house-blend | 29.2 | 1.36 | 0.620 | 0.057 | 47 |
| 4 | baseline-ukmo | 29.0 | 1.54 | – | – | 47 |
| 5 | baseline-arome | 28.1 | 1.55 | – | – | 47 |
| 6 | baseline-openmeteo | 26.4 | 1.42 | – | – | 47 |
| 12 | **open-powder-ml** | 19.5 | 1.17 | 0.417 | 0.032 | 56 |

### era5 — **#1** of 17 (Powder Accuracy 29.9, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | **open-powder-ml** | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |

### japan — **#4** of 18 (Powder Accuracy 39.6, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 49.4 | 0.94 | 0.336 | 0.026 | 32 |
| 2 | house-gbm | 48.7 | 1.96 | 0.769 | 0.042 | 9 |
| 3 | house-analog | 46.2 | 2.04 | 0.802 | 0.049 | 9 |
| 4 | **open-powder-ml** | 39.6 | 1.08 | 0.366 | 0.028 | 33 |
| 5 | house-blend | 38.6 | 1.11 | 0.495 | 0.030 | 33 |
| 6 | baseline-ukmo | 31.8 | 1.27 | – | – | 33 |

### nohrsc — **#3** of 21 (Powder Accuracy 25.6, 27 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 27.5 | 0.78 | 0.353 | 0.022 | 27 |
| 2 | baseline-consensus | 26.8 | 0.80 | – | – | 27 |
| 3 | **open-powder-ml** | 25.6 | 0.81 | 0.299 | 0.019 | 27 |
| 4 | baseline-nbm | 23.4 | 0.72 | – | – | 27 |
| 5 | baseline-icon | 23.3 | 0.84 | – | – | 26 |
| 6 | baseline-ecmwf | 23.2 | 0.84 | – | – | 27 |

### nordic — **#6** of 18 (Powder Accuracy 15.3, 34 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 36.6 | 0.38 | 0.147 | 0.000 | 32 |
| 2 | house-gbm | 21.4 | 0.43 | 0.155 | 0.000 | 10 |
| 3 | baseline-consensus | 18.3 | 0.49 | – | – | 34 |
| 4 | baseline-openmeteo | 17.7 | 0.49 | – | – | 34 |
| 5 | baseline-ukmo | 15.5 | 0.50 | – | – | 34 |
| 6 | **open-powder-ml** | 15.3 | 0.51 | 0.189 | 0.001 | 34 |

### observers — **#17** of 22 (Powder Accuracy -2.4, 63 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 41.4 | 0.71 | 0.257 | 0.026 | 39 |
| 2 | open-powder-ensemble | 30.9 | 0.59 | 0.206 | 0.017 | 60 |
| 3 | baseline-consensus | 26.1 | 0.53 | – | – | 60 |
| 4 | house-gbm | 23.6 | 0.85 | 0.368 | 0.029 | 35 |
| 5 | house-analog | 23.3 | 0.85 | 0.371 | 0.030 | 35 |
| 6 | baseline-icon | 21.2 | 0.58 | – | – | 59 |
| 17 | **open-powder-ml** | -2.4 | 0.61 | 0.212 | 0.016 | 63 |

### resorts — **#14** of 17 (Powder Accuracy -3847.7, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-icon | 23.4 | 0.15 | – | – | 10 |
| 2 | baseline-zeros | 4.1 | 4.37 | 2.185 | 0.127 | 111 |
| 3 | baseline-climatology | 0.0 | 4.47 | 2.027 | 0.126 | 107 |
| 4 | baseline-openmeteo | -80.2 | 3.76 | – | – | 111 |
| 5 | baseline-gfs | -82.2 | 3.65 | – | – | 111 |
| 6 | baseline-persistence | -113.5 | 4.00 | – | – | 111 |
| 14 | **open-powder-ml** | -3847.7 | 1.49 | 0.523 | 0.080 | 7 |

### resorts-na — **#12** of 22 (Powder Accuracy 10.5, 57 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.5 | 2.00 | 0.781 | 0.061 | 25 |
| 2 | house-analog | 34.6 | 2.19 | 0.817 | 0.059 | 25 |
| 3 | deep-powder | 28.9 | 1.83 | 0.690 | 0.056 | 41 |
| 4 | baseline-wpc | 26.0 | 1.73 | 0.721 | 0.058 | 28 |
| 5 | open-powder-ensemble | 24.2 | 1.63 | 0.649 | 0.053 | 57 |
| 6 | baseline-consensus | 24.1 | 1.81 | – | – | 50 |
| 12 | **open-powder-ml** | 10.5 | 1.72 | 0.666 | 0.052 | 57 |

### stations — **#5** of 25 (Powder Accuracy 30.7, 66 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.3 | 1.12 | 0.402 | 0.034 | 42 |
| 2 | house-analog | 34.8 | 1.29 | 0.475 | 0.038 | 50 |
| 3 | baseline-consensus | 34.3 | 1.14 | – | – | 65 |
| 4 | house-gbm | 34.3 | 1.26 | 0.474 | 0.038 | 50 |
| 5 | **open-powder-ml** | 30.7 | 1.21 | 0.430 | 0.029 | 66 |
| 6 | baseline-wpc | 30.0 | 0.93 | 0.355 | 0.018 | 26 |

### world — **#2** of 17 (Powder Accuracy 50.1, 29 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 51.6 | 0.84 | 0.322 | 0.035 | 28 |
| 2 | **open-powder-ml** | 50.1 | 0.73 | 0.309 | 0.036 | 29 |
| 3 | baseline-consensus | 43.6 | 0.89 | – | – | 30 |
| 4 | baseline-ukmo | 40.5 | 1.07 | – | – | 30 |
| 5 | baseline-aifs | 37.4 | 1.21 | – | – | 30 |
| 6 | baseline-ecmwf | 36.9 | 1.00 | – | – | 30 |

<!-- scoreboard:end -->

## How it forecasts

See [docs/METHOD.md](docs/METHOD.md). In short:

1. **Inputs.** Hourly precipitation, 2 m temperature and snowfall come from up to 10 NWP
   models via [Open-Meteo](https://open-meteo.com):
   - ECMWF IFS and AIFS, GFS, ICON, GEM, UKMO, JMA, Météo-France
   - NBM and HRRR in CONUS
   Each is downscaled to the station's elevation, aggregated over station-local days D..D+2,
   and turned into snow with a temperature-dependent rain/snow split and snow-to-liquid
   ratio.
2. **Tier 1.** LightGBM quantile models (p10…p90) and a P(≥6″) classifier, trained on:
   - lead-time-matched archived forecasts (Open-Meteo Previous Runs)
   - PowderBench's own QC'd truth: HF `nakas/powderbench-truth`, ERA5, and resolved rounds

   They learn each network's truth quirks, for example the settling inside SNOTEL depth
   changes, plus a per-station bias, and are calibrated on a held-out season.
3. **Tier 0.** A widened multi-model ensemble that needs no training. It covers any gap, so
   a file always goes out.
4. **Online bias.** A shrunk per-league and per-station correction from our own resolved
   rounds.

## How it runs

All of this is in `.github/workflows/`:

| Workflow | When | What |
|---|---|---|
| `forecast.yml` | always on | Runs as a keeper: one job loops for about 5.5 h, checks every 8 min what is due, then dispatches its successor. Cron only restarts the chain. It submits a round as soon as it opens, then updates it on newer 00Z/12Z cycles. It does nothing within 45 min of a cutoff and resubmits anything that never merged. It also starts the daily backfill and training. |
| `watchdog.yml` | hourly | If a round near cutoff lacks our merged file, it dispatches the forecaster and opens an issue. |
| `backfill.yml` | 00:20 UTC | Harvests archived forecasts within the Open-Meteo free-tier budget. It is resumable and stores to the `store` release. |
| `train.yml` | 03:30 UTC | Retrains each bundle. A bundle is promoted to the `models` release only if it passes the backtest gate. |
| `scoreboard.yml` | 21:40 UTC | Renders our standing from PowderBench's leaderboards into this README. |
| `ci.yml` | push / PR | Runs lint and tests, including a contract test against PowderBench's own validator. |

GitHub cron starts 30 min to 5 h late and skips whole hours under load, which is why the
forecaster is a self-chaining keeper and decides what's due from state rather than the clock. That state is in `history/<league>/<round>.json`,
cross-checked against PowderBench main.

## Setup (to run your own copy)

1. Create the GitHub account that will own the team name. The first PR binds the name to it
   in PowderBench's `data/teams.yaml`.
2. In that account, create a **classic** personal access token with the `public_repo` scope.
3. Fork or copy this repo into that account and add the token as the repository secret
   `POWDERBENCH_TOKEN`.
4. To use a different team name, set `OPM_TEAM` in the workflow env. Names starting with
   `baseline-` and `house-` are reserved.
5. Run **Backfill** and **Train** once by hand (Actions → Run workflow), then **Forecast** with
   `dry_run`. After that, the schedules take over.

## Local use

```bash
scripts/checkout_powderbench.sh            # sparse PowderBench checkout -> work/powderbench
pip install -e '.[dev]' ./work/powderbench
opm rounds                                 # open rounds
opm run --dry-run --force -l stations      # forecast + validate, no submit
opm backfill --budget 3000                 # harvest training data
opm train --bundle nh --no-promote         # train + held-out score
pytest
```

## Data and licences

- Forecast data: [Open-Meteo](https://open-meteo.com), CC BY 4.0, free non-commercial tier.
- Truth: PowderBench and its sources; see
  [SOURCES](https://github.com/andrewnakas/powderbench/blob/main/docs/SOURCES.md).
- Code: MIT.
