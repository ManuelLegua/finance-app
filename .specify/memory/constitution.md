<!--
Sync Impact Report — enmienda 2026-12-10

Versión: 3.0.0 → 4.0.0 (MAJOR: redefine el alcance de dos principios existentes)

Principios modificados:
- I. Datos locales y privados (enmendado en v2.0.0 y v3.0.0) →
  I. Datos locales y privados (enmendado en v2.0.0, v3.0.0 y v4.0.0)
  Se agrega una tercera excepción explícita y acotada: sincronización con un
  servidor propio del usuario, apagada por defecto. Condición previa de la
  spec 008. La "Razón" se amplía para cubrirla.
- V. Alcance individual, sin especulación →
  V. Alcance individual, sin especulación (enmendado en v4.0.0)
  De "un solo usuario en un solo dispositivo" a "un solo usuario, varios
  dispositivos propios" cuando la sincronización está activa.

Principios sin cambios: II, III, IV.
Secciones modificadas: Restricciones Técnicas (se agrega el servidor).
Secciones agregadas: ninguna.
Secciones eliminadas: ninguna.
Follow-up TODOs:
- La spec 006 anticipaba su propia enmienda como v4.0.0 al Principio II. Al
  aprobarse esta primero, la de la spec 006 pasa a ser v5.0.0.
- docs/politica-de-privacidad.md se reemplaza por
  specs/008-sincronizacion-servidor-propio/politica-de-privacidad-propuesta.md
  antes de publicar la versión que trae la sincronización.

Motivo: la spec 008 (sincronización con servidor propio) sube los datos a un
servidor y requiere una cuenta, y el Principio I exige una enmienda explícita
para eso. La app deja de publicarse en Play Store y pasa a ser de uso
personal. Aprobada por el usuario el 2026-12-10.

Enmiendas anteriores:
- v3.0.0 (2026-09-07): segunda excepción al Principio I, respaldo a pedido
  del usuario (spec 005).
- v2.0.0: primera excepción al Principio I, verificación de compras.
-->

# Finanzas Constitution

Aplicación de finanzas personales de uso individual para administrar un sueldo
mensual en soles peruanos (S/), repartirlo entre obligaciones recurrentes y
decidir cuánto ahorrar cada mes.

## Core Principles

### I. Datos locales y privados (enmendado en v2.0.0, v3.0.0 y v4.0.0)

Toda la información financiera (sueldo, gastos, deudas, ahorro) vive
exclusivamente en el dispositivo y nunca se transmite a ningún servidor,
propio o de terceros. La app no requiere cuenta de usuario. Ninguna
dependencia puede introducir telemetría, analítica ni sincronización remota
de esos datos. Cualquier funcionalidad futura que implique salida de datos
del dispositivo exige una enmienda explícita a esta constitución.

**Primera excepción explícita y acotada — verificación de compras (v2.0.0)**:
la verificación de compras dentro de la app (Google Play Billing) puede
conectarse con los servidores de Google exclusivamente para procesar o
restaurar una compra. Esa conexión no transmite ni puede transmitir ningún
dato financiero del usuario: solo el identificador del producto comprado y el
estado de la licencia, que maneja la propia biblioteca de Google Play
Billing. Fuera de esa función puntual, la app sigue funcionando 100% sin
internet.

**Segunda excepción explícita y acotada — respaldo a pedido del usuario
(v3.0.0)**: el usuario MUST poder sacar una copia de sus propios datos a un
archivo, y volver a cargarla, mediante una acción manual que él dispara en
ese momento. Condiciones que hacen que esto no contradiga el principio:

- La app **no transmite nada**: genera un archivo y se lo entrega al usuario.
  No hay servidor propio, no hay cuenta, no hay subida automática.
- **Nada sale sin que el usuario lo pida**: no existe respaldo automático,
  programado, en segundo plano ni "en la nube". Sin una acción explícita del
  usuario, el comportamiento de la app es idéntico al de antes de esta
  enmienda.
- **El destino lo elige el usuario**: adónde va ese archivo después
  —guardarlo en el teléfono, mandárselo por correo, subirlo a donde quiera—
  es una decisión suya sobre datos suyos, tomada fuera de la app. La app no
  elige destino ni lo sugiere.
- La restauración es el camino inverso y con las mismas condiciones: leer un
  archivo que el propio usuario elige.
- Lo que sigue prohibido: exportar sin pedido explícito, mandar el archivo a
  un servidor de la app, y cualquier telemetría o analítica, con o sin
  archivo de por medio.

**Tercera excepción explícita y acotada — sincronización con un servidor
propio del usuario (v4.0.0)**: el usuario MAY vincular la app con un
servidor que él mismo despliega y controla, para usar sus datos desde otros
dispositivos suyos (por ejemplo, la versión web). Condiciones que hacen que
esto no contradiga el principio:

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

