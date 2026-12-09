# SolarMagix: PV inverters, plants and weather

The core dataset of the PV problems: production and telemetry of **inverters at several PV
stations** of different manufacturers and locations, fused with **weather data**. Published
as a data article in *Data in Brief* (2026); the challenge subsets are cut from it.

Used by **problem A** (PV inverters) and **problem B** (PV plants) of the
[challenge](../../challenge/simplified-challenge.md), and by the optional anomaly-detection task.

> **Status:** the challenge subsets **S1** (train), **S2** (validation, targets included) and
> **H** (hold-out, targets withheld) are released from **30 November 2026** (tentative);
> **S3** (newer data) follows at the end of February 2027. This folder will receive them, in
> the same layout as the other datasets.

## At a glance (from the data article)

| | |
|---|---|
| Content | PV system performance data of multiple stations fused with weather data; cleaned and aggregated views plus raw telemetry |
| Station level | 13,193 rows of station-level production and weather |
| Inverter level | 88,285 rows of inverter-level production and weather |
| Raw telemetry | More than 1.2 million rows of granular, unfiltered telemetry |
| Quality work | Timestamp alignment, inconsistent granularity across manufacturers, cleaning and aggregation |
| Article | <https://doi.org/10.1016/j.dib.2026.112830>, open access at <https://pmc.ncbi.nlm.nih.gov/articles/PMC13264133/>; its data availability section links the public files |

## Challenge subsets (planned layout)

```
solarmagix/
├── README.md
├── raw/            the published files, unchanged
├── processed/      S1/, S2/, H/ (and S3/ later), one file per subset and resolution
└── summary/        coverage per inverter and plant, gaps, capacities
```

| Subset | Contents | Targets |
|---|---|---|
| S1 | Training period: inverters of several plants | Included |
| S2 | Validation period of the same inverters | Included |
| H | Other inverters of seen plants, and unseen plants | **Withheld** |
| S3 | Newer data of the same inverters and plants (after the code freeze) | Withheld until scoring |

## Database export: hourly plant, inverter and weather data

Hourly production of the real SolarMagix plants **and of each of their inverters**, with the
**weather** at each plant, exported from the SolarMagix database with masked names by
[export_solarmagix/](../../export_solarmagix/README.md). This is newer and separate from the
*Data in Brief* files; the S1 / S2 / H subsets will be cut later. Capacities come from
`export_solarmagix/plants_inverter_configs.yaml`, not from the database.

| File | Content |
|---|---|
| `raw/db/plant_hourly_energy.csv` | the plant view's rows unchanged, one per plant and ended UTC hour |
| `raw/db/inverter_hourly_energy.csv` | the inverter view's rows unchanged, one per inverter and ended UTC hour |
| `raw/db/weather_open_meteo_previous_runs.csv`, `raw/db/weather_open_meteo_era5.csv` | forecast (issued ≥ 1 day before) and ERA5 weather rows as stored, one column per variable |
| `raw/db/plants.csv`, `raw/db/inverters.csv`, `raw/db/manifest.json` | aliases, capacities, periods; export time, sources, location match, capacity check |
| `processed/pv/plants_hourly_energy.csv` | **PV production** use case: plant PV energy in kWh + `pv_kwh_per_kwp` + weather |
| `processed/pv/inverters_hourly_energy.csv` | PV use case: inverter energy in kWh + `ac_kwh_per_kwp` + weather |
| `processed/pv/normalized/plants_hourly_energy_per_kwp.csv`, `…/inverters_hourly_energy_per_kwp.csv` | the same divided by plant / inverter capacity (kWh/kWp) + weather |
| `processed/export/plants_hourly_energy.csv` | **grid export** use case: plant export energy in kWh + `export_kwh_per_kwp` + load + weather |
| `processed/export/normalized/plants_hourly_energy_per_kwp.csv` | export / plant capacity (kWh/kWp) + weather |
| `processed/weather_hourly.csv` | every `prevday_` and `era5_` weather variable, per plant and hour |
| `processed/plants.csv`, `processed/inverters.csv` | capacity, period, hours with data, energy, specific yield, quality counts |
| `summary/plants_hourly_monthly_coverage.csv`, `summary/inverters_hourly_monthly_coverage.csv` | the same per month |

| Plant | Capacity kW | Inverters × kW | Weather (`prevday_`; `era5_` the same unless noted) | Note |
|---|---|---|---|---|
| plant_01 | 1300 | 13 × 100 | from 2024-03-28 | |
| plant_02 | 990 | 9 × 110 | from 2024-12-03; `era5_` blank on 2026-11-17 (failed load) | |
| plant_03 | 6300 | 18 × 350 | from 2026-09-23 | has a battery: export ≠ PV |
| plant_04 | 100 | 1 × 100 | from 2026-11-13, whole period | one PV inverter; also has a battery |
| plant_05 | 990 | 9 × 110 | from 2024-01-19; `era5_` from 2023-11-02 | inverter data from 2023-11: the first ~2.5 months have `era5_` only |

Every plant and inverter has a complete hourly grid from its first to its last exported hour; an
hour without data is blank. kWh in one hour = mean kW, so kWh/kWp is the hour's capacity factor.
No `local_timestamp` column: derive local time from `timestamp_utc` in Europe/Skopje if needed.

Two use cases, one folder each (`build_solarmagix.py --target pv|export|both`, default both):
**`pv/`** to forecast PV production (meter `pv_active_power`, the sum of the inverters; plant and
inverter level) and **`export/`** to forecast the energy delivered to the grid (meter
`plant_export`; plant level only, inverters have no export meter). Export is lower than production
(self-consumption, losses, export cap) and, at plants with a battery (plant_03, plant_04), can
differ from it a lot.

