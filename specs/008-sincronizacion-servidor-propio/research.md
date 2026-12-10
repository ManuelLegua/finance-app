# Research: Sincronización con un servidor propio

Doce decisiones técnicas, en el mismo formato que `005-respaldo-exportacion-datos/research.md`.

---

## D1 — La cola de pendientes la llenan triggers de SQLite, no los repositorios

**Decisión**: cada tabla sincronizable lleva tres triggers (`AFTER INSERT`,
`AFTER UPDATE`, `AFTER DELETE`) que escriben una fila en `cambio_pendiente`
con la entidad, la clave de sincronización y la operación. Los triggers solo
actúan si la sincronización está activa y si el cambio no lo está aplicando
la propia sincronización (`sync_estado.activa = 1 AND sync_estado.aplicando = 0`).

**Por qué**: hay nueve repositorios que escriben en tablas sincronizables, y
cualquiera de ellos que se olvidara de anotar el pendiente perdería ese
cambio en silencio (SC-003). Con triggers, **ningún repositorio existente
cambia** y no hay forma de escribir una fila sin que quede anotada: la
garantía vive en el esquema, igual que los `CHECK` de montos. Que el
pendiente se escriba en la misma sentencia que el dato hace que la cola y
la tabla nunca puedan quedar desalineadas (ni con la app cerrada a mitad de
camino).

La bandera `aplicando` evita el eco: cuando el celular aplica un cambio que
bajó del servidor, ese cambio no vuelve a la cola.

**Alternativas consideradas**:

- **Anotar el pendiente en cada repositorio**: nueve lugares que mantener y
  probar, y el próximo repositorio que se agregue tiene que acordarse.
  Rechazada.
- **Comparar la base completa contra una foto anterior al sincronizar**:
  costoso y no distingue borrados de "nunca existió". Rechazada.

---

## D2 — La cola guarda la clave, no el contenido

**Decisión**: `cambio_pendiente` guarda `(entidad, clave, operacion)` y un
orden. Al enviar, el contenido se lee de la fila actual. Una fila tiene a
lo sumo un pendiente: un cambio nuevo sobre la misma clave borra el
pendiente anterior y entra al final de la cola.

**Por qué**: con última escritura gana (FR-010), lo único que importa del
servidor es el estado final de cada registro; mandar las cinco versiones
intermedias de un gasto editado cinco veces sin señal no aporta nada.
Guardar solo la clave también evita duplicar montos fuera de su tabla.
FR-009 (orden) se cumple sobre el último cambio de cada registro.

**Consecuencia**: si una deuda se envía antes que su tarjeta (porque la
tarjeta se editó después), el servidor no debe rechazarla. Por eso el
servidor **no exige integridad referencial** entre registros (D8).

---

## D3 — Identificador global: UUID para filas con `id`, clave natural para las demás

**Decisión**: las tablas con `id INTEGER AUTOINCREMENT` (obligacion,
transaccion, tarjeta, deuda, aporte_ahorro, cobro_ingreso) reciben una
columna `uuid TEXT` con índice único. La genera **SQLite** (`randomblob`)
con formato UUID v4, tanto en la migración para las filas existentes como
en un trigger para las nuevas. Las tablas que ya tienen clave natural usan
esa clave como identificador global: `meta_ahorro` → `mes_ordinal`,
`comercio_categoria` → `comercio_normalizado`, `configuracion` → la
constante `configuracion`.

**Por qué**: el `id` local no sirve entre dispositivos (dos teléfonos
generarían el mismo `id` 7 para cosas distintas). Para las tablas con clave
natural, un UUID sería peor que nada: si el celular y la web fijan la meta
de diciembre por separado, tendrían dos UUID para la misma meta y el
servidor guardaría dos metas de diciembre. Con la clave natural son el
mismo registro y gana el último, que es lo correcto.

Generarlo en SQL evita una dependencia nueva (`uuid`) y hace que ningún
repositorio tenga que asignarlo.

**Cambio en la spec**: FR-004 se aclara para decir esto (ver plan.md,
"Ajustes a la spec").

