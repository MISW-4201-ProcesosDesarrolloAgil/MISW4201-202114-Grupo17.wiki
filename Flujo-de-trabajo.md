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

![GitFlow](./images/git-flow.jpg)

### Acuerdos
---
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creaciÃ³n y clonaciÃ³n de repositorios, actualizaciones e integraciones (mezclas).

| Acción | Quién | Cuándo | Dónde |
|---|---|---|---|
| Creación de una nueva rama a partir de la rama develop, usando como prefijo el id de la Historia de Usuario, Ejemplo: UX001. | [@Edgar](https://github.com/EdgarLunaG-442) [@Daniel](https://github.com/dlariosuniandes) [@Juan](https://github.com/jc-nieto) [@Gerzon](https://github.com/Gerzon-MISO) | Se requiera realizar la implementación de una nueva funcionalidad. | feature |
| Hacer un push al repositorio remoto e Integrar las implementación realizadaa en las rama feature. | [@Edgar](https://github.com/EdgarLunaG-442) [@Daniel](https://github.com/dlariosuniandes) [@Juan](https://github.com/jc-nieto) [@Gerzon](https://github.com/Gerzon-MISO) | Al momento de terminar la funcionalidad y ejecutar exitosamente las pruebas unitarias de la nueva funcionalidad. | develop |
| Garantizar la calidad de las funcionalidades construidas durante el spring y que cumplan con la definición de hecho (DoD). | [@Edgar](https://github.com/EdgarLunaG-442) | Las funcionalidades correspondientes al spring que se encuentren terminadas, integradas y probadas en ambiente de desarrollo. | release |
| Integrar las implementaciones que se requieran liberar en productivo | [@Edgar](https://github.com/EdgarLunaG-442) | Cuando se garantice las funcionalidades especificadas y se ejecuten exitosamente todas las pruebas unitarias. | main |
| Solucionar bugs detectados en la aplicación en productivo | [@Edgar](https://github.com/EdgarLunaG-442) [@Daniel](https://github.com/dlariosuniandes) [@Juan](https://github.com/jc-nieto) [@Gerzon](https://github.com/Gerzon-MISO) | Cuando se identifique un bug que este afectando la aplicación en la versión desplegada de productivo. | hotfix  |
| Antes de crear una nueva rama se debe actualizar la rama develop (local) con un pull para tener el codigo actualizado | [@Gerzon](https://github.com/Gerzon-MISO) [@Gustavo](https://github.com/gustavogv14) | Antes de crear una nueva rama. | Develop (Local) |

