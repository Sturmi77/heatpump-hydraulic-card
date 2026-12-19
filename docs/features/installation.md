# Installation and drawing

The drawing follows how the installation is built: the heat source, the storage, a buffer, a boiler, the pumps and the outdoor unit. Most presets set the usual build of their heat pump; the section **Installation and drawing** of the editor changes it where your installation differs.

## Set it up in the editor

**Installation and drawing**:

| Field | When to change it |
|---|---|
| **Heat source** | Ground loop (`brine`), groundwater wells (`water`) or exhaust air instead of outside air. |
| **Storage** | One combined (layered) storage instead of a separate hot-water tank; then **Hot-water share of the combined storage**, **Condenser** and **Hot-water preparation** (coil, fresh-water station, tank in tank). With separate storages, **Hot-water preparation** also offers a fresh-water station on the hot-water tank. |
| **Parallel buffer** | A buffer between the heat pump and the circuits, also without sensors. |
| **Series buffer in the return** | A buffer in the return with a bypass valve for defrosting; switch off **Series buffer with bypass valve** where there is none. |
| **Hydraulic separator** | A separator between the generators and the consumers. |
| **Boiler beside the heat pump with its own flow and return** | The boiler with its own flow and return instead of in series on the flow; then the switch points (bivalence, alternative point). Shown once a boiler entity is mapped. |
| **Primary pump**, **Charging pump on the hot-water flow** | Pumps the drawing should show, with optional names. |
| **Unit drawing**, **Size of the unit drawing** | The look of the outdoor unit. |

Where the editor cannot tell how the installation is built (a buffer without sensors, the pump of a ViCare installation), it asks at the top of the editor; the answer sets the same options.

## The same in YAML

```yaml
source_type: brine
storage: combined
storage_dhw_share: 40
dhw_type: fresh_water
boiler_parallel: true
primary_pump: true
```

## When the drawing does not match

| What you see | Why | What to do |
|---|---|---|
| A buffer is drawn that does not exist | Buffer entities of the preset draw it. | Remove them in YAML with `entities: { buffer_top: null }` (and the other buffer keys the preset maps). |
| Two options cannot be combined | A combined storage, a parallel buffer, a series buffer and a separator exclude each other. | Keep the one that matches; the reference names the combinations. |
| The boiler option is missing | It is shown once a boiler entity (`boiler_state`, `boiler_power`, `boiler_flow`) is mapped. | Map the boiler under its section. |

Every option with its details is in [Options: Installation and drawing](../CONFIGURATION.md#installation-and-drawing); how the drawing is laid out for each combination is in [TOPOLOGY](../TOPOLOGY.md).
