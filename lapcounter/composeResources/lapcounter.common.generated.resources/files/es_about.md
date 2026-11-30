# Gepetto Club Contador y Cronómetro de Vueltas para Slot Car

A Gepetto le encantan las carreras de slot car. Creó esta aplicación para tener un cronómetro y contador de vueltas fiable para las carreras de slot car. No requiere registro y es una solución basada puramente en el teléfono.

Los componentes principales: una Cámara, un componente Steward, un componente Piloto y un componente Panel. Todos pueden ejecutarse en un solo dispositivo o distribuirse en varios dispositivos (teléfonos, tabletas, ordenadores y televisores) de su red local.

*   **La Cámara**: Debe colocarse sobre un puente de salida con vista a la pista.
*   **El Componente Steward**: Se utiliza para iniciar o detener una carrera y ver clasificaciones, tiempos de vuelta, etc.
*   **El Componente Piloto**: Destinado a un solo corredor, muestra sus tiempos de vuelta, número de vueltas y mejor vuelta. También puede, opcionalmente, anunciar los tiempos de vuelta.
*   **El Componente Panel**: Destinado a su visualización en una pantalla grande, muestra las clasificaciones actuales de la carrera y los resultados provisionales de la manga actual dinámicamente.

Estos componentes se comunican a través de su red local: la Cámara actúa como servidor y los demás componentes se conectan a ella automáticamente. Esto significa que los dispositivos deben estar en la misma red wifi.

## El Componente Cámara
El Componente Cámara es la parte más importante del sistema. Se empieza tomando una foto de referencia de la pista. La cámara detecta cuándo pasan los coches frente a ella comparando dinamicamente la transmisión en vivo con esta foto de referencia.

Posicione su teléfono (o su cámara web conectada a una computadora) sobre el puente de salida/meta y toque el icono de la Cámara. Debería ver una imagen de la pista con superposiciones amarillas, que representan las zonas de detección. Después de eso, tome la foto de referencia. El icono de la bandera cambiará de gris a rojo, lo que significa que está listo para comenzar. Si toca la bandera roja, se pondrá verde y comenzará a contar y cronometrar las vueltas.

Puede pellizcar para hacer zoom hasta que cada carril esté alineado dentro de las guías mostradas en la vista de la cámara. Esto funciona mejor si su teléfono admite una cámara gran angular; de lo contrario, es posible que deba posicionar su teléfono más alto. Puede ajustar las zonas de detección amarillas para que sean más precisas. La granularidad de las vueltas cronometradas es de aproximadamente 1/30 de segundo, dependiendo del rendimiento de su teléfono.

## El Componente Steward
El componente Steward puede iniciarse en otro dispositivo. Simplemente toque el icono de la bandera a cuadros para lanzarlo. Tardará unos segundos en conectarse con el componente Cámara. Una vez conectado, puede tomar la foto de referencia, iniciar o detener la carrera, y ver los contadores de vueltas y clasificaciones de todas las pistas directamente desde el segundo dispositivo. Al tocar en un carril específico se abrirá el componente Piloto para ese carril.

## El Componente Piloto
Puede abrir el componente Piloto tocando los iconos de colores en la pantalla principal o seleccionando un carril dentro del componente Steward. En el componente Piloto, verá gran parte de la misma información disponible en el componente Steward, pero no podrá iniciar o detener la carrera. Opcionalmente, puede tocar el icono del altavoz para que el dispositivo lea los tiempos de las vueltas en voz alta. Se recomiendan auriculares.

## El Componente Panel
Cuando se ejecuta en un dispositivo Android TV, Google TV o Android TV (y pronto FireTV), permite mostrar las clasificaciones provisionales de la carrera y las clasificaciones provisionales de la manga actual. También permite que un componente Piloto se ejecute en una pantalla grande. El componente Panel también puede ejecutarse en cualquier dispositivo Android grande, como una tableta grande o un portátil Chromebook. También puedes usar un ordenador Mac o Windows.

## Ejecución de múltiples componentes en un solo dispositivo
Aunque no es la configuración ideal, puede ejecutar los componentes Cámara y Steward uno al lado del otro. Para ello, coloque su teléfono en orientación horizontal sobre el puente y configure el componente Cámara. Una vez listo, toque el icono **Control de Carrera** para abrir el componente Steward en una vista de pantalla dividida.

Del mismo modo, si desea ejecutar los componentes Cámara y Piloto uno al lado del otro, configure la cámara como se describió anteriormente y luego toque el área de información del carril deseado para lanzar el componente Piloto junto a la transmisión de la cámara.
