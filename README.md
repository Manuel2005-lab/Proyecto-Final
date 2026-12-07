# 1-Descripción general del Proyecto-Final
Proyecto de bioinformática para procesar automáticamente una serie de muestras y bajo unos criterios de calidad poner que secuencias son aptas para determinar la calidad de cada muestra. 

# 2-Tener en cuenta
-Para leer bien este readme se recomienda verlo en modo código para que las lineas no se mezclen
-Los scripts se han de usar desde dentro del directorio scripts. Para iniciar cada uno se ha de poner:
      -Script 1 (filtrar.sh): ./filtrar.sh
      -Script 2 (medidor_2.sh): ./medidor_2.sh
-Los scripts solo funcionan si las secuencias son de una única línea y si están marcados con PASS las que se buscan filtrar.
-El directorio con los datos originales que hay en este proyecto están subidos sin los accesos restringidos ya que no me dejaba enviarlos (Pero mientras se hacia el proyecto si que tenian el acceso restringido).
-Los resultados no se guardan en el directorio resultados de forma automática. Si no que se guardan en la ruta (). Esto se hace a propósito para que los puedas ver y asegurarte de que no hayan errores antes de ponerlo en el directorio resultados (Esto se debe a que en mi cabeza el directorio resultados es solo para los archivos que ya se sabe que han pasado correctamente sus procedimientos y tienen todo lo necesario para ser enviados)

# 3-Organización de los directorios y explicación de estos
El proyecto tiene esta organización de directorios:
datos (Aquí están todos los datos a utilizar)
      datos_crudos (Aquí se almacena una copia de los datos originales para poder trabajar con ella)
            datos_proyecto_final
                  muestras.fasta
      datos_originales (Aquí se almacenan los datos originales con acceso restringido para evitar su edición)
            datos_proyecto_final
                  muestras.fasta con acceso restringido
      datos_procesados (Aquí se guardan los datos tras su interacción con el script)
            datos_organizados (Aquí irán los resultados finales, tras usar el segundo script "medidor_2.sh")
                  clasificación.txt
            filtrado (Aquí irán los datos tras usar el primer script "filtrar.sh")
                  muestras_filt.fasta
doc (Aquí están los pseudocódigos de cada script)
    pseudocodigo_1.txt
    pseudocodigo_2.txt
resultados (Los resultados finales. Estos han de ser movidos manualmente desde "datos_organizados")
    clasificación.txt
scripts (Aquí están los scripts a utilizar)
    filtrar.sh (Es el primer Script que se ha de utilizar. Su función es filtrar)
    medidor_2.sh (Es el segundo script que se ha de utilizar. Su función es organizar por tamaños)
variable (Aquí no hay nada)

# 4-Scripts
# 4.1-Script_1 "filtrar.sh"
# 4.1.1-Descripción/explicación del script_1
Este script procesa los archivos .fasta del directorio datos_crudos para seleccionar las secuencias que se encuentran identificadas mediante "PASS" y guardarlas con el sufijo *_filt.fasta.

# 4.1.2-Pseudocódigo del script_1
Bloque 1
      -Indicar mediante variables una ruta para la entrada (datos_proyecto_final) y otra para la salida (filtrado).
Bloque 2
      -Recorrer todos los archivos de la carpeta de entrada que esten en .fasta (*.fasta).
      -Quitarles la extension .fasta para quedarme unicamente con el nombre.
Bloque 3
      -Buscar dentro de los archivos las lineas con PASS y su linea de debajo (Ya que esta contiene la secuencia).
      -Quitar las lineas con guiones para limpiar el resultado.
      -Guardar lo que quede en la carpeta de salida añadiendo _filt.fasta al nombre.

# 4.2-Script_2 "medidor_2.sh"
# 4.2.1-Descripción/explicación del script_2
Este script procesa los archivos .fasta filtrados previamente y contabiliza sus secuencias para organizarlos según su cantidad (30000< Alta) (3000> Media >1000) (10000> Baja).

# 4.2.2-Pseudocódigo del script_2
Bloque 1
      -Indicar mediante variables una ruta para la entrada (filtrado), salida (datos_organizados) y otra para referirme al archivo final (clasificacion.txt).
Bloque 2
      -Crear una ruta de salida en caso de que haya errores (Salida). Me pareció buena idea ya que el script de filtrado me fallo.
      -Crear una especie de tabla o algo asi para ordenar los nombres y la calidad.
      -Usar el > una unica vez para evitar que se me mezclen datos y empezar con un archivo limpio.
Bloque 3
      -Hacer algo para evitar que en los nombres me aparezcan la ruta de cada .fasta (Ya me ha pasado antes).
      -Organizar los archivos según su cantidad de secuencias (Para esto usaremos if, elif y else).
      -Poner los datos obtenidos en la tabla de antes.
