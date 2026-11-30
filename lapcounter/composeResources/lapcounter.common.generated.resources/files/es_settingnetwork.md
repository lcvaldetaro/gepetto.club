# Configuración de la red

## Los tres roles
Puede usar más de un dispositivo en su red local. Cada dispositivo tiene uno de estos tres roles:

* **Cámara**: Este dispositivo está fijado sobre la línea de salida/meta de la pista. Detecta los autos en las zonas de detección. Envía los datos de la carrera a los otros dispositivos.
* **Steward**: Un segundo teléfono, tableta o computadora en la misma red. El oficial de carrera usa el Steward para controlar la carrera. Por ejemplo, inicia y detiene mangas y hace llamadas de pista (Track Calls).
* **Panel**: Una pantalla para pantallas grandes y Smart TV. El Panel recibe datos en vivo de la Cámara. Muestra a los pilotos las clasificaciones, los tiempos de vuelta, las mejores vueltas y la rotación de mangas.

### Configurar más de un dispositivo

1. Conecte todos los dispositivos (Cámara, Steward y Panel) al mismo router Wi-Fi.
2. En el dispositivo de la Cámara, abra la aplicación. Luego abra la pantalla **Cámara**.
3. En el dispositivo Steward o Panel, abra la aplicación. Luego abra la pantalla **Steward** o **Panel**. El dispositivo encuentra la Cámara y se conecta automáticamente.
4. Un navegador web no puede encontrar la Cámara automáticamente. En el navegador, escriba la dirección IP y el puerto de la Cámara. La pantalla de la Cámara muestra estos valores (por ejemplo, `192.168.1.50:8080`). Para una conexión manual, el puerto de la Cámara no puede ser 0. Consulte "Conexión en Redes Wi-Fi Públicas".
5. Cuando las otras pantallas muestren los datos de la carrera, fije el teléfono de la Cámara sobre la pista. Después de este paso, no necesita tocar el teléfono de la Cámara para pausar, reiniciar o configurar la carrera.

### Recomendaciones

* **Velocidad**: Para el menor retardo entre la Cámara y la TV, use una banda Wi-Fi de 5 GHz. También puede usar un router local sin conexión a internet, solo para la sala de slot.
* **Sonido**: La aplicación dice anuncios y datos de vueltas en voz alta. Si usa más de un dispositivo, conecte el dispositivo Steward o la TV al sistema de sonido de la sala. Así todos los pilotos oyen los anuncios.

### Más de una pista en la misma red Wi-Fi

Si hay más de una pista en la misma red Wi-Fi, cada pista tiene su propia Cámara, su propio Steward y su propia TV.

Dé a cada pista su propio nombre de servicio. Configúrelo en el campo **Nombre** de **Configuración**. Así las pantallas de la Pista 1 no se conectan a la Cámara de la Pista 2.

1. En todos los dispositivos de la Pista 1 (Cámara 1, Steward 1, TV 1), abra **Configuración**. Ponga el campo **Nombre** en `_track1._tcp` (o `_pistaroja._tcp`).
2. En todos los dispositivos de la Pista 2 (Cámara 2, Steward 2, TV 2), abra **Configuración**. Ponga el campo **Nombre** en `_track2._tcp` (o `_pistaazul._tcp`).
3. En **Configuración**, ponga un **Nombre de la Pista** para cada pista (por ejemplo, "Óvalo Principal" o "Pista de Montaña"). Todos los marcadores muestran este nombre. Así cada persona ve a qué pista está conectado su dispositivo.
4. Si usa un navegador web, escriba la dirección IP y el puerto de la Cámara de esa pista. Por ejemplo, `192.168.1.50:8080` para la Pista 1 y `192.168.1.51:8081` para la Pista 2.
