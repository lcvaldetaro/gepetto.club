# Gepetto Race Director

**Gepetto Race Director** es la aplicación compañera oficial de **Gepetto Slot Car Lap Counter**, diseñada para aficionados y clubes de slot que necesitan un Sistema de Gestión de Carreras (RMS) completo y avanzado.

Mientras que Gepetto Slot Car Lap Counter se encarga del conteo óptico de vueltas y cronometraje mediante la cámara de un dispositivo o un PC con webcam USB, **Race Director** eleva la experiencia organizando mangas, listas de pilotos, campeonatos por puntos, telemetría en tiempo real y pantallas para el público en múltiples dispositivos.

---

## 🏎️ Características Principales

* **Aplicación Compañera de Gepetto Lap Counter**:
  Conexión directa con el sistema de cronometraje óptico **Gepetto Slot Car Lap Counter** mediante WebSockets de alta velocidad para recibir pulsos de paso en tiempo real.
* **Integración con Billboard en TV**:
  Cuando **Gepetto Lap Counter** se ejecuta en un televisor, su función **Billboard** puede conectarse a Race Director para mostrar en vivo la **Clasificación (Leaderboard)** y los tiempos en directo de la manga (**Heat Live Timing**).
* **Formatos de Carrera y Rotaciones de Mangas**:
  Soporta múltiples modalidades como **Round Robin**, **Friendly Round Robin** (turnos de descanso equilibrados), **European Round Robin** (alternancia de carriles pares/impares), **Mangas Individuales** y **Contrarreloj Solo**.
* **Telemetría en Tiempo Real y Paneles en Vivo**:
  Tiempos por carril en directo, conteo de vueltas automático, cálculo de distancias con el líder, vueltas rápidas destacadas y gráficas de ritmo.
* **Pantallas de Clasificación y Live Timing**:
  Paneles de información adaptativos de alto contraste diseñados para monitores de boxes y televisores.
* **Configuración de Pistas**:
  Diseñador de pistas multicarril (1 a 8 carriles) con colores personalizados, longitudes por carril y calibración por sectores.
* **Gestión de Pilotos, Equipos y Campeonatos**:
  Perfiles de pilotos, formación de equipos de relevos para carreras de resistencia y ligas completas con reglas de descarte.
* **Historial, Análisis y Exportación**:
  Archivo cronológico de carreras finalizadas con desglose vuelta a vuelta y exportación a **CSV**, **Excel (.xlsx)** e informes **PDF**.
* **Multilingüe y Multiplataforma**:
  Disponible para macOS, Windows, Linux y Android, totalmente traducido a 6 idiomas.

---

## 🌐 Arquitectura y Ecosistema

Gepetto Race Director cuenta con una **Arquitectura Cliente-Servidor**:
* **Motor de Servidor**: Administra el estado de la carrera, tiempos, rotaciones de mangas y base de datos.
* **Interfaz de Cliente**: Interfaz moderna Compose Multiplatform ejecutable en local o a través de Wi-Fi en varios dispositivos.
* **Integración con Lap Counter y Billboard TV**: Se sincroniza con la cámara **Gepetto Slot Car Lap Counter** (en móvil, tablet o PC con webcam USB). Cuando se utiliza en un televisor, el **Billboard** de Lap Counter se conecta a Race Director para proyectar la **Clasificación (Leaderboard)** y el **Heat Live Timing** en tiempo real.

---

## 📖 Ayuda y Documentación

Para guías detalladas y tutoriales de inicio rápido, abra el manual integrado desde **Ayuda -> Guía del Usuario** en el menú principal.
