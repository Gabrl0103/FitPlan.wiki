# Arquitectura del Software — FitPlan v2.0

> [← Diagramas UML](Diagramas-UML) | [Base de Datos →](Base-de-Datos)

---

## Patrón Arquitectónico

FitPlan implementa **arquitectura en capas** con **MVC**. Las dependencias fluyen siempre de arriba hacia abajo.

```
┌─────────────────────────────────────┐
│      CAPA DE PRESENTACIÓN           │  JavaFX — Vistas
├─────────────────────────────────────┤
│      CAPA DE NEGOCIO                │  Controllers
├─────────────────────────────────────┤
│      CAPA DE MODELO                 │  Entidades del dominio
├─────────────────────────────────────┤
│      CAPA DE ACCESO A DATOS         │  DAOs — SQL encapsulado
├─────────────────────────────────────┤
│      CAPA DE INFRAESTRUCTURA        │  DatabaseConnection
├─────────────────────────────────────┤
│      UTILIDADES TRANSVERSALES       │  PasswordUtil, SessionManager
└─────────────────────────────────────┘
```

---

## Principios SOLID

| Principio | Aplicación |
|---|---|
| **SRP** | Cada clase tiene una única responsabilidad |
| **OCP** | Usuario abstracta: extensible sin modificar |
| **LSP** | UsuarioRegular y Administrador sustituyen a Usuario |
| **DIP** | Controllers dependen de DAOs, no de SQL directo |

---

## Patrones de Diseño

### Singleton
```java
public static synchronized DatabaseConnection getInstance() {
    if (instance == null || instance.connection.isClosed()) {
        instance = new DatabaseConnection();
    }
    return instance;
}
```

### Factory Method
```java
private Usuario mapearUsuario(ResultSet rs) throws SQLException {
    return "admin".equals(rol)
        ? new Administrador(id, nombre, correo, pass, activo)
        : new UsuarioRegular(id, nombre, correo, pass, activo);
}
```

### Value Object
```java
public class RecomendacionNutricional {
    private final int caloriasEstimadas;    // final — inmutable
    private final double proteinasGramos;  // final — inmutable
}
```

---

## Organización de Paquetes

```
src/main/java/com/fitplan/
├── main/         App.java
├── model/        Usuario, UsuarioRegular, Administrador, PerfilFisico,
│                 Rutina, Ejercicio, RegistroProgreso,
│                 RecomendacionNutricional, ObjetivoFisico
├── controller/   AuthController, UsuarioController, RutinaController,
│                 NutricionController, ProgressController, AdminController
├── view/         LoginView, RegisterView, DashboardView, PerfilView,
│                 RutinaView, ProgressView, NutricionView, AdminView,
│                 SidebarComponent, ViewManager
├── dao/          UsuarioDAO, PerfilDAO, RutinaDAO, EjercicioDAO, ProgressDAO
├── database/     DatabaseConnection, DatabaseInitializer
└── util/         PasswordUtil, SessionManager, ValidacionUtil
```

---

## Responsabilidad de Cada Clase Principal

| Clase | Responsabilidad |
|---|---|
| App | Punto de entrada. Inicializa DB y lanza login |
| ViewManager | Singleton de navegación entre pantallas |
| SidebarComponent | Barra lateral reutilizable en todas las vistas |
| DatabaseConnection | Singleton JDBC con PRAGMA foreign_keys = ON |
| DatabaseInitializer | DDL + datos semilla idempotentes |
| SessionManager | Estado de sesión activa, se limpia al logout |
| AuthController | Login con SHA-256, registro, logout |
| RutinaController | Generación aleatoria de rutinas por objetivo |
| NutricionController | TMB Harris-Benedict + ajuste del enum |
| UsuarioDAO | CRUD usuarios + Factory Method por rol |
| ObjetivoFisico | Enum con ajuste calórico embebido (OCP) |
| RecomendacionNutricional | Value Object inmutable |
