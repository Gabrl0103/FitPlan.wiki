# Conclusiones — FitPlan v2.0

---

## Resultados Obtenidos

FitPlan cumple todos los requerimientos funcionales y no funcionales:

| Objetivo | Estado |
|---|---|
| Autenticación con roles diferenciados | Completado |
| Perfil físico con cálculo de IMC | Completado |
| Generación de rutinas por objetivo | Completado |
| Recomendaciones nutricionales Harris-Benedict | Completado |
| Seguimiento de progreso con gráfica | Completado |
| Panel de administración | Completado |
| Patrón MVC en toda la arquitectura | Completado |
| Persistencia SQLite | Completado |

---

## Principios Aplicados

| Principio / Patrón | Aplicación |
|---|---|
| MVC | Separación estricta vista — controlador — modelo |
| Herencia | UsuarioRegular y Administrador extienden Usuario abstracta |
| Encapsulamiento | Atributos privados en todas las entidades |
| Polimorfismo | getRol() sobrescrito en cada subclase |
| Singleton | DatabaseConnection, SessionManager, ViewManager |
| Factory Method | mapearUsuario() en UsuarioDAO |
| OCP | ObjetivoFisico enum con ajuste calórico |


---

## Mejoras Futuras

### Corto Plazo
- Exportar historial de progreso a PDF

### Mediano Plazo
- Migración a MySQL
- Módulo de metas con fecha límite

### Largo Plazo
- Versión web con Spring Boot + React
- Integración con APIs
- Ajuste dinámico de rutinas con inteligencia artificial

---

## Reflexión Final

El desarrollo de FitPlan demostró que los conceptos académicos de Diseño de Software tienen aplicación directa en proyectos reales. La arquitectura en capas facilitó la depuración, el patrón Singleton garantizó consistencia, y la herencia permitió extensibilidad sin modificar el código existente.
