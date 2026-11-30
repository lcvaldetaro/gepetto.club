# Vueltas Finales Fraccionadas: Puntuación Precisa para Todos los Pilotos

En las carreras tradicionales de slot cars, cuando el ganador cruza la línea de meta o expira el tiempo de la manga, la manga finaliza inmediatamente. En ese instante, los demás pilotos suelen estar a mitad de su vuelta. Al final de una manga por tiempo, el líder también suele estar a mitad de su vuelta. Sin vueltas fraccionadas, no reciben crédito alguno por esa vuelta incompleta.

La función **Vueltas Finales Fraccionadas** soluciona esto calculando o registrando la porción incompleta de la última vuelta de cada coche elegible como un porcentaje (del 0% al 99% en incrementos del 1% como centésimas de vuelta), otorgando totales de vueltas efectivos como **9.58 vueltas** o **9.5 vueltas**.

Los coches elegibles son los coches de los carriles activos:
* **Manga por Vueltas**: Todos los coches, excepto el ganador. El ganador completó todas las vueltas de la manga.
* **Manga por Tiempo**: Todos los coches, incluido el líder.

---

## ⚙️ Opciones de Configuración de la Pista

Puede configurar las vueltas fraccionadas en la **Configuración de la Pista**. Tres opciones funcionan juntas en una jerarquía dependiente:

1. **Vueltas Finales Fraccionadas** (Predeterminado: **DESACTIVADO**)
   * El interruptor principal de la función.
   * Cuando está **DESACTIVADO**, se utiliza el recuento tradicional de vueltas enteras, tal como antes. Las dos opciones inferiores permanecen deshabilitadas y atenuadas.
   * Cuando está **ACTIVADO**, las vueltas fraccionadas se aplican a todos los coches elegibles.

2. **Cálculo Automático** (Predeterminado: **DESACTIVADO**)
   * *Habilitado solo cuando Vueltas Finales Fraccionadas está ACTIVADO.*
   * Cuando está **ACTIVADO**, Lap Counter calcula automáticamente el porcentaje de vuelta fraccionaria para cada coche elegible basándose en la selección de **Permitir Llegada**.
   * Cuando está **DESACTIVADO**, la opción „Permitir Llegada“ queda inhabilitada. Al final de cada manga, aparece un **cuadro de diálogo manual** para que los comisarios de carrera asignen porcentajes usando controles paso a paso `-10 / -1 / +1 / +10` (0% a 99%) basados en las posiciones físicas de los coches en la pista.

3. **Permitir Llegada** (Predeterminado: **DESACTIVADO**)
   * *Habilitado solo cuando tanto Vueltas Finales Fraccionadas como Cálculo Automático están ACTIVADOS.*
   * Determina cómo se realiza el cálculo automático:
   * Cuando está **DESACTIVADO**, la energía de la pista se corta inmediatamente al terminar la manga. La fracción se calcula dividiendo el tiempo de carrera transcurrido del piloto en esa vuelta entre su tiempo promedio de vuelta.
   * Cuando está **ACTIVADO**, la bandera a cuadros señala el fin de la manga, pero la energía de la pista permanece **ENCENDIDA**. A cada coche elegible se le permite completar su vuelta final (un único cruce). En una manga por tiempo, esto incluye al líder. La fracción se calcula a partir del tiempo transcurrido antes del fin de la manga dividido entre el tiempo real de la vuelta final. Este último cruce no suma una vuelta completa.

---

## 🧮 Fórmulas de Cálculo Automático

Cuando el Cálculo Automático está **ACTIVADO**, la fracción se calcula basándose en la selección de **Permitir Llegada**:
* **`racingTime`**: El tiempo que el coche estuvo en movimiento activo en la pista durante su vuelta incompleta antes de terminar la manga. Cualquier pausa por bandera amarilla (track call) se excluye estrictamente de `racingTime`.
* **`avgLapTime`**: El tiempo promedio de vuelta considerando todas las vueltas completadas por ese piloto en la manga actual.
* **`lapTime`**: El tiempo total de la vuelta final una vez que el coche cruza la línea de meta durante el período de llegada.

El porcentaje (**`pct`**) se calcula de la siguiente manera (redondeado hacia abajo a la centésima de vuelta más cercana, 1% o 0..99):

### 1. Permitir Llegada está DESACTIVADO (Cálculo por Vuelta Promedio)
```
Porcentaje = (racingTime / avgLapTime) × 100%
```

* **Ejemplo**: Si el promedio de vuelta de un piloto es 10.0 segundos y había corrido 5.8 segundos en su vuelta final al terminar la manga:
  * Proporción = 5.8 s / 10.0 s = 0.58
  * Porcentaje = **58%** (0.58 vueltas)
* Si el piloto tenía 9 vueltas completadas, su puntuación efectiva final es de **9.58 vueltas**.

### 2. Permitir Llegada está ACTIVADO (Cálculo por Vuelta Final Real)
```
Porcentaje = (racingTime / lapTime) × 100%
```

* **Ejemplo**: La manga termina y la energía de la pista se mantiene encendida. Un coche llevaba 5.8 segundos en su última vuelta al finalizar la manga. Continúa y cruza la línea de meta con un tiempo total de vuelta de 10.0 segundos:
  * Proporción = 5.8 s / 10.0 s = 0.58
  * Porcentaje = **58%** (0.58 vueltas)
