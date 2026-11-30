# 🏎️ Setup y Editor de Pistas (`Setup -> Pistas`)

Administra configuraciones de pistas físicas de slot, estilos visuales de carriles e interfaces de hardware.

---

## 📱 Diseño Adaptable
* **Escritorio y Horizontal Panorámico (≥ 720dp)**: Vista maestro-detalle con lista de pistas a la izquierda y resumen de carriles/hardware a la derecha.
* **Móvil en Vertical y Compacto (< 720dp)**: Tarjetas de pista desplazables. Toca una tarjeta para ver detalles o abrir el editor.

---

## 🛠️ Controles de Setup de Pistas
* **`+ Agregar Pista`**: Crear una nueva configuración de pista.
* **`Editar Pista`**: Abrir la pista seleccionada en el Editor de Pistas.
* **`Eliminar Pista`**: Eliminar permanentemente la pista de la base de datos.

---

## 🎨 Características del Editor de Pistas
* **Propiedades**: Nombre, resolución de secciones de pista (predeterminado: 100).
* **Diseñador de Carriles**: `+ Agregar Carril` y `Eliminar` (configura de 1 a 8 carriles físicos), Reordenar (`▲` / `▼`), colores personalizados de fondo/texto, longitudes de carril.
* **Valores Predeterminados de Vueltas Fraccionarias**:
  - Configura los valores por defecto de la pista (**Vueltas Fraccionarias Finales**, **Cálculo Automático**, **Permitir Terminar**).
  - Al guardar, estos ajustes se cargan automáticamente en las cámaras de **Gepetto Lap Counter** conectadas mediante `UPDATE_TRACK`.
* **Interfaz de Cronometraje por Cámara**:
  - **`+ Cámara Gepetto`**: Configurar cámaras ópticas de alta velocidad por WebSocket para la cámara conectada de **Gepetto Slot Car Lap Counter**.
* **Barra de Acciones**: `Guardar Pista`, `Guardar Como Nuevo (Copia)`, `Deshacer`, `Rehacer`, `Cancelar`.
