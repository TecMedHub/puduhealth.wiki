# Sending measurements

Three ways in work today. All of them end in the same place: the measurement is validated
([[Measurement format]]), stored (encrypted in *My record*, see [[Privacy and data]]) and evaluated
with the personal baseline and the rules.

## 1. In-page API: `window.puduHealth`

For an adapter or system running in the same page (a Bluetooth bridge, a device's web software, a
test):

```js
// one measurement
window.puduHealth.registrar({ tipo: 'fc_reposo', valor: 61, fuente: 'chest-strap-ble', calidad: 92 });

// several at once
window.puduHealth.registrar([
  { tipo: 'sueno', valor: 6.5, fuente: 'watch' },
  { tipo: 'temperatura', valor: 37.4, fuente: 'thermometer' },
]);
// → { registros: [ …stored records… ], errores: [ '#2: …' ] }

// text in any accepted file format (JSON, JSON Lines, CSV)
window.puduHealth.importar('tipo,valor\nfc_reposo,58');

window.puduHealth.formato; // 'puduhealth/v1'
```

The app updates immediately. `window.astroHealth` is kept as an alias of the same object.

## 2. File import

For devices that export their data. In the app: **Settings → My data → Import**. Accepted:

- **JSON:** one measurement, a list, or `{ "formato": "puduhealth/v1", "mediciones": [...] }`
- **JSON Lines:** one measurement per line
- **CSV** with a header row:

```csv
tipo,valor,fuente,calidad
fc_reposo,74,banda-ble,92
vfc_rmssd,38,banda-ble,92
temperatura,37.4,termometro-ble,
sueno,5.5,reloj,
```

Ready-to-use sample: [`docs/ejemplo-mediciones.csv`](https://github.com/TecMedHub/puduhealth/blob/main/docs/ejemplo-mediciones.csv).
*Settings → My data → Export* writes the same format, so data can move between devices or systems.

## 3. Phone-camera adapter

A fallback for when there is no sensor; we built it for the challenge because we had no hardware.
A valid 60-second measurement (fingertip over the camera and flash, motion checked with the
accelerometer) enters as that day's `fc_reposo` and `vfc_rmssd`, with `fuente: "celular-ppg"` and
its quality. The test signal is never stored. Signal processing: `pulsometro/assets/ppg.js`.
