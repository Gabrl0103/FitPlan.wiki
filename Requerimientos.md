# Requerimientos — FitPlan v2.0

> [← Home](Home) | [Historias de Usuario →](Historias-de-Usuario)

---

## Requisitos Funcionales

| ID | Descripción | Prioridad |
|---|---|---|
| RF-01 | Registrar usuarios con correo y contraseña | Alta |
| RF-02 | Autenticar usuarios con roles (admin / usuario) | Alta |
| RF-03 | Gestionar perfil físico (peso, altura, edad, género, objetivo) | Alta |
| RF-04 | Calcular IMC según estándar OMS | Alta |
| RF-05 | Generar rutinas de entrenamiento por objetivo físico | Alta |
| RF-06 | Seleccionar ejercicios aleatorios según objetivo | Media |
| RF-07 | Marcar rutinas como completadas | Media |
| RF-08 | Calcular recomendaciones nutricionales (Harris-Benedict) | Alta |
| RF-09 | Registrar mediciones de progreso corporal | Media |
| RF-10 | Consultar historial de progreso | Media |
| RF-11 | Listar usuarios del sistema (admin) | Media |
| RF-12 | Activar y desactivar cuentas de usuario (admin) | Media |
| RF-13 | Persistir todos los datos en MongoDB Atlas | Alta |

---

## Requisitos No Funcionales

| ID | Descripción |
|---|---|
| RNF-01 | Arquitectura en capas: model, repository, service |
| RNF-02 | Persistencia usando MongoDB Atlas |
| RNF-03 | Separación clara de responsabilidades por capa |
| RNF-04 | Contraseñas cifradas con SHA-256 |
| RNF-05 | Conexión a MongoDB mediante Singleton |
| RNF-06 | Datos semilla idempotentes al iniciar |
| RNF-07 | Código mantenible y escalable |
| RNF-08 | Compatible con Java 11 y Maven |
