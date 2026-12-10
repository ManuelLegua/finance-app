---

description: "Task list for feature implementation"
---

# Tasks: Sincronización con un servidor propio

**Input**: Design documents from `/specs/008-sincronizacion-servidor-propio/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/api-sincronizacion.md](./contracts/api-sincronizacion.md), [contracts/repositorio-sincronizacion.md](./contracts/repositorio-sincronizacion.md)

**Tests**: incluidos y **obligatorios**. El Principio III exige que las reglas puras nuevas tengan su prueba antes que su implementación, y el bloqueo por intentos fallidos del servidor sigue la misma regla. Casi todo lo delicado —la migración, los triggers, la cola, aplicar lo que baja— se prueba sin emulador con `sqflite_common_ffi` y un servidor en memoria; la API se prueba de punta a punta con `WebApplicationFactory`.

**Organization**: agrupadas por historia de usuario, para que cada una se pueda implementar y validar por separado.

## Format: `[ID] [P?] [Story] Descripción`

- **[P]**: se puede hacer en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: a qué historia pertenece (US1 a US5)
- **[MANUAL]**: necesita dispositivo o emulador; no se puede automatizar
- **[SRV]**: tarea del servidor, en `servidor/`
- Cada tarea nombra el archivo exacto que toca

## Path Conventions

La app Flutter sigue en la raíz (`lib/`, `test/`), sin moverse. El servidor es nuevo y vive en `servidor/` (`src/` y `tests/`). Estructura completa en [plan.md](./plan.md).

**Nota sobre el esquema**: esta feature sube `Esquema.version` de 5 a 6 y **solo agrega**: la columna `uuid`, dos tablas y triggers. Si alguna tarea parece pedir cambiar una columna existente o tocar un repositorio existente para anotar pendientes, está mal entendida (D1 de research.md).

---

## Phase 1: Setup

**Purpose**: dejar listos el proyecto del servidor y la única dependencia nueva del celular

- [ ] T001 Agregar `flutter_secure_storage` a `pubspec.yaml` con `flutter pub add` y comprobar que la app sigue compilando en Android. La versión se fija acá (D11 de research.md)
- [ ] T002 [P] Verificar que `flutter_secure_storage` no abre conexiones de red ni introduce telemetría, y anotar el hallazgo al final de D11 en `research.md`. **Si lo incumpliera, se cae la dependencia, no el Principio I**
- [ ] T003 [P] Agregar el permiso `INTERNET` a `android/app/src/main/AndroidManifest.xml` (hoy solo está en los manifiestos de debug y profile) y crear `android/app/src/main/res/xml/network_security_config.xml` con `cleartextTrafficPermitted="false"`, referenciado desde el manifiesto (FR-003)
- [ ] T004 [P] [SRV] Crear `servidor/Finanzas.Servidor.sln` con los proyectos `Finanzas.Servidor.Dominio`, `Finanzas.Servidor.Infraestructura`, `Finanzas.Servidor.Api` y sus dos proyectos de prueba (xUnit), en .NET 8, con referencias en el sentido `Api → Infraestructura → Dominio`
- [ ] T005 [P] [SRV] Agregar los paquetes del plan: `Microsoft.EntityFrameworkCore.Sqlite`, `Microsoft.AspNetCore.Authentication.JwtBearer`, `Microsoft.Extensions.Identity.Core`, `FluentValidation` y `Microsoft.AspNetCore.Mvc.Testing` en las pruebas. Ningún paquete de telemetría
- [ ] T006 [P] Crear `.github/workflows/ci.yml` con dos trabajos: `flutter test` + `flutter analyze` para la app, y `dotnet test` para `servidor/`

---

## Phase 2: Foundational (prerrequisitos bloqueantes)

**Purpose**: el esquema v6, las reglas puras, los contratos, los ejemplos compartidos y el núcleo del servidor que todas las historias necesitan

**⚠️ CRÍTICO**: ninguna historia puede empezar hasta que esta fase esté completa

### Celular: esquema v6

- [ ] T007 Escribir `test/datos/migracion_006_test.dart` **antes** de la migración: una base v5 con datos en las nueve tablas sincronizables sube a v6 con **todas** las filas y montos iguales, cada fila con un `uuid` con formato v4 y sin repetidos, y `sync_estado.activa = 0`
- [ ] T008 Agregar a `lib/datos/esquema.dart` el DDL de `cambio_pendiente`, `sync_estado`, los índices únicos de `uuid` y los triggers de data-model.md §1, subir `version` a 6 e incluir todo en `creacion` para instalaciones nuevas
- [ ] T009 Agregar el paso v5 → v6 a `lib/datos/migraciones.dart` hasta que T007 pase: `ADD COLUMN uuid`, rellenar con la expresión UUID v4 en SQL, índice único, tablas nuevas y triggers. Ninguna tabla se borra ni se recrea
- [ ] T010 [P] Escribir `test/datos/triggers_sincronizacion_test.dart`: con `activa = 0`, insertar, editar y borrar en cada tabla sincronizable **no** anota nada (FR-001)
- [ ] T011 [P] Ampliar `test/datos/triggers_sincronizacion_test.dart`: con `activa = 1`, cada alta y edición anota `guardado` y cada borrado anota `borrado`, una sola fila por registro y al final de la cola (D2); una fila nueva recibe `uuid` sin que el repositorio lo asigne (D3)
- [ ] T012 [P] Ampliar `test/datos/triggers_sincronizacion_test.dart`: con `aplicando = 1` no se anota nada (sin eco, D1); prender la captura de notificaciones y escribir en `consumo_pendiente` o `notificacion_diagnostico` **nunca** anota nada (FR-007)

### Celular: dominio

- [ ] T013 [P] Crear `lib/dominio/modelos/sincronizacion.dart` con `CambioSaliente`, `CambioEntrante`, `ClaveRegistro`, `EstadoLocalSync`, `ResultadoDireccion` y `DecisionVinculacion`. Dart puro: sin `dart:io`, sin `sqflite`, sin Flutter
- [ ] T014 [P] Escribir `test/dominio/sincronizacion_test.dart` **antes de implementar** (Principio III), con caso normal, límite y adverso para cada una de las cuatro reglas de data-model.md §3: `validarDireccionServidor` (https válido; `http://`, sin esquema, vacío), `decidirPrimeraVinculacion` (las cuatro combinaciones), `planificarAplicacion` (omite claves con pendiente local; tarjetas antes que deudas; lista vacía) y `siguienteEspera` (0, 1, 2, 3 y muchos intentos, con el tope de 5 min)
- [ ] T015 Implementar las cuatro reglas en `lib/dominio/calculos/sincronizacion.dart` hasta que T014 pase
- [ ] T016 [P] Definir las interfaces `RepositorioSincronizacion` en `lib/dominio/repositorios/repositorio_sincronizacion.dart` y `ClienteServidor` en `lib/dominio/repositorios/cliente_servidor.dart`, con la garantía de cada método tal como la fija `contracts/repositorio-sincronizacion.md`
- [ ] T017 [P] Agregar `ClienteServidorEnMemoria` a `test/dobles/repositorios_en_memoria.dart`: guarda registros con secuencia, es idempotente como el servidor real y permite simular sin conexión, sesión vencida, bloqueo y un corte a mitad de un envío

