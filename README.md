# Girona mosquito nowcast: data

Daily estimates of the activity of the tiger mosquito (*Aedes albopictus*) across the province of Girona, for the
province as a whole, for each of its municipalities and for each of its weather cells, from the smart-trap model of the Barcelona mosquito nowcast, fitted to smart traps located in Barcelona municipality and Girona province,
run with the weather of each of the province's weather cells. This repository holds every
estimate published by the site [labs.mosquitoalert.com/girona-nowcast](https://labs.mosquitoalert.com/girona-nowcast/),
and is updated every morning. The site's own code is in
[Mosquito-Alert/girona-nowcast](https://github.com/Mosquito-Alert/girona-nowcast). The site is a preview: it is
still being built, and the files below may change.

The estimates come from the smart-trap model of the article *Nowcasting, Hindcasting, and Forecasting Urban Vector
Mosquitoes for Public Health Decision-Making* (Palmer et al., [preprint](https://doi.org/10.64898/2026.12.19.775505)), developed for the
[Barcelona mosquito nowcast](https://labs.mosquitoalert.com/barcelona-nowcast/). The model is fitted every morning to
smart traps located in Barcelona municipality and Girona province, each trap with the weather of its own place. The model is run here hour by hour at each ERA5-Land weather cell under the
province's built-up areas (squares of 0.1°, about 10 km across), with the cell's weather record and sunrise and
sunset. The province's estimate is the cells' average weighted by the province's built-up area in each (from the
land cover map of the Institut Cartogràfic i Geològic de Catalunya, 2024; a cell that ERA5-Land counts as sea gives
its built-up area to the nearest land cell), taken draw by draw over the model's 200 draws, so that the 90% interval
is the province's. Each municipality's estimate is the same average over the municipality's own built-up areas, and
each weather cell's is the model with that cell's weather alone: from place to place they change only with the weather.
The series was re-issued from 1 January 2025 when the province's cells replaced the weather of
Girona city alone, and issued again on 29 December 2026, from 1 January 2025, when smart traps located in Girona province joined the
model, fitted until then to smart traps located in Barcelona municipality only (`data/runs.csv` says so); the municipalities' and the cells' series were added in December 2026, their
first issue estimating every day from 1 January 2025. The estimates end about six days before the day they are published, as the weather
record does. The days after that, up to the day of publication, are given as provisional estimates, made with the
weather of ECMWF's operational forecast model (IFS) at each cell, adjusted to ERA5-Land (for the day of publication
itself, that morning's forecast). Each morning's issue replaces the provisional days of the day before, and they never enter the
series.

## The files

Everything is plain CSV or JSON, but for the map's image (PNG) and GeoTIFF. Dates are days in Girona. In `data/`,
values are rounded to four significant digits (the probability of a report to three); the archive keeps them as published.

| File | What it holds |
|---|---|
| `data/series_citywide.csv` | The estimates of every day as first published: the expected catch of one smart trap (`smart_trap_catch_mean`), with its 90% interval (`_q05`, `_q95`), and the day each was published (`issue_date`). The days before the site's first run were estimated by that run. |
| `data/provisional_citywide.csv` | The provisional days of the newest issue: the days after the last day of the series, up to the day of publication, with the same columns. Replaced every morning. |
| `data/series_municipalities_YYYY.csv` | The estimates of every day as first published for each municipality of the province, by its code (`muni`, INE's six digits): the expected catch of one smart trap over the municipality's built-up areas (`smart_trap_catch_mean`), with its 90% interval (`_q05`, `_q95`). One file per year. |
| `data/provisional_municipalities.csv` | The provisional days of the newest issue for each municipality, with the same columns. Replaced every morning. |
| `data/series_cells_YYYY.csv` | The same for each weather cell, by its code (`cell`), from that cell's weather alone; `held` marks a day with an hour whose temperature lies beyond those the model was fitted on, taken at the nearest it was. One file per year. |
| `data/provisional_cells.csv` | The provisional days of the newest issue for each weather cell. Replaced every morning. |
| `data/cells.json` | What the cells' files are: the number of cells, the grid's step, the years and days they cover, and the provisional days. |
| `data/geo/cells.geojson` | The weather cells' squares (ERA5-Land, 0.1°), with their codes and grid points (`cell`, `latitude`, `longitude`); `sea` would mark a square that ERA5-Land counts as sea, drawn with a neighbouring cell's values, and is false for all: every square here has weather of its own. |
| `data/hourly_citywide.csv` | The hourly forecast of the newest issue: the expected catch of one smart trap in each hour of the day of publication and the six days after it, with its 90% interval, from that morning's ECMWF forecast (IFS) adjusted to ERA5-Land. Each row is an hour, given by its start in UTC (`time_utc`) and in Girona (`date`, `hour`); `latest.json` gives each day's sunrise, sunset and total. Replaced every morning. |
| `data/season.csv` | The season as each morning's issue saw it: start, end, peak and threshold, by the article's rule. |
| `data/check_trap.csv` | The check against the smart trap of the Marimurtra Botanical Garden in Blanes, one of the model's traps since 29 December 2026, so not an independent check: for each whole week of its work (`year`; `week`, its Monday), the female *Aedes* mosquitoes it caught (`caught`), the expected catch at its weather cell at the trap's own level (`expected`) and at the level of the model's average smart trap (`expected_model`). Every day between the trap's first and last record of a year counts as a day of work: the trap sends no test signal. Replaced every morning. |
| `data/check_trap.json` | What the check holds: the trap's place in each language, its weather cell, its level against the model's average smart trap with its 95% interval, the weeks, the catch and the Spearman correlation of each year, the days counted, and the day the trap joined the model (`in_model_since`). |
| `data/runs.csv` | One line for each morning's run: when it started and what it did. |
| `data/latest.json` | The newest issue at a glance. |
| `archive/as_issued/YYYY/MM/DD/` | Every morning's issue since the re-issue of 29 December 2026, exactly as published, never revised (the issues before it are in the repository's history): the new days of the series, the provisional days, the municipalities' and the weather cells' new days and provisional days (`series_municipalities.csv`, `series_cells.csv` and their `provisional_` files), the hourly forecast (`hourly_citywide.csv`, and `hourly_days.csv` with each day's sunrise, sunset and total), the run's record (the newest data of each source and the model's summary) and checksums (`SHA256SUMS`). On a morning when the weather record has not advanced, no day enters the series. |
| `data/municipalities_YYYY.csv` | Every municipality of the province of Girona, by its code (`muni`), with its name and comarca and the year (`year`): whether the tiger mosquito is recorded there by the end of the year (`in_range`) and how (`confirmed_by`: `status`, in Mosquito Alert's map of the species' status by municipality; `reports`, by a confirmed report; `both`), its status in that map (`status`: established, introduced or reported), and the year of its first report confirmed by Mosquito Alert's experts (`first_year`) and by the experts or, with high confidence, the AI (`first_year_reports`); the probability of a report over the municipality's built-up areas, the mean over the year's days (`presence_mean`, with its 90% interval `presence_q05`, `presence_q95`), and over all of it (`presence_all_mean`, `presence_all_q05`, `presence_all_q95`); the number of reports since 2018 (`reports`); and two flags, for a value that rests on fewer than 10 reports (`few_reports`) or on the reports of one or two participants (`few_participants`). A municipality where the tiger mosquito is not recorded has no value. One file for each year since 2018, all rewritten when the model is fitted again. |
| `data/municipalities.csv` | The newest year's file, the same as its `municipalities_YYYY.csv`. |
| `data/geo/municipalities.geojson` | The municipalities' outlines, simplified by up to 50 m, with their codes and names (ICGC administrative divisions, CC BY 4.0). |
| `data/map_100m_YYYY.png` | The 100 m map of each year since 2018 as the site draws it (Web Mercator), on one colour scale for every year; its bounds and colour scale are in `data/spatial.json`. |
| `data/map_100m_YYYY.tif` | The 100 m map of each year since 2018 as a GeoTIFF (ETRS89 / UTM zone 31N): the probability of a report for each 100 m square, the mean over the year's days (band `presence_mean_YYYY`) of the province; no value where the tiger mosquito is not recorded. |
| `data/spatial.json` | What the municipalities' and the maps' files are, for each year (`by_year`; the newest year also at the top): the day the model was fitted, the days averaged, the last day of the reports, the colour scales, the date of the species' status map where the year uses it, and the robustness checks. |

Each day's estimate is kept as it was first published: later data do not revise it. That makes it possible to
check the nowcasts against what happened with exactly what was known each morning.

**Expected catch of one smart trap**: the number of female tiger mosquitoes that the model's average smart trap,
in a typical year, would catch in a day if it were placed in the built-up areas of the province of Girona. The
changes from day to day follow the province's weather; the course of the season through the weeks of the year and
the level come from the traps, most of them in Barcelona. These estimates do not say how many mosquitoes the province has compared with
Barcelona. Each year's own level is left out, as
in the article, because it cannot be known while the season is in progress, and so are the differences between
traps.

**The probability of a report** (the municipalities and the 100 m map, for each year since 2018): a model built from
the reports of Mosquito Alert's participants across Catalonia since 2018. Each report of the tiger mosquito,
identified by the project's experts or, with high confidence, by its AI, is set against places and days drawn where
participants are expected to be. The model weighs the land cover of each place, its municipality and its comarca in
each year, and takes temporal information from smart traps located in Barcelona municipality and Girona province by modeling these traps' catches as a
function of weather and time, and making predictions from this model using Girona weather. The result is the probability
of a report:
the probability that a tiger mosquito is reported through Mosquito Alert at a place on a given day, averaged over the
year's days, for the same participation everywhere (the sampling effort held constant). The article and the Barcelona
mosquito nowcast call it the probability of presence, in the sense of a presence in Mosquito Alert's records, and it
is on the same scale; the files keep that name (`presence_*`). It is not the probability that there are any tiger
mosquitoes at a place at all: every municipality with a value already has the species recorded, and the values compare
how readily it is reported there. Its level is set as in the article's model, by the number of places without reports
that each report is compared with: it is best used to compare places and years, not read as an exact chance. It is not
a count of mosquitoes. A municipality has a value in a year where the tiger mosquito is recorded by the end of that
year, by a confirmed report; from 2026, Mosquito Alert's map of the species' status by municipality counts too (the
map does not say since when, so it counts only from its own year). As in the article, each year's overall level of
reporting is left out. The model is fitted again by hand for now; `data/spatial.json` gives its date.

## Licence

The files are under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
licence (`LICENSE`). The model is fitted to the counts of smart traps located in Barcelona municipality and Girona province. The weather behind the estimates
is ERA5-Land, from the Copernicus Climate Change Service (the estimates contain modified Copernicus Climate Change
Service information). The weather of the provisional days and of the hourly forecast is ECMWF's IFS model (ECMWF,
CC BY 4.0), from [Open-Meteo](https://open-meteo.com/) (CC BY 4.0). The probability of a report uses the reports of
[Mosquito Alert](https://www.mosquitoalert.com/)'s participants and Mosquito Alert's map of the species' status by
municipality; the land cover and the municipalities' outlines are those of the Institut Cartogràfic i Geològic de
Catalunya (CC BY 4.0).

## How to cite

Palmer JRB, Eritja R, Sanpera-Calbet I, Montalvo T, Encarnação J, Michaelakis A, Molina I, Bartumeus F.
Nowcasting, Hindcasting, and Forecasting Urban Vector Mosquitoes for Public Health Decision-Making. Preprint, bioRxiv: [doi:10.64898/2026.12.19.775505](https://doi.org/10.64898/2026.12.19.775505).
Code: [doi:10.5281/zenodo.24609858](https://doi.org/10.5281/zenodo.24609858).

## Funding

This project has received funding from the European Research Council (ERC) under the European Union’s Horizon 2020
research and innovation programme (Grant agreement No. 853271), and from the European Union's Horizon Europe
programme (E4Warning, 101086640). The content of this website represents the views of the author only and is his
sole responsibility. The European Commission does not accept any responsibility for the use that may be made of the
information it contains.
