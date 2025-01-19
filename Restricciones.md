## Restricciones de tecnología

Las siguientes restricciones se tienen que cumplir en la implementación. **El incumplimiento de estas restricciones implica la no calificación de las entregas.**

> Este documento puede estar siendo actualizado durante el desarrollo del curso, cualquier cambio será comunicado previamente a todos los estudiantes por los canales definidos.

### Restricciones de la primera entrega

- Usar PostgreSQL como base de datos. Otras bases de datos no deben ser utilizadas a menos que de manera explicita en el enunciado se indique.
- Aceptar y utilizar las siguientes variables de entorno para la configuración de los contenedores:
  - **DB_USER**: Usuario de la base de datos de Postgres
  - **DB_PASSWORD**: Contraseña de la base de datos de Postgres
  - **DB_HOST**: Host de la base de datos de Postgres
  - **DB_PORT**: Puerto de la base de datos de Postgres
  - **DB_NAME**: Nombre de la base de datos de Postgres
  - **USERS_PATH**: Host donde se esta ejecutando el microservicio de usuarios en formato `<PROTOCOL>://<HOST>:<PORT>`, Ej: http://localhost:3000, http://users (PORT es opcional)
- El token de autenticación de usuario debe ser una cadena de caracteres random generada en el código, **NO** debe utilizar JWT. Puede usar por ejemplo un uuid.
- Las fechas deben manejarse en formato ISO yyyy-mm-ddTHH:MM:SS. La zona horaria sera UTC 0.
- Todos los microservicios con bases de datos deben exponer un endpoint **POST** /reset que limpie la base de datos.
- Todos los microservicios con bases de datos deben exponer un endpoint **GET** /ping que permite validar que la aplicación está arriba.
- El lenguaje de programación es de libre elección del equipo, pero en cualquier lenguaje se debe cumplir con el 70% de cobertura del código. Antes de iniciar el desarrollo debe validar con el equipo de tutores el lenguaje y la librería para verificar la cobertura del código.

### Restricciones de la segunda entrega

* Todos los microservicios construidos en la entrega 1 se deben utilizar.
* Ninguno de los microservicios construidos en la entrega 1 se debe modificar en su naturaleza: No se puede modificar la entidad y campos con los que trabajan, y tampoco su arquitectura (no se pueden agregar nuevas llamadas (acoplamientos) a otros microservicios). Sin embargo, si considera que necesita modificar el código de la primera entrega, comuníquelo y valide los cambios con el equipo de tutores.
* La entrega debe ejecutarse en el proveedor de nube seleccionado y será calificada solo sobre este ambiente, la ejecución exitosa en otros ambientes no es válido para su calificación.

### Restricciones de la tercera entrega

* Para la solución de los retos de esta entrega se debe hacer uso de los patrones y tecnologías vistas en el curso. Los patrones deben seguir las buenas prácticas de desacoplamiento y cohesión, lo que implica que está completamente prohibido el uso de Multiprocessing o Multithreads para la solución a los requerimientos de la entrega. El hacer uso de hilos o procesos para hacer polling o ejecutar tareas asíncronas sobre los componentes web de tarjetas o de usuarios conllevará a una nota de cero (0) en el requerimiento donde se evidencia esta práctica.
