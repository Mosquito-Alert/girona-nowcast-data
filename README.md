# Girona mosquito nowcast: data

Daily estimates of the activity of the tiger mosquito (*Aedes albopictus*) in Girona, for the city as a whole, from
the smart-trap model of the Barcelona mosquito nowcast run with Girona's weather. This repository holds every
estimate published by the site [labs.mosquitoalert.com/girona-nowcast](https://labs.mosquitoalert.com/girona-nowcast/),
and is updated every morning. The site's own code is in
[Mosquito-Alert/girona-nowcast](https://github.com/Mosquito-Alert/girona-nowcast). The site is a preview: it is
still being built, and the files below may change.

The estimates come from the smart-trap model of the article *Nowcasting, Hindcasting, and Forecasting Urban Vector
Mosquitoes for Public Health Decision-Making* (Palmer et al., submitted). Girona's own smart traps do not yet feed
this site: until they do, the model is the one that the [Barcelona mosquito nowcast](https://labs.mosquitoalert.com/barcelona-nowcast/)
fits every morning to Barcelona's smart traps, run here with the hourly ERA5-Land weather record of Girona and with
Girona's sunrise and sunset. The estimates end about six days before the day they are published, as the weather
record does. The days after that, up to the day of publication, are given as provisional estimates, made with the
weather of ECMWF's operational forecast model (IFS) adjusted to ERA5-Land (for the day of publication itself, that
morning's forecast). Each morning's issue replaces the provisional days of the day before, and they never enter the
series.

## The files

Everything is plain CSV or JSON. Dates are days in Girona. In `data/`, values are rounded to four significant
digits; the archive keeps them as published.

| File | What it holds |
|---|---|
| `data/series_citywide.csv` | The estimates of every day as first published: the expected catch of one smart trap (`smart_trap_catch_mean`), with its 90% interval (`_q05`, `_q95`), and the day each was published (`issue_date`). The days before the site's first run were estimated by that run. |
| `data/provisional_citywide.csv` | The provisional days of the newest issue: the days after the last day of the series, up to the day of publication, with the same columns. Replaced every morning. |
| `data/hourly_citywide.csv` | The hourly forecast of the newest issue: the expected catch of one smart trap in each hour of the day of publication and the six days after it, with its 90% interval, from that morning's ECMWF forecast (IFS) adjusted to ERA5-Land. Each row is an hour, given by its start in UTC (`time_utc`) and in Girona (`date`, `hour`); `latest.json` gives each day's sunrise, sunset and total. Replaced every morning. |
| `data/runs.csv` | One line for each morning's run: when it started and what it did. |
| `data/latest.json` | The newest issue at a glance. |
| `archive/as_issued/YYYY/MM/DD/` | Every morning's issue exactly as published, never revised: the new days of the series, the provisional days, the hourly forecast (`hourly_citywide.csv`, and `hourly_days.csv` with each day's sunrise, sunset and total), the run's record (the newest data of each source and the model's summary) and checksums (`SHA256SUMS`). On a morning when the weather record has not advanced, no day enters the series. |

Each day's estimate is kept as it was first published: later data do not revise it. That makes it possible to
check the nowcasts against what happened with exactly what was known each morning.

**Expected catch of one smart trap**: the number of female tiger mosquitoes that an average Barcelona smart trap,
in a typical year, would catch in a day if it were placed in Girona. The changes from day to day follow Girona's
weather; the course of the season through the weeks of the year is Barcelona's, and so is the level. These
estimates do not say how many mosquitoes Girona has compared with Barcelona. Each year's own level is left out, as
in the article, because it cannot be known while the season is in progress, and so are the differences between
traps.

## Licence

The files are under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
licence (`LICENSE`). The model is fitted to the counts of Barcelona's smart traps. The weather behind the estimates
is ERA5-Land, from the Copernicus Climate Change Service (the estimates contain modified Copernicus Climate Change
Service information). The weather of the provisional days and of the hourly forecast is ECMWF's IFS model (ECMWF,
CC BY 4.0), from [Open-Meteo](https://open-meteo.com/) (CC BY 4.0).

## How to cite

Palmer JRB, Eritja R, Sanpera-Calbet I, Montalvo T, Encarnação J, Michaelakis A, Molina I, Bartumeus F.
Nowcasting, Hindcasting, and Forecasting Urban Vector Mosquitoes for Public Health Decision-Making. Submitted.
Code: [doi:10.5281/zenodo.24609858](https://doi.org/10.5281/zenodo.24609858).

## Funding

This project has received funding from the European Research Council (ERC) under the European Union’s Horizon 2020
research and innovation programme (Grant agreement No. 853271), and from the European Union's Horizon Europe
programme (E4Warning, 101086640). The content of this website represents the views of the author only and is his
sole responsibility. The European Commission does not accept any responsibility for the use that may be made of the
information it contains.
