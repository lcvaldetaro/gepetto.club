# 📖 Glosario y Términos

Explicación de los conceptos clave y la jerarquía utilizada en **Gepetto Race Director**:

---

## ⏱️ Manga (Heat)
Una **Manga** es un segmento individual de tiempo o vueltas de una carrera.
* **Funcionamiento**: Un grupo de pilotos (uno por carril) compite simultáneamente durante un número determinado de vueltas o tiempo.
* **Rotación**: Al finalizar la manga, los pilotos cambian de carril o rotan antes de la siguiente manga.

---

## 🏁 Carrera (Race)
Una **Carrera** es la competición completa ejecutada bajo un formato de reglas específico.
* **Composición**: Una Carrera se compone de una serie de **Mangas**.
* **Puntuación**: La aplicación acumula vueltas y tiempos de todas las mangas para determinar la clasificación final.

---

## 🏆 Evento (Event)
Un **Evento** es un paquete que agrupa **múltiples Carreras** consecutivas en una misma jornada (ej. *Clasificación* ➔ *Carrera Sprint* ➔ *Carrera Principal*).

---

## 📅 Campeonato
Una **Campeonato** es un campeonato de liga a largo plazo que registra puntos a lo largo de varias jornadas (incluyendo reglas de descarte de puntos).

---

## 🏎️ Carril y Pista
* **Carril (Lane)**: Una ranura física de la pista identificada por un número (1–8) y código de color.
* **Pista (Track)**: El diseño físico de la pista (número de carriles y sectores).

---

## 👥 Piloto y Equipo
* **Piloto**: Perfil individual de competidor (Nombre).
* **Equipo**: Agrupación de pilotos para carreras por equipos o relevos.

---

## 🔄 Estilo de Rotación
Regla que determina cómo rotan los pilotos por los carriles (ej. *Round Robin*, *European Round Robin*).

---

## 🎮 Modo Demo
Modo simulado donde el servidor genera vueltas ficticias automáticamente para probar reglas sin hardware de sensores.

---

## 🏁 Vueltas Fraccionarias Finales y Permitir Terminar
* **Vueltas Fraccionarias Finales**: Reglas para puntuar vueltas incompletas al finalizar una manga, midiendo el avance en centésimas de vuelta (0..99).
* **Cálculo Automático**: Estima automáticamente las fracciones a partir de los tiempos (ACTIVADO) o abre un diálogo manual para ingresar las posiciones observadas (DESACTIVADO).
* **Permitir Terminar**: Mantiene la corriente activa bajo bandera a cuadros para que los coches completen su última vuelta (ACTIVADO) o corta la corriente de inmediato (DESACTIVADO).
