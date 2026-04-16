# Buildings

## Building Object

| Parameter | Type | Description |
|----------|------|------------|
| `name` | string | Building identifier. |
| `X` | array[number] | X coordinates of the footprint polygon. |
| `Y` | array[number] | Y coordinates of the footprint polygon. |
| `floors_ag` | integer | Number of above-ground floors. |
| `floors_bg` | integer | Number of below-ground floors. |
| `height_ag` | number | Height above ground [m]. |
| `height_bg` | number | Height below ground [m]. |
| `units` | array | List of building units. |

## Building Unit Object

### Geometry and area conversion

| Parameter | Type | Description |
|----------|------|------------|
| `name` | string | Use type of the building unit (e.g. Residential, Dormitory). |
| `floor_start` | integer | Lower floor index. |
| `floor_end` | integer | Upper floor index. |
| `footprint_to_gross_area` | number | Conversion factor from footprint to gross area. |
| `gross_to_heated_area` | number | Conversion factor from gross area to heated area. |
| `heated_to_useful_area` | number | Conversion factor from heated area to useful area. |
| `window_to_useful_area` | number | Window-to-useful-area ratio. |
| `window_to_segment` | array | Distribution coefficients of window area by façade. |
| `wall_is_adiabatic` | array | Adiabatic wall flags (0/1). |

### Boundary conditions and envelope

| Parameter | Type | Description |
|----------|------|------------|
| `floor_start_type` | string | Lower boundary adjacency type. |
| `floor_end_type` | string | Upper boundary adjacency type. |
| `name_slab_basement` | string | Structure name for the lower slab. |
| `name_slabs_interfloor` | string | Structure name for interfloor slabs. |
| `name_roof` | string | Structure name for roof / upper slab. |
| `name_walls` | string | Structure name for external walls. |
| `name_windows` | string | Structure name for windows. |
| `linear_thermal_bridge` | number | Linear thermal bridge coefficient. |
| `min_RH` | number | Minimum indoor relative humidity. |
| `max_RH` | number | Maximum indoor relative humidity. |

### Schedules

| Parameter | Type | Description |
|----------|------|------------|
| `schedule_ventilation` | string | Ventilation schedule. |
| `schedule_occupancy` | string | Occupancy schedule. |
| `schedule_appliances` | string | Appliances/internal gains schedule. |
| `schedule_power_available` | string | Power availability schedule (0/1). |
| `schedule_internal_gain` | string | Additional internal gains schedule. |
| `schedule_dhw` | string | Domestic hot water schedule. |
| `schedule_heating_setpoint` | string | Heating setpoint schedule. |
| `schedule_cooling_setpoint` | string | Cooling setpoint schedule. |

### Loads and operating conditions

| Parameter | Type | Description |
|----------|------|------------|
| `ventilation_rate` | number | Nominal ventilation rate [1/h]. |
| `crowd_density` | number | Occupancy density [people/m²]. |
| `power_density` | number | Internal appliances power density [W/m²]. |
| `dhw_use` | number | Daily domestic hot water use per person. |
| `blinds_G` | number | Irradiance threshold for blinds activation. |
| `blinds_b` | number | Solar attenuation factor of blinds. |

### HVAC and DHW

| Parameter | Type | Description |
|----------|------|------------|
| `hvac_type` | integer | HVAC system type. |
| `Q_h_specific` | number | Specific heating capacity [W/m²]. |
| `Q_c_specific` | number | Specific cooling capacity [W/m²]. |
| `dhw_type` | integer | Domestic hot water system type. |
| `emission_efficiency` | number | Emission efficiency. |
| `control_efficiency` | number | Control efficiency. |
| `distribution_efficiency` | number | Distribution efficiency. |
| `distribution_volumetric_efficiency` | number | Volumetric distribution efficiency. |
| `heat_recovery_effectiveness` | number | Heat recovery effectiveness. |
| `maximum_airvolume_changes` | number | Maximum AHU air changes per hour. |
| `average_flat_area` | number | Average apartment area. |
| `dhw_peak_flow` | number | DHW peak flow rate. |
| `dhw_peak_duration` | number | DHW peak duration. |
| `dhw_preheating` | number | DHW preheating time. |
| `water_main_temperature` | number | Water main temperature. |
| `dhw_storage_temperature` | number | DHW storage temperature. |

## Notes

- `units[]` are the thermal/functional sub-entities of each building.
- Structure names point to external materials/structures databases.
- Schedule names point to external schedule definitions.
