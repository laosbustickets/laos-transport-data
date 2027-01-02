---
license: cc-by-4.0
pretty_name: Laos Transport Data
language:
- en
size_categories:
- n<1K
tags:
- laos
- transport
- railway
- train-timetable
- border-crossings
- bus-routes
- maps
- geojson
configs:
- config_name: checkpoints
  data_files: checkpoints.csv
- config_name: routes
  data_files: routes.csv
---

# Laos Transport Data

Open data from [Laos Bus Tickets](https://laosbustickets.com/): border checkpoints, bus,
train and flight routes, the Laos–China Railway timetable and the Laos transport map.
**laosbustickets.com is the original source**; this repository is a copy, synced every day
by a GitHub Action. If the two ever differ, trust the website, and please cite its pages.

| File | What it is | Updated | Canonical page |
|---|---|---|---|
| `laos-train-timetable.json` | Every passenger train on the Laos–China Railway for the next 7 days: stations, arrival and departure times, running days, through trains to Kunming. Read every morning from the official LCR Ticket app of the Laos-China Railway Company. | Daily, 06:00 Laos time | [Laos train timetable](https://laosbustickets.com/train-tickets-laos/#timetable) |
| `routes.json` | Bus, train and flight routes to, from and within Laos: border crossing used, duration, indicative fare, whether it can be booked online. | When routes change | [All routes](https://laosbustickets.com/routes/) |
| `checkpoints.json` | Every checkpoint on the Lao Department of Immigration's register: hours, visa on arrival and eVisa status, coordinates, per-checkpoint verified date. | Weekly check | [Laos border checkpoints](https://laosbustickets.com/laos-border-checkpoints/) |
| `checkpoints.csv`, `routes.csv` | The same two lists as flat tables, one row per checkpoint and per route, for spreadsheets and the table viewer. The JSON files hold the full details. | With the JSON files | [Sources](https://laosbustickets.com/sources/#open-data) |
| `laos-transport-map.geojson` | The map as data: towns, railway stations, airports, the 17 land border crossings and the railway line, with OpenStreetMap positions (ODbL 1.0). | When routes or crossings change | [Laos transport map](https://laosbustickets.com/laos-transport-map/) |
| `maps/laos-transport-map-<lang>.svg` | The Laos transport map in 8 languages (en, fr, de, es, ja, ko, ru, zh), portrait and `-landscape` (16 SVGs). | When routes or crossings change | [Laos transport map](https://laosbustickets.com/laos-transport-map/) |

## The timetable file

- `checkedAt`: when the timetable was last read from the railway's app (UTC). If a daily
  check fails, the previous timetable is kept, so this date tells you how fresh it is.
- `dates`: the days covered (the app sells tickets 7 days ahead).
- `trains[]`: `train` (D88, C95, K11…), `direction`, `from`, `to`, `runsOn` (dates),
  `weekdays`, `weekdaysNotOnSaleYet` (days the app has not opened yet, not days the train
  does not run), and `stops[]` with `station`, `code`, `country`, `arrive`, `depart` and
  `utcOffset` (Laos UTC+7, China UTC+8).

## Ask from an AI assistant

Laos Bus Tickets and its sister guides run a free, read-only MCP server:
[https://mcp.laosbustickets.com/mcp](https://mcp.laosbustickets.com/mcp) (no account, no key; [what it does](https://mcp.laosbustickets.com/)).
Ask it how to get from one town to another and it answers with the buses, trains, ferries and flights, the guide page to cite
and the date of the last check. Its booking links may earn the guides a commission; the data files have none.

## The same data elsewhere

- [Hugging Face](https://huggingface.co/datasets/laosbustickets/laos-transport-data) and
  [GitHub](https://github.com/laosbustickets/laos-transport-data): this dataset, synced from the website every night.
- Southeast Asia Transport Data: the same Laos files with Thailand, Vietnam, Cambodia, the Philippines and Indonesia, on
  [GitHub](https://github.com/laosbustickets/southeast-asia-transport-data),
  [Hugging Face](https://huggingface.co/datasets/laosbustickets/southeast-asia-transport-data) and
  [Kaggle](https://www.kaggle.com/datasets/seatransport/southeast-asia-transport-data), and as a package for
  [npm](https://www.npmjs.com/package/@seatransport/data) and [PyPI](https://pypi.org/project/sea-transport-data/).
- [ArcGIS Online](https://www.arcgis.com/home/item.html?id=d12d40d4e7dd4611bb5929bef92666b0): the map data of Laos and six other
  countries on one map.
- News: [@seatransporthub on X](https://x.com/seatransporthub).

## Licence and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); `laos-transport-map.geojson` is under the
[Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) (positions © OpenStreetMap contributors). Credit "Laos Bus Tickets
(laosbustickets.com)" and link the canonical page above. For example:
Laos Bus Tickets, "Laos–China Railway timetable", https://laosbustickets.com/train-tickets-laos/.

For a permanent reference in a paper or report, the files are also archived on Zenodo:
[doi:10.5281/zenodo.23751855](https://doi.org/10.5281/zenodo.23751855). The DOI always
resolves to the newest archived version.

More about the data and how it is checked: https://laosbustickets.com/sources/#open-data
