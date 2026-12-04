# BTServerRobot

Segundo mini proyecto de **Redes y Dispositivos Móviles** (Ingeniería Informática, UJI).

App Android que hace de **servidor Bluetooth clásico (RFCOMM/SPP)**. El móvil espera a que un cliente se conecte, muestra en pantalla lo que le llega y permite contestarle con texto.

## Qué hace

- Muestra el nombre y la MAC del Bluetooth del móvil.
- **ACCEPT**: arranca el hilo del servidor y pide hacer visible el móvil durante 5 minutos para que el cliente lo encuentre.
- Espera conexiones con el UUID SPP estándar `00001101-0000-1000-8000-00805F9B34FB`.
- Cuando se conecta un cliente, muestra su nombre y su MAC en el estado y va añadiendo a la pantalla todo lo que envía.
- **SEND**: envía al cliente el texto escrito, terminado en `\n`. En pantalla aparece con `> ` delante.
- Si el cliente envía `exit` o se desconecta, el servidor vuelve a esperar a otro cliente.
- **CLOSE**: cierra los sockets y termina el hilo.

## Estructura

```
app/src/main/java/com/example/btserverrobot/
├── MainActivity.java            Interfaz, permisos, botones y Handler
└── BluetoothServerManager.java  Hilo del servidor: accept(), read() y envío
```

- **MainActivity**: pide los permisos, enciende el Bluetooth si está apagado y gestiona los botones. Crea un `Handler` sobre el hilo principal para recibir los mensajes del servidor, porque solo el hilo principal puede tocar la interfaz.
- **BluetoothServerManager** (extiende `Thread`): abre el `BluetoothServerSocket` con `listenUsingRfcommWithServiceRecord`, se bloquea en `accept()` y luego en `read()`. Lo que recibe lo manda a la `MainActivity` con un `Message`. En `arg1` va el tipo: `MSG_DATOS` para datos del cliente o `MSG_ESTADO` para el estado del socket.
- Para cerrar, `cancelar()` cierra los sockets, lo que hace saltar una `IOException` en `accept()`/`read()` y el hilo termina. Como un `Thread` solo se puede arrancar una vez, cada ACCEPT crea un hilo nuevo.

## Permisos

Declarados en el `AndroidManifest.xml` y pedidos en tiempo de ejecución:

| Permiso | Para qué |
|---|---|
| `BLUETOOTH_CONNECT` | Leer nombre/MAC, aceptar conexiones y comunicarse |
| `BLUETOOTH_ADVERTISE` | Hacer visible el móvil |

Son permisos de Android 12 (API 31) en adelante, así que hay que probar la app en un móvil con **Android 12 o superior**.

## Cómo probarlo

1. Abrir el proyecto en Android Studio y ejecutarlo en un móvil físico (el emulador no tiene Bluetooth).
2. Aceptar los permisos y encender el Bluetooth si lo pide.
3. Pulsar **ACCEPT** y aceptar que el móvil sea visible. El estado pasa a `WAITING FOR CONNECTION`.
4. Desde otro dispositivo, conectarse con un cliente SPP. Puede ser la app cliente de la asignatura o una app de terminal serie Bluetooth.
5. Escribir desde el cliente: el texto aparece en el servidor. Escribir en el servidor y pulsar **SEND** para contestar.
6. Para desconectar, enviar `exit` desde el cliente o pulsar **CLOSE** en el servidor.

Para ver los logs en el Logcat: filtro `tag:Servidor`.

## Notas

- Desde Android 6, `getAddress()` devuelve siempre `02:00:00:00:00:00` por privacidad, así que la MAC que aparece en pantalla no es la real.
- El servidor atiende a un solo cliente a la vez.

## Requisitos

- Android Studio
- `minSdk 24`, `targetSdk 37`, Java 11
- Móvil con Bluetooth y Android 12+
