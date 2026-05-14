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
| RF-01 | El sistema debe permitir el registro de nuevos usuarios con nombre, correo electrónico, contraseña y rol asignado. 
| RF-02 | El sistema debe permitir el inicio de sesión mediante correo electrónico y contraseña, validando credenciales contra la base de datos. 
| RF-03 | El sistema debe permitir al usuario registrar y editar su perfil físico: peso, altura, edad, género y objetivo físico. 
| RF-04 | El sistema debe calcular automáticamente el Índice de Masa Corporal (IMC) a partir del peso y la altura registrados. 
| RF-05 | El sistema debe generar una rutina de entrenamiento según el objetivo físico del usuario: ganar masa muscular, perder grasa o mejorar resistencia. 
| RF-06 | Cada rutina generada debe contener: nombre del ejercicio, series, repeticiones, tiempo de descanso y grupo muscular trabajado. 
| RF-07 | El sistema debe permitir al usuario consultar el historial de rutinas que le han sido asignadas, ordenadas por fecha descendente. 
| RF-08 | El sistema debe generar recomendaciones nutricionales básicas (distribución de macronutrientes y consumo calórico estimado) según el perfil y objetivo del usuario. 
| RF-09 | El sistema debe permitir al usuario registrar mediciones corporales periódicas: peso actual, fecha y notas opcionales. 
| RF-10 | El sistema debe mostrar una gráfica de evolución de peso a lo largo del tiempo usando los registros de progreso. 
| RF-11 | El sistema debe mostrar estadísticas básicas del usuario: número de rutinas completadas, peso actual e IMC. 
| RF-12 | El sistema debe permitir al administrador listar, activar y desactivar cuentas de usuario. 
| RF-13 | El sistema debe permitir al administrador visualizar todos los usuarios registrados con su información básica. 
| RF-14 | El sistema debe validar todos los formularios antes de procesar información: campos obligatorios, formatos correctos y rangos válidos. 
| RF-15 | El sistema debe permitir el cierre de sesión seguro.
| RF-16 | El sistema debe diferenciar la interfaz y las opciones disponibles según el rol del usuario autenticado (admin vs. usuario regular). 
| RF-17 | El sistema debe permitir al usuario marcar una rutina como completada en el día actual. 
---

## Requerimientos No Funcionales

Los requerimientos no funcionales describen las restricciones de calidad, rendimiento y diseño que debe cumplir el sistema.

| ID | Requerimiento | Categoría |
|---|---|---|
| RNF-01 | El sistema debe ejecutarse en cualquier equipo con Java 11 o superior instalado, sin configuración adicional. 
| RNF-02 | El tiempo de respuesta para operaciones de lectura y escritura no debe superar los 2 segundos en condiciones normales de uso.
| RNF-03 | El sistema debe seguir el patrón de arquitectura MVC de forma consistente en todos sus módulos. 
| RNF-04 | El código fuente debe estar organizado en paquetes que reflejen claramente la capa arquitectónica a la que pertenecen. 
| RNF-05 | La interfaz gráfica debe ser desarrollada con JavaFX y seguir un diseño limpio, consistente y usable sin capacitación. 
| RNF-06 | El sistema debe ser capaz de manejar hasta 100 usuarios registrados sin degradación perceptible del rendimiento. 
| RNF-07 | Todos los errores de base de datos deben ser capturados mediante manejo de excepciones y mostrados con mensajes comprensibles al usuario. 
| RNF-08 | La base de datos debe ser SQLite para facilitar la portabilidad sin necesidad de servidor externo. 
| RNF-09 | El sistema debe aplicar principios de encapsulamiento, herencia y polimorfismo de forma coherente en el modelo de dominio. 
| RNF-10 | La aplicación debe tener un archivo de configuración separado (`DatabaseConnection.java`) para los parámetros de conexión a la base de datos. 


> [← Inicio](Home) | [Historias de Usuario →](Historias-de-Usuario)