### Ejemplos compartidos

- [ ] T018 [P] Crear `specs/008-sincronizacion-servidor-propio/contracts/ejemplos/` con un JSON válido y uno inválido por entidad de data-model.md §2 (nueve entidades); los inválidos cubren monto con decimales, monto cero o negativo y campo faltante (FR-013)

### Servidor: núcleo

- [ ] T019 [P] [SRV] Escribir `tests/Finanzas.Servidor.Dominio.Tests/BloqueoPorIntentosTests.cs` **antes de implementar**: 4 fallos no bloquean, el 5.º bloquea 15 minutos, un acierto reinicia el contador, y al minuto 15 vuelve a aceptar (FR-020)
- [ ] T020 [SRV] Implementar `BloqueoPorIntentos` como función pura en `src/Finanzas.Servidor.Dominio/` hasta que T019 pase, recibiendo la hora como parámetro (como `cierre_mes.dart` recibe `hoy`)
- [ ] T021 [P] [SRV] Escribir `tests/Finanzas.Servidor.Dominio.Tests/ValidadoresTests.cs` que lea los archivos de `contracts/ejemplos/`: cada válido pasa y cada inválido se rechaza
- [ ] T022 [SRV] Implementar un validador FluentValidation por entidad en `src/Finanzas.Servidor.Dominio/Validadores/` hasta que T021 pase. Los montos se leen como `long`; un número con decimales no se convierte, se rechaza
- [ ] T023 [SRV] Crear las entidades y el `DbContext` en `src/Finanzas.Servidor.Infraestructura/` con `cuenta`, `dispositivo`, `registro` y `contador` de data-model.md §5, con su primera migración de EF Core
- [ ] T024 [SRV] Configurar en `src/Finanzas.Servidor.Api/Program.cs`: solo HTTPS con HSTS, JWT que además verifica que el dispositivo no esté revocado (D10), `ProblemDetails` en español y Swagger solo en desarrollo
- [ ] T025 [SRV] Implementar el comando `crear-cuenta` en `src/Finanzas.Servidor.Api/`: pide correo y contraseña por consola, guarda el hash con `PasswordHasher` y se niega si ya hay una cuenta (FR-018, FR-019)

