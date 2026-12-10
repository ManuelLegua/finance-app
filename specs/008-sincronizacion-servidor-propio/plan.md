# Implementation Plan: Sincronización con un servidor propio

**Branch**: `008-sincronizacion-servidor-propio` | **Date**: 2026-12-10 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/008-sincronizacion-servidor-propio/spec.md`

## Summary

Que el celular pueda guardar una segunda copia de los datos en un servidor
del propio usuario y traer de vuelta lo que cambie en otro dispositivo, sin
que registrar un gasto dependa nunca de la red. El celular sigue siendo
autónomo: todo se guarda primero en SQLite como hoy, y unos **triggers**
anotan cada alta, edición o borrado en una cola de pendientes, así que
**ningún repositorio existente cambia** (D1). Una ronda de sincronización
envía la cola y después pide lo nuevo, con un número de secuencia que pone
el servidor para decidir qué es "lo último" (D5, D6). El servidor es una
API ASP.NET Core 8 con SQLite, una cuenta única y un token por dispositivo
que se puede revocar (D9, D10).

## Technical Context

**Language/Version**: Celular: Dart 3.13.1 / Flutter 3.47.1 (mismo entorno que la feature 001). Servidor: C# 12 / .NET 8 (LTS).

**Primary Dependencies**: Celular: **una** dependencia nueva, `flutter_secure_storage`, para guardar el token en Android Keystore (D10, D11). El cliente HTTP es `HttpClient` de `dart:io`, sin paquete. Servidor: ASP.NET Core 8, `Microsoft.EntityFrameworkCore.Sqlite`, `Microsoft.AspNetCore.Authentication.JwtBearer`, `Microsoft.Extensions.Identity.Core` (solo `PasswordHasher`) y `FluentValidation`.

**Storage**: Celular: SQLite local, `Esquema.version` de **5 a 6**: columna `uuid` en seis tablas, tablas `cambio_pendiente` y `sync_estado`, y triggers. Ninguna columna existente cambia ([data-model.md](./data-model.md) §1). Servidor: un archivo SQLite con `cuenta`, `dispositivo`, `registro` y `contador` (§5).

**Testing**: Celular: `flutter test` con `sqflite_common_ffi`, igual que la spec 005 — la migración v5→v6 sobre una base con datos, los triggers, la cola y `aplicar` se prueban con SQLite real y un `ClienteServidor` en memoria, sin emulador. Las cuatro reglas puras nuevas, con su prueba antes. Servidor: xUnit, con `WebApplicationFactory` y SQLite en memoria para probar la API de punta a punta. **Ejemplos compartidos** en `contracts/ejemplos/`: las pruebas de los dos lados leen los mismos JSON ([contracts/api-sincronizacion.md](./contracts/api-sincronizacion.md)).

**Target Platform**: Celular: Android, igual que 001. Servidor: Linux (o Windows) donde el usuario lo despliegue, detrás de HTTPS.

**Project Type**: el repositorio pasa a tener dos proyectos: la app Flutter (raíz, sin moverse) y el servidor en `servidor/`. La web Angular de la spec 010 irá en `web/`.

**Performance Goals**: un cambio con conexión llega al servidor en menos de 10 s (SC-005, D12). Registrar un gasto sigue en menos de 15 s con o sin conexión (SC-002): el trigger agrega una inserción local, de microsegundos.

**Constraints**: con la sincronización apagada, ninguna conexión, ningún temporizador y ningún `HttpClient` construido (FR-001, SC-004). Solo HTTPS (FR-003). Montos enteros de centavos de punta a punta (FR-013, Principio II). Lo de FR-007 nunca sale.

**Scale/Scope**: cinco historias de usuario, 20 requisitos funcionales, un servidor nuevo con seis rutas, dos repositorios nuevos en el celular, cuatro reglas puras, un `ChangeNotifier` y una sección nueva en Ajustes. Sin pantallas nuevas.

## Constitution Check

*GATE: verificado antes de la Fase 0 y revisado tras el diseño de la Fase 1.* Se evalúa contra la **constitución v4.0.0** (enmienda aprobada el 2026-12-10).

| Principio | Cómo lo cumple este plan | Estado |
|---|---|---|
| **I. Datos locales y privados** *(enmendado v4.0.0)* | El plan se queda dentro de las siete condiciones de la tercera excepción: apagada por defecto (`sync_estado.activa = 0`, los triggers no anotan nada y no se construye ningún cliente de red); solo la dirección que el usuario configura, sin servidor por defecto; solo HTTPS, comprobado antes de abrir una conexión (`validarDireccionServidor`) y también en el servidor; una sola cuenta, creada por consola y sin registro abierto (D10); desvincular y borrar todo desde Ajustes (FR-015); y lo que nunca sale queda fuera por diseño, porque esas tablas **no tienen triggers** (data-model.md §1.4). Sin telemetría ni analítica en ninguno de los dos lados. | PASS |
| **II. Exactitud monetaria (no negociable)** | Los montos viajan como enteros de centavos en JSON y se guardan así en el servidor (Restricciones técnicas v4.0.0). Los dos lados rechazan un número con decimales o no positivo (FR-013), con los mismos ejemplos compartidos. Ningún monto pasa por `double` ni por `decimal`. | PASS |
| **III. Lógica financiera pura y probada** | Ninguna regla financiera cambia ni se copia al servidor (FR-014). Las decisiones nuevas con criterio propio —dirección válida, qué hacer en la primera vinculación, qué aplicar y en qué orden, cuánto esperar para reintentar— son funciones puras en `lib/dominio/`, escritas con su prueba antes. Del lado del servidor, el bloqueo tras intentos fallidos también es una función pura con sus pruebas. | PASS |
| **IV. Claridad sobre sofisticación** | Ajustes muestra en palabras si está sincronizado, cuándo fue la última vez y cuántos cambios faltan (FR-016), y cada error tiene su mensaje (sin conexión, sesión vencida, bloqueo, dato rechazado). La pregunta de FR-012 nombra las dos copias y ofrece exportar un respaldo antes de reemplazar nada. Sin pantallas nuevas: es una sección de Ajustes. | PASS |
| **V. Alcance individual, sin especulación** *(enmendado v4.0.0)* | Un solo usuario, varios dispositivos propios: el servidor tiene una cuenta y dispositivos, sin roles ni compartir. Se descartan por escrito lo que no pide la spec: sincronizar en segundo plano, combinar campos en conflictos, tablas tipadas en el servidor, tokens de refresco y `connectivity_plus` (research.md D8, D10, D12). | PASS |

**Restricciones técnicas**: una dependencia nueva en el celular, justificada en D11 frente a escribir el acceso a Keystore a mano; el resto usa `dart:io`. La persistencia sigue versionada y la migración v5→v6 solo agrega (data-model.md §1). El servidor es ASP.NET Core 8, como fija la enmienda v4.0.0. Interfaz en español.

**Flujo de desarrollo**: especificación → plan → tareas → implementación. Las reglas puras de data-model.md §3 se escriben con su prueba antes.

**Nota de gobernanza**: esta feature quedó habilitada por la enmienda v4.0.0 aprobada el 2026-12-10. Sin ella el Constitution Check no pasaba: el Principio I prohibía la sincronización remota y la cuenta de usuario, y el V la sincronización entre dispositivos. La enmienda que anticipaba la spec 006 pasa a ser v5.0.0.

**Re-evaluación tras la Fase 1**: el diseño (data-model.md, contracts/) no introdujo ninguna desviación. La tabla de Complexity Tracking queda vacía.

## Ajustes a la spec que trae este plan

La investigación encontró tres puntos donde la spec, tal como estaba, era
más difícil o más riesgosa de lo necesario. Se corrigen en la spec y no en
silencio durante la implementación:

| Dónde | Antes | Ahora | Por qué |
|---|---|---|---|
| FR-004 | UUID en cada registro sincronizable | UUID en los que tienen `id` autoincremental; las tablas con clave natural (meta por mes, comercio, configuración) usan esa clave | Dos dispositivos que fijan la meta de diciembre son el mismo registro, no dos (D3) |
| FR-005 | Fecha de modificación y borrado lógico en cada registro | En el celular el borrado sigue siendo físico y queda anotado en la cola; el servidor guarda el borrado lógico y el orden | Evita tocar todas las consultas existentes (D4); el orden lo da el servidor (D5) |
| Caso límite "Mes cerrado" | El celular rechaza cambios de un mes cerrado que llegan del servidor | La regla se aplica donde se edita; lo que llega del servidor se aplica tal cual | Rechazar deja cifras distintas para siempre o revierte cambios legítimos (D7) |

## Project Structure

### Documentation (this feature)

```text
specs/008-sincronizacion-servidor-propio/
├── plan.md                                # Este archivo
├── spec.md                                # Especificación
├── enmienda-constitucion-propuesta.md     # Registro de la enmienda v4.0.0 (aprobada)
├── politica-de-privacidad-propuesta.md    # Reemplaza docs/ antes de la versión que sincroniza
├── research.md                            # Fase 0 — decisiones D1–D12
├── data-model.md                          # Fase 1 — esquema v6, formato, reglas puras, servidor
├── quickstart.md                          # Fase 1 — validación automática y manual
├── contracts/
│   ├── api-sincronizacion.md              # Fase 1 — rutas del servidor
│   ├── repositorio-sincronizacion.md      # Fase 1 — interfaces del celular
│   └── ejemplos/                          # JSON compartidos por las pruebas (T018)
└── tasks.md                               # Fase 2 — T001–T070
```

### Source Code (repository root)

```text
android/app/src/main/
├── AndroidManifest.xml                     # + permiso INTERNET (hoy solo lo tienen los
│                                           # manifiestos de debug y profile)
└── res/xml/network_security_config.xml     # cleartextTrafficPermitted="false" (FR-003)

