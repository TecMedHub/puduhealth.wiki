# Writing an adapter

An adapter turns what a device measures into `puduhealth/v1` measurements and hands them to the
platform ([[Sending measurements]]). The engine never changes when a device is added.

## Proposed: standard Bluetooth Low Energy profiles

Instead of a protocol of our own, PuduHealth proposes the standard BLE GATT profiles that
commercial chest straps, watches and thermometers already implement. The app would read them with
Web Bluetooth (Chrome and Edge on computers and Android).

| Standard GATT service | Characteristic | Measurement |
|---|---|---|
| Heart Rate (0x180D) | Heart Rate Measurement (0x2A37), with RR intervals | `fc_reposo`; `vfc_rmssd` computed from the RR intervals |
| Health Thermometer (0x1809) | Temperature Measurement (0x2A1C) | `temperatura` |

Our own wearable (ESP32-S3 with a PPG sensor, in the [project plan](https://github.com/TecMedHub/puduhealth/blob/main/docs/plan.en.md), section 12)
only needs to announce the standard Heart Rate service to work with the platform, and the platform
then works with any strap that already does.

**Status:** designed, not built or tested yet.

## Sketch: a Web Bluetooth heart-rate adapter

Not part of the app yet. It shows the shape of an adapter: read the standard characteristic,
summarize a resting minute, send one measurement.

```js
async function connectHeartRate() {
  const device = await navigator.bluetooth.requestDevice({ filters: [{ services: ['heart_rate'] }] });
  const service = await (await device.gatt.connect()).getPrimaryService('heart_rate');
  const characteristic = await service.getCharacteristic('heart_rate_measurement');
  const beats = [];
  characteristic.addEventListener('characteristicvaluechanged', (event) => {
    const v = event.target.value;
    const bpm = v.getUint8(0) & 0x01 ? v.getUint16(1, true) : v.getUint8(1); // 8- or 16-bit value
    beats.push(bpm);
  });
  await characteristic.startNotifications();
  // after 60 s at rest: one resting heart-rate measurement (median)
  setTimeout(() => {
    const sorted = [...beats].sort((a, b) => a - b);
    window.puduHealth.registrar({ tipo: 'fc_reposo', valor: sorted[sorted.length >> 1], fuente: device.name || 'heart-rate-ble' });
    device.gatt.disconnect();
  }, 60000);
}
```

## Checklist for any adapter

- Send the value in the unit of the type, and send `unidad` when in doubt: a wrong unit is rejected
  instead of stored.
- Fill `fuente` with something that identifies the device, and `calidad` if the device reports it.
- Send one summarized value per day and type (for example, resting heart rate over a quiet minute),
  not a raw stream: the personal baseline works on daily values.
- Read the `errores` returned by `registrar` and show them to the user.
