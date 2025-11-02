# 📋 Requerimientos Funcionales del Backend

Esta sección describe los requerimientos funcionales identificados para el sistema de **Gestión de Gastos Personales**, los cuales definen el comportamiento esperado del sistema desde la perspectiva del usuario final.

| **ID** | **Nombre del Requerimiento** | **Descripción** | **Prioridad** | **Entradas** | **Salidas** |
|:-------:|:-----------------------------|:----------------|:--------------|:--------------|:-------------|
| **RF-01** | Registrar usuario | El sistema debe permitir registrar un nuevo usuario con datos básicos (nombre, correo, contraseña). | Alta | Datos del usuario (JSON vía POST) | Confirmación de registro / Error de validación |
| **RF-02** | Iniciar sesión | El sistema debe permitir a los usuarios autenticarse mediante correo y contraseña. | Alta | Credenciales de acceso | Token de sesión / Mensaje de error |
| **RF-03** | Registrar ingreso | El sistema debe permitir al usuario registrar un ingreso, indicando monto, fecha y categoría. | Alta | Datos del ingreso (POST JSON) | Confirmación de registro / Error |
| **RF-04** | Registrar gasto | El sistema debe permitir al usuario registrar un gasto, indicando monto, fecha, categoría y descripción. | Alta | Datos del gasto (POST JSON) | Confirmación de registro / Error |
| **RF-05** | Listar ingresos | El sistema debe permitir consultar todos los ingresos registrados por el usuario. | Alta | Solicitud de listado (GET) | Lista de ingresos en JSON |
| **RF-06** | Listar gastos | El sistema debe permitir consultar todos los gastos registrados por el usuario. | Alta | Solicitud de listado (GET) | Lista de gastos en JSON |
| **RF-07** | Generar reporte | El sistema debe permitir generar un reporte mensual con el balance de ingresos y gastos. | Alta | Parámetros de fecha (GET) | Reporte en JSON (totales por categoría) |
| **RF-08** | Editar transacción | El sistema debe permitir modificar los datos de un ingreso o gasto previamente registrado. | Media | ID de transacción + nuevos datos (PUT) | Confirmación de actualización / Error |
| **RF-09** | Eliminar transacción | El sistema debe permitir eliminar un ingreso o gasto registrado. | Media | ID de transacción (DELETE) | Confirmación de eliminación / Error |

---

### 🧩 Notas adicionales

- Todos los endpoints deben seguir buenas prácticas RESTful.  
- Las operaciones de creación, edición y eliminación requieren autenticación previa (token de sesión).  
- Las respuestas del sistema deben estar estructuradas en formato **JSON**, garantizando claridad en los mensajes de éxito o error.

