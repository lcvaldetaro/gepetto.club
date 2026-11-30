# 🏁 Setup de Carreras (`Setup -> Carreras`)

La pantalla de **Setup de Carreras** define formatos de reglas, métodos de puntuación, parámetros de cronometraje y plantillas de rotación de mangas reutilizables. Al crear o editar un formato (+ Añadir Formato), las opciones se organizan en tres pestañas: **General**, **Tiempo y Vueltas** y **Puntuación y Reglas**.

---

## 1. Configuración General (`Pestaña 1`)

* **Nombre del Formato**: Nombre descriptivo para la plantilla de carrera (p. ej., *"Club GT3 20 Vueltas"*, *"Clasificación 3 Minutos"*).
* **Pista Asociada**: Selecciona la pista vinculada a este formato, estableciendo el número de carriles físicos (1 a 8 carriles) y sus propiedades.
* **Sesión de Práctica**: Si está activado, la carrera se ejecuta como entrenamiento libre no puntuable y no suma puntos para clasificaciones de campeonatos.

### Estilos de Rotación de Mangas
Las rotaciones de mangas controlan cómo se distribuyen los pilotos participantes en las mangas y cómo se les asignan los carriles físicos de la pista. Race Director admite **9 mecanismos de rotación**:

1. **Round Robin (`RoundRobin`)**:
   * **Cómo funciona**: El formato de rotación estándar y equitativo. Cada piloto pasa secuencialmente por todos los carriles de la pista (1 → 2 → 3 → ... hasta 8 carriles).
   * **Descansos**: Cuando hay más pilotos que carriles, los pilotos se turnan para descansar de manera cíclica y equilibrada.
   * **Ideal para**: Carreras de club competitivas y campeonatos oficiales donde cada piloto debe competir en todos los carriles.

2. **Friendly Round Robin (`FriendlyRoundRobin`)**:
   * **Cómo funciona**: Un formato Round Robin social para carreras con más pilotos que carriles. Invierte el orden de los pilotos en descanso para evitar pausas consecutivas y enfrentamientos repetitivos contra los mismos rivales.
   * **Ideal para**: Carreras informales, eventos sociales y grupos con diferentes niveles de habilidad.

3. **European Round Robin (`EuropeanRoundRobin`)**:
   * **Cómo funciona**: Rotación escalonada según las reglas de clubes europeos de slot. Los pilotos alternan entre carriles impares en orden ascendente y carriles pares en orden descendente (ej., 1 → 3 → 4 → 2 en 4 carriles; 1 → 3 → 5 → 6 → 4 → 2 en 6 carriles).
   * **Ideal para**: Transiciones suaves entre carriles interiores, exteriores y centrales.

4. **Single Heat (`SingleHeat`)**:
   * **Cómo funciona**: Formato de manga única (sprint/eliminatoria). Los pilotos se reparten equitativamente entre las mangas y cada piloto compite en **exactamente una** manga.
   * **Ideal para**: Sprints rápidos, rondas preliminares y finales de muerte súbita.

5. **Single Heat Solo (`SingleHeatSolo`)**:
   * **Cómo funciona**: Contrarreloj individual o sesión de clasificación. Se genera una manga por piloto en un carril específico (**Solo Lane Index**). Los demás carriles permanecen vacíos.
   * **Ideal para**: Clasificación en carril único, pruebas de velocidad máxima y puesta a punto de coches.

6. **Single Heat Solo - All Lanes (`SingleHeatSoloAllLanes`)**:
   * **Cómo funciona**: Entrenamiento individual donde el piloto está asignado a **todos los carriles simultáneamente**. Las vueltas se registran en cualquier sensor por el que pase el coche.
   * **Ideal para**: Práctica libre, calibración de sensores y pruebas de pista.

7. **Single Heat Solo - All Lanes Accumulate (`SingleHeatSoloAllLanesAccumulate`)**:
   * **Cómo funciona**: Igual que *Single Heat Solo - All Lanes*, pero las vueltas y tiempos se acumulan progresivamente a lo largo de varias tandas.
   * **Ideal para**: Desafíos de resistencia individuales y contrarreloj acumulativa.

