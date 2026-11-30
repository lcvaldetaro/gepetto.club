# Novedades en Gepetto Slot Car Lap Counter

¡Bienvenido a la actualización más reciente! Presentamos la app complementaria Race Director Race Management System (RMS), junto con mejoras en el control por mando en TV, vueltas fraccionadas, avisos de tiempo, banderas personalizables, interruptores inteligentes y controles de cámara. Aquí tiene el resumen de novedades:

---

## 🏁 Race Director: App Complementaria de Gestión de Carreras (RMS)
* **Gestión Completa de Carreras**: Gepetto Race Director es el sistema oficial de gestión de carreras (RMS) complementario para la cámara del Lap Counter.
* **Sincronización Automática con la Cámara**: Race Director se conecta directamente a la cámara del Lap Counter a través de su red Wi-Fi local. La cámara proporciona cronometraje óptico preciso, mientras Race Director administra formatos de carrera, asignación de carriles y clasificaciones.
* **Rotaciones Avanzadas de Pilotos**: Organice eventos con múltiples pilotos mediante rotaciones automáticas en todos los carriles, incluyendo Round Robin, Round Robin Europeo, Round Robin Amistoso y esquemas personalizados.
* **Campeonatos y Bases de Datos**: Administre pilotos, equipos, clasificaciones de temporada, campeonatos por puntos e historial detallado de carreras con exportación a Excel y CSV.
* **Telemetría en Vivo y Pantallas para Espectadores**: Transmita marcadores y telemetría en tiempo real a televisores, tabletas, ordenadores y navegadores web en la red local.
* **Disponible Ahora**: Instálelo en dispositivos Android desde Google Play o ejecútelo en el Escritorio (macOS y Windows). ¡Consulte el banner de Race Director en la pantalla de inicio para obtener más información!

---

## 📺 Control de Carrera con Control Remoto en Android TV y Cartelera Interactiva
* **Control Total con el Mando de TV**: Inicie mangas y active paradas de pista directamente desde el control remoto de su Android TV o Fire TV en la pantalla Cartelera.
* **Botones Play y Pausa**: Presione Play para iniciar la cuenta regresiva de 5 segundos hasta la salida; presione Pausa o Stop para activar inmediatamente la parada de pista con corte de corriente.
* **Alternancia Inteligente en una Tecla**: Los mandos con botón único Play/Pausa inician mangas al estar detenidos, activan parada de pista en carrera, reanudan en pausa y cancelan cuentas regresivas en curso.
* **Accesos Directos de Limpiar y Foto**: Presione Rebobinar (<<) para limpiar la manga y Avance Rápido (>>) para capturar una nueva foto de referencia al estar detenidos.
* **Barra Universal con D-Pad**: Los mandos minimalistas sin botones multimedia (como Chromecast con Google TV) pueden navegar hasta Iniciar/Parada de Pista, Limpiar y Foto con el D-Pad abajo.
* **Aviso Destacado de Parada de Pista**: Una franja amarilla de alta visibilidad "PARADA DE PISTA" aparece en la Cartelera siempre que ocurra una interrupción.
* **Anuncios de Voz Localizados**: Escuche advertencias habladas en inglés, portugués, español, alemán, francés o italiano.
* **Nueva Pestaña "TV" en la Guía**: Visite la nueva pestaña "TV" en la Guía de Usuario para consultar todas las instrucciones.

---

## 📷 Principales Innovaciones en Cámara y Control de Carrera

### 1. Vueltas Finales Fraccionadas: Puntuación Precisa para Todos los Pilotos
* **Centésimas de vuelta**: Los pilotos reciben puntuación por la fracción incompleta de su última vuelta. En una manga por vueltas, esto se aplica a todos los pilotos excepto al ganador. En una manga por tiempo, se aplica a todos los pilotos, incluido el líder. Se calculan y muestran con resolución de centésimas de vuelta (1/100 de vuelta, 0% a 99%), produciendo totales exactos como **9.58 vueltas**.
* **Cálculo automático o entrada manual**: Active **Vueltas Finales Fraccionadas** en **Configuración de la Pista** para calcular fracciones automáticamente (con o sin la opción **Permitir Llegada**) o ingresarlas con los botones paso a paso `-10 / -1 / +1 / +10` (0 a 99) en el diálogo de final de manga.
* **Clasificación**: Las clasificaciones y carteleras ordenan a los pilotos por el total de vueltas de todas las mangas, al centésimo de vuelta. Si dos pilotos tienen el mismo total, va delante el piloto con el tiempo total más bajo. Cuando Race Director controla la carrera, el panel de **Race Director** muestra la clasificación de Race Director, que puede usar otras reglas de puntuación.
* **Guía dedicada**: Visite la pestaña **Vueltas Fraccionadas** en la Guía del Usuario para todos los detalles, fórmulas y reglas de clasificación.

