# Política de privacidad de Finanzas

**Última actualización**: [fecha en que se publique la versión con la spec 008]

> **Propuesta para la spec 008.** Reemplaza a `docs/politica-de-privacidad.md`
> recién cuando la versión con sincronización esté lista, no antes: la política
> describe lo que la app hace hoy (regla de CLAUDE.md).

Finanzas es una aplicación de finanzas personales para uso propio,
desarrollada por Manuel Legua. Esta política explica qué hace la app con tu
información.

## En una línea

**Tus datos viven en tu teléfono y, solo si vos lo activás, también en tu
propio servidor.** No hay servidores de terceros, ni publicidad, ni
analítica.

## Qué información maneja la app

Tu ingreso mensual y sus cobros, tus obligaciones, tus gastos, tus deudas en
cuotas, tus tarjetas, tus aportes de ahorro y tus preferencias.

**Dónde se guarda**: en una base de datos dentro del almacenamiento privado
de la app, en tu teléfono. Si activás la sincronización, además se guarda una
copia en el servidor que vos configuraste.

## La sincronización con tu servidor

Está **apagada por defecto**. Mientras no la actives, la app funciona sin
conexión y nada sale del teléfono.

Si la activás:

- **Adónde van tus datos**: solo a la dirección del servidor que vos
  escribiste en Ajustes. La app no trae ningún servidor por defecto.
- **Cómo viajan**: siempre cifrados (HTTPS). La app rechaza servidores sin
  HTTPS.
- **Cuenta**: iniciás sesión con una cuenta única, la tuya, para que tu
  servidor sepa que el celular y la web son tuyos.
- **Qué se sincroniza**: obligaciones, gastos, tarjetas, deudas, ahorro y
  metas, cobros de ingreso, categorías aprendidas y la configuración de
  ahorro.
- **Qué no sale nunca**, aun con la sincronización activa: el texto de las
  notificaciones bancarias, los consumos que todavía no confirmaste y el
  registro de diagnóstico de la captura.

## Acceso a las notificaciones

Sigue siendo **opcional** y funciona igual que antes: el texto de cada
notificación se procesa **enteramente dentro de tu teléfono** y nunca se
envía a ningún servidor, tampoco al tuyo. Solo cuando confirmás un consumo,
ese gasto (monto, comercio, fecha y categoría) se trata como cualquier otro
gasto y se sincroniza si la sincronización está activa.

## El respaldo

Sin cambios: lo pedís desde Ajustes, la app genera un archivo y te lo
entrega. Adónde va después lo decidís vos.

## Permisos que la app declara, y para qué

| Permiso | Para qué |
|---|---|
| Acceso a notificaciones | Detectar consumos, si lo activás. Opcional. |
| Mostrar notificaciones | El aviso permanente de que la captura está corriendo. |
| Internet | Sincronizar con tu servidor, si la activás. |
| Ejecutar en segundo plano y al encender | Que la captura siga funcionando con la app cerrada, si la activaste. |

## Cuánto se conservan tus datos y cómo los borrás

- **En el teléfono**: mientras la app esté instalada. Desinstalarla los
  borra del teléfono.
- **En tu servidor**: hasta que los borres. Desde Ajustes podés
  **desvincular** el celular (deja de sincronizar y conserva todo lo local)
  y, aparte, **borrar todos tus datos del servidor**.
- Desinstalar la app **no** borra la copia del servidor: para eso está la
  opción de borrar.

## Lo que la app no hace

- No tiene publicidad, analítica ni telemetría.
- No vende, comparte ni transfiere tus datos a terceros.
- No envía datos a ningún servidor que no sea el que vos configuraste.

## Cambios en esta política

Si alguna versión futura cambia lo que la app hace con tus datos, esta
política se actualiza **antes** de esa versión.

## Contacto

**<manublieydark@gmail.com>**
