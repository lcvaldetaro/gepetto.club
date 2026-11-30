# Guía del Interruptor Inteligente (Smart Switch): Control Automatizado de Pista

Lap Counter puede conectarse directamente con un relé o interruptor inteligente en su red Wi-Fi local para automatizar el suministro eléctrico a la pista de slot car (autorama).

---

## ⚡ Requisitos de Hardware

> **IMPORTANTE:** El interruptor inteligente **debe ser un Shelly Switch (1ª Generación o 4ª Generación / Gen 1 o Gen 4)**.

### Dispositivos Compatibles:
* **Shelly 1ª Generación (Gen 1)**: Shelly 1, Shelly 1PM, Shelly Plug, Shelly Plug US/EU (firmware Gen 1).
* **Shelly 4ª Generación (Gen 4 / Plus / Pro series)**: Shelly Plus 1, Shelly Plus 1PM, Shelly Plus Plug, Shelly Pro 1 y relés compatibles con Gen 4.
* Otros modelos o enchufes inteligentes de terceros que no implementen la API REST HTTP local estándar de Shelly Gen 1 / Gen 4 no son compatibles.

---

## 🏎️ Cómo Funciona la Automatización de Energía de la Pista

Una vez configurado, Lap Counter gestiona la energía de la pista de forma totalmente automática durante las carreras:

1. **Salida de la Tanda (Cuenta Regresiva)**:
   * Al tocar la bandera para iniciar una tanda, comienza una cuenta regresiva de 5 segundos con pitidos audibles (5... 4... 3... 2... 1...).
   * La energía de la pista permanece **APAGADA** durante la cuenta regresiva para evitar salidas en falso.
   * A los 0 segundos (luz Verde / pitido agudo), la energía de la pista se enciende instantáneamente (**ENCENDIDA**) y comienza el cronometraje óptico de vueltas.

2. **Track Call (Pausa / Bandera Amarilla)**:
   * Tocar el **icono del botón de Encendido (Power)** en la pantalla de la Cámara activa un Track Call de emergencia (por ejemplo, si un coche se sale o necesita recolocación).
   * La energía de la pista se corta al instante (**APAGADA**) para detener todos los coches inmediatamente.
   * La detección de vueltas se detiene y el cronómetro de carrera se congela, sin perder vueltas registradas ni avanzar tandas.

3. **Reanudación de Track Call**:
   * Al tocar de nuevo el icono de Power, comienza una cuenta regresiva de 5 segundos para reanudar.
   * A los 0 segundos, la energía de la pista vuelve a encenderse (**ENCENDIDA**) y la carrera continúa sin problemas.

4. **Fin de la Tanda (Bandera a Cuadros)**:
   * Cuando concluye una tanda (vueltas completadas o tiempo agotado), la energía de la pista se corta de inmediato (**APAGADA**).
   * Esto detiene los coches al instante, evitando colisiones tras la línea de meta.

5. **Reinicio / Limpieza de Carrera**:
   * Limpiar la carrera o reiniciar la tanda garantiza que la energía de la pista se mantenga apagada con total seguridad.

---

## 🔌 Instalación y Configuración (Usando la Aplicación del Interruptor)

### Paso 1: Cableado Físico

> **ADVERTENCIA:** DESCONECTE LA ALIMENTACIÓN ELÉCTRICA ANTES DE CONECTAR LOS CABLES. ALGUNOS RELÉS SHELLY FUNCIONAN CON TENSIÓN DE RED. LA TENSIÓN DE RED PUEDE MATAR. SI NO ESTÁ SEGURO DE CÓMO CONECTAR EL RELÉ, PIDA AYUDA A UN ELECTRICISTA CUALIFICADO.

* Para relés con contactos secos (como Shelly 1 o Shelly Plus 1), conecte los terminales **`I` (Entrada)** y **`O` (Salida)** en serie con la línea DC positiva entre su fuente de alimentación y los carriles de la pista o mandos.
* Si utiliza un enchufe inteligente Shelly Plug, simplemente conecte la fuente de alimentación / transformador de la pista en el enchufe.

### Paso 2: Instale el Interruptor Usando su Aplicación
* Descargue y abra la aplicación oficial del interruptor (por ejemplo, la aplicación **Shelly Smart Control** para iOS/Android).
* Siga las instrucciones en pantalla de la aplicación del interruptor para agregar el nuevo dispositivo y conectarlo a su red Wi-Fi local de 2.4 GHz.

### Paso 3: Descubra la Dirección IP en la Aplicación del Interruptor
* Una vez completada la instalación, use la propia aplicación del interruptor para descubrir la dirección IP asignada al dispositivo:
  1. Abra el dispositivo dentro de la aplicación Shelly.
  2. Vaya a **Ajustes (Settings)** -> **Información del Dispositivo (Device Information)** / **Red (Network)** (o ajustes de Wi-Fi).
  3. Localice la **dirección IP** (por ejemplo: `192.168.1.120`).
* **Consejo:** Recomendamos asignar una IP estática o reserva DHCP en su router o en la aplicación del interruptor para que la dirección IP nunca cambie.

---

## 📱 Configuración en Lap Counter

1. Abra Lap Counter y diríjase a la **Pantalla Principal**.
2. Toque el icono de **Ajustes** (⚙️) en la barra superior.
3. En Ajustes, vaya a la sección **Interruptor Inteligente** y toque **Configurar Interruptor**. Use el campo **Dirección IP del Interruptor**.
4. Introduzca la dirección IP del interruptor descubierta en su aplicación (por ejemplo: `192.168.1.120`).
5. Toque el botón **Probar Interruptor**.
6. La aplicación consultará directamente el dispositivo (`http://<ip>/shelly`):
   * **En Línea (Verde)**: Conexión exitosa. Lap Counter muestra el ID del dispositivo detectado (ej.: `shellyplus1-a0a3b3`) y guarda la IP automáticamente.
   * **Inaccesible (Rojo)**: No se pudo conectar al interruptor. Verifique que la dirección IP coincida con la reportada por la aplicación del interruptor y que ambos dispositivos estén en la misma red Wi-Fi.

---

## 🛠️ Solución de Problemas y Consejos

* **El interruptor aparece como "Inaccesible"**:
  * Compruebe que puede abrir `http://<ip>/shelly` en el navegador del dispositivo donde ejecuta Lap Counter.
  * Verifique que el aislamiento de clientes (AP Isolation) esté desactivado en el router Wi-Fi.
  * Compruebe si el router asignó una nueva IP por DHCP.
* **Confirmación de la Generación del Modelo**:
  * Asegúrese de que su dispositivo sea un modelo Shelly de **1ª Generación (Gen 1)** o **4ª Generación (Gen 4)**.
* **Latencia de Red**:
  * Asegúrese de contar con buena señal Wi-Fi en la zona de la pista para una respuesta inmediata del relé.
