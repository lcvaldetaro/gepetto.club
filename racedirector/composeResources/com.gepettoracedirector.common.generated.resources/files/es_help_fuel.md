# ⛽ Simulación de Combustible y Paradas en Boxes

Race Director simula el consumo de combustible y el repostaje en paradas en boxes para carreras de slot.

---

## 1. Visión General

El sistema de simulación de combustible proporciona:
* **Consumo por Tiempo de Vuelta**: Las vueltas rápidas consumen más combustible; las vueltas lentas consumen menos combustible.
* **Detección de Boxes por Cámara**: Las paradas en boxes se detectan automáticamente al cruzar la línea de meta usando la cámara del Lap Counter.
* **Regla de Sin Combustible**: Los vehículos sin combustible reciben bandera negra y sus vueltas ya no se registran.
* **Traspaso de Combustible entre Mangas**: Opción de transferir el combustible restante a la siguiente manga o reiniciar con tanque lleno en cada manga.

---

## 2. Parámetros de Configuración

La simulación de combustible se configura en **Setup -> Carreras**:
1. Seleccione un formato de carrera y haga clic en **Editar** (o en **Crear Formato de Carrera**).
2. Abra la pestaña **"Puntuación y Reglas"**.
3. Desplácese hasta la tarjeta **"Simulación de Combustible y Boxes"** y active el interruptor **Activar Simulación de Combustible**.

### Parámetros

* **Capacidad del Tanque (unidades)**: Capacidad total del tanque de combustible. Valor predeterminado: `100.0`.
* **Tiempo Vuelta Ref. (seg)**: Duración de vuelta de referencia. Conducir a este ritmo consume exactamente la tasa de referencia. Valor predeterminado: `6.0` segundos.
* **Consumo Vuelta Ref. (unidades)**: Unidades de combustible consumidas en una vuelta realizada en el tiempo de referencia. Valor predeterminado: `4.0` unidades.
* **Reserva Mínima en Boxes (unidades)**: Nivel máximo de combustible que permite una parada en boxes. Si el vehículo supera este nivel, no puede repostar. Valor predeterminado: `25.0` unidades.
* **Tiempo Mín. Parada Boxes (seg)**: Tiempo de vuelta mínimo para registrar una parada en boxes. Los tiempos más rápidos se tratan como vueltas normales de carrera. Valor predeterminado: `10.0` segundos.
* **Tiempo Máx. Parada Boxes (seg)**: Tiempo de vuelta que otorga el repostaje completo al 100% del tanque. Las vueltas más lentas se tratan como salidas de pista (sin repostaje). Valor predeterminado: `16.0` segundos.

---

## 3. Consumo de Combustible por Vuelta

El combustible consumido en cada vuelta válida depende del tiempo de vuelta:
* Las vueltas rápidas exigen más acelerador y consumen más combustible.
* Las vueltas lentas consumen menos combustible.
* El sistema impone un límite mínimo de consumo igual al 10% de la tasa de referencia (0.1 × Consumo Vuelta Ref.), garantizando que las vueltas lentas siempre consuman combustible.
* El nivel de combustible no puede ser inferior a cero.

---

## 4. Paradas en Boxes y Repostaje (Cámara Lap Counter)

En pistas que usan la cámara del Lap Counter, las paradas en boxes se detectan al cruzar la línea de meta:

1. **Comprobación de Reserva**: El combustible actual del vehículo debe ser menor o igual a la **Reserva Mínima en Boxes**.
2. **Comprobación de Ventana de Boxes**: El tiempo de vuelta debe estar comprendido entre el **Tiempo Mín. Parada Boxes** y el **Tiempo Máx. Parada Boxes**.
3. **Consumo de Carrera**: Se descuenta el combustible habitual de la vuelta completada.
4. **Repostaje**: El tanque se rellena proporcionalmente al tiempo transcurrido en la ventana de boxes:
   * En el **Tiempo Mín. Parada Boxes**, se añade cero combustible adicional.
   * En el **Tiempo Máx. Parada Boxes**, el tanque se rellena por completo al 100% de la **Capacidad del Tanque**.
   * Entre el tiempo mínimo y máximo, el repostaje es lineal:
     `Combustible Añadido = (Capacidad del Tanque - Combustible Actual) * (Tiempo de Vuelta - Tiempo Mín. Boxes) / (Tiempo Máx. Boxes - Tiempo Mín. Boxes)`
