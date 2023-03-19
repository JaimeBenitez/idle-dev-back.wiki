# Registro de cambios del proyecto

Aquí detallaremos los cambios y el trabajo realizado en cada día de desarrollo

## 15/03

### Base de datos

* Eliminado el campo JSON de la tabla de trabajadores y sustituido por una relación muchos a muchos con Mejora
* Creada tabla Trabajador_mejora

### Código

* Creado el modelo Trabajador_mejora
* Creado el repositorio Trabajador_mejora
* Modificados los modelos de Trabajador y mejora para que acepten ahora la relación M:N

## 18/03

### Base de datos

* Añadidos nuevos datos

### Código

* Crud de trabajador completo
* Dtos de trabajador, crear trabajador y modificar trabajador
* Error 404 de trabajador