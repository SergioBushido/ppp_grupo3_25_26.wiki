
### Arquitectura del Sistema

TransferLog sigue una arquitectura cliente-servidor basada en **Backend as a Service (BaaS)**, separando la capa de presentación móvil, la lógica de negocio y los servicios en la nube.

### Stack tecnológico

* **Frontend móvil:** Framework multiplataforma para Android/iOS.
* **Backend:** Supabase.
* **Base de datos:** Supabase.
* **Autenticación:** Supabase Auth.

* **Control de versiones:** Git + GitHub.
* **Entorno de desarrollo:** VS Code / Supabase Web.

### Estructura del proyecto

```text
ppp_grupo3_25_26/
├── expo/              # Configuración y archivos generados por Expo
├── assets/            # Recursos estáticos: imágenes, iconos, fuentes y splash
├── node_modules/      # Dependencias instaladas por npm
├── src/               # Código fuente principal de la aplicación
│   ├── components/    # Componentes reutilizables de interfaz (botones, cards, inputs, modales)
│   ├── config/        # Configuración global y variables de entorno
│   ├── context/       # Gestión de estado global mediante Context API (usuario y sesión)
│   ├── database/      # Consultas, modelos y operaciones CRUD con Supabase/PostgreSQL
│   ├── lib/           # Conexión con supabase
│   ├── navigation/    # Navegación entre pantallas (stacks, tabs, rutas protegidas)
│   ├── screens/       # Pantallas principales de la app (login, calendario, vacaciones, admin)
│   └── theme/         # Estilos globales, colores, tipografías y diseño visual
```

#### Descripción detallada

##### expo/

Contiene archivos internos y configuraciones usadas por **Expo** para compilar y ejecutar la aplicación móvil. Puede incluir ajustes de plataforma, caché y metadatos del proyecto.

##### assets/

Almacena todos los recursos gráficos utilizados por la aplicación:

* Logo corporativo
* Iconos
* Imágenes de interfaz
* Fuentes personalizadas
* Pantalla de carga 

##### node_modules/

Directorio generado automáticamente al ejecutar `npm install`. Incluye todas las librerías externas necesarias para el funcionamiento del proyecto. No se modifica manualmente.

##### src/

Carpeta principal donde se organiza todo el código desarrollado por el equipo.

##### src/components/

Incluye piezas visuales reutilizables para mantener una interfaz modular y limpia. Ejemplos:

* Botón personalizado
* Tarjeta de empleado
* Selector de fechas
* Modal de confirmación

##### src/config/

Centraliza parámetros globales del sistema:


* Variables de entorno


##### src/context/

Gestiona información compartida entre pantallas sin necesidad de pasar datos manualmente entre componentes. Ejemplos:

* Usuario autenticado
* Sesión activa
* Estado global de la app

##### src/database/

Agrupa todo el acceso a datos y la comunicación con la base de datos:

* Consultas SQL
* Inserciones y actualizaciones
* Gestión de tablas
* Servicios para empleados, turnos y vacaciones

##### src/lib/

Funciones auxiliares reutilizables que apoyan la lógica principal. Ejemplos:

* Configuración de Supabase y conexión con la base de datos, autenticación y servicios.


##### src/navigation/

Define cómo se mueve el usuario dentro de la aplicación:

* Navegación por pestañas
* Pantallas
* Rutas privadas según rol
* Redirecciones tras login

##### src/screens/

Contiene las vistas completas que interactúan con el usuario. Ejemplos:

* Pantalla de inicio de sesión
* Calendario de turnos
* Solicitud de vacaciones
* Panel de administración

##### src/theme/

Contiene el diseño visual y estilo general de la aplicación:

* Paleta de colores
* Tipografías
* Espaciados
* Estilos reutilizables
* Diseño coherente en toda la app

### Flujo general

1. El usuario inicia sesión desde la app.
2. Supabase valida la identidad.
3. La app consulta o modifica datos en PostgreSQL.
4. Los cambios se sincronizan en tiempo real con otros dispositivos.
5. Las reglas de acceso dependen del rol del usuario.

### Frontend

Aplicación móvil multiplataforma.

### Backend as a Service

Se utiliza **Supabase** para:

* Autenticación
* Base de datos PostgreSQL
* Sincronización en tiempo real
* Seguridad y control de acceso

### Tecnologías previstas

* IDE: VS Code / Supabase Web
* PostgreSQL
* Supabase Auth
* Framework móvil

---

## Base de Datos

### Tablas principales

#### employees

* id
* name
* email
* password
* role
* available_days
* created_at



#### shifts

* id
* employee_id
* date
* shift_type
* notes

#### vacations

* id
* employee_id
* start_date
* end_date
* reason
* status (pending, approved, rejected)
* requested_at


---

## Funcionalidades

### Gestión de empleados

Añadir, edición y consulta de empleados.

### Gestión de turnos

* Vista semanal y mensual
* Colores por tipo de turno
* Cambios visibles en tiempo real

### Vacaciones

* Solicitud de fechas
* Validación por administrador
* Control automático de días disponibles

### Multi-dispositivo

Los cambios realizados por administración se reflejan al instante en todos los dispositivos conectados.

---

## Roles de Usuario

### Empleado

* Consultar horario
* Solicitar vacaciones
* Ver estado de solicitudes

### Administrador

* Gestionar empleados
* Asignar turnos
* Aprobar/rechazar vacaciones
* Editar días disponibles

---

## Pantallas

### Inicio

Incluye las estadísticas generales los empleados y el acceso principal al resto de pantallas.

### Horario

Calendario con visualización de turnos en formato semanal o mensual.

### Vacaciones

Listado de solicitudes con totales, aprobadas y pendientes, más botón para añadir una nueva con fechas y motivo opcional.

### Panel de Administración

Gestión completa del sistema, incluye empleados, turnos y vacaciones.

---
