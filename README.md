# Airspace-Data

Cycle-by-cycle changes to US airport and preferred route data, derived from the FAA's National Airspace System Resources (NASR) data.

This data is used by [MyFlightRoute](https://myflightroute.com), a flight planning tool for the PilotEdge flight simulation community, and is available for other projects to use.

> [!WARNING]
> **For flight simulation use only. Do not use this data for real-world navigation or flight planning.**
>
> This data has been processed and may be incomplete, inaccurate, or out of date. For real-world operations, use current official FAA sources.

## Data

| Dataset | Description |
| --- | --- |
| Airport changes | Airports opened, closed, or renamed between AIRAC cycles |
| Preferred route changes | Changes to FAA preferred routes between AIRAC cycles |

Files are named after the AIRAC cycle they apply to, using the `YYCC` format. For example, `2510.json` is the 10th cycle of 2025.

## Limitations

Changes are identified by comparing consecutive NASR cycles, which keeps the process simple but has some limitations:

- An airport that no longer appears in NASR is treated as closed, even though it may have been removed for another reason.
- Only changes that are visible in the NASR data are detected.
- Nothing here is checked against real-world NOTAMs or other operational sources.

## Source

Derived from [FAA NASR subscription data](https://www.faa.gov/air_traffic/flight_info/aeronav/aero_data/NASR_Subscription/).

This project is not affiliated with or endorsed by the FAA or PilotEdge.

## Licence

See [LICENSE](LICENSE). The licence applies to the processing and presentation of the data in this repository, and does not restrict the underlying FAA data.
