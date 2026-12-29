# i-regul preset (SAPAC)

Preset `iregul`. Back to the [README](../../README.md#supported-heat-pumps).

**Status: partly confirmed.** On one SAPAC Mistral air-to-water installation with a buffer and one circuit: heating, temperatures, flow rate, power and the energy tiles. Hot water, defrost and the alarm come from its history, the integration's source and its sample frames; cooling and further zones are not tested.

## Setup

```yaml
type: custom:heatpump-hydraulic-card
preset: iregul
```

For heat pumps with an i-regul controller through [WattKeeper - i-regul](https://github.com/crapitouille/ha-iregul_sapac) (HACS, domain `iregul`). The controller supplies the entity names, always in French, and the integration sets no translation keys. The preset therefore works with entity ids: the slug in front of `_temperature_depart_condenseur` plus the name. An area in front of the device name (`sensor.house_pompe_a_chaleur_…`) belongs to the slug. An entity id changed by hand is not found; map it in the card configuration.

The other i-regul integrations (`integration_iregul`, `i_regul_heatpump`) name their entities differently and are not covered.

## Mapped

- Running from `compresseur`, hot water from `eau_chaude_sanitaire` (O@1), as there is no operating-mode entity. `etat` is the status text.
- `defrost`: `vanne_inversion` (O@10), only while `autorisation_rafraichissement` is off. The card follows the switch when it changes. In the sample frames the valve is on while the unit cools; on the reference installation it went off in the same poll in which the defrost counter stopped.
- `flow` / `return` / `volume`: `temperature_depart_condenseur` / `temperature_retour_condenseur` / `debit_chauffage`. `power` / `heat`: `puissance_absorbee` / `puissance_calorifique`.
- `primary_pump_state`: `circulateur_technique` (O@100), on with the compressor for hot water, heating and cooling.
- `fan_speed`: `capteur` (O@8), the source output.
- `buffer_top`: `temperature_ballon_tampon`. `dhw_top`, `dhw_target`: `temperature_ecs`, `water_heater.…_ecs1`.
- `hc_pump`: `circulateur_zone_N`. `hc_setpoint`: `consigne_calculee_zone_1N`, disabled in the integration by default; enable it to see the water target.
- `heater`, `dhw_heater`: `appoint_chauffage`, `appoint_ecs`.
- Counters per use, added over the tariffs T1 to T3 that are enabled.

## Known limits

- **Cooling** is not shown as a mode of its own: the card says heating while the unit cools, and with cooling authorised no defrost is shown.
- **`appoint_chauffage` can stay on without drawing power.** On the reference installation it was on all afternoon while `puissance_accessoires` moved between 0 and 14 kW. Map that sensor as `heater` to see the power; it also contains the circulators, so a small value can remain.
- **Electricity totals** leave out the electric backup. If a pulse counter of the controller measures it, add it with `tile_sources`.
- The controller is read every 5 minutes, so short defrosts can be missed.

## Flow and return the wrong way round

If the return is warmer than the flow and the heat output negative while the unit heats, and both change sign during a defrost, the two condenser probes are connected the wrong way round. Until that is corrected:

```yaml
entities:
  flow: sensor.<device>_temperature_retour_condenseur
  return: sensor.<device>_temperature_depart_condenseur
  heat: null   # worked out from flow rate and spread
```
