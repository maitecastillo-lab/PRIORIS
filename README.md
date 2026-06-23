# PRIORIS
Aplicación de gestión de tareas y hábitos organizada por categorias, con prioridades, colores y recordatorios configurables a la hora deseada.

- Prioris permite organizar tareas dentro de categorías personalizadas (cada una con su propio color).
- Permite asignarles prioridad, fecha/hora, y configurar avisos previos.
- Incluye una pantalla de estadísticas para ver el progreso por categoría.

## Tecnologias
- **Backend:** Node.js + Express
- **Base de datos:** PostgreSQL.
- **Frontend:** React Native + Expo (multiplataforma iOS/Android)
- **Autenticación:** JWT implementado manualmente + bcrypt para hashing de contraseñas
- **Editor:** VS Code.

## BASE DE DATOS:
### Diagrama Entidad-Relacion
- siendo este mi diseño de bbdd:
usuarios ---1:N--- categorias ---1:N--- tareas
    \_______________1:N________________/

## Pantallas:
1- Login / Registro.
2- Home - categorias de las tareas.
3- las tareas por categorias.
4- Crear, editar, eliminar Tarea.
5- Estadisticas.
6- Perfil / Ajustes.