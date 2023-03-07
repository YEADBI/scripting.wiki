# Taller Bash Scripting
## Buscar Archivos .sh
1.  Busca en la carpeta deseada los archivo *.sh , guarda el resultado en un archivo y en el mismo comando imprimir en consola el archivo de salida.
 
```
# Ayuda
    # Forma de ejecutar la bash >>>> ./Buscar.sh  [Rurta]  
    # Ejemplo   >>>>> ./Buscar.sh  /mnt/c/DevOps/Taller
```

_**Ejecución:**_

```bash
# Ejecución
    Ubuntu:~$ ./Buscar.sh  /mnt/c/DevOps/Taller
```

_**Resultado:**_

```bash
    Ubuntu:~$ ./Buscar.sh  /mnt/c/DevOps/Taller
    1  Buscar.sh
    2  Crear-arch.sh
    3  Delate-arch.sh
    4  Menu-Taller2.sh
    5  Rename-arch.sh
```
## Crear Archivos
2.  Cree una lista de archivos separados por enter, el script  ./Crear-arch.sh lee la  lista de entrada y crea los archivos en un directorio específico, después lista los archivos creados y guarda el resultado en un archivo salida.out que se imprime en consola enumerando la lista de archivos creados.

```
# Ayuda
    # Forma de ejecutar la bash >>>> ./Crear-arch.sh  [Rurta/archivo.in]  [Rurta(destino)]  
    # Ejemplo   >>>>> ./Crear-arch.sh  /mnt/c/DevOps/Taller/entrada.in  /mnt/c/DevOps/Taller/file_salida 
```
_**Donde:**_
* **archivo.in:** Nombre del archivo y extensión (lista de archivos a crear).
```
# Contenido del archivo entrada.in
Archivo1.txt
Archivo_2.txt
Archivo3.txt
Archivo_4.txt
Archivo5.txt
Archivo_6.txt
```
* **[Rurta/archivo.in]**: Es directorio que contiene la lista de archivos a crear.
* **[Rurta(destino)]:** Directorio donde se crean los archivos (ruta destino).

_**Ejecución:**_

```bash
# Ejecución
    Ubuntu:~$ ./Crear-arch.sh  /mnt/c/DevOps/Taller/entrada.in  /mnt/c/DevOps/Taller/file_salida 
```

A continuación los puntos del taller 2:

Crear un script Shell con un menú que me permita:

1.Cambiar nombre Servidor
2.Cambiar Partición Discos
3.Cambiar IP Servidor
4.Cambiar tabla de Host
5.Agregar Permisos de Firewall
6.Editar DNS Server
7.Configurar proxy

_**Resultado:**_

```bash
    Ubuntu:~$ ./Crear-arch.sh  /mnt/c/DevOps/Taller/entrada.in  /mnt/c/DevOps/Taller/file_salida 
     1  Archivo1.txt
     2  Archivo_2.txt
     3  Archivo3.txt
     4  Archivo_4.txt
     5  Archivo5.txt
     6  Archivo_6.txt
```

## Eliminar
3.  Lee la lista de entrada y utiliza un patrón para borrar solo los archivos que cumplen son esa condición, en este caso el patrón de buseca es [ _ ], el resultado se guarda en un archivo salida.out e imprime re resultado.

```
# Ayuda
    # Forma de ejecutar la bash >>>> ./Delete-arch  [Rurta/archivo.in]  [Rurta(destino)]  
    # Ejemplo   >>>>> ./Delete-arch  /mnt/c/DevOps/Taller/entrada.in  /mnt/c/DevOps/Taller/file_salida  
```
_**Donde:**_

* **archivo.in:** Nombre del archivo y extensión (lista de archivos).
```
# Contenido del archivo entrada.in
Archivo1.txt
Archivo_2.txt
Archivo3.txt
Archivo_4.txt
Archivo5.txt
Archivo_6.txt
```
* **[Rurta/archivo.in]**: Es directorio que contiene la lista de archivos.
* **[Rurta(destino)]:** Directorio donde se eliminara los archivos de acuerdo a un patrón de búsqueda (ruta destino).

_**Ejecución:**_

```sh
# Ejecución
    Ubuntu:~$ ./Delete-arch  /mnt/c/DevOps/Taller/entrada.in  /mnt/c/DevOps/Taller/file_salida 
```
_Al ejecutar ./Delete-arch se **elimina** del folder **/file_salida** los archivos que cumplen con el patrón de búsqueda_

| entrada.in      | Acción          |
| :------------   | :------------   |
| Archivo1.txt    |                 |
|**Archivo_2.txt**| Eliminar        |
| Archivo3.txt    |                 |
|**Archivo_4.txt**| Eliminar        |
| Archivo5.txt    |                 |
|**Archivo_6.txt**| Eliminar        |

_**Ejecución:**_

```bash
# Ejecución
    UbunTu:~$ ./Delete-arch.sh  /mnt/c/DevOps/Taller/entrada.in  /mnt/c/DevOps/Taller/file_salida 
```

_**Resultado:**_

```bash
    Ubuntu:~$ ./Delete.sh  /mnt/c/DevOps/Taller/entrada.in  /mnt/c/DevOps/Taller/file_salida 
     1  Archivo1.txt
     2  Archivo3.txt
     3  Archivo5.txt
```
## Renombrar
4.  Del listado anterior se renombran los archivos agregándole al final -mv.txt, el resultado se lista e imprime en consola 

```
#Ayuda     
    # Forma de ejecutar la bash >>>> ./Rename-arch  [Rurta/salida_out.txt]  [Rurta(destino)]  
    # Ejemplo   >>>>> ./Rename-arch  /mnt/c/DevOps/Taller/file_salida/salida_out.txt  /mnt/c/DevOps/Taller/file_salida 
```
_**Ejecución:**_

```sh
# Ejecución
    Ubuntu:~$ ./Rename-arch  /mnt/c/DevOps/Taller/file_salida/salida_out.txt  /mnt/c/DevOps/Taller/file_salida
```

_**Resultado:**_

```bash
    Ubuntu:~$ ./Rename-arch  /mnt/c/DevOps/Taller/file_salida/salida_out.txt  /mnt/c/DevOps/Taller/file_salida
     1  Archivo1-mv.txt
     2  Archivo3-mv.txt
     3  Archivo5-mv.txt
```



