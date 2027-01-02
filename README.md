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
_Updated 2027-01-02 02:24 UTC from PowderBench leaderboards._

### alps — **#12** of 19 (Powder Accuracy 19.2, 57 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 43.1 | 1.28 | 0.462 | 0.040 | 42 |
| 2 | baseline-consensus | 33.8 | 1.35 | – | – | 48 |
| 3 | baseline-ukmo | 28.7 | 1.51 | – | – | 48 |
| 4 | house-blend | 28.4 | 1.34 | 0.612 | 0.056 | 48 |
| 5 | baseline-arome | 27.6 | 1.53 | – | – | 48 |
| 6 | baseline-openmeteo | 25.4 | 1.40 | – | – | 48 |
| 12 | **open-powder-ml** | 19.2 | 1.16 | 0.412 | 0.031 | 57 |

### era5 — **#1** of 17 (Powder Accuracy 29.9, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | **open-powder-ml** | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |

### japan — **#4** of 18 (Powder Accuracy 38.6, 34 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 48.7 | 0.99 | 0.354 | 0.031 | 33 |
| 2 | house-gbm | 45.3 | 2.07 | 0.812 | 0.054 | 10 |
| 3 | house-analog | 42.6 | 2.16 | 0.847 | 0.065 | 10 |
| 4 | **open-powder-ml** | 38.6 | 1.14 | 0.389 | 0.034 | 34 |
| 5 | house-blend | 37.6 | 1.18 | 0.526 | 0.036 | 34 |
| 6 | baseline-ukmo | 30.5 | 1.36 | – | – | 34 |

### nohrsc — **#3** of 21 (Powder Accuracy 26.2, 28 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 28.0 | 0.79 | 0.361 | 0.022 | 28 |
| 2 | baseline-consensus | 27.3 | 0.81 | – | – | 28 |
| 3 | **open-powder-ml** | 26.2 | 0.82 | 0.305 | 0.020 | 28 |
| 4 | baseline-nbm | 24.2 | 0.73 | – | – | 28 |
| 5 | baseline-ecmwf | 23.7 | 0.86 | – | – | 28 |
| 6 | baseline-icon | 23.4 | 0.86 | – | – | 27 |

### nordic — **#6** of 18 (Powder Accuracy 13.5, 35 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 36.0 | 0.38 | 0.147 | 0.000 | 33 |
| 2 | house-gbm | 18.1 | 0.44 | 0.156 | 0.000 | 11 |
| 3 | baseline-consensus | 16.5 | 0.49 | – | – | 35 |
| 4 | baseline-openmeteo | 15.5 | 0.50 | – | – | 35 |
| 5 | baseline-ukmo | 14.4 | 0.50 | – | – | 35 |
| 6 | **open-powder-ml** | 13.5 | 0.51 | 0.190 | 0.001 | 35 |

### observers — **#16** of 22 (Powder Accuracy -2.0, 64 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 40.9 | 0.71 | 0.260 | 0.026 | 40 |
| 2 | open-powder-ensemble | 30.6 | 0.60 | 0.210 | 0.017 | 61 |
| 3 | baseline-consensus | 25.9 | 0.54 | – | – | 61 |
| 4 | house-gbm | 23.3 | 0.85 | 0.371 | 0.029 | 36 |
| 5 | house-analog | 23.1 | 0.85 | 0.374 | 0.029 | 36 |
| 6 | baseline-icon | 21.1 | 0.59 | – | – | 60 |
| 16 | **open-powder-ml** | -2.0 | 0.61 | 0.215 | 0.016 | 64 |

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

### resorts-na — **#12** of 22 (Powder Accuracy 11.1, 58 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.9 | 2.00 | 0.779 | 0.060 | 26 |
| 2 | house-analog | 34.8 | 2.20 | 0.820 | 0.059 | 26 |
| 3 | deep-powder | 29.5 | 1.83 | 0.690 | 0.056 | 42 |
| 4 | baseline-wpc | 26.5 | 1.75 | 0.728 | 0.057 | 29 |
| 5 | open-powder-ensemble | 24.6 | 1.64 | 0.652 | 0.053 | 58 |
| 6 | baseline-consensus | 24.4 | 1.83 | – | – | 51 |
| 12 | **open-powder-ml** | 11.1 | 1.73 | 0.669 | 0.052 | 58 |

### stations — **#5** of 25 (Powder Accuracy 31.0, 67 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.7 | 1.13 | 0.407 | 0.035 | 43 |
| 2 | house-analog | 34.6 | 1.33 | 0.498 | 0.039 | 51 |
| 3 | baseline-consensus | 34.5 | 1.16 | – | – | 66 |
| 4 | house-gbm | 34.1 | 1.30 | 0.497 | 0.039 | 51 |
| 5 | **open-powder-ml** | 31.0 | 1.23 | 0.436 | 0.029 | 67 |
| 6 | open-powder-ensemble | 30.1 | 1.25 | 0.443 | 0.031 | 64 |

### world — **#3** of 17 (Powder Accuracy 39.2, 30 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 45.6 | 0.82 | 0.316 | 0.034 | 29 |
| 2 | baseline-consensus | 41.0 | 0.86 | – | – | 31 |
| 3 | **open-powder-ml** | 39.2 | 0.73 | 0.307 | 0.035 | 30 |
| 4 | baseline-ecmwf | 34.5 | 0.98 | – | – | 31 |
| 5 | baseline-ukmo | 32.2 | 1.05 | – | – | 31 |
| 6 | baseline-openmeteo | 30.2 | 0.88 | – | – | 31 |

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
