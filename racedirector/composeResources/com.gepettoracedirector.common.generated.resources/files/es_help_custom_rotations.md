# 🔄 Rotaciones Personalizadas y Secuencias de Pistas (`Setup -> Rotaciones Personalizadas`)

Race Director proporciona un sistema flexible para configurar programas de carreras, secuencias de carriles y tablas según el número de pilotos para pistas de 1 a 8 carriles.

Acceda mediante la barra de menú en **Setup -> Rotaciones Personalizadas** (directamente después de *Carreras*) o en el **Centro de Gestión**.

---

## 1. Diferenciación de los Dos Tipos de Rotación Personalizada

| Tipo | Distintivo | Descripción | Uso en Carrera |
|---|---|---|---|
| **Tabla Matricial** | `[ Matrix Table ]` | Tabla de consulta con asignaciones exactas por manga para diferentes números de pilotos (p. ej. USRA). | **Matriz Personalizada (Tabla de Pilotos)** |
| **Secuencia** | `[ Sequence ]` | Secuencia cíclica de pistas físicas (p. ej. 1 → 3 → 2 → 4) y mangas de descanso. | **Secuencia Personalizada (Round Robin)** |

---

## 2. Secuencias Personalizadas (`CustomRoundRobin`)
* Los pilotos avanzan cíclicamente por el orden de pistas establecido.
* **Descansos (Pista 0)**: Permite programar mangas de descanso para comisarios o mantenimiento (p. ej. `[1, 2, Descanso, 3, 4, Descanso]`).
* Editor visual interactivo con botones `+ Pista`, `+ Descanso`, reordenación (`◀`, `▶`) y eliminación (`✕`).

---

## 3. Tablas Matriciales Personalizadas (`Custom`)
* Pestañas independientes para cada cantidad de participantes (4, 5, 6, 8 pilotos).
* Filas por manga y columnas por pista con botón de eliminación `(✕)`.
* **Análisis de Equidad en Tiempo Real**: Notifica si la rotación es Equilibrada o Desequilibrada.
* **Generadores de Línea Base**: Generación rápida de matrices Round Robin Estándar y Europeas.

---

## 4. Creación y Plantillas
* Botón **`+ Nuevo`**: Permite elegir entre Tabla Matricial y Secuencia.
* Filtros por tipo y número de pistas.
* Plantillas protegidas (`[ Predeterminado ]`) con guardado automático de copias personalizadas. Disponibles automáticamente al actualizar la aplicación.
