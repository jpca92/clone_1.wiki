# Introducción

En esta sección se describe de forma general el proyecto que usted trabajará con su equipo, así como los conceptos básicos a tener en cuenta para cada una de las entregas.

# Modelo de negocio

> Nota: Se recomienda hacer una lectura general de todo el enunciado, identificando los actores del problema, los principales requisitos deseados del sistema. Posteriormente, es recomendable hacer una lectura más detallada, para identificar elementos en detalles específicos del problema planteado.

En los últimos años se han presentado diversos cambios en las dinámicas sociales debido a múltiples factores globales y locales, siendo la pandemia el precursor de un crecimiento totalmente inesperado, y que ha acelerado los cambios que estaban estimados para los próximos 5 años, en tan solo uno.

Sectores cómo el comercio electrónico y logística se han vuelto en las principales herramientas para que millones de personas adquieran bienes y servicios durante el último año; tan solo Colombia presentó un incremento de usuarios de hasta 113% en el 2023 en plataformas como Mercado Libre, y hubo más de 66 mil millones de dólares en transacciones en toda Latinoamérica en el mismo año.

Se prevé que el crecimiento y adopción del comercio electrónico continúe, principalmente, debido a que el grado de confianza en el modelo se ha incrementado, lo que abre la posibilidad a que nuevas empresas, usuarios, productos y servicios se sumen a este ecosistema en los próximos años.

Teniendo esto presente, un grupo de emprendedores quiere aprovechar esta oportunidad para tratar de ganar un espacio en el sector de logística y envío de productos, ofreciendo un servicio que consideran diferenciado y que puede consolidarse como una fuerte alternativa frente a sus competidores. Planean crear un servicio de intermediario (broker) para el envío de paquetes con un modelo de economía colaborativa.

Este servicio tiene en cuenta un solo usuario que puede realizar dos tipos de actividades (arrendador y arrendatario): como arrendador el usuario desea aprovechar el espacio disponible en las maletas de viajero de otro usuario para hacer envío de paquetes, y como arrendatario o pasajero, desea ofrecer un espacio en su maleta a cambio de una ganancia económica. Ambos usuarios se benefician económicamente del servicio y la compañía gana una comisión por servir de intermediario. Un usuario puede crear publicaciones en la plataforma indicando el trayecto en el que puede llevar un envío. Los otros usuarios pueden revisar las publicaciones y ofertar por un espacio en la maleta describiendo que desean enviar y el espacio necesario.

> Nota: En una primera versión de la aplicación, toda la comunicación y organización entre las partes se realizará de manera externa a la aplicación entre los usuarios.

Este grupo de emprendedores desea convertir la plataforma en un fuerte competidor de delivery de paquetes, tanto nacional como internacional, estimando un total de 1 millón de envíos, 15 millones de usuarios registrados y transacciones por más de 10 millones de dólares al finalizar su quinto año de operación.

Para lograrlo, se ha conseguido una inversión semilla para contratar a un equipo de desarrollo de alto nivel, quienes construirán una versión inicial de la aplicación en los próximos dos meses. Esta primera versión permitirá demostrar la viabilidad del negocio y avanzar en las próximas rondas de inversión.

La misión de su equipo es construir una aplicación siguiendo los requerimientos y diseño inicial del sistema, y desplegarla haciendo uso de servicios de la nube, una arquitectura de microservicios y una serie de tecnologías ya seleccionadas por el equipo fundador. Al finalizar, el equipo habrá logrado construir una aplicación que siga un diseño que beneficie atributos de calidad como escalabilidad, extensibilidad, portabilidad, resiliencia y disponibilidad.

# Glosario

Para el desarrollo de este proyecto, tenga presente las siguientes definiciones.

- **Trayecto**: especifica el punto de inicio y el punto final de un viaje. Un trayecto tiene una fecha y un costo de envío de una maleta.
- **Publicación**: es un aviso digital que indica que un usuario tiene disponibilidad para llevar un encargo en un trayecto en unas fechas en específico.
- **Oferta**: es la solicitud que hace un usuario en la publicación de otro, para hacer envío de un encargo en un trayecto. La oferta contiene una descripción del producto, un tamaño (voluminoso|pequeño|mediano), si es delicado o no y un monto en dólares que se propone por su envío.
- **Utilidad ó Score**: es una ganancia aproximada sobre una oferta realizada. Esta se calcula de la forma: 
<code>utilidad = monto oferta - (porcentaje de ocupación de una maleta * valor de la maleta en el trayecto)</code>

> El porcentaje de ocupación de la maleta se define por la siguiente tabla
> | Tamaño paquete| Porcentaje ocupación en la maleta |
> | ----------- | ----------- |
> | VOLUMINOSO / LARGE  | 100%        |
> | MEDIANO / MEDIUM   | 50%         |	
> | PEQUEÑO / SMALL  | 25%         |	
