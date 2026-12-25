# Solarfocus (home-assistant-solarfocus)

Preset `solarfocus`. Back to the [README](../../README.md#supported-heat-pumps).

## Setup

```yaml
type: custom:heatpump-flow-card
preset: solarfocus
hc_type: radiator
```

For the [home-assistant-solarfocus integration](https://github.com/LavermanJJ/home-assistant-solarfocus) (HACS), which talks to the controller over Modbus TCP. The preset uses the integration's entity-registry translation keys, so entity ids and the Home Assistant language do not matter.

The integration builds translation keys as `<prefix>_<key>` with no component index (`hp` heat pump, `bu` buffer, `bo` boiler, `hc` heating circuit). A second heating circuit or boiler would share the first one's keys, so this preset only resolves the first of each and leaves a second one unmapped rather than repeating the first (`auto_circuits: false`); map `hc2_*` by hand if a second circuit exists.

Detection needs `hp_vampair_state`, a heat-pump register the integration only has on a VampAir - a Therminator, Pellet Elegance or Ecotop (biomass/pellet systems the same integration also supports) is never detected by this preset.

The outdoor unit draws as a VampAir monoblock by default (`unit_style: vampair`, after a drawing of a live installation) - set `unit_style` in the configuration to use a different drawing for a Solarfocus-branded unit of another shape (Therminator, Pellet Elegance, Ecotop are biomass/pellet systems without this kind of outdoor unit).

## Mapped

- Heat pump status/mode (`vampair_state`), electrical power, heating thermal power, supply and return temperature, flow rate, outdoor temperature, defrost, compressor speed, electrical and thermal energy totals.
- The diverter valve (`valve`) from `hp_boiler_charge`, on while the heat pump charges the boiler.
- Boiler: DHW temperature and target (from the `water_heater` entity), operating state (`bo_state`), circulation.
- Buffer: top and bottom temperature, operating state (`bu_state` - not `bu_mode`, which is only the Always-On/Off/Time-trigger schedule setting and has no operating-state semantics).
- One solar collector temperature, if the installation has a solar circuit.
- Heating circuit: live state (`hc_state`, mapped as `hc_mode` - not `hc_heating_mode`, which is only the configured scope and keeps reporting "heating" with the circuit's pump off), flow temperature (from the `climate` entity's current temperature), circulator pump, mixer-valve position, room temperature and room-temperature target.

## Evidence and limits

Entity keys are based on the integration's `const.py`, `entity.py`, `sensor.py`, `binary_sensor.py`, `select.py`, `number.py`, `water_heater.py` and `translations/en.json`, listed in [`upstream/solarfocus.json`](../../upstream/solarfocus.json).

The mode maps and the two gaps below were confirmed against a live VampAir air-to-water heat pump installation:

- **`hc_setpoint` is not mapped.** The manual override register (`hc_target_supply_temperature`) reads 0 under heating-curve control without a room sensor - confirmed live. The controller computes a real setpoint internally (44 degC on a day the outdoor temperature called for it, read off the controller's own heating-curve screen), but that computed value is not exposed via Modbus.
- **`hc_curve_offset` is not mapped.** The heating curve's night-setback offset ("Absenkung") is a local controller parameter, also confirmed absent from Modbus on the controller's heating-curve screen.
- Refrigerant-circuit diagnostics the controller's own display shows (fan speed/power, evaporator and condenser temperature, superheat, suction-gas and hot-gas temperature, the two pressures) are not exposed via Modbus or the integration at all - confirmed by comparing the controller's refrigerant-circuit screen against every register the integration reads. See `upstream/solarfocus.json` for the full list of open roles and reasons.
- The installation used for verification has no biomass boiler, photovoltaic or circulation-module component; those entity groups exist in the integration but are untested by this preset.
- `circulation` is mapped from `bo_circulation`, a `sensor` (not a `binary_sensor` like other presets use for this role) - the integration does not expose a boolean circulation-pump state for the boiler, only this status sensor.
- **`buffer_mode_map` and `dhw_mode_map` cover two code ranges.** The verification installation (a VampAir on an eco manager-touch) reports `bu_state`/`bo_state` as 0-7/0-13 - confirmed live (`bu_state` read `2` "Puffer wird beladen" while the buffer was charging, `bo_state` read `1` "Bereitschaft" while idle). Solarfocus's own Modbus TCP register manual (DR-0180-DE / v14-261009, "Regelung ecomanager-touch: Modbus TCP - Registerdaten") lists a second range, 200-208/200-212, for the Therminator/Pellet Elegance/Ecotop controllers the same integration supports, confirming it is not a complete +200 shift of the 0-based range: most positions share the same meaning (e.g. buffer 2 "Puffer wird beladen" / 202, boiler 5 "Legionellenschutz" / 205), but buffer code 207 is "Testlauf RLA-Pumpe ist aktiv" (pump test run), not drinking-water charging like its 0-based counterpart 7, and is left out of `buffer_mode_map` rather than mapped to `dhw`. Since detection never matches one of those controllers (see above), the 200+ side could not be confirmed live, only against the manual.
- `hc_flow` reads the `climate` entity's `current_temperature` attribute rather than the integration's own `hc_supply_temperature` sensor for the circuit's supply temperature (register 1100 in the manual) - that sensor exists, but is disabled by default, so the always-available climate entity is used instead.
- `hc_mode_map` (`hc_state`, register 1107) also has a 200+ "therminator" range in the manual, but - unlike the buffer and boiler state - it is not a +200 shift of the 0-based table at all: the codes are reordered (e.g. 201 is "Dauerheizbetrieb", not "Absenkbetrieb" as position 1 would suggest). Left unmapped, since neither this installation nor `aiosolarfocus` reports it.
