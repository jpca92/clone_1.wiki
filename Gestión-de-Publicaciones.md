El servicio de gestión de publicaciones permite crear, buscar, eliminar y consultar publicaciones.

## 1. Creación de publicación

Crea una publicación asociada al usuario al que pertenece el token.

<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/posts</strong> </td>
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
  "routeId": id del trayecto,
  "expireAt": fecha y hora máxima en que se recibirán ofertas en formato ISO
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
<td> En el caso que la fecha de expiración no sea en el futuro o no sea válida.</td>
<td> 

```json
{
    "msg": "La fecha expiración no es válida"
}
```
</td>
</tr>
<tr>
<td> 201 </td>
<td>En el caso que la publicación se haya creado con éxito.</td>
<td>

```json
{
  "id": id de la publicación,
  "userId": id del usuario que creo la publicación,
  "createdAt": fecha y hora de creación de la publicación en formato ISO
}
```
</td>
</tr>
</tbody>
</table>

## 2. Ver y filtrar publicaciones

Retorna el listado de publicaciones que coinciden con los parámetros brindados. Solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/posts?expire={true|false}&route={routeId}&owner={id|me}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td>
Todos los parámetros son opcionales, y su funcionamiento es de tipo AND.
<ol>
<li>expire: filtra por publicaciones expiradas o no expiradas</li>
<li>route: id del trayecto que se desea usar para el envío.</li>
<li>owner: dueño de la publicación. Se reciben ids o el valor `me` que indica al usuario del token.</li>
</ol>
En el caso de que ninguno esté presente se devolverá la lista de datos sin filtrar. Es decir, todas las publicaciones.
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
<td>Listado de publicaciones que corresponden a la búsqueda.</td>
<td>

```json
[
  {
    "id": id de la publicación
    "routeId": id del trayecto,
    "userId": id del usuario owner de la publicación,
    "expireAt": fecha y hora máxima 
en que se recibirán ofertas en formato ISO,
    "createdAt": fecha y hora de creación de la publicación en formato ISO
  }
]
```
</td>
</tr>
</tbody>
</table>


## 3. Consultar una publicación

Retorna una publicación, solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/posts/{id}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> id: identificador de la publicación </td>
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
<td>La publicación con ese id no existe.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>Publicación que corresponde al identificador.</td>
<td>

```json
  {
    "id": id de la publicación
    "routeId": id del trayecto,
    "userId": id del usuario owner de la publicación,
    "expireAt": fecha y hora máxima
en que se recibirán ofertas en formato ISO,
    "createdAt": fecha y hora de creación de la publicación en formato ISO
  }
```
</td>
</tr>
</tbody>
</table>


## 4. Eliminar publicación

Elimina una publicación, solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> DELETE </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/posts/{id}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> id: identificador de la publicación. </td>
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
<td>La publicación con ese id no existe.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>La publicación fue eliminada.</td>
<td>

```json
  {
    "msg": "la publicación fue eliminada"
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
<td> <strong>/posts/ping</strong> </td>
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
<td> <strong>/posts/reset</strong> </td>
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
