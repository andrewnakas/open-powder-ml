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
_Updated 2026-12-21 01:30 UTC from PowderBench leaderboards._

### alps — **#14** of 19 (Powder Accuracy 21.2, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 59.8 | 1.27 | 0.445 | 0.042 | 18 |
| 2 | baseline-consensus | 39.9 | 1.24 | – | – | 36 |
| 3 | baseline-ukmo | 38.4 | 1.33 | – | – | 36 |
| 4 | baseline-openmeteo | 36.4 | 1.23 | – | – | 36 |
| 5 | house-blend | 36.0 | 1.22 | 0.571 | 0.052 | 36 |
| 6 | baseline-icon | 35.9 | 1.24 | – | – | 36 |
| 14 | **open-powder-ml** | 21.2 | 0.93 | 0.341 | 0.027 | 33 |

### era5 — **#1** of 17 (Powder Accuracy 29.9, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | **open-powder-ml** | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |

### japan — **#8** of 16 (Powder Accuracy 30.4, 9 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 39.0 | 0.62 | 0.281 | 0.020 | 22 |
| 2 | deep-powder | 37.3 | 0.78 | 0.270 | 0.037 | 8 |
| 3 | baseline-gem | 36.4 | 0.66 | – | – | 22 |
| 4 | baseline-ukmo | 34.7 | 0.68 | – | – | 22 |
| 5 | baseline-aifs | 33.8 | 0.70 | – | – | 22 |
| 6 | baseline-consensus | 33.1 | 0.68 | – | – | 22 |
| 8 | **open-powder-ml** | 30.4 | 0.84 | 0.281 | 0.038 | 9 |

### nohrsc — **#None** of 17 (Powder Accuracy 43.7, 3 rounds, not yet ranked)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-blend | 32.7 | 0.60 | 0.261 | 0.015 | 16 |
| 2 | baseline-nbm | 32.6 | 0.53 | – | – | 16 |
| 3 | baseline-consensus | 31.1 | 0.62 | – | – | 16 |
| 4 | baseline-icon | 30.2 | 0.60 | – | – | 15 |
| 5 | baseline-ecmwf | 27.2 | 0.66 | – | – | 16 |
| 6 | baseline-ukmo | 27.0 | 0.67 | – | – | 16 |
| None | **open-powder-ml** | 43.7 | 0.56 | 0.205 | 0.016 | 3 |

### nordic — **#7** of 15 (Powder Accuracy 12.0, 10 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 32.7 | 0.30 | 0.117 | 0.000 | 8 |
| 2 | baseline-consensus | 20.4 | 0.50 | – | – | 23 |
| 3 | baseline-icon | 17.7 | 0.53 | – | – | 23 |
| 4 | baseline-openmeteo | 16.5 | 0.52 | – | – | 23 |
| 5 | house-blend | 13.4 | 0.54 | 0.224 | 0.000 | 23 |
| 6 | baseline-ukmo | 12.8 | 0.53 | – | – | 23 |
| 7 | **open-powder-ml** | 12.0 | 0.36 | 0.138 | 0.001 | 10 |

### observers — **#18** of 21 (Powder Accuracy -18.9, 41 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 54.2 | 0.43 | 0.164 | 0.008 | 17 |
| 2 | open-powder-ensemble | 35.1 | 0.34 | 0.129 | 0.004 | 38 |
| 3 | baseline-consensus | 26.2 | 0.43 | – | – | 49 |
| 4 | house-analog | 25.0 | 0.73 | 0.325 | 0.021 | 24 |
| 5 | house-gbm | 25.0 | 0.73 | 0.325 | 0.021 | 24 |
| 6 | baseline-icon | 20.2 | 0.50 | – | – | 49 |
| 18 | **open-powder-ml** | -18.9 | 0.42 | 0.151 | 0.004 | 41 |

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

### resorts-na — **#16** of 21 (Powder Accuracy -10.4, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | house-gbm | 35.5 | 1.59 | 0.628 | 0.060 | 14 |
| 2 | house-analog | 28.2 | 1.77 | 0.655 | 0.055 | 14 |
| 3 | baseline-icon | 21.2 | 1.50 | – | – | 38 |
| 4 | baseline-consensus | 20.9 | 1.46 | – | – | 39 |
| 5 | baseline-ecmwf | 20.1 | 1.49 | – | – | 32 |
| 6 | baseline-aifs | 18.6 | 1.54 | – | – | 39 |
| 16 | **open-powder-ml** | -10.4 | 1.49 | 0.584 | 0.041 | 33 |

### stations — **#10** of 21 (Powder Accuracy 23.1, 41 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 47.7 | 0.97 | 0.347 | 0.024 | 17 |
| 2 | house-analog | 34.0 | 1.15 | 0.419 | 0.033 | 39 |
| 3 | baseline-consensus | 33.9 | 1.01 | – | – | 54 |
| 4 | house-gbm | 33.3 | 1.11 | 0.415 | 0.033 | 39 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 28.5 | 1.06 | 0.465 | 0.033 | 52 |
| 10 | **open-powder-ml** | 23.1 | 1.17 | 0.412 | 0.022 | 41 |

### world — **#7** of 15 (Powder Accuracy 45.6, 9 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-ecmwf | 51.6 | 1.32 | – | – | 19 |
| 2 | baseline-consensus | 50.9 | 1.18 | – | – | 19 |
| 3 | baseline-openmeteo | 48.9 | 1.16 | – | – | 19 |
| 4 | baseline-icon | 48.8 | 1.17 | – | – | 19 |
| 5 | house-blend | 48.1 | 1.22 | 0.598 | 0.078 | 19 |
| 6 | deep-powder | 45.7 | 0.32 | 0.151 | 0.000 | 8 |
| 7 | **open-powder-ml** | 45.6 | 0.32 | 0.153 | 0.001 | 9 |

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