**Checkpoint**: el esquema v6 migra sin perder nada, la cola se llena sola solo cuando debe, las reglas están probadas y el servidor tiene cuenta, validación y autenticación. Las historias pueden empezar.

---

## Phase 3: User Story 1 — Vincular el celular con mi servidor (P1) 🎯 MVP

**Goal**: activar la sincronización desde Ajustes con la dirección del servidor y la cuenta única. Apagada, la app es la de hoy.

**Independent Test**: con la sincronización apagada no hay ninguna conexión; al activarla e iniciar sesión, Ajustes muestra el celular vinculado.

### Tests para US1 ⚠️

- [ ] T026 [P] [US1] [SRV] Escribir en `tests/Finanzas.Servidor.Api.Tests/SesionTests.cs`: credenciales correctas dan token; incorrectas dan `401` con el mismo mensaje para correo y contraseña; al sexto intento tras cinco fallos, `429` con `Retry-After` aun con la contraseña correcta; ninguna ruta crea cuentas (FR-017 a FR-020)
- [ ] T027 [P] [US1] [SRV] Ampliar `SesionTests.cs`: sin token, con token vencido o de un dispositivo revocado, toda ruta de `/sync` responde `401` y ningún dato
- [ ] T028 [P] [US1] Escribir `test/ui/sincronizacion_test.dart`: una dirección `http://` se rechaza con su mensaje **sin llamar** al cliente; contraseña incorrecta, bloqueo y sin conexión muestran mensajes distintos y la app sigue usable (US1, escenarios 3 y 4)
- [ ] T029 [P] [US1] Ampliar `test/ui/sincronizacion_test.dart`: con la sincronización apagada no se construye ningún `ClienteServidor` ni corre ningún temporizador (FR-001, SC-004)

### Implementación para US1

- [ ] T030 [US1] [SRV] Implementar `POST /api/sesion` y `DELETE /api/sesion` hasta que T026 y T027 pasen, usando `BloqueoPorIntentos` y creando un `dispositivo` por inicio de sesión
- [ ] T031 [US1] Implementar `ClienteServidorHttp` en `lib/datos/sincronizacion/cliente_servidor_http.dart` con `HttpClient` de `dart:io`: valida la dirección con `validarDireccionServidor` antes de conectar y traduce las respuestas a los errores tipados del contrato
- [ ] T032 [P] [US1] Implementar `AlmacenToken` en `lib/datos/sincronizacion/almacen_token.dart` sobre `flutter_secure_storage`. La contraseña nunca pasa por acá (FR-018)
- [ ] T033 [US1] Implementar `activar`, `desactivar` y `leerEstado` en `lib/datos/repositorios/repositorio_sincronizacion_sqlite.dart`
- [ ] T034 [US1] Crear `EstadoSincronizacion` en `lib/ui/estado/estado_sincronizacion.dart` con los estados de data-model.md §4, y registrarlo en `lib/main.dart` sin construir el cliente mientras `activa = 0`
- [ ] T035 [US1] Crear `lib/ui/pantallas/ajustes/seccion_sincronizacion.dart` y montarla en `pantalla_ajustes.dart`: activar con dirección, correo y contraseña; estado con fecha de la última sincronización (FR-016). Es una sección más, no una pantalla nueva (Principio IV)

**Checkpoint**: el celular se vincula y lo dice. Todavía no viaja ningún dato.

---

## Phase 4: User Story 2 — Primera subida de lo que ya tengo (P1)

