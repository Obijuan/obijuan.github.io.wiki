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

# Referencias
* [Entorno de desarrolllo Mingw](http://www.mingw.org/)
