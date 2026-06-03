TEST 1 — Login Admin
POST http://localhost:8081/api/auth/login
json{
    "correo": "admin@fitplan.com",
    "contrasena": "admin123"
}
Copia el id que retorna

TEST 2 — Registro Usuario
POST http://localhost:8081/api/auth/registro
json{
    "nombre": "Gabriel",
    "correo": "gabriel@fitplan.com",
    "contrasena": "password123"
}
Copia el id que retorna — lo usarás en todos los siguientes

TEST 3 — Login Usuario Regular
POST http://localhost:8081/api/auth/login
json{
    "correo": "gabriel@fitplan.com",
    "contrasena": "password123"
}

TEST 4 — Guardar Perfil Físico
Reemplaza {id} con el id del TEST 2
POST http://localhost:8081/api/usuarios/{id}/perfil
json{
    "peso": 72.5,
    "altura": 175.0,
    "edad": 20,
    "genero": "Masculino",
    "objetivo": "MASA_MUSCULAR"
}
Debe retornar IMC y clasificación

TEST 5 — Generar Rutina
POST http://localhost:8081/api/rutinas/generar
json{
    "usuarioId": "ID_DEL_TEST_2",
    "objetivo": "MASA_MUSCULAR"
}
Copia el id de la rutina que retorna

TEST 6 — Marcar Rutina Completada
Reemplaza {id} con el id de la rutina del TEST 5
PUT http://localhost:8081/api/rutinas/{id}/completar
Sin body.

TEST 7 — Recomendación Nutricional
Reemplaza {id} con el id del usuario del TEST 2
GET http://localhost:8081/api/nutricion/{id}
Sin body.

TEST 8 — Registrar Progreso
POST http://localhost:8081/api/progreso
json{
    "usuarioId": "ID_DEL_TEST_2",
    "peso": 72.5,
    "notas": "Primera medicion"
}

TEST 9 — Panel Admin — Listar Usuarios
GET http://localhost:8081/api/admin/usuarios
Sin body.

TEST 10 — Desactivar Usuario
Reemplaza {id} con el id del usuario del TEST 2
PUT http://localhost:8081/api/admin/usuarios/{id}/desactivar
Sin body.
