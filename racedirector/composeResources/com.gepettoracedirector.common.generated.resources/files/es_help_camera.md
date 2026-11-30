# 📷 Uso de la Cámara Gepetto con Race Director

**Gepetto Race Director** funciona de forma totalmente integrada como aplicación complementaria de **Gepetto Slot Car Lap Counter**. En esta configuración, la app Lap Counter convierte la cámara de un dispositivo (smartphone, tablet o PC con webcam USB) en un sensor óptico de cronometraje, mientras que Race Director gestiona las reglas de carrera, rotación de mangas, marcadores y telemetría.

---

## 🏗️ 1. Configuración Física de la Cámara

1. **Posicionamiento de la Cámara**: Coloque el dispositivo con cámara (smartphone o PC con webcam USB sobre puente) directamente encima de la línea de meta, apuntando verticalmente hacia abajo sobre los carriles.
2. **Iluminación**: Asegure una iluminación uniforme y constante en la zona de detección para una máxima precisión en la lectura óptica.
3. **Iniciar la App de Cámara**: Abra la app **Gepetto Slot Car Lap Counter** e inicie el modo de cronometraje óptico / puente de cámara.

---

## 🌐 2. Conexión de Red y Detección

1. **Misma Red Local**: Asegúrese de que ambos dispositivos (el ordenador con **Race Director** y el dispositivo con **Lap Counter**) estén conectados a la **misma red Wi-Fi** o subred local. (Nota: Si tanto Lap Counter como Race Director se ejecutan en PCs, también pueden funcionar en el mismo PC.)
2. **Detección Automática**: La cámara Lap Counter anuncia automáticamente su servicio en la red local mediante mDNS y WebSockets de alta velocidad.

---

## 🛠️ 3. Configuración de la Cámara en su Pista

> **Consejo**: La **pista predeterminada** creada en Race Director ya viene preconfigurada de fábrica para la **Cámara Gepetto** — ¡es totalmente plug-and-play! Solo necesitas conectar ambos dispositivos a la misma red local.

Sin embargo, si deseas modificar ajustes, agregar cámaras adicionales o configurar una pista personalizada:
1. Vaya a **Setup -> Pistas** en Race Director.
2. Seleccione su pista y haga clic en **Editar Pista** (o cree una nueva con **`+ Agregar Pista`**).
3. En la sección **Interfaz de Cronometraje por Cámara**, haga clic en **`+ Cámara Gepetto`**.
4. Configure el nombre del servicio o déjelo por defecto para detección automática.
5. Haga clic en **Guardar Pista**.

---

## 🔍 4. Cómo Verificar la Conexión

Siga estos pasos para comprobar que Race Director y la Cámara Gepetto están comunicándose correctamente:

1. **Inicializar una Carrera**:
   - Selecciona **Dirección de Carrera** (desde el menú superior en Desktop o la barra de navegación en móviles/tablets).
   - Seleccione la pista configurada y añada los pilotos participantes.
   - Haga clic en **🏁 Iniciar Sesión de Carrera**.
2. **Comprobar la Barra de Herramientas de Carrera Activa**:
   - En la pantalla de **Carrera Activa**, observe el **Distintivo de Estado de la Cámara** en la barra superior. Un icono de cámara en verde o la etiqueta `CONNECTED` confirma la conexión WebSocket activa.
3. **Probar Captura de Calibración (`📷 SNAP`)**:
   - Haga clic en el botón **`📷 SNAP`** de la barra de herramientas.
   - Race Director enviará una orden al dispositivo de cámara para capturar una imagen base de calibración de fondo.
   - La toma de la imagen confirma la comunicación bidireccional activa.

---

## 🏎️ 5. Carrera y Cronometraje en Vivo

* **Salidas Sincronizadas**: Haga clic en **▶️ Iniciar** en Race Director (o inicie desde la app Lap Counter). La cuenta atrás y los cronómetros se sincronizan automáticamente.
* **Detección Instantánea de Vueltas**: Al cruzar los coches la línea de meta bajo la cámara, los impulsos ópticos se transmiten a Race Director en tiempo real.
* **Telemetría en Directo**: Race Director calcula al instante tiempos de vuelta, récords, intervalos respecto al líder y actualiza las pantallas para espectadores.

---

## ⏱️ 6. Sincronización de Vueltas Fraccionadas y Prioridad

* **Sincronización Automática**: Race Director sincroniza automáticamente el modo fraccionario de la pista (`NoneAutoSegments`, `SingleLap`, `NoneManualSegments`) con la cámara al iniciar la carrera.
* **Retención de Configuración**: La cámara conserva estas configuraciones incluso tras desconectarse de Race Director.
* **Una Cámara por Pista**: La sincronización de vueltas fraccionadas admite una cámara por pista.
* **Compatibilidad de Versiones**: Las versiones antiguas de la cámara sin soporte fraccionario reportan de forma segura una fracción `0` a Race Director.
* **Regla de Prioridad**: En modos automáticos, si la cámara y Race Director coinciden en el número de vueltas completas de un carril, Race Director utiliza la fracción reportada por la cámara. Si los conteos discrepan, Race Director recurre a su propio cálculo.