**Goal**: al vincular por primera vez, todo lo del celular llega al servidor sin duplicar ni cambiar un centavo; si el servidor ya tiene datos, se pregunta.

**Independent Test**: vincular con datos de varios meses y comparar las cifras de cada mes con los datos del servidor: idénticas al centavo.

### Tests para US2 ⚠️

- [ ] T036 [P] [US2] [SRV] Escribir en `tests/Finanzas.Servidor.Api.Tests/EnvioTests.cs`: `POST /sync/cambios` aplica en orden y en una transacción; enviar dos veces el mismo lote no cambia la secuencia ni duplica (FR-009); un cambio inválido devuelve `400` con su índice y no aplica **ninguno** del lote; una deuda cuya tarjeta todavía no llegó se acepta (D8)
- [ ] T037 [P] [US2] Escribir en `test/datos/repositorio_sincronizacion_test.dart`: `encolarTodo` anota un pendiente por cada registro sincronizable; `tomarPendientes` arma cada cambio con el contenido actual de la fila y la deuda con `tarjeta_uuid`; el resultado coincide con `contracts/ejemplos/`
- [ ] T038 [P] [US2] Ampliar `test/datos/repositorio_sincronizacion_test.dart`: una primera subida cortada a la mitad deja en la cola exactamente lo que falta, y al retomar el servidor en memoria no tiene nada duplicado (US2, escenario 2)
- [ ] T039 [P] [US2] Escribir en `test/datos/` la prueba de SC-001: con datos de varios meses, subir todo, bajar todo en una base vacía y comprobar que `resumen_mes` da las mismas cifras al centavo en **todos** los meses
- [ ] T040 [P] [US2] Ampliar `test/ui/sincronizacion_test.dart`: si el celular y el servidor tienen datos, aparece la pregunta de FR-012 con las dos copias nombradas y la opción de exportar un respaldo antes; no se mezcla nada hasta elegir

### Implementación para US2

- [ ] T041 [US2] [SRV] Implementar `GET /api/sync/estado` y `POST /api/sync/cambios` hasta que T036 pase: secuencia por cuenta en una transacción, idempotencia por contenido, lápidas para `borrado`
- [ ] T042 [US2] Implementar `encolarTodo`, `tomarPendientes`, `confirmarEnviados` y `tieneDatosSincronizables` en `repositorio_sincronizacion_sqlite.dart` hasta que T037 y T038 pasen. `confirmarEnviados` borra un pendiente solo si su `orden` no cambió mientras se enviaba
- [ ] T043 [US2] Implementar el paso de envío de la ronda en `lib/datos/sincronizacion/servicio_sincronizacion.dart`: lotes de hasta 200, en orden
- [ ] T044 [US2] Implementar la primera vinculación en `EstadoSincronizacion` con `decidirPrimeraVinculacion` hasta que T040 pase, incluido "conservar la copia del celular" (borra el servidor y sube todo) y "conservar la del servidor" (`vaciarSincronizables` y baja todo, que se completa en US4)

**Checkpoint**: lo que ya había en el celular está en el servidor, idéntico.

---

## Phase 5: User Story 3 — Cambios del día a día, con o sin señal (P1)

**Goal**: registrar sigue siendo instantáneo; lo que se hace sin señal se envía solo cuando vuelve.

**Independent Test**: en modo avión, registrar tres gastos y editar una deuda; al volver la señal, los cuatro llegan en orden.

### Tests para US3 ⚠️

- [ ] T045 [P] [US3] Ampliar `test/datos/repositorio_sincronizacion_test.dart`: con el servidor en memoria "sin conexión", registrar tres gastos y editar una deuda deja cuatro pendientes; al "volver la red", una ronda los envía en orden y la cola queda vacía (SC-003)
- [ ] T046 [P] [US3] Ampliar el mismo archivo: borrar un gasto ya sincronizado deja una lápida en el servidor (US3, escenario 4); editarlo mientras se enviaba no pierde la edición (la deja en la cola)
- [ ] T047 [P] [US3] Ampliar `test/ui/sincronizacion_test.dart`: con sesión vencida, los pendientes se conservan, Ajustes pide iniciar sesión otra vez y, después de hacerlo, se envían
- [ ] T048 [P] [US3] Ampliar `test/datos/rendimiento_test.dart`: registrar un gasto con la sincronización activa sigue dentro del límite actual (SC-002)

