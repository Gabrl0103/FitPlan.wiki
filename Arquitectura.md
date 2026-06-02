# Arquitectura del Software — FitPlan 

> [← Diagramas UML](Diagramas-UML) | [Base de Datos →](Base-de-Datos)

---

## Patrón Arquitectónico

FitPlan implementa **arquitectura en capas** con **MVC**. Las dependencias fluyen siempre de arriba hacia abajo.

```
┌─────────────────────────────────────┐
│      CAPA DE PRESENTACIÓN           │  Vistas - Interfaz
├─────────────────────────────────────┤
│      CAPA DE NEGOCIO                │  Controladores
├─────────────────────────────────────┤
│      CAPA DE MODELO                 │  Entidades del dominio
├─────────────────────────────────────┤
│      CAPA DE ACCESO A DATOS         │  SQL encapsulado
├─────────────────────────────────────┤
│      CAPA DE INFRAESTRUCTURA        │  DatabaseConnection
├─────────────────────────────────────┤
│      UTILIDADES TRANSVERSALES       │  PasswordUtil, SessionManager
└─────────────────────────────────────┘
```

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
| SessionManager | Estado de sesión activa |
| AuthController | Login, registro, logout |
| RutinaController | Generación aleatoria de rutinas por objetivo |
| ObjetivoFisico | Enum con ajuste calóricos |
| RecomendacionNutricional | Value Object inmutable |