5. **Protección contra Salidas de Pista**: Las vueltas que excedan el **Tiempo Máx. Parada Boxes** se tratan como salidas de pista o retrasos. No se añade combustible.

### Visualización de Combustible en Tiempo Real Durante una Parada en Boxes

La cámara del Lap Counter no puede ver el carril de boxes. El sistema calcula el repostaje cuando el vehículo cruza la línea de meta. Durante la parada en boxes, las pantallas de combustible muestran el combustible que recibe el vehículo si cruza la línea en ese momento:

* La visualización comienza cuando el tiempo desde el último paso por meta alcanza el **Tiempo Mín. Parada Boxes** y el combustible es menor o igual a la **Reserva Mínima en Boxes**. El indicador de combustible se vuelve cian y muestra **PIT**.
* En el **Tiempo Mín. Parada Boxes**, el valor disminuye primero por el combustible de una vuelta de conducción. Después, el valor aumenta hasta el **Tiempo Máx. Parada Boxes**. En ese momento, el tanque está lleno.
* Cuando el vehículo cruza la línea de meta, conserva el valor que muestra la pantalla.
* Si el vehículo no cruza la línea antes del **Tiempo Máx. Parada Boxes**, el sistema no añade combustible. La pantalla vuelve a mostrar el nivel de combustible anterior a la parada en boxes.
* El tiempo de vuelta incluye el tiempo para conducir desde el box hasta la línea de meta. Por lo tanto, salga del box antes de que la pantalla muestre el 100%.
* Un vehículo que se detiene en la pista (por ejemplo, tras una salida de carril) también muestra **PIT** si su combustible es menor o igual a la **Reserva Mínima en Boxes**. Si este vehículo cruza la línea dentro de la ventana de boxes, recibe combustible.
* Si pausa la carrera durante una parada en boxes, la pantalla se detiene. La cámara continúa midiendo la vuelta. Por lo tanto, el combustible en la línea puede ser diferente del que muestra la pantalla.

---

## 5. Comportamiento Sin Combustible

Cuando el combustible de un vehículo llega a cero:
* El carril recibe el estado de **BANDERA NEGRA** (BLACK).
* Bajo la regla predeterminada `DO_NOT_COUNT_LAPS`, los pasos siguientes por meta se rechazan y no puntúan en la clasificación hasta que el vehículo reposte.

---

## 6. Visualizaciones de Telemetría e Interfaz

* **Carrera Activa (`ActiveRaceView`)**:
  - Cada fila de carril con piloto muestra una columna o insignia de combustible con barra de progreso y porcentaje.
  - Durante una parada en boxes, el indicador se vuelve cian y muestra **PIT** mientras sube el nivel de combustible. Esto ocurre en paradas en boxes por sensores, paradas en modo Demo y paradas con la cámara del Lap Counter (consulte la Sección 4).
  - La clasificación vertical muestra un indicador ⛽ con el porcentaje de combustible de cada piloto.
* **Vista de Carril Individual (`ActiveLaneView`)**:
  - Muestra una tarjeta de combustible dedicada con barra de progreso.
  - Presenta el nivel actual y el porcentaje relativo a la capacidad del tanque.
  - Indicadores de color: **Verde** (> 40%), **Amarillo** (15%–40%), **Rojo** (≤ 15%) y **Cian** durante una parada en boxes.
  - Durante una parada en boxes, la tarjeta de combustible muestra **PIT** y el nivel de combustible aumenta en tiempo real.
  - Muestra la estimación de vueltas restantes basada en el consumo reciente.
* **Tabla de Posiciones (`ActiveLeaderboardView`)**:
  - Las tarjetas de piloto completas muestran un cuadro métrico con el porcentaje de combustible.
  - Las tarjetas compactas muestran un icono ⛽ con el porcentaje de combustible.
