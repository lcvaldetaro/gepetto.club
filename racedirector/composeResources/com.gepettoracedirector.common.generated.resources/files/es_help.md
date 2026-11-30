# Guía del Usuario de Gepetto Race Director

Bienvenido a **Gepetto Race Director**, un completo sistema de gestión de carreras diseñado para entusiastas del slot car. La aplicación se integra a la perfección con el sistema de cronometraje por cámara de **Gepetto Slot Car Lap Counter** y el motor de servidor en segundo plano para proporcionar telemetría en tiempo real, programación de mangas, gestión de pilotos, clasificaciones de campeonatos e historial de carreras.

---

## 📷 Uso de la Cámara Gepetto con Race Director

**Gepetto Race Director** gestiona las sesiones de carrera junto con la app de cronometraje óptico **Gepetto Slot Car Lap Counter**:
* **Configuración de la Cámara**: Coloque el dispositivo con la app Lap Counter (smartphone o PC con webcam USB) en un puente sobre la línea de meta.
* **Red**: Asegúrese de que ambos dispositivos estén conectados a la **misma red Wi-Fi local** (si ambos se ejecutan en PC, pueden funcionar en el mismo PC).
* **Configuración de Pista**: La pista predeterminada en Race Director ya viene preconfigurada (plug-and-play). Para pistas personalizadas, vaya a **Configuración -> Pistas** y agregue **`+ Cámara Gepetto`** en Interfaz de Cronometraje por Cámara.
* **Verificar Conexión**:
  1. Desde la pantalla de **Inicio**, selecciona **Dirección de Carrera**, elige tu pista y haz clic en **🏁 Iniciar Sesión de Carrera**.
  2. En la pantalla de **Carrera Activa**, compruebe el **Distintivo de Estado de la Cámara** en verde en la barra superior.
  3. Presione **`📷 SNAP`** para capturar una imagen de calibración y verificar la comunicación bidireccional.
* **Sincronización**: Al iniciar una manga se sincronizan la cuenta atrás y el cronometraje óptico en tiempo real.

---

## 🚀 Inicio Rápido: Iniciando tu Primera Carrera

1. **Verificar el Estado del Servidor**: Asegúrate de que el indicador en la esquina superior derecha muestre `SERVER ONLINE`.
2. **Agregar Datos de Configuración**: Registra pilotos en **Configuración -> Pilotos**, crea una pista en **Configuración -> Pistas** y define un formato en **Configuración -> Carreras**.
3. **Configurar la Dirección de Carrera**: Desde la pantalla de **Inicio**, selecciona **Dirección de Carrera** y define tus pilotos participantes, la pista y el formato de carrera.
4. **Conectar la Cámara Gepetto (Para Carreras Reales)**: La **Cámara Gepetto** en el **Lap Counter** debe estar en la misma red que el **Race Director**, y la pantalla de la cámara en él debe estar abierta antes de iniciar una carrera real. (Por supuesto, si es solo una demostración, esto no es necesario).
5. **Inicializar y Comenzar la Carrera**: Haz clic en **🏁 Inicializar Sesión de Carrera** y presiona **▶️ Iniciar** en la pantalla de **Carrera Activa**.

---

## 🏁 Pantalla de Dirección de Carrera

La pantalla de **Dirección de Carrera** se accede seleccionando **Dirección de Carrera** desde la pantalla de **Inicio**.

### 📱 Diseños Adaptables
* **Escritorio y Horizontal Panorámico (≥ 720dp)**: Diseño de 2 columnas (**Pilotos de Carreras** a la izquierda, **Configurador de Sesión** a la derecha).
* **Móvil en Vertical y Compacto (< 720dp)**: Diseño con pestañas (**🏁 Control de Carrera** y **👥 Pilotos de Carreras (N)** con botón de acceso rápido `"Listo, ir a Configuración de Carrera 🏁"`).

### 1. Pilotos de Carreras (Grupo de Pilotos)
* **`+` / `−`**: Mueve pilotos entre la lista de participantes y la reserva.
* **Agregar Todos / Eliminar Todos**: Gestión rápida de la plantilla.
* **Aleatorio**: Mezcla la lista para asegurar rotaciones equilibradas.
* **Barra de Búsqueda**: Filtrado instantáneo de pilotos.

### 2. Configurador de Sesión de Carrera
* **Selector de Base de Datos Activa** *(Solo Administrador)*.
* **Selección de Campeonato**: Puntos vinculados a una liga o **Ninguno (Independiente)**.
* **Modo Carrera o Evento**: Alterna entre carreras individuales (`Carrera`) o torneos (`Evento`).
* **Selección de Pista**: Con indicador de cámaras ópticas (📷).
* **Habilitar Modo Demo**: Simulación de telemetría por software.
* **🏁 Inicializar Sesión de Carrera**: Inicializa la carrera y redirige al panel en vivo.

