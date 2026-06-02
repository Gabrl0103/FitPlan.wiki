# Base de Datos — FitPlan 

---

## Motor

SQLite

---

## Modelo Relacional

```
usuarios (id PK, nombre, correo UNIQUE, contrasena, rol, activo, fecha_registro)
perfiles_fisicos (id PK, usuario_id FK UNIQUE, peso, altura, edad, genero, objetivo)
ejercicios (id PK, nombre, series, repeticiones, descanso_segundos, grupo_muscular, objetivo)
rutinas (id PK, usuario_id FK, nombre, objetivo, fecha_creacion, completada)
rutina_ejercicios (rutina_id FK, ejercicio_id FK) [PK compuesta]
registros_progreso (id PK, usuario_id FK, fecha, peso, notas)
```

---

-- Admin por defecto (contraseña: admin123)
INSERT OR IGNORE INTO usuarios (nombre, correo, contrasena, rol)
VALUES ('Administrador', 'admin@fitplan.com',
        'ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f', 'admin');
```
