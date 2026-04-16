# Input Structure

## Root Parameters

| Parameter | Type | Description |
|----------|------|------------|
| `name` | string | Project name. |
| `multi_year` | boolean | Enable multi-year simulation. |
| `years` | array | Simulation years. |
| `meteofile` | string | Weather file in TMY/TMY2 format. |
| `materials` | string | Path to materials database. |
| `structures` | string | Path to building structures database. |
| `schedules` | string | Path to schedules database. |
| `buildings` | array | List of buildings in the district. |
| `neighbors` | array | List of surrounding buildings used for shadowing. |
| `thermal_grids` | array | List of district thermal grids. |

## Position

| Parameter | Type | Description |
|----------|------|------------|
| `latitude` | number | Latitude of the project reference point. |
| `longitude` | number | Longitude of the project reference point. |

## Scheduler

| Parameter | Type | Description |
|----------|------|------------|
| `id` | integer | Step ID. |
| `step` | string | Simulation step description. |
| `timestamp` | string | Execution timestamp. |
| `execute` | boolean | Enable or disable the step. |

## Notes

- The input file is hierarchical.
- Some objects have fixed fields (e.g. buildings, pipes).
- Some objects expose dynamic parameter lists through `parameters[]` entries, especially for substations and energy centres.
