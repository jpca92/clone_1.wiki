El servicio de gestión de usuarios permite crear usuarios y validar la identidad de un usuario por medio de tokens.

## 1. Creación de usuarios

Crea un usuario con los datos brindados, el nombre del usuario debe ser único, así como el correo.

<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/users</strong> </td>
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
<td>

```json
{
  "username": nombre de usuario,
  "password": contraseña del usuario,
  "email": correo electrónico del usuario,
  "dni": identificación,
  "fullName": nombre completo del usuario,
  "phoneNumber": número de teléfono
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
<td> 400 </td>
<td>En el caso que el campo username, password o email, no esté presente en la solicitud, o los valores enviados no correspondan a lo esperado.</td>
<td> N/A </td>
</tr>
<tr>
<td> 412 </td>
<td>En el caso que el usuario con el username o el correo ya exista.</td>
<td> N/A </td>
</tr>
<tr>
<td> 201 </td>
<td>En el caso que el usuario se haya creado con éxito.</td>
<td>

```json
{
  "id": id del usuario,
  "createdAt": fecha y hora de creación
del usuario en formato ISO
}
```
</td>
</tr>
</tbody>
</table>


## 2. Actualización de usuarios

Actualiza los datos de un usuario con los datos brindados, **solo los valores de fullName, phoneNumber, dni, status**. Todos los valores son opcionales, solo se modifican los que se reciben, los demás permanecen sin modificarse. Este endpoint será público por decisión de arquitectura.

<table>
<tr>
<td> Método </td>
<td> PATCH </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/users/{id}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> id: identificador del usuario </td>
</tr>
<tr>
<td> Encabezados </td>
<td>N/A</td>
</tr>
<tr>
<td> Cuerpo </td>
<td>

```json
{
  "status": nuevo estado del usuario,
  "dni": identificación,
  "fullName": nombre completo del usuario,
  "phoneNumber": número de teléfono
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
<td> 400 </td>
<td>Si la petición no contiene al menos uno de los campos esperados.</td>
<td> N/A </td>
</tr>
<tr>
<td> 404 </td>
<td>En el caso que el usuario con id no exista.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>En el caso que el usuario se haya actualizado con éxito.</td>
<td>

```json
{
  "msg": "el usuario ha sido actualizado"
}
```
</td>
</tr>
</tbody>
</table>


## 3. Generación de token

Genera un nuevo Token para el usuario correspondiente al username y contraseña.

<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/users/auth</strong> </td>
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
<td>

```json
{
  "username": nombre de usuario,
  "password": contraseña del usuario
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
<td> 400 </td>
<td>En el caso que alguno de los campos no esté presente en la solicitud.</td>
<td> N/A </td>
</tr>
<tr>
<td> 404 </td>
<td>En el caso que el usuario con username y password no exista.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>Si las credenciales son válidas.</td>
<td>

```json
{
  "id": id del usuario,
  "token": Token generado para la sesión del usuario,
  "expireAt": fecha y hora de vencimiento del token en formato ISO
}
```
</td>
</tr>
</tbody>
</table>


## 4. Consultar información del usuario

Retorna los datos del usuario al que pertenece el token.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/users/me</strong> </td>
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
<td>El token no está en el encabezado de la solicitud.</td>
<td> N/A </td>
</tr>
<tr>
<td> 200 </td>
<td>En el caso que el token sea válido.</td>
<td>

```json
{
  "id": identificador del usuario,
  "username": nombre de usuario,
  "email": correo electrónico del usuario,
  "fullName": nombre completo del usuario,
  "dni": número de identificación del usuario,
  "phoneNumber": número de contacto telefónico del usuario,
  "status": Estado del usuario en el sistema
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
<td> <strong>/users/ping</strong> </td>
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
<td> <strong>/users/reset</strong> </td>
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