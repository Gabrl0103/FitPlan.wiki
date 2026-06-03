# Conclusiones — FitPlan 



---

## Resultados Obtenidos

FitPlan cumple todos los requerimientos funcionales y no funcionales establecidos:

| Objetivo | Estado |
|---|---|
| Autenticación con roles diferenciados | ✓ Completado |
| Perfil físico con cálculo de IMC | ✓ Completado |
| Generación de rutinas por objetivo | ✓ Completado |
| Recomendaciones nutricionales Harris-Benedict | ✓ Completado |
| Seguimiento de progreso corporal | ✓ Completado |
| Panel de administración de usuarios | ✓ Completado |
| Persistencia en MongoDB Atlas | ✓ Completado |
| Arquitectura en capas model/repository/service | ✓ Completado |
| 10 tests funcionales ejecutados correctamente | ✓ Completado |

---

## Principios y Patrones Aplicados

| Principio / Patrón | Aplicación en FitPlan |
|---|---|
| **Arquitectura en capas** | model → repository → service  |
| **Singleton** | MongoConfig — única conexión a MongoDB durante toda la ejecución |
| **Factory Method** | `mapearUsuario()` en UsuarioRepository — decide subclase según rol |
| **Template Method** | `Usuario` abstracta — getRol() definido por cada subclase |
---

## Tecnologías Utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 11 | Lenguaje principal |
| MongoDB Atlas | Cloud | Base de datos en la nube |
| MongoDB Driver Sync | 4.11.0 | Conexión Java → MongoDB |
| Maven | 3.6+ | Gestión de dependencias y build |

---

## Estructura de Colecciones MongoDB

El sistema gestiona 5 colecciones en MongoDB Atlas:

```
fitplan (base de datos)
├── usuarios           — cuentas con roles y estado
├── perfiles_fisicos   — datos físicos por usuario
├── ejercicios         — catálogo de 18 ejercicios semilla
├── rutinas            — rutinas generadas con ejercicios asignados
└── registros_progreso — historial de peso corporal
```

---

## Evidencia de Funcionamiento

Al ejecutar los test el sistema demuestra:

```
TEST 1  — Login admin@fitplan.com          ✓
TEST 2  — Registro de usuario regular      ✓
TEST 3  — Login usuario regular            ✓
TEST 4  — Perfil físico + IMC 23.67 Normal ✓
TEST 5  — Rutina 6 ejercicios generada     ✓
TEST 6  — Rutina marcada como completada   ✓
TEST 7  — Nutrición 3041 kcal calculada    ✓
TEST 8  — 3 registros de progreso          ✓
TEST 9  — Panel admin 3 usuarios listados  ✓
TEST 10 — Activar / Desactivar usuario     ✓
```
---

## IMAGENES
1.
<img width="394" height="138" alt="image" src="https://github.com/user-attachments/assets/5f2106b8-a096-4752-a3ba-33197ea4ab58" />

2.
<img width="335" height="119" alt="image" src="https://github.com/user-attachments/assets/f4543dd2-dc05-4197-9e21-c0425bae14a8" />

3.
<img width="363" height="125" alt="image" src="https://github.com/user-attachments/assets/b13dff29-5c5a-4c1c-a9ac-fd52daae2076" />

4.
<img width="371" height="157" alt="image" src="https://github.com/user-attachments/assets/896ec932-f33b-45e3-af55-8a62aba08b5b" />


5.
<img width="637" height="193" alt="image" src="https://github.com/user-attachments/assets/39cc7882-a910-4e37-a2ff-1fbb7f35e516" />

6.
<img width="365" height="110" alt="image" src="https://github.com/user-attachments/assets/d41985b3-3f96-4ae5-9280-90da074b6f81" />

7.
<img width="463" height="152" alt="image" src="https://github.com/user-attachments/assets/44fc2625-2921-4f82-bc48-3d275728cad5" />

8.
<img width="425" height="133" alt="image" src="https://github.com/user-attachments/assets/ff0fca9e-1ac4-47a0-b5da-044ad16b8eab" />

9.
<img width="633" height="144" alt="image" src="https://github.com/user-attachments/assets/f982f2ed-e1e2-4791-9152-35d89b136878" />

10.
<img width="512" height="106" alt="image" src="https://github.com/user-attachments/assets/423281bb-646f-4fad-8a10-d2020184c91a" />


---


## Reflexión Final

FitPlan demostró que los principios de Diseño de Software tienen aplicación directa en sistemas reales. La arquitectura en capas facilitó el mantenimiento, MongoDB Atlas permitió persistencia escalable en la nube, y los patrones de diseño garantizaron código limpio y extensible. El proyecto cumple con los objetivos académicos y sienta las bases para una aplicación empresarial completa.
