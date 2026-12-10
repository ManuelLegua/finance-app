# Data Model: Sincronización con un servidor propio

Esta feature sube `Esquema.version` de **5 a 6**. No cambia ninguna columna
existente ni ningún monto: agrega identificadores, la cola de pendientes y
el estado de la sincronización. Decisiones en [research.md](./research.md).

## 1. Celular: qué agrega la migración v5 → v6

### 1.1 Columna `uuid` (D3)

En `obligacion`, `transaccion`, `tarjeta`, `deuda`, `aporte_ahorro` y
`cobro_ingreso`:

```sql
ALTER TABLE <tabla> ADD COLUMN uuid TEXT;
UPDATE <tabla> SET uuid = <expresión UUID v4> WHERE uuid IS NULL;
CREATE UNIQUE INDEX idx_<tabla>_uuid ON <tabla>(uuid);
```

La expresión UUID v4 en SQL, sin dependencias:

```sql
lower(hex(randomblob(4))) || '-' || lower(hex(randomblob(2))) || '-4' ||
substr(lower(hex(randomblob(2))), 2) || '-' ||
substr('89ab', 1 + (abs(random()) % 4), 1) ||
substr(lower(hex(randomblob(2))), 2) || '-' || lower(hex(randomblob(6)))
```

`ALTER TABLE ... ADD COLUMN` no admite `UNIQUE`; por eso el índice único va
después de rellenar. Ninguna otra columna cambia, así que la migración
cumple D10 de la spec 001 (nunca borra ni recrea tablas con datos).

Un trigger `AFTER INSERT ... WHEN NEW.uuid IS NULL` asigna el UUID a las
filas nuevas, así que **ningún repositorio necesita asignarlo**.

### 1.2 Tabla `cambio_pendiente` (D1, D2)

```sql
CREATE TABLE cambio_pendiente (
  orden      INTEGER PRIMARY KEY AUTOINCREMENT,
  entidad    TEXT NOT NULL,
  clave      TEXT NOT NULL,
  operacion  TEXT NOT NULL CHECK (operacion IN ('guardado','borrado')),
  UNIQUE (entidad, clave)
);
```

Los triggers insertan con `INSERT OR REPLACE`: un cambio nuevo sobre la
misma clave reemplaza al anterior y queda al final (nuevo `orden`).

### 1.3 Tabla `sync_estado` (una sola fila)

```sql
CREATE TABLE sync_estado (
  id                  INTEGER PRIMARY KEY CHECK (id = 1),
  activa              INTEGER NOT NULL DEFAULT 0 CHECK (activa IN (0,1)),
  aplicando           INTEGER NOT NULL DEFAULT 0 CHECK (aplicando IN (0,1)),
  direccion_servidor  TEXT,
  ultima_secuencia    INTEGER NOT NULL DEFAULT 0,
  ultima_sync_en      TEXT
);
INSERT INTO sync_estado (id) VALUES (1);
```

`activa = 0` por defecto (FR-001). El token **no** va acá: va al
almacenamiento seguro del sistema (D10).

### 1.4 Triggers

Para cada tabla sincronizable, tres triggers con la condición común:

```sql
WHEN (SELECT activa = 1 AND aplicando = 0 FROM sync_estado WHERE id = 1)
```

| Trigger | Escribe en la cola |
|---|---|
| `AFTER INSERT` | `(entidad, clave de NEW, 'guardado')` |
| `AFTER UPDATE` | `(entidad, clave de NEW, 'guardado')` |
| `AFTER DELETE` | `(entidad, clave de OLD, 'borrado')` |

En `configuracion`, el trigger de `UPDATE` se limita a las columnas que
viajan: `AFTER UPDATE OF regla, porcentaje_bp, dias_gracia_cierre`. Prender
o apagar la captura de notificaciones no genera pendiente (FR-007).

### 1.5 Respaldo (spec 005)

`sync_estado` y `cambio_pendiente` se agregan a la lista de tablas que se
vacían **en la copia** antes de entregar un respaldo (D4 de la spec 005):
un respaldo no debe llevar la dirección del servidor ni pendientes de otro
momento. Restaurar con la sincronización activa sigue el caso límite de la
spec: se pregunta, nunca se hace en silencio.

## 2. Qué se sincroniza y con qué clave

