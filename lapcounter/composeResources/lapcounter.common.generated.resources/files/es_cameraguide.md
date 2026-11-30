# Guía de Configuración de la Cámara y Detección Óptica

El **Gepetto Slot Car Lap Counter** utiliza la cámara de su dispositivo para convertir el movimiento óptico en cronometraje y conteo preciso de vueltas. Siga esta guía para lograr la máxima fiabilidad de detección.

---

## 1. Posicionamiento y Orientación de la Cámara

* **Montaje**: Coloque su smartphone (o cámara web USB de PC) sobre un puente de salida, apuntando verticalmente hacia abajo en la línea de meta.
* **Orientación**: Coloque el dispositivo en modo **horizontal (paisaje)** para cubrir todos los carriles de la pista de manera uniforme.
* **Iluminación**: Asegure una iluminación brillante, uniforme y sin parpadeos sobre el área de meta. Evite luces direccionales que proyecten sombras largas en carriles vecinos.

---

## 2. Posicionamiento de Zonas de Detección (Movimiento Libre)

Al abrir la pantalla de Cámara, verá rectángulos amarillos numerados para cada carril activo. Estas son las **Zonas de Detección**.

* **Movimiento Libre**: Las zonas de detección se pueden arrastrar **libremente a cualquier lugar de la pantalla** -- tanto horizontalmente entre carriles como verticalmente a lo largo de la pista. No están limitadas a posiciones fijas de carril.
* **Alineación**: Toque y deslice cada zona hasta colocarla exactamente sobre su respectivo carril.
* **Líneas de Meta Escalonadas**: Si su pista tiene curvas o marcas de meta escalonadas, simplemente desplace cada zona a lo largo de la pista para hacerla coincidir con la línea de cada carril.

---

## 3. Ajuste de Altura de la Zona de Detección (Control Uniforme por Pasos)

* **Chip de Control de Altura**: Ubicado directamente sobre la imagen de la cámara (`📐 Altura: [ − ] 20% [ + ]`).
* **Ajuste Uniforme**: Al tocar `+` o `−` se ajusta la altura de **todas las zonas de detección simultáneamente** en pasos del 2% (de 10% a 60%). Todos los carriles mantienen siempre exactamente la misma altura uniforme.
* **Anclaje Central**: Al redimensionar, la caja de cada carril se expande o contrae alrededor de su propio centro, preservando cualquier escalonamiento vertical o alineación en perspectiva a lo largo de la pista.
* **Recomendación**: Mantenga la zona con altura suficiente para capturar coches rápidos en al menos un cuadro de video, pero compacta para no invadir elementos de la pista. La altura por defecto del 20% funciona perfectamente para la gran mayoría de pistas.

---

## 4. Control de Sensibilidad de Detección (Control por Pasos)

Puede ajustar la sensibilidad de detección directamente en la sobreimpresión de la cámara mediante el **Chip Selector de Sensibilidad** (`⚡ Sensibilidad: [ − ] 10% [ + ]`), de **3% a 40%** (por defecto es **10%**).

* **Ajuste Granular en Cámara**: Toque `+` o `−` para regular la sensibilidad en pasos precisos del **1%**. Los botones cuentan con áreas táctiles ampliadas para facilitar la pulsación tanto en dispositivos móviles como en escritorio.
* **Guardado Automático**: Cualquier cambio en la sensibilidad se guarda de inmediato y se conserva entre sesiones de la aplicación.
* **Número Menor = Más Sensible**:
  * Porcentajes menores (ej.: **3% a 8%**) detectan variaciones de contraste más sutiles.
  * Porcentajes mayores (ej.: **15% a 30%**) exigen un mayor cambio visual antes de registrar la vuelta.
* **Recomendaciones de Calibración**:
  * **Aumentar Sensibilidad (Número Menor %)**: Si los coches cruzan la meta sin registrar vuelta (especialmente coches muy rápidos o de tonos similares a la pista).
  * **Disminuir Sensibilidad (Número Mayor %)**: Si detecta vueltas falsas provocadas por sombras en movimiento, parpadeo de luces o vibraciones leves.
* Inicie con el valor por defecto de **10%**, realice vueltas de prueba y regule según las condiciones del entorno.

---

## 5. Restablecimiento de Ajustes de Detección por Defecto

Si necesita restablecer la configuración de detección a los valores de fábrica:
* **Botón Restablecer Detección y Confirmación**: Toque el botón **Restablecer Detección** (↺) en la barra de acciones flotante inferior. Se abrirá un cuadro de diálogo de confirmación (*"¿Está seguro de que desea restablecer la detección? Todas las zonas de detección, altura y sensibilidad volverán a los valores predeterminados."*).
* **Qué se Restablece**:
  * Todas las zonas de detección vuelven a sus posiciones centrales por defecto.
  * La altura de las zonas se restablece al **20%** predeterminado.
  * La sensibilidad de detección vuelve al **10%** predeterminado.
  * La imagen de referencia (línea base) se borra para permitir una calibración limpia.
* Solo al confirmar en **Restablecer Detección** se aplicarán los cambios, evitando reinicios accidentales durante un evento.

