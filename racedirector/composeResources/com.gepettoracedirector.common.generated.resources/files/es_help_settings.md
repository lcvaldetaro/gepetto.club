# ⚙️ Configuración del Sistema (`Configuración`)

La pantalla de **Configuración** le permite personalizar la apariencia visual, el idioma, las conexiones de red y las copias de seguridad de la base de datos:

---

## 🎨 1. Tema de la Aplicación

Personalice el estilo visual de la interfaz:
* **🖥️ Tema del Sistema**: Se ajusta automáticamente al modo claro u oscuro del sistema operativo.
* **☀️ Modo Claro**: Fondo claro de alto contraste ideal para iluminación diurna y salas bien iluminadas.
* **🌙 Modo Oscuro**: Tema oscuro de bajo brillo optimizado para boxes, dirección de carrera y pantallas para el público.

---

## 🌐 2. Idioma y Localización

* **Selector de Idioma**: Cambie el idioma de la aplicación en cualquier momento.
* **Idiomas Disponibles**: Español, Inglés, Alemán (*Deutsch*), Francés (*Français*), Italiano (*Italiano*) y Portugués (*Português*).
* **Predeterminado del Sistema**: Seleccione *Sistema* para seguir el idioma predeterminado de su dispositivo.

---

## 🖥️ 3. Configuración de Servidor y Red

Estos parámetros controlan la comunicación a través de su red Wi-Fi local. Race Director puede funcionar como servidor o cliente tanto en Desktop como en Android:
* **En Desktop**: El servidor local está activado por defecto.
* **En Android**: El servidor local está **desactivado por defecto** para ahorrar batería y recursos. Cuando está desactivado, Android funciona como un cliente ligero. Para alojar carreras directamente en su dispositivo Android, active **Iniciar servidor local**.

El significado de los campos varía según si el servidor está **ACTIVADO** o **DESACTIVADO**:

### Cuando el Servidor está ACTIVADO (Este Dispositivo es el Servidor Principal)
Utilice este modo cuando este ordenador o dispositivo Android dirige la carrera, guarda los datos y se conecta a la cámara:
* **Iniciar servidor local**: Mantener **ACTIVADO**.
* **Puerto del Servidor** (Por defecto: `8077`): El canal de comunicación en **este dispositivo** al que se conectan los demás dispositivos.
* **Nombre de Servicio WebSocket** (Por defecto: `racedirector`): El nombre de red de **este dispositivo**. Cuando **Gepetto Lap Counter** se ejecuta en un televisor, su modo **Billboard** puede conectarse automáticamente a este nombre sin tener que escribir direcciones IP. Otras pantallas de público también utilizan este nombre.
* **Dirección IP Local**: Muestra la dirección IP de **este dispositivo** en la red local como referencia (en gris claro).

### Quando el Servidor está DESACTIVADO (Este Dispositivo es un Cliente / Pantalla Secundaria)
Utilice este modo cuando este ordenador o dispositivo Android solo se usa como pantalla conectada a otro dispositivo principal que ya está dirigiendo la carrera:
* **Iniciar servidor local**: Cambiar a **DESACTIVADO**.
* **Puerto del Servidor**: El puerto del **servidor de carreras remoto** (por defecto: `8077`).
* **Nombre de Servicio WebSocket**: El nombre del **servidor de carreras remoto** para búsqueda automática (por defecto: `racedirector`).
* **Dirección IP del Servidor**: La dirección IP del **servidor de carreras remoto**. Introducir la IP solo es necesario si la conexión automática por nombre no funciona en su red.

---

## ⚠️ 4. Zona de Peligro y Gestión de Base de Datos

*(Solo Administradores / Admin Only)*

Gestione sus datos de carrera, copias de seguridad e integridad del sistema:
* **Exportar BD (Export DB)**: Guarda la base de datos activa en un único archivo comprimido `.zip` para respaldo seguro, cambio de ordenador o archivado.
* **Importar BD (Import DB)**: Restaura una copia de seguridad `.zip` previamente guardada asignándole el nombre que desee.
* **Restablecer a Valores de Fábrica (Reset DB)**: Restablece la base de datos a sus valores iniciales limpios de fábrica con pistas, pilotos y formatos de demostración.

> **📱 Android — Archivos y Carpetas:**
> Todos los archivos se guardan y leen desde la carpeta **Descargas** de su dispositivo. Se utilizan nombres fijos para que no aparezca ningún cuadro de diálogo de selección de archivos:
> - **Exportar BD** guarda como: `racedirector_backup.zip` *(cada exportación sobrescribe el archivo anterior)*
> - **Importar BD** busca: `racedirector_backup.zip` en Descargas
> - **Exportar Configuración** guarda como: `gepettoracedirector_settings.json` *(cada exportación sobrescribe el archivo anterior)*
> - **Importar Configuración** busca: `gepettoracedirector_settings.json` en Descargas
>
> Para restaurar una copia de seguridad desde otro dispositivo, copie el archivo `.zip` a su carpeta Descargas y cámbiele el nombre a `racedirector_backup.zip` antes de pulsar Importar.

