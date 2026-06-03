# Servicios Backend — FitPlan v2.0

> [← Historias de Usuario](Historias-de-Usuario) | [Arquitectura →](Arquitectura)

---

## Descripción

FitPlan implementa un backend con **Spring Boot 3.2.5** y **MongoDB Atlas**.
Los servicios están organizados por módulo y expuestos como endpoints REST consumibles desde Postman.

**URL Base:** `http://localhost:8081`

---

## Módulo de Autenticación

### POST /api/auth/login
Autentica un usuario con correo y contraseña.

**Body:**
```json
{
    "correo": "admin@fitplan.com",
    "contrasena": "admin123"
}
```

**Respuesta exitosa:**
```json
{
    "mensaje": "Login exitoso",
    "id": "6a1f977ce62d6920db9e72bf",
    "nombre": "Administrador",
    "rol": "admin"
}
```

---

### POST /api/auth/registro
Registra un nuevo usuario regular.

**Body:**
```json
{
    "nombre": "Gabriel",
    "correo": "gabriel@fitplan.com",
    "contrasena": "password123"
}
```

**Respuesta exitosa:**
```json
{
    "mensaje": "Usuario registrado correctamente",
    "id": "6a1f977ce62d6920db9e72bf",
    "nombre": "Gabriel"
}
```

---

## Módulo de Usuarios

### POST /api/usuarios/{id}/perfil
Guarda o actualiza el perfil físico del usuario.

**Body:**
```json
{
    "peso": 72.5,
    "altura": 175.0,
    "edad": 20,
    "genero": "Masculino",
    "objetivo": "MASA_MUSCULAR"
}
```

**Objetivos disponibles:** `MASA_MUSCULAR` | `PERDER_GRASA` | `RESISTENCIA`

**Respuesta exitosa:**
```json
{
    "mensaje": "Perfil guardado",
    "imc": 23.67,
    "clasificacion": "Normal"
}
```

---

### GET /api/usuarios/{id}/perfil
Obtiene el perfil físico del usuario.

**Respuesta exitosa:**
```json
{
    "id": "...",
    "usuarioId": "...",
    "peso": 72.5,
    "altura": 175.0,
    "edad": 20,
    "genero": "Masculino",
    "objetivo": "MASA_MUSCULAR"
}
```

---

## Módulo de Rutinas

### POST /api/rutinas/generar
Genera una rutina con 6 ejercicios aleatorios según el objetivo.

**Body:**
```json
{
    "usuarioId": "ID_DEL_USUARIO",
    "objetivo": "MASA_MUSCULAR"
}
```

**Respuesta exitosa:**
```json
{
    "id": "...",
    "nombre": "Rutina Ganar masa muscular - 2026-06-03",
    "objetivo": "MASA_MUSCULAR",
    "completada": false,
    "ejercicioIds": ["...", "...", "...", "...", "...", "..."]
}
```

---

### GET /api/rutinas/{usuarioId}
Obtiene el historial de rutinas del usuario.

---

### PUT /api/rutinas/{id}/completar
Marca una rutina como completada.

**Respuesta exitosa:**
```json
{
    "mensaje": "Rutina completada",
    "id": "..."
}
```

---

## Módulo de Nutrición

### GET /api/nutricion/{usuarioId}
Calcula recomendación nutricional basada en fórmula Harris-Benedict.

**Respuesta exitosa:**
```json
{
    "objetivo": "Ganar masa muscular",
    "caloriasEstimadas": 3041,
    "proteinasGramos": 159.5,
    "carbohidratosGramos": 410.8,
    "grasasGramos": 84.5
}
```

---

## Módulo de Progreso

### POST /api/progreso
Registra una medición de peso corporal.

**Body:**
```json
{
    "usuarioId": "ID_DEL_USUARIO",
    "peso": 72.5,
    "notas": "Primera medicion"
}
```

---

### GET /api/progreso/{usuarioId}
Obtiene el historial de progreso del usuario ordenado por fecha.

---

## Módulo de Administración

### GET /api/admin/usuarios
Lista todos los usuarios del sistema.

---

### PUT /api/admin/usuarios/{id}/activar
Activa una cuenta de usuario.

**Respuesta exitosa:**
```json
{
    "mensaje": "Usuario activado"
}
```

---

### PUT /api/admin/usuarios/{id}/desactivar
Desactiva una cuenta de usuario.

**Respuesta exitosa:**
```json
{
    "mensaje": "Usuario desactivado"
}
```

---

## Colecciones MongoDB Atlas

| Colección | Descripción |
|---|---|
| `usuarios` | Cuentas del sistema con roles y estado |
| `perfiles_fisicos` | Datos físicos por usuario |
| `ejercicios` | Catálogo de 18 ejercicios semilla |
| `rutinas` | Rutinas generadas con ejercicios asignados |
| `registros_progreso` | Historial de peso corporal |

---

## Resumen de Endpoints

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/registro` | Registro |
| POST | `/api/usuarios/{id}/perfil` | Guardar perfil |
| GET | `/api/usuarios/{id}/perfil` | Ver perfil |
| POST | `/api/rutinas/generar` | Generar rutina |
| GET | `/api/rutinas/{usuarioId}` | Historial rutinas |
| PUT | `/api/rutinas/{id}/completar` | Completar rutina |
| GET | `/api/nutricion/{usuarioId}` | Recomendación nutricional |
| POST | `/api/progreso` | Registrar peso |
| GET | `/api/progreso/{usuarioId}` | Historial progreso |
| GET | `/api/admin/usuarios` | Listar usuarios |
| PUT | `/api/admin/usuarios/{id}/activar` | Activar usuario |
| PUT | `/api/admin/usuarios/{id}/desactivar` | Desactivar usuario |
