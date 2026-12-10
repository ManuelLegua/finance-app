# Contrato: API del servidor de sincronización

**Feature**: 008-sincronizacion-servidor-propio

Todas las rutas van bajo `https://<servidor>/api/`. El servidor **solo**
escucha HTTPS (FR-003). Salvo `POST /sesion`, toda ruta exige
`Authorization: Bearer <token>` de un dispositivo no revocado (FR-017); si
falta, venció o el dispositivo fue revocado, responde `401` sin datos.

Los errores usan `application/problem+json` con mensajes en español.

## `POST /sesion` — iniciar sesión y vincular un dispositivo

```json
{ "correo": "...", "contrasena": "...", "nombreDispositivo": "Celular" }
```

| Respuesta | Cuándo |
|---|---|
| `200 { "token": "...", "dispositivoId": "...", "venceEn": "2027-01-09T..." }` | Credenciales correctas |
| `401` | Correo o contraseña incorrectos (mismo mensaje para los dos, para no revelar cuál) |
| `429` con `Retry-After` | 5 intentos fallidos seguidos; bloqueo de 15 min (FR-020) |

No existe ruta de registro (FR-019).

## `DELETE /sesion` — desvincular este dispositivo

Revoca el dispositivo del token. `204`. No borra datos (FR-015).

## `GET /sync/estado`

```json
{ "tieneDatos": true, "ultimaSecuencia": 1842 }
```

Lo usa la primera vinculación (FR-012) para decidir con
`decidirPrimeraVinculacion`.

## `POST /sync/cambios` — enviar pendientes

```json
{
  "cambios": [
    { "entidad": "transaccion", "clave": "3f6c…", "operacion": "guardado",
      "datos": { "fecha": "2026-12-10", "categoria": "Comida",
                 "monto_centavos": 2590, "descripcion": "Almuerzo" } },
    { "entidad": "transaccion", "clave": "9a01…", "operacion": "borrado" }
  ]
}
```

- Máximo 200 cambios por envío. Se aplican **en orden** y en una sola
  transacción: o entran todos o ninguno.
- Respuesta `200 { "ultimaSecuencia": 1844 }`.
- `400` si algún cambio no pasa su validador (entidad desconocida, campo
  faltante, monto con decimales o no positivo — FR-013). El cuerpo indica
  el índice del cambio rechazado. El celular conserva toda la cola.
- Reenviar un cambio idéntico no lo duplica ni consume secuencia (FR-009).

## `GET /sync/cambios?desde={secuencia}&limite={n}` — pedir cambios

```json
{
  "cambios": [
    { "secuencia": 1843, "entidad": "deuda", "clave": "…", "operacion": "guardado",
      "datos": { "descripcion": "Laptop", "tarjeta_uuid": "…",
                 "cuota_centavos": 45000, "num_cuotas": 12,
                 "mes_inicio_ordinal": 24322, "mes_saldada_ordinal": null } }
  ],
  "hasta": 1843,
  "hayMas": false
}
```

Devuelve el estado **actual** de cada registro modificado después de
`desde` (si un registro cambió tres veces, aparece una vez), incluidas las
lápidas, ordenado por `secuencia`. `limite` por defecto 500, máximo 1000.

## `DELETE /datos` — borrar todos mis datos del servidor

```json
{ "confirmacion": "BORRAR" }
```

Borra todos los registros de la cuenta y reinicia la secuencia. `204`. Sin
la confirmación exacta, `400`. La app pide además su propia confirmación
aparte (FR-015).

## Formato de `datos` por entidad

El de la tabla de [data-model.md §2](../data-model.md#2-qué-se-sincroniza-y-con-qué-clave).
Los nombres de campo son los de las columnas del celular, en `snake_case`,
para que el mapeo sea uno a uno. Fechas como `YYYY-MM-DD`; montos como
enteros de centavos.

**Ejemplos compartidos**: `contracts/ejemplos/*.json` (se crean en la fase
de tareas) contienen un cambio válido y uno inválido por entidad. Las
pruebas del celular **y** las del servidor leen los mismos archivos, para
que los dos lados no puedan entender el formato de forma distinta.