---

## D4 — En el celular el borrado es físico; el borrado lógico vive en el servidor

**Decisión**: borrar un gasto en el celular lo sigue borrando de la tabla,
como hoy. El trigger de borrado deja en la cola la clave y la operación
`borrado`. El servidor sí guarda el registro como borrado (lápida), para
poder avisarle a los otros dispositivos.

**Por qué**: si el celular guardara borrados lógicos, **todas** las
consultas existentes (resúmenes, desgloses, cuotas, meses registrados)
tendrían que agregar `WHERE borrado_en IS NULL`, y una sola que se olvide
mostraría un gasto borrado en el total del mes. Las 335 pruebas actuales
siguen valiendo tal cual con el borrado físico.

**Cambio en la spec**: FR-005 se aclara (ver plan.md).

---

## D5 — El orden lo pone el servidor con un número de secuencia

**Decisión**: el servidor asigna a cada cambio que acepta un número de
secuencia creciente por cuenta (`secuencia`, 64 bits) y guarda además la
hora UTC del servidor (`recibido_en`). El celular pide "todo lo que cambió
después de la secuencia N" y guarda la última que vio.

**Por qué**: FR-010 pide que gane lo que el servidor recibió último. Un
número que el servidor incrementa en una transacción no tiene empates ni
depende de relojes, ni siquiera del reloj del servidor si lo cambian. Pedir
"desde la hora X" sí tiene empates y pierde cambios recibidos en el mismo
milisegundo.

**Compatibilidad con la spec 009**: SignalR solo tendrá que avisar "hay
cambios hasta la secuencia N"; el celular baja con el mismo mecanismo.

---

## D6 — Primero se envía, después se pide

**Decisión**: cada ronda de sincronización hace, en orden: (1) enviar la
cola, (2) pedir los cambios del servidor. Al aplicar lo que baja, se
**omite** cualquier registro que todavía tenga un pendiente local (porque
el envío falló a mitad de camino): ese pendiente se enviará y ganará.

**Por qué**: así un cambio local nunca queda pisado por una versión más
vieja del servidor. Es la forma más simple de cumplir "gana lo último que
recibió el servidor" sin guardar fechas de modificación en el celular.

---

## D7 — El mes cerrado se respeta donde se edita, no al recibir

**Decisión**: la regla de cierre (`cierre_mes.dart`) se sigue aplicando en
la pantalla donde el usuario edita: hoy en el celular, y en la spec 010
también en la web. Un cambio que baja del servidor **se aplica tal cual**,
aunque sea de un mes cerrado.

**Por qué**: la spec decía que el celular rechazara esos cambios. Rechazar
deja al celular con cifras distintas de las del servidor para siempre
(rompe SC-001), y "reafirmar" la versión local puede revertir un cambio
legítimo: un gasto cargado dentro de la gracia sin señal y enviado días
después, ya con el mes cerrado. El cambio ya pasó la regla en el
dispositivo donde se hizo; volver a evaluarla con otra fecha de "hoy" da
otra respuesta.

**Cambio en la spec**: el caso límite "Mes cerrado" se reescribe (ver
plan.md). La web (010) tendrá que aplicar la misma regla al editar.

---

## D8 — El servidor guarda registros genéricos, validados por entidad

**Decisión**: una sola tabla `registro (cuenta_id, entidad, clave, datos
JSON, secuencia, recibido_en, borrado)` en el servidor, con un validador por
entidad (FluentValidation) que exige los campos de cada una y que todo
monto sea un entero positivo de centavos (FR-013). Sin claves foráneas
entre registros.

**Por qué**: la spec 008 no recalcula reglas en el servidor (FR-014), así
que no necesita consultar por mes ni sumar: solo guardar, ordenar y
devolver. Una tabla por entidad duplicaría en C# las nueve tablas del
celular, y cada migración futura del celular exigiría una del servidor.
Cuando la web (010) necesite consultar por mes, se decide ahí si se
agregan tablas tipadas o vistas.

**Alternativas consideradas**: tablas tipadas por entidad (rechazada por lo
anterior); MongoDB, que encaja con documentos genéricos (rechazada en D9).