lib/
├── dominio/
│   ├── modelos/
│   │   └── sincronizacion.dart             # CambioSaliente, CambioEntrante, ClaveRegistro,
│   │                                       # EstadoLocalSync, ResultadoDireccion, DecisionVinculacion
│   ├── calculos/
│   │   └── sincronizacion.dart             # validarDireccionServidor, decidirPrimeraVinculacion,
│   │                                       # planificarAplicacion, siguienteEspera — Dart puro
│   └── repositorios/
│       ├── repositorio_sincronizacion.dart # interfaz (base local)
│       └── cliente_servidor.dart           # interfaz (red)
├── datos/
│   ├── esquema.dart                        # version = 6; DDL de cambio_pendiente, sync_estado, triggers
│   ├── migraciones.dart                    # paso v5 → v6
│   ├── sincronizacion/
│   │   ├── cliente_servidor_http.dart      # dart:io HttpClient; único lugar que abre red
│   │   ├── almacen_token.dart              # flutter_secure_storage
│   │   └── servicio_sincronizacion.dart    # la ronda de D6 y el temporizador de D12
│   └── repositorios/
│       ├── repositorio_sincronizacion_sqlite.dart
│       └── repositorio_respaldo_sqlite.dart  # + vaciar sync_estado y cambio_pendiente en la copia
└── ui/
    ├── estado/
    │   └── estado_sincronizacion.dart      # ChangeNotifier con los estados de data-model.md §4
    └── pantallas/
        └── ajustes/
            └── seccion_sincronizacion.dart # activar, estado, sincronizar ahora,
                                            # desvincular, borrar del servidor

