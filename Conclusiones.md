# Conclusiones

> [← Desarrollo](Desarrollo) | [Inicio →](Home)

---

## Índice

- [Resultados Obtenidos](#resultados-obtenidos)
- [Cumplimiento de Objetivos](#cumplimiento-de-objetivos)
- [Principios Aplicados](#principios-aplicados)
- [Dificultades Encontradas](#dificultades-encontradas)
- [Mejoras Futuras](#mejoras-futuras)

---

## Resultados Obtenidos

FitPlan fue desarrollado como proyecto final de la materia Diseño de Software, cumpliendo con los requerimientos funcionales y no funcionales establecidos en la planificación inicial.

El sistema entregado es una aplicación de escritorio completamente funcional que permite a los usuarios:

- Registrarse, autenticarse y gestionar su sesión de forma segura.
- Registrar y actualizar su perfil físico con cálculo automático de IMC.
- Generar rutinas de entrenamiento personalizadas según su objetivo.
- Consultar recomendaciones nutricionales calculadas con la fórmula de Harris-Benedict.
- Registrar mediciones periódicas y visualizar su evolución en una gráfica de línea.
- Acceder a un historial de rutinas generadas.

El administrador dispone de un panel de gestión para activar y desactivar cuentas de usuario.

---

## Cumplimiento de Objetivos

| Objetivo | Estado |
|---|---|
| Módulo de autenticación con roles diferenciados | Completado |
| Formulario de perfil físico con validaciones | Completado |
| Motor de generación de rutinas por objetivo | Completado |
| Módulo de recomendaciones nutricionales (Harris-Benedict) | Completado |
| Módulo de seguimiento de progreso con gráfica | Completado |
| Historial de rutinas del usuario | Completado |
| Panel de administración con gestión de cuentas | Completado |
| Persistencia de datos con SQLite | Completado |
| Aplicación del patrón MVC en toda la aplicación | Completado |

---

## Principios Aplicados

A lo largo del desarrollo se aplicaron de forma consistente los siguientes principios y patrones de diseño:

| Principio / Patrón | Aplicación Concreta |
|---|---|
| **MVC** | Separación estricta entre vistas JavaFX, controladores de negocio y modelos de dominio |
| **Herencia** | `UsuarioRegular` y `Administrador` extienden la clase abstracta `Usuario` |
| **Encapsulamiento** | Todos los atributos de las clases de modelo son privados con acceso controlado |
| **Polimorfismo** | `getRol()` es abstracto en `Usuario` y sobrescrito con comportamiento específico en cada subclase |
| **Singleton** | `DatabaseConnection`, `SessionManager` y `ViewManager` garantizan instancia única |
| **Factory Method** | `mapearUsuario()` en `UsuarioDAO` decide la subclase a instanciar según el rol de la base de datos |
| **DRY (Don't Repeat Yourself)** | `SidebarComponent` es reutilizado en todas las vistas autenticadas en lugar de duplicar código |
| **Separación de responsabilidades** | Cada capa tiene una función única; ninguna vista accede directamente a SQL |

---

## Dificultades Encontradas

| Dificultad | Solución Aplicada |
|---|---|
| Navegación entre pantallas en JavaFX sin FXML | Se implementó el patrón Singleton en `ViewManager` para centralizar el control del `Stage` |
| Evitar múltiples conexiones simultáneas a SQLite | Se aplicó el patrón Singleton en `DatabaseConnection` |
| Mantener la sesión del usuario activo entre vistas | Se implementó `SessionManager` como Singleton con limpieza al logout |
| Distinguir subclases al leer usuarios de la base de datos | Se implementó el Factory Method en `mapearUsuario()` del DAO |
| Calcular correctamente la distribución de macronutrientes | Se investigó la fórmula de Harris-Benedict y se ajustaron los factores por objetivo |

---

## Mejoras Futuras

### Corto Plazo

| Mejora | Justificación |
|---|---|
| Exportar historial de progreso a PDF | Permite al usuario llevar un registro físico de su evolución |
| Temporizador visual de descanso entre ejercicios | Mejora la usabilidad durante el entrenamiento activo |
| Búsqueda y filtrado en el historial de rutinas | Facilita la consulta cuando el historial es extenso |
| Validación de correo duplicado en tiempo real | Mejor experiencia de usuario en el formulario de registro |

### Mediano Plazo

| Mejora | Justificación |
|---|---|
| Migración de SQLite a MySQL | Permitiría soporte multiusuario real en red local |
| Módulo de metas con fecha límite | Estructurar objetivos con plazos y porcentaje de avance |
| Cifrado AES del archivo `fitplan.db` | Protección adicional de los datos físicos del usuario |
| Notificaciones de recordatorio de entrenamiento | Aumenta la constancia del usuario |

### Largo Plazo

| Mejora | Justificación |
|---|---|
| Versión web con Spring Boot + React | Eliminar la dependencia de instalación local |
| Integración con APIs de wearables (Fitbit, Garmin) | Sincronización automática de datos físicos reales |
| Ajuste dinámico de rutinas con inteligencia artificial | Adaptar el plan de entrenamiento al progreso real registrado |
| Módulo social con seguimiento entre usuarios | Motivación mediante comparación y comunidad |

---

## Reflexión Final

El desarrollo de FitPlan demostró que los conceptos académicos de Diseño de Software —arquitectura en capas, patrón MVC, orientación a objetos y modelado UML— tienen aplicación directa y concreta en el desarrollo de software real.

La correcta separación de responsabilidades facilitó la depuración y el mantenimiento a lo largo del desarrollo. El uso del patrón Singleton para la conexión a base de datos y la gestión de sesión evitó inconsistencias en la ejecución. La herencia permitió tratar a todos los usuarios de forma uniforme con `Usuario`, mientras que el polimorfismo facilitó la diferenciación de comportamiento entre roles sin estructuras condicionales complejas.

El proyecto sienta las bases para escalar hacia una plataforma más completa en materias futuras.

---

> [← Desarrollo](Desarrollo) | [Inicio →](Home)
