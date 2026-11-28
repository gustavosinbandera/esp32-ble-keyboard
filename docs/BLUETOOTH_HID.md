# Bluetooth HID: arquitectura y comportamiento

## Resumen

Este proyecto independiente hace que un ESP32 clásico actúe como periférico **BLE HID** (Human Interface Device) con reportes de teclado y mouse. Está basado en el ejemplo BLE HID de Espressif para ESP-IDF 5.5.6; no usa `Keyboard.h` ni emula USB HID por el CP2102.

## Inicialización y conexión

1. Inicializa NVS. Si falla, registra el error y se detiene; **no borra NVS**.
2. Inicializa el controlador Bluetooth en modo BLE y Bluedroid.
3. Registra el perfil HID y anuncia el dispositivo con el nombre `Kbd`.
4. El host empareja el periférico con bonding BLE. La configuración usa `ESP_IO_CAP_NONE`: no hay passkey ni verificación MITM, aunque el enlace queda cifrado. Los reportes HID se envían solo después de completar el emparejamiento.
5. Al desconectarse, el perfil vuelve a anunciarse.

El nombre puede aparecer en los ajustes Bluetooth del host. El mismo enlace BLE lleva los reportes del teclado y del mouse.

## Entradas físicas y reportes

- **Botón GPIO18**, activo en nivel bajo con pull-up y antirrebote: al pulsarlo, envía `abcdefghijklmnopqrstuvwxyz` una sola vez, con un reporte de pulsación y otro de liberación por letra.
- El proyecto de placa identifica GPIO23/GPIO19 como fases del encoder. **La versión actual del archivo principal no configura ni lee esas fases**, así que el encoder no controla el cursor en esta revisión.
- El código actual también contiene una tarea que genera reportes de movimiento del mouse sin una acción del encoder. No se documenta ni se ajusta esa función para simular presencia o evitar políticas de bloqueo. Para pruebas interactivas, utiliza acciones físicas bajo control del usuario.

## Archivos principales

- `main/ble_hidd_demo_main.c`: arranque BLE, emparejamiento, botón y tareas de aplicación.
- `main/hid_device_le_prf.c`: servicio GATT y mapa de reportes HID BLE.
- `main/esp_hidd_prf_api.c`: construcción y envío de reportes de teclado, mouse y consumer control.
- `sdkconfig.defaults`: opciones de compilación del ejemplo para ESP32.

## Flash y datos persistentes

La tabla observada en la placa coloca NVS en `0x9000` y la aplicación de prueba en `0x10000`. Actualizar solo el área de aplicación mantiene NVS; **no ejecutar un borrado completo de flash**. La partición, direcciones y tamaño deben verificarse contra el log de arranque antes de cambiar el método de flasheo.
