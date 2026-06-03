# FitPlan v2.0 — Sistema Inteligente de Planificación de Rutinas y Nutrición

> Proyecto Final — Diseño de Software | Ingeniería de Software, 4.° Semestre

---

## Navegación

| Sección | Descripción |
|---|---|
| [Requerimientos](Requerimientos) | RF y RNF con tabla y prioridades |
| [Historias de Usuario](Historias-de-Usuario) | 11 HU con criterios de aceptación |
| [Diagramas UML](Diagramas-UML) | 5 vistas arquitectónicas en Visual Paradigm |
| [Servicios Backend](Servicios--Backend) | Endpoints REST con Postman |
| [Conclusiones](Conclusiones) | Resultados y mejoras futuras |

---

## Descripción General

**FitPlan** es un sistema backend empresarial desarrollado con **Spring Boot 3.2.5** y **MongoDB Atlas** que permite gestionar la condición física de forma estructurada. El sistema registra datos físicos personales, genera rutinas de entrenamiento personalizadas, calcula recomendaciones nutricionales usando la fórmula de Harris-Benedict y realiza seguimiento del progreso corporal.

---

## Problema que Resuelve

La mayoría de personas que inician un proceso de entrenamiento físico lo hacen sin estructura, sin registro y sin orientación técnica. FitPlan resuelve este problema con una API REST que expone servicios organizados, validados y personalizados.

---

## Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 21 | Lenguaje principal |
| Spring Boot | 3.2.5 | Framework backend |
| Spring Data MongoDB | 4.2.5 | Acceso a datos |
| MongoDB Atlas | Cloud | Base de datos NoSQL |
| Maven | 3.6+ | Gestión de dependencias |
| SHA-256 | — | Cifrado de contraseñas |
| Postman | — | Pruebas de endpoints |

---

## Patrones de Diseño

| Patrón | Clase(s) |
|---|---|
| **Arquitectura en Capas** | Controller → Service → Repository → Model |
| **Singleton** | MongoClient gestionado por Spring Boot |
| **Repository Pattern** | Interfaces MongoRepository |
| **Dependency Injection** | @Service, @Repository, @RestController |
| **OCP** | ObjetivoFisico enum con ajuste calórico embebido |
| **Value Object** | Cálculo nutricional inmutable |

---

## Credenciales por Defecto

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | `admin@fitplan.com` | `admin123` |

---

## Cómo Ejecutar

**Requisitos:** Java 17+, Maven 3.6+

```bash
cd fitplan-springboot
mvn spring-boot:run
```

El servidor inicia en `http://localhost:8081`

---

## Endpoints Principales

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/registro` | Registro |
| POST | `/api/rutinas/generar` | Generar rutina |
| GET | `/api/nutricion/{id}` | Recomendación nutricional |
| GET | `/api/admin/usuarios` | Panel admin |