---

## D9 — Servidor: ASP.NET Core 8 con SQLite en un archivo

**Decisión**: API ASP.NET Core (.NET 8) con EF Core y el proveedor de
SQLite. La base del servidor es un archivo.

**Por qué**: es un servidor de una sola persona. SQLite no agrega un
segundo servicio que instalar, mantener y proteger; respaldar el servidor es
copiar un archivo, igual que en el celular (spec 005). EF Core permite
pasar a PostgreSQL cambiando el proveedor si algún día hace falta.

**Alternativas consideradas**:

- **MongoDB**: encaja con D8, pero es un servicio más que desplegar, y la
  opción cómoda (Atlas) pone los datos en un servidor de terceros, que el
  Principio I enmendado no permite.
- **PostgreSQL**: más de lo que pide un solo usuario.

---

## D10 — Cuenta única, contraseña con hash y token por dispositivo

**Decisión**:

- La cuenta se crea con un comando del servidor (`crear-cuenta`) que pide
  correo y contraseña por consola y se niega si ya existe una cuenta
  (FR-019). No existe endpoint de registro.
- La contraseña se guarda con `PasswordHasher<T>` de
  `Microsoft.Extensions.Identity.Core` (PBKDF2 con sal), sin el resto de
  ASP.NET Identity (FR-018).
- Iniciar sesión crea un **dispositivo** y devuelve un JWT de 30 días con
  su id. Cada petición verifica la firma **y** que el dispositivo no esté
  revocado. Desvincular revoca el dispositivo (FR-015, FR-017).
- Tras 5 intentos fallidos seguidos, la cuenta no acepta intentos por 15
  minutos (FR-020). La regla es una función pura del dominio del servidor,
  probada con caso normal, límite y adverso.
- En el celular, el token va al almacenamiento seguro del sistema
  (Android Keystore) con `flutter_secure_storage`. La contraseña nunca se
  guarda.

**Por qué**: es lo mínimo que cumple FR-017 a FR-020. Un JWT sin lista de
revocación no se puede desvincular; por eso el dispositivo se consulta en
cada petición (con una sola cuenta, es una consulta trivial).

**Alternativas consideradas**: ASP.NET Identity completo (trae usuarios,
roles y registro que el Principio V descarta); tokens de refresco (más
piezas para el mismo resultado con un solo usuario; si el token vence, se
vuelve a iniciar sesión y los pendientes esperan).

---

## D11 — Sin dependencias nuevas de red en el celular, una sola nueva en total

**Decisión**: el cliente HTTP usa `HttpClient` de `dart:io`, confinado en
`lib/datos/`. La única dependencia nueva es `flutter_secure_storage`.

**Por qué**: el cliente hace cinco llamadas JSON; `dart:io` alcanza y no
abre red por sí solo. El almacenamiento seguro sí exige código nativo
(Keystore), que no vale la pena escribir a mano. No se agrega
`connectivity_plus` (D12) ni `uuid` (D3).

**Verificación**: igual que en la spec 005, una tarea de implementación
comprueba que con la sincronización apagada no se crea ningún `HttpClient`.

---

## D12 — Cuándo se sincroniza

**Decisión**: con la sincronización activa y la app en primer plano, una
ronda (D6) corre al abrir la app, al volver a primer plano, al tocar
"Sincronizar ahora", y cada 5 segundos **solo si hay pendientes**. Si una
ronda falla por red, se reintenta con espera creciente (5 s, 15 s, 60 s,
tope 5 min). Con la app cerrada no se sincroniza.

**Por qué**: revisar si la cola tiene filas cada 5 segundos es una consulta
local sin costo, y cumple SC-005 (menos de 10 s con conexión) sin tocar los
`ChangeNotifier` existentes. Sincronizar en segundo plano (WorkManager)
exigiría código nativo y permisos para algo que la spec no pide; los
pendientes esperan seguros en la cola hasta la próxima apertura (SC-003).
Con la sincronización apagada no corre ningún temporizador (FR-001).
