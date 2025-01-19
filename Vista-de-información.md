![Modelo con conceptos](https://github.com/user-attachments/assets/7e13e29a-bc8f-4495-942e-19d8f0cdba02)

## Entidad usuario

| Campo | Tipo de dato | Descripción |
| :---   | :----   | :----   |
| id | cadena de caracteres |identificador del usuario en formato uuid.|
| username | cadena de caracteres sin espacios y caracteres especiales| nombre de usuario  |
| email | cadena de caracteres en formato de correo electrónico|dirección de correo electrónico del usuario |
| phoneNumber | cadena de caracteres (opcional)|número de teléfono para contacto |
| dni | cadena de caracteres (opcional)|documento de identidad del usuario |
| fullName | cadena de caracteres (opcional)|nombre completo del usuario |
| password | cadena de caracteres| password cifrado del usuario |
| salt | cadena de caracteres|sal para el cifrado del password [leer](https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/) |
| token | cadena de caracteres|Token actual del usuario |
| status | cadena de caracteres| Estado del usuario, solo una de estas opciones es válida: **POR_VERIFICAR**, **NO_VERIFICADO**, **VERIFICADO**|
| expireAt | datetime|fecha y hora de vencimiento de la última sesión (token generado).|
| createdAt| datetime|fecha y hora de creación del usuario |
| updatedAt | datetime|fecha y hora de actualización del usuario |

## Entidad Trayecto

| Campo | Tipo de dato | Descripción |
| :---   | :----   | :----   |
| id | cadena de caracteres |identificador del trayecto en formato uuid.|
| flightId | cadena de caracteres |identificador del vuelo por ejemplo (AA001), este campo debe ser único.|
| sourceAirportCode | cadena de caracteres |código del aeropuerto de origen [(ver)](https://es.wikipedia.org/wiki/Anexo:Aeropuertos_seg%C3%BAn_el_c%C3%B3digo_IATA) |
| sourceCountry | cadena de caracteres| país de origen |
| destinyAirportCode | cadena de caracteres| código del aeropuerto de destino [(ver)](https://es.wikipedia.org/wiki/Anexo:Aeropuertos_seg%C3%BAn_el_c%C3%B3digo_IATA) |
| destinyCountry | cadena de caracteres| país de destino |
| bagCost | número entero|costo del envío de una maleta en el trayecto |
| plannedStartDate | datetime | fecha y hora planeada de inicio del trayecto |
| plannedEndDate | datetime | fecha y hora planeada de finalización del trayecto |
| createdAt | datetime | fecha y hora de creación del trayecto |
| updatedAt | datetime | fecha y hora de actualización del trayecto |

## Entidad Publicación

| Campo | Tipo de dato | Descripción |
| :---   | :----   |:----   |
| id | cadena de caracteres |identificador de la publicación en formato uuid.|
| routeId | cadena de caracteres |identificador del trayecto |
| userId | cadena de caracteres |identificador del usuario dueño de la publicación |
| expireAt | datetime | fecha y hora máxima en que se reciben ofertas |
| createdAt | datetime | fecha y hora de creación de la publicación |

## Entidad Oferta

| Campo | Tipo de dato | Descripción |
| :---   | :----   |:----   |
| id | cadena de caracteres |identificador de la oferta en formato uuid.|
| postId | cadena de caracteres | identificador de la publicación asociada a la oferta |
| userId | cadena de caracteres | identificador del usuario que realizó la oferta |
| description | cadena de caracteres| descripción de no más de 140 caracteres sobre el paquete a llevar. |
| size | cadena de caracteres| un valor que describe subjetivamente del tamaño del paquete, puede ser **LARGE**, **MEDIUM**, **SMALL** |
| fragile | booleano | si es un paquete delicado o no |
| offer | número | valor en dólares de la oferta por llevar el paquete |
| createdAt | datetime | fecha y hora de creación de la publicación |

## Entidad Tarjeta de Crédito

> Esta entidad está fuera del alcance de las primeras entregas

| Campo | Tipo de dato | Descripción |
| :---   | :----   |:----   |
| id | cadena de caracteres |identificador de la tarjeta de crédito en formato uuid.|
| token | cadena de caracteres | token generado por la plataforma de pagos con una lóngitud de 256 caracteres. |
| userId | cadena de caracteres | identificador del usuario dueño de la tarjeta de crédito. |
| lastFourDigits | cadena de caracteres | últimos 4 dígitos de la tarjeta de crédito. |
| ruv | cadena de caracteres | registro único de verificación. |
| issuer | cadena de caracteres | Empresa que emite la tarjeta de crédito, y que puede ser: **VISA**, **MASTERCARD**, **AMERICAN EXPRESS**, **DISCOVER**, **DINERS CLUB**, **UNKNOWN**. |
| status | cadena de caracteres| Estado de la tarjeta, solo una de estas opciones es válida: **POR_VERIFICAR**, **RECHAZADA**, **APROBADA**|
| createdAt | datetime | fecha y hora de creación de la tarjeta de crédito. |
| updatedAt | datetime | fecha y hora de actualización de la tarjeta de crédito. |
