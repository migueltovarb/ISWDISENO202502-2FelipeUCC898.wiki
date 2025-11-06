# 💰 Bienvenido a la Wiki del Backend del Sistema de Control de Gastos Personales 📊

## 📌 Contexto del Proyecto

Esta wiki es el espacio oficial para la documentación del **backend del Sistema de Control de Gastos Personales**.  
El proyecto se desarrolla como parte de un ejercicio académico de **Ingeniería de Software**, con el objetivo de construir una aplicación backend moderna, modular y escalable que permita a los usuarios **registrar, clasificar y analizar sus ingresos y gastos** personales.

Este sistema busca fomentar la educación financiera y la toma de decisiones informadas, ofreciendo una herramienta práctica y adaptable tanto para uso educativo como para su futura implementación en entornos reales.

---

## 🎯 Objetivo General

Construir un **API Backend RESTful** que sirva como núcleo del **Sistema de Control de Gastos Personales**, permitiendo:

- El registro seguro de usuarios.  
- La gestión de ingresos y gastos categorizados.  
- La edición y eliminación de transacciones.  
- La generación de reportes financieros personalizados.  
- La visualización de balances mensuales o por categoría.

El backend está diseñado bajo principios de **bajo acoplamiento**, **alta cohesión** y **buenas prácticas de arquitectura de software**, asegurando facilidad de mantenimiento y escalabilidad futura.

---

---
## 🧠Historias de usuario

# Historias de Usuario

## Módulo 1: Autenticación y Gestión de Perfil

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|---------------------|-------------|--------------------------|-----------|
| [HU001](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/1)| Registro de usuario | Como usuario nuevo, quiero registrarme con mi nombre, correo y contraseña, para crear mi cuenta personal en el sistema. | - El sistema debe mostrar un formulario con los campos: Nombre (mínimo 3 caracteres), Correo electrónico (obligatorio), Contraseña (mínimo 8 caracteres, con una mayúscula, una minúscula y un número).<br>- El sistema debe validar que el correo no esté registrado previamente.<br>- Si los datos son válidos, el sistema crea la cuenta y redirige al usuario a la página principal.<br>- Si ocurre un error, se debe mostrar un mensaje descriptivo. | Must Have |
| [HU002](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/2)| Inicio de sesión | Como usuario registrado, quiero iniciar sesión con mis credenciales, para acceder a mi información financiera. | - El sistema debe permitir autenticarse usando correo y contraseña.<br>- Si las credenciales son válidas, se debe generar un token de sesión.<br>- Si el correo o la contraseña son incorrectos, mostrar el mensaje: "Correo o contraseña incorrectos. Intenta nuevamente."<br>- Mantener la sesión activa mientras el usuario no cierre sesión. | Must Have |
| [HU003](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/3)| Recuperar contraseña | Como usuario, quiero una opción para recuperar mi contraseña en caso de olvidarla, para poder acceder nuevamente a mi cuenta. | - Debe existir una opción "¿Olvidaste tu contraseña?" en la pantalla de inicio de sesión.<br>- El sistema debe solicitar el correo electrónico registrado.<br>- Se debe enviar un enlace de recuperación al correo del usuario.<br>- El enlace permitirá registrar una nueva contraseña cumpliendo con las reglas de seguridad. | Must Have |
| [HU004](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/4)| Cerrar sesión | Como usuario, quiero cerrar mi sesión en el sistema, para proteger mis datos o cambiar de cuenta. | - El sistema debe ofrecer un botón de "Cerrar sesión".<br>- Al hacerlo, el token de autenticación debe invalidarse.<br>- El sistema debe redirigir al usuario a la pantalla de inicio. | Must Have |

## Módulo 2: Gestión de Transacciones

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|---------------------|-------------|--------------------------|-----------|
| [HU005](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/5)| Registrar ingreso | Como usuario, quiero registrar un ingreso con su respectiva categoría, descripción y monto, para llevar control de mis ganancias. | - El formulario debe incluir: Categoría, Descripción, Monto.<br>- Todos los campos obligatorios deben ser validados.<br>- El sistema debe almacenar el ingreso correctamente y confirmar su registro. | Must Have |
| [HU006](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/6)| Registrar Gasto | Como usuario, quiero registrar un gasto con su respectiva categoría, descripción y monto, para llevar el control de mis egresos. | - El formulario debe permitir ingresar Monto, Descripción, Categoría.<br>- Los campos deben validarse antes de guardar.<br>- El sistema debe guardar el gasto y devolver una confirmación. | Must Have |
| [HU007](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/7)| Editar transacción | Como usuario, quiero editar un ingreso o gasto registrado, para corregir errores o actualizar información. | - El sistema debe permitir editar los campos de monto, descripción, categoría.<br>- Solo el propietario de la transacción podrá editarla.<br>- Al guardar los cambios, se mostrará una confirmación de éxito. | Should Have |
| [HU008](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/8)| Eliminar transacción | Como usuario, quiero eliminar un ingreso o gasto, para mantener actualizada mi información financiera. | - El sistema debe solicitar confirmación antes de eliminar.<br>- La transacción debe eliminarse permanentemente de la base de datos.<br>- Mostrar mensaje: "Transacción eliminada correctamente." | Should Have |
| [HU009](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/9)| Listar ingresos y gastos | Como usuario, quiero ver el listado de ingresos y gastos, para analizar mis movimientos financieros. | - El sistema debe listar todas las transacciones del usuario autenticado.<br>- Las transacciones deben poder filtrarse por tipo o categoría.<br>- Debe mostrarse la fecha, monto y descripción de cada registro. | Must Have |