test/
├── dominio/
│   └── sincronizacion_test.dart            # las cuatro reglas puras
├── datos/
│   ├── migracion_006_test.dart             # v5 con datos → v6: UUID únicos, nada más cambia
│   ├── triggers_sincronizacion_test.dart   # apagada no anota; encendida anota; aplicando no anota
│   └── repositorio_sincronizacion_test.dart# tomar, confirmar, aplicar, todo o nada, ejemplos/
├── dobles/
│   └── repositorios_en_memoria.dart        # + ClienteServidorEnMemoria
└── ui/
    └── sincronizacion_test.dart            # pregunta de FR-012, mensajes de error, desvincular

servidor/
├── Finanzas.Servidor.sln
├── src/
│   ├── Finanzas.Servidor.Dominio/          # Cuenta, Dispositivo, Registro; BloqueoPorIntentos (puro);
│   │                                       # validadores por entidad
│   ├── Finanzas.Servidor.Infraestructura/  # EF Core + SQLite, migraciones, PasswordHasher
│   └── Finanzas.Servidor.Api/              # rutas de contracts/api-sincronizacion.md, JWT,
│                                           # ProblemDetails en español, comando crear-cuenta
└── tests/
    ├── Finanzas.Servidor.Dominio.Tests/    # bloqueo (normal, límite, adverso), validadores, ejemplos/
    └── Finanzas.Servidor.Api.Tests/        # WebApplicationFactory: sesión, 401, 429, envío
                                            # idempotente, pedir desde N, borrar todo
```

**Structure Decision**: el servidor vive en `servidor/` dentro del mismo
repositorio y no en uno aparte, para que la spec, los contratos y los
ejemplos compartidos que usan las pruebas de los dos lados estén en un solo
lugar y cambien en el mismo commit. La app Flutter no se mueve de la raíz,
así que ninguna ruta existente cambia. En el celular se respeta la
arquitectura en capas (`ui → datos → dominio → shared`): la red queda
confinada en `lib/datos/sincronizacion/`, donde la guarda de pureza ya
impide que el dominio la importe. Las tablas sincronizables no ganan código
nuevo en sus repositorios: los triggers del esquema hacen ese trabajo (D1).

## Complexity Tracking

Sin violaciones que justificar: el Constitution Check pasa completo antes y después del diseño.
