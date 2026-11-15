# Privacy and data

- Measurements received through the API are stored **only on the device**, encrypted with
  AES-GCM 256-bit; the key is wrapped by a non-exportable device key or by an optional PIN
  (PBKDF2-SHA-256, 600,000 iterations).
- The platform has no server, accounts or analytics: nothing received through the API is sent anywhere.
- The person can see, export (in `puduhealth/v1`) and delete everything from *Settings*.
- In the example mission, imported measurements are not stored.

Full policy, legal framework and known limits:
[personal data handling](https://github.com/TecMedHub/puduhealth/blob/main/docs/privacidad.en.md)
([Spanish](https://github.com/TecMedHub/puduhealth/blob/main/docs/privacidad.es.md)).
