# Desarrollo

> [← Diseño de Interfaces](Diseño-de-Interfaces) | [Conclusiones →](Conclusiones)

---

## Índice

- [Estructura del Proyecto](#estructura-del-proyecto)
- [Punto de Entrada](#punto-de-entrada)
- [Modelos](#modelos)
- [Controladores](#controladores)
- [Capa DAO](#capa-dao)
- [Vistas](#vistas)
- [Utilidades](#utilidades)
- [Base de Datos](#base-de-datos-1)
- [Configuración Maven](#configuración-maven)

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

## Controladores

Los controladores implementan la lógica de negocio y actúan como intermediarios entre las vistas y los DAOs.

### `AuthController`

Gestiona autenticación con validación y cifrado SHA-256.

```java
public boolean login(String correo, String contrasena) {
    if (!ValidacionUtil.esCorreoValido(correo) || !ValidacionUtil.noEsVacio(contrasena)) {
        return false;
    }
    Optional<Usuario> usuario = usuarioDAO.buscarPorCorreo(correo);
    if (usuario.isPresent() && usuario.get().isActivo()) {
        if (PasswordUtil.verificar(contrasena, usuario.get().getContrasena())) {
            SessionManager.getInstance().iniciarSesion(usuario.get());
            return true;
        }
    }
    return false;
}
```

### `RutinaController`

Generación aleatoria de rutinas seleccionando 6 ejercicios del objetivo dado.

```java
public Rutina generarRutina(ObjetivoFisico objetivo) {
    int usuarioId = SessionManager.getInstance().getUsuarioActual().getId();
    List<Ejercicio> disponibles = ejercicioDAO.buscarPorObjetivo(objetivo);
    Collections.shuffle(disponibles);
    List<Ejercicio> seleccionados = disponibles.subList(0, Math.min(6, disponibles.size()));

    String nombre = "Rutina " + objetivo.getDescripcion() + " - " + LocalDate.now();
    Rutina rutina = new Rutina(0, usuarioId, nombre, objetivo, LocalDate.now(), false);

    int rutinaId = rutinaDAO.insertar(rutina);
    rutina.setId(rutinaId);

    for (Ejercicio ejercicio : seleccionados) {
        rutinaDAO.asociarEjercicio(rutinaId, ejercicio.getId());
        rutina.agregarEjercicio(ejercicio);
    }
    return rutina;
}
```

### `NutricionController`

Implementa la fórmula de Harris-Benedict para calcular necesidades calóricas.

```java
private double calcularTMB(PerfilFisico perfil) {
    if ("Masculino".equals(perfil.getGenero())) {
        return 88.36 + (13.4 * perfil.getPeso()) + (4.8 * perfil.getAltura()) - (5.7 * perfil.getEdad());
    } else {
        return 447.6 + (9.2 * perfil.getPeso()) + (3.1 * perfil.getAltura()) - (4.3 * perfil.getEdad());
    }
}

private double ajustarPorObjetivo(double tmb, ObjetivoFisico objetivo) {
    double factorActividad = 1.55;
    switch (objetivo) {
        case MASA_MUSCULAR: return (tmb * factorActividad) + 300;  // Superávit
        case PERDER_GRASA:  return (tmb * factorActividad) - 400;  // Déficit
        default:            return tmb * factorActividad;
    }
}
```

### Resumen de Controladores

| Controlador | Métodos Principales | Descripción |
|---|---|---|
| `AuthController` | `login()`, `registrar()`, `logout()` | Autenticación y registro |
| `UsuarioController` | `guardarPerfil()`, `obtenerPerfilActual()` | Gestión del perfil físico |
| `RutinaController` | `generarRutina()`, `obtenerHistorial()`, `marcarCompletada()` | Rutinas de entrenamiento |
| `NutricionController` | `calcularRecomendacion()` | Cálculo nutricional Harris-Benedict |
| `ProgressController` | `registrarMedicion()`, `obtenerHistorial()` | Seguimiento de peso |
| `AdminController` | `listarUsuarios()`, `activarUsuario()`, `desactivarUsuario()` | Panel de administración |

---

## Capa DAO

Los DAOs encapsulan todas las operaciones SQL usando `PreparedStatement` para prevenir inyección SQL.

### Patrón General de un DAO

```java
public class UsuarioDAO {

    private final Connection connection;

    public UsuarioDAO() {
        this.connection = DatabaseConnection.getInstance().getConnection();
    }

    public Optional<Usuario> buscarPorCorreo(String correo) throws SQLException {
        String sql = "SELECT * FROM usuarios WHERE correo = ?";
        try (PreparedStatement stmt = connection.prepareStatement(sql)) {
            stmt.setString(1, correo);
            ResultSet rs = stmt.executeQuery();
            if (rs.next()) {
                return Optional.of(mapearUsuario(rs));
            }
        }
        return Optional.empty();
    }

    private Usuario mapearUsuario(ResultSet rs) throws SQLException {
        int id         = rs.getInt("id");
        String nombre  = rs.getString("nombre");
        String correo  = rs.getString("correo");
        String pass    = rs.getString("contrasena");
        String rol     = rs.getString("rol");
        boolean activo = rs.getInt("activo") == 1;

        if ("admin".equals(rol)) {
            return new Administrador(id, nombre, correo, pass, activo);
        }
        return new UsuarioRegular(id, nombre, correo, pass, activo);
    }
}
```

> `mapearUsuario()` implementa el patrón **Factory Method**: decide qué subclase instanciar según el campo `rol` de la base de datos.

### Operaciones por DAO

| DAO | Operaciones |
|---|---|
| `UsuarioDAO` | `insertar()`, `buscarPorCorreo()`, `listarTodos()`, `actualizarEstado()`, `correoExiste()` |
| `PerfilDAO` | `insertar()`, `actualizar()`, `buscarPorUsuarioId()` |
| `RutinaDAO` | `insertar()`, `asociarEjercicio()`, `buscarPorUsuario()`, `marcarComoCompletada()`, `contarCompletadas()` |
| `EjercicioDAO` | `buscarPorObjetivo()`, `buscarPorRutina()` |
| `ProgressDAO` | `insertar()`, `buscarPorUsuario()`, `buscarUltimos()` |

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

## Base de Datos

### `DatabaseConnection` — Singleton JDBC

```java
public class DatabaseConnection {

    private static final String URL = "jdbc:sqlite:fitplan.db";
    private static DatabaseConnection instance;
    private Connection connection;

    private DatabaseConnection() {
        this.connection = DriverManager.getConnection(URL);
        this.connection.createStatement().execute("PRAGMA foreign_keys = ON");
    }

    public static DatabaseConnection getInstance() {
        try {
            if (instance == null || instance.connection.isClosed()) {
                instance = new DatabaseConnection();
            }
        } catch (SQLException e) {
            instance = new DatabaseConnection();
        }
        return instance;
    }
}
```

---

## Configuración Maven

### Dependencias Principales (`pom.xml`)

```xml
<dependencies>
    <!-- JavaFX 17 -->
    <dependency>
        <groupId>org.openjfx</groupId>
        <artifactId>javafx-controls</artifactId>
        <version>17.0.2</version>
    </dependency>

    <!-- SQLite JDBC -->
    <dependency>
        <groupId>org.xerial</groupId>
        <artifactId>sqlite-jdbc</artifactId>
        <version>3.43.0.0</version>
    </dependency>
</dependencies>
```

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