**Razón**: son datos de sueldo, deudas y gastos de una persona concreta; el
riesgo de una filtración supera cualquier beneficio de una funcionalidad en la
nube. Las excepciones no relajan eso, lo delimitan: en la primera lo único
que sale es la transacción de compra que gestiona Google, nunca el contenido
de la app; en la segunda el contenido sí puede salir, pero solo porque el
dueño de esos datos lo pidió y decidió adónde van. Negarle al usuario una
copia de sus propios datos no sería privacidad, sería dejarlo sin manera de no
perderlos al reinstalar o cambiar de teléfono. La tercera excepción (v4.0.0)
tampoco cambia quién es dueño de los datos: el riesgo que el principio evita
es que terminen en un servidor ajeno, y un servidor que el mismo usuario
despliega, con su propia cuenta y que puede vaciar cuando quiera, no es ajeno.
La app deja de publicarse en Play Store y pasa a ser de uso personal.

### II. Exactitud monetaria (NO NEGOCIABLE)

Los montos se representan y almacenan como enteros de centavos, nunca como
`double` ni `float`. Todo cálculo de totales, saldos y porcentajes opera sobre
enteros; el redondeo ocurre únicamente en la capa de presentación, a dos
decimales. La moneda es siempre el sol peruano (S/).

**Razón**: la aritmética de punto flotante produce errores de centavos que
destruyen la confianza en una app cuyo único propósito es decir cuánto dinero
queda.

### III. Lógica financiera pura y probada

Los cálculos de saldo, déficit, ahorro sugerido y reparto por categoría residen
en funciones puras de Dart, sin dependencias de Flutter, UI ni almacenamiento.
Cada regla financiera tiene pruebas unitarias que cubren el caso normal, el
límite (saldo exactamente cero) y el adverso (déficit). Estas pruebas se
escriben antes que la implementación de la regla.

**Razón**: es el núcleo del producto y la parte donde un error silencioso hace
más daño; aislarla la vuelve verificable sin levantar la app.

### IV. Claridad sobre sofisticación

La interfaz prioriza que el usuario entienda su situación de un vistazo. El
déficit se comunica de forma inequívoca y no solo mediante color, para no
depender de la percepción cromática. Se prefiere una pantalla legible a una
funcionalidad extra. No se añaden gráficos, animaciones ni pantallas que no
respondan a un requisito de la especificación.

### V. Alcance individual, sin especulación (enmendado en v4.0.0)

La app sirve a **un solo usuario**, que puede usarla **desde varios
dispositivos propios** (su celular y la versión web) cuando activa la
sincronización (Principio I, tercera excepción). No se construye
multiusuario, multimoneda, roles ni compartición con otras personas
mientras no exista un requisito especificado que lo pida. Se aplica YAGNI:
el código que no respalda un requisito vigente no se escribe.

## Restricciones Técnicas

- **Stack**: Flutter (canal stable) y Dart, con Material Design.
- **Plataformas**: Android es la plataforma de desarrollo y prueba primaria.
  El código Dart se mantiene libre de dependencias específicas de plataforma
  para que iOS compile sin cambios cuando haya acceso a un entorno macOS.
- **Persistencia**: base de datos local en el dispositivo. El esquema se versiona
  y toda migración preserva los datos existentes del usuario.
- **Dependencias**: cada paquete de terceros debe justificarse frente al costo de
  implementarlo a mano. Se rechazan dependencias sin mantenimiento activo o que
  violen el Principio I.
- **Localización**: textos e interfaz en español; formato de montos y fechas
  según convención peruana.
- **Servidor** (v4.0.0): API ASP.NET Core (.NET 8) desplegada por el usuario,
  solo para la sincronización del Principio I. Los montos se guardan como
  enteros de centavos también en el servidor: el Principio II aplica de punta
  a punta.

## Flujo de Desarrollo

- El desarrollo es dirigido por especificación: ninguna funcionalidad se
  implementa antes de estar descrita en `specs/` y aprobada por el usuario.
- El orden es especificación → plan → tareas → implementación. Un cambio de
  alcance se refleja primero en la especificación, no directamente en el código.
- Las pruebas de la lógica financiera son un requisito de entrada, no un paso
  posterior opcional.
- Los commits agrupan cambios coherentes y referencian la tarea que atienden.

## Governance

Esta constitución prevalece sobre cualquier otra práctica del proyecto. Cuando
un plan o una implementación entren en conflicto con ella, se corrige el plan o
la implementación, no la constitución.

Toda enmienda requiere: (1) que el usuario la apruebe explícitamente, (2) que se
registre aquí con su justificación, y (3) que se incremente la versión según
versionado semántico — MAJOR al eliminar o redefinir un principio, MINOR al
añadir uno nuevo, PATCH para aclaraciones que no cambian el fondo.

Cualquier desviación de un principio debe justificarse por escrito en el plan de
la funcionalidad afectada, no resolverse en silencio durante la implementación.

**Version**: 4.0.0 | **Ratified**: 2026-08-26 | **Last Amended**: 2026-12-10