---

### 2. Anuncios de voz de aviso para mangas por tiempo
* **Aviso de voz anticipado**: En las mangas cronometradas por tiempo, la aplicación ahora avisa del tiempo restante antes de que finalice la manga (por ejemplo, *"¡Quedan 30 segundos!"* o *"¡Queda 1 minuto!"*).
* **Granularidad precisa y amplio rango**: En la pantalla de **Configuración de Pista**, introduzca cualquier número exacto de segundos (precisión de 1 segundo hasta 10 minutos) o toque los accesos directos (`15s`, `30s`, `45s`, `60s`, `90s`, `120s` o `Desactivado`).
* **Control en Ajustes**: Active o silencie este aviso desde **Ajustes (⚙️) -> Notificaciones de Voz -> Anuncio de aviso de tiempo de la manga**.
* **Sincronización por red**: El aviso se sincroniza en tiempo real desde la cámara a todas las pantallas de Comisario, Marcador de TV y Control de Carrera mediante WebSockets.

---

### 3. Banderas de Carrera Personalizables y Gestión de 5 Estados
Ahora puedes personalizar los colores de las banderas para los cinco estados de la manga (Antes de la Salida, En Carrera, Pausado, Última Vuelta y Finalizado) directamente en **Configuración de Pista -> Banderas de Carrera**. Esta actualización introduce la detección automática de "Última Vuelta" con bandera blanca y anuncios de voz para mangas por vueltas y por tiempo, gráficos de bandera ondeando con contorno negro de alto contraste y sincronización en tiempo real en las pantallas de Cámara, Control de Carrera, Comisario y Tablón.

---

### 4. Automatización de Corriente de Pista con Enchufe Inteligente
* **Compatibilidad con Shelly**: Compatible con interruptores y enchufes inteligentes Shelly de 1ª y 4ª Generación (p. ej., Shelly 1, Shelly Plus 1, Shelly Plug).
* **Configuración Fácil por Wi-Fi**: Instale y conecte el enchufe a su red local con la aplicación oficial de Shelly y descubra su dirección IP local directamente en la aplicación.
* **Configuración en la Aplicación**: Ingrese la IP en **Ajustes (⚙️) -> Interruptor Inteligente**, toque **Probar Interruptor** y verifique el estado online en tiempo real.
* **Automatización Total de Carrera**: La corriente de pista se activa a los 0 segundos de la cuenta atrás de salida, se corta al instante en pausas de Llamada de Pista y se apaga automáticamente al finalizar la manga.
* **Guía Dedicada en el Manual**: Consulte la nueva pestaña **Interruptor Inteligente** en la Guía del Usuario para ver instrucciones detalladas.

---

### 5. Control de Carrera Integrado en Cámara y Telemetría en Vivo
* **Telemetría Directa en Cámara**: Toque en **Control de Carrera** en la pantalla de cámara para abrir la hoja de posiciones en directo.
* **Clasificaciones en Tiempo Real**: Supervise vueltas, mejores tiempos y diferencias entre pilotos sin depender de un dispositivo Comisario/Steward externo.

---

### 6. Ajuste Fino de Zonas de Detección y Sensibilidad
* **Control de Altura Uniforme**: Ajuste la altura de todas las zonas de detección al mismo tiempo mediante el chip de pantalla (`📐 Altura: [ − ] 20% [ + ]`).
* **Regulación Precisa de Sensibilidad**: Ajuste la sensibilidad en pasos del 1% (`⚡ Sensibilidad: [ − ] 10% [ + ]`) para evitar vueltas falsas o detectar coches oscuros.
* **Movimiento Libre**: Desplace las zonas de detección libremente por la pantalla para adaptarse a líneas de salida/meta escalonadas o curvas.
* **Restablecer Detección con Diálogo de Confirmación**: La barra inferior incluye el botón **Restablecer Detección** (↺) con cuadro de diálogo de confirmación (*"¿Está seguro de que desea restablecer la detección?"*), restaurando con seguridad zonas, altura, sensibilidad y línea base sin riesgo de toques accidentales.
