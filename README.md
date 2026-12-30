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
_Updated 2026-12-30 02:20 UTC from PowderBench leaderboards._

### alps — **#13** of 19 (Powder Accuracy 22.9, 54 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.9 | 1.32 | 0.479 | 0.042 | 38 |
| 2 | baseline-consensus | 37.2 | 1.41 | – | – | 45 |
| 3 | house-blend | 33.9 | 1.38 | 0.634 | 0.059 | 45 |
| 4 | baseline-ukmo | 33.5 | 1.58 | – | – | 45 |
| 5 | baseline-openmeteo | 32.5 | 1.44 | – | – | 45 |
| 6 | baseline-icon | 31.8 | 1.46 | – | – | 45 |
| 13 | **open-powder-ml** | 22.9 | 1.19 | 0.424 | 0.033 | 54 |

### era5 — **#1** of 17 (Powder Accuracy 29.9, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | **open-powder-ml** | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |

### japan — **#4** of 18 (Powder Accuracy 41.9, 30 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 59.1 | 1.75 | 0.711 | 0.040 | 7 |
| 2 | house-analog | 54.7 | 1.89 | 0.756 | 0.050 | 7 |
| 3 | deep-powder | 51.2 | 0.81 | 0.293 | 0.025 | 29 |
| 4 | **open-powder-ml** | 41.9 | 0.92 | 0.309 | 0.028 | 30 |
| 5 | house-blend | 40.4 | 1.00 | 0.448 | 0.030 | 31 |
| 6 | baseline-ukmo | 34.4 | 1.14 | – | – | 31 |

### nohrsc — **#3** of 19 (Powder Accuracy 26.3, 25 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 29.0 | 0.74 | 0.335 | 0.020 | 25 |
| 2 | baseline-consensus | 26.9 | 0.78 | – | – | 25 |
| 3 | **open-powder-ml** | 26.3 | 0.78 | 0.287 | 0.019 | 25 |
| 4 | baseline-nbm | 25.2 | 0.67 | – | – | 25 |
| 5 | baseline-icon | 24.7 | 0.80 | – | – | 24 |
| 6 | baseline-ecmwf | 23.6 | 0.81 | – | – | 25 |

### nordic — **#6** of 17 (Powder Accuracy 15.5, 32 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 37.3 | 0.38 | 0.148 | 0.000 | 29 |
| 2 | house-gbm | 21.1 | 0.44 | 0.155 | 0.000 | 8 |
| 3 | baseline-consensus | 19.7 | 0.48 | – | – | 32 |
| 4 | baseline-openmeteo | 17.7 | 0.50 | – | – | 32 |
| 5 | baseline-icon | 16.2 | 0.52 | – | – | 32 |
| 6 | **open-powder-ml** | 15.5 | 0.51 | 0.191 | 0.001 | 32 |

### observers — **#17** of 21 (Powder Accuracy -3.2, 61 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 41.7 | 0.71 | 0.254 | 0.027 | 37 |
| 2 | open-powder-ensemble | 31.6 | 0.58 | 0.200 | 0.017 | 58 |
| 3 | baseline-consensus | 25.8 | 0.52 | – | – | 58 |
| 4 | house-analog | 22.9 | 0.85 | 0.375 | 0.031 | 33 |
| 5 | house-gbm | 22.7 | 0.86 | 0.373 | 0.031 | 33 |
| 6 | baseline-icon | 20.7 | 0.58 | – | – | 57 |
| 17 | **open-powder-ml** | -3.2 | 0.60 | 0.208 | 0.016 | 61 |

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

### resorts-na — **#12** of 22 (Powder Accuracy 9.2, 55 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 40.4 | 2.01 | 0.785 | 0.060 | 23 |
| 2 | house-analog | 34.0 | 2.22 | 0.823 | 0.059 | 23 |
| 3 | deep-powder | 28.0 | 1.84 | 0.688 | 0.055 | 39 |
| 4 | baseline-wpc | 24.7 | 1.71 | 0.717 | 0.056 | 26 |
| 5 | baseline-consensus | 23.7 | 1.80 | – | – | 48 |
| 6 | open-powder-ensemble | 23.5 | 1.62 | 0.645 | 0.052 | 55 |
| 12 | **open-powder-ml** | 9.2 | 1.72 | 0.663 | 0.051 | 55 |

### stations — **#5** of 25 (Powder Accuracy 30.5, 64 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.6 | 1.12 | 0.402 | 0.036 | 40 |
| 2 | house-analog | 35.0 | 1.28 | 0.472 | 0.039 | 48 |
| 3 | house-gbm | 34.5 | 1.25 | 0.470 | 0.039 | 48 |
| 4 | baseline-consensus | 34.3 | 1.14 | – | – | 63 |
| 5 | **open-powder-ml** | 30.5 | 1.21 | 0.430 | 0.029 | 64 |
| 6 | baseline-wpc | 30.0 | 0.93 | 0.355 | 0.018 | 26 |

### world — **#5** of 17 (Powder Accuracy 53.5, 28 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-consensus | 56.1 | 0.91 | – | – | 28 |
| 2 | baseline-icon | 55.5 | 0.89 | – | – | 28 |
| 3 | baseline-openmeteo | 55.4 | 0.88 | – | – | 28 |
| 4 | deep-powder | 54.4 | 0.86 | 0.332 | 0.036 | 27 |
| 5 | **open-powder-ml** | 53.5 | 0.75 | 0.318 | 0.038 | 28 |
| 6 | baseline-ecmwf | 52.3 | 1.02 | – | – | 28 |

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
