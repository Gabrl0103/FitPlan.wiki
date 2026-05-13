# Historias de Usuario

> [← Requerimientos](Requerimientos) | [Diagramas UML →](Diagramas-UML)

---

## Índice

- [Tabla Resumen](#tabla-resumen)
- [Detalle de Historias](#detalle-de-historias)

---

## Tabla Resumen

| ID | Título | Prioridad | Estado |
|---|---|---|---|
| HU-01 | Registro de cuenta de usuario | Alta | Implementado |
| HU-02 | Inicio de sesión | Alta | Implementado |
| HU-03 | Registro del perfil físico | Alta | Implementado |
| HU-04 | Generación de rutina de entrenamiento | Alta | Implementado |
| HU-05 | Consulta de historial de rutinas | Media | Implementado |
| HU-06 | Recomendaciones nutricionales | Media | Implementado |
| HU-07 | Registro de progreso corporal | Media | Implementado |
| HU-08 | Visualización de progreso con gráfica | Media | Implementado |
| HU-09 | Gestión de usuarios por administrador | Alta | Implementado |
| HU-10 | Cierre de sesión | Alta | Implementado |
| HU-11 | Marcar rutina como completada | Baja | Implementado |

---

## Detalle de Historias

---

### HU-01 — Registro de cuenta de usuario

| Campo | Detalle |
|---|---|
| **ID** | HU-01 |
| **Título** | Registro de cuenta de usuario |
| **Prioridad** | Alta |

**Descripción**

Como persona interesada en mejorar su condición física, quiero registrarme en el sistema con mis datos básicos para poder acceder a las funcionalidades de planificación.

**Criterios de Aceptación**

- El formulario solicita nombre completo, correo electrónico y contraseña.
- El sistema valida que el correo no esté registrado previamente.
- La contraseña debe tener al menos 8 caracteres.
- Al completar el registro, el usuario puede iniciar sesión inmediatamente.
- Si el correo ya existe, se muestra un mensaje de error claro.

---

### HU-02 — Inicio de sesión

| Campo | Detalle |
|---|---|
| **ID** | HU-02 |
| **Título** | Inicio de sesión |
| **Prioridad** | Alta |

**Descripción**

Como usuario registrado, quiero iniciar sesión con mi correo y contraseña para acceder a mi perfil y rutinas personalizadas.

**Criterios de Aceptación**

- El sistema valida que las credenciales coincidan con las almacenadas.
- Si las credenciales son incorrectas, se muestra un mensaje de error claro.
- Si la cuenta está inactiva, no se permite el acceso.
- Al iniciar sesión correctamente, el sistema redirige al dashboard según el rol del usuario.
- El usuario administrador es redirigido al panel de administración.

---

### HU-03 — Registro del perfil físico

| Campo | Detalle |
|---|---|
| **ID** | HU-03 |
| **Título** | Registro del perfil físico |
| **Prioridad** | Alta |

**Descripción**

Como usuario autenticado, quiero registrar mis datos físicos (peso, altura, edad, género y objetivo) para que el sistema pueda personalizar mis rutinas y recomendaciones.

**Criterios de Aceptación**

- El formulario incluye todos los campos requeridos: peso, altura, edad, género y objetivo.
- El sistema valida rangos coherentes: peso entre 30 y 300 kg, altura entre 100 y 250 cm, edad entre 10 y 100 años.
- Al guardar, el sistema calcula y muestra el IMC del usuario con su clasificación.
- El perfil puede ser editado en cualquier momento posterior.
- Si el perfil ya existe, se actualiza el registro en lugar de crear uno nuevo.

---

### HU-04 — Generación de rutina de entrenamiento

| Campo | Detalle |
|---|---|
| **ID** | HU-04 |
| **Título** | Generación de rutina de entrenamiento |
| **Prioridad** | Alta |

**Descripción**

Como usuario con perfil físico registrado, quiero que el sistema genere una rutina de entrenamiento adecuada a mi objetivo para seguirla de forma organizada.

**Criterios de Aceptación**

- La rutina se genera automáticamente al solicitarla.
- Los ejercicios corresponden al objetivo declarado: masa muscular, pérdida de grasa o resistencia.
- Cada ejercicio incluye nombre, grupo muscular, series, repeticiones y tiempo de descanso.
- La rutina generada queda registrada en el historial del usuario.
- El usuario puede generar una nueva rutina en cualquier momento.

---

### HU-05 — Consulta de historial de rutinas

| Campo | Detalle |
|---|---|
| **ID** | HU-05 |
| **Título** | Consulta de historial de rutinas |
| **Prioridad** | Media |

**Descripción**

Como usuario, quiero ver el historial de todas las rutinas que me han sido asignadas para llevar un control de mi actividad.

**Criterios de Aceptación**

- El historial muestra la rutina más reciente como primera vista activa.
- Al cargar la vista, se muestra automáticamente la última rutina generada.
- Se visualizan todos los ejercicios de la rutina con sus parámetros.
- Se indica si cada rutina fue marcada como completada o está pendiente.

---

### HU-06 — Recomendaciones nutricionales

| Campo | Detalle |
|---|---|
| **ID** | HU-06 |
| **Título** | Recomendaciones nutricionales |
| **Prioridad** | Media |

**Descripción**

Como usuario, quiero recibir recomendaciones nutricionales básicas acordes a mi perfil para complementar mi entrenamiento.

**Criterios de Aceptación**

- El sistema muestra un estimado de calorías diarias recomendadas.
- Se presenta la distribución sugerida de proteínas, carbohidratos y grasas en gramos.
- Las recomendaciones cambian si el usuario actualiza su objetivo físico o peso.
- Si el usuario no tiene perfil registrado, se muestra un aviso solicitando completarlo primero.
- Se muestran consejos nutricionales específicos según el objetivo.

---

### HU-07 — Registro de progreso corporal

| Campo | Detalle |
|---|---|
| **ID** | HU-07 |
| **Título** | Registro de progreso corporal |
| **Prioridad** | Media |

**Descripción**

Como usuario, quiero registrar mis mediciones corporales periódicas para llevar un seguimiento real de mi evolución física.

**Criterios de Aceptación**

- El formulario permite ingresar peso actual y notas opcionales.
- La fecha se registra automáticamente como la fecha actual del sistema.
- El sistema almacena cada registro con su fecha correspondiente.
- Se pueden registrar múltiples mediciones en distintas fechas.
- Se muestra la tabla con todos los registros históricos ordenados.

---

### HU-08 — Visualización de progreso con gráfica

| Campo | Detalle |
|---|---|
| **ID** | HU-08 |
| **Título** | Visualización de progreso con gráfica |
| **Prioridad** | Media |

**Descripción**

Como usuario, quiero ver una representación gráfica de la evolución de mi peso para motivarme y tomar decisiones.

**Criterios de Aceptación**

- La gráfica muestra el peso registrado en el eje Y y el número de registro en el eje X.
- La gráfica se actualiza automáticamente al agregar nuevos registros.
- Si no hay registros, la gráfica aparece vacía sin errores.
- La línea de la gráfica usa un color diferenciado y visible.

---

### HU-09 — Gestión de usuarios por administrador

| Campo | Detalle |
|---|---|
| **ID** | HU-09 |
| **Título** | Gestión de usuarios por administrador |
| **Prioridad** | Alta |

**Descripción**

Como administrador del sistema, quiero listar y gestionar las cuentas de usuario para mantener el control del sistema.

**Criterios de Aceptación**

- El panel muestra una tabla con todos los usuarios registrados.
- Se muestra nombre, correo, rol y estado (activo/inactivo) de cada usuario.
- El administrador puede activar cuentas inactivas con un clic.
- El administrador puede desactivar cuentas activas con un clic.
- Los cambios se reflejan inmediatamente en la tabla sin necesidad de recargar.
- Se muestran estadísticas de total, activos e inactivos en tarjetas de resumen.

---

### HU-10 — Cierre de sesión

| Campo | Detalle |
|---|---|
| **ID** | HU-10 |
| **Título** | Cierre de sesión |
| **Prioridad** | Alta |

**Descripción**

Como usuario autenticado, quiero cerrar sesión de forma segura para proteger mi información en equipos compartidos.

**Criterios de Aceptación**

- El botón "Cerrar sesión" está disponible en la barra lateral de todas las vistas.
- Al hacer clic, el sistema elimina la sesión activa del `SessionManager`.
- Tras el cierre de sesión, el sistema redirige a la pantalla de login.
- No se puede navegar a ninguna pantalla protegida sin volver a autenticarse.

---

### HU-11 — Marcar rutina como completada

| Campo | Detalle |
|---|---|
| **ID** | HU-11 |
| **Título** | Marcar rutina como completada |
| **Prioridad** | Baja |

**Descripción**

Como usuario, quiero marcar mi rutina del día como completada para llevar un registro de mi constancia.

**Criterios de Aceptación**

- El botón "Marcar como completada" está visible en la vista de rutina activa.
- Al marcar, el estado cambia visualmente de "Pendiente" a "Completada".
- El botón se deshabilita una vez que la rutina ha sido marcada como completada.
- El contador de rutinas completadas en el dashboard se actualiza.

---

> [← Requerimientos](Requerimientos) | [Diagramas UML →](Diagramas-UML)
