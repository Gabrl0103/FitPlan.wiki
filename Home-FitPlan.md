                                                                     
# FitPlan — Sistema Inteligente de Planificación de Rutinas y Nutrición

> Proyecto Final — Diseño de Software | Ingeniería de Software, 4.° Semestre

---

## Navegación

| Sección | Descripción |
|---|---|
| [Requerimientos](Requerimientos) | Funcionales y no funcionales |
| [Historias de Usuario](Historias-de-Usuario) | Tabla HU con criterios de aceptación |
| [Diagramas UML](Diagramas-UML) | Contexto, componentes, clases, paquetes, despliegue |
| [Arquitectura](Arquitectura) | MVC, capas, organización de paquetes |
| [Base de Datos](Base-de-Datos) | Modelo relacional, tablas, script SQL |
| [Diseño de Interfaces](Diseño-de-Interfaces) | Wireframes y descripción de vistas |
| [Desarrollo](Desarrollo) | Estructura, código, DAO, controladores, modelos |
| [Conclusiones](Conclusiones) | Resultados y mejoras futuras |

---

## Descripción General

**FitPlan** es una aplicación de escritorio desarrollada en Java que permite a los usuarios gestionar su condición física de manera estructurada. El sistema registra datos físicos personales, genera rutinas de entrenamiento adaptadas al objetivo del usuario, ofrece recomendaciones nutricionales calculadas con la fórmula de Harris-Benedict, y realiza seguimiento del progreso corporal a lo largo del tiempo mediante gráficas de evolución.

La aplicación se ejecuta completamente en local (localhost), no requiere conexión a internet, y persiste todos los datos en una base de datos SQLite embebida.

---

## Problema que Resuelve

La mayoría de personas que inician un proceso de entrenamiento físico lo hacen sin estructura, sin registro y sin orientación técnica. Improvisan rutinas, no miden su progreso y terminan abandonando por falta de organización. FitPlan ofrece una herramienta gratuita, local y organizada que guía al usuario con base en sus datos físicos reales.

---

## Objetivos

### Objetivo General

Desarrollar un sistema de escritorio en Java que permita a los usuarios registrar su perfil físico, obtener rutinas de entrenamiento y recomendaciones nutricionales personalizadas según su objetivo, y hacer seguimiento de su progreso corporal con estadísticas básicas.

### Objetivos Específicos

1. Implementar un módulo de autenticación con roles diferenciados: administrador y usuario regular.
2. Desarrollar un formulario de perfil físico que capture los datos necesarios para personalizar las recomendaciones.
3. Construir un motor de generación de rutinas basado en el objetivo físico declarado por el usuario.
4. Implementar un módulo de recomendaciones nutricionales usando la fórmula de Harris-Benedict.
5. Desarrollar un módulo de seguimiento de progreso con gráfica de evolución de peso.
6. Implementar un historial de rutinas asignadas al usuario.
7. Construir un panel de administración para la gestión de cuentas.
8. Garantizar la persistencia de datos mediante una base de datos relacional local.
9. Aplicar el patrón MVC de forma correcta y consistente en toda la aplicación.

---

## Tecnologías Utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 11+ | Lenguaje principal de desarrollo |
| JavaFX | 17.0.2 | Interfaz gráfica de usuario |
| SQLite | 3.43.0 | Base de datos local embebida |
| JDBC | — | Capa de acceso a base de datos |
| Maven | 3.6+ | Gestión de dependencias y build |
| SHA-256 | — | Cifrado de contraseñas |

---

## Patrón Arquitectónico

El sistema implementa el patrón **MVC (Model-View-Controller)** sobre una arquitectura en capas:

```
View  →  Controller  →  Model
                  ↓
                 DAO  →  Database (SQLite)
                  ↑
                Util (SessionManager, PasswordUtil, ValidacionUtil)
```

---

## Credenciales por Defecto

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | admin@fitplan.com | admin123 |

> La contraseña del administrador se almacena como hash SHA-256 en la base de datos.

---

## Cómo Ejecutar el Proyecto

**Requisitos:** Java 11+, Maven 3.6+

```bash
# Clonar o descomprimir el proyecto
cd fitplan/

# Compilar y ejecutar con Maven
mvn clean javafx:run
```

La base de datos `fitplan.db` se crea automáticamente en la raíz del proyecto al primer inicio.

---

*Documentación generada como parte del proyecto final de la materia Diseño de Software.*
