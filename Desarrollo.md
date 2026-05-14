# Desarrollo

> [← Diseño de Interfaces](Diseño-de-Interfaces) | [Conclusiones →](Conclusiones)

---

## Índice

- [Estructura del Proyecto](#estructura-del-proyecto)
- [Vistas](#vistas)
- [Utilidades](#utilidades)


---

## Estructura del Proyecto

```
fitplan/
├── pom.xml                                  ← Dependencias Maven
├── README.md
├── PRESENTACION.md
└── src/
    └── main/
        ├── java/
        │   └── com/fitplan/
        │       ├── main/
        │       │   └── App.java
        │       ├── model/
        │       │   ├── Usuario.java
        │       │   ├── UsuarioRegular.java
        │       │   ├── Administrador.java
        │       │   ├── PerfilFisico.java
        │       │   ├── Rutina.java
        │       │   ├── Ejercicio.java
        │       │   ├── RegistroProgreso.java
        │       │   ├── RecomendacionNutricional.java
        │       │   └── ObjetivoFisico.java
        │       ├── controller/
        │       │   ├── AuthController.java
        │       │   ├── UsuarioController.java
        │       │   ├── RutinaController.java
        │       │   ├── NutricionController.java
        │       │   ├── ProgressController.java
        │       │   └── AdminController.java
        │       ├── view/
        │       │   ├── LoginView.java
        │       │   ├── RegisterView.java
        │       │   ├── DashboardView.java
        │       │   ├── PerfilView.java
        │       │   ├── RutinaView.java
        │       │   ├── ProgressView.java
        │       │   ├── NutricionView.java
        │       │   ├── AdminView.java
        │       │   ├── SidebarComponent.java
        │       │   └── ViewManager.java
        │       ├── dao/
        │       │   ├── UsuarioDAO.java
        │       │   ├── PerfilDAO.java
        │       │   ├── RutinaDAO.java
        │       │   ├── EjercicioDAO.java
        │       │   └── ProgressDAO.java
        │       ├── database/
        │       │   ├── DatabaseConnection.java
        │       │   └── DatabaseInitializer.java
        │       └── util/
        │           ├── PasswordUtil.java
        │           ├── SessionManager.java
        │           └── ValidacionUtil.java
        └── resources/
            └── styles/
                └── app.css

---
---

## Vistas

Las vistas se construyen programáticamente en JavaFX sin FXML.

### Patrón de Construcción

Cada vista sigue el mismo patrón:

```java
public class DashboardView {

    private final BorderPane root;

    public DashboardView() {
        this.root = buildUI();   // Construcción en el constructor
    }

    private BorderPane buildUI() {
        BorderPane layout = new BorderPane();
        layout.setLeft(new SidebarComponent("Dashboard").getRoot());  // Sidebar reutilizable
        // ... construir contenido central
        return layout;
    }

    public BorderPane getRoot() {
        return root;   // ViewManager llama a getRoot() para obtener el nodo raíz
    }
}
```

### Navegación con `ViewManager`

```java
public class ViewManager {

    private static ViewManager instance;
    private Stage primaryStage;

    public void mostrarDashboard() {
        DashboardView view = new DashboardView();
        Scene scene = new Scene(view.getRoot(), 960, 640);
        scene.getStylesheets().add(getClass().getResource("/styles/app.css").toExternalForm());
        primaryStage.setTitle("FitPlan - Dashboard");
        primaryStage.setScene(scene);
        primaryStage.centerOnScreen();
    }
}
```

### Gráfica de Progreso con `LineChart`

```java
private void actualizarGrafica(List<RegistroProgreso> registros) {
    grafica.getData().clear();
    if (registros.isEmpty()) return;

    XYChart.Series<Number, Number> serie = new XYChart.Series<>();
    for (int i = 0; i < registros.size(); i++) {
        serie.getData().add(new XYChart.Data<>(i + 1, registros.get(i).getPeso()));
    }
    grafica.getData().add(serie);
}
```

---

## Utilidades

### `PasswordUtil` — Cifrado SHA-256

```java
public static String hashPassword(String plainPassword) {
    MessageDigest digest = MessageDigest.getInstance("SHA-256");
    byte[] encodedHash = digest.digest(plainPassword.getBytes());
    StringBuilder hexString = new StringBuilder();
    for (byte b : encodedHash) {
        String hex = Integer.toHexString(0xff & b);
        if (hex.length() == 1) hexString.append('0');
        hexString.append(hex);
    }
    return hexString.toString();
}
```

### `SessionManager` — Patrón Singleton

```java
public class SessionManager {

    private static SessionManager instance;
    private Usuario usuarioActual;

    private SessionManager() {}

    public static SessionManager getInstance() {
        if (instance == null) {
            instance = new SessionManager();
        }
        return instance;
    }

    public void iniciarSesion(Usuario usuario) { this.usuarioActual = usuario; }
    public void cerrarSesion()                 { this.usuarioActual = null; }
    public boolean haySesionActiva()           { return usuarioActual != null; }
}
```

### `ValidacionUtil` — Validaciones Estáticas

| Método | Regla |
|---|---|
| `esCorreoValido(String)` | Expresión regular `^[\w.-]+@[\w.-]+\.[a-zA-Z]{2,}$` |
| `esContrasenaValida(String)` | Longitud mínima de 8 caracteres |
| `esPesoValido(double)` | Rango 30.0 a 300.0 kg |
| `esAlturaValida(double)` | Rango 100.0 a 250.0 cm |
| `esEdadValida(int)` | Rango 10 a 100 años |
| `noEsVacio(String)` | No nulo y no solo espacios |

---

---

## Utilidades

### `PasswordUtil` — Cifrado SHA-256

```java
public static String hashPassword(String plainPassword) {
    MessageDigest digest = MessageDigest.getInstance("SHA-256");
    byte[] encodedHash = digest.digest(plainPassword.getBytes());
    StringBuilder hexString = new StringBuilder();
    for (byte b : encodedHash) {
        String hex = Integer.toHexString(0xff & b);
        if (hex.length() == 1) hexString.append('0');
        hexString.append(hex);
    }
    return hexString.toString();
}
```

### `SessionManager` — Patrón Singleton

```java
public class SessionManager {

    private static SessionManager instance;
    private Usuario usuarioActual;

    private SessionManager() {}

    public static SessionManager getInstance() {
        if (instance == null) {
            instance = new SessionManager();
        }
        return instance;
    }

    public void iniciarSesion(Usuario usuario) { this.usuarioActual = usuario; }
    public void cerrarSesion()                 { this.usuarioActual = null; }
    public boolean haySesionActiva()           { return usuarioActual != null; }
}
```

### `ValidacionUtil` — Validaciones Estáticas

| Método | Regla |
|---|---|
| `esCorreoValido(String)` | Expresión regular `^[\w.-]+@[\w.-]+\.[a-zA-Z]{2,}$` |
| `esContrasenaValida(String)` | Longitud mínima de 8 caracteres |
| `esPesoValido(double)` | Rango 30.0 a 300.0 kg |
| `esAlturaValida(double)` | Rango 100.0 a 250.0 cm |
| `esEdadValida(int)` | Rango 10 a 100 años |
| `noEsVacio(String)` | No nulo y no solo espacios |

---

### Comandos de Uso

```bash
# Compilar y ejecutar
mvn clean javafx:run

# Compilar y empaquetar JAR ejecutable
mvn clean package

# El JAR ejecutable se genera en target/fitplan-1.0.0-executable.jar
```

---

> [← Diseño de Interfaces](Diseño-de-Interfaces) | [Conclusiones →](Conclusiones)
