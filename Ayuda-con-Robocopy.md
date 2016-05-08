**Ayuda sin necesidad de instalar ningun software**
Permite copiar de forma recursiva carpetas con subdirectorios aunque estén vacíos. 
ROBOCOPY ORIGEN DESTINO /E
opia de forma recursiva carpetas con subdirectorios pero no los vacios
ROBOCOPY ORIGEN DESTINO /S
MIR modo espejo, Copia de forma recursiva pero al terminar se eliminan los archivos en el destino que ya no existen en el origen.
ROBOCOPY ORIGEN DESTINO /MIR
Es posible indicar archivos específicos para ser copiados usando asteriscos de la siguiente forma:
ROBOCOPY ORIGEN DESTINO *.doc /E
En este caso solo se copiarán documentos de extensión de archivo .DOC, si esta opción no es utilizada se emplea de forma predeterminada *.* o sea se copian todos los archivos encontrados.

Opciones que permite el comando ROBOCOPY

/R:n	Numero de reintentos en caso de algún error.
/W:n	Tiempo de espera entre reintentos.
/MT:n	Realiza copias multiproceso, n especifica el número de hilos, el valor predeterminado es 8, n debe estar comprendido entre 1 y 128.
/MOV	Mueve archivos y los elimina del origen después de ser copiados.
/MOVE	Mueve archivos y carpetas y los elimina del origen después de ser copiados.
/V	Mostrar información detallada durante la copia.
/L	Hace una simulación, solo mostrar no copia.
/FP	Incluir ruta de acceso completa de los archivos en el resultado.
/NJH	No muestra el encabezado en la consola.
/NJS	No muestra el resumen final.
/Z	Copia archivos en modo reiniciable. Escribirá un registro en el archivo incompleto en caso de que la operación se vea interrumpida, para que en otra ejecución de Robocopy pueda continuarse por donde se dejó.
/MAX:n	Tamaño máximo de archivo, no se copian archivos mayores que el valor de n expresado en bytes.
/MIN:n	Tamaño mínimo de archivo, no se copian archivos menores que el valor de n expresado en bytes.
/MAXAGE:n	Antigüedad máxima de archivo, no se copian archivos mayores que el valor de n en días, puede usarse también fecha.
/MINAGE:n	Antigüedad mínima de archivo no se copian archivos menores que el valor de n en días, puede usarse también fecha.
/RH:hhmm-hhmm	Horas de ejecución, intervalo de horas en formato de 24 horas en que se debe iniciar la copia.
/LOG:log.txt	Permite guardar un informa con los datos de la copia efectuada en un archivo de texto



Algunos ejemplos prácticos

ROBOCOPY %userprofile%\Documents D:\BACKUP\Documentos\ /E /MT:24 /LOG:%userprofile%\Desktop\copia.txt
Introduciendo la línea de código anterior en la consola,
crea un respaldo completo de la carpeta Mis documentos, emplea el modo multiproceso copiando con 24 hilos simultáneamente y al finalizar escribe el resultado en un log nombrado: copia.txt creado en el escritorio.

ROBOCOPY %userprofile%\Documents D:\BACKUP\Documentos\ *.doc /S
Crea un respaldo de la carpeta Mis documentos, pero solo copiando archivos con la extensión .doc y .docx, asegurando que solo se copien las subcarpetas que no estén vacías.

ROBOCOPY %userprofile%\Documents D:\BACKUP\Documentos\ /e /MAX:10000
rea un respaldo de Mis documentos pero solo copiando archivos mayores de 10 KB.

ROBOCOPY %userprofile%\Documents D:\BACKUP\Documentos\ /S /MAXAGE:1
Crea un respaldo de Mis documentos pero solo copiando archivos creados o modificados en las últimas 24 horas (/MAXAGE:1)

ROBOCOPY %userprofile%\Documents D:\BACKUP\Documentos\ /min:10000 /L
Listar. Muestra una lista de los archivos en la carpeta de origen, pero solo mayores de 10KB.

ROBOCOPY E:\ D:\BACKUP\DISK\ /E /R:0 /W:0 /V
Copia datos de un CD insertado en la unidad E con sectores dañados, asegurando con la opción /R:0 que no se harán reintentos de lectura en errores y con la opción /W:0 que no habrá tiempo de espera. El éxito también depende de las características de la unidad óptica usada.

Al usar Robocopy en archivos batch puedes especificar como origen simplemente %1, de esta forma puedes arrastrar carpetas y directorios completos encima del batch y soltarlos, la copia se efectuará hacia el destino especificado en el código, un ejemplo:
robocopy %1 D:BACKUP /E

Si en algún momento necesitas clonar un disco duro, es decir hacer una copia idéntica de todos los archivos e información, puedes usar ROBOCOPY para esa tarea.
ROBOCOPY D:\ E:\ /E /R:0 /W:0 /V
Sustituye D: por la letra asignada al disco cuyo contenido se va a copiar.
Sustituye E: por la letra asignada al disco donde se va a pegar la información.
Las opciones /R:0 /W:0 evitan reintentos de lectura en caso de errores y que no habrá tiempo de espera.