8. **Secuencia Personalizada (Round Robin) (`CustomRoundRobin`)**:
   * **Cómo funciona**: Rotación cíclica que sigue un orden físico de carriles específico (p. ej. 1 → 3 → 2 → 4) con soporte para descansos programados (`0`) destinados a comisarios.
   * **Editor**: Constructor visual interactivo para reordenar pistas, con guardado y carga de ajustes predefinidos.
   * **Ideal para**: Clubes con progresiones de carril atípicas o turnos de comisarios obligatorios.

9. **Matriz Personalizada (Tabla de Participantes) (`Custom`)**:
   * **Cómo funciona**: Emplea tablas preconfiguradas (como normativas USRA, ISRA o de club) con asignaciones exactas manga a manga según el número de pilotos presentes.
   * **Editor**: Selección de tablas coincidentes con el número de carriles y acceso al diseñador de matrices en Rotaciones Personalizadas.
   * **Ideal para**: Campeonatos oficiales con normativas estrictas de parrilla.

---

## 2. Tiempo y Vueltas (`Pestaña 2`)

Configura cómo finalizan las mangas, la gestión del corte de corriente y el cálculo de la clasificación de cada manga.

### Método de Finalización de Manga
* 🏁 **Por Vueltas (`Lap`)**: La manga finaliza cuando un piloto completa el número de vueltas establecido.
* ⏱ **Por Tiempo (`Timed`)**: La manga dura una cuenta atrás fija en segundos.

### Valor de Finalización (Vueltas / Duración)
* **Número de Vueltas** (Por Vueltas): Vueltas requeridas para terminar la manga (p. ej., `15` vueltas).
* **Duración de Carrera** (Por Tiempo): Tiempo total en segundos (p. ej., `180` segundos = 3 minutos). El editor muestra el tiempo formateado en minutos y segundos en tiempo real.

### Vueltas Fraccionarias Finales (Fractional Last Laps)
Controla cómo se puntúan las vueltas incompletas y si los pilotos rezagados pueden terminar su vuelta en curso al finalizar la manga. Utiliza el sistema unificado de 3 interruptores de Lap Counter:

* **Vueltas Fraccionarias Finales** (Interruptor):
  - **DESACTIVADO**: Vueltas fraccionarias desactivadas. Solo cuentan las vueltas completas terminadas antes del corte. La corriente de la pista se corta inmediatamente en todos los carriles.
  - **ACTIVADO**: Las vueltas incompletas se computan como fracciones decimales (0..99 centésimas de vuelta).
* **Cálculo Automático** (Interruptor, visible si Vueltas Fraccionarias está ACTIVADO):
  - **DESACTIVADO (Entrada Manual)**: La corriente se corta inmediatamente al final de la manga. Se abre un diálogo con botones `-10 / -1 / +1 / +10` (0..99) en todas las pantallas de Race Director y Lap Counter para que los comisarios ingresen las posiciones observadas.
  - **ACTIVADO (Automático)**: El sistema calcula automáticamente las fracciones a partir de los datos de cronometraje.
* **Permitir Terminar (Allow Finish)** (Interruptor, visible si Cálculo Automático está ACTIVADO):
  - **DESACTIVADO (Corte Inmediato)**: La corriente se corta de inmediato. Las fracciones se estiman a partir del tiempo activo y la vuelta media.
  - **ACTIVADO (Completar Vuelta en Curso)**: La corriente permanece activa bajo la bandera a cuadros hasta que cada coche cruza la meta una vez más para calcular su fracción exacta.

### Clasificación de Manga y Desempates
* **Método de Clasificación de Manga**: Criterio para ordenar a los pilotos dentro de una manga:
  * `LAP_COUNT`: Por número de vueltas completadas (de mayor a menor).
  * `FASTEST_LAP`: Por la mejor vuelta rápida registrada en la manga (de menor a mayor tiempo).
  * `TOTAL_TIME`: Por tiempo total acumulado de carrera.
