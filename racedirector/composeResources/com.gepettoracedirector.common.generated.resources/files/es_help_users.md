# 🛡️ Setup de Usuarios (`Setup -> Usuarios`)

La pantalla del **Setup de Usuarios** permite administrar las cuentas de usuario, credenciales y roles de acceso guardados en la base de datos activa.

## Roles / Tipos de Usuario
* **Admin**: Acceso completo al sistema, controles administrativos y gestión de usuarios.
* **Director**: Capacidades de director de carrera para gestionar carreras, eventos, mangas y telemetría.
* **Ninguno (None)**: Acceso básico de observador / espectador.

## Campos de Cuenta y Reglas
* **ID de Usuario**: Identificador único de inicio de sesión (3 a 32 caracteres, alfanumérico más `.`, `_`, `-`, sin espacios).
* **Contraseña**: Contraseña de la cuenta (mínimo 4 caracteres, hasta 64 caracteres).
* **Nombre**: Nombre para mostrar del usuario (1 a 64 caracteres).
* **Descripción**: Notas opcionales del usuario o rol.
* **Teléfono**: Número de teléfono de contacto opcional.
* **Correo Electrónico**: Dirección de correo electrónico opcional.
* **Tiempo de expiración de sesión**: Duración en horas antes de que caduquen las credenciales en clientes remotos (predeterminado: 24 horas). Admite ajustes preestablecidos (24 h, 7 días, 30 días, 1 año y Muy largo / 100 años).

## Funcionalidades
* **+ Añadir Usuario**: Registrar una nueva cuenta de usuario con selección de rol, expiración de sesión y validación de campos.
* **Editar Usuario**: Modificar nombre, contraseña, teléfono, correo, descripción, rol o expiración de sesión de un usuario existente.
* **Eliminar Usuario**: Eliminar de forma permanente la cuenta de usuario de la base de datos.

---

## 🔒 Reglas de Conexión y Seguridad
* **Servidor Local (Mismo Dispositivo)**:
  - Al ejecutar la aplicación en el mismo dispositivo que el servidor (Desktop o Android con servidor local activo), el usuario recibe automáticamente el rol **Admin**.
  - La opción de inicio de sesión se oculta porque los privilegios de administrador ya están activos.
* **Clientes Remotos (Web, Android Remoto, Escritorio Remoto)**:
  - Al conectarse a un servidor remoto, el cliente inicia con el rol **Ninguno** (invitado) a menos que existan credenciales válidas guardadas.
  - Aparece un botón **Iniciar Sesión** en la barra superior o de navegación.
  - Al iniciar sesión con credenciales válidas, el cliente adquiere el rol correspondiente (**Admin** o **Director**) y guarda la sesión localmente durante el tiempo configurado para ese usuario en la base de datos (predeterminado: 24 horas).
  - Una vez transcurrido el tiempo de expiración, las credenciales se borran automáticamente y el cliente regresa al modo **Ninguno** (invitado).
  - Al estar conectado, la opción cambia dinámicamente a **Cerrar Sesión**, permitiendo cerrar la sesión y eliminar credenciales en cualquier momento.
* **Cambio de Servidor**:
  - Cambiar a otro servidor reinicia automáticamente la sesión anterior.

---

## 📋 Acceso a Menús por Rol
* **Admin**: Acceso completo a todos los menús, configuraciones, Setup de Usuarios, Cargar Carrera y Búsqueda.
* **Director**: Acceso a todas las funciones, configuraciones, Cargar Carrera y Búsqueda (Setup de Usuarios está oculto).
* **Ninguno (None / Invitado)**: Acceso a Control de Carrera, Telemetría e Historial de Carreras. Todos los menús de configuración, Cargar Carrera, Búsqueda y Setup de Usuarios están ocultos.

---

## 🖥️ Control de Acceso por Pantalla
* **Pantalla de Control de Carrera (Sin carrera activa)**:
  - **Admin**: Opciones completas de configuración más el selector de Base de Datos activa.
  - **Director**: Opciones completas de configuración (el selector de Base de Datos está oculto).
  - **Ninguno (None / Invitado)**: Muestra únicamente el aviso pasivo "No hay carrera activa".
* **Pantalla de Control de Carrera (Carrera en curso)**:
  - **Admin y Director**: Controles interactivos completos (Pausa, Continuar, Siguiente Manga, Finalizar Carrera, menú de 3 puntos para guardar/exportar).
  - **Ninguno (None / Invitado)**: Modo de visualización pasivo de telemetría y clasificación (todos los botones de acción y el menú de 3 puntos están ocultos).
* **Pantalla de Configuración**:
  - **Admin**: Zona de Peligro (Exportar, Importar y Restablecer Base de Datos) visible.
  - **Director y Ninguno**: Zona de Peligro oculta.