---

## ⏱️ Carrera Activa: Cronometraje de Manga en Vivo y Clasificación (`Carrera Activa`)

### 📱 Diseños Adaptables del Panel
* **Escritorio y Horizontal Panorámico (≥ 720dp)**: Tabla de telemetría completa a la izquierda, columna escalada a la derecha (bandera, contador de mangas, tabla de posiciones, récords y siguiente manga).
* **Móvil en Vertical y Compacto (< 720dp)**: Barra superior con menú de exportación, estado de bandera y manga, barra de herramientas de acción y tarjetas de carril desplazables.

### 🕹️ Barra de Herramientas de Acción
* **`📷 SNAP`** / **`🛑 STOP`**: Captura o desconexión de cámara óptica.
* **`▶️ Iniciar` / `⏸️ Pausa` / `▶️ Reanudar`**: Inicia cuenta regresiva, pausa o reanuda la carrera.
* **`⏩ Siguiente Manga`**: Avanza a la siguiente manga programada.
* **`🔄 Reiniciar Manga`**: Reinicia el cronómetro y las vueltas a cero.
* **`⏭️ Saltar Manga`**: Concluye la manga inmediatamente sin registrar más vueltas.
* **`⏳ Posponer Manga`**: Mueve la manga al final del cronograma.
* **`🏁 Finalizar Carrera`**: Concluye la carrera y guarda los resultados finales.

### Menú de 3 Puntos (Exportar)
* **Guardar Carrera**, **Exportar a CSV**, **Exportar a Excel**, **Exportar a PDF**.

---

## 🏆 Tabla de Posiciones en Vivo (`ActiveLeaderboardView`)
* **Vertical**: 1 piloto por fila con métricas detalladas.
* **Horizontal**: 2 pilotos por fila en cuadrícula.
* **Vista Compacta** vs. **Vista Pantalla Grande**.
* Medallas de podio, colores de carril, vueltas, diferencias, promedios, medianas e indicadores de combustible.

---

## 🏎️ Cronometraje Individual de Carril (`ActiveLaneView`)
* **Banner Principal**: Nombre, posición en vivo, vueltas y diferencias.
* **Tarjetas de Tiempo (1 fila con 4 valores)**: **ÚLTIMA VUELTA**, **MEJOR VUELTA**, **PROMEDIO**, **CONSISTENCIA**.
* **Estado de Combustible**, **Tabla de Vueltas con Gráfico Sparkline**, **Comparación de Récords** y **Paginador de Carriles (`[L1]`, `[L2]`, ...)**.
* Durante una parada en boxes, el indicador de combustible se vuelve cian, muestra **PIT** y el nivel de combustible aumenta en tiempo real.

---

## 👤 Setup de Pilotos (`Setup -> Pilotos`)
Crea y gestiona perfiles de pilotos.

---

## 🏎️ Setup y Editor de Pistas (`Setup -> Pistas`)
Configura trazados de pista de 1 a 8 carriles, colores, longitudes y cronometraje óptico por cámara Gepetto.

---

## 🏁 Setup de Carreras (`Setup -> Carreras`)
Estilos de rotación: Round Robin, Friendly Round Robin, European Round Robin, Single Heat, Single Heat Solo, Single Heat Solo All Lanes, Single Heat Solo All Lanes Accumulate.

---

## 👥 Opciones Adicionales de Setup (`Setup -> Equipos`, `Setup -> Eventos`, `Setup -> Campeonatos`)
Administra equipos, eventos multietapa y campeonatos con reglas de descarte de puntos.

---

## 🔍 Búsqueda en Base de Datos (`Historial -> Buscar`)
Búsqueda en tiempo real de pilotos, pistas, carreras, eventos, campeonatos y equipos.

---

## 🏁 Historial de Carreras (`Historial -> Historial de Carreras`)
Archivo cronológico de todas las carreras completadas con telemetría detallada y exportación CSV.

---

## 🛡️ Setup de Usuarios (`Setup -> Usuarios`)
Gestión de cuentas y roles de acceso (**Administrador**, **Director**, **Ninguno**).

---

## ⚙️ Configuración del Sistema (`Configuración`)
Temas visuales (Claro/Oscuro/Sistema), selector de idioma, servidor integrado (estación principal vs. pantalla secundaria, puerto 8077, servicio racedirector para pantallas de público y televisores Billboard de Lap Counter) y zona de peligro (solo Admin) para gestión de base de datos (exportación/importación .zip y restablecimiento).
