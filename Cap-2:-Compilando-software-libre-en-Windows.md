# Introducción

Una de las **ventajas del software libre** es que lo podemos hacer **multiplataforma**. Al estar disponibles las fuentes, las podemos compilar para **cualquier plataforma**

En este capítulo **instalaremos el entorno libre** [MinGW](http://www.mingw.org/) para compilar aplicaciones en Windows. También instalaremos el **cliente de git** y como ejemplo compilaremos la [biblioteca libusb](https://github.com/libusb/libusb), necesaria para compilar las herramientas icestorm para trabajar con FPGAs

# Instalación del entorno libre MinGW

[MinGW](http://www.mingw.org/) es un **entorno de desarrollo libre para windows**, basado en las herramientas de GNU: gcc, bintuils, flex, yacc, etc. La instalamos siguiendo los **siguientes pasos**:

* **Entrar en la web de** [MinGW](http://www.mingw.org/) y pinchar en el botón superior derecho de "**Download installer**"

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-1.png)

* **Descargar el instalador**. Pinchar en el botón de **guardar archivo**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-2.png)

* **Ejecutar el instalador**. Darle a la flecha de descargas de Firefox y pinchar en el archivo bajado: **mingw-get-setup.exe**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-3.png)

   Darle al botón de **Run** para ejecutarlo

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-4.png)

* **Hacer la instalación**: Darle al botón de **install** 

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-5.png)

   En la siguiente pantalla pinchamos en **Continue** 

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-6.png)

   Comienzan a bajarse e instalarse los diferentes paquetes. Al cabo de unos minutos la **instalación finaliza** y pinchamos nuevamente en **Continue**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-7.png)

   Cerramos el navegador. En el escritorio veremos el enlace directo al **instalador de paquetes**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-8.png)

# Instalación de las herramientas de desarrollo

Ejecutar el **MinGW** installation manager mediante el atajo del escritorio:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-9.png)

Seleccionar **MinGW Base Systema** en el árbol de la izquierda y el paquete **mingw32-base** en la derecha

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-10.png)

Pulsar con el botón derecho y marcar la opción "**mark for installation**"

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-11.png)

Varios paquetes se seleccionarán automáticamente

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-12.png)

Seleccionar un poco más abajo el paquete **mingw32-gcc-g++**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-13.png)

**Seleecionar más paquetes**: MinGW-autotools/mingw32-autotools, mingw32-autoconf, mingw32-automake, Msys/msys-developer-tools. Por último pinchar en la opción **Installation/Apply changes**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-14.png)

Se empezarán a **instalar todos los paquetes**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-15.png)

Al cabo de unos minutos ya estarán todos instalados. Pinchamos en el **botón de close**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-16.png)

# Configuración

Antes de empezar a compilar hay que **configurar el PATH**, para incluir el acceso a las nuevas herramientas instaladas y crear un **acceso directo a la consola msys**, que es la que utilizaremos para compilar

## Variable de entorno PATH

Para modificar las variables de entorno en Windows abrimos el menú principal y escribimos "env" en la entrada de búsqueda inferior

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-17.png)

Pinchamos en la segunda opción que aparece: "**Edit de System environment variables**"

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-18.png)

Se nos abre el panel de **configuración del sistema**, en la pestaña avanzado. Pinchamos en el botón que dice "**Environment variables**"

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-19.png)

Se nos abre la ventana de las **variables de entorno**. Seleccionamos **PATH** y pinchamos en **edit**. 

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-20.png)

En el valor de la variable, nos vamos al final e introducimos el path donde se encuentran los binarios de mingw, que es:  **C:\MinGW\bin** . No olvidar poner el caracter ";" como separador con el resto de directorios

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-21.png)

Por último **abrimos la línea de comandos** y comprobamos que el **compilador gcc** está instalado y accesible desde path. Para ello tecleamos "**gcc --version**"

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-22.png)

**¡Las herramientas Mingw están configuradas!**. Durante nuestras compilaciones es muy normal tener que instalar más paquetes. El proceso es el mismo que el que se ha descrito aquí: se seleccionan los paquetes a instalar y se aplican los cambios

## Consola msys

**Mingw** incluye una consola propio, **msys**, con estilo Unix/Linux, que nos facilita las cosas a la hora de compilar. Para tener acceso a ella creamos un **acceso directo desde el escritorio**. Para ello abrimos el navegador de ficheros y nos vamos al directorio c:\MinGW\msys\1.0\ Seleccionamos el archivo msys (.bat) y creamos el enlace directo dándole al botón derecho/enviar al escritorio

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-23.png)

Cerramos el navegador de archivos. Podemos ver nuestro **nuevo enlace en el escritorio**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-24.png)

Lanzamos la **consola msys** para comprobar que funciona correctamente

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-25.png)

Comprobamos que el **gcc está accesible**, ejecutando **gcc --version** :

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-mingw-26.png)

**¡ya tenemos las herramientas configuradas!**

**NOTA**: El "home" de la consola msys se encuentra físicamente en **C:\MinGW\msys\1.0\home\smith**

# Instalación de git

TODO

[Instalando GIT](https://git-scm.com/book/es/v1/Empezando-Instalando-Git)

# Biblioteca libusb

TODO

[Libusb: Página principal](http://libusb.info/)  
[Libusb en github](https://github.com/libusb/libusb)
```
git clone https://github.com/libusb/libusb.git
cd libusb
./autogen.sh
make
```

Sale este mensaje de error:

```
os/windows_nt_common.c: In function 'windows_error_str':
os/windows_nt_common.c:91:30: error: 'FACILITY_SETUPAPI' undeclared (first use in this function)
error_code = 0x80000000 | (FACILITY_SETUPAPI << 16) | (error_code & 0X00000FFFF);
```

Se arregla fácilmente escribiendo esta línea:

```
#define FACILITY_SETUPAPI 15
```
En la línea 35 del fichero os/windows_nt_common.c

Al terminar, se habrán generado las siguientes bibliotecas:
```
libusb/libusb-1.0.lo
libusb/libusb-1.0.la
libusb/libusb-1.0.dll
```

make install



# Referencias
* [Entorno de desarrolllo Mingw](http://www.mingw.org/)
* [Instalando GIT](https://git-scm.com/book/es/v1/Empezando-Instalando-Git)
* [Libusb en github](https://github.com/libusb/libusb)
