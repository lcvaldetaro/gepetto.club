# Instrucciones de Configuración de Carrera usando múltiples dispositivos

Siga estos pasos para llevar a cabo una carrera de slot car exitosa utilizando el Contador de Vueltas para Slot Car Gepetto. Habrá un dispositivo para ejecutar la Cámara, otro para ejecutar el Steward. Opcionalmente, cada piloto podría usar su propio dispositivo para ejecutar el módulo del Piloto.

### 1. Registrar Pilotos
Esto solo tiene que hacerse una vez y es opcional.

#### 1.1 Usando un teléfono como cámara
Usando el teléfono que se utilizará como cámara, toque el icono de **Pilotos** y añada a todos los pilotos que puedan participar en sus eventos de carrera.

#### 1.2 Usando una cámara web conectada a una computadora
Usando la computadora que tiene la cámara web conectada, haga clic en el icono de **Pilotos** y añada a todos los pilotos que puedan participar en sus eventos de carrera.

#### 1.3 Usando una computadora para ingresar los nombres de los pilotos en el dispositivo de la cámara de forma remota.
Puede ser difícil ingresar nombres en un teléfono pequeño. Por lo tanto, siga estos pasos:
*   En el teléfono que se usará como Cámara, toque el icono de **Cámara** y abra la cámara.
*   En la computadora, haga clic en el icono de **Pilotos**. Cuando aparezca la pantalla de pilotos, espere hasta que el mensaje en la parte inferior indique que la computadora está conectada a la cámara.
*   Ingrese los nombres, y se guardarán en el teléfono utilizado como cámara.

### 2. Configurar la Pista
En el mismo dispositivo, toque el icono de **Pista** para:
*   Establecer el tipo de manga (**Entrenamiento**, **Manga por Tiempo** o **Manga por Vueltas**).
*   Definir el **Número de Vueltas** o la **Duración de la Manga**.
*   Establecer los **Colores** de cada carril.
*   Configurar el **Tiempo Mínimo de Vuelta** y el **Tiempo Máximo de Vuelta** para garantizar una detección precisa y evitar falsos positivos.
*   Configure el **Aviso de tiempo (segundos)** (segundos antes del final de la manga) para carreras por tiempo (o 0 para desactivar).
*   Active **Vueltas Finales Fraccionadas** para acreditar la última vuelta parcial al final de la manga; active el **Cálculo Automático** para calcularla con los tiempos de vuelta (apagado: ingreso manual), y, con este activado, habilite **Permitir Llegada** para mantener la pista encendida hasta que cada coche cruce la línea otra vez o termine un tiempo límite de seguridad. En una **Manga por Vueltas**, la aplicación no espera al ganador.

### 3. Configurar la Carrera
En el mismo dispositivo, toque el icono de **Carrera**:
*   Introduzca el **Nombre de la Carrera** (ej. "North Texas Proxy Race") y la **Fecha**.
*   Establezca el **Número de Mangas**.
    *   *Nota: Es posible que vea un error hasta que se seleccionen los pilotos. El número total de mangas debe ser un múltiplo del número de pilotos.*
*   Toque el icono de **Pilotos** dentro de esta pantalla para seleccionar los corredores específicos para este evento.
    *   El número de corredores puede superar el número de carriles; la aplicación mezclará y generará automáticamente la rotación justa de mangas.
    *   También puede elegir simplemente el número de pilotos, para una carrera con pilotos sin nombre.
*   Active o desactive los **Carriles Activos** si utiliza menos de todas carriles. Simplemente desactive los que no necesite.

### 4. Posicionar la Cámara
En el dispositivo de la Cámara, navegue a la pantalla de **Cámara**:
*   Monte el dispositivo de forma segura sobre la pista.
*   Posicione la cámara de modo que cada carril esté alineado con su correspondiente **Zona de Detección Amarilla**.
*   La zona de detección debe colocarse ligeramente *delante* de la línea física de salida/meta.

### 5. Iniciar y Gestionar la Carrera desde el Dispositivo Steward
En un **segundo dispositivo**, abra la pantalla de **Steward**:
*   **Verificar Conexión**: Debería ver un mensaje verde indicando que el dispositivo se ha conectado correctamente a la cámara mediante WebSockets.
*   **Capturar Referencia (Snap)**: Asegúrese de que no haya autos en la pista y toque "Snap" para capturar la imagen de referencia. Escuchará un sonido de obturador desde el dispositivo de la cámara.
*   **Iniciar Carrera**: Toque el botón "Start". ¡Escuchará una cuenta atrás de 5 segundos seguida de un tono de inicio, señalando el comienzo de la carrera!
*   **Llamadas de Pista (Pausar/Reanudar)**: Durante la manga, use el **Botón de Encendido** para Llamadas de Pista (Track Calls). Al pulsarlo, la carrera se pausa temporalmente, se corta la corriente de la pista (si el relé inteligente está conectado), la detección óptica se detiene y el tiempo se congela. Al pulsar de nuevo, comienza una cuenta atrás de 5 segundos para restablecer la energía con seguridad y reanudar la carrera sin perder vueltas.
*   **Finalización de la Manga**: Al alcanzar el objetivo de vueltas o tiempo, la manga concluye automáticamente y los resultados se guardan y transmiten a todos los dispositivos conectados (Steward, Pilotos, Billboard).
    *   La clasificación general suma las vueltas de cada piloto en todas las mangas. Para ver las reglas, consulte **Visualización de Resultados y Clasificación** en la pestaña **Vueltas Fraccionadas**.

