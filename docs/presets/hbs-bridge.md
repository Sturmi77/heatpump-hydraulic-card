# Hisense Hi-Therma / Hitachi airH₂O 400 (HBS Bridge)

Preset `hbs_bridge`. Back to the [README](../../README.md#supported-heat-pumps).

## Setup

```yaml
type: custom:heatpump-flow-card
preset: hbs_bridge
```

For [HBS Bridge](https://hbsbridge.com/), a small device that reads the H-NET bus of Hisense Hi-Therma and Hitachi airH₂O 400 heat pumps and publishes it to Home Assistant through the built-in MQTT integration (MQTT discovery). Both families publish the same signals, so one preset covers them.

The preset finds each entity by its MQTT discovery `unique_id`, `hbs_controller_<bridge MAC>_HP<unit>_<signal key>`, not by its entity id. Entity ids follow the device and entity names, which you may change; renamed entities still map. The bridge's MAC stays inside the card and is not written to the configuration or the diagnostic report.

- **Full entity registry:** the `unique_id` is only in Home Assistant's full entity registry. The card reads it once per connection, as it does for [Bosch/Buderus Home Comfort](bosch-buderus-home-comfort.md), and keeps only the bridge's entries. If that request fails, map the entities by hand under `entities`.
- **New card:** before the registry is loaded, the card offers the preset when one MQTT device has the bridge's backup heater (`binary_sensor.…_heating_auxiliary_heater`) and return temperature (`sensor.…_water_inlet_temp`) under their default names. With renamed entities choose `preset: hbs_bridge` yourself.
- **Several units or bridges:** the card then needs the device of the unit (`device:`, or the device choice in the editor). `index.hp` does not number them.

## Mapped

| Card key | HBS key | What it is |
| --- | --- | --- |
| `compressor`, `compressor_speed` | `frequency` | Compressor frequency in Hz, 0 while stopped |
| `defrost` | `defrost` | Active defrost |
| `valve` | `dhw_3way_valve`, else `dhw_active` | The diverter valve output where the installation has it, else DHW production |
| `power` | `electric_power` | Estimated electric input, kW |
| `heat` | `thermal_power` | Thermal output the bridge calculates, kW |
| `flow` | `water_temp` | Leaving water |
| `return` | `water_inlet_temp` | Return water |
| `volume` | `water_flow_smh` | Water flow rate, m³/h |
| `primary_pump_state` | `water_pump_speed` | The unit's water pump runs above 0 % |
| `outdoor` | `ambient_temp` | Outdoor air |
| `heater` | `heating_auxiliary_heater` | Backup heater for space heating |
| `dhw_top` | `dhw_temp` | DHW tank temperature |
| `dhw_heater` | `dhw_tank_heater` | Heater rod in the DHW tank |
| `hc_mode` | `hvac_mode` | The selected mode (AUTO, HEAT, COOL) |

- **Operating state:** the preset maps no `mode`. `hvac_mode` is the mode you selected, not what the unit does. The card shows standby while the compressor stands at 0 Hz, defrost while `defrost` is on, hot water while the valve is on the tank, and heating otherwise.
- **Details:** the bridge's `cop`, the water pump speed, the backup heater stage and load, and DHW production.
- **Quick control:** the `hvac_mode` select.
- **Drawing:** the generic outdoor unit (`unit_style: generic`) and the primary pump in the unit.

## Evidence and limits

- The signal keys, domains and discovery names come from the bridge's developer in [#607](https://github.com/Sturmi77/heatpump-hydraulic-card/issues/607): HBS Bridge 2.0.9 on a Hisense AHW-080HCDS1. That post also gave the `unique_id` pattern and the example entity ids of the backup and DHW signals. The [demo](../../demo/setups.js) uses those ids and derives the others from the discovery names the same way.
- The bridge firmware is not public. [`upstream/hbs_bridge.json`](../../upstream/hbs_bridge.json) watches the developer's public [H-NET protocol documentation](https://github.com/alex89rm/Hisense-H-NET-Protocol) as the nearest public source.
- **Not yet checked against a real installation.** A diagnostic report of a unit with HBS Bridge would confirm the mapping.
- **No tank:** a DHW temperature of -127 °C means that no tank sensor is connected. The preset maps the tank and its heater rod only once the sensor reads a real temperature; a sensor that is still unknown when the card starts adds the tank within a minute of its first reading.
- **Cooling:** without an operating-mode signal a running compressor counts as heating, also while the unit cools. A signal for the actual cooling operation would let the card show it.
- Which signals a unit publishes depends on the installation. Missing ones are left out.
