El servicio de gestión de trayectos permite crear trayectos (rutas) para ser usados por las publicaciones.

## 1. Creación de trayecto

Crea un trayecto con los datos brindados, solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/routes</strong> </td>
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
  "flightId": código del vuelo,
  "sourceAirportCode": código del aeropuerto de origen,
  "sourceCountry": nombre del país de origen,
  "destinyAirportCode": código del aeropuerto de destino,
  "destinyCountry": nombre del país de destino,
  "bagCost": costo de envío de maleta,
  "plannedStartDate": fecha y hora de inicio del trayecto,
  "plannedEndDate": fecha y hora de finalización del trayecto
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
<td>En el caso que alguno de los campos no esté presente en la solicitud.</td>
<td> N/A </td>
</tr>
<tr>
<td> 412 </td>
<td>En el caso que el flightId ya existe.</td>
<td> N/A </td>
</tr>
<tr>
<td> 412 </td>
<td> En el caso que la fecha de inicio y fin del trayecto no sean válidas; fechas en el pasado o no consecutivas.</td>
<td> 

```json
{
    "msg": "Las fechas del trayecto no son válidas"
}
```
</td>
</tr>
<tr>
<td> 201 </td>
<td>En el caso que el trayecto se haya creado con éxito.</td>
<td>

```json
{
  "id": id del trayecto,
  "createdAt": fecha y hora de creación del trayecto en formato ISO
}
```
</td>
</tr>
</tbody>
</table>

## 2. Ver y filtrar trayectos

Retorna todos los trayectos o aquellos que corresponden a los parámetros de búsqueda. Solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/routes?flight={flightId}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> flightId: id del vuelo, este campo es opcional </td>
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
<td>Listado de trayectos.</td>
<td>

```json
[
  {
    "id": id del trayecto
    "flightId": código del vuelo,
    "sourceAirportCode": código del aeropuerto de origen,
    "sourceCountry": nombre del país de origen,
    "destinyAirportCode": código del aeropuerto de destino,
    "destinyCountry": nombre del país de destino,
    "bagCost": costo de envío de maleta,
    "plannedStartDate": fecha y hora de inicio del trayecto,
    "plannedEndDate": fecha y hora de finalización del trayecto,
    "createdAt": fecha y hora de creación del trayecto en formato ISO
  }
]
```
</td>
</tr>
</tbody>
</table>


## 3. Consultar un trayecto

Retorna un trayecto, solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/routes/{id}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> id: identificador del trayecto </td>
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
<td>El trayecto con ese id no existe.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>Trayecto que corresponde al identificador.</td>
<td>

```json
  {
    "id": id del trayecto
    "flightId": código del vuelo,
    "sourceAirportCode": código del aeropuerto de origen,
    "sourceCountry": nombre del país de origen,
    "destinyAirportCode": código del aeropuerto de destino,
    "destinyCountry": nombre del país de destino,
    "bagCost": costo de envío de maleta,
    "plannedStartDate": fecha y hora de inicio del trayecto,
    "plannedEndDate": fecha y hora de finalización del trayecto,
    "createdAt": fecha y hora de creación del trayecto en formato ISO
  }
```
</td>
</tr>
</tbody>
</table>


## 4. Eliminar trayecto

Elimina el trayecto, solo un usuario autorizado puede realizar esta operación.

<table>
<tr>
<td> Método </td>
<td> DELETE </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/routes/{id}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> id: identificador del trayecto </td>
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
<td>El trayecto con ese id no existe.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>El trayecto fue eliminado.</td>
<td>

```json
  {
    "msg": "el trayecto fue eliminado"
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
<td> <strong>/routes/ping</strong> </td>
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
<td> <strong>/routes/reset</strong> </td>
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