# Cosas por hacer

Aquí iré poniendo las cosas que tengo por hacer y las iré marcando a medida que las complete, para ir llevando un registro de todo lo que hago

## BASE DE DATOS


- [ ] Terminar de hacer ajustes en cuanto a los diversos constraints
- [ ] Insertar todos los datos en las diversas tablas
- [ ] Hacer comprobaciones de que todos los tipos de cada campo se ajustan a lo necesario
- [x] Si el campo JSON da demasiados problemas valorar la posibilidad de convertir dicho campo en una lista de mejoras, lo que crearía otra relación N:M entre trabajador y mejora ( Al final se optó por la M:N)

**CÓDIGO**

- [ ] EndPoint en lenguaje que permita sacar a los trabajadores de cada lenguaje, algo así:

| Endpoint                                  | Resultado                                                               | Método   |
|------------------------------------------ |-------------------------------------------------------------------------|:--------:|
|`/lenguaje/{id}/trabajadores`              | Muestra todos los trabajadores de un lenguaje concreto                  | GET      |

- [ ] EndPoint en lenguaje que permita sacar a los trabajadores de cada lenguaje, algo así:

| Endpoint                                  | Resultado                                                               | Método   |
|------------------------------------------ |-------------------------------------------------------------------------|:--------:|
|`/trabajador/{id}/mejoras`                 | Muestra todas las mejoras de un trabajador concreto                     | GET      |
 

- [x] Crud de Trabajador, estos son los que podrán conseguir las mejoras para los diversos lenguajes

| Endpoint                                  | Resultado                                                               | Método   |
|------------------------------------------ |-------------------------------------------------------------------------|:--------:|
|`/trabajadores`                            | Muestra todos los trabajadores                                          | GET      |
|`/trabajador/{id}`                         | Muestra un trabajador concreto                                          | GET      |
|`/trabajador/{id}`                         | Añade un nuevo trabajador                                               | POST     |
|`/trabajador/{id}`                         | Actualiza los datos de un usuario(p.e. las mejoras adquiridas)          | PUT      |

**NOTA: Las propiedades de los trabajadores serán generadas aleatoriamente al comprar uno**

- [ ] Crud Lenguaje_Partida, aquí se guardan los datos sobre los lenguajes que posee el jugador en su partida

| Endpoint                                  | Resultado                                                               | Método   |
|------------------------------------------ |-------------------------------------------------------------------------|:--------:|
|`/partida/lenguaje/{id}`                 | Crea un nuevo registro de lenguaje en una partida                       | POST     |
|`/partida/lenguaje/{id}`                 | Actualiza la información de un lenguaje en una partida (Guardar Partida)| PUT      |

**En principio ninguna de las tablas intermedias tendrá gets, ya que esa información se sacará directamente desde Partida mediante el uso de DTOs**


- [ ] Crud Empresa_Partida, aquí se guardan los datos sobre las empresas que posee el jugador en su partida

| Endpoint                                  | Resultado                                                               | Método   |
|------------------------------------------ |-------------------------------------------------------------------------|:--------:|
|`/partida/empresa/{id}`                  | Crea un nuevo registro de empresa en una partida                          | POST     |
|`/partida/empresa/{id}`                  | Actualiza la información de una empresa en una partida (Guardar partida)  | PUT      |


- [ ] Crud Trabajador_Lenguaje, aquí se guardan los datos sobre los trabajadores que afectan a cada lenguaje

| Endpoint                                  | Resultado                                                                | Método   |
|------------------------------------------ |--------------------------------------------------------------------------|:--------:|
|`/lenguaje/trabajador/{id}`                | Crea un nuevo registro de trabajador en un lenguaje                      | POST     |
|`/lenguaje/trabajador/{id}`                | Actualiza la información de un trabajador en un lenguaje(Guardar partida)| PUT      |

**Al igual que en los 2 casos anteriores, no son necesarios GETs aquí ya que esta info se recuperará mediante DTO en la tabla de Lenguaje**

- [ ] Crud Trabajador_Mejora, aquí se guardan los datos sobre los trabajadores que tienen cada mejora

| Endpoint                                  | Resultado                                                                | Método   |
|------------------------------------------ |--------------------------------------------------------------------------|:--------:|
|`/trabajador/mejora/{id}`                  | Crea un nuevo registro de trabajador con una mejora determinada          | POST     |
|`/trabajador/mejora/{id}`                  | Actualiza la información de un trabajador con una mejora determinada     | PUT      |


**Al igual que en los 3 casos anteriores, no son necesarios GETs aquí ya que esta info se recuperará mediante DTO en la tabla de Trabajador**
**Un trabajador solo podrá tener 3 mejoras a la vez**

- [ ] Crud Partida, aquí se guardan todos los datos generales de la partida, ademas sirve de punto de unión para toda la base de datos y aquí es donde se
usaran DTOs para recuperar todos los datos de la partida(Trabajadores obtenidos, lenguajes y empresas)


- [ ] Crud Lenguaje_Partida, aquí se guardan los datos sobre los lenguajes que posee el jugador en su partida

| Endpoint                                  | Resultado                                                                             | Método   |
|------------------------------------------ |---------------------------------------------------------------------------------------|:--------:|
|`/partida/{id}`                            | Aquí se recuperarán los datos de una partida, es aquí donde se usara el DTO completo  | GET      |
|`/partida/{id}`                            | Crea  los datos de una partida nueva                                                  | POST     |
|`/partida/{id}`                            | Actualiza la información de una partida(Guardar partida)                              | PUT      |

**En principio partida no tendrá un get de la lista completa ya que un posible leaderboard se haría desde la tabla usuario, aunque es algo aun a decidir**

- [ ] Resto de DTOs, servicios y recursos necesarios