Columns of `processed/pv/plants_hourly_energy.csv`: `timestamp_utc`, `plant`, `pv_energy_kwh`,
`pv_kwh_per_kwp`, `pv_missing_seconds` (seconds of the hour the meter did not cover: 0 complete,
3600 none), `pv_sample_count`, then weather.

Columns of `processed/export/plants_hourly_energy.csv`: `timestamp_utc`, `plant`,
`export_energy_kwh` (to the grid, negative = import, includes the battery), `export_kwh_per_kwp`,
`export_missing_seconds`, `export_sample_count`, `load_energy_kwh` (net on-site load computed by
the database), then weather.

Columns of `processed/pv/inverters_hourly_energy.csv`: `timestamp_utc`, `plant`, `inverter`
(`plant_01_inv_01`, ...), `ac_energy_kwh` (AC energy, signed: night self-consumption is negative),
`dc_energy_kwh` (blank where the inverter reports no DC power), `ac_kwh_per_kwp`, `missing_seconds`,
`dc_missing_seconds`, `sample_count`, `dc_sample_count`, then weather.

The normalised tables keep `timestamp_utc`, `plant` (`inverter`), `capacity_kw` (the divisor),
the target's kWh/kWp (`pv_kwh_per_kwp` or `export_kwh_per_kwp`; inverters `ac_kwh_per_kwp` and
`dc_kwh_per_kwp`), its missing-seconds column(s) and the weather. `processed/plants.csv` and the
summaries cover both meters.

**Weather columns** are `<source>_<variable>` on hour-start UTC intervals:
`prevday_` (Open-Meteo Previous Runs, the forecast issued at least one day before the hour) and
`era5_` (ERA5 reanalysis: measured weather of the hour, published ~5 days later, so the latest days
are blank). **Only `prevday_` may be a forecast input**; `era5_` describes the hour itself
(leakage) and is for training, diagnostics and performance ratios. Satellite weather and the live
forecast are not exported.
Radiation (W/m², `global_tilted_irradiance` at 25° tilt facing south), precipitation and snowfall
are the hour's mean/sum; temperature (°C), humidity (%), cloud cover (%) and wind (km/h) are the
mean over the hour. The energy tables carry a subset (radiation, temperature, humidity, cloud
cover, wind, precipitation, snow); `weather_hourly.csv` has all variables. Inverters get their
plant's weather. Weather is blank before its first stored hour for that plant.

Known problems (copied, not cleaned):

- **Night hours are blank, not 0**, for plants whose inverters stop reporting after sunset
  (`pv_missing_seconds` = 3600). Treat them as 0 when the sun is below the horizon.
- **plant_01, Dec 2024 – Jan 2025: 12 hours of ~179,000 kWh**, a counter artefact (capacity
  1,300 kWp). It also inflates the monthly totals in the summary. Remove before training.
- **Partial hours**: `pv_missing_seconds` > 0 means the value covers only part of the hour.
  plant_01 had sparse sampling until early 2025 (few gap-free hours).
- plant_02 slightly exceeds its kWp in 11 clear spring hours (up to 1,032 kWh): plausible for the
  DC rating, kept.

## Potential targets

| Target | Problem | Notes |
|---|---|---|
| Energy per inverter, 5-min (A1), aggregated to 15-min (A2) or 1-hour (A3) | A | Inverters differ in size: forecast **per kWp installed** or use MASE / nMAE |
| Hourly production of a whole plant (sum of its inverters) | B | Smoother than single inverters; hold-out = unseen plants |
| Imbalance cost of the day-ahead forecast | A, B | Needs the MEPSO imbalance price ([mepso](../mepso/README.md)) and HUPX ([energy-prices](../energy-prices/README.md)) |
| Underperforming inverters, frozen sensors, outages, clipping | optional | Compare an inverter with its neighbours in the same plant: they share the weather |

Inputs known at t0: past production, AC/DC current and voltage, inverter temperature and
status, measured plant weather up to t0. For the horizon only **forecast** weather (issued
before t0) and solar geometry are allowed: measured weather and other inverters' production
after t0 are leakage. Baselines: seasonal naive (same time yesterday), SMA and EMA over the
same time of day, clear-sky persistence.

**Normalise per installed capacity.** Several inverters of one plant, or several plants in
one balancing group, are combined by summing capacity × per-kWp forecast. That is how a PV
forecast becomes the schedule of a balancing group (see
[MEPSO: link to PV production](../mepso/README.md#link-to-pv-production-balancing-groups)).

## Cite

If you use this dataset, please cite:

Daskalov, A., Dimitrova, M., Atanasovska, T., Lameski, P., Risteska Stojkoska, B., &
Zdravevski, E. (2026). SolarMagix: An integrated multi-station photovoltaic and weather
dataset for solar energy forecasting, fault detection, and anomaly analysis. *Data in Brief*,
67, 112830. <https://doi.org/10.1016/j.dib.2026.112830>

```bibtex
@article{daskalov2026solarmagix,
  title   = {{SolarMagix}: An integrated multi-station photovoltaic and weather dataset for solar energy forecasting, fault detection, and anomaly analysis},
  author  = {Daskalov, Andrej and Dimitrova, Marija and Atanasovska, Tijana and Lameski, Petre and Risteska Stojkoska, Biljana and Zdravevski, Eftim},
  journal = {Data in Brief},
  volume  = {67},
  pages   = {112830},
  year    = {2026},
  doi     = {10.1016/j.dib.2026.112830},
  pmid    = {42293442},
  pmcid   = {PMC13264133},
  url     = {https://pmc.ncbi.nlm.nih.gov/articles/PMC13264133/}
}
```
