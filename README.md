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
_Updated 2026-12-25 02:11 UTC from PowderBench leaderboards._

### alps — **#14** of 19 (Powder Accuracy 23.8, 49 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 50.2 | 1.35 | 0.485 | 0.044 | 34 |
| 2 | baseline-consensus | 40.2 | 1.38 | – | – | 40 |
| 3 | baseline-ukmo | 37.3 | 1.54 | – | – | 40 |
| 4 | baseline-openmeteo | 37.0 | 1.38 | – | – | 40 |
| 5 | house-blend | 36.9 | 1.36 | 0.626 | 0.059 | 40 |
| 6 | baseline-icon | 36.5 | 1.39 | – | – | 40 |
| 14 | **open-powder-ml** | 23.8 | 1.15 | 0.410 | 0.033 | 49 |

### era5 — **#1** of 17 (Powder Accuracy 29.9, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | **open-powder-ml** | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |

### japan — **#2** of 18 (Powder Accuracy 39.1, 26 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 48.9 | 0.66 | 0.240 | 0.022 | 25 |
| 2 | **open-powder-ml** | 39.1 | 0.75 | 0.252 | 0.025 | 26 |
| 3 | house-blend | 38.0 | 0.79 | 0.354 | 0.029 | 26 |
| 4 | baseline-gem | 33.0 | 0.89 | – | – | 26 |
| 5 | baseline-ukmo | 32.2 | 0.88 | – | – | 26 |
| 6 | baseline-consensus | 31.3 | 0.88 | – | – | 26 |

### nohrsc — **#4** of 17 (Powder Accuracy 28.9, 20 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 31.9 | 0.64 | 0.283 | 0.016 | 20 |
| 2 | baseline-nbm | 30.1 | 0.58 | – | – | 20 |
| 3 | baseline-consensus | 29.2 | 0.67 | – | – | 20 |
| 4 | **open-powder-ml** | 28.9 | 0.66 | 0.245 | 0.014 | 20 |
| 5 | baseline-icon | 28.9 | 0.65 | – | – | 19 |
| 6 | baseline-ecmwf | 25.9 | 0.70 | – | – | 20 |

### nordic — **#5** of 17 (Powder Accuracy 14.4, 27 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 39.2 | 0.38 | 0.149 | 0.000 | 25 |
| 2 | baseline-consensus | 19.5 | 0.50 | – | – | 27 |
| 3 | baseline-openmeteo | 17.0 | 0.52 | – | – | 27 |
| 4 | baseline-icon | 15.8 | 0.54 | – | – | 27 |
| 5 | **open-powder-ml** | 14.4 | 0.53 | 0.198 | 0.001 | 27 |
| 6 | baseline-ukmo | 13.5 | 0.53 | – | – | 27 |

### observers — **#17** of 21 (Powder Accuracy -5.4, 56 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 44.0 | 0.69 | 0.247 | 0.026 | 32 |
| 2 | open-powder-ensemble | 32.7 | 0.55 | 0.188 | 0.016 | 53 |
| 3 | baseline-consensus | 27.1 | 0.48 | – | – | 53 |
| 4 | house-analog | 24.5 | 0.83 | 0.369 | 0.030 | 28 |
| 5 | house-gbm | 23.8 | 0.85 | 0.370 | 0.030 | 28 |
| 6 | baseline-icon | 20.7 | 0.55 | – | – | 52 |
| 17 | **open-powder-ml** | -5.4 | 0.57 | 0.198 | 0.015 | 56 |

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

### resorts-na — **#12** of 21 (Powder Accuracy 5.8, 50 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 38.8 | 1.96 | 0.781 | 0.056 | 18 |
| 2 | house-analog | 32.0 | 2.17 | 0.816 | 0.055 | 18 |
| 3 | deep-powder | 25.9 | 1.76 | 0.667 | 0.050 | 34 |
| 4 | baseline-consensus | 22.5 | 1.70 | – | – | 43 |
| 5 | baseline-icon | 22.3 | 1.77 | – | – | 42 |
| 6 | baseline-ecmwf | 21.6 | 1.81 | – | – | 36 |
| 12 | **open-powder-ml** | 5.8 | 1.67 | 0.643 | 0.047 | 50 |

### stations — **#7** of 24 (Powder Accuracy 30.0, 59 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 48.0 | 1.08 | 0.387 | 0.035 | 35 |
| 2 | house-analog | 35.4 | 1.23 | 0.453 | 0.037 | 43 |
| 3 | baseline-consensus | 35.1 | 1.07 | – | – | 58 |
| 4 | house-gbm | 34.8 | 1.20 | 0.451 | 0.037 | 43 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 30.0 | 1.13 | 0.496 | 0.037 | 56 |
| 7 | **open-powder-ml** | 30.0 | 1.18 | 0.420 | 0.028 | 59 |

### world — **#5** of 15 (Powder Accuracy 54.9, 23 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 59.1 | 0.84 | 0.311 | 0.045 | 22 |
| 2 | baseline-consensus | 57.0 | 0.97 | – | – | 23 |
| 3 | baseline-icon | 55.6 | 0.96 | – | – | 23 |
| 4 | baseline-openmeteo | 55.4 | 0.95 | – | – | 23 |
| 5 | **open-powder-ml** | 54.9 | 0.77 | 0.325 | 0.047 | 23 |
| 6 | baseline-ukmo | 54.7 | 1.14 | – | – | 23 |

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
