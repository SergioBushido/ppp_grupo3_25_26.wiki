# 📅 Funcionamiento del Calendario
El módulo de turnos se basa en un calendario interactivo, disponible tanto para empleados como para administradores, con diferencias de permisos según el rol del usuario.

## 🗓️ Opciones Disponibles
* Vista mensual
* Vista semanal

## Comportamiento del Calendario
El calendario realiza de forma automática las siguientes funciones:

* Calcula dinámicamente los días visibles (inicio y fin de semana).
* Resalta el día actual.
* Distingue visualmente los días pertenecientes al mes actual de los días adyacentes.
Muestra de forma gráfica:
    - Turnos asignados.
    - Vacaciones aprobadas.
    - Días libres (domingos sin turno ni vacaciones).

## Visualización de Turnos y Vacaciones
### Por cada día del calendario:

* Iconos colores diferenciados según el tipo:
    - Mañana.
    - Tarde.
    - Noche.

* Vacaciones
Bloque visual con la etiqueta “Vacaciones”.

* Libre
Día sin asignaciones (condición especial aplicada a los domingos).

### 📌 Al seleccionar un día
* Se muestra el detalle de los turnos asignados.
* En modo administrador, además:
    - Se visualiza el nombre del empleado.
    - Se habilita el acceso a la asignación de nuevos turnos.


## ➕ Asignación de Turnos (Individual)
El administrador puede:
1. Seleccionar un día.
2. Elegir un empleado.
3. Seleccionar el tipo de turno.
4. Confirmar la asignación.

## ✅ Validaciones Automáticas
Antes de crear un turno, el sistema valida:
* ❌ Que no exista ya un turno asignado ese día para el empleado.
* ❌ Que el empleado no esté de vacaciones aprobadas ese día.
* ✅ Muestra mensajes claros de error o éxito según el resultado.


## 🧑‍💼 Asignación Masiva de Turnos (Administrador)
El sistema incluye la posibilidad de:
* Seleccionar un empleado.
* Seleccionar el tipo de turno mediante botones:
    - Mañana
    - Tarde
    - Noche
    - Vacaciones
    - Borrado
* Y "Pintar/seleccionar" los turnos directamente sobre el calendario.

Una vez finalizada la planificación, se realiza el guardado todos los cambios.

## 🔄 Durante el guardado
El sistema hacer automáticamente las acciones:

* Elimina los turnos previos del día.
* Crea nuevos turnos en bloque.
* Genera solicitudes de vacaciones automáticas si se han marcado días completos.
* Omite automáticamente los días con conflicto (vacaciones ya aprobadas).


## 📋 Copia de Turnos entre Semanas
Funcionalidad adicional disponible para administradores:

* Copiar la planificación de la semana anterior.
* Detección automática de conflictos:
    - Vacaciones aprobadas.
    - Turnos duplicados.

Antes de aplicar los cambios:
* Se muestra un resumen detallado.
* Solo se copian los turnos válidos, omitiendo los conflictivos.