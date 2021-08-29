## Repositorios
---

| Nombre | Ubicación (url/directorio) | Propósito |
|---|---|---|
| MISW4201-202114-Grupo17 | [URL repositorio Grupo 17](https://github.com/MISW-4102-ProcesosDeDesarrolloAgil/MISW4201-202114-Grupo17) | Repositorio para el proyecto Ionic |

## Ramas
---

| Nombre rama | Propósito |
|---|---|
| main | [Rama permante] Rama principal del proyecto, en esta rama ira el código que genera la aplicación en entorno de producción. |
| hotfix | [Rama temporal] Rama para la solución de incidentes identificados en el ambiente de producción. |
| release | [Rama temporal] Rama para integrar las entregas de funcionalidades listas para ser entregadas al usuario final, aquí se  pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código. |
| develop | [Rama permante] Rama base de donde se deben integrar las nuevas funcionalidades desarrollas en cada feature. |
| feature | [Rama temporal] Rama sobre la cual se realizaran la implementación de funcionalidades o historias de usuarios. Esta rama se genera en ambientes de desarrollo locales. |

### Flujo
---

![](./../../../assets/images/gitflow.jpg)

## Acuerdos
| Acción | Quién | Cuándo | Dónde |
|---|---|---|---|
| Creación de una nueva rama a partir de la rama develop, debe empezar con el prefijo HU0XX. La implementación se debe realizar haciendo uso de TDD y Peer Programing. Se trabajará de manera asincrónica y se manejarán tres tipos de commits (Rojo) para prueba fallida, (Verde) para prueba exitosa y (Azul) para el refactor del código| [@Gerzon](https://github.com/Gerzon-MISO) [@Gustavo](https://github.com/gustavogv14) | Se requiera realizar las implementaciones de las nuevas funcionalidades. | feature |
| Hacer un push al repositorio remoto e Integrar las implementaciones realizadas en las ramas feature. | [@Gerzon](https://github.com/Gerzon-MISO) [@Gustavo](https://github.com/gustavogv14) | Al momento de terminar la funcionalidad y ejecutar exitosamente las pruebas unitarias de la nueva funcionalidad. | develop |
| Garantizar la calidad de las funcionalidades a entregar en la semana. | [@Gerzon](https://github.com/Gerzon-MISO) [@Gustavo](https://github.com/gustavogv14) | Las funcionalidades correspondientes a la semana se encuentren terminadas, integradas y probadas en ambiente de desarrollo. | release |
| Integrar las implementaciones que se requieren liberar en productivo | [@Gerzon](https://github.com/Gerzon-MISO) [@Gustavo](https://github.com/gustavogv14) | Cuando se garantice las funcionalidades especificadas y se ejecuten exitosamente todas las pruebas unitarias. | main  |
| Solucionar bugs detectados en la aplicación en productivo | [@Gerzon](https://github.com/Gerzon-MISO) [@Gustavo](https://github.com/gustavogv14) | Cuando se identifique un bug que este afectando la aplicación en la versión desplegada de productivo. | hotfix  |
| Antes de crear una nueva rama se debe actualizar la rama develop (local) con un pull para tener el codigo actualizado | [@Gerzon](https://github.com/Gerzon-MISO) [@Gustavo](https://github.com/gustavogv14) | Antes de crear una nueva rama. | Develop (Local)  |
|Se creará una rama por cada historia de usuario | [@Gerzon](https://github.com/Gerzon-MISO) [@Gustavo](https://github.com/gustavogv14) | Al empezar a implementar una nueva funcionalidad | Feature  |
|Se usará el flujo git flow, y seguirá la siguiente secuencia Feature > Develop > Release > Main  | [@Gerzon](https://github.com/Gerzon-MISO) [@Gustavo](https://github.com/gustavogv14) | Cuando se integre una rama al repositorio remoto | Las ramas especificadas  |
  
### Acuerdos
---
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creaciÃ³n y clonaciÃ³n de repositorios, actualizaciones e integraciones (mezclas).
