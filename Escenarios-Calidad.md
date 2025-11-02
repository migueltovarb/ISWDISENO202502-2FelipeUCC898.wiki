# ⚙️ Escenarios de Calidad del Sistema de Gestión de Gastos

Esta sección define los escenarios de calidad que aseguran que el sistema cumpla con los niveles deseados de rendimiento, disponibilidad, seguridad, usabilidad, mantenibilidad y escalabilidad.  
Cada escenario describe una situación concreta, su estímulo, respuesta esperada y medida de éxito.

---

| Nº | **Atributo de calidad** | **Estímulo** | **Fuente** | **Ambiente** | **Respuesta esperada** | **Medida de éxito** | **Prioridad** |
|:--:|:--------------------------|:-------------|:------------|:--------------|:-----------------------|:--------------------|:---------------|
| 1 | **Rendimiento** | Registrar una transacción | Usuario autenticado | Normal (10k registros) | Operación guardada sin error | ≤ 2 s | Alta |
| 2 | **Rendimiento** | Consultar todas las transacciones | Usuario autenticado | Carga media | Lista mostrada completa | ≤ 3 s | Alta |
| 3 | **Disponibilidad** | Falla de conexión a MongoDB | Aplicación backend | Falla temporal BD | Mensaje de error sin caída del sistema | Reconexión < 30 s | Alta |
| 4 | **Seguridad** | Intento de acceso sin token o con token inválido | Usuario externo | Normal | Bloqueo de acceso y respuesta HTTP 401 | Sin fuga de datos / sin acceso a recursos protegidos | Alta |
| 5 | **Seguridad** | Robo o exposición de contraseña | Usuario malintencionado | Normal | Contraseña cifrada en base de datos (BCrypt) | No reversible / no expuesta en texto plano | Alta |
| 6 | **Usabilidad** | Usuario nuevo interactúa con el formulario de registro | Usuario no autenticado | Normal | Campos y mensajes claros, errores validados en tiempo real | Completa el registro sin errores en < 2 min | Media |
| 7 | **Mantenibilidad** | Se requiere agregar un nuevo tipo de transacción o categoría | Desarrollador backend | Normal | Modificación sin alterar otras capas del sistema | ≤ 4 horas de implementación y pruebas | Media |
| 8 | **Escalabilidad** | Incremento de usuarios concurrentes de 100 a 1000 | Servidor backend | Carga alta | Sistema continúa operando con tiempos aceptables | Degradación < 20% del rendimiento | Media |
| 9 | **Fiabilidad** | Caída del servidor durante una transacción | Sistema backend | Falla temporal | Transacción no duplicada ni perdida parcialmente | Recuperación automática / sin corrupción de datos | Alta |
| 10 | **Compatibilidad** | Acceso desde diferentes navegadores o dispositivos | Usuario final | Normal | Interfaz y funcionalidades operativas en todos los entornos | Soporte para Chrome, Edge, Firefox, Android | Media |

---

### 🧩 Notas adicionales

- Los tiempos de respuesta se miden en condiciones controladas, bajo un entorno de pruebas con carga media.  
- Las medidas de éxito pueden ser ajustadas durante la fase de pruebas de rendimiento o despliegue.  
- Todos los escenarios buscan garantizar la estabilidad, seguridad y eficiencia del sistema frente a distintos estímulos internos y externos.