### Implementación para US3

- [ ] T049 [US3] Implementar en `servicio_sincronizacion.dart` el temporizador de D12: con la app en primer plano y la sincronización activa, revisar cada 5 s si hay pendientes y correr una ronda; reintentos con `siguienteEspera`; nunca dos rondas a la vez
- [ ] T050 [US3] Conectar el ciclo de vida de la app en `lib/main.dart`: ronda al abrir y al volver a primer plano; temporizador detenido en segundo plano (FR-011, D12)
- [ ] T051 [US3] Mostrar en `seccion_sincronizacion.dart` "n cambios sin enviar" y "Sin conexión. Tus cambios están guardados en el celular." con texto, no solo con color (FR-016, Principio IV)

**Checkpoint**: el uso diario funciona igual que hoy y además llega al servidor.

---

## Phase 6: User Story 4 — Recibir lo que cambié en otro lado (P2)

**Goal**: lo que cambia en el servidor aparece en el celular al abrir, al volver a primer plano o a mano.

**Independent Test**: crear un gasto directo en el servidor; al abrir la app, aparece y el resumen del mes lo incluye.

### Tests para US4 ⚠️

- [ ] T052 [P] [US4] [SRV] Escribir en `tests/Finanzas.Servidor.Api.Tests/PedidoTests.cs`: `GET /sync/cambios?desde=N` devuelve el estado actual de lo modificado después de N, una vez por registro, con lápidas, ordenado, y pagina con `hayMas`
- [ ] T053 [P] [US4] Ampliar `test/datos/repositorio_sincronizacion_test.dart`: `aplicar` inserta, actualiza y borra; traduce `tarjeta_uuid` a `tarjeta_id`; recalcula `mes_ordinal` desde `fecha`; no anota nada en la cola; y con un monto inválido en el lote **no aplica nada** (FR-013)
- [ ] T054 [P] [US4] Ampliar el mismo archivo: un cambio que llega para un registro con pendiente local se omite, y después de enviar el pendiente gana la versión local (D6, US4 escenario 2); un cambio de un mes cerrado se aplica tal cual (D7)

### Implementación para US4

- [ ] T055 [US4] [SRV] Implementar `GET /api/sync/cambios` hasta que T052 pase
- [ ] T056 [US4] Implementar `aplicar`, `clavesPendientes` y `vaciarSincronizables` en `repositorio_sincronizacion_sqlite.dart` hasta que T053 y T054 pasen, dentro de una transacción con `aplicando = 1`
- [ ] T057 [US4] Completar la ronda en `servicio_sincronizacion.dart` (enviar, después pedir mientras `hayMas`, con `planificarAplicacion`) y avisar a los `ChangeNotifier` del mes para que las cifras se recalculen
- [ ] T058 [US4] Agregar "Sincronizar ahora" en `seccion_sincronizacion.dart` (FR-011)

**Checkpoint**: la ida y vuelta está completa. Es la base que usan las specs 009 y 010.

---

## Phase 7: User Story 5 — Desvincular y borrar mis datos del servidor (P2)

**Goal**: dejar de sincronizar sin tocar lo local, y borrar todo lo del servidor con una confirmación aparte.

**Independent Test**: borrar los datos del servidor y comprobar por la API que no queda nada de la cuenta, mientras el celular conserva todo.

### Tests para US5 ⚠️

- [ ] T059 [P] [US5] [SRV] Escribir en `tests/Finanzas.Servidor.Api.Tests/BorradoTests.cs`: `DELETE /datos` sin la confirmación exacta da `400`; con ella deja la cuenta sin registros y la secuencia en 0; `DELETE /sesion` revoca el dispositivo y su token deja de servir
- [ ] T060 [P] [US5] Ampliar `test/ui/sincronizacion_test.dart`: desvincular conserva todos los datos locales y apaga el temporizador; borrar del servidor exige una confirmación aparte y no toca ningún dato del celular (FR-015)

### Implementación para US5

- [ ] T061 [US5] [SRV] Implementar `DELETE /api/datos` hasta que T059 pase
- [ ] T062 [US5] Agregar "Desvincular" y "Borrar mis datos del servidor" en `seccion_sincronizacion.dart`, con aviso de ícono **y** texto siguiendo `aviso_mes_cerrado.dart`, hasta que T060 pase

