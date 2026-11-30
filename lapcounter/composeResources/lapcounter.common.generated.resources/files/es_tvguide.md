# Guía de Control de Carrera con Control Remoto en Android TV y Fire TV

Convierta su televisor de pantalla grande en un panel interactivo de telemetría para espectadores y consola de dirección de carrera. Al ejecutar Gepetto Slot Car Lap Counter en **Android TV** o **Amazon Fire TV**, puede ver la telemetría en tiempo real y controlar las mangas directamente con el control remoto de su televisor.

---

## 📺 Visión General y Conexión con la Pista

* **Panel para Espectadores en Vivo**: La pantalla Cartelera muestra clasificaciones en tiempo real a pantalla completa, vueltas del líder, telemetría de los pilotos, tiempos de vuelta y animaciones de banderas.
* **Conexión Wi-Fi Automática**: Al conectarse a la misma red Wi-Fi local que el dispositivo Cámara, el televisor detecta y se conecta a la pista automáticamente mediante WebSockets (mDNS / Bonjour) sin configuración manual.
* **Integración de Energía de la Pista**: Junto con un Smart Switch Shelly, los controles remotos de la TV activan y desactivan la energía de la pista automáticamente durante salidas, paradas de pista y llegadas.

---

## 🎮 Control de Carreras con el Control Remoto de TV

En la pantalla Cartelera, puede controlar la carrera mediante los botones de reproducción estándar del control remoto sin necesidad de usar el teléfono o el ratón:

| Botón del Control | Acción | Comportamiento y Descripción |
|---|---|---|
| **Reproducir / Play (▶)** | **Iniciar / Reanudar Manga** | Inicia la cuenta regresiva audible de 5 segundos (5... 4... 3... 2... 1...). Al llegar a 0 segundos, la pista se enciende y comienza la carrera. Si la manga está en parada de pista, presionar Play inicia la cuenta regresiva de 5 segundos para reanudar. |
| **Pausa (⏸) / Parar (⏹)** | **Parada de Pista (Bandera Amarilla)** | Detiene la carrera al instante, corta la energía eléctrica de la pista, activa la bandera amarilla y emite el anuncio de voz (*"¡Bandera amarilla, parada de pista!"*). Si se presiona durante la cuenta regresiva, cancela la cuenta. |
| **Play / Pausa (⏯)** | **Alternancia Inteligente** | Los controles con una sola tecla combinada de Play/Pausa se adaptan inteligentemente: inicia la manga si está detenida; activa parada de pista si está en carrera; reanuda si está pausada; cancela la cuenta regresiva si está en progreso. |
| **Rebobinar (⏮ / <<)** | **Limpiar Vueltas de la Manga** | Borra las vueltas y tiempos de la manga actual (`CLEAN`). Estrictamente desactivado durante carreras, pausas o cuentas regresivas. |
| **Avance Rápido (⏭ / >>)** | **Capturar Foto de Referencia** | Toma una nueva foto de referencia en la Cámara (`TAKE_PICTURE`). Estrictamente desactivado durante carreras, pausas o cuentas regresivas. |

---

## 🎯 Chromecast y Controles Minimalistas (Barra Universal con D-Pad)

Los controles minimalistas (como el de **Chromecast con Google TV**) no disponen de botones físicos de reproducción, pausa o rebobinado.

Para garantizar un control total en cualquier televisor:
1. Presione **D-Pad Abajo** en el control remoto para enfocar la barra de controles inferior en la pantalla Cartelera.
2. Use **D-Pad Izquierda / Derecha** para desplazarse entre:
   * **Iniciar / Parada de Pista**: Botón verde de Play para iniciar/reanudar; botón amarillo de Pausa para parada de pista; botón rojo de Cancelar durante la cuenta regresiva.
   * **Limpiar Vueltas**: Borra los datos de la manga actual cuando la carrera está detenida.
   * **Capturar Foto**: Captura la línea de base de los sensores ópticos cuando la carrera está detenida.
3. Presione **Centro / Seleccionar** para activar el botón enfocado. Los botones enfocados muestran un borde cian de alto contraste y un tamaño aumentado.

---

## 🔒 Bloqueos de Seguridad e Integridad de la Carrera

Para proteger los resultados de la carrera frente a pulsaciones accidentales:
* **Protección en Carrera**: Los botones de Limpiar y Capturar Foto (tanto accesos directos como botones en pantalla) están estrictamente deshabilitados mientras la carrera está activa (`started == true`).
* **Protección en Parada de Pista**: Cuando la manga está en pausa con bandera amarilla, Limpiar y Capturar permanecen bloqueados para evitar borrar datos mientras se recolocan los coches en la pista.
* **Bloqueo en Cuenta Regresiva**: Limpiar y Capturar están bloqueados durante las cuentas regresivas de 5 segundos.
