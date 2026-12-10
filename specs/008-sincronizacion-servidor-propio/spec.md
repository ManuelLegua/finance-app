# Feature Specification: Sincronización con un servidor propio

**Feature Branch**: `008-sincronizacion-servidor-propio`

**Created**: 2026-12-10

**Status**: Draft, con plan y tareas (sin `[NEEDS CLARIFICATION]`; FR-018 resuelto el 2026-12-10: correo y contraseña; FR-004, FR-005 y el caso límite de mes cerrado ajustados por el [plan](./plan.md) el 2026-12-10)

**Input**: User description: "La app ya no se va a publicar en Play Store: es de uso personal. Quiero una versión web (API .NET + Angular) que se comunique con la versión móvil, y ver en vivo con SignalR los cambios que hago desde el celular en la web y viceversa. Para eso hay que cambiar las políticas de privacidad."

**Esta es la primera de tres especificaciones.** Divide el pedido en partes que se pueden probar por separado:

| Spec | Qué entrega | Depende de |
|---|---|---|
| **008 — esta** | Servidor propio, cuenta única, y que los datos del celular se suban y se bajen sin perder nada, incluso sin conexión | — |
| 009 — tiempo real | Que un cambio hecho en un dispositivo aparezca en el otro en segundos, sin refrescar (SignalR) | 008 |
| 010 — versión web | Ver y editar en el navegador lo mismo que en el celular (Angular) | 008, y 009 para lo "en vivo" |

Se separa así porque la sincronización es la parte difícil y la que puede perder datos; el tiempo real y la web son capas encima. Sin 008 funcionando, 009 y 010 no tienen qué mostrar.

**Depende de**: todas las especificaciones implementadas (001, 002, 003, 005) — esta funcionalidad no cambia ninguna regla financiera, solo agrega una segunda copia de los datos fuera del teléfono.

**Requiere**: la **enmienda v4.0.0 a la constitución** (Principios I y V), **aprobada el 2026-12-10** y aplicada; el registro con su justificación está en [enmienda-constitucion-propuesta.md](./enmienda-constitucion-propuesta.md). Falta reescribir [docs/politica-de-privacidad.md](../../docs/politica-de-privacidad.md) con [la política nueva](./politica-de-privacidad-propuesta.md), siguiendo la regla de CLAUDE.md: toda salida de datos nueva se documenta **antes** de la versión que la introduce.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Vincular el celular con mi servidor (Priority: P1)

El usuario, desde Ajustes, activa la sincronización: indica la dirección de su
servidor e inicia sesión con su cuenta única. A partir de ese momento el
celular queda vinculado. Si nunca la activa, la app se comporta exactamente
igual que hoy: sin red y sin cuenta.

**Why this priority**: sin vínculo no hay sincronización posible, y es el
punto donde se cumple la promesa de que nada sale del teléfono sin que el
usuario lo pida.

**Independent Test**: con la sincronización apagada, la app no abre ninguna
conexión (se verifica igual que hoy, en modo avión). Al activarla e iniciar
sesión, el celular aparece como vinculado en Ajustes.

**Acceptance Scenarios**:

1. **Given** una instalación con la sincronización apagada, **When** el
   usuario usa la app, **Then** ningún dato sale del teléfono, como hoy.
2. **Given** la dirección del servidor y la cuenta correctas, **When** el
   usuario inicia sesión, **Then** el celular queda vinculado y Ajustes lo
   muestra con la fecha de la última sincronización.
3. **Given** una contraseña incorrecta o un servidor que no responde,
   **When** el usuario intenta vincular, **Then** la app lo dice con claridad
   y sigue funcionando sin conexión, sin perder nada.
4. **Given** un servidor que no usa HTTPS, **When** el usuario intenta
   vincular, **Then** la app lo rechaza.

---

### User Story 2 - Primera subida de lo que ya tengo (Priority: P1)

Al vincular por primera vez, todo lo que el usuario ya tenía cargado en el
celular se sube al servidor, sin duplicar nada y sin cambiar ningún monto.

**Why this priority**: el usuario ya tiene meses de datos en el teléfono;
si la primera subida pierde o duplica algo, la web mostraría cifras
distintas y la funcionalidad no sirve.

