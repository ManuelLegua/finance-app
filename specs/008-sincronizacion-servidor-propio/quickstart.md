# Quickstart: Sincronización con un servidor propio

Cómo verificar que esta feature funciona: primero las dos suites, después
el servidor y el celular juntos. Casi todo se automatiza: el celular prueba
SQLite real con `sqflite_common_ffi` y un servidor en memoria, y el servidor
se prueba de punta a punta con `WebApplicationFactory`. Lo que exige un
dispositivo es el almacenamiento seguro del token y el modo avión real.

## Validación automática

```powershell
$env:PATH = "C:\Users\manue\dev\flutter\bin;$env:PATH"
flutter test
flutter analyze

cd servidor
dotnet test
```

Lo que las suites tienen que cubrir, de más importante a menos:

| Qué se prueba | Dónde | Por qué importa |
|---|---|---|
| La migración v5 → v6 sobre una base con datos deja **todos** los montos y filas iguales, y cada fila con un UUID único | `test/datos/migracion_006_test.dart` | D10 de la spec 001: ninguna migración pierde datos |
| Con la sincronización apagada, insertar, editar y borrar **no** anota nada en la cola | `test/datos/triggers_sincronizacion_test.dart` | FR-001 |
| Encendida, cada alta, edición y borrado queda anotado, uno por registro y al final de la cola | idem | FR-008, FR-009, D2 |
| Prender la captura de notificaciones, y todo lo que pasa en `consumo_pendiente` y `notificacion_diagnostico`, **no** anota nada | idem | FR-007 |
| Aplicar cambios del servidor no los vuelve a anotar (sin eco) | idem | D1 |
| `aplicar` con un monto con decimales no aplica **nada** del lote | `test/datos/repositorio_sincronizacion_test.dart` | FR-013, todo o nada |
| Una deuda que llega antes que su tarjeta queda con la tarjeta correcta | idem | D2, D8 |
| Las cuatro reglas puras, con caso normal, límite y adverso | `test/dominio/sincronizacion_test.dart` | Principio III |
| Primera subida cortada a la mitad: lo que falta sigue en la cola y nada se duplica en el servidor | `test/datos/` con `ClienteServidorEnMemoria` | US2, escenario 2 |
| Las cifras de cada mes calculadas con los datos que bajan del servidor son **idénticas al centavo** a las originales | `test/datos/` | SC-001 |
| Un respaldo exportado con la sincronización activa sale sin `sync_estado` ni `cambio_pendiente` | `test/datos/respaldo_test.dart` | data-model.md §1.5 |
| Los ejemplos de `contracts/ejemplos/` se aceptan o rechazan **igual** en Dart y en C# | las dos suites | Que los dos lados entiendan el mismo formato |
| Sin token, con token vencido o de un dispositivo revocado: `401` y ningún dato | `Finanzas.Servidor.Api.Tests` | FR-017 |
| Quinto intento fallido bloquea; el sexto, aun con la contraseña correcta, recibe `429` | `Finanzas.Servidor.Dominio.Tests` y `Api.Tests` | FR-020 |
| Enviar dos veces el mismo lote no cambia la secuencia ni duplica registros | `Api.Tests` | FR-009 |
| No existe ninguna ruta que cree cuentas | `Api.Tests` | FR-019 |

## Validación manual

### 1. Levantar el servidor en tu PC

```powershell
cd servidor
dotnet run --project src/Finanzas.Servidor.Api -- crear-cuenta
dotnet dev-certs https --trust
dotnet run --project src/Finanzas.Servidor.Api
```

El comando `crear-cuenta` pide correo y contraseña una sola vez; si ya hay
una cuenta, se niega.

### 2. Vincular el celular

Para que el celular llegue a tu PC con HTTPS, lo más simple en desarrollo es
un emulador de Android apuntando a `https://10.0.2.2:<puerto>`, con el
certificado de desarrollo instalado en el emulador. En producción, el
servidor va detrás de un proxy con certificado real (por ejemplo, Caddy con
Let's Encrypt en un VPS tuyo).

| Paso | Qué tiene que pasar |
|---|---|
| Usar la app con la sincronización apagada, mirando el tráfico | Ninguna conexión al servidor (SC-004) |
| Poner `http://...` como dirección | La app lo rechaza sin intentar conectar (FR-003) |
| Contraseña incorrecta cinco veces | Al sexto intento, la app dice que esperes (FR-020) |
| Vincular con datos de varios meses | Se suben todos; Ajustes muestra la fecha y 0 pendientes |
| Modo avión, registrar tres gastos y editar una deuda | Se guardan al instante; Ajustes dice "4 cambios sin enviar" |
| Quitar el modo avión con la app abierta | En menos de 10 s llegan los cuatro y el contador vuelve a 0 (SC-005) |
| Crear un gasto directo en el servidor (Swagger) y volver a abrir la app | Aparece, y el resumen del mes lo incluye (US4) |
| Desvincular | La app deja de conectarse y conserva todo |
| Borrar los datos del servidor | Se pide confirmación aparte; después el servidor no tiene registros de la cuenta y el celular conserva todo (US5) |

## Lo que no hace falta probar

- **Tiempo real**: es la spec 009. Acá un cambio de otro dispositivo aparece
  al abrir, al volver a primer plano o con "Sincronizar ahora".
- **La web**: es la spec 010.
- **Sincronizar con la app cerrada**: no se hace a propósito (D12).
