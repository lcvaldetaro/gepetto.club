# ⏱️ Carrera Activa: Cronometraje de Manga en Vivo y Clasificación (Leaderboard)

La pantalla de **Carrera Activa** es el centro de control principal con **Cronometraje de Manga en Vivo (Heat Live Timing)** y la **Clasificación (Leaderboard)**:

---

## 📱 Panel de Cronometraje de Manga en Vivo

* **Escritorio y Paisaje Amplio (≥ 720dp)**:
  - **Área Izquierda (Expandida)**: **Tabla de Cronometraje de Manga en Vivo** con métricas de carril (número, color, piloto, vueltas, mejor vuelta, última vuelta, tiempo total e indicador y porcentaje de combustible en vivo cuando la simulación de combustible está activa). Al tocar una fila se abre el **Cronometraje Individual de Carril** (`ActiveLaneView`).
  - **Área Derecha (Columna)**:
    1. **Panel de Bandera**: Bandera animada (`GREEN`, `YELLOW`, `RED`, `WHITE`, `FINISH`).
    2. **Contador de Mangas**: Progreso de la manga (`HEAT X OF Y`).
    3. **Clasificación Vertical**: Resumen en vivo con el porcentaje de combustible de cada piloto cuando la simulación está activa. Al tocarlo se abre la **Clasificación Completa** (`ActiveLeaderboardView`).
    4. **Panel de Récords**: Mejor vuelta histórica, mejor puntuación, récord de carrera y récord de manga.
    5. **Vista Previa de Próxima Manga**: Pilotos y carriles de la siguiente manga.
* **Móvil Vertical y Compacto (< 720dp)**:
  - **Barra Superior**: Nombre de carrera, estado, menú de 3 puntos y botón **"Tocar para Clasificación Completa ↗"**.
  - **Fila de Estado**: Bandera y contador de manga en paralelo.
  - **Barra de Acciones**: Botones de control de carrera.
  - **Tarjetas de Cronometraje de Manga**: Tarjetas por carril deslizables con indicador y porcentaje de combustible cuando la simulación está activa.

---

## 🕹️ Controles de la Barra de Herramientas

* **`📷 SNAP`** *(con Cámara Gepetto conectada)*: Captura una imagen de referencia para calibración.
* **`🛑 STOP`** *(con Cámara Gepetto conectada)*: Durante el periodo de permitir terminar, el botón **Parar (Cámara)** concluye la manga inmediatamente y otorga una fracción de `0` a los coches rezagados que aún no hayan cruzado la meta. En otros estados, detiene el procesamiento óptico.
* **`▶️ Iniciar` / `⏸️ Pausar` / `▶️ Reanudar`**:
  - `Iniciar`: Inicia la cuenta regresiva para la manga actual.
  - `Pausar`: Pausa el cronómetro y activa la bandera amarilla sin enviar la orden de parada a la cámara (permitiendo que continúen las secuencias de finalización en la cámara).
  - `Reanudar`: Reanuda una manga pausada.
* **`⏩ Siguiente Manga`**: Finaliza la manga actual y avanza a la siguiente.
* **`🔄 Reiniciar Manga`**: Reinicia tiempo y vueltas de la manga a cero.
* **`⏭️ Omitir Manga`**: Finaliza la manga sin registrar más vueltas.
* **`⏳ Posponer Manga`**: Traslada la manga al final del calendario.
* **`🏁 Finalizar Carrera`**: Concluye la carrera completa y abre los resultados finales.

### Diálogo Manual de Vueltas Fraccionadas
Cuando `NoneManualSegments` está activo, se abre automáticamente una ventana emergente al concluir la manga en todas las pantallas de Race Director y en la cámara. Los comisarios ajustan los porcentajes (0..99) usando botones paso a paso `-10 / -1 / +1 / +10`. El primer envío desde cualquier cliente o cámara resuelve la manga.

---

## 🏆 Clasificación / Leaderboard (`ActiveLeaderboardView`)

* **Diseños**:
  - **Vertical**: 1 piloto por fila con métricas completas.
  - **Horizontal**: 2 pilotos por fila en cuadrícula de tarjetas.
* **Modos de Visualización**:
  - **Vista Compacta**: Mayor densidad de pilotos en pantalla.
  - **Vista de Tarjetas**: Tarjetas amplias de alto contraste para pantallas de boxes.

---

## 🏎️ Cronometraje Individual de Carril (`ActiveLaneView`)

Al tocar una fila o tarjeta de carril se abre la vista de **Cronometraje Individual de Carril**:
* **Panel de Rendimiento**: Nombre, equipo, color de carril, posición y diferencias.
* **Métricas**: Última vuelta, mejor vuelta, promedio y regularidad.
* **Combustible**: Nivel de combustible y consumo en tiempo real. Durante una parada en boxes, la tarjeta de combustible se vuelve cian, muestra **PIT** y el nivel de combustible aumenta en tiempo real.
* **Tabla de Vueltas & Gráfico**: Tabla cronológica de tiempos con gráfico de tendencia.

> **📱 Android — Archivos Exportados:**
> Todos los archivos exportados se guardan directamente en la carpeta **Descargas** de su dispositivo:
> - CSV: `{NombreCarrera}_export.csv`
> - Excel: `{NombreCarrera}_export.xlsx`
> - Informe: `{NombreCarrera}_report.html`
