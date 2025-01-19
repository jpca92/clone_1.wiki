El servicio de gestión de ofertas permite crear, buscar, eliminar y consultar ofertas.

## 1. Creación de ofertas

Crea una oferta asociada al usuario al que pertenece el token.

<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/offers</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> N/A </td>
</tr>
<tr>
<td> Encabezados </td>
<td>

```Authorization: Bearer token```
</td>
</tr>
<tr>
<td> Cuerpo </td>
<td>

```json
{
  "postId": id de la publicación,
  "description": descripción del paquete a llevar,
  "size": LARGE|MEDIUM|SMALL
  "fragile" : booleano que indica si es un paquete delicado o no,
  "offer": valor en dólares de la oferta para llevar el paquete
}
```
</td>
</tr>
</table>

### Respuestas

<table>
<tr>
<th> Código </th>
<th> Descripción </th>
<th> Cuerpo </th>
</tr>
<tbody>
<tr>
<td> 401 </td>
<td>El token no es válido o está vencido.</td>
<td> N/A </td>
</tr>
<tr>
<td> 403 </td>
<td>No hay token en la solicitud</td>
<td> N/A </td>
</tr>
<tr>
<td> 400 </td>
<td>En el caso que alguno de los campos no esté presente en la solicitud, o no tengan el formato esperado.</td>
<td> N/A </td>
</tr>
<tr>
<td> 412 </td>
<td>En el caso que los valores no estén entre lo esperado, por ejemplo el tamaño del paquete no sea válido, o la oferta sea negativa.</td>
<td> N/A </td>
</tr>
<tr>
<td> 201 </td>
<td>En el caso que la oferta se haya creado con éxito.</td>
<td>

```json
{
  "id": id de la oferta,
  "userId": id del usuario que creo la oferta,
  "createdAt": fecha y hora de creación del trayecto en formato ISO
}
```
</td>
</tr>
</tbody>
</table>

## 2. Ver y filtrar ofertas

Retorna el listado de ofertas que coinciden con los parámetros brindados. Solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/offers?post={postId}&owner={id|me}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td>
Todos los parámetros son opcionales, y su funcionamiento es de tipo AND.
<ol>
<li>post: id de la publicación que se desea usar para el envío.</li>
<li>owner: dueño de la oferta. Se reciben ids o el valor `me` que identifica al usuario del token.</li>
</ol>
En el caso de que ninguno esté presente se devolverá la lista de datos sin filtrar. Es decir, todas las ofertas.
</td>
</tr>
<tr>
<td> Encabezados </td>
<td>

```Authorization: Bearer token```
</td>
</tr>
<tr>
<td> Cuerpo </td>
<td> N/A </td>
</tr>
</table>

### Respuestas

<table>
<tr>
<th> Código </th>
<th> Descripción </th>
<th> Cuerpo </th>
</tr>
<tbody>
<tr>
<td> 401 </td>
<td>El token no es válido o está vencido.</td>
<td> N/A </td>
</tr>
<tr>
<td> 403 </td>
<td>No hay token en la solicitud</td>
<td> N/A </td>
</tr>
<tr>
<td> 400 </td>
<td>En el caso que alguno de los campos de búsqueda no tenga el formato esperado.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>Listado de ofertas que corresponden a la búsqueda.</td>
<td>

```json
[
  {
    "id": id de la oferta
    "postId": id de la publicación,
    "description": descripción del paquete a llevar,
    "size": LARGE ó MEDIUM ó SMALL,
    "fragile" : booleano que indica si es un paquete delicado o no,
    "offer": valor en dólares de la oferta para llevar el paquete,
    "createdAt": fecha de creación de la publicación en formato ISO,
    "userId": id del usuario que creo la oferta
  }
]
```
</td>
</tr>
</tbody>
</table>


## 3. Consultar una oferta

Retorna una oferta, solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/offers/{id}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> id: identificador de la oferta </td>
</tr>
<tr>
<td> Encabezados </td>
<td>

```Authorization: Bearer token```
</td>
</tr>
<tr>
<td> Cuerpo </td>
<td> N/A </td>
</tr>
</table>

### Respuestas

<table>
<tr>
<th> Código </th>
<th> Descripción </th>
<th> Cuerpo </th>
</tr>
<tbody>
<tr>
<td> 401 </td>
<td>El token no es válido o está vencido.</td>
<td> N/A </td>
</tr>
<tr>
<td> 403 </td>
<td>No hay token en la solicitud</td>
<td> N/A </td>
</tr>
<tr>
<td> 400 </td>
<td>El id no es un valor string con formato uuid.</td>
<td> N/A </td>
</tr>
</tr>
<tr>
<td> 404 </td>
<td>La oferta con ese id no existe.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>Oferta que corresponde al identificador.</td>
<td>

```json
  {
    "id": id de la oferta
    "postId": id de la publicación,
    "description": descripción del paquete a llevar,
    "size": LARGE ó MEDIUM ó SMALL,
    "fragile" : booleano que indica si es un paquete delicado o no,
    "offer": valor en dólares de la oferta para llevar el paquete,
    "createdAt": fecha de creación de la publicación en formato ISO,
    "userId": id del usuario que creo la oferta,
  }
```
</td>
</tr>
</tbody>
</table>


## 4. Eliminar oferta

Elimina una oferta, solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> DELETE </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/offers/{id}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> id: identificador de la oferta. </td>
</tr>
<tr>
<td> Encabezados </td>
<td>

```Authorization: Bearer token```
</td>
</tr>
<tr>
<td> Cuerpo </td>
<td> N/A </td>
</tr>
</table>

### Respuestas

<table>
<tr>
<th> Código </th>
<th> Descripción </th>
<th> Cuerpo </th>
</tr>
<tbody>
<tr>
<td> 401 </td>
<td>El token no es válido o está vencido.</td>
<td> N/A </td>
</tr>
<tr>
<td> 403 </td>
<td>No hay token en la solicitud</td>
<td> N/A </td>
</tr>
<tr>
<td> 400 </td>
<td>El id no es un valor string con formato uuid.</td>
<td> N/A </td>
</tr>
</tr>
<tr>
<td> 404 </td>
<td>La oferta con ese id no existe.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>La oferta fue eliminada.</td>
<td>

```json
  {
    "msg": "la oferta fue eliminada"
  }
```
</td>
</tr>
</tbody>
</table>

## 5. Consulta de salud del servicio

Usado para verificar el estado del servicio.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/offers/ping</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> N/A </td>
</tr>
<tr>
<td> Encabezados </td>
<td>N/A</td>
</tr>
<tr>
<td> Cuerpo </td>
<td> N/A </td>
</tr>
</table>

### Respuestas

<table>
<tr>
<th> Código </th>
<th> Descripción </th>
<th> Cuerpo </th>
</tr>
<tbody>
<tr>
<td> 200 </td>
<td> Solo para confirmar que el servicio está arriba.</td>
<td>

```pong```
</td>
</tr>
</tbody>
</table>

## 6. Restablecer base de datos

Usado para limpiar la base de datos del servicio.

<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/offers/reset</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> N/A </td>
</tr>
<tr>
<td> Encabezados </td>
<td>N/A</td>
</tr>
<tr>
<td> Cuerpo </td>
<td> N/A </td>
</tr>
</table>

### Respuestas

<table>
<tr>
<th> Código </th>
<th> Descripción </th>
<th> Cuerpo </th>
</tr>
<tbody>
<tr>
<td> 200 </td>
<td> Todos los datos fueron eliminados.</td>
<td>

```
{"msg": "Todos los datos fueron eliminados"}
```
</td>
</tr>
</tbody>
</table>