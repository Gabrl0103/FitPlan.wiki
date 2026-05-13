# Requerimientos

> [← Inicio](Home) | [Historias de Usuario →](Historias-de-Usuario)

---

## Índice

- [Requerimientos Funcionales](#requerimientos-funcionales)
- [Requerimientos No Funcionales](#requerimientos-no-funcionales)

---

## Requerimientos Funcionales

Los requerimientos funcionales describen las capacidades que el sistema debe proveer al usuario.

| ID | Requerimiento | Prioridad |
|---|---|---|
| RF-01 | El sistema debe permitir el registro de nuevos usuarios con nombre, correo electrónico, contraseña y rol asignado. | Alta |
| RF-02 | El sistema debe permitir el inicio de sesión mediante correo electrónico y contraseña, validando credenciales contra la base de datos. | Alta |
| RF-03 | El sistema debe permitir al usuario registrar y editar su perfil físico: peso, altura, edad, género y objetivo físico. | Alta |
| RF-04 | El sistema debe calcular automáticamente el Índice de Masa Corporal (IMC) a partir del peso y la altura registrados. | Alta |
| RF-05 | El sistema debe generar una rutina de entrenamiento según el objetivo físico del usuario: ganar masa muscular, perder grasa o mejorar resistencia. | Alta |
| RF-06 | Cada rutina generada debe contener: nombre del ejercicio, series, repeticiones, tiempo de descanso y grupo muscular trabajado. | Alta |
| RF-07 | El sistema debe permitir al usuario consultar el historial de rutinas que le han sido asignadas, ordenadas por fecha descendente. | Media |
| RF-08 | El sistema debe generar recomendaciones nutricionales básicas (distribución de macronutrientes y consumo calórico estimado) según el perfil y objetivo del usuario. | Media |
| RF-09 | El sistema debe permitir al usuario registrar mediciones corporales periódicas: peso actual, fecha y notas opcionales. | Media |
| RF-10 | El sistema debe mostrar una gráfica de evolución de peso a lo largo del tiempo usando los registros de progreso. | Media |
| RF-11 | El sistema debe mostrar estadísticas básicas del usuario: número de rutinas completadas, peso actual e IMC. | Media |
| RF-12 | El sistema debe permitir al administrador listar, activar y desactivar cuentas de usuario. | Alta |
| RF-13 | El sistema debe permitir al administrador visualizar todos los usuarios registrados con su información básica. | Alta |
| RF-14 | El sistema debe validar todos los formularios antes de procesar información: campos obligatorios, formatos correctos y rangos válidos. | Alta |
| RF-15 | El sistema debe permitir el cierre de sesión seguro, eliminando la sesión activa del usuario. | Alta |
| RF-16 | El sistema debe diferenciar la interfaz y las opciones disponibles según el rol del usuario autenticado (admin vs. usuario regular). | Alta |
| RF-17 | El sistema debe permitir al usuario marcar una rutina como completada en el día actual. | Baja |

---

## Requerimientos No Funcionales

Los requerimientos no funcionales describen las restricciones de calidad, rendimiento y diseño que debe cumplir el sistema.

| ID | Requerimiento | Categoría |
|---|---|---|
| RNF-01 | El sistema debe ejecutarse en cualquier equipo con Java 11 o superior instalado, sin configuración adicional. | Portabilidad |
| RNF-02 | El tiempo de respuesta para operaciones de lectura y escritura no debe superar los 2 segundos en condiciones normales de uso. | Rendimiento |
| RNF-03 | Las contraseñas de los usuarios deben almacenarse cifradas en la base de datos utilizando SHA-256. | Seguridad |
| RNF-04 | El sistema debe seguir el patrón de arquitectura MVC de forma consistente en todos sus módulos. | Mantenibilidad |
| RNF-05 | El código fuente debe estar organizado en paquetes que reflejen claramente la capa arquitectónica a la que pertenecen. | Mantenibilidad |
| RNF-06 | La interfaz gráfica debe ser desarrollada con JavaFX y seguir un diseño limpio, consistente y usable sin capacitación. | Usabilidad |
| RNF-07 | El sistema debe ser capaz de manejar hasta 100 usuarios registrados sin degradación perceptible del rendimiento. | Escalabilidad |
| RNF-08 | Todos los errores de base de datos deben ser capturados mediante manejo de excepciones y mostrados con mensajes comprensibles al usuario. | Confiabilidad |
| RNF-09 | La base de datos debe ser SQLite para facilitar la portabilidad sin necesidad de servidor externo. | Portabilidad |
| RNF-10 | El sistema debe aplicar principios de encapsulamiento, herencia y polimorfismo de forma coherente en el modelo de dominio. | Mantenibilidad |
| RNF-11 | La aplicación debe tener un archivo de configuración separado (`DatabaseConnection.java`) para los parámetros de conexión a la base de datos. | Mantenibilidad |

---

## Resumen por Prioridad

| Prioridad | Funcionales | No Funcionales |
|---|---|---|
| Alta | 10 | 5 |
| Media | 5 | 4 |
| Baja | 2 | 2 |
| **Total** | **17** | **11** |

---

> [← Inicio](Home) | [Historias de Usuario →](Historias-de-Usuario)
