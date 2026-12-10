# Contrato: `RepositorioSincronizacion` y `ClienteServidor`

**Feature**: 008-sincronizacion-servidor-propio

Siguen las reglas transversales de
`001-gestion-sueldo-ahorro/contracts/repositorios.md`: interfaces en
`lib/dominio/repositorios/`, implementaciones en `lib/datos/`, y **ninguno
decide reglas de negocio**: qué aplicar y en qué orden lo decide
`planificarAplicacion` (data-model.md §3).

## `ClienteServidor` (red)

La única pieza que abre conexiones. Implementación con `HttpClient` de
`dart:io` (D11).

```dart
Future<Sesion>               iniciarSesion(Uri servidor, String correo, String contrasena);
Future<void>                 cerrarSesion();
Future<EstadoServidor>       estado();
Future<int>                  enviar(List<CambioSaliente> cambios);
Future<PaginaCambios>        pedir({required int desde, int limite = 500});
Future<void>                 borrarTodo();
```

| Garantía | |
|---|---|
| HTTPS | `iniciarSesion` MUST rechazar un `Uri` que no sea `https` **antes** de abrir una conexión (usa `validarDireccionServidor`). |
| Sin sincronización activa, sin red | Con `sync_estado.activa = 0`, la app MUST NOT construir esta clase (FR-001, SC-004). |
| Errores tipados | Distingue `SinConexion`, `SesionVencida` (401), `Bloqueado` (429, con espera) y `Rechazado` (400, con índice). La UI muestra un mensaje distinto para cada uno. |
| Contraseña | Se usa una vez para obtener el token y no se guarda en ningún lado (FR-018). |

## `RepositorioSincronizacion` (base local)

```dart
Future<EstadoLocalSync>       leerEstado();
Future<void>                  activar(Uri servidor);
Future<void>                  desactivar();
Future<bool>                  tieneDatosSincronizables();
Future<void>                  encolarTodo();
Future<List<CambioSaliente>>  tomarPendientes({int maximo = 200});
Future<void>                  confirmarEnviados(List<CambioSaliente> enviados, int ultimaSecuencia);
Future<Set<ClaveRegistro>>    clavesPendientes();
Future<void>                  aplicar(List<CambioEntrante> cambios, int hasta);
Future<void>                  vaciarSincronizables();
Future<int>                   cantidadPendientes();
```

| Método | Garantía |
|---|---|
| `activar` / `desactivar` | Cambian `sync_estado.activa`. Desactivar **no borra** ningún dato local ni la cola (FR-015). |
| `encolarTodo()` | Primera subida: anota un pendiente `guardado` por cada registro sincronizable existente, en una transacción. Si la subida se corta, lo que falta sigue en la cola (US2, escenario 2). |
| `tomarPendientes` | Lee la cola en orden y arma cada cambio con el contenido **actual** de la fila (D2). Para una deuda, traduce `tarjeta_id` a `tarjeta_uuid`. |
| `confirmarEnviados` | Borra de la cola solo esos pendientes, y solo si no cambiaron mientras se enviaban (compara `orden`). |
| `aplicar` | En una transacción con `aplicando = 1` (los triggers no encolan, D1): inserta, actualiza o borra cada cambio, traduce `tarjeta_uuid` a `tarjeta_id`, recalcula `mes_ordinal` desde `fecha`, y guarda `hasta` como `ultima_secuencia`. Rechaza un monto que no sea entero positivo (FR-013). Si algo falla, no aplica nada. |
| `vaciarSincronizables` | Para "conservar la copia del servidor" (FR-012): borra las tablas sincronizables con `aplicando = 1` antes de bajar todo. La UI ofrece exportar un respaldo (spec 005) antes de llamarlo. |

## `ServicioSincronizacion` (orquestación, `lib/datos/`)

Une los dos anteriores. Una **ronda** (D6):

1. Mientras haya pendientes: `tomarPendientes` → `enviar` → `confirmarEnviados`.
2. Mientras `hayMas`: `pedir(desde: ultima_secuencia)` →
   `planificarAplicacion(..., clavesPendientes())` → `aplicar`.
3. Actualizar `ultima_sync_en`.

Nunca corren dos rondas a la vez. Una ronda que falla deja la cola y la
última secuencia como estaban antes del paso que falló.

**Privacidad (Principio I, enmienda v4.0.0)**: estas tres piezas son las
únicas que mueven datos fuera del celular, solo hacia la dirección que el
usuario configuró, y solo con la sincronización activa.
