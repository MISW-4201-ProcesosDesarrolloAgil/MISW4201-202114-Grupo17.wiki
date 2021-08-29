# 1. Información del equipo de desarrollo:

<table>
  <tbody>
  <tr>
    <th>Proyecto</th>
    <td colspan="2">Aplicación Ionic</td>
  </tr>
  <tr>
    <th>Grupo</th>
    <td colspan="2">17</td>
  </tr>
  <tr>
    <th rowspan="5">Integrantes</th>
    <th>Nombre</th>
    <th>Rol</th>
  </tr>
  <tr>
    <td>Gerzon Guillermo Bautista Gonzalez</td>
    <td>Scrum Master</td>
  </tr>
  <tr>
    <td>Edgar Fabian Luna Gelvez</td>
    <td>Desarrollador</td>
  </tr>
  <tr>
    <td>Juan Carlos Nieto Zárate</td>
    <td>Desarrollador</td>
  </tr>
  <tr>
    <td>Daniel Alberto Larios Torres</td>
    <td>Desarrollador</td>
  </tr>
</tbody>
</table>

# 2. Contexto del problema

El propósito de esta herramienta es ofrecer a los melómanos, coleccionistas y personas con grandes volúmenes de música recolectada, la posibilidad de almacenar en línea la información de su colección musical, y tener un espacio para buscar y ubicar las canciones y álbumes que quiere escuchar de su colección de manera más fácil. (Alcance actual)

El proyecto consiste en evolucionar las funcionalidades de la aplicación IONIC que ha sido entregada a nuestro equipo por el creador de la misma. Las épicas o funcionalidades con las que se pretende trabajar son las siguientes: 

* Compartir con Amigos 
* Hilos de conversación 
* Notificaciones 
* Puntuación 
* Canciones Favoritas 
* Filtrado

Además, se planean hacer diferentes ajustes en el apartado del Frontend y UX. Su alcance está definido a partir de los requerimientos documentados.

# 3. Requerimientos:

