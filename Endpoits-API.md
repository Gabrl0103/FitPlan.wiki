# Endpoints — API Backend FitPlan v2.0

> [← Historias de Usuario](Historias-de-Usuario) | [Arquitectura →](Arquitectura)

---

## Descripción

FitPlan implementa un backend en Java puro con MongoDB Atlas. Los servicios están organizados por módulo y pueden ser consumidos directamente o expuestos como API REST en una versión futura.

---

## Módulo de Autenticación — AuthService

| Operación | Método | Descripción | Parámetros |
|---|---|---|---|
| Login | `login()` | Autentica usuario, retorna objeto Usuario o null | correo, contrasena |
| Registro | `registrar()` | Crea cuenta nueva de usuario regular | nombre, correo, contrasena |

**Validaciones:**
- Correo único en el sistema
- Contraseña mínimo 8 caracteres
- Contraseña almacenada como hash SHA-256

---

## Módulo de Usuario — UsuarioService

| Operación | Método | Descripción | Parámetros |
|---|---|---|---|
| Guardar perfil | `guardarPerfil()` | Crea o actualiza perfil físico | usuarioId, peso, altura, edad, genero, objetivo |
| Obtener perfil | `obtenerPerfil()` | Retorna perfil físico del usuario | usuarioId |

**Validaciones:**
- Peso: 30–300 kg
- Altura: 100–250 cm
- Edad: 10–100 años

---

## Módulo de Rutinas — RutinaService

| Operación | Método | Descripción | Parámetros |
|---|---|---|---|
| Generar rutina | `generarRutina()` | Genera rutina con 6 ejercicios aleatorios | usuarioId, objetivo |
| Obtener historial | `obtenerHistorial()` | Lista todas las rutinas del usuario | usuarioId |
| Marcar completada | `marcarCompletada()` | Marca una rutina como completada | rutinaId |
| Total completadas | `obtenerTotalCompletadas()` | Cuenta rutinas completadas | usuarioId |

**Objetivos disponibles:**
- `MASA_MUSCULAR` — Ganar masa muscular
- `PERDER_GRASA` — Perder grasa
- `RESISTENCIA` — Mejorar resistencia

---

## Módulo de Nutrición — NutricionService

| Operación | Método | Descripción | Parámetros |
|---|---|---|---|
| Calcular recomendación | `calcularRecomendacion()` | Calcula macros diarios según perfil | perfilFisico |

**Fórmula Harris-Benedict:**
```
Masculino: TMB = 88.36 + (13.4 × peso) + (4.8 × altura) - (5.7 × edad)
Femenino:  TMB = 447.6 + (9.2 × peso)  + (3.1 × altura) - (4.3 × edad)
Calorías diarias = TMB × 1.55 + ajuste por objetivo
```

**Retorna:** calorías, proteínas (g), carbohidratos (g), grasas (g)

---

## Módulo de Progreso — ProgressService

| Operación | Método | Descripción | Parámetros |
|---|---|---|---|
| Registrar medición | `registrarMedicion()` | Guarda peso del día | usuarioId, peso, notas |
| Obtener historial | `obtenerHistorial()` | Lista todos los registros | usuarioId |
| Últimos registros | `obtenerUltimosRegistros()` | Lista los N más recientes | usuarioId, cantidad |

---

## Módulo de Administración — AdminService

| Operación | Método | Descripción | Parámetros |
|---|---|---|---|
| Listar usuarios | `listarUsuarios()` | Retorna todos los usuarios | — |
| Activar usuario | `activarUsuario()` | Activa una cuenta | usuarioId |
| Desactivar usuario | `desactivarUsuario()` | Desactiva una cuenta | usuarioId |

---

## Colecciones MongoDB Atlas

| Colección | Descripción | Documentos principales |
|---|---|---|
| `usuarios` | Cuentas del sistema | id, nombre, correo, contrasena (hash), rol, activo |
| `perfiles_fisicos` | Datos físicos por usuario | usuarioId, peso, altura, edad, genero, objetivo |
| `ejercicios` | Catálogo de 18 ejercicios | nombre, series, reps, descanso, grupo, objetivo |
| `rutinas` | Rutinas generadas | usuarioId, nombre, objetivo, fecha, completada, ejercicioIds |
| `registros_progreso` | Historial de peso | usuarioId, fecha, peso, notas |

---

## Ejemplo de Documento MongoDB

### Colección `usuarios`
```json
{
  "_id": "ObjectId('...')",
  "nombre": "Gabriel",
  "correo": "gabriel@ejemplo.com",
  "contrasena": "ef92b778bafe771e...",
  "rol": "usuario",
  "activo": true
}
```

### Colección `rutinas`
```json
{
  "_id": "ObjectId('...')",
  "usuarioId": "...",
  "nombre": "Rutina Ganar masa muscular - 2026-06-02",
  "objetivo": "MASA_MUSCULAR",
  "fechaCreacion": "2026-06-02",
  "completada": true,
  "ejercicioIds": ["...", "...", "...", "...", "...", "..."]
}
```
