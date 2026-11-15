# API de PuduHealth (español)

> 🇬🇧 [English](Home) · 🇨🇱 Español

PuduHealth es una plataforma abierta de monitoreo de salud. **Cualquier fuente** (un sensor o
equipo médico de diseño propio o de otro fabricante, un equipo de la nave, otro sistema, el
registro diario de la persona) entrega **mediciones** por una API abierta, en un solo formato:
**`puduhealth/v1`**. La plataforma las trata igual: la línea base personal, las reglas citadas y el
semáforo no saben de dónde vino cada valor. El hardware se puede cambiar o agregar sin tocar el motor.

```
fuente ──► adaptador ──► medición { tipo, valor, … } ──► registro ──► línea base · reglas citadas · app
```

## La medición

```json
{ "tipo": "fc_reposo", "valor": 61, "persona": "P01", "dia": 300, "fuente": "banda-ble", "calidad": 85 }
```

| Campo | Obligatorio | Qué es |
|---|---|---|
| `tipo` | sí | Uno de los tipos de [[Measurement format]] |
| `valor` | sí | Número, en la unidad del tipo |
| `persona` | no | Tripulante; si falta, el que se ve en la app (`YO` en *Mi registro*) |
| `dia` | no | Día entero; si falta, el que se ve en la app |
| `t` | no | Fecha y hora ISO 8601; si falta, se calcula desde el día |
| `fuente` | no | Quién midió; por defecto `externo` |
| `calidad` | no | 0 a 100, si el equipo la entrega |
| `unidad` | no | Si viene, debe coincidir con la del tipo: una temperatura en °F se rechaza en vez de entrar mal |

Una medición reemplaza a la del mismo tipo, persona y día. Los errores se informan uno por uno y no
detienen a las demás.

## Formas de entregarla (construidas hoy)

**1. API en la página**

```js
window.puduHealth.registrar({ tipo: 'fc_reposo', valor: 61, fuente: 'banda-ble' });
window.puduHealth.registrar([{ tipo: 'sueno', valor: 6.5 }, { tipo: 'kss', valor: 4 }]);
// → { registros: [...], errores: [] }
window.puduHealth.importar('tipo,valor\nfc_reposo,58');
```

**2. Archivo:** *Ajustes → Mis datos → Importar* acepta JSON, JSON Lines y CSV. Ejemplo:
[`docs/ejemplo-mediciones.csv`](https://github.com/TecMedHub/puduhealth/blob/main/docs/ejemplo-mediciones.csv).
*Exportar* escribe el mismo formato.

**3. Cámara del celular:** un adaptador alternativo que construimos para el reto porque no teníamos
hardware. Una medición válida de 60 s entra como `fc_reposo` y `vfc_rmssd` del día.

## Diseñado, aún no construido

Bluetooth Low Energy estándar (servicios Heart Rate 0x180D y Health Thermometer 0x1809) leído con
Web Bluetooth, y nuestro wearable ESP32-S3 anunciando el servicio estándar de frecuencia cardíaca.
Detalles y un esbozo de código: [[Writing an adapter]].

## Datos

Lo que entra por la API se guarda sólo en el dispositivo, cifrado con AES-GCM de 256 bits.
[Tratamiento de datos personales](https://github.com/TecMedHub/puduhealth/blob/main/docs/privacidad.es.md).
