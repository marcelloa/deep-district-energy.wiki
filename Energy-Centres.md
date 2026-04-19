# Energy Centres

## 📌 Overview
Energy centres represent centralized or distributed systems for energy generation, conversion, or exchange within the district.

---

# 🔹 Energy Centre Type: C000

## 📌 Description
Water-water reversible heat pump (WWHPC) with thermal energy storage.

## ⚙️ Parameters

### Thermal Energy Storage (TES)

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `TES.volume` | number | m³ | Storage volume |
| `TES.UA` | number | W/K | Heat loss coefficient |
| `TES.K_in` | number | - | Inlet loss coefficient |
| `TES.K_out` | number | - | Outlet loss coefficient |

### TES Controller

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `TES.controller.T_storage_max` | number | °C | Maximum storage temperature |
| `TES.controller.T_storage_min` | number | °C | Minimum storage temperature |

### Heat Pump (WWHPC)

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `WWHPC.Q_heat_nom` | number | W | Heating capacity at nominal condition |
| `WWHPC.COP_nom` | number | - | Coefficient of performance (heating mode) at nominal condition |
| `WWHPC.T_hwo_nom` | number | °C | Nominal hot-water outlet temperature (heating mode) |
| `WWHPC.T_cwo_h_nom` | number | °C | Nominal cold-water outlet temperature in heating mode |
| `WWHPC.Q_cool_nom` | number | W | Cooling capacity at nominal condition |
| `WWHPC.EER_nom` | number | - | Energy efficiency ratio (cooling mode) at nominal condition |
| `WWHPC.T_cwo_nom` | number | °C | Nominal cold-water outlet temperature (cooling mode) |
| `WWHPC.T_hwo_c_nom` | number | °C | Nominal hot-water outlet temperature in cooling mode |
| `WWHPC.W_standby` | number | W | Standby electrical power |
| `WWHPC.model_type` | integer | - | Heat pump model type identifier (1=Carnot+PLR model) |
| `WWHPC.model_par` | array[number] | - | Model parameters (*). |

(*) See [Heat Pump model](Heat-Pump-model)

---

# 🔹 Energy Centre Type: C001

## 📌 Description
Same as C000 but with air-source reversible heat pump/chiller (ASHPC).

### Heat Pump (ASHPC)

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `ASHPC.Q_heat_nom` | number | W | Heating capacity at nominal condition|
| `ASHPC.COP_nom` | number | - | Coefficient of performance (heating mode) at nominal condition |
| `ASHPC.T_hwo_nom` | number | °C | Nominal hot-water outlet temperature in heating mode |
| `ASHPC.T_air_h_nom` | number | °C | Air temperature at nominal condition in heating mode |
| `ASHPC.Q_cool_nom` | number | W | Cooling capacity at nominal condition |
| `ASHPC.EER_nom` | number | - | Energy efficiency ratio (cooling mode) at nominal condition |
| `ASHPC.T_cwo_nom` | number | °C | Nominal cold-water outlet temperature (cooling mode) |
| `ASHPC.T_air_c_nom` | number | °C | Air temperature at nominal condition in cooling mode |
| `ASHPC.W_standby` | number | W | Standby electrical power |
| `ASHPC.model_type` | integer | - | Heat pump model type identifier (1=Carnot+PLR model) |
| `ASHPC.model_par` | array[number] | - | Model parameters (*). |

(*) See [Heat Pump model](Heat-Pump-model)

---

# 🔹 Energy Centre Type: C002

## 📌 Description
Ground loop energy centre with borehole heat exchanger field.

---

## ⚙️ Parameters

### General

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `DP_nom` | number | Pa | Pressure drop |
| `m_nom` | number | kg/s | Mass flow rate |

---

## 📍 Layout

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `bhe.layout_mode` | integer | - | 1=manual, 2=automatic |

---

### Manual Mode (layout_mode = 1)

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `bhe.bhe_XY_coordinates` | matrix | m | Borehole coordinates |
| `bhe.H` | number | m | Borehole depth |

---

### Automatic Mode (layout_mode = 2)

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `bhe.B_des` | number | m | Borehole spacing |
| `bhe.H_des` | number | m | Borehole depth |
| `bhe.Q_ghd` | number | W | Heating peak load |
| `bhe.Q_gcd` | number | W | Cooling peak load |
| `bhe.Q_ghm` | number | W | Heating monthly load |
| `bhe.Q_gcm` | number | W | Cooling monthly load |
| `bhe.Q_ga` | number | W | Annual load |
| `bhe.T_fih_design` | number | °C | Fluid inlet temp heating |
| `bhe.T_foh_design` | number | °C | Fluid outlet temp heating |
| `bhe.T_fic_design` | number | °C | Fluid inlet temp cooling |
| `bhe.T_foc_design` | number | °C | Fluid outlet temp cooling |

---

## 🔧 Borehole Properties

| Parameter | Type | Unit | Description |
|----------|------|------|------------|
| `bhe.bhe_type` | integer | - | U-pipe type |
| `bhe.D_bhe` | number | m | Borehole diameter |
| `bhe.D_p` | number | m | Pipe diameter |
| `bhe.s_p` | number | m | Pipe thickness |
| `bhe.D` | number | m | Pipe spacing |
| `bhe.lambda_p` | number | W/(m·K) | Pipe conductivity |
| `bhe.lambda_grout` | number | W/(m·K) | Grout conductivity |
| `bhe.lambda` | number | W/(m·K) | Ground conductivity |
| `bhe.C` | number | J/(m³·K) | Ground capacity |

---

## 🚀 Summary

| Type | Description |
|------|------------|
| C000 | Water-water HP + storage |
| C001 | Air-source HP/chiller |
| C002 | Ground loop (BHE field) |