* **Desempate de Manga**: En caso de empate en el criterio principal:
  * `FASTEST_LAP_TIME`: Desempata la vuelta individual más rápida.
  * `MEDIAN_LAP_TIME`: Desempata la vuelta mediana (inmune a salidas de pista aisladas).
  * `AVERAGE_LAP_TIME`: Desempata la media de tiempos de vuelta de la manga.

---

## 3. Puntuación y Reglas (`Pestaña 3`)

Configura el cálculo de la clasificación general de la carrera, mangas descartadas y reglas de cronometraje de hardware.

### Clasificación General
* **Método de Clasificación General**: Determina cómo se combinan los resultados de todas las mangas para la clasificación final de la carrera:
  * `LAP_COUNT`: Suma total de vueltas de todas las mangas.
  * `FASTEST_LAP`: Vuelta más rápida registrada a lo largo de toda la carrera.
  * `TOTAL_TIME`: Tiempo total acumulado de carrera.
  * `AVERAGE_LAP`: Promedio general de tiempos de vuelta en mangas computadas.
* **Desempate General**: Regla de desempate para la clasificación final (`FASTEST_LAP_TIME`, `MEDIAN_LAP_TIME` o `AVERAGE_LAP_TIME`).
* **Mangas Descartadas (Dropped Heats)**: Número de peores mangas que se descartan para cada piloto al calcular la clasificación general final (p. ej., `1` peor manga eliminada).

### Reglas de Cronometraje y Cuenta Atrás (Segundos)
* **Vuelta Mínima (s)**: Filtro de rebote de sensor (p. ej., `2,0` s). Cualquier detección más rápida que este umbral se descarta por considerarse ruido eléctrico o reflejo óptico.
* **Tiempo de Salida (s)**: Duración de la cuenta atrás en segundos desde que se pulsa Iniciar hasta la bandera verde (p. ej., `5,0` s).
* **Aleatorizador de Salida (s)**: Variación aleatoria máxima sumada a la cuenta atrás (p. ej., `2,0` s) para evitar salidas anticipadas.
* **Tiempo de Reanudación (s)**: Cuenta atrás al reanudar la carrera tras una interrupción o pausa (p. ej., `3,0` s).
* **Aleatorizador de Reanudación (s)**: Variación aleatoria máxima en la reanudación.
* **Pase Automático (Auto Advance) (s)**: Tiempo de descanso entre mangas. Si es mayor que `0`, el sistema avanza automáticamente a la siguiente manga e inicia la salida cuando expira el descanso.

### Simulación de combustible y paradas en boxes
Simula el consumo de combustible y las paradas en boxes para carreras analógicas.
* **Activar simulación de combustible**: Activa o desactiva la simulación de combustible en la carrera.
* **Capacidad del tanque (unidades)**: Unidades máximas de combustible que puede cargar el coche (predeterminado: `100.0`).
* **Tiempo de vuelta de ref. (s)**: Duración de vuelta de referencia en la que se consume la tasa de referencia (predeterminado: `6.0`).
* **Consumo de vuelta de ref. (unidades)**: Unidades de combustible consumidas en una vuelta de referencia (predeterminado: `4.0`). Las vueltas más rápidas consumen más combustible.
* **Reserva mínima en boxes (unidades)**: Nivel máximo de combustible que permite entrar a boxes (predeterminado: `25.0`). El coche no puede repostar si supera este valor.
* **Tiempo mínimo de parada en boxes (s)**: Duración mínima de vuelta para registrar una parada en boxes (predeterminado: `10.0`).
* **Tiempo máximo de parada en boxes (s)**: Duración de vuelta que otorga una recarga completa al 100 % (predeterminado: `16.0`). Tiempos superiores se consideran salidas de pista y no añaden combustible.
* **Detección por cámara**: En pistas con cámara Lap Counter, las paradas en boxes se detectan automáticamente cuando el tiempo de vuelta cae en el intervalo de boxes. Durante la parada en boxes, las pantallas de combustible muestran el repostaje en tiempo real. Consulte la guía **Combustible y Paradas**.

