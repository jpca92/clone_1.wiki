En este documento se presentan los diferentes diagramas que indican como se deben desplegar los componentes definidos en la arquitectura.

# Modelo de despliegue (Local)

De manera local el sistema será desplegado por medio de contenedores haciendo uso de docker, cada componente se ejecutará en un contenedor independiente, al igual que sus bases de datos.

La comunicación entre los contenedores de aplicación será por medio del protocolo http haciendo uso del API REST definido en la vista de componentes.

![Modelo de despliegue](https://github.com/user-attachments/assets/ca8ddde8-8609-464f-b144-c226dcf10b16)

# Modelo de red (Local)

Los componentes estarán aislados por medio de redes, con estas se busca que cada componente sea el único que pueda acceder a su base de datos. Y una red compartida que permite que los contenedores se comuniquen entre si.

![Modelo de red](https://github.com/user-attachments/assets/daef7149-38a3-41f3-9de6-c9376ac1bae2)

En el modelo se presentan los nombres que deben tener las redes.
