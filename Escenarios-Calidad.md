# ⚙️ Escenarios de Calidad del Sistema de Gestión de Gastos

Esta sección define los escenarios de calidad que aseguran que el sistema cumpla con los niveles deseados de rendimiento, disponibilidad, seguridad, usabilidad, mantenibilidad y escalabilidad.  
Cada escenario describe una situación concreta, su estímulo, respuesta esperada y medida de éxito.

| Nº | Atributo de calidad | Estímulo | Fuente | Ambiente | Respuesta esperada | Medida de éxito | Prioridad |
|----|----------------------|----------|---------|-----------|--------------------|-----------------|------------|
| 1  | Rendimiento | Registrar una transacción | Usuario autenticado | Normal (10k registros) | Operación guardada sin error | ≤ 2 segundos | Alta |
| 2  | Rendimiento | Consultar todas las transacciones | Usuario autenticado | Carga media (50k registros) | Lista mostrada completa | ≤ 3 segundos | Alta |
| 3  | Disponibilidad | Falla de conexión a MongoDB | Aplicación backend | Falla temporal BD | Mensaje de error sin caída | Reconexión ≤ 30 segundos | Alta |
| 4  | Seguridad | Intento de acceso sin autenticación | Usuario externo | Normal | Acceso denegado | 100% de intentos no autorizados bloqueados | Alta |
| 5  | Seguridad | Intento de inyección SQL o NoSQL | Usuario malicioso | Normal | Solicitud rechazada | 100% de intentos detectados y bloqueados | Alta |
| 6  | Usabilidad | Usuario crea su primera transacción | Nuevo usuario | Normal | Tarea completada sin asistencia | ≥ 90% de usuarios completan sin ayuda | Media |
| 7  | Mantenibilidad | Se requiere actualización de dependencias | Desarrollador | Desarrollo | Sistema actualizable sin errores | Tiempo de actualización ≤ 15 minutos | Media |
| 8  | Escalabilidad | Aumento del 100% en usuarios activos | Sistema backend | Alta demanda | Sistema mantiene tiempos de respuesta estables | Degradación ≤ 10% del rendimiento base | Alta |
| 9  | Fiabilidad | Error inesperado durante registro | Sistema | Normal | Registro revertido y log generado | 0 pérdida de datos | Alta |
| 10 | Compatibilidad | Acceso desde navegadores diferentes (Chrome, Edge, Firefox) | Usuario autenticado | Normal | Interfaz y funciones operativas | 100% de compatibilidad en navegadores soportados | Media |
| 11 | Portabilidad | Despliegue en otro entorno (local a nube) | Desarrollador | Migración | Sistema operativo correctamente | Tiempo de despliegue ≤ 20 minutos | Media |
| 12 | Disponibilidad | Fallo del servidor backend | Sistema | Alta carga | Reinicio automático sin pérdida de datos | Recuperación ≤ 60 segundos | Alta |
| 13 | Usabilidad | Usuario filtra transacciones por categoría | Usuario autenticado | Normal | Lista filtrada correctamente | ≤ 2 segundos | Alta |
| 14 | Mantenibilidad | Se requiere agregar nueva categoría de gasto | Desarrollador | Desarrollo | Cambio realizado sin romper otras funciones | ≤ 10 líneas modificadas y sin fallos | Media |
| 15 | Seguridad | Uso de token JWT vencido | Usuario autenticado | Normal | Solicitud rechazada y sesión cerrada | 100% de tokens vencidos rechazados | Alta |

### 🧩 Notas adicionales

- Los tiempos de respuesta se miden en condiciones controladas, bajo un entorno de pruebas con carga media.  
- Las medidas de éxito pueden ser ajustadas durante la fase de pruebas de rendimiento o despliegue.  
- Todos los escenarios buscan garantizar la estabilidad, seguridad y eficiencia del sistema frente a distintos estímulos internos y externos.