**Independent Test**: con datos de varios meses cargados, se vincula y se
compara el disponible, el comprometido y el ahorro de cada mes calculado con
los datos del servidor contra lo que muestra el celular: deben ser idénticos
al centavo.

**Acceptance Scenarios**:

1. **Given** datos de varios meses en el celular, **When** se vincula por
   primera vez, **Then** el servidor queda con exactamente los mismos
   registros, y cada mes da las mismas cifras al centavo.
2. **Given** que la primera subida se corta a la mitad (sin señal, app
   cerrada), **When** vuelve la conexión, **Then** continúa donde quedó, sin
   duplicar lo que ya había subido.
3. **Given** que el servidor ya tiene datos de otro dispositivo, **When**
   se vincula un celular que también tiene datos, **Then** la app no mezcla
   en silencio: pregunta qué copia conservar (ver FR-012).

---

### User Story 3 - Cambios del día a día, con o sin señal (Priority: P1)

El usuario registra gastos, cobros, deudas o aportes como siempre. Si hay
conexión, el cambio llega al servidor. Si no la hay, queda guardado en el
celular y se envía solo cuando vuelve la conexión. Registrar un gasto nunca
espera a la red.

**Why this priority**: es el uso diario. Si registrar un gasto dependiera de
la señal, la app sería peor que hoy (SC-002 de la spec 001: menos de quince
segundos).

**Independent Test**: en modo avión, registrar tres gastos y editar una
deuda; al quitar el modo avión, los cuatro cambios llegan al servidor en el
orden en que se hicieron.

**Acceptance Scenarios**:

1. **Given** conexión, **When** el usuario registra un gasto, **Then** el
   gasto se guarda en el celular al instante y llega al servidor después,
   sin que el usuario espere.
2. **Given** modo avión, **When** el usuario registra gastos, **Then** se
   guardan normalmente y quedan marcados como pendientes de enviar.
3. **Given** cambios pendientes, **When** vuelve la conexión, **Then** se
   envían solos, en orden, y la marca de pendiente desaparece.
4. **Given** un gasto eliminado en el celular, **When** se sincroniza,
   **Then** también desaparece del servidor y de cualquier otro dispositivo.

---

### User Story 4 - Recibir lo que cambié en otro lado (Priority: P2)

Lo que el usuario cambie desde la web (spec 010) o desde otro dispositivo
vinculado aparece en el celular la próxima vez que sincroniza: al abrir la
app, al volver a primer plano, o al pedirlo a mano.

**Why this priority**: completa la ida y vuelta. Va después de US3 porque
hasta que exista la web (spec 010) el único que escribe es el celular.

**Independent Test**: se crea un gasto directamente en el servidor (por la
API); al abrir la app, el gasto aparece y las cifras del mes se recalculan.

**Acceptance Scenarios**:

1. **Given** un gasto creado en el servidor, **When** el usuario abre la
   app, **Then** el gasto aparece y el resumen del mes lo incluye.
2. **Given** el mismo gasto editado en el celular sin señal y en la web,
   **When** se sincroniza, **Then** queda la versión editada más tarde
   según la hora del servidor (FR-010), y el usuario lo ve marcado.

---

### User Story 5 - Desvincular y borrar mis datos del servidor (Priority: P2)

El usuario puede desvincular el celular, y por separado puede borrar todos
sus datos del servidor. Ninguna de las dos acciones toca los datos del
celular.

**Why this priority**: la política de privacidad promete que el usuario
puede borrar todo; con un servidor de por medio, eso deja de ser
"desinstalá la app" y tiene que existir como acción.

**Independent Test**: borrar los datos del servidor desde Ajustes y
comprobar por la API que no queda ningún registro de esa cuenta, mientras el
celular conserva todo.

**Acceptance Scenarios**:

1. **Given** un celular vinculado, **When** el usuario desvincula, **Then**
   la app deja de conectarse y conserva todos los datos locales.
2. **Given** datos en el servidor, **When** el usuario pide borrarlos y
   confirma aparte, **Then** el servidor queda sin ningún dato de esa
   cuenta, y la app lo confirma.

---

### Edge Cases

