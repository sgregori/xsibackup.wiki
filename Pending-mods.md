 Hay que hacer un sh, que le pase algunos comandos al script de backup, algo así:
- paso 1, crear carpeta /_TEMPORAL en el datastore
- paso 2, obtener fecha con date, y crear directorio con la fecha del backup en el directorio remoto
- paso 3, llamar al script que genera el backup de una VM y que lo guarde en /vmfs/volumes/datastore1/_TEMPORAL
- paso 4, comprimir la carpeta del backup, con tar zcfv
- paso 5, enviar por SCP a la maquina de enlace con hubicfuse

En el propio script, podemos almacenar un array de las VM's que queremos hacer backup, y hacer un foreach para que repita el proceso por cada una de las VM's.

Habria que valorar si separar la compresión de los procesos de backup, para que pueda transmitir mientras está comprimiendo

es decir, una vez empieza a transferir via SCP, ponerle un & para que se quede en background ese proceso
y que continue con el proceso de backup
