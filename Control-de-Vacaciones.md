## 🚶 Flujo de Solicitud (Empleado)

1. El empleado accede a *Mis Vacaciones*.
2. Puede ver:
   - Días disponibles.
   - Solicitudes aprobadas.
   - Solicitudes pendientes.

3. Puede:
   - Crear una nueva solicitud.
   - Cancelar solicitudes pendientes.

🔄 Las solicitudes se cargan:
* Al iniciar la pantalla.
* Al volver a la pantalla (focus).
* Al cambiar los días disponibles del usuario.


## 📌 Estados de Vacaciones

Cada solicitud puede estar en uno de los siguientes estados:

* ⏳ Pending → Pendiente de aprobación.
* ✅ Approved → Aprobada.
* ❌ Rejected / cancelada.

**Los estados se reflejan en:**
* En el listado.
* Los indicadores superiores.
* El calendario de turnos.


## 🧑‍💼 Gestión de Vacaciones (Administrador)

Desde el panel de administración se puede:

* Ver todas las solicitudes.
* Aprobar solicitudes.
* Rechazar solicitudes.
* Cancelar o reactivar solicitudes.
* Eliminar solicitudes definitivamente.

⚠️ Cada acción:
* Solicita confirmación mediante modal.
* Actualiza automáticamente los datos visibles.


## Validaciones Clave

* Un empleado no puede tener turnos durante vacaciones aprobadas.
* Los días disponibles se actualizan al aprobar o cancelar vacaciones.
* Las vacaciones generadas desde turnos se aprueban automáticamente.