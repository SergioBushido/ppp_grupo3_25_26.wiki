# Reportes y Auditoría Administrativa 📊

Esta sección detalla las herramientas de control y generación de documentos oficiales incluidas en el Panel de Administración.

## 📋 Monitor de Fichajes (Real-time)
El administrador dispone de una línea de tiempo (Timeline) donde puede auditar:
- **Entradas y Salidas**: Hora exacta de registro de cada empleado.
- **Estado en Vivo**: Indicadores visuales de quién está actualmente en su jornada.
- **Filtrado Dinámico**: Búsqueda por nombre de empleado y navegación por fechas.

## 📄 Exportación Mensual a PDF
Se ha implementado un motor de generación de reportes basado en `expo-print` y `expo-sharing`.

### Características del Reporte:
- **Formato Profesional**: Orientación horizontal (Landscape) en A4.
- **Cuadrícula de 31 días**: Visualización de turnos (M/T/N) y Vacaciones (V).
- **Resumen Estadístico**: Cálculo automático de totales por empleado.
- **Validación**: Espacios predefinidos para Firma de Administración y Sello de Empresa.
- **Distribución**: Permite compartir el documento directamente por WhatsApp, Email o imprimirlo desde el dispositivo móvil.
