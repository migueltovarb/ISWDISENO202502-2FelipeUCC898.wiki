# 📚 Documentación de API - Sistema de Gestión Financiera

## 🌐 Información General

**URL Base Local:** `http://localhost:8080`
**Interfaz Swagger UI:** [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

---

## 🔒 Autenticación y Usuarios

Endpoints para registro, login y gestión básica de usuarios.

--

### 🔑 Autenticación (Login y Registro)

| Método | Endpoint | Descripción | Requiere Auth |
|--------|----------|-------------|---------------|
| `POST` | `/api/users/register` | **Registrar** nuevo usuario. | No |
| `POST` | `/api/users/login` | **Iniciar sesión** y obtener JWT. | No |

**Nota Importante de Seguridad:**
Todos los *endpoints* (excepto `/api/users/register`, `/api/users/login`, `/api/health` y Swagger) requieren:
1.  **Header de Autorización:** `Authorization: Bearer <JWT>`
2.  **Header Adicional:** `User-Id: <user.id>` (para las rutas que lo solicitan, ej. `POST /api/categories`).

---

### 👤 Gestión de Usuarios

| Método | Endpoint | Descripción | Requiere Auth |
|--------|----------|-------------|---------------|
| `GET` | `/api/users/{id}` | **Obtener** información del usuario por ID. | Sí |

---

## 💸 Transacciones

Gestión de transacciones (ingresos y gastos).

--

### 📝 Endpoints de Transacciones

| Método | Endpoint | Descripción | Requiere Auth | Headers Adicionales |
|--------|----------|-------------|---------------|---------------------|
| `POST` | `/api/transactions` | **Crear** nueva transacción. | Sí | `User-Id` |
| `GET` | `/api/transactions/user/{userId}` | **Obtener** todas las transacciones de un usuario. | Sí | Ninguno |
| `PUT` | `/api/transactions/{id}` | **Actualizar** una transacción por ID. | Sí | `User-Id` |
| `DELETE`| `/api/transactions/{id}` | **Eliminar** una transacción por ID. | Sí | `User-Id` |

---

## 🏷️ Categorías

Gestión de categorías de transacciones.

--

### 📝 Endpoints de Categorías

| Método | Endpoint | Descripción | Requiere Auth | Headers Adicionales |
|--------|----------|-------------|---------------|---------------------|
| `POST` | `/api/categories` | **Crear** nueva categoría. | Sí | `User-Id` |
| `GET` | `/api/categories/user/{userId}` | **Obtener** categorías de un usuario. | Sí | Ninguno |
| `PUT` | `/api/categories/{id}` | **Actualizar** una categoría por ID. | Sí | `User-Id` |
| `DELETE`| `/api/categories/{id}` | **Eliminar** una categoría por ID. | Sí | `User-Id` |

---

## 📊 Reportes

Reportes financieros y resúmenes.

--

### 📈 Endpoints de Reportes

| Método | Endpoint | Descripción | Requiere Auth | Headers Adicionales |
|--------|----------|-------------|---------------|---------------------|
| `GET` | `/api/reports/user/{userId}/summary` | Obtener **resumen financiero** del usuario (totales, balance). | Sí | Ninguno |
| `GET` | `/api/reports/user/{userId}/by-category` | Obtener **reporte de transacciones por categoría**. | Sí | Ninguno |

---

## ❤️ Health Check

Endpoint de estado de la aplicación.

--

### 🩺 Health Controller

| Método | Endpoint | Descripción | Requiere Auth |
|--------|----------|-------------|---------------|
| `GET` | `/api/health` | Verifica el estado de la aplicación. | No |

---

## ⚙️ Flujo Rápido de Uso (Ejemplo Postman)

El flujo típico comienza con el registro/login para obtener el token JWT y el `user.id`.

### 1. **Registro de Usuario** (Ejemplo)

| Parámetro | Valor de Ejemplo |
|---|---|
| **URL** | `POST http://localhost:8080/api/users/register` |
| **Headers** | `Content-Type: application/json` |
| **Body** | `{ "apodo": "felipe", "correo": "felipe@example.com", "contraseña": "miPassword123" }` |
| **Respuesta**| Retorna `token` (JWT) y el `user.id`. **Guardar ambos.** |

### 2. **Crear Categoría** (Ejemplo Protegido)

| Parámetro | Valor de Ejemplo |
|---|---|
| **URL** | `POST http://localhost:8080/api/categories` |
| **Headers** | `Content-Type: application/json` |
| **Headers** | `Authorization: Bearer <token>` |
| **Headers** | `User-Id: <user.id>` |
| **Body** | `{ "nombre": "Comida" }` |
| **Respuesta**| Retorna la categoría creada con su `id`. **Guardar el id de la categoría.** |

### 3. **Crear Transacción** (Ejemplo Protegido)

| Parámetro | Valor de Ejemplo |
|---|---|
| **URL** | `POST http://localhost:8080/api/transactions` |
| **Headers** | `Content-Type: application/json` |
| **Headers** | `Authorization: Bearer <token>` |
| **Headers** | `User-Id: <user.id>` |
| **Body** | `{ "tipoTransaccion": "GASTO", "categoriaId": "<id de categoría guardado>", "descripcion": "Cena", "monto": 45.50 }` |