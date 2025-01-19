# Objetivos

- Evaluar el conocimiento de los estudiantes para implementar y desplegar una aplicación multicontenedor siguiendo buenas prácticas de desarrollo y calidad de código.
- Los estudiantes podrán experimentar con las tecnologías de contenerización para el despliegue de una aplicación multicontenedor sin necesidad de hacer uso de un proveedor de nube.

# Alcance

Para la primera parte del proyecto, el equipo de ingeniería debe implementar y probar los componentes base sobre los que se construirán los requerimientos funcionales de las siguientes entregas.

## Usted debe:

- Implementar cuatro aplicaciones iniciales de nuestro sistema (usuarios: users, publicaciones: posts, ofertas: offers, rutas o trayectos: routes) los cuales están definidas en las vistas de arquitectura. Revise la [vista funcional](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Vista-Funcional) para tener un contexto general de como se integran esta cuatro aplicaciones.
    - Cada applicación es un componente independiente y puede estar implementada en el framework web que desee (flask, fastapi, etc).
- Cada aplicación debe cumplir con una definición de API. Revise la siguiente documentación donde se encuentran los detalles de como deben construirse los componentes y el API que debe tener cada uno.
    - [Gestión de usuarios](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Gesti%C3%B3n-de-Usuarios)
    - [Gestión de trayectos](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Gesti%C3%B3n-de-Trayectos)
    - [Gestión de publicaciones](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Gesti%C3%B3n-de-Publicaciones)
    - [Gestión de ofertas](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Gesti%C3%B3n-de-Ofertas)
- Los datos que maneja cada una de las aplicaciones se encuentran descritos en la [vista de información](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Vista-de-informaci%C3%B3n).
- Cada aplicación debe ser desplegada en contenedores haciendo uso de docker y docker compose. Las aplicaciones deben estar aisladas por medio de redes independientes. Revise la [vista de despliegue](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Vista-de-despliegue) para comprender como deben estar desplegados los componentes en esta entrega. En esta vista encontrará que las redes tiene un nombre definido. **Este es el nombre esperado de las redes y solo si tienen ese nombre serán calificadas**.
- Cada aplicación debe ser entregada con una cobertura de pruebas unitarias de mínimo el 70%, el cual debe ser validado por un pipeline de ejecución de pruebas haciendo uso de github actions.
- Para esta entrega las aplicaciones se ejecutarán de manera local y en pipelines de pruebas, **NO** en un proveedor de nube.

Al finalizar, su equipo habrá entregado una aplicación multicontenedor que ofrece un API REST para gestionar usuarios, publicaciones, ofertas y trayectos.

En el alcance de esta entrega la única comunicación permitida es entre los servicios de trayectos, publicaciones y ofertas hacia usuarios, tal como se indica en el modelo de despliegue local de la vista de despliegue. La comunicación entre otros componentes se considerará fuerte acoplamiento y se penitenciará con la no calificación de los componentes involucrados.

# Entregable 1: código

El entregable 1 consta de los siguientes elementos:

* Repositorio de código:
    - Este proyecto se trabajará única y exclusivamente en los repositorios brindados por la dirección del curso. Si no ha sido agregado al repositorio, favor comuníquese con el tutor por medio de slack.
    - Utilice un solo repositorio de GitHub para almacenar el código fuente de todos los servicios. Cada componente debe estar en una carpeta aparte y no debe haber acoplamiento entre ellas.
    - Todo el código debe ser entregado sobre la rama principal master/main. **NO** se revisará código en otras ramas.
    - Cada aplicación/componente está formado por el código fuente, sus pruebas unitarias, un archivo `README.md` con la descripción del componente y el archivo `Dockerfile`. (Ejemplo de un archivo [README](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Ejemplo-README)).
    - Cada aplicación/componente puede ser construido en python, nodejs, java o el lenguaje que desee. Nuestra recomendación es trabajar con python dada su experiencia en otros cursos con el framework flask.
    - Para la entrega se debe realizar la creación de un release con el nombre `ProyectoPrimeraEntrega`, el cuál debe ser creado antes de la hora límite de entrega del proyecto. Si el release es creado posterior a la hora límite, se aplicarán las sanciones descritas en la sección de calificación del curso. **La calificación será única y exclusivamente sobre este release.**
