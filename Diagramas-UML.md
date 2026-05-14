# Diagramas UML

> [← Historias de Usuario](Historias-de-Usuario) | [Arquitectura →](Arquitectura)

---

## Índice

- [Vista de Contexto](#vista-de-contexto)
- [Vista Funcional — Diagrama de Componentes](#vista-funcional--diagrama-de-componentes)
- [Vista Lógica — Diagrama de Clases](#vista-lógica--diagrama-de-clases)
- [Vista de Desarrollo — Diagrama de Paquetes](#vista-de-desarrollo--diagrama-de-paquetes)
- [Vista de Despliegue](#vista-de-despliegue)
- [Archivos XMI para Visual Paradigm](#archivos-xmi-para-visual-paradigm)

---

## Vista de Contexto

El diagrama de contexto representa al sistema **FitPlan** como una caja negra en el centro, mostrando únicamente los actores externos que interactúan con él y los flujos de datos entre ellos.

### Actores del Sistema

| Actor | Tipo | Descripción |
|---|---|---|
| Usuario Regular | Externo | Persona que usa el sistema para planificar su entrenamiento |
| Administrador | Externo | Gestor del sistema con acceso al panel de control |
| Base de Datos Local | Externo | Almacenamiento SQLite embebido en el equipo del usuario |
| Equipo Local (JVM) | Externo | Entorno de ejecución Java en la máquina del usuario |

### Flujos de Datos

| Origen | Flujo | Destino |
|---|---|---|
| Usuario Regular | Datos de perfil y registro | FitPlan |
| FitPlan | Rutinas y recomendaciones | Usuario Regular |
| Administrador | Gestión de cuentas | FitPlan |
| FitPlan | Lista y estado de usuarios | Administrador |
| FitPlan | Persistencia de datos (JDBC) | Base de Datos Local |
| Base de Datos Local | Consulta de datos | FitPlan |
| Equipo Local | Ejecución JVM / Interfaz gráfica | FitPlan |

```
                    ┌──────────────────┐
                    │  Usuario Regular  │
                    └────────┬─────────┘
              Datos de perfil │ ▲ Rutinas y recomendaciones
                              ▼ │
┌──────────┐  Gestión     ┌──────────┐   Persistencia   ┌──────────────┐
│  Admin   │ ──────────►  │ FitPlan  │ ──────────────►  │  SQLite DB   │
│          │ ◄──────────  │          │ ◄──────────────  │   (local)    │
└──────────┘  Reportes    └──────────┘   Consulta        └──────────────┘
                              │ ▲
               Interfaz gráfica │ │ Ejecución JVM
                              ▼ │
                    ┌──────────────────┐
                    │   Equipo Local   │
                    └──────────────────┘
```

---

## Vista Funcional — Diagrama de Componentes

Muestra los componentes de software internos del sistema y cómo se comunican a través de interfaces definidas.

### Componentes

| Componente | Estereotipo | Responsabilidad |
|---|---|---|
| UI Layer | `«component»` | Presentación y captura de eventos del usuario |
| AuthModule | `«component»` | Autenticación y gestión de sesión activa |
| RoutineEngine | `«component»` | Generación de rutinas según objetivo físico |
| NutritionModule | `«component»` | Cálculo de recomendaciones nutricionales |
| ProgressTracker | `«component»` | Registro y consulta de mediciones corporales |
| DataAccessLayer | `«component»` | Abstracción del acceso a la base de datos (DAOs) |
| SQLite DB | `«component»` | Almacenamiento persistente local |

### Interfaces

| Interfaz | Provista por | Requerida por |
|---|---|---|
| `IUserInteraction` | UI Layer | AuthModule |
| `ISessionManagement` | AuthModule | RoutineEngine, ProgressTracker, DataAccessLayer |
| `IRoutineGeneration` | RoutineEngine | DataAccessLayer |
| `IUserProfile` | DataAccessLayer | NutritionModule |
| `INutritionRecommendation` | NutritionModule | — |
| `IProgressData` | ProgressTracker | DataAccessLayer |
| `IDataPersistence` | DataAccessLayer | SQLite DB |

### Diagrama Textual

```
[Actor: Usuario / Administrador]
          │
          ▼
  ┌───────────────┐
  │   UI Layer    │ ──────────────────────────────────────────────┐
  └───────┬───────┘                                               │
          │ IUserInteraction                                      │
          ▼                                                       │
  ┌───────────────┐                                               │
  │  AuthModule   │ ──── ISessionManagement ────►                 │
  └───────────────┘         │                                     │
                            ├──► ┌─────────────────┐             │
                            │    │  RoutineEngine  │             │
                            │    └────────┬────────┘             │
                            │             │ IRoutineGeneration    │
                            ├──► ┌────────────────────┐          │
                            │    │  NutritionModule   │          │
                            │    └────────────────────┘          │
                            │                                     │
                            └──► ┌─────────────────┐             │
                                 │ ProgressTracker │             │
                                 └────────┬────────┘             │
                                          │ IProgressData         │
                                          ▼                       │
                                 ┌─────────────────────┐          │
                                 │  DataAccessLayer    │ ◄────────┘
                                 └──────────┬──────────┘
                                            │ IDataPersistence
                                            ▼
                                    ┌──────────────┐
                                    │  SQLite DB   │
                                    └──────────────┘
```

---

## Vista Lógica — Diagrama de Clases

Representa el modelo de dominio del sistema con sus atributos, métodos y relaciones orientadas a objetos.

### Jerarquía de Clases

```
Usuario (abstract)
├── UsuarioRegular
└── Administrador
```

### Clases del Dominio

#### `Usuario` *(abstracta)*

| Visibilidad | Atributo / Método | Tipo |
|---|---|---|
| `-` | id | int |
| `-` | nombre | String |
| `-` | correo | String |
| `-` | contrasena | String |
| `-` | activo | boolean |
| `+` | `getRol()` *(abstracto)* | String |
| `+` | `getId()` | int |
| `+` | `isActivo()` | boolean |

#### `UsuarioRegular` *extends Usuario*

| Visibilidad | Atributo / Método | Tipo |
|---|---|---|
| `-` | perfilFisico | PerfilFisico |
| `+` | `getRol()` | String |
| `+` | `tienePerfilCompleto()` | boolean |

#### `Administrador` *extends Usuario*

| Visibilidad | Atributo / Método | Tipo |
|---|---|---|
| `+` | `getRol()` | String |

#### `PerfilFisico`

| Visibilidad | Atributo / Método | Tipo |
|---|---|---|
| `-` | id | int |
| `-` | usuarioId | int |
| `-` | peso | double |
| `-` | altura | double |
| `-` | edad | int |
| `-` | genero | String |
| `-` | objetivo | ObjetivoFisico |
| `+` | `calcularIMC()` | double |
| `+` | `clasificarIMC()` | String |

#### `Rutina`

| Visibilidad | Atributo / Método | Tipo |
|---|---|---|
| `-` | id | int |
| `-` | usuarioId | int |
| `-` | nombre | String |
| `-` | objetivo | ObjetivoFisico |
| `-` | fechaCreacion | LocalDate |
| `-` | completada | boolean |
| `-` | ejercicios | List\<Ejercicio\> |
| `+` | `agregarEjercicio(Ejercicio)` | void |
| `+` | `isCompletada()` | boolean |

#### `Ejercicio`

| Visibilidad | Atributo / Método | Tipo |
|---|---|---|
| `-` | id | int |
| `-` | nombre | String |
| `-` | series | int |
| `-` | repeticiones | int |
| `-` | descansoSegundos | int |
| `-` | grupoMuscular | String |
| `-` | objetivo | ObjetivoFisico |

#### `RegistroProgreso`

| Visibilidad | Atributo / Método | Tipo |
|---|---|---|
| `-` | id | int |
| `-` | usuarioId | int |
| `-` | fecha | LocalDate |
| `-` | peso | double |
| `-` | notas | String |

#### `RecomendacionNutricional`

| Visibilidad | Atributo / Método | Tipo |
|---|---|---|
| `-` | caloriasEstimadas | int |
| `-` | proteinasGramos | double |
| `-` | carbohidratosGramos | double |
| `-` | grasasGramos | double |
| `-` | objetivo | ObjetivoFisico |

#### `ObjetivoFisico` *(enum)*

| Literal | Descripción |
|---|---|
| `MASA_MUSCULAR` | Ganar masa muscular |
| `PERDER_GRASA` | Perder grasa |
| `RESISTENCIA` | Mejorar resistencia |

### Relaciones entre Clases

| Origen | Tipo | Destino | Multiplicidad |
|---|---|---|---|
| `Usuario` | Generalización | `UsuarioRegular` | — |
| `Usuario` | Generalización | `Administrador` | — |
| `UsuarioRegular` | Composición | `PerfilFisico` | 1 a 0..1 |
| `UsuarioRegular` | Composición | `RegistroProgreso` | 1 a 0..* |
| `UsuarioRegular` | Asociación | `Rutina` | 1 a 0..* |
| `Rutina` | Composición | `Ejercicio` | 1 a 1..* |
| `PerfilFisico` | Dependencia | `RecomendacionNutricional` | — |
| `PerfilFisico`, `Rutina`, `Ejercicio`, `RecomendacionNutricional` | Uso | `ObjetivoFisico` | — |

---

## Vista de Desarrollo — Diagrama de Paquetes

Muestra la organización del código fuente en paquetes y las dependencias entre capas arquitectónicas.

### Paquetes

| Paquete | Contenido principal |
|---|---|
| `com.fitplan.main` | `App.java` — punto de entrada |
| `com.fitplan.model` | Entidades del dominio: `Usuario`, `PerfilFisico`, `Rutina`, `Ejercicio`, etc. |
| `com.fitplan.controller` | Lógica de negocio: `AuthController`, `RutinaController`, `NutricionController`, etc. |
| `com.fitplan.view` | Pantallas JavaFX: `LoginView`, `DashboardView`, `RutinaView`, etc. |
| `com.fitplan.dao` | Acceso a datos: `UsuarioDAO`, `RutinaDAO`, `PerfilDAO`, etc. |
| `com.fitplan.database` | Conexión y esquema: `DatabaseConnection`, `DatabaseInitializer` |
| `com.fitplan.util` | Utilidades: `PasswordUtil`, `SessionManager`, `ValidacionUtil` |

### Dependencias entre Paquetes

```
┌──────────┐
│   main   │
└────┬─────┘
     │ «use»
     ▼
┌──────────┐
│   view   │
└────┬─────┘
     │ «use»
     ▼
┌────────────────┐     «use»     ┌──────────┐
│  controller    │ ─────────────►│   util   │
└───────┬────────┘               └──────────┘
        │ «use»          «use»
        ├──────────────────────────────┐
        ▼                              ▼
┌──────────┐  «use»   ┌──────────┐  ┌──────────────┐
│   dao    │─────────►│  model   │  │   database   │
└──────────┘          └──────────┘  └──────────────┘
```

---

## Vista de Despliegue

Muestra cómo se despliegan físicamente los artefactos del sistema en el entorno de ejecución.

### Nodos del Sistema

| Nodo | Estereotipo | Descripción |
|---|---|---|
| `:Equipo Local del Usuario` | `«device»` | Máquina física donde se instala FitPlan |
| `:JVM 11+` | `«executionEnvironment»` | Entorno de ejecución Java (contenido dentro del equipo local) |
| `:Sistema Operativo` | `«device»` | Windows, macOS o Linux |

### Artefactos

| Artefacto | Nodo | Descripción |
|---|---|---|
| `FitPlan.jar` | `:JVM 11+` | Aplicación JavaFX empaquetada con todas las capas |
| `fitplan.db` | `:Equipo Local` | Base de datos SQLite generada automáticamente al primer inicio |
| `Java Runtime Environment` | `:Sistema Operativo` | JRE requerido para ejecutar el JAR |

### Comunicaciones

| Origen | Protocolo | Destino |
|---|---|---|
| `FitPlan.jar` | JDBC / SQLite (archivo local) | `fitplan.db` |
| `FitPlan.jar` | Dependencia de ejecución | JRE |
| `:Equipo Local` | Sistema operativo | `:SO` |

### Diagrama Textual

```
┌──────────────────────────────────────────────────────────────┐
│ «device» :Equipo Local del Usuario                            │
│                                                              │
│  ┌──────────────────────────────────────┐                    │
│  │ «executionEnvironment» :JVM 11+       │                    │
│  │                                      │                    │
│  │   ┌────────────────────────────┐     │                    │
│  │   │ «artifact» FitPlan.jar     │     │                    │
│  │   │                            │     │                    │
│  │   │  view / controller /       │     │                    │
│  │   │  model / dao / util        │     │                    │
│  │   └────────────┬───────────────┘     │                    │
│  └────────────────┼─────────────────────┘                    │
│                   │ JDBC / SQLite                             │
│                   ▼                                          │
│   ┌───────────────────────────────┐                          │
│   │ «artifact» fitplan.db         │                          │
│   │ (SQLite — generado al inicio) │                          │
│   └───────────────────────────────┘                          │
└─────────────────────────┬────────────────────────────────────┘
                          │ ejecuta
                          ▼
           ┌──────────────────────────────────┐
           │ «device» :Sistema Operativo      │
           │                                  │
           │  ┌────────────────────────────┐  │
           │  │ «artifact» JRE 11+         │  │
           │  └────────────────────────────┘  │
           └──────────────────────────────────┘
```

---

## Archivos XMI para Visual Paradigm

Los 5 diagramas están disponibles en formato XMI para importación directa en Visual Paradigm.

| Archivo | Diagrama | Tipo en Visual Paradigm |
|---|---|---|
| `01_vista_contexto.xmi` | Vista de Contexto | Use Case Diagram |
| `02_vista_funcional.xmi` | Vista Funcional | Component Diagram |
| `03_vista_logica.xmi` | Vista Lógica | Class Diagram |
| `04_vista_desarrollo.xmi` | Vista de Desarrollo | Package Diagram |
| `05_vista_despliegue.xmi` | Vista de Despliegue | Deployment Diagram |

**Pasos de importación:**
1. `File > Import > XMI Import...`
2. Seleccionar el archivo `.xmi`
3. Crear un nuevo diagrama del tipo indicado
4. Arrastrar elementos desde el panel `Model Explorer`
5. Aplicar `Diagram > Layout > Auto Layout > Hierarchical`

---

> [← Historias de Usuario](Historias-de-Usuario) | [Arquitectura →](Arquitectura)
