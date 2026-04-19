# Substations

## Overview
Substations connect building units to the thermal network. Their internal structure depends on the substation type (`type_sub`).

## Main Substation Fields

| Parameter | Type | Description |
|----------|------|------------|
| `name` | string | Substation identifier |
| `type_sub` | string | Substation type identifier |
| `P0` | array[number] | Spatial position `[x, y, z]` |
| `building_units` | string | Connected building unit(s) |
| `parameters` | array | List of component-level input parameters |

## Parameter naming convention

Substation parameters are passed as namespaced entries of the form:

```text
component.parameter
```

Example:

```text
HP.COP_nom
pipe_heat_pump.D
HX_cooling.Q_nom
```

## S001 – Reference

### Overview
`S001` is a substation based on:

- heat pump for space heating and DHW
- heat exchanger for cooling
- auxiliary pumps and pipes

### Components documented from S001

#### 1. Pipe components
Used in the input as:
- `pipe_heat_pump.*`
- `pipe_cooling.*`

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `D` | number | m | Internal diameter. |
| `L` | number | m | Pipe length. |
| `K` | number | - | Minor loss coefficient. |
| `eps` | number | - | Relative roughness. |
| `ins_delta` | number | m | Insulation thickness. |
| `ins_lambda` | number | W/(m·K) | Insulation thermal conductivity. |

#### 2. Water-to-water heat exchangers
Used in the input as:
- `HX_heat_pump.*`
- `HX_cooling.*`

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `DP_nom` | number | Pa | Pressure drop at nominal mass flow rate |
| `m_nom` | number | kg/s | Nominal mass flow rate |
| `Q_nom` | number | W | Nominal heat transfer duty |

#### 3. Pumps
Used in the input as:
- `pump_heat_pump.*`
- `pump_cooling.*`

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `a1` | number | m·s²/kg² | Quadratic coefficient in pump head law |
| `a2` | number | m·s/kg | Linear coefficient in pump head law |
| `a3` | number | m | Constant coefficient in pump head law |

#### 4. Heat pump
Used in the input as:
- `HP.*`

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `Q_heat_nom` | number | W | Nominal heating power |
| `COP_nom` | number | - | Coefficient of performance at nominal condition |
| `T_hwo_nom` | number | °C | Nominal hot-water outlet temperature |
| `T_cwo_nom` | number | °C | Nominal cold-water outlet temperature |
| `W_standby` | number | W | Standby electrical power |
| `model_type` | integer | - | Heat pump model type identifier (1=Carnot+PLR model) |
| `model_par` | array[number] | - | Model parameters (*) |

(*) See [Heat Pump model](Heat-Pump-model)

### Additional top-level S001 parameters seen in the input

| Parameter | Type | Description |
|----------|------|------------|
| `T_grid_h_min` | number | Minimum network temperature in heating mode |
| `T_grid_c_max` | number | Maximum network temperature in cooling mode |

## Notes

- Names in parentheses in the internal diagrams are internal symbolic elements and are not direct user input fields.
- Only fields without parentheses are documented as user-facing inputs.
