# Solarfocus (home-assistant-solarfocus)

Preset `solarfocus`. Back to the [README](../../README.md#supported-heat-pumps).

## Setup

```yaml
type: custom:heatpump-flow-card
preset: solarfocus
hc_type: radiator
```

For the [home-assistant-solarfocus integration](https://github.com/LavermanJJ/home-assistant-solarfocus) (HACS), which talks to the controller over Modbus TCP. The preset uses the integration's entity-registry translation keys, so entity ids and the Home Assistant language do not matter.

The integration builds translation keys as `<prefix>_<key>` with no component index (`hp` heat pump, `bu` buffer, `bo` boiler, `hc` heating circuit). A second heating circuit or boiler would share the first one's keys, so this preset only resolves the first of each; `hc_count`/multiple boilers are not auto-detected (`auto_circuits: false`).

## Mapped

- Heat pump status/mode (`vampair_state`), electrical power, heating thermal power, supply and return temperature, flow rate, outdoor temperature, defrost, compressor speed, electrical and thermal energy totals.
- The diverter valve (`valve`) from `hp_boiler_charge`, on while the heat pump charges the boiler.
- Boiler: DHW temperature and target (from the `water_heater` entity), operating state (`bo_state`), circulation.
- Buffer: top and bottom temperature, operating state (`bu_state` - not `bu_mode`, which is only the Always-On/Off/Time-trigger schedule setting and has no operating-state semantics).
- One solar collector temperature, if the installation has a solar circuit.
- Heating circuit: configured heating/cooling scope (`hc_heating_mode`, mapped as `hc_mode`), circulator pump, mixer-valve position, room temperature and room-temperature target.

## Evidence and limits

Entity keys are based on the integration's `const.py`, `entity.py`, `sensor.py`, `binary_sensor.py`, `select.py`, `number.py`, `water_heater.py` and `translations/en.json`, listed in [`upstream/solarfocus.json`](../../upstream/solarfocus.json).

The mode maps and the two gaps below were confirmed against a live VampAir air-to-water heat pump installation:

- **`hc_setpoint` is not mapped.** The manual override register (`hc_target_supply_temperature`) reads 0 under heating-curve control without a room sensor - confirmed live. The controller computes a real setpoint internally (44 degC on a day the outdoor temperature called for it, read off the controller's own heating-curve screen), but that computed value is not exposed via Modbus.
- **`hc_curve_offset` is not mapped.** The heating curve's night-setback offset ("Absenkung") is a local controller parameter, also confirmed absent from Modbus on the controller's heating-curve screen.
- Refrigerant-circuit diagnostics the controller's own display shows (fan speed/power, evaporator and condenser temperature, superheat, suction-gas and hot-gas temperature, the two pressures) are not exposed via Modbus or the integration at all - confirmed by comparing the controller's refrigerant-circuit screen against every register the integration reads. See `upstream/solarfocus.json` for the full list of open roles and reasons.
- The installation used for verification has no biomass boiler, photovoltaic or circulation-module component; those entity groups exist in the integration but are untested by this preset.
- `circulation` is mapped from `bo_circulation`, a `sensor` (not a `binary_sensor` like other presets use for this role) - the integration does not expose a boolean circulation-pump state for the boiler, only this status sensor.
