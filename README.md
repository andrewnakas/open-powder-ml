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
_Updated 2026-12-02 17:02 UTC from PowderBench leaderboards._

### alps — **#10** of 16 (Powder Accuracy 7.1, 26 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 49.5 | 1.99 | 0.689 | 0.066 | 11 |
| 2 | baseline-openmeteo | 24.0 | 1.67 | – | – | 17 |
| 3 | baseline-ukmo | 23.9 | 1.86 | – | – | 17 |
| 4 | baseline-consensus | 23.6 | 1.75 | – | – | 17 |
| 5 | baseline-icon | 23.0 | 1.69 | – | – | 17 |
| 6 | house-blend | 22.2 | 1.68 | 0.737 | 0.074 | 17 |
| 10 | **open-powder-ml** | 7.1 | 1.14 | 0.416 | 0.034 | 26 |

### era5 — **#1** of 17 (Powder Accuracy 29.9, 7 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | **open-powder-ml** | 29.9 | 0.06 | 0.023 | 0.000 | 7 |
| 2 | house-analog | 28.2 | 0.08 | 0.032 | 0.000 | 8 |
| 3 | house-gbm | 18.2 | 0.08 | 0.027 | 0.000 | 7 |
| 4 | baseline-icon | 5.3 | 0.11 | – | – | 10 |
| 5 | baseline-ecmwf | 0.6 | 0.13 | – | – | 9 |
| 6 | baseline-climatology | 0.0 | 0.92 | 0.362 | 0.029 | 114 |

### japan — **#None** of 15 (Powder Accuracy 24.2, 3 rounds, not yet ranked)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| None | **open-powder-ml** | 24.2 | 0.82 | 0.273 | 0.001 | 3 |
| None | house-blend | 23.0 | 0.82 | 0.346 | 0.000 | 3 |
| None | baseline-openmeteo | 19.3 | 0.84 | – | – | 3 |
| None | deep-powder | 18.4 | 1.03 | 0.351 | 0.000 | 2 |
| None | baseline-gfs | 17.6 | 0.89 | – | – | 3 |
| None | baseline-gem | 17.0 | 0.89 | – | – | 3 |

### nordic — **#None** of 14 (Powder Accuracy 6.3, 4 rounds, not yet ranked)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| None | baseline-zeros | 16.7 | 0.22 | 0.111 | 0.000 | 4 |
| None | baseline-icon | 16.4 | 0.20 | – | – | 4 |
| None | baseline-gfs | 15.8 | 0.21 | – | – | 4 |
| None | baseline-consensus | 9.2 | 0.22 | – | – | 4 |
| None | baseline-persistence | 6.8 | 0.24 | – | – | 4 |
| None | **open-powder-ml** | 6.3 | 0.23 | 0.089 | 0.001 | 4 |

### observers — **#17** of 20 (Powder Accuracy -21.6, 33 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 79.8 | 0.33 | 0.136 | 0.009 | 9 |
| 2 | house-gbm | 61.7 | 0.56 | 0.253 | 0.000 | 5 |
| 3 | house-analog | 60.2 | 0.59 | 0.259 | 0.000 | 5 |
| 4 | open-powder-ensemble | 45.2 | 0.25 | 0.094 | 0.003 | 30 |
| 5 | baseline-consensus | 31.2 | 0.25 | – | – | 30 |
| 6 | baseline-icon | 26.0 | 0.31 | – | – | 30 |
| 17 | **open-powder-ml** | -21.6 | 0.35 | 0.126 | 0.003 | 33 |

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

### resorts-na — **#13** of 18 (Powder Accuracy -17.4, 27 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | baseline-icon | 19.6 | 1.29 | – | – | 20 |
| 2 | baseline-wpc | 17.5 | 1.43 | 0.630 | 0.048 | 15 |
| 3 | deep-powder | 17.4 | 1.38 | 0.546 | 0.054 | 11 |
| 4 | baseline-ecmwf | 16.9 | 1.15 | – | – | 13 |
| 5 | baseline-consensus | 16.3 | 1.28 | – | – | 20 |
| 6 | baseline-aifs | 15.0 | 1.34 | – | – | 20 |
| 13 | **open-powder-ml** | -17.4 | 1.53 | 0.611 | 0.045 | 27 |

### stations — **#11** of 20 (Powder Accuracy 21.5, 36 rounds)

| # | team | Powder Accuracy | MAE | pinball | Brier₆ | rounds |
|---|---|---|---|---|---|---|
| 1 | deep-powder | 49.0 | 0.96 | 0.343 | 0.030 | 12 |
| 2 | house-analog | 36.8 | 1.04 | 0.379 | 0.024 | 20 |
| 3 | baseline-consensus | 36.4 | 0.86 | – | – | 35 |
| 4 | house-gbm | 34.8 | 0.98 | 0.371 | 0.021 | 20 |
| 5 | house-blend | 32.3 | 0.89 | 0.395 | 0.026 | 33 |
| 6 | baseline-wpc | 31.2 | 0.83 | 0.321 | 0.015 | 24 |
| 11 | **open-powder-ml** | 21.5 | 1.17 | 0.415 | 0.023 | 36 |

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