- **Mes cerrado** (D13): la regla de cierre se aplica donde se edita
  (hoy en el celular; en la spec 010, también en la web). Un cambio que
  llega del servidor se aplica tal cual, aunque sea de un mes cerrado,
  porque ya pasó la regla en el dispositivo donde se hizo. Rechazarlo
  dejaría cifras distintas en cada lado (D7 de research.md).
- **Reloj del celular desfasado**: el orden de los cambios lo decide la hora
  del servidor al recibirlos, nunca la hora del teléfono.
- **Captura de notificaciones en segundo plano** (spec 002): los consumos
  pendientes de confirmar no salen del teléfono; solo sube el gasto ya
  confirmado, como cualquier otro gasto.
- **Restaurar un respaldo** (spec 005) con la sincronización activa: la
  restauración reemplaza todo en el celular; la app debe preguntar si
  también reemplaza lo del servidor o si desvincula, nunca hacerlo en
  silencio.
- **Mismo registro borrado en un lado y editado en el otro**: gana el
  borrado si llegó después según la hora del servidor; si no, gana la
  edición.
- **Montos**: viajan y se guardan como enteros de centavos; un servidor que
  devuelva un monto con decimales se rechaza.
- **Token vencido** con cambios pendientes: los pendientes se conservan y
  se envían después de volver a iniciar sesión.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: La sincronización MUST estar apagada por defecto. Mientras
  esté apagada, la app MUST NOT abrir ninguna conexión por esta
  funcionalidad.
- **FR-002**: El sistema MUST permitir activar la sincronización desde
  Ajustes indicando la dirección del servidor e iniciando sesión con una
  cuenta única.
- **FR-003**: El sistema MUST rechazar servidores que no usen HTTPS.
- **FR-004**: Cada registro sincronizable MUST tener un identificador global
  que sea el mismo en todos los dispositivos. Las tablas con `id` local
  autoincremental MUST recibir un UUID generado en el dispositivo que crea la
  fila, además del `id` local; los registros existentes MUST recibir uno en
  la migración de esquema, sin cambiar ningún otro dato. Las tablas que ya
  tienen una clave natural (la meta de ahorro por mes, la asociación
  comercio-categoría y la configuración) MUST usar esa clave como
  identificador global.
- **FR-005**: El sistema MUST poder propagar ediciones y borrados. En el
  celular, cada alta, edición o borrado MUST quedar anotado en la cola de
  pendientes; el borrado local sigue siendo físico. En el servidor, cada
  registro MUST guardar el orden en que se recibió y si fue borrado
  (borrado lógico), para avisar a los otros dispositivos.
- **FR-006**: Se sincronizan: obligaciones, gastos (transacciones), tarjetas,
  deudas, aportes de ahorro, metas de ahorro, cobros de ingreso,
  asociaciones comercio-categoría y la configuración de la regla de ahorro y
  los días de gracia.
- **FR-007**: NO se sincronizan: los consumos pendientes de la captura, el
  diagnóstico de notificaciones (contiene texto crudo de notificaciones
  bancarias), el estado de la propina ni el interruptor de captura de
  notificaciones, que es propio de cada teléfono.
- **FR-008**: Todo cambio MUST guardarse primero en el celular y quedar en
  una cola de pendientes; registrar un dato MUST NOT esperar a la red.
- **FR-009**: Los pendientes MUST enviarse en el orden en que se hicieron, y
  reenviar un cambio ya recibido MUST NOT duplicarlo (envío idempotente por
  UUID).
- **FR-010**: Ante dos versiones del mismo registro, MUST ganar la que el
  servidor recibió más tarde (última escritura gana, por registro). El
  sistema MUST NOT combinar campos de dos versiones.
- **FR-011**: El celular MUST pedir los cambios del servidor al abrir la
  app, al volver a primer plano y cuando el usuario lo pida a mano.
- **FR-012**: Si al vincular el celular y el servidor ya tienen datos
  distintos, el sistema MUST preguntar qué copia conservar (la del celular o
  la del servidor) y MUST NOT mezclarlas en silencio.
- **FR-013**: El servidor MUST guardar los montos como enteros de centavos y
  MUST rechazar montos con decimales o no positivos.