* Despliegue:
    - Cada componente será una aplicación independiente (código en carpeta diferente con sus propias dependencias y configuración) que se ejecutará cada una en un contenedor separado y tendrá una relación con una base de datos (una base de datos por cada aplicación). La base de datos debe ejecutarse en otro contenedor, **NO** debe hacerse uso de servicios externos en la nube.
    - En la raíz del proyecto se debe encontrar el archivo `docker-compose.yml` que despliega todos nuestras aplicaciones con sus bases de datos.
* Pruebas:
    - El código debe contar con pruebas unitarias que cubran al menos 70% del código de cada aplicación. La ejecución de las pruebas se validará únicamente sobre su ejecución en el pipeline. Si las pruebas no son ejecutadas y la cobertura no es verificada por el pipeline, se tomará como sino se hubiera realizado. **NO** se admiten ejecuciones locales.
    - En la raíz del proyecto se debe encontrar la configuración del pipeline de github, el cuál ejecuta las pruebas y valida un mínimo de cubrimiento del 70% **por componente/aplicación** (En el código fuente del repositorio de su equipo encontrará un ejemplo de un proyecto en python y como está configurado un pipeline de github).
    - El repositorio que se le entrega contiene la configuración de unos pipelines que ejecutan pruebas de integración sobre su aplicación. Está completamente prohibida la modificación de estos pipelines, si alguno de los archivos es modificado su nota será de cero.
* Documentación:
    - Debe haber un archivo `README.md` en la raíz del repositorio que indique la estructura de las carpetas y cómo hacer el despliegue. (Ejemplo de un archivo [README](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Ejemplo-README)).
    - En la raíz del proyecto **DEBE** crear un archivo yaml con el nombre `config.yaml` con la siguiente estructura. (Este archivo es necesario para las pruebas por parte del equipo calificador y su entrega es obligatoria).
```
team:
   name: <nombre del equipo>
   members:
      - user: <usuario uniandes>
        percentage: <0 a 100>
      - user: <usuario uniandes>
        percentage: <0 a 100>
      - user: <usuario uniandes>
        percentage: <0 a 100>
      - user: <usuario uniandes>
        percentage: <0 a 100>
board: <link al dashboard de tareas del equipo>
user-management:
  folder: <nombre de la carpeta>
  port: <puerto en el que corre el servicio de usuarios>
  authors:
    - <usuario uniandes>
post-management:
  folder: <nombre de la carpeta>
  port: <puerto en el que corre el servicio de publicaciones>
  authors:
    - <usuario uniandes>
offer-management:
  folder: <nombre de la carpeta>
  port: <puerto en el que corre el servicio de ofertas>
  authors:
    - <usuario uniandes>
route-management:
  folder: <nombre de la carpeta>
  port: <puerto en el que corre el servicio de trayectos>
  authors:
    - <usuario uniandes>
```

- Esta entrega es sobre un ambiente local, **NO** debe hacer uso de proveedores de nube.

## Formato del entregable

Link del release Entrega 1 del repositorio.

## Criterios de aceptación y evaluación

- Completitud de entregables: todos los archivos se encuentran en el release de la entrega. La evaluación se realizará sobre el release.
- Completitud y exactitud respecto al diseño: Se verificará que la solución entregada contenga la implementación de las decisiones de diseño planteadas en el enunciado. Componentes, redes, API. Se evaluará la cohesión y que un microservicio no gestione información que es gestionada por otros microservicio.
- Solución del problema: Se verificará la correspondencia entre la solución entregada y el problema planteado en el enunciado. El código fuente entregado debe exponer los endpoints y ejecutar lógica de negocio que da soporte al API diseñado.
Se probará que cada componente funcione de manera independiente y todos en su totalidad.
- Calidad de código: Se evaluará que el código tenga pruebas unitarias con un porcentaje de cubrimiento de mínimo el 70% en cada microservicio.
- Automatización: El repositorio cuenta con un pipeline que valida el porcentaje de pruebas siempre que se mezcla el código con la rama "main". El resultado de la última ejecución es exitoso.

# Entregable 2: showcase