* Cada coche se cuenta solo una vez durante el período de llegada. Este cruce solo da la fracción. No suma una vuelta completa, y la aplicación no suma su tiempo al **Tiempo Total** del piloto.
* En cuanto todos los coches elegibles cruzan (o tras un tiempo límite de seguridad), la energía de la pista se apaga y los resultados se consolidan.
* El tiempo límite de seguridad empieza al final de la manga. Es igual al tiempo máximo de vuelta de la pista, con un mínimo de 20 segundos.
* Para terminar el período de llegada antes del tiempo límite, toque el ícono del **Botón de Encendido**. Los coches que no cruzaron la línea reciben **0%**.

### Salvaguardas de Seguridad
Cuando **Permitir Llegada** está **DESACTIVADO**:
* **Coches Detenidos o Salidos de Pista**: Si `racingTime` alcanza o supera el Tiempo Máximo de Vuelta configurado, o si la proporción es mayor o igual a 1.0, la fracción se restablece de forma segura a **0%**.
* **Cero Vueltas Completadas**: Si un piloto no ha completado ninguna vuelta entera, la fracción es de forma predeterminada **0%**.

Cuando **Permitir Llegada** está **ACTIVADO**:
* **Última Vuelta Lenta**: Si `lapTime` supera el Tiempo Máximo de Vuelta configurado, la fracción es **0%**.
* **Sin Cruce Después de la Manga**: Si el coche no cruza la línea antes de que termine el tiempo límite de seguridad, la fracción es **0%**.
* **Sin Cruce Durante la Manga**: Si el coche no cruzó la línea durante la manga, la fracción es **0%** y la aplicación no espera a este coche. No es necesaria una vuelta completa. Basta con un cruce durante la manga.

---

## 📝 Modo de Entrada Manual (Cálculo Automático DESACTIVADO)

Cuando el Cálculo Automático está **DESACTIVADO**, los comisarios de pista registran manualmente las posiciones:

1. **Corte Inmediato de Energía**: La corriente de la pista se corta al instante al finalizar la manga.
2. **Diálogo de Vueltas Fraccionadas**: Se abre una ventana emergente en las pantallas de Cámara y Steward con los carriles de los coches elegibles, nombres de pilotos, colores de carril y vueltas completadas. En una manga por tiempo, muestra todos los carriles activos.
3. **Ajuste con Botones Paso a Paso**: Los comisarios ajustan el porcentaje (**0% a 99%**) usando los botones `-10 / -1 / +1 / +10`.
4. **Confirmación de Seguridad**: Al pulsar „Omitir“ o cerrar el diálogo, aparece una advertencia de confirmación:
   > *„¿Seguro que no desea agregar vueltas fraccionadas a los carriles que no ganaron?“*

   En una manga por tiempo, el mensaje es:
   > *„¿Seguro que no desea agregar vueltas fraccionadas?“*

   Esto evita que los resultados de la carrera se descarten por error.

---

## 🏆 Visualización de Resultados y Clasificación

* **Vueltas Efectivas**: Las vueltas fraccionadas se muestran con notación decimal: ej. **9.58** (para 9 vueltas + 58%), **9.5** (para 9 vueltas + 50%) o **9** (si la fracción es 0%).
* **Resultado de la Manga**: La aplicación ordena a los pilotos por sus vueltas efectivas en la manga, hasta la centésima de vuelta (0.01 vueltas). Si dos pilotos tienen el mismo total, va delante el piloto que completó primero ese número de vueltas completas.
* **Clasificación General**: Para cada piloto, la aplicación suma las vueltas efectivas de todas las mangas. El piloto con el total más alto ocupa el primer puesto. Las posiciones en las mangas no dan puntos. Solo cuentan las vueltas. La pantalla **Resultados de la Carrera** y el **Panel** muestran la clasificación general.
* **Empates en la Clasificación General**: Si dos pilotos tienen el mismo total, hasta la centésima de vuelta, va delante el piloto con el **Tiempo Total** más bajo.
* **Tiempo Total**: La suma de los tiempos de todas las vueltas completas que la aplicación contó para el piloto, en todas las mangas. En cada manga, el tiempo empieza cuando el coche cruza la línea por primera vez, no con la señal de salida. No incluye la última vuelta parcial.
* **Vueltas Finales Fraccionadas DESACTIVADO**: Estas reglas también se aplican. Los totales solo contienen vueltas completas.

---

## 🔗 Integración con Race Director

Cuando **Race Director** está conectado:
* Race Director sincroniza automáticamente las opciones fraccionadas de la pista al iniciar la carrera.
* La cámara retiene estas configuraciones después de desconectarse.
* Cuando Race Director controla la carrera, Race Director envía los resultados de las mangas al Lap Counter. La pantalla **Resultados de la Carrera** y el **Panel** calculan la clasificación con estos resultados, según las reglas de esta guía.
* El panel de **Race Director** muestra la clasificación que calcula Race Director. Si Race Director usa otras reglas de puntuación, las dos clasificaciones pueden ser diferentes.
