# Historias de Usuario — FitPlan v2.0

> [← Requerimientos](Requerimientos) | [Diagramas UML →](Diagramas-UML)

---

## HU-01 — Registro de cuenta

**Como** persona interesada en mejorar mi condición física,  
**quiero** crear una cuenta con mi correo y contraseña,  
**para** acceder al sistema de forma segura.

**Criterios de aceptación:**
- El correo debe tener formato válido
- La contraseña debe tener mínimo 8 caracteres
- No se permiten correos duplicados
- La contraseña se almacena cifrada con SHA-256

---

## HU-02 — Inicio de sesión

**Como** usuario registrado,  
**quiero** iniciar sesión con mi correo y contraseña,  
**para** acceder a mis datos y funcionalidades.

**Criterios de aceptación:**
- Credenciales incorrectas retornan null
- Cuentas inactivas no pueden iniciar sesión
- El sistema distingue entre rol admin y usuario regular

---

## HU-03 — Gestión de perfil físico

**Como** usuario regular,  
**quiero** registrar mi peso, altura, edad, género y objetivo,  
**para** obtener recomendaciones personalizadas.

**Criterios de aceptación:**
- Peso entre 30 y 300 kg
- Altura entre 100 y 250 cm
- Edad entre 10 y 100 años
- Objetivo: MASA_MUSCULAR, PERDER_GRASA o RESISTENCIA

---

## HU-04 — Cálculo de IMC

**Como** usuario regular,  
**quiero** conocer mi Índice de Masa Corporal,  
**para** entender mi estado físico actual.

**Criterios de aceptación:**
- Fórmula OMS: peso(kg) / altura(m)²
- Clasificación: Bajo peso, Normal, Sobrepeso, Obesidad

---

## HU-05 — Generación de rutina

**Como** usuario regular,  
**quiero** generar una rutina de entrenamiento según mi objetivo,  
**para** tener un plan estructurado de ejercicios.

**Criterios de aceptación:**
- La rutina contiene 6 ejercicios aleatorios
- Los ejercicios corresponden al objetivo seleccionado
- Cada ejercicio incluye series, repeticiones y tiempo de descanso
- La rutina se guarda en MongoDB

---

## HU-06 — Marcar rutina completada

**Como** usuario regular,  
**quiero** marcar una rutina como completada,  
**para** llevar registro de mi entrenamiento.

**Criterios de aceptación:**
- Una rutina completada no puede marcarse de nuevo
- El sistema lleva conteo de rutinas completadas totales

---

## HU-07 — Recomendación nutricional

**Como** usuario regular,  
**quiero** recibir una recomendación de calorías y macronutrientes,  
**para** complementar mi entrenamiento con una dieta adecuada.

**Criterios de aceptación:**
- Cálculo basado en fórmula de Harris-Benedict
- Factor de actividad: 1.55 (activo moderado)
- Ajuste calórico según objetivo: +300 masa muscular, -400 perder grasa, 0 resistencia
- Resultado incluye proteínas, carbohidratos y grasas en gramos

---

## HU-08 — Registro de progreso

**Como** usuario regular,  
**quiero** registrar mi peso periódicamente,  
**para** hacer seguimiento de mi evolución corporal.

**Criterios de aceptación:**
- Registro incluye fecha, peso y notas opcionales
- Se guarda historial ordenado por fecha
- Se puede consultar los últimos N registros

---

## HU-09 — Historial de rutinas

**Como** usuario regular,  
**quiero** consultar mis rutinas anteriores,  
**para** ver mi historial de entrenamiento.

**Criterios de aceptación:**
- Se listan todas las rutinas del usuario
- Cada rutina muestra sus ejercicios completos
- Se distingue entre rutinas completadas y pendientes

---

## HU-10 — Gestión de usuarios (Admin)

**Como** administrador,  
**quiero** ver todos los usuarios registrados,  
**para** tener control del sistema.

**Criterios de aceptación:**
- Lista completa con nombre, correo, rol y estado
- Muestra conteo de usuarios activos e inactivos

---

## HU-11 — Activar / Desactivar usuarios (Admin)

**Como** administrador,  
**quiero** activar o desactivar cuentas de usuario,  
**para** controlar el acceso al sistema.

**Criterios de aceptación:**
- Un usuario desactivado no puede iniciar sesión
- El administrador puede reactivar cuentas desactivadas
- No es posible desactivar la cuenta de administrador