Se debe entregar un video donde se presente al equipo que trabajó en la entrega, una descripción del repositorio y un demo de cómo funciona la aplicación haciendo uso de un cliente como Postman. La duración del video debe estar entre cinco y diez minutos. Si la duración es superada, se penitenciará en la nota de este entregable.

## Formato de entrega

Un solo archivo mp4 con el nombre `<nombre_equipo>_sustentacion_primera_entrega.mp4` donde describa los puntos antes mencionados. En caso de encontrarse más archivos, se tomará únicamente el que cumpla con el nombre como la entrega.

## Criterios de aceptación y evaluación

* Completitud: el video presenta un demo donde se demuestra el funcionamiento de la aplicación.
* Cumplimiento con restricciones: el video cumple con la duración esperada y la calidad permite observar el demo.

> IMPORTANTE Posterior al envío de los trabajos por parte de los estudiantes, cada tutor podrá seleccionar al azar a uno o dos grupos para realizar una sustentación síncrona en la que deberán exponer su solución y cada uno de los entregables descritos; la nota será calculada con base en esa presentación. Esa sustentación sucederá en los siguientes tres días hábiles a la fecha de entrega.

# Calificación

**La calificación del funcionamiento de la aplicación se hará tomando el porcentaje de éxito de las pruebas de integración por medio de los pipelines. Tenga presente que el tutor puede, si lo considera necesario, ejecutar las pruebas en otros ambientes y tomar el resultado de esa ejecución como su nota. Será debidamente notificado en el caso que suceda.**

La calificación se realizará tomando como base esta [rúbrica](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/R%C3%BAbrica-de-calificaci%C3%B3n-primera-entrega).

# Prerrequisitos y restricciones

La entrega debe cumplir con las restricciones indicadas en el [documento de restricciones](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202414/wiki/Restricciones) y se debe hacer uso de las tecnologías definidas en el [documento de tecnologías](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/proyecto-202511/wiki/Tecnolog%C3%ADas).

# Estrategia recomendada

En esta sección se indica cuál es la estrategia recomendada que usted con su equipo deberían de seguir para cumplir con el entregable. Esta solo es una recomendación, es decisión de su equipo las tareas a desarrollar semana a semana.

## División de trabajo

Recomendamos que cada miembro del equipo trabaje en un componente/aplicación de manera independiente, por ejemplo un solo miembro que trabaje en trayectos, lo que incluye no solo el código, sino la configuración de la base de datos, los contenedores, sus pruebas y su documentación.

La aplicación de usuarios es el componente más crítico por ser una dependencia de los demás, le recomendamos trabajar cada aplicación sin tener en cuenta la verificación del token y al final hacer la integración.

## ¿Qué debería hacer la semana 1?

- Revisar el enunciado y las restricciones
- Formar el equipo
- Planear de las actividades y división de responsabilidades. Haga uso del tablero Kanban de su repositorio para planear y gestionar su trabajo.
- Definir las tecnologías y la estructura de los microservicios.
- Iniciar la construcción de las aplicaciones, incluyendo las pruebas. Le recomendamos seguir la misma estrategia de la entrega 1 para esta semana, y pasar a K8s en la segunda.

## ¿Qué debería hacer la semana 2?

- Completar la construcción de las aplicaciones, incluyendo las pruebas.
- Completar la configuración del pipeline de integración continua (pruebas unitarias).
- Completar los archivos de Dockerfile y probar que se ejecutan correctamente (localmente y en el pipeline)

## ¿Qué debería hacer la semana 3?

- Configurar el depliegue por medio de docker compose.
- Completar la documentación, archivos de configuración y demás entregables.

# Recursos adicionales:

En el repositorio que se le ha brindado a su equipo podrá encontrar una serie de recursos que le pueden servir.

1. Código de ejemplo de configuración de pipeline de github (.github/workflows/ci_pipeline.yml)
2. Resultado de la ejecución de las pruebas donde se valida el 70% de la cobertura de código (Pestaña Actions)
3. Ejemplo de pruebas en python que cumple con el cubrimiento superior a 70% (calculator/tests)
4. Archivo de postman que puede descargar para probar sus aplicaciones de manera local (revisar el readme)
5. Ejemplos de python para usar pytest y mocks de requests (https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/ejemplos_python)
