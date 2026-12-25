# Installation and drawing

The drawing follows how the installation is built: the heat source, the storage, a buffer, a boiler, the pumps and the outdoor unit. Most presets set the usual build of their heat pump; the section **Installation and drawing** of the editor changes it where your installation differs.

## Set it up in the editor

**Installation and drawing**:

| Field | When to change it |
|---|---|
| **Heat source** | Ground loop (`brine`), groundwater wells (`water`) or exhaust air instead of outside air. |
| **Storage and hydraulic separation** | One choice for how the heat pump reaches the circuits: **Automatic** (from the sensors and the preset: a parallel buffer with its own sensors, else a series buffer with its sensors; the field says what it finds), **No buffer** (also hides a buffer whose sensors the preset maps), **Parallel buffer** (also without sensors), **Series buffer in the return** with or without bypass valve, **Hydraulic separator**, or **Combined storage** (one layered tank); with the combined storage also **Hot-water share of the combined storage** and **Condenser**. |
| **Hot-water preparation** | Coil, fresh-water station, or tank in tank in the combined storage. With separate storages it also offers a fresh-water station on the hot-water tank. |
| **Pumps that do not exist** | Lists every pump the card finds an entity for (circuit pumps up to the number of circuits, primary, hot-water charging and circulation pump). A ticked pump is not drawn (`pumps: { hide: [...] }`, or its entities `null` on a card in the flat form). Untick it to get it back. |
| **Boiler beside the heat pump with its own flow and return** | The boiler with its own flow and return instead of in series on the flow; then the switch points (bivalence, alternative point). Shown once a boiler entity is mapped. |
| **Indoor unit or hydraulic station** (Expert view) | The diverter valve and the backup heater sit in their own housing between the heat pump and the storage, as the hydraulic station of a monobloc or the indoor unit of a split system. The card then draws a frame around that stretch and moves the backup heater into it; the unit's power goes under **Heat pump** in the sensors (`indoor_unit_power`). With **Primary pump in the indoor unit or station** off (`indoor_unit_pump: false`), the primary pump stands between the heat pump and the frame, as on a Vaillant aroTHERM, whose pump is in the outdoor unit; the Vaillant presets start with it off. Not with a boiler, a hydraulic separator or the condenser in the storage. |
| **Primary pump**, **Charging pump on the hot-water flow** | Pumps the drawing should show, with optional names. |
| **Unit drawing**, **Size of the unit drawing** | The look of the outdoor unit. |

The older keys `buffer: true`, `series_buffer: true`, `series_bypass: false` and `hydraulic_separator: true` keep working and mean the same as `storage: buffer`, `series_buffer`, `series_buffer_direct` and `separator`. The editor writes the form your card uses. Version 0.23 and older do not know the new values of `storage`.

Where the editor cannot tell how the installation is built (a buffer without sensors, the pump of a ViCare installation), it asks at the top of the editor; the answer sets the same options.

## The same in YAML

```yaml
source_type: brine
storage: combined          # or auto, direct, buffer, series_buffer, series_buffer_direct, separator
storage_dhw_share: 40
dhw_type: fresh_water
boiler_parallel: true
primary_pump: true
```

An indoor unit or hydraulic station with its own power reading:

```yaml
indoor_unit: true
entities:
  heater: sensor.backup_heater_power
  indoor_unit_power: sensor.hydraulic_station_power
```

## When the drawing does not match

| What you see | Why | What to do |
|---|---|---|
| A buffer is drawn that does not exist | Buffer entities of the preset draw it. | Choose **No buffer** (`storage: direct`). It leaves out the buffer sensors as well. |
| A pump is drawn that does not exist | The preset maps an entity for it. | Tick it under **Pumps that do not exist**. |
| "storage: ... applies; ... is ignored" in the editor | The configuration has `storage` and one of the older keys `buffer`, `series_buffer`, `series_bypass`, `hydraulic_separator`. | Nothing: `storage` wins, and saving in the editor leaves the older key out. |
| The boiler option is missing | It is shown once a boiler entity (`boiler_state`, `boiler_power`, `boiler_flow`) is mapped. | Map the boiler under its section. |
| No frame with `indoor_unit: true` | A boiler, a hydraulic separator or the condenser in the storage takes the stretch between the heat pump and the storage. | Nothing to set: the frame is not drawn with them. |
| The primary pump stands in the frame, but it is in the outdoor unit (or the other way round) | The frame takes the pump in by default; the Vaillant presets leave it out. | Switch **Primary pump in the indoor unit or station** (`indoor_unit_pump`). |
| The title `texts: { indoor_unit: … }` is refused | `texts` takes the language first. | `texts: { en: { indoor_unit: VWZ MEH 97 } }` |
| The indoor unit's power is missing on a phone | On a phone the frame keeps only the backup heater; its title is left out and its power is a secondary value. | The power is in the list under **N values hidden**. |

Every option with its details is in [Options: Installation and drawing](../CONFIGURATION.md#installation-and-drawing); how the drawing is laid out for each combination is in [TOPOLOGY](../TOPOLOGY.md).
