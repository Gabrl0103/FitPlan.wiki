# FitPlan — Sistema Inteligente de Planificación de Rutinas y Nutrición

> Proyecto Final — Diseño de Software | Ingeniería de Software, 4.° Semestre

---

## Navegación

| Sección | Descripción |
|---|---|
| [Requerimientos](Requerimientos) | RF y RNF con tabla y prioridades |
| [Historias de Usuario](Historias-de-Usuario) | 11 HU con criterios de aceptación |
| [Diagramas UML](Diagramas-UML) | 5 vistas arquitectónicas con Mermaid |
| [Arquitectura](Arquitectura) | MVC, capas, SOLID, patrones de diseño |
| [Base de Datos](Base-de-Datos) | Modelo relacional, tablas, script SQL |
| [Diseño de Interfaces](Diseño-de-Interfaces) | Wireframes y sistema de estilos |
| [Desarrollo](Desarrollo) | Estructura, código, patrones implementados |
| [Conclusiones](Conclusiones) | Resultados y mejoras futuras |

---

## Descripción General

**FitPlan** es una aplicación de escritorio en Java que permite gestionar la condición física de forma estructurada. Registra datos físicos, genera rutinas personalizadas, calcula recomendaciones nutricionales con la fórmula de Harris-Benedict y hace seguimiento del progreso corporal.

---

## Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 11 | Lenguaje principal |
| JavaFX | 17.0.2 | Interfaz gráfica |
| SQLite | 3.43.0 | Base de datos local |
| JDBC | — | Acceso a datos |
| Maven | 3.6+ | Build y dependencias |

---

## Patrones de Diseño

| Patrón | Clase(s) |
|---|---|
| MVC | Toda la arquitectura |
| Singleton | DatabaseConnection, SessionManager, ViewManager |
| Factory Method | UsuarioDAO.mapearUsuario() |
| Value Object | RecomendacionNutricional |
| Template Method | Usuario (abstracta) |

---

## Credenciales por Defecto

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | admin@fitplan.com | admin123 |

---

## Cómo Ejecutar

```bash
cd fitplan/
mvn clean javafx:run
```

