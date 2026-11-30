# 🏁 Pantalla de Dirección de Carrera

La pantalla de **Dirección de Carrera** se accede seleccionando **Dirección de Carrera** desde la pantalla de **Inicio** (a través del menú superior en Desktop o la barra de navegación en móviles/tablets). Es la cabina central donde defines los pilotos participantes, configuras las reglas de carrera, seleccionas la pista e inicializas las sesiones.

---

## 📱 Diseños Adaptables entre Dispositivos

Race Director adapta su diseño automáticamente según el tamaño y orientación de la pantalla:

* **Escritorio y Modo Horizontal Panorámico (≥ 720dp)**:
  - Muestra un diseño de **2 columnas lado a lado**:
    - **Columna Izquierda**: **Pilotos de Carreras** (Grupo de pilotos y controles de plantilla).
    - **Columna Derecha**: **Configurador de Sesión de Carrera** (Campeonato, formato Carrera/Evento, Pista, Modo Demo e Inicialización).
* **Móvil en Vertical y Pantallas Compactas (< 720dp)**:
  - Muestra un diseño intuitivo **por Pestañas (Tabs)**:
    - Pestaña **🏁 Control de Carrera**: Configuración de base de datos, campeonato, formato de carrera, pista y modo demo.
    - Pestaña **👥 Pilotos de Carreras (N)**: Búsqueda, adición, descanso y mezcla de pilotos. Incluye el botón de acceso rápido: **"Listo, ir a Configuración de Carrera 🏁"**.

---

## 👥 1. Pilotos de Carreras (Grupo de Pilotos)

Gestiona la lista de pilotos para la sesión:
* **Participantes Seleccionados**: Pilotos programados para competir.
* **Pilotos Disponibles**: Pilotos registrados en la base de datos actualmente en reserva.

### Controles:
* **Botón `+`**: Añade un piloto disponible a los **Participantes Seleccionados**.
* **Botón `−`**: Retira a un piloto y lo devuelve a **Pilotos Disponibles**.
* **Agregar Todos**: Mueve inmediatamente a todos los pilotos a la lista de participantes.
* **Eliminar Todos**: Envía a todos los participantes de vuelta a la reserva.
* **Aleatorio**: Mezcla aleatoriamente el orden de los participantes. **Importante**: Los cronogramas de mangas se generan en el orden exacto de esta lista. Mezclarlos evita que los mismos pilotos compitan siempre en mangas consecutivas.
* **Barra de Búsqueda**: Filtrado rápido por nombre.

---

## ⚙️ 2. Configurador de Sesión de Carrera

1. **Selector de Base de Datos Activa** *(Solo Administrador)*: Cambia directamente entre instancias de bases de datos.
2. **Selección de Campeonato**: Vincula los puntajes a una liga o selecciona **Ninguno (Independiente)**.
3. **Modo Carrera o Evento**: Alterna entre formatos de **`Carrera`** individual o paquetes de torneos de **`Evento`**.
4. **Selección de Pista**: Elige la pista deseada. Muestra un icono de cámara (📷) cuando tiene cámaras ópticas asignadas.
5. **Casilla Habilitar Modo Demo**: Simula tiempos de vuelta por software para pruebas fuera de línea.
6. **Botón 🏁 Inicializar Sesión de Carrera**: Inicializa la sesión en el servidor y redirige al panel en vivo.
