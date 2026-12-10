# Enmienda a la constitución — v4.0.0

**Estado**: **aprobada por el usuario el 2026-12-10** y aplicada a `.specify/memory/constitution.md` (v4.0.0). Este archivo queda como registro de la propuesta y su justificación.

**Versión**: 3.0.0 → 4.0.0 (MAJOR: redefine el alcance de los Principios I y V).

> Nota de numeración: la spec 006 también anticipaba una enmienda v4.0.0 al Principio II. Como esta se aprobó primero, la de la spec 006 pasa a ser **v5.0.0**.

## Por qué

La spec 008 sube los datos financieros a un servidor y requiere una cuenta. Hoy eso choca con tres frases:

| Dónde | Dice hoy | Choca con |
|---|---|---|
| Principio I | "nunca se transmite a ningún servidor, propio o de terceros" | subir los datos al servidor |
| Principio I | "La app no requiere cuenta de usuario" | iniciar sesión para vincular |
| Principio I | "Ninguna dependencia puede introducir … sincronización remota" | la sincronización misma |
| Principio V | "un solo usuario en un solo dispositivo … No se construye … sincronización" | celular + web |

## Texto propuesto

### I. Datos locales y privados (enmendado en v2.0.0, v3.0.0 y v4.0.0)

*(El primer párrafo y las dos excepciones existentes no cambian.)*

**Tercera excepción explícita y acotada — sincronización con un servidor
propio del usuario (v4.0.0)**: el usuario MAY vincular la app con un
servidor que él mismo despliega y controla, para usar sus datos desde otros
dispositivos suyos (por ejemplo, la versión web). Condiciones:

- **Apagada por defecto.** Sin una activación explícita del usuario, la app
  no abre ninguna conexión por esta función y se comporta igual que antes de
  esta enmienda.
- **Solo el servidor del usuario.** Los datos van únicamente a la dirección
  que el usuario configura. La app no trae ningún servidor por defecto ni
  envía datos a terceros.
- **Siempre cifrado en tránsito** (HTTPS). Un servidor sin HTTPS se rechaza.
- **Una sola cuenta**, del propio usuario, solo para identificar sus
  dispositivos. No hay registro abierto ni otros usuarios.
- **El usuario puede desvincular y borrar** todos sus datos del servidor
  desde la app, en cualquier momento.
- **Lo que nunca sale**, aun con la sincronización activa: el texto de las
  notificaciones bancarias, los consumos pendientes sin confirmar y el
  diagnóstico de la captura (spec 002).
- Sigue prohibido: telemetría, analítica, y cualquier envío de datos a un
  servidor que no sea el del usuario.

**Razón (se agrega)**: la app deja de publicarse en Play Store y pasa a ser
de uso personal. El riesgo que el principio evita es que los datos de una
persona terminen en un servidor ajeno; un servidor que el mismo usuario
despliega, con su propia cuenta y que puede vaciar cuando quiera, no cambia
quién es dueño de los datos.

### V. Alcance individual, sin especulación (enmendado en v4.0.0)

La app sirve a **un solo usuario**, que puede usarla **desde varios
dispositivos propios** (su celular y la versión web) cuando activa la
sincronización (Principio I, tercera excepción). No se construye
multiusuario, multimoneda, roles ni compartición con otras personas
mientras no exista un requisito especificado que lo pida. Se aplica YAGNI:
el código que no respalda un requisito vigente no se escribe.

### Restricciones técnicas (se agrega)

- **Servidor**: API ASP.NET Core (.NET 8) desplegada por el usuario. Los
  montos se guardan como enteros de centavos también en el servidor
  (Principio II aplica de punta a punta).

## Sync Impact Report (copiado al encabezado de la constitución)

```
Versión: 3.0.0 → 4.0.0 (MAJOR)
Principios modificados:
- I. Datos locales y privados: se agrega la tercera excepción (sincronización
  con servidor propio, apagada por defecto).
- V. Alcance individual: de "un solo dispositivo" a "un solo usuario, varios
  dispositivos propios".
Principios sin cambios: II, III, IV.
Secciones modificadas: Restricciones Técnicas (servidor).
Motivo: spec 008. La app deja de publicarse en Play Store.
```
