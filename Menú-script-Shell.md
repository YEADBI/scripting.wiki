Este script Shell permite:
```bash
    - --------------------------------- -
    -  1. Cambiar nombre del Servidor   -
    - --------------------------------- -
    -  2. Cambiar Partición Discos      -
    - --------------------------------- -
    -  3. Cambiar IP Servidor           -
    - --------------------------------- -
    -  4. Editar tabla Host             -
    - --------------------------------- -
    -  5. Agregar Permisos de Firewall  -
    - --------------------------------- -
    -  6. Editar DNS Server             -
    - --------------------------------- -
    -  7. Configurar proxy              -
    - --------------------------------- -
    -  8. Instalar Docker               -
    - --------------------------------- -
    -  E. Exit                          -
    - --------------------------------- -
```

_**Ejecución:**_

```
# Ayuda
    # Forma de ejecutar la bash >>>> ./Menu.sh   
```
```bash
# Ejecución
    Ubuntu:~$ ./Menu.sh
```
### 1. Cambiar nombre del Servidor
Ejemplo: Al seleccionar esta opción se modifica el nombre del servidor de **J1Q7MLR7** a **Ubuntu**:

_**Resultado:**_

```bash
Ubuntu:~$ ./Menu.sh
----------------------------------------------------------------------------------------
   Nombre Server Actual                :[J1Q7MLR7]
>> Digite el NUEVO nombre del Servidor : Ubuntu
----------------------------------------------------------------------------------------
Verifique la variable [ preserve_hostname:  true ] en el archivo /etc/cloud/cloud.cfg
--------------------------------------------------------------------------------------
```
_**Nombre actual del servidor Ubuntu**_
```bash
>> Resultado /etc/cloud/cloud.cfg: [ >> preserve_hostname: true << ]
>> Nombre del Server Actual: [Ubuntu]

----- Fin del Script -----------------------------------------------------------
Presione la tecla [Enter] para continuar...
```

### 2. Cambiar Partición Discos
```bash
   echo ": Listado de particiones del servidor"
   echo "---------------------------------------------------------------------------------------"
   df -h
   echo "---------------------------------------------------------------------------------------"
   sudo fdisk -l
            
   echo -e "\n----------------------------------------------------------------------------------------"
   echo " 2: Digite Nombre de Carpeta Ejemplo :[ /DevOps ] "
   read -p ">> Crear la Carpeta  : " NameDir
            
   sudo mkdir -p $NameDir
   udo chown -R $user:$user $NameDir
   ls -ltr $NameDir
   
   echo -e "\n----------------------------------------------------------------------------------------"
   echo -e "\n-Paso 4: Agregar Particion al Inicio del servidor en la ultima linea del archivo."
   echo "Estructura Ejemplo: [ /dev/sda9     $NameDir ext4 defaults 0       0 ]"
   read -p "Presione la tecla [Enter] para continuar..." readEnterKey
   
   sudo nano /etc/fstab
        read -p "Paso 5: Deseas Reiniciar el servidor (y/n)? " fsta
            if [[ $fsta =~ ^[Yy]$ ]]
                then
                    sudo reboot
                fi

    echo -e "\n----- Fin del Script -----------------------------------------------------------"
    read -p "Presione la tecla [Enter] para continuar..." readEnterKey
```

### 3. Cambiar IP Servidor
```bash
---------------------------------------------------------------------------------------------------

Para modificarla IP del Servidor con el editor nano tenga en cuenta:

   1) Para guardar  los cambios use la combinación de teclas [Ctrl + O] y luego [Enter]
   2) Para salir del editor nano use la combinación de teclas [Ctrl + X]

---------------------------------------------------------------------------------------------------
Presione la tecla [Enter] para continuar...
---------------------------------------------------------------------------------------------------
 Ejemplo de /etc/netplan/50-cloud-init.yaml
 network: 
     ethernets:
         enp0s3:
             addresses: [192.168.137.3/22]
            gateway4: 192.168.137.100
             nameservers:
                 addresses:
                 - 192.168.137.100
                 - 8.8.8.8"
     version: 2

----------------------------------------------------------------------------------------
```

### 4. Editar tabla Host

```bash
---------------------------------------------------------------------------------------------------
Sugerencia: No modifique la configuración por defecto.
Ejemplo:

# Agregue configuración Adicional

 92.168.56.101  www.miproyecto.dev
 27.0.0.1  proyecto.example.com
---------------------------------------------------------------------------------------------------
Presione la tecla [Enter] para continuar...
---------------------------------------------------------------------------------------------------

Para modificar la Tabla Host con el editor nano tenga en cuentas:

        1) Para guardar  los cambios use la combinación de teclas [Ctrl + O] y luego [Enter]
        2) Para salir del editor nano use la combinación de teclas [Ctrl + X]

---------------------------------------------------------------------------------------------------
----------------------------- Fin del Script ------------------------------------------------------
Presione la tecla [Enter] para continuar...
```

### 5. Agregar Permisos de Firewall
Esta opción contiene un submenú, seleccione la operación que desea realizar y siga las intrusiones indicadas por la Shell.

```bash
- ------------------------------------ -
- 1. Habilitar el Firewall             -
- ------------------------------------ -
- 2. Ver estado del Firewall           -
- ------------------------------------ -
- 3. Habilitar puerto TCP              -
- ------------------------------------ -
- 4. Habilitar puerto UDP              -
- ------------------------------------ -
- 5. Habilitar rango puerto TCP        -
- ------------------------------------ -
- 6. Habilitar rango puerto UDP        -
- ------------------------------------ -
- 7. Probar [netstat]                  -
- ------------------------------------ -
- 8. Probar con [curl]                 -
- ------------------------------------ -
```

### 6. Editar DNS Server
Esta opción contiene un submenú, seleccione la operación que desea realizar y siga las intrusiones indicadas por la Shell.

```bash
- ------------------------------------ -
- 1. Habilitar servicio DNS            -
- ------------------------------------ -
- 2. Deshabilitar servicio DNS         -
- ------------------------------------ -
- 3. Estado del servicio DNS           -
- ------------------------------------ -
- 4. Reiniciar servicio DNS            -
- ------------------------------------ -
- 5. Editar servicio DNS               -
- ------------------------------------ -
```

### 7. Configurar proxy

```bash
    ---------------------------------------------------------------------------------------------------

        Podrá modificar el proxy, al editar el archivo entorno de ejecución inicial [.bashrc].
        Esta opción le permite crear y editar las variables de entorno para la configuración de proxi
        en el perfil del usuario.

    ---------------------------------------------------------------------------------------------------
Presione la tecla [Enter] para continuar...

        Ubiquese en la parte inferior del archivo [.bashrc] y agregue la sección para
        configurar el Proxy, si esta sección ya existe solo edite los parámetros:

    ---------------------------------------------------------------------------------------------------
Presione la tecla [Enter] para continuar...

        Ejemplo:
        ####################### CONFIGURACION DE PROXY ######################
        HTTP_PROXY="10..236.50.83:8080"
        HTTPS_PROXY="10..236.50.83:8080"
        FTP_PROXY=" 10..236.50.83:8080 "
        NO_PROXY="localhost, 127.0.0.1 "

    ---------------------------------------------------------------------------------------------------

        1) Para guardar  los cambios use la combinación de teclas [Ctrl + O] y luego [Enter]
        2) Para salir del editor nano use la combinación de teclas [Ctrl + X]

    ---------------------------------------------------------------------------------------------------
----------------------------- Fin del Script --------------------------------------------------------
Presione la tecla [Enter] para continuar...
```
