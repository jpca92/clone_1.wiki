<table>
  <thead>
    <tr>
      <th>Elemento</th>
      <th>Calificable</th>
      <th>Máxima calificación</th>
      <th>Criterio de calificación</th>
      <th>Calificación por criterio</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan=3>Video</td>
      <td rowspan=3>Video que demuestra el funcionamiento de los microservicios.</td>
      <td rowspan=3>5</td>
      <td>El video cumple con el tiempo y demuestra el funcionamiento satisfactorio de todas las aplicaciones haciendo uso de la colección de postman.</td>
      <td>5</td>
    </tr>
    <tr>
      <td>El video presenta parcialmente el funcionamiento de las aplicaciones o supera el tiempo permitido.</td>
      <td>3</td>
    </tr>
    <tr>
      <td>No se hace la entrega del video o no presenta el funcionamiento de las aplicaciones.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=9>Configuración</td>
      <td rowspan=2>Archivo de configuración config.yaml</td>
      <td rowspan=2>2</td>
      <td>El archivo config.yaml está apropiadamente configurado para permitir la ejecución de TODAS las aplicaciones en el pipeline, y la distribución de trabajo de los estudiantes.</td>
      <td>2</td>
    </tr>
    <tr>
      <td>El archivo config.yaml no está completo o no se encuetra en el repositorio.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=2>El archivo README.md del proyecto.</td>
      <td rowspan=2>2</td>
      <td>El archivo README.md contiene toda la información de la estructura del proyecto, como se ejecuta y prueban todas las aplicaciones.</td>
      <td>2</td>
    </tr>
    <tr>
      <td>El archivo README.md está incompleto o no se encuentra en el repositorio.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=5>El archivo docker-compose.yml en la raiz del repositorio.</td>
      <td rowspan=5>8</td>
      <td>El archivo docker-compose.yml contiene la configuración que ejecuta correctamente todas las aplicaciones con su base de datos.</td>
      <td>8</td>
    </tr>
    <tr>
      <td>El archivo docker-compose.yml ejecuta correctamente hasta 3 aplicaciones con su base de datos.</td>
      <td>6</td>
    </tr>
    <tr>
      <td>El archivo docker-compose.yml ejecuta correctamente hasta 2 aplicaciones con su base de datos.</td>
      <td>4</td>
    </tr>
    <tr>
      <td>El archivo docker-compose.yml ejecuta correctamente hasta 1 aplicaciones con su base de datos.</td>
      <td>2</td>
    </tr>
    <tr>
      <td>El archivo docker-compose.yml no se encuentra o no ejecuta correctamente ninguna aplicación.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=5>Servicio usuarios</td>
      <td>La aplicación de gestión de usuarios.</td>
      <td>13</td>
      <td>La aplicación de gestión de usuarios cumple con las pruebas del API ejecutándose de manera independiente de las otras aplicaciones y por medio de docker y docker compose. Se calcula con base en el porcentaje de éxito del pipeline de pruebas automáticas que cubren los endpoints del servicio de usuarios.</td>
      <td>100%=13</td>
    </tr>
    <tr>
      <td rowspan=2>Pruebas unitarias de la aplicación de gestión de usuarios.</td>
      <td rowspan=2>3</td>
      <td>El código de gestión de usuarios tiene un cubrimiento de pruebas superior al 70% y se valida correctamente por la ejecución de un pipeline construido por el equipo.</td>
      <td>3</td>
    </tr>
    <tr>
      <td>El código de gestión de usuarios no tiene pruebas unitarias o no superan el 70%, o no existe un pipeline que ejecute correctamente estas pruebas.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=2>Configuración de redes para la aplicación y su base de datos.</td>
      <td rowspan=2>4</td>
      <td>La aplicación de gestión de usuarios y su base de datos se encuentran aislados en diferentes contenedores y se comunican por medio de una red entre ellas. Esta red está correctamente nombrada y se valida satisfactoriamente por medio del pipeline.</td>
      <td>4</td>
    </tr>
    <tr>
      <td>No se encuentra configurada una red o no se puede verificar por medio del pipeline.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=5>Servicio trayectos</td>
      <td>La aplicación de gestión de trayectos.</td>
      <td>13</td>
      <td>La aplicación de gestión de trayectos cumple con las pruebas del API ejecutándose de manera independiente de las otras aplicaciones y por medio de docker y docker compose. Se calcula con base en el porcentaje de éxito del pipeline de pruebas automáticas que cubren los endpoints del servicio de trayectos.</td>
      <td>100%=13</td>
    </tr>
    <tr>
      <td rowspan=2>Pruebas unitarias de la aplicación de gestión de trayectos.</td>
      <td rowspan=2>3</td>
      <td>El código de gestión de trayectos tiene un cubrimiento de pruebas superior al 70% y se valida correctamente por la ejecución de un pipeline construido por el equipo.</td>
      <td>3</td>
    </tr>
    <tr>
      <td>El código de gestión de trayectos no tiene pruebas unitarias o no superan el 70%, o no existe un pipeline que ejecute correctamente estas pruebas.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=2>Configuración de redes para la aplicación y su base de datos.</td>
      <td rowspan=2>4</td>
      <td>La aplicación de gestión de trayectos y su base de datos se encuentran aislados en diferentes contenedores y se comunican por medio de una red entre ellas. Esta red está correctamente nombrada y se valida satisfactoriamente por medio del pipeline.</td>
      <td>4</td>
    </tr>
    <tr>
      <td>No se encuentra configurada una red o no se puede verificar por medio del pipeline.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=5>Servicio publicaciones</td>
      <td>La aplicación de gestión de publicaciones.</td>
      <td>13</td>
      <td>La aplicación de gestión de publicaciones cumple con las pruebas del API ejecutándose de manera independiente de las otras aplicaciones y por medio de docker y docker compose. Se calcula con base en el porcentaje de éxito del pipeline de pruebas automáticas que cubren los endpoints del servicio de publicaciones.</td>
      <td>100%=13</td>
    </tr>
    <tr>
      <td rowspan=2>Pruebas unitarias de la aplicación de gestión de publicaciones.</td>
      <td rowspan=2>3</td>
      <td>El código de gestión de publicaciones tiene un cubrimiento de pruebas superior al 70% y se valida correctamente por la ejecución de un pipeline construido por el equipo.</td>
      <td>3</td>
    </tr>
    <tr>
      <td>El código de gestión de publicaciones no tiene pruebas unitarias o no superan el 70%, o no existe un pipeline que ejecute correctamente estas pruebas.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=2>Configuración de redes para la aplicación y su base de datos.</td>
      <td rowspan=2>4</td>
      <td>La aplicación de gestión de publicaciones y su base de datos se encuentran aislados en diferentes contenedores y se comunican por medio de una red entre ellas. Esta red está correctamente nombrada y se valida satisfactoriamente por medio del pipeline.</td>
      <td>4</td>
    </tr>
    <tr>
      <td>No se encuentra configurada una red o no se puede verificar por medio del pipeline.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=5>Servicio ofertas</td>
      <td>La aplicación de gestión de ofertas.</td>
      <td>13</td>
      <td>La aplicación de gestión de ofertas cumple con las pruebas del API ejecutándose de manera independiente de las otras aplicaciones y por medio de docker y docker compose. Se calcula con base en el porcentaje de éxito del pipeline de pruebas automáticas que cubren los endpoints del servicio de ofertas.</td>
      <td>100%=13</td>
    </tr>
    <tr>
      <td rowspan=2>Pruebas unitarias de la aplicación de gestión de ofertas.</td>
      <td rowspan=2>3</td>
      <td>El código de gestión de ofertas tiene un cubrimiento de pruebas superior al 70% y se valida correctamente por la ejecución de un pipeline construido por el equipo.</td>
      <td>3</td>
    </tr>
    <tr>
      <td>El código de gestión de ofertas no tiene pruebas unitarias o no superan el 70%, o no existe un pipeline que ejecute correctamente estas pruebas.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=2>Configuración de redes para la aplicación y su base de datos.</td>
      <td rowspan=2>4</td>
      <td>La aplicación de gestión de ofertas y su base de datos se encuentran aislados en diferentes contenedores y se comunican por medio de una red entre ellas. Esta red está correctamente nombrada y se valida satisfactoriamente por medio del pipeline.</td>
      <td>4</td>
    </tr>
    <tr>
      <td>No se encuentra configurada una red o no se puede verificar por medio del pipeline.</td>
      <td>0</td>
    </tr>
    <tr>
      <td rowspan=2>Red</td>
      <td rowspan=2>Red entre TODOS los servicios que permite la comunicación entre ellas.</td>
      <td rowspan=2>3</td>
      <td>Se encuentra configurada una red entre los servicios que les permite comunicar entre ellas. Esta red está correctamente nombrada y se valida satisfactoriamente por medio del pipeline.</td>
      <td>3</td>
    </tr>
    <tr>
      <td>No se encuentra configurada una red o no se puede verificar por medio del pipeline.</td>
      <td>0</td>
    </tr>
  </tbody>
</table>