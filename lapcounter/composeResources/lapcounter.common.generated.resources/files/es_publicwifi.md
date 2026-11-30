# Conexión en Redes Wi-Fi Públicas

## Por qué los dispositivos no se encuentran en redes Wi-Fi públicas

Cuando llevas tu pista de slot cars a un lugar público—como un hotel, tienda de pasatiempos, centro comunitario, escuela o cafetería—es común conectar el teléfono de la Cámara y las pantallas secundarias (como una tableta, portátil o TV) a la misma red Wi-Fi pública, solo para descubrir que no logran conectarse entre sí.

Esto sucede porque las redes públicas están configuradas con barreras de privacidad estrictas para proteger a personas desconocidas entre sí:
- **Barreras invisibles entre dispositivos**: Aunque todos tus dispositivos muestren que están conectados al mismo nombre de red Wi-Fi, la red pública les prohíbe comunicarse directamente entre sí. Solo tienen permitido conectarse hacia internet, no con otros teléfonos o tabletas en la misma sala.
- **Anuncios bloqueados**: Los dispositivos de LapCounter normalmente se descubren de manera automática enviando un aviso local a través de la red. Las redes públicas bloquean estos anuncios para ahorrar ancho de banda inalámbrico.

Afortunadamente, existen tres formas sencillas de conectar los dispositivos de tu pista en cualquier lugar.

---

## Alternativa 1: Convierte tu teléfono en un Punto de Acceso Móvil (Recomendado)

Este es el método más fácil, rápido y confiable cuando compites fuera de casa. En lugar de depender de la red Wi-Fi del lugar, uno de tus teléfonos crea su propia red inalámbrica privada.

Un punto de acceso móvil funciona igual que un router doméstico: no tiene barreras de privacidad entre tus dispositivos, permitiendo que la cámara y las pantallas se encuentren al instante y funcionen sin retrasos. **Ni siquiera necesitas datos móviles**—los dispositivos se comunican de forma local mediante Wi-Fi.

### Cómo configurarlo:

#### Paso 1: Activa el Punto de Acceso en tu teléfono
- **En Android**:
  1. Abre la aplicación **Ajustes** (o Configuración) de tu teléfono.
  2. Toca **Redes e internet** (o **Conexiones** en dispositivos Samsung).
  3. Toca **Zona Wi-Fi / Compartir conexión** y selecciona **Punto de acceso Wi-Fi**.
  4. Activa el interruptor.
  5. Anota el **Nombre del punto de acceso** (nombre de red) y la **Contraseña** que aparecen en pantalla.
- **En iPhone / iPad**:
  1. Abre la aplicación **Ajustes**.
  2. Toca **Punto de acceso personal** (o Compartir Internet).
  3. Activa la opción **Permitir a otros conectarse**.
  4. Anota la **Contraseña de Wi-Fi** que aparece en pantalla.

#### Paso 2: Conecta tus otros dispositivos al Punto de Acceso
1. En tus otros dispositivos (como la tableta del Steward o la pantalla del Billboard), abre sus **Ajustes de Wi-Fi**.
2. Selecciona el nombre del punto de acceso de tu teléfono en la lista de redes disponibles.
3. Introduce la contraseña y conéctate.

#### Paso 3: Abre LapCounter
- Abre LapCounter en todos los dispositivos. Las pantallas del Steward y Billboard detectarán automáticamente tu Cámara y se conectarán de inmediato.

---

## Alternativa 2: Conexión manual mediante Dirección IP y Puerto

Si necesitas permanecer en la red Wi-Fi compartida del lugar, puedes omitir la búsqueda automática escribiendo directamente la dirección exacta de la cámara (su dirección IP y número de puerto) en los otros dispositivos.

A cada dispositivo en una red Wi-Fi se le asigna una dirección digital única llamada **Dirección IP** (por ejemplo, `192.168.1.50`), y la cámara escucha las conexiones en un canal específico llamado **Puerto** (como `8080`).

> **Importante sobre el Puerto 0:** Por defecto, LapCounter configura el puerto de la cámara en `0`. Un puerto `0` le indica al dispositivo que elija un puerto aleatorio temporal y lo anuncie mediante búsqueda automática (mDNS). Sin embargo, dado que el Wi-Fi público bloquea esta búsqueda automática, los demás dispositivos no pueden detectarlo y el puerto `0` no se puede utilizar para conectar manualmente. Por lo tanto, primero debes fijar un número de puerto en el teléfono de la Cámara antes de configurar las demás pantallas.

### Cómo configurarlo:

#### Paso 1: Configura un Puerto fijo en el teléfono de la Cámara
1. Abre LapCounter en el **dispositivo de la Cámara**.
2. Toca el icono de **Ajustes** (el icono de engranaje).
3. Desplázate hasta los campos **Nombre**, **Dirección IP** y **Puerto**. En un TV, estos campos están en la sección **WebSockets de Cámara**.
4. Busca el campo **Puerto**. Si muestra `0`, cámbialo a un número de puerto fijo, como `8080`.
5. Sal de Ajustes.

#### Paso 2: Anota la Dirección IP y el Puerto de la Cámara
1. En el dispositivo de la Cámara, ve a la pantalla de la **Cámara**.
2. Observa la parte superior de la pantalla (o el cartel informativo de la cámara). Verás la dirección de red local mostrada en este formato:
   `192.168.1.50:8080`
   - Los números antes de los dos puntos (`192.168.1.50`) son la **Dirección IP**.
   - El número después de los dos puntos (`8080`) es el **Puerto**.

#### Paso 3: Introduce la dirección en el dispositivo del Steward o Billboard
1. Abre LapCounter en tu dispositivo secundario (controlador del Steward o pantalla del Billboard).
2. Toca el icono de **Ajustes** (el icono de engranaje).
3. Desplázate hasta los campos **Nombre**, **Dirección IP** y **Puerto**. En un TV, estos campos están en la sección **WebSockets de Cámara**.
4. En el campo **Dirección IP**, escribe la dirección IP de tu cámara (ej. `192.168.1.50`).
5. En el campo **Puerto**, escribe el mismo número de puerto configurado en la cámara (ej. `8080`).
6. Sal de Ajustes. Tu dispositivo intentará conectarse directamente a la cámara sin necesidad de búsqueda automática.

*Nota: Si la red Wi-Fi pública bloquea por completo la comunicación directa entre dispositivos, la conexión se interrumpirá incluso con la dirección IP configurada. Si esto ocurre, utiliza la Alternativa 1 (Punto de acceso móvil) o la Alternativa 3 (Router portátil).*

---

## Alternativa 3: Utiliza un Router Portátil de Viaje

Si compites con frecuencia en clubes, tiendas o centros comunitarios, un router portátil compacto es un complemento excelente para tu equipo de carreras.

Un router portátil es una pequeña caja Wi-Fi muy económica que se conecta a un tomacorriente o a una batería externa USB. Crea una red Wi-Fi privada e independiente exclusivamente para tu pista:
- No requiere conexión a internet—LapCounter solo necesita Wi-Fi local entre tus dispositivos.
- Ofrece la máxima velocidad de respuesta sin interferencias de otras personas en el lugar.

### Cómo configurarlo:
1. Conecta el router portátil a la corriente.
2. Conecta tu teléfono Cámara, la tableta del Steward y la pantalla del Billboard a la red Wi-Fi del router.
3. Abre LapCounter en todos los dispositivos. Todo se conectará automáticamente con el mejor rendimiento.
