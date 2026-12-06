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
_Updated 2026-12-06 02:45 UTC from PowderBench leaderboards._

### alps — **#12** of 16 (Powder Accuracy 12.1, 29 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 51.9 | 1.60 | 0.557 | 0.052 | 14 |
| 2 | baseline-consensus | 29.0 | 1.51 | – | – | 20 |
| 3 | baseline-ukmo | 28.8 | 1.61 | – | – | 20 |
| 4 | baseline-openmeteo | 28.8 | 1.45 | – | – | 20 |
| 5 | baseline-icon | 28.2 | 1.47 | – | – | 20 |
| 6 | house-blend | 26.9 | 1.46 | 0.654 | 0.063 | 20 |
| 12 | **open-powder-ml** | 12.1 | 1.04 | 0.381 | 0.030 | 29 |

### era5 — **#1** of 17 (Powder Accuracy 29.9, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | **open-powder-ml** | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |

### japan — **#2** of 15 (Powder Accuracy 32.4, 6 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 33.7 | 0.91 | 0.315 | 0.034 | 5 |
| 2 | **open-powder-ml** | 32.4 | 0.89 | 0.294 | 0.033 | 6 |
| 3 | house-blend | 31.5 | 0.87 | 0.368 | 0.040 | 6 |
| 4 | baseline-ecmwf | 27.7 | 0.92 | – | – | 6 |
| 5 | baseline-ukmo | 27.3 | 0.93 | – | – | 6 |
| 6 | baseline-openmeteo | 27.3 | 0.90 | – | – | 6 |

### nordic — **#6** of 14 (Powder Accuracy 6.8, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 17.9 | 0.38 | 0.147 | 0.000 | 5 |
| 2 | baseline-icon | 11.7 | 0.39 | – | – | 7 |
| 3 | baseline-consensus | 10.8 | 0.37 | – | – | 7 |
| 4 | house-blend | 9.4 | 0.37 | 0.158 | 0.000 | 7 |
| 5 | baseline-gfs | 8.1 | 0.39 | – | – | 7 |
| 6 | **open-powder-ml** | 6.8 | 0.38 | 0.152 | 0.002 | 7 |

### observers — **#17** of 20 (Powder Accuracy -27.0, 36 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 60.0 | 0.41 | 0.155 | 0.007 | 12 |
| 2 | open-powder-ensemble | 35.5 | 0.31 | 0.116 | 0.003 | 33 |
| 3 | baseline-consensus | 24.2 | 0.30 | – | – | 33 |
| 4 | house-gbm | 23.9 | 0.66 | 0.301 | 0.003 | 8 |
| 5 | house-analog | 22.0 | 0.69 | 0.296 | 0.003 | 8 |
| 6 | baseline-icon | 18.6 | 0.37 | – | – | 33 |
| 17 | **open-powder-ml** | -27.0 | 0.41 | 0.147 | 0.003 | 36 |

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

### resorts-na — **#12** of 18 (Powder Accuracy -14.0, 30 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-icon | 18.2 | 1.31 | – | – | 23 |
| 2 | deep-powder | 18.2 | 1.34 | 0.524 | 0.049 | 14 |
| 3 | baseline-wpc | 17.5 | 1.43 | 0.630 | 0.048 | 15 |
| 4 | baseline-ecmwf | 17.5 | 1.16 | – | – | 16 |
| 5 | baseline-consensus | 16.9 | 1.27 | – | – | 23 |
| 6 | baseline-aifs | 15.6 | 1.33 | – | – | 23 |
| 12 | **open-powder-ml** | -14.0 | 1.50 | 0.592 | 0.044 | 30 |

### stations — **#11** of 20 (Powder Accuracy 21.3, 39 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 45.6 | 0.96 | 0.341 | 0.025 | 15 |
| 2 | baseline-consensus | 34.2 | 0.89 | – | – | 38 |
| 3 | house-analog | 32.9 | 1.06 | 0.386 | 0.022 | 23 |
| 4 | house-gbm | 31.6 | 1.01 | 0.376 | 0.019 | 23 |
| 5 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 6 | house-blend | 27.3 | 0.95 | 0.424 | 0.025 | 36 |
| 11 | **open-powder-ml** | 21.3 | 1.17 | 0.411 | 0.021 | 39 |

### world — **#None** of 14 (Powder Accuracy 50.0, 3 rounds, not yet ranked)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| None | baseline-consensus | 50.0 | 0.13 | – | – | 3 |
| None | baseline-gem | 50.0 | 0.13 | – | – | 3 |
| None | baseline-gfs | 50.0 | 0.13 | – | – | 3 |
| None | baseline-icon | 50.0 | 0.13 | – | – | 3 |
| None | baseline-openmeteo | 50.0 | 0.13 | – | – | 3 |
| None | baseline-zeros | 50.0 | 0.13 | 0.066 | 0.000 | 3 |
| None | **open-powder-ml** | 50.0 | 0.13 | 0.062 | 0.001 | 3 |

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
