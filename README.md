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
_Updated 2026-12-31 02:00 UTC from PowderBench leaderboards._

### alps — **#12** of 19 (Powder Accuracy 20.3, 55 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 45.6 | 1.31 | 0.475 | 0.042 | 40 |
| 2 | baseline-consensus | 35.2 | 1.39 | – | – | 46 |
| 3 | house-blend | 30.7 | 1.37 | 0.627 | 0.058 | 46 |
| 4 | baseline-ukmo | 29.8 | 1.56 | – | – | 46 |
| 5 | baseline-openmeteo | 29.0 | 1.43 | – | – | 46 |
| 6 | baseline-arome | 28.6 | 1.57 | – | – | 46 |
| 12 | **open-powder-ml** | 20.3 | 1.18 | 0.421 | 0.032 | 55 |

### era5 — **#1** of 17 (Powder Accuracy 29.9, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | **open-powder-ml** | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |

### japan — **#4** of 18 (Powder Accuracy 40.8, 32 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 54.7 | 1.80 | 0.718 | 0.039 | 8 |
| 2 | house-analog | 51.5 | 1.91 | 0.754 | 0.048 | 8 |
| 3 | deep-powder | 50.3 | 0.89 | 0.319 | 0.025 | 31 |
| 4 | **open-powder-ml** | 40.8 | 1.01 | 0.341 | 0.027 | 32 |
| 5 | house-blend | 39.8 | 1.04 | 0.465 | 0.030 | 32 |
| 6 | baseline-ukmo | 33.4 | 1.20 | – | – | 32 |

### nohrsc — **#3** of 21 (Powder Accuracy 25.6, 26 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 27.5 | 0.76 | 0.344 | 0.021 | 26 |
| 2 | baseline-consensus | 26.5 | 0.79 | – | – | 26 |
| 3 | **open-powder-ml** | 25.6 | 0.79 | 0.291 | 0.019 | 26 |
| 4 | baseline-nbm | 23.9 | 0.69 | – | – | 26 |
| 5 | baseline-icon | 23.5 | 0.81 | – | – | 25 |
| 6 | baseline-ecmwf | 23.1 | 0.82 | – | – | 26 |

### nordic — **#7** of 17 (Powder Accuracy 14.9, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 37.0 | 0.38 | 0.147 | 0.000 | 31 |
| 2 | house-gbm | 20.9 | 0.43 | 0.154 | 0.000 | 9 |
| 3 | baseline-consensus | 18.6 | 0.49 | – | – | 33 |
| 4 | baseline-openmeteo | 17.3 | 0.50 | – | – | 33 |
| 5 | house-analog | 15.6 | 0.46 | 0.162 | 0.000 | 9 |
| 6 | baseline-ukmo | 15.4 | 0.50 | – | – | 33 |
| 7 | **open-powder-ml** | 14.9 | 0.51 | 0.190 | 0.001 | 33 |

### observers — **#17** of 21 (Powder Accuracy -2.5, 62 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 42.5 | 0.70 | 0.254 | 0.026 | 38 |
| 2 | open-powder-ensemble | 31.6 | 0.59 | 0.202 | 0.017 | 59 |
| 3 | baseline-consensus | 26.4 | 0.52 | – | – | 59 |
| 4 | house-gbm | 24.2 | 0.84 | 0.367 | 0.030 | 34 |
| 5 | house-analog | 23.9 | 0.85 | 0.370 | 0.031 | 34 |
| 6 | baseline-icon | 21.2 | 0.58 | – | – | 58 |
| 17 | **open-powder-ml** | -2.5 | 0.60 | 0.210 | 0.016 | 62 |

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

### resorts-na — **#12** of 22 (Powder Accuracy 10.1, 56 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.9 | 2.00 | 0.783 | 0.060 | 24 |
| 2 | house-analog | 34.6 | 2.21 | 0.820 | 0.059 | 24 |
| 3 | deep-powder | 28.7 | 1.83 | 0.689 | 0.056 | 40 |
| 4 | baseline-wpc | 25.8 | 1.72 | 0.719 | 0.057 | 27 |
| 5 | open-powder-ensemble | 24.0 | 1.62 | 0.647 | 0.052 | 56 |
| 6 | baseline-consensus | 24.0 | 1.81 | – | – | 49 |
| 12 | **open-powder-ml** | 10.1 | 1.72 | 0.665 | 0.051 | 56 |

### stations — **#5** of 25 (Powder Accuracy 30.8, 65 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.4 | 1.11 | 0.400 | 0.035 | 41 |
| 2 | house-analog | 35.0 | 1.28 | 0.469 | 0.039 | 49 |
| 3 | house-gbm | 34.5 | 1.25 | 0.467 | 0.039 | 49 |
| 4 | baseline-consensus | 34.2 | 1.14 | – | – | 64 |
| 5 | **open-powder-ml** | 30.8 | 1.20 | 0.428 | 0.029 | 65 |
| 6 | baseline-wpc | 30.0 | 0.93 | 0.355 | 0.018 | 26 |

### world — **#2** of 17 (Powder Accuracy 53.5, 28 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 54.4 | 0.86 | 0.332 | 0.036 | 27 |
| 2 | **open-powder-ml** | 53.5 | 0.75 | 0.318 | 0.038 | 28 |
| 3 | baseline-consensus | 46.6 | 0.91 | – | – | 29 |
| 4 | baseline-ukmo | 46.1 | 1.09 | – | – | 29 |
| 5 | baseline-aifs | 41.5 | 1.24 | – | – | 29 |
| 6 | baseline-ecmwf | 39.6 | 1.03 | – | – | 29 |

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