- **FR-014**: Las reglas financieras (disponible, comprometido, cuotas
  vigentes, cierre de mes, ahorro sugerido) MUST seguir calculándose con las
  funciones puras de `lib/dominio/`. El servidor guarda datos, no recalcula
  reglas en esta spec.
- **FR-015**: El sistema MUST permitir desvincular el celular sin borrar
  nada local, y MUST permitir borrar todos los datos de la cuenta en el
  servidor con una confirmación aparte.
- **FR-016**: Ajustes MUST mostrar si la sincronización está activa, la
  fecha de la última sincronización exitosa y cuántos cambios hay
  pendientes.
- **FR-017**: El servidor MUST exigir un token válido en cada petición y
  MUST NOT exponer datos sin sesión iniciada.
- **FR-018**: El inicio de sesión MUST ser con correo y contraseña propios
  del servidor. La contraseña MUST guardarse solo como hash con sal (nunca
  en texto plano) y MUST NOT guardarse en el celular: el celular guarda solo
  el token de sesión, en el almacenamiento seguro del sistema.
- **FR-019**: La cuenta única MUST crearse al configurar el servidor por
  primera vez. El servidor MUST NOT ofrecer registro abierto para nuevas
  cuentas.
- **FR-020**: Después de varios intentos fallidos seguidos, el servidor MUST
  frenar nuevos intentos por un tiempo, para que nadie pueda adivinar la
  contraseña probando muchas.

### Key Entities

- **Cuenta**: la identidad única del usuario en su servidor (correo y
  contraseña). Una sola cuenta; no hay roles ni usuarios adicionales.
- **Dispositivo vinculado**: un celular o navegador con sesión iniciada en la
  cuenta. Sabe cuándo sincronizó por última vez.
- **Cambio pendiente**: un alta, edición o borrado hecho en el celular que
  todavía no llegó al servidor. Guarda el identificador global del
  registro, el tipo de cambio y el orden.
- **Registro sincronizable**: cualquiera de las entidades de FR-006, ahora
  con un identificador global (FR-004). En el servidor guarda además el
  orden de llegada y la marca de borrado (FR-005).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Después de la primera subida, las cifras de cada mes
  calculadas con los datos del servidor coinciden al centavo con las del
  celular en el 100% de los meses.
- **SC-002**: Registrar un gasto sigue tomando menos de quince segundos, con
  o sin conexión (mismo estándar que la spec 001).
- **SC-003**: Ningún cambio hecho sin conexión se pierde: el 100% de los
  pendientes llega al servidor cuando vuelve la red.
- **SC-004**: Con la sincronización apagada, la app no abre ninguna conexión
  por esta funcionalidad (verificable en modo avión y con un inspector de
  red).
- **SC-005**: Un cambio hecho en el celular con conexión está en el servidor
  en menos de 10 segundos.

## Assumptions

- **Uso personal**: la app no se publica en Play Store. El servidor es del
  propio usuario (desplegado por él) y guarda solo sus datos.
- **Un solo usuario, varios dispositivos**: el celular y la web son del
  mismo usuario. No hay compartir datos con otra persona (Principio V).
- **Sin tiempo real en esta spec**: aquí la sincronización ocurre al abrir,
  al volver a primer plano o a mano. Los avisos en vivo con SignalR son la
  spec 009.
- **Sin cifrado de extremo a extremo**: los datos viajan cifrados (HTTPS) y
  se guardan en el servidor del usuario sin una capa de cifrado propia.
  Ningún escenario actual lo pide; si el servidor estuviera en un servicio
  de terceros, convendría revisarlo.
- **Última escritura gana**: con un solo usuario, los conflictos reales son
  raros (editar lo mismo en dos lados a la vez); una regla simple y
  predecible vale más que combinar campos (Principio V, YAGNI).
- **La web no recalcula en esta spec**: cómo la web (spec 010) calcula
  disponible y cuotas —repetir las reglas en C# con los mismos casos de
  prueba, o pedírselas a otra pieza— se decide en esa spec. Es el mismo
  riesgo de diferencias de centavos que D14 evitó con los bancos.
- **La propina por Google Play** (spec 004) queda fuera: sin Play Store no
  aplica, y su estado nunca se sincroniza.