| Código | Nombre | Descripción |
| ------ | ------ | ----------- |
| [UX01](https://procesos-agiles-test.atlassian.net/browse/ECDLC-53?atlOrigin=eyJpIjoiNGRjMTQ1OGJlMmIzNDQzMWJiNmI4NjliODMwYmFjMDIiLCJwIjoiaiJ9) | Adicionar logo | Como melomano quisiera ver en todo momento el logo de la aplicación para que el sitio cuente  con una identidad para los usuarios. |
| [UX02](https://procesos-agiles-test.atlassian.net/browse/ECDLC-54?atlOrigin=eyJpIjoiMTdiMjEwNzU1MzI4NDU5NGIxYmIzMzkzMWFhZjUxMGMiLCJwIjoiaiJ9) | Adicionar encabezado y pie de pagina | Como melomano quisiera que la aplicación contara con un encabezado y pie de pagina para que lo usuarios puedan ver estructurada la pagina web. |
| [UX03](https://procesos-agiles-test.atlassian.net/browse/ECDLC-55?atlOrigin=eyJpIjoiODI1NGYxY2U0ZmYyNGEzNDk0OTE2Mjg0NDExZTQ2MGQiLCJwIjoiaiJ9) | Adicionar pagina acerca de | Como melomano quisiera que la aplicación contara con una pagina de ‘acerca de’ para que lo usuarios encuentren información sobre el sitio y los créditos. |
| [UX04](https://procesos-agiles-test.atlassian.net/browse/ECDLC-56?atlOrigin=eyJpIjoiNDk5YzM2ZDRjYzA5NDQzOWFjMGJkZGFiNGJkYTFlMWUiLCJwIjoiaiJ9) | Adicionar menú izquierda | Como melomano quisiera que la aplicación contara con un menú a la izquierda  para que lo usuarios puedan realizar acciones en el sitio. |
| [UX05](https://procesos-agiles-test.atlassian.net/browse/ECDLC-57?atlOrigin=eyJpIjoiZDQxYWM1NTUwMDhjNDE2NmIyOGVmMDcwZDE4ZDlhZTgiLCJwIjoiaiJ9) | Estructurar sitio responsive | Como melomano quisiera que la aplicación contara con una estructura responsive para que los usuarios lo visualicen correctamente desde diferentes dispositivos. |  |
| [UX06](https://procesos-agiles-test.atlassian.net/browse/ECDLC-58?atlOrigin=eyJpIjoiYTNhNzM4MGJlMTBjNDI0ODlhMDQxNmExZGY4ZmE1MDgiLCJwIjoiaiJ9) | Estructurar tablas intercaladas en gris y blanco. | Como melomano quisiera que la aplicación tuviera en las filas de las tablas un intercalado de colores gris y blanco para que lo usuarios puedan tener una mejor experiencia al momento de ver los registros. |
| [UX07](https://procesos-agiles-test.atlassian.net/browse/ECDLC-59?atlOrigin=eyJpIjoiMGJjNDNjMDkwN2JjNGJlZmJkMTJmMzFhMzkwMjVmMzYiLCJwIjoiaiJ9) | Visualizar tiempos de canción con formato XX:XX | Como melomano quisiera que la aplicación visualizara los tiempos de la canción en el formato mm:ss  para que lo usuarios tengan una mejor visualización de la duración. |
| [UX08](https://procesos-agiles-test.atlassian.net/browse/ECDLC-60?atlOrigin=eyJpIjoiYmE2ZmQ0MWYzYWM1NDQ3NDgwZGIwZjM4OWJiZjRiZmMiLCJwIjoiaiJ9) | Contar con una paleta de colores | Como melomano quisiera que la aplicación contara con una paleta de colores para que los usuarios puedan personalizar los colores en los que desea ver el sitio. | [@Daniel](https://github.com/dlariosuniandes) |
| [UX09](https://procesos-agiles-test.atlassian.net/browse/ECDLC-61?atlOrigin=eyJpIjoiNDg4MGFjMzM2N2U5NDdiZjg1MTM1MjE0ZGY4MmQwNTciLCJwIjoiaiJ9) | Internacionalizar sitio | Como melomano quisiera que la aplicación contara con internacionalización para los usuarios que tengan otras preferencias de idioma. |
| [CA01](https://procesos-agiles-test.atlassian.net/browse/ECDLC-26?atlOrigin=eyJpIjoiZDFkNTQ4YWYzYWJmNDFjYzlkOTZmMjgwMjBkNDE1MDYiLCJwIjoiaiJ9) | Seleccionar usuarios para compartir álbum | Como coleccionista quisiera compartir albumes con otros usuarios para que ellos puedan ver el contenido de éste. |
| [CA02](https://procesos-agiles-test.atlassian.net/browse/ECDLC-28?atlOrigin=eyJpIjoiNDIwYjY2ZmNmOWRmNDMzNGEwYzRiYTc1MTkyNjE0ZjYiLCJwIjoiaiJ9) | Seleccionar usuarios para compartir canción. | Como coleccionista quisiera compartir canciones con otros usuarios para que ellos puedan ver la información de éstas. |
| [CA03](https://procesos-agiles-test.atlassian.net/browse/ECDLC-29?atlOrigin=eyJpIjoiNmVlZTYzYzdiNzM2NDE5NTgyY2U5NDVjYjBjNmM1NGMiLCJwIjoiaiJ9) | Ver en álbum los usuarios con los que se compartió | Como coleccionista quisiera ver en mis albumes las personas a quienes les he compartido alguno de éstos, para verificarlas y recordarlas en caso de ser necesario. |
| [CA04](https://procesos-agiles-test.atlassian.net/browse/ECDLC-32?atlOrigin=eyJpIjoiYTc3NDNjZDQ5YzY0NDUwNTg5MjI2ODFhYzQyYTdiODgiLCJwIjoiaiJ9) | Agregar a mi lista de álbumes los álbumes que me han compartido. | Como coleccionista me gustaría que se añadieran a mi lista de albumes aquellos que me han compartido, para poder interactuar con éstos. |
| [CA05](https://procesos-agiles-test.atlassian.net/browse/ECDLC-33?atlOrigin=eyJpIjoiMjVkNTEzZDVkYmU2NDVhM2EwOGI3MWQ0MGE1YTdmNzkiLCJwIjoiaiJ9) | Ver en canción los usuarios con los que se compartió. | Como coleccionista quisiera ver en mis canciones las personas a quienes les he compartido , para verificarlas y recordarlas en caso de ser necesario |
| [CA06](https://procesos-agiles-test.atlassian.net/browse/ECDLC-35?atlOrigin=eyJpIjoiMTQ1Nzk4YzI5YjdkNGRlYWFiNzZhYTg4Y2NiOGNlNTEiLCJwIjoiaiJ9) | Agregar a mi lista de canciones las canciones que me han compartido. | Como coleccionista me gustaría que se añadieran a mi lista de canciones aquellas que me han compartido, para poder interactuar con éstas. |

# 4.Control de cambios
<table>
  <tbody>
  <tr>
    <th>ID</th>
    <td colspan="2">C1</td>
  </tr>
  <tr>
    <th>Tipo</th>
    <td colspan="2">Formato</td>
  </tr>
  <tr>
    <th>Cambio</th>
    <td colspan="2">Versión inicial del documento.</td>
  </tr>
  <tr>
    <th>Impacto</th>
    <td colspan="2">No genera ningún impacto al ser una versión inicial.</td>
  </tr>
  <tr>
    <th>Decisión</th>
    <td colspan="2">Se establece la versión inicial del diseño de arquitectura.</td>
  </tr>
  </tbody>
</table>
