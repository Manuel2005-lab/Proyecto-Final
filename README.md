# 1-Descripción general del Proyecto-Final
Proyecto de bioinformática para procesar automáticamente una serie de muestras y bajo unos criterios de calidad poner que secuencias son aptas para determinar la calidad de cada muestra. Los scripts solo funcionan si las secuencias son de una única línea y si están marcados con PASS los que se buscan filtrar

# 2-Organización de los directorios y explicación de estos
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

# 3-Scripts
# 3.1-Script_1 "filtrar.sh"
# 3.1.1-Descripción/explicación del script_1
Este script procesa los archivos .fasta del directorio datos_crudos para seleccionar las secuencias que se encuentran identificadas mediante "PASS" y guardarlas con el sufijo *_filt.fasta
# 3.1.2-Pseudocódigo del script_1

# 3.2-Script_2 "medidor_2.sh"
# 3.2.1-Descripción/explicación del script_2
Este script procesa los archivos .fasta filtrados previamente y contabiliza sus secuencias para organizarlos según su cantidad (30000< Grande) (3000> Mediano >1000) (10000> Pequeño)
# 3.2.2-Pseudocódigo del script_2
