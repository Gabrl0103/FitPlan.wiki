# Conclusiones — FitPlan 

> [← Arquitectura](Arquitectura)

---

## Resultados Obtenidos

FitPlan cumple todos los requerimientos funcionales y no funcionales establecidos:

| Objetivo | Estado |
|---|---|
| Autenticación con roles diferenciados | ✓ Completado |
| Perfil físico con cálculo de IMC | ✓ Completado |
| Generación de rutinas por objetivo | ✓ Completado |
| Recomendaciones nutricionales Harris-Benedict | ✓ Completado |
| Seguimiento de progreso corporal | ✓ Completado |
| Panel de administración de usuarios | ✓ Completado |
| Persistencia en MongoDB Atlas | ✓ Completado |
| Arquitectura en capas model/repository/service | ✓ Completado |
| 10 tests funcionales ejecutados correctamente | ✓ Completado |

---

## Principios y Patrones Aplicados

| Principio / Patrón | Aplicación en FitPlan |
|---|---|
| **Arquitectura en capas** | model → repository → service  |
| **Singleton** | MongoConfig — única conexión a MongoDB durante toda la ejecución |
| **Factory Method** | `mapearUsuario()` en UsuarioRepository — decide subclase según rol |
| **Template Method** | `Usuario` abstracta — getRol() definido por cada subclase |
---

## Tecnologías Utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 11 | Lenguaje principal |
| MongoDB Atlas | Cloud | Base de datos en la nube |
| MongoDB Driver Sync | 4.11.0 | Conexión Java → MongoDB |
| Maven | 3.6+ | Gestión de dependencias y build |

---

## Estructura de Colecciones MongoDB

El sistema gestiona 5 colecciones en MongoDB Atlas:

```
fitplan (base de datos)
├── usuarios           — cuentas con roles y estado
├── perfiles_fisicos   — datos físicos por usuario
├── ejercicios         — catálogo de 18 ejercicios semilla
├── rutinas            — rutinas generadas con ejercicios asignados
└── registros_progreso — historial de peso corporal
```

---

## Evidencia de Funcionamiento

Al ejecutar los test el sistema demuestra:

```
TEST 1  — Login admin@fitplan.com          ✓
TEST 2  — Registro de usuario regular      ✓
TEST 3  — Login usuario regular            ✓
TEST 4  — Perfil físico + IMC 23.67 Normal ✓
TEST 5  — Rutina 6 ejercicios generada     ✓
TEST 6  — Rutina marcada como completada   ✓
TEST 7  — Nutrición 3041 kcal calculada    ✓
TEST 8  — 3 registros de progreso          ✓
TEST 9  — Panel admin 3 usuarios listados  ✓
TEST 10 — Activar / Desactivar usuario     ✓
```

---


## Reflexión Final

FitPlan demostró que los principios de Diseño de Software tienen aplicación directa en sistemas reales. La arquitectura en capas facilitó el mantenimiento, MongoDB Atlas permitió persistencia escalable en la nube, y los patrones de diseño garantizaron código limpio y extensible. El proyecto cumple con los objetivos académicos y sienta las bases para una aplicación empresarial completa.
