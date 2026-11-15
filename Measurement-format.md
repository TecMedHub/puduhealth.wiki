# Measurement format · `puduhealth/v1`

One measurement is a JSON object:

```json
{ "tipo": "fc_reposo", "valor": 61, "persona": "P01", "dia": 300, "fuente": "chest-strap-ble", "calidad": 85 }
```

Field names are Spanish, as in the rest of the code (`tipo` = type, `valor` = value).

| Field | Required | Meaning |
|---|---|---|
| `tipo` | yes | One of the types below |
| `valor` | yes | A finite number, in the unit of the type |
| `persona` | no | Crew member id. If missing, the person shown in the app (`YO` in *My record*) |
| `dia` | no | Integer day. Mission day in the example mission (negative = baseline on Earth); in *My record*, days 1–7 are the calibration (`-7` to `-1`) and day 8 is `0`. If missing, the day shown in the app |
| `t` | no | ISO 8601 date and time. If missing, computed from the day |
| `fuente` | no | Who measured (`chest-strap-ble`, `watch`, `thermometer`, `celular-ppg`…). Default `externo` |
| `calidad` | no | Signal quality from 0 to 100, if the device provides it |
| `unidad` | no | If present, it must match the unit of the type |

## Types

| `tipo` | Unit | Risk |
|---|---|---|
| `fc_reposo` (resting heart rate) | lpm (bpm) | cardiovascular |
| `vfc_rmssd` (HRV, RMSSD) | ms | cardiovascular |
| `vo2max` | ml/kg/min | cardiovascular |
| `ejercicio_aerobico` (aerobic exercise) | min | cardiovascular |
| `ejercicio_resistencia` (resistance exercise) | min | bone and muscle |
| `sueno` (sleep) | h | behavioral |
| `animo_valencia`, `animo_activacion` (mood) | 1-9 | behavioral |
| `kss` (Karolinska sleepiness scale) | 1-9 | behavioral |
| `phq9` | points | behavioral |
| `sintomas` (symptom count) | n | immune |
| `sintoma_respiratorio`, `sintoma_digestivo`, `sintoma_fatiga`, `sintoma_piel` | 0-1 | immune |
| `temperatura` | °C | immune |
| `dosis_radiacion` (radiation dose) | mSv | radiation |

## Validation

- An unknown `tipo`, a non-numeric `valor` or a non-integer `dia` is rejected.
- **Units are checked:** if `unidad` is sent and does not match (a temperature in `°F`, a dose in
  `mGy`), the measurement is rejected instead of entering with a wrong value.
- Errors are reported one by one and do not stop the other measurements in the same batch.
- A measurement **replaces** the one with the same `persona`, `dia` and `tipo`.
- The mission phase (`tierra`, `transito`, `superficie`, `regreso`, `seguimiento`) is set by the
  platform from the day; senders never send it.

## A batch

```json
{ "formato": "puduhealth/v1", "mediciones": [
  { "tipo": "fc_reposo", "valor": 58, "fuente": "watch" },
  { "tipo": "sueno", "valor": 6.5, "fuente": "watch" }
] }
```

A plain list `[ {…}, {…} ]` or a single measurement `{…}` is also accepted.
