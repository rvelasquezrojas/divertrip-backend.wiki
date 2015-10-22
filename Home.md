Wiki Divertrip.

Página para conocer la forma de trabajo con la cual se está desarrollando el backend de Divertrip.

## Forma de trabajo ## 

Utilizar las ramas como corresponde, esto quiere decir, no crear ramas con nombres no significativos del tipo: "asdasd", "estesi", "estesiquesi", "versionfinal", "versionfinalfinal", etc.

Crear **ramas por cada funcionalidad del sistema que se esté desarrollando**, **desde** la rama **master** se creará una rama que será para (por ejemplo) el login de usuario (nombre de rama: **loginUsuario**). Una vez que se terminó de trabajar esa funcionalidad, se debe crear un Merge Request (básicamente, es unir lo que se trabajó de esa funcionalidad con la rama principal) y sólo el encargado del proyecto podrá aceptar.

_**Importante:**_ Si bien la rama nueva se crea desde la rama master, la nueva rama **NUNCA** se debe volver a actualizar **desde la rama master nuevamente**.