| Entidad (`entidad`) | Tabla | Clave global | Campos que viajan |
|---|---|---|---|
| `obligacion` | obligacion | `uuid` | mes_ordinal, nombre, categoria, monto_centavos, tipo |
| `transaccion` | transaccion | `uuid` | fecha, categoria, monto_centavos, descripcion |
| `tarjeta` | tarjeta | `uuid` | nombre, entidad, tipo |
| `deuda` | deuda | `uuid` | descripcion, **tarjeta_uuid**, cuota_centavos, num_cuotas, mes_inicio_ordinal, mes_saldada_ordinal |
| `aporte_ahorro` | aporte_ahorro | `uuid` | fecha, monto_centavos |
| `cobro_ingreso` | cobro_ingreso | `uuid` | fecha, monto_centavos |
| `meta_ahorro` | meta_ahorro | `mes_ordinal` | monto_centavos |
| `comercio_categoria` | comercio_categoria | `comercio_normalizado` | categoria, actualizado_en |
| `configuracion` | configuracion | `configuracion` | regla, porcentaje_bp, dias_gracia_cierre |

- **Nunca viajan** (FR-007): `consumo_pendiente`, `notificacion_diagnostico`,
  `configuracion.captura_notificaciones_activa`, ni la tabla `ingreso` de
  instalaciones viejas (ya migrada a `cobro_ingreso` por la spec 003).
- **`id` local no viaja**: cada dispositivo tiene los suyos. La deuda viaja
  con el `uuid` de su tarjeta y el celular lo traduce a `tarjeta_id` al
  aplicar.
- **`mes_ordinal` derivado no viaja** en transaccion, aporte y cobro: se
  recalcula desde `fecha` al aplicar, como en toda ruta de escritura.
- **Montos**: enteros de centavos en JSON (`"monto_centavos": 125050`). Un
  número con decimales se rechaza en los dos lados (FR-013).

## 3. Reglas puras nuevas (`lib/dominio/`)

Cada una se escribe con su prueba antes (Principio III):

| Función | Entrada → salida | Qué decide |
|---|---|---|
| `validarDireccionServidor(texto)` | `String` → `ResultadoDireccion` (`valida`, `noEsHttps`, `malFormada`) | FR-003, antes de abrir cualquier conexión |
| `decidirPrimeraVinculacion(celularTieneDatos, servidorTieneDatos)` | → `subirTodo`, `bajarTodo`, `preguntar`, `nadaQueHacer` | FR-012 |
| `planificarAplicacion(cambiosRemotos, clavesPendientes)` | → lista ordenada de cambios a aplicar | D6 (omite lo que tiene pendiente local) y el orden de dependencias: tarjetas antes que deudas |
| `siguienteEspera(intentosFallidos)` | `int` → `Duration` | D12: 5 s, 15 s, 60 s, tope 5 min |

## 4. Estados de la sincronización (UI)

`EstadoSincronizacion` (`ChangeNotifier`) expone a Ajustes (FR-016):

| Estado | Qué ve el usuario |
|---|---|
| `apagada` | Botón para activar. Nada más corre. |
| `vinculando` | Progreso de inicio de sesión. |
| `eligiendoCopia` | La pregunta de FR-012, con la opción de exportar un respaldo antes. |
| `alDia` | "Sincronizado", fecha de la última sincronización. |
| `conPendientes(n)` | "n cambios sin enviar". |
| `sinConexion` | "Sin conexión. Tus cambios están guardados en el celular." |
| `sesionVencida` | Pedir iniciar sesión de nuevo; los pendientes se conservan. |

## 5. Servidor

```text
cuenta       (id, correo, hash_contrasena, intentos_fallidos, bloqueada_hasta)
dispositivo  (id, cuenta_id, nombre, creado_en, ultima_sync_en, revocado_en)
registro     (cuenta_id, entidad, clave, datos_json, secuencia, recibido_en, borrado)
             PK (cuenta_id, entidad, clave); índice (cuenta_id, secuencia)
contador     (cuenta_id, ultima_secuencia)
```

- `registro.borrado = 1` es la lápida que avisa a los otros dispositivos
  (D4). `datos_json` queda vacío en una lápida.
- **Idempotencia** (FR-009): guardar un registro con el mismo contenido que
  ya tiene, o borrar uno ya borrado, no cambia nada ni consume secuencia.
- Borrar todos los datos (FR-015) elimina las filas de `registro` y reinicia
  `contador`; la cuenta y sus dispositivos siguen existiendo.

## 6. Qué NO cambia

- Ninguna columna, `CHECK` ni índice existente.
- Ninguna función de `lib/dominio/calculos/` (FR-014).
- Ningún repositorio existente: los triggers anotan los pendientes (D1).
- El comportamiento con la sincronización apagada, que es el de hoy.
