# Diseño de Interfaces

> [← Base de Datos](Base-de-Datos) | [Desarrollo →](Desarrollo)

---

## Índice

- [Principios de Diseño](#principios-de-diseño)
- [Sistema de Estilos](#sistema-de-estilos)
- [Wireframes](#wireframes)
  - [Login](#login)
  - [Registro](#registro)
  - [Dashboard](#dashboard)
  - [Perfil Físico](#perfil-físico)
  - [Rutina de Entrenamiento](#rutina-de-entrenamiento)
  - [Seguimiento de Progreso](#seguimiento-de-progreso)
  - [Nutrición](#nutrición)
  - [Panel de Administración](#panel-de-administración)
- [Descripción de Vistas](#descripción-de-vistas)

---

## Principios de Diseño

| Principio | Aplicación |
|---|---|
| **Tema oscuro** | Fondo `#0f1117`, superficies `#1a1d27` — reduce fatiga visual en sesiones largas |
| **Consistencia** | El mismo sistema de colores, tipografía y espaciado en todas las vistas |
| **Jerarquía visual** | Títulos de página grandes, secciones con tarjetas diferenciadas |
| **Retroalimentación** | Mensajes de error en rojo, éxito en verde, siempre visibles bajo el formulario |
| **Barra lateral fija** | Navegación siempre visible en las vistas del usuario autenticado |
| **Componente reutilizable** | `SidebarComponent` se instancia igual en cada vista autenticada |

---

## Sistema de Estilos

El archivo `src/main/resources/styles/app.css` define todas las clases de estilo.

### Paleta de Colores

| Variable CSS | Valor | Uso |
|---|---|---|
| `-color-bg` | `#0f1117` | Fondo principal de la aplicación |
| `-color-surface` | `#1a1d27` | Fondo de tarjetas y sidebar |
| `-color-surface2` | `#22263a` | Fondo de campos de texto y elementos secundarios |
| `-color-border` | `#2e3350` | Bordes de tarjetas y separadores |
| `-color-accent` | `#4f8ef7` | Color principal de acción (botones, links) |
| `-color-success` | `#2dce89` | Confirmaciones y badges de completado |
| `-color-danger` | `#f75f5f` | Errores y badges de pendiente |
| `-color-warning` | `#f4a223` | Advertencias y tarjeta de peso |
| `-color-text` | `#e8eaf0` | Texto principal |
| `-color-muted` | `#8b91a8` | Texto secundario y etiquetas |

### Clases de Componentes

| Clase CSS | Tipo | Descripción |
|---|---|---|
| `.auth-container` | Layout | Contenedor centrado para login/registro |
| `.sidebar` | Layout | Barra lateral de navegación |
| `.main-content` | Layout | Área de contenido principal |
| `.seccion-card` | Tarjeta | Contenedor de sección con borde redondeado |
| `.tarjeta` | Tarjeta | Tarjeta de estadística en dashboard |
| `.input-field` | Formulario | Campo de texto estilizado |
| `.btn-primary` | Botón | Botón de acción principal (azul) |
| `.btn-secondary` | Botón | Botón de acción secundaria (gris) |
| `.btn-success` | Botón | Botón de confirmación (verde) |
| `.badge-completada` | Badge | Estado completado (verde) |
| `.badge-pendiente` | Badge | Estado pendiente (naranja) |
| `.tabla-datos` | Tabla | `TableView` con tema oscuro |

---

## Wireframes

### Login

```
┌────────────────────────────────────────┐
│                FitPlan                  │  ← brand-title (azul, 36px)
│    Sistema de Planificación Física      │  ← brand-subtitle (gris)
├────────────────────────────────────────┤
│                                        │
│  Correo electrónico                    │  ← field-label
│  ┌──────────────────────────────────┐  │
│  │  correo@ejemplo.com              │  │  ← input-field
│  └──────────────────────────────────┘  │
│                                        │
│  Contraseña                            │
│  ┌──────────────────────────────────┐  │
│  │  ••••••••                        │  │
│  └──────────────────────────────────┘  │
│                                        │
│  ┌──────────────────────────────────┐  │
│  │        INICIAR SESION            │  │  ← btn-primary (ancho completo)
│  └──────────────────────────────────┘  │
│                                        │
│     ¿No tienes cuenta? Regístrate      │  ← link-text
│                                        │
└────────────────────────────────────────┘
  Tamaño: 440 × 520px
```

---

### Registro

```
┌────────────────────────────────────────┐
│             Crear Cuenta                │
│    Completa tus datos para comenzar     │
├────────────────────────────────────────┤
│  Nombre completo                       │
│  ┌──────────────────────────────────┐  │
│  │  Tu nombre completo              │  │
│  └──────────────────────────────────┘  │
│  Correo electrónico                    │
│  ┌──────────────────────────────────┐  │
│  └──────────────────────────────────┘  │
│  Contraseña                            │
│  ┌──────────────────────────────────┐  │
│  └──────────────────────────────────┘  │
│  Confirmar contraseña                  │
│  ┌──────────────────────────────────┐  │
│  └──────────────────────────────────┘  │
│  ┌──────────────────────────────────┐  │
│  │          CREAR CUENTA            │  │
│  └──────────────────────────────────┘  │
│     ¿Ya tienes cuenta? Inicia sesión   │
└────────────────────────────────────────┘
  Tamaño: 440 × 580px
```

---

### Dashboard

```
┌──────────────┬────────────────────────────────────────────┐
│  FitPlan     │  Dashboard                                  │
│              ├────────────┬────────────┬───────────────────┤
│  Bienvenido, │  ┌────────┐│ ┌────────┐ │ ┌───────────────┐ │
│  [Nombre]    │  │  IMC   ││ │Rutinas │ │ │  Peso actual  │ │
│              │  │  23.4  ││ │   12   │ │ │   74.5 kg     │ │
│ > Dashboard  │  │ Normal ││ │ total  │ │ │último registro│ │
│ > Mi Perfil  │  └────────┘│ └────────┘ │ └───────────────┘ │
│ > Mi Rutina  ├────────────┴────────────┴───────────────────┤
│ > Nutrición  │  Rutina reciente                             │
│ > Progreso   │  Rutina Ganar masa muscular - 2025-05-13     │
│              │  Generada el: 2025-05-13                     │
│              │  [Pendiente]                                  │
│              │  ┌──────────────────────┐                    │
│  [Cerrar     │  │ Ver rutina completa  │                    │
│   sesión]    │  └──────────────────────┘                    │
└──────────────┴────────────────────────────────────────────┘
  Tamaño: 960 × 640px
```

---

### Perfil Físico

```
┌──────────────┬────────────────────────────────────────┐
│  Sidebar     │  Mi Perfil Físico                       │
│              │                                        │
│              │  ┌──────────────────────────────────┐  │
│              │  │  Peso (kg)                        │  │
│              │  │  ┌────────────────────────────┐  │  │
│              │  │  │  72.5                      │  │  │
│              │  │  └────────────────────────────┘  │  │
│              │  │  Altura (cm)   Edad (años)        │  │
│              │  │  ┌──────────┐  ┌──────────────┐  │  │
│              │  │  │  175     │  │  25          │  │  │
│              │  │  └──────────┘  └──────────────┘  │  │
│              │  │  Género                           │  │
│              │  │  (●) Masculino   ( ) Femenino     │  │
│              │  │  Objetivo físico                  │  │
│              │  │  (●) Ganar masa muscular          │  │
│              │  │  ( ) Perder grasa                 │  │
│              │  │  ( ) Mejorar resistencia          │  │
│              │  │  ─────────────────────────────── │  │
│              │  │  IMC: 23.60 — Normal              │  │
│              │  │  ┌────────────────────────────┐  │  │
│              │  │  │      GUARDAR CAMBIOS        │  │  │
│              │  │  └────────────────────────────┘  │  │
│              │  └──────────────────────────────────┘  │
└──────────────┴────────────────────────────────────────┘
```

---

### Rutina de Entrenamiento

```
┌──────────────┬───────────────────────────────────────────────┐
│  Sidebar     │  Rutina de Entrenamiento                       │
│              │                                               │
│              │  Objetivo: [Ganar masa muscular ▼]            │
│              │  [Generar nueva rutina]                       │
│              │                                               │
│              │  ┌────────────────────────────────────────┐   │
│              │  │  Rutina Ganar masa muscular - 2025-...  │   │
│              │  │  [Pendiente]                            │   │
│              │  │                                        │   │
│              │  │ Ejercicio    │Grupo│Series│Reps│Descans│   │
│              │  │─────────────┼─────┼──────┼────┼───────│   │
│              │  │ Press banca │Pecho│  4   │  8 │  90s  │   │
│              │  │ Sentadilla  │Pier.│  4   │  8 │ 120s  │   │
│              │  │ Remo barra  │Esp. │  3   │ 10 │  90s  │   │
│              │  │ Press milit.│Homb.│  3   │ 10 │  60s  │   │
│              │  │ Curl biceps │Bic. │  3   │ 12 │  45s  │   │
│              │  │                                        │   │
│              │  │  [MARCAR COMO COMPLETADA]              │   │
│              │  └────────────────────────────────────────┘   │
└──────────────┴───────────────────────────────────────────────┘
```

---

### Seguimiento de Progreso

```
┌──────────────┬────────────────────────────────────────────────┐
│  Sidebar     │  Seguimiento de Progreso                        │
│              │                                                │
│              │  ┌────────────────┐  ┌──────────────────────┐  │
│              │  │Registrar       │  │  Evolución de peso    │  │
│              │  │medición        │  │                       │  │
│              │  │                │  │  kg ▲                 │  │
│              │  │Peso (kg)       │  │  78 │    •            │  │
│              │  │┌─────────────┐ │  │  76 │  •   •         │  │
│              │  ││ 74.5        │ │  │  74 │         •      │  │
│              │  │└─────────────┘ │  │     └───────────────► │  │
│              │  │Notas           │  │       1  2  3  4  N   │  │
│              │  │┌─────────────┐ │  └──────────────────────┘  │
│              │  ││             │ │                            │
│              │  │└─────────────┘ │  ┌──────────────────────┐  │
│              │  │Fecha: hoy      │  │Historial de mediciones│  │
│              │  │[GUARDAR]       │  │Fecha    │Peso│Notas   │  │
│              │  └────────────────┘  │2025-05-1│74.5│...     │  │
│              │                      └──────────────────────┘  │
└──────────────┴────────────────────────────────────────────────┘
```

---

### Nutrición

```
┌──────────────┬────────────────────────────────────────────┐
│  Sidebar     │  Recomendaciones Nutricionales              │
│              │                                            │
│              │  ┌────────────────────────────────────┐   │
│              │  │  Resumen diario recomendado         │   │
│              │  │                                    │   │
│              │  │  2847 kcal / día                   │   │
│              │  │  Basado en: Ganar masa muscular     │   │
│              │  │  Género: Masculino │ Peso: 72.5 kg  │   │
│              │  └────────────────────────────────────┘   │
│              │                                            │
│              │  ┌────────┐  ┌─────────────┐  ┌────────┐  │
│              │  │Proteínas│  │Carbohidratos│  │Grasas  │  │
│              │  │ 159.5 g │  │   322.1 g   │  │ 79.1 g │  │
│              │  │ por día │  │   por día   │  │por día │  │
│              │  └────────┘  └─────────────┘  └────────┘  │
│              │                                            │
│              │  ┌────────────────────────────────────┐   │
│              │  │  Recomendaciones generales          │   │
│              │  │  •  Consume proteína dentro de...  │   │
│              │  │  •  Distribuye las proteínas...    │   │
│              │  │  •  Prioriza fuentes como pollo... │   │
│              │  └────────────────────────────────────┘   │
└──────────────┴────────────────────────────────────────────┘
```

---

### Panel de Administración

```
┌──────────────┬──────────────────────────────────────────────┐
│  FitPlan     │  Panel de Administración                      │
│  Sesión:     │                                              │
│  Administrad.│  ┌──────────┐  ┌─────────┐  ┌───────────┐   │
│              │  │  Total   │  │ Activos │  │ Inactivos │   │
│[Gestión de   │  │    15    │  │   13    │  │     2     │   │
│ usuarios]    │  └──────────┘  └─────────┘  └───────────┘   │
│              │                                              │
│              │  Usuarios registrados    [Actualizar lista]   │
│              │  ┌────────────────────────────────────────┐  │
│              │  │ Nombre   │Correo   │Rol   │Estado│Acc. │  │
│              │  │──────────┼─────────┼──────┼──────┼─────│  │
│              │  │ Juan P.  │j@...    │usuar.│Activo│[Des]│  │
│              │  │ María G. │m@...    │usuar.│Activo│[Des]│  │
│              │  │ Pedro L. │p@...    │usuar.│Inact.│[Act]│  │
│              │  └────────────────────────────────────────┘  │
│  [Cerrar     │                                              │
│   sesión]    │                                              │
└──────────────┴──────────────────────────────────────────────┘
```

---

## Descripción de Vistas

| Vista | Clase Java | Acceso | Descripción |
|---|---|---|---|
| Login | `LoginView` | Público | Autenticación con correo y contraseña |
| Registro | `RegisterView` | Público | Creación de nueva cuenta de usuario |
| Dashboard | `DashboardView` | Usuario | Resumen del perfil, última rutina y tarjetas de estadísticas |
| Perfil Físico | `PerfilView` | Usuario | Formulario de datos físicos con cálculo de IMC |
| Rutina | `RutinaView` | Usuario | Tabla de ejercicios de la rutina activa con generación y marcado |
| Progreso | `ProgressView` | Usuario | Registro de mediciones y gráfica de evolución de peso |
| Nutrición | `NutricionView` | Usuario | Cálculo de calorías y macros, consejos por objetivo |
| Administración | `AdminView` | Admin | Tabla de usuarios con acciones de activar/desactivar |

### Componentes Reutilizables

| Componente | Clase Java | Descripción |
|---|---|---|
| Barra lateral | `SidebarComponent` | Navegación, nombre del usuario y botón de cierre de sesión |
| Gestor de vistas | `ViewManager` | Singleton que controla el cambio de pantallas en el `Stage` |

---

> [← Base de Datos](Base-de-Datos) | [Desarrollo →](Desarrollo)
