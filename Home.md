# PuduHealth API

> 🇬🇧 English · 🇨🇱 [Español](API-en-español)

PuduHealth is an open health-monitoring platform. **Any source of measurements** (a sensor or
medical device of our own design or from another maker, onboard equipment, another system, the
person's daily check-in) delivers **measurements** through one open API, in one format:
**`puduhealth/v1`**. The platform treats every measurement the same: the personal baseline, the
cited rules and the traffic light do not know where a value came from. Hardware can change or be
added without touching the engine.

```
source ──► adapter ──► measurement { tipo, valor, … } ──► record ──► personal baseline · cited rules · app
```

| Page | What it covers |
|---|---|
| [[Measurement format]] | The `puduhealth/v1` measurement: fields, types, units, validation |
| [[Sending measurements]] | The three ways in that work today: in-page API, file import, camera adapter |
| [[Writing an adapter]] | How to connect a device: standard Bluetooth profiles and a code sketch |
| [[Privacy and data]] | Where measurements are stored and how they are protected |

## Status

| Built and tested | Designed, not built yet |
|---|---|
| `puduhealth/v1` format with unit checks (`app/js/entrada.js`, tests in `app/tests/entrada.test.js`) | Web Bluetooth adapter for the standard Heart Rate and Health Thermometer profiles |
| In-page API `window.puduHealth` | Our own ESP32-S3 wearable announcing the standard Heart Rate service |
| JSON, JSON Lines and CSV import | |
| Phone-camera adapter (a fallback we built because we had no hardware) | |

Live app: <https://tecmedhub.github.io/puduhealth/app/> · Code: <https://github.com/TecMedHub/puduhealth>