---

## 6. Captura de la Imagen de Referencia ("Foto") e Inicio de Carrera

La cámara detecta coches comparando cada cuadro en vivo contra una foto de referencia de la pista vacía (la **Línea Base**).

1. **Despeje la Pista**: Retire todos los coches, mandos y manos del campo de visión.
2. **Pulse Foto**: Toque el botón con ícono de cámara (**Foto**) en la barra inferior.
3. **Confirmación**: Escuchará el sonido de obturador. La bandera muestra la bandera **Antes de iniciar** (roja por defecto), indicando calibración lista y preparación para la carrera.
4. **Comenzar Carrera**: Toque la bandera (o presione Iniciar desde un dispositivo Comisario/Steward conectado) para iniciar la cuenta atrás de 5 segundos. Al finalizar, comienza la carrera y la bandera muestra la bandera **En carrera** (verde por defecto).
5. **Finalización de la Manga**: Al completar el número de vueltas o el tiempo establecido, la manga finaliza automáticamente y la bandera cambia a la **Bandera a Cuadros**.

---

## 7. Control de Carrera en Cámara y Llamadas de Pista (Pausar / Reanudar)

Puede gestionar la carrera directamente desde el dispositivo de la cámara sin necesidad de un dispositivo Comisario/Steward adicional:

* **Panel de Control de Carrera**: Toque el botón **Control de Carrera** para abrir la hoja de telemetría en vivo, visualizando las posiciones de los pilotos, vueltas completadas y tiempos de vuelta en tiempo real.
* **Llamadas de Pista (Pausar)**: Si un coche se sale del carril o surge un imprevisto en la pista, toque el ícono del **Botón de Encendido** (Power).
  * La detección óptica se detiene de inmediato.
  * Si hay configurado un relé de enchufe inteligente (ej. Shelly), la corriente a la pista se corta al instante.
  * El tiempo transcurrido de la carrera se congela, conservando todas las vueltas y posiciones de los pilotos.
  * La manga **no** se da por terminada prematuramente.
* **Reanudar la Carrera**: Toque el botón de Encendido nuevamente para continuar. Se iniciará una cuenta atrás de 5 segundos con avisos sonoros. A los 0 segundos, se restablece la energía de la pista, se reanuda la detección óptica y la carrera continúa con total precisión desde el instante en que se pausó.

---

## 8. Botón "Limpiar Vueltas" y Diálogo de Confirmación

* **Botón Limpiar Vueltas**: Situado en la barra de acciones flotante inferior, el botón **Limpiar Vueltas** le permite reiniciar todos los datos de la carrera y comenzar desde cero.
* **Protección contra Pulsaciones Accidentales**: Al tocar "Limpiar Vueltas", se abre un cuadro de diálogo de confirmación que pregunta: *"¿Seguro que deseas limpiar las vueltas actuales? Se restablecerán todas las vueltas y datos de la carrera."*
* Solo al confirmar en **Limpiar Vueltas** se restablecerán las vueltas, mangas y clasificaciones, evitando la pérdida accidental de datos durante un evento.

---

## 9. Zoom de la Cámara, Detección de Movimiento y Recalibración

* **Encuadre**: Si la cámara está alta o dispone de gran angular, use el gesto de pellizco para ajustar el zoom hasta que los carriles llenen la pantalla.
* **Detección Automática de Movimiento**: La aplicación vigila continuamente la estabilidad de la cámara. Si el soporte sufre un golpe, desplazamiento o vibraciones fuertes, aparecerá un aviso en pantalla y la línea base óptica se borrará automáticamente.
* **Recalibración**: Siempre que la línea base se borre (por movimiento o reajuste de zoom), asegúrese de que la pista esté despejada y toque **Foto** para tomar una nueva foto de referencia antes de reanudar la carrera.

---

## 10. Activación y Desactivación de Carriles (Aislamiento de Vías)

Puede configurar carreras utilizando solo un subconjunto de los carriles físicos de su pista (por ejemplo, disputar una carrera de 3 coches en una pista de 4 carriles, o desactivar un carril con problemas de contacto):

* **Activar/Desactivar Carriles**: En la pantalla de **Configuración de Carrera** (🏁), toque cualquier círculo numerado de carril para activarlo (relleno) o desactivarlo (atenuado).
* **Rotación Justa y Automática**: Los pilotos rotan exclusivamente entre los carriles activos. Los carriles desactivados nunca reciben pilotos en ninguna manga.
* **Aislamiento en la Detección Óptica**: El detector óptico de la cámara ignora automáticamente cualquier movimiento o cambio de contraste en los carriles desactivados. Los coches que pasen por carriles apagados **no** sumarán vueltas, no emitirán sonidos y no finalizarán la manga anticipadamente.
* **Indicación Visual**: En la pantalla de la Cámara, los carriles inactivos se muestran atenuados en el encabezado superior con `"-"` en el nombre del piloto y vueltas. También se excluyen de la tabla de clasificación del Steward.
* **Persistencia Total**: La configuración de carriles se guarda de inmediato y se conserva al añadir pilotos (con nombre o anónimos) y al navegar entre pantallas.