## Módulo 3: Gestión de Categorías

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|---------------------|-------------|--------------------------|-----------|
| [HU010](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/10)| Crear categorías personalizadas | Como usuario, quiero crear nuevas categorías de ingresos y gastos, para personalizar mi control financiero. | - El sistema debe permitir registrar un nombre único para la categoría.<br>- Si el nombre ya existe, se mostrará un mensaje de error.<br>- La categoría debe asociarse al usuario que la creó. | Should Have |
| [HU011](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/11)| Editar categorías | Como usuario, quiero editar categorías existentes, para ajustarlas a mis necesidades. | - El sistema debe permitir modificar el nombre de la categoría.<br>- No se pueden duplicar nombres de categoría.<br>- Al guardar, debe mostrarse una confirmación exitosa. | Should Have |
| [HU012](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/12)| Eliminar categorías | Como usuario, quiero eliminar categorías que ya no uso, para mantener organizado el sistema. | - Solo se pueden eliminar categorías que no estén asociadas a transacciones activas.<br>- Debe pedirse confirmación antes de eliminar.<br>- Mostrar mensaje: "Categoría eliminada exitosamente." | Should Have |

## Módulo 4: Reportes y Análisis

| ID | Historia de Usuario | Descripción | Criterios de Aceptación | Prioridad |
|----|---------------------|-------------|--------------------------|-----------|
| [HU013](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/13)| Generar reporte mensual | Como usuario, quiero generar un reporte mensual de ingresos y gastos, para conocer mi balance financiero. | - El usuario debe poder seleccionar el mes y año del reporte.<br>- El sistema debe calcular totales de ingresos, gastos y balance.<br>- El resultado se mostrará en formato JSON o tabla visual. | Could Have |
| [HU014](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/14)| Desglose por categoría | Como usuario, quiero ver un desglose de mis gastos e ingresos por categoría, para identificar patrones de consumo. | - El reporte debe agrupar transacciones por categoría.<br>- Debe mostrar el total por categoría y su porcentaje del total. | Could Have |
| [HU015](https://github.com/migueltovarb/ISWDISENO202502-2FelipeUCC898/issues/15)| Listado general de movimientos | Como usuario, quiero ver el listado general de ingresos y gastos, para tener una vista consolidada de mis movimientos financieros. | - Debe combinar ingresos y gastos en una misma lista ordenada por fecha.<br>- Cada registro debe mostrar tipo, categoría, monto y descripción.<br>- Permitir añadir mas transacciones. | Could Have |
---

## 🛠 Alcance y Funcionalidades Clave

El sistema backend ofrecerá soporte para las siguientes operaciones:

- **Gestión de Usuarios**: Registro, autenticación e inicio de sesión seguro.  
- **Gestión de Transacciones**: Creación, listado, edición y eliminación de ingresos y gastos.  
- **Gestión de Categorías**: Creación y clasificación de categorías personalizadas.  
- **Generación de Reportes**: Balance financiero mensual y por categoría.  
- **Seguridad y Autenticación**: Implementación de tokens (JWT) para sesiones seguras.  

Cada funcionalidad se implementará utilizando peticiones **GET, POST, PUT y DELETE** desde herramientas como **Postman**, simulando el consumo de la API.

---

## 💻 Tecnologías y Arquitectura

El backend está construido con tecnologías modernas y orientadas a servicios:

- **Lenguaje:** Java 17  
- **Framework:** Spring Boot  
- **Gestor de dependencias:** Maven  
- **Base de datos:** NoSQL Mongo DB
- **Pruebas y peticiones:** Postman  
- **Control de versiones:** Git & GitHub  
- **Contenedores:** Docker (en implementación futura)

El diseño del sistema sigue los lineamientos de una **arquitectura en capas**, separando la lógica de negocio, la persistencia de datos y la capa de presentación (API REST).

---

## 🚧 Estado Actual

El proyecto se encuentra actualmente en **fase de desarrollo del backend**.  
Los requerimientos funcionales y el modelo UML se encuentran definidos, y se están implementando los **endpoints principales para usuarios, transacciones y reportes**.

Esta wiki se actualizará constantemente conforme avance el desarrollo e integración del sistema.

---

## 📚 Organización de la Wiki

Para facilitar la navegación, esta wiki se organiza en las siguientes secciones:

- [**Requerimientos Funcionales**](https://github.com/tuusuario/tu-repo/wiki/Requerimientos-Funcionales)  
- [**Historias de Usuario y User Story Map**](https://github.com/tuusuario/tu-repo/wiki/Historias-de-Usuario)  
- [**Modelos y Diagramas UML**](https://github.com/tuusuario/tu-repo/wiki/Diagramas-UML)  
- [**Arquitectura del Sistema**](https://github.com/tuusuario/tu-repo/wiki/Arquitectura)  
- [**Endpoints y Ejemplos en Postman**](https://github.com/tuusuario/tu-repo/wiki/Endpoints-Postman)  

---

✍️ **Autor:** Felipe Narváez  
🎓 **Proyecto académico — Ingeniería de Software, 2025**  
📆 **Estado:** En desarrollo  
