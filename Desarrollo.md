# Desarrollo

> [← Diseño de Interfaces](Diseño-de-Interfaces) | [Conclusiones →](Conclusiones)

---

## Índice

- [Estructura del Proyecto](#estructura-del-proyecto)
- [Punto de Entrada](#punto-de-entrada)
- [Modelos](#modelos)
- [Vistas](#vistas)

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
```

**Conteo de archivos por capa:**

| Capa | Archivos |
|---|---|
| model | 9 |
| controller | 6 |
| view | 10 |
| dao | 5 |
| database | 2 |
| util | 3 |
| resources | 1 |
| **Total** | **36** |

---

## Punto de Entrada

### `App.java`

Clase principal que extiende `javafx.application.Application`. Inicializa la base de datos y lanza la primera vista.

```java
public class App extends Application {

    @Override
    public void start(Stage primaryStage) {
        DatabaseInitializer.initialize();
        ViewManager.getInstance().setPrimaryStage(primaryStage);
        primaryStage.setResizable(true);
        primaryStage.show();
        ViewManager.getInstance().mostrarLogin();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

**Flujo de inicio:**
1. `DatabaseInitializer.initialize()` crea las tablas e inserta datos semilla si no existen.
2. `ViewManager.getInstance()` registra el `Stage` principal.
3. Se muestra la pantalla de login como punto de entrada al usuario.

---

## Modelos

Los modelos son clases Java puras (POJOs) que representan las entidades del dominio.

### Jerarquía y herencia

```java
// Clase abstracta base
public abstract class Usuario {
    private int id;
    private String nombre;
    private String correo;
    private String contrasena;
    private boolean activo;

    public abstract String getRol();  // Polimorfismo
}

// Subclase: usuario regular
public class UsuarioRegular extends Usuario {
    private PerfilFisico perfilFisico;

    @Override
    public String getRol() { return "usuario"; }

    public boolean tienePerfilCompleto() {
        return perfilFisico != null;
    }
}

// Subclase: administrador
public class Administrador extends Usuario {
    @Override
    public String getRol() { return "admin"; }
}
```

### Cálculo de IMC en `PerfilFisico`

```java
public double calcularIMC() {
    double alturaMetros = altura / 100.0;
    return peso / (alturaMetros * alturaMetros);
}

public String clasificarIMC() {
    double imc = calcularIMC();
    if (imc < 18.5) return "Bajo peso";
    if (imc < 25.0) return "Normal";
    if (imc < 30.0) return "Sobrepeso";
    return "Obesidad";
}
```

### Enumeración `ObjetivoFisico`

```java
public enum ObjetivoFisico {
    MASA_MUSCULAR("Ganar masa muscular"),
    PERDER_GRASA("Perder grasa"),
    RESISTENCIA("Mejorar resistencia");

    private final String descripcion;

    ObjetivoFisico(String descripcion) {
        this.descripcion = descripcion;
    }
}
```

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
