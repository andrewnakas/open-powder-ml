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
_Updated 2026-12-27 01:22 UTC from PowderBench leaderboards._

### alps — **#14** of 19 (Powder Accuracy 23.6, 51 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 48.8 | 1.33 | 0.478 | 0.042 | 36 |
| 2 | baseline-consensus | 39.0 | 1.37 | – | – | 42 |
| 3 | baseline-openmeteo | 36.4 | 1.36 | – | – | 42 |
| 4 | house-blend | 36.3 | 1.34 | 0.615 | 0.057 | 42 |
| 5 | baseline-icon | 35.9 | 1.37 | – | – | 42 |
| 6 | baseline-ukmo | 35.4 | 1.53 | – | – | 42 |
| 14 | **open-powder-ml** | 23.6 | 1.15 | 0.409 | 0.032 | 51 |

### era5 — **#1** of 17 (Powder Accuracy 29.9, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | **open-powder-ml** | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |

### japan — **#2** of 18 (Powder Accuracy 41.4, 28 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 51.0 | 0.65 | 0.236 | 0.020 | 27 |
| 2 | **open-powder-ml** | 41.4 | 0.74 | 0.249 | 0.023 | 28 |
| 3 | house-blend | 40.4 | 0.77 | 0.347 | 0.027 | 28 |
| 4 | baseline-gem | 35.2 | 0.88 | – | – | 28 |
| 5 | baseline-ukmo | 34.8 | 0.87 | – | – | 28 |
| 6 | baseline-consensus | 33.7 | 0.87 | – | – | 28 |

### nohrsc — **#4** of 17 (Powder Accuracy 29.0, 22 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 32.5 | 0.71 | 0.319 | 0.020 | 22 |
| 2 | baseline-nbm | 30.2 | 0.63 | – | – | 22 |
| 3 | baseline-consensus | 29.5 | 0.75 | – | – | 22 |
| 4 | **open-powder-ml** | 29.0 | 0.75 | 0.275 | 0.017 | 22 |
| 5 | baseline-icon | 28.4 | 0.76 | – | – | 21 |
| 6 | baseline-ecmwf | 26.2 | 0.78 | – | – | 22 |

### nordic — **#6** of 17 (Powder Accuracy 13.9, 29 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 39.2 | 0.38 | 0.148 | 0.000 | 27 |
| 2 | baseline-consensus | 18.7 | 0.50 | – | – | 29 |
| 3 | baseline-openmeteo | 16.5 | 0.52 | – | – | 29 |
| 4 | house-gbm | 16.2 | 0.52 | 0.182 | 0.000 | 5 |
| 5 | baseline-icon | 15.7 | 0.53 | – | – | 29 |
| 6 | **open-powder-ml** | 13.9 | 0.53 | 0.198 | 0.001 | 29 |

### observers — **#17** of 21 (Powder Accuracy -4.4, 58 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 42.4 | 0.69 | 0.249 | 0.025 | 34 |
| 2 | open-powder-ensemble | 32.1 | 0.55 | 0.190 | 0.015 | 55 |
| 3 | baseline-consensus | 26.9 | 0.49 | – | – | 55 |
| 4 | house-analog | 23.6 | 0.83 | 0.367 | 0.030 | 30 |
| 5 | house-gbm | 23.3 | 0.84 | 0.366 | 0.030 | 30 |
| 6 | baseline-icon | 21.0 | 0.56 | – | – | 54 |
| 17 | **open-powder-ml** | -4.4 | 0.57 | 0.200 | 0.014 | 58 |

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

### resorts-na — **#12** of 21 (Powder Accuracy 7.3, 52 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 39.6 | 1.99 | 0.787 | 0.058 | 20 |
| 2 | house-analog | 33.4 | 2.18 | 0.816 | 0.057 | 20 |
| 3 | deep-powder | 26.8 | 1.80 | 0.676 | 0.053 | 36 |
| 4 | baseline-wpc | 23.2 | 1.65 | 0.696 | 0.051 | 24 |
| 5 | baseline-consensus | 23.1 | 1.74 | – | – | 45 |
| 6 | baseline-icon | 22.8 | 1.82 | – | – | 44 |
| 12 | **open-powder-ml** | 7.3 | 1.69 | 0.651 | 0.049 | 52 |

### stations — **#6** of 24 (Powder Accuracy 29.5, 61 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.2 | 1.08 | 0.389 | 0.034 | 37 |
| 2 | house-analog | 34.6 | 1.24 | 0.456 | 0.038 | 45 |
| 3 | baseline-consensus | 34.0 | 1.09 | – | – | 60 |
| 4 | house-gbm | 33.9 | 1.21 | 0.454 | 0.038 | 45 |
| 5 | baseline-wpc | 29.8 | 0.88 | 0.339 | 0.016 | 25 |
| 6 | **open-powder-ml** | 29.5 | 1.19 | 0.422 | 0.028 | 61 |

### world — **#5** of 15 (Powder Accuracy 58.1, 25 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 62.6 | 0.77 | 0.285 | 0.041 | 24 |
| 2 | baseline-consensus | 60.8 | 0.89 | – | – | 25 |
| 3 | baseline-icon | 59.4 | 0.88 | – | – | 25 |
| 4 | baseline-openmeteo | 59.3 | 0.87 | – | – | 25 |
| 5 | **open-powder-ml** | 58.1 | 0.70 | 0.300 | 0.043 | 25 |
| 6 | baseline-ukmo | 57.4 | 1.05 | – | – | 25 |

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
