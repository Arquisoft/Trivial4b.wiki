# Extractor4b
Este programa extrae de un fichero de entrada (formato GIFT o XML) las preguntas y las almacena en la base de datos MongoDB, además de guardar la salida JSON en un fichero.
### Descarga del proyecto

* Version comprimida en zip ([zip](https://codeload.github.com/Arquisoft/Trivial4b/legacy.zip/master))
* Version comprimida en tar.gz ([tar.gz](https://codeload.github.com/Arquisoft/Trivial4b/legacy.tar.gz/master))

***

### Manual para usuarios
Para utilizar Extractor4b seguir estos pasos

1. Descargar el programa en formato jar en la seccion **Descargas**
2. Abrir una consola de comandos
  1. En Windows: Inicio > ejecutar > cmd.
  2. En Linux depende de la distribución.
3. Navegar usando cd hasta el directorio donde esté el .jar
4. Ejecutar el siguiente comando: `java -jar extractor.jar [INPUT_FILE] [INPUT_FILE_FORMAT] [OUTPUT_FILE]`

##### Explicacion de los parámetros:
* INPUT_FILE: Fichero de entrada con las preguntas en un formato admitido
* INPUT_FILE_FORMAT: Formato del fichero de entrada
* OUTPUT_FILE: Nombre del fichero donde se escribirá la salida en formato JSON

***

### Manual para desarrolladores
El proyecto utiliza Maven para el control de las dependencias, por lo que para importarlo en eclipse hay que seguir estos pasos.

1. Descargar el proyecto en alguno de los formatos de la sección **Descargas**
2. Descomprimir el archivo descargado en una carpeta cualquiera
3. Desde eclipse ir a **File > Import...**
4. En la lista que aparece, desplegar la opcion **Maven**, y seleccionar **Existing Maven Projects**. Click en **Next**.
5. En la siguiente pantalla seleccionar como **Root Directory** el directorio donde **se descomprimió** el proyecto. Click en **Next**.
6. Se detectarán los archivos **pom.xml** de los modulos. Click en **Finish**.

***

### Documentacion completa 
* Formato PDF ([PDF](http://arquisoft.github.io/Trivial4b/documentation/Trivial4b%20documentation.pdf))