**Checkpoint**: las cinco historias funcionan.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T063 Agregar `sync_estado` y `cambio_pendiente` a las tablas que se vacían **en la copia** en `lib/datos/repositorios/repositorio_respaldo_sqlite.dart`, con su prueba en `test/datos/respaldo_test.dart` (data-model.md §1.5)
- [ ] T064 Al restaurar un respaldo con la sincronización activa, preguntar si se reemplaza también el servidor o se desvincula, en `seccion_respaldo.dart`, con su prueba en `test/ui/respaldo_test.dart` (caso límite de la spec)
- [ ] T065 [P] Verificar que `test/pureza_test.dart` pasa: `lib/dominio/` no importa `dart:io`, `sqflite`, `flutter_secure_storage` ni Flutter, y `HttpClient` solo aparece en `lib/datos/sincronizacion/` (D11)
- [ ] T066 [P] Reemplazar `docs/politica-de-privacidad.md` por [politica-de-privacidad-propuesta.md](./politica-de-privacidad-propuesta.md) **antes** de la versión que trae la sincronización, como exige CLAUDE.md
- [ ] T067 [P] [SRV] Agregar `servidor/README.md` con cómo crear la cuenta, levantarlo con HTTPS y respaldar su archivo SQLite
- [ ] T068 [P] Dejar `flutter analyze` sin issues, `dart format` aplicado, y `dotnet build` del servidor sin advertencias
- [ ] T069 [MANUAL] Recorrer entero [quickstart.md](./quickstart.md) con el servidor en tu PC y un emulador: modo avión, primera subida, recibir un cambio creado por Swagger, desvincular y borrar
- [ ] T070 [P] Actualizar `CLAUDE.md` con el estado de esta feature una vez completa

---

## Dependencies & Execution Order

### Dependencias de fase

- **Setup (Fase 1)**: sin dependencias.
- **Foundational (Fase 2)**: depende del Setup. **Bloquea las cinco historias.**
- **US1 (Fase 3)**: depende de la Fase 2. Es el MVP: sin vínculo no viaja nada.
- **US2 (Fase 4)**: depende de US1 (necesita sesión).
- **US3 (Fase 5)**: depende de US2, que construye el envío.
- **US4 (Fase 6)**: depende de US1; en la práctica de US2, porque la ronda envía antes de pedir (D6). "Conservar la copia del servidor" de T044 se completa acá.
- **US5 (Fase 7)**: depende de US1.
- **Polish (Fase 8)**: depende de las historias que se quieran cerrar. T066 es obligatoria antes de usar la sincronización con datos reales.

### Dentro de cada historia

- Las pruebas se escriben **antes** que la implementación y tienen que fallar primero. En T014/T015 y T019/T020 es requisito de entrada del Principio III.
- Servidor y celular de una misma historia pueden avanzar en paralelo: el contrato y los ejemplos compartidos (T018) son el punto de encuentro.
- Las tareas `[MANUAL]` van al final.

### Oportunidades de paralelismo

- En la Fase 2, el bloque del celular (T007–T017) y el del servidor (T019–T025) son independientes.
- Dentro de cada historia, las pruebas marcadas `[P]` son independientes entre sí.
- Casi todo el Polish es paralelo.

---

## Implementation Strategy

### MVP primero (US1 + US2)

1. Fase 1 + Fase 2.
2. US1: vincular.
3. US2: primera subida.
4. **PARAR Y VALIDAR**: comparar las cifras de cada mes contra el servidor (T039). Si no coinciden al centavo, no se sigue.

### Entrega incremental

1. + US3 → el uso diario llega al servidor, con o sin señal.
2. + US4 → lo que cambia en otro lado llega al celular. Desde acá la spec 009 (SignalR) solo tiene que avisar "hay cambios".
3. + US5 → desvincular y borrar, que la política nueva promete.

---

## Notes

- Los pendientes los anotan **los triggers**, no los repositorios (D1). Si una tarea agrega código de cola en un repositorio existente, se salió del diseño.
- La cola guarda la clave, no el contenido (D2): el contenido se lee al enviar.
- El orden lo pone el servidor con su secuencia (D5), nunca la hora del celular.
- Los montos son enteros de centavos en el celular, en el JSON y en el servidor (Principio II).
- Commits en español, con prefijo y referencia a la tarea que atienden.
