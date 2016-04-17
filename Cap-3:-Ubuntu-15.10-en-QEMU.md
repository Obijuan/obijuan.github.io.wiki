![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-1.png)

# Introducción

En el desarrollo de algunas aplicaciones es muy útil **disponer de una máquina virtual con un linux "limpio"** rencién instalado, para hacer pruebas. En mi caso lo necesito para probar si los scripts de cross-compilación automática de los proyectos [libusb-cross-builder](https://github.com/FPGAwars/libusb-cross-builder) y [libftdi-cross-builder](https://github.com/FPGAwars/libftdi-cross-builder) funcionan correctamente en una máquina limpia

En este capítulo instalaremos una distribución **GNU/Linux/Ubuntu 15.10** (pero es válido para cualquier otra) en la máquina virtual de [QEMU](http://wiki.qemu.org) y la ejecutaremos

# Instalando y configurando QEMU

Seguiremos los mismos pasos descritos en el [Capítulo 1](https://github.com/Obijuan/obijuan.github.io/wiki/Cap-1:-Windows-en-QEmu), pero usando la imagen de **Ubuntu 15.10** en vez de windows. También usaremos un tamaño de disco de **10GB**, en vez de 40GB

# Instalando ubuntu 15.10 en QEMU

* **Descargar la imagen iso con ubuntu 15.10**: 

 Primero descargaremos la [Imagen iso the Ubuntu 15.10](http://www.ubuntu.com/download/desktop/thank-you?country=ES&version=15.10&architecture=amd64) (64-bits). Ese enlace puede cambiar con el tiempo. En el futuro se puede buscar directametne en la [página de Ubuntu](http://www.ubuntu.com/)

* **Crear el directorio machines/ubuntu** y entrar en él

```
cd machines
mkdir ubuntu
cd ubuntu
```
* **Crear un disco de 10GB**:
```
qemu-img create -f qcow2 disk-ubuntu-15.10-ini.qcow2 10G
```
El disco lo llamamos **disk-ubuntu-15.10-ini.qcow2** ya que contendrá un **ubuntu-15.10 limpito**

* **Mover la imagen iso al directorio machines/ubuntu**

En mi caso la iso descargada está en $HOME/Downloads:
```
$ mv $HOME/Downloads/ubuntu-15.10-desktop-amd64.iso .
```
* **Lanzar la máquina virtual y comenzar la instalación**:

En mi caso usaré 2GB de memoria (-m 2048), pero esto se puede ampliar (por ejemplo 4G: -4096). Lanzamos la máquina con este comando:
```
$ qemu-system-x86_64 -enable-kvm -m 2048 -vga std -cdrom ubuntu-15.10-desktop-amd64.iso -boot d disk-ubuntu-15.10-ini.qcow2
```

Aparecerá una pantalla como esta:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-2.png)

A los pocos segundo aparecerá esta otra, indicando que está arrancando **ubuntu 15.10:**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-3.png)

Primero aparece un menú para **seleccionar el idioma** y elegir entre la opción de ejecutar **ubuntu en modo live** o bien realizar la **instalación** directamente

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-4.png)

Pinchamos en **install ubuntu**. En la siguiente pantalla comprobamos que se cumplen todos los requisitos para su instalación: conexión a internet y que tenemos espacio disponible en el disco. Marcamos las dos casillas de verificación que nos aparecen

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-5.png)

Pinchamos en **Continue**. Ahora marcamos la primera opción de instalación: borrar el disco e instalar ubuntu

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-6.png)

Pinchamos en **install now**. Antes de realizar la instalación nos informa de las particiones que se van a crear en el disco

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-7.png)

Pinchamos en **Continue**. En la siguiente pantalla indicamos nuestra zona horaria:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-8.png)

Pinchamos en **Continue**. Ahora seleccionamos el teclado. Se pueden hacer pruebas escribiendo en el campo inferior, para comprobar que detecta el teclado correctamente:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-9.png)

Pinchamos en **Continue**. En esta pantalla creamos el nombre del usuario (yo uso smith para las máquinas virtuales), el nombre de la máquina y la clave:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-10.png)

Pinchamos en **Continue** y comienza la instalación:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-11.png)

Parte de los paquetes se los baja de internet:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-12.png)

Al finalizar nos aparece este mensaje:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-13.png)

Pinchamos en "Restart now". Cuando en la pantalla aparezca este mensaje:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-14.png)

Cerramos la ventana (equivalente a apagar la máquina)

# Arrancando ubuntu por primera vez

Arrancamos la máquina virtual con este comando:
```
qemu-system-x86_64 -enable-kvm -m 2048 -vga std -daemonize ~/machines/ubuntu/disk-ubuntu-15.10-ini.qcow2
```
Sin embargo, la **resolución** que se obtiene es de **800x600** sin posibilidad de aumentarla desde el configurador hardware. La solución es utilizar el **parámetro -vga qxl** en vez de -vga std. Se consigue una **resolución de 1024x768** con posibilidad de subirla desde el configurador

```
qemu-system-x86_64 -enable-kvm -m 2048 -vga qxl -daemonize ~/machines/ubuntu/disk-ubuntu-15.10-ini.qcow2
```

Al cabo de unos segundos aparece la **ventana de login**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-15.png)

y al entrar vemos el escritorio de ubuntu 15.10:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-16.png)

## Configurando la resolución de la pantalla

Para poner una resolución mayor, abrimos el menú de la **configuración del sistema** (System Settings), situado en la barra de la derecha

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-17.png)

Pinchamos en la opción **displays**. La resolución actual es de 1024 x 768

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-18.png)

Pinchamos en el botón de **resolution** y cambiamos a la nueva. Yo la he puesto en **1280 x 800**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-19.png)

Pinchamos en **apply**. Aparece una ventana de confirmación

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-20.png)

Seleccionamos "**Keep this configuration**" y cerramos la ventana de configuración

Abrimos una **terminal** (ctrl - alt T) y ejecutamos los comanos **uname -a** y **lsb_release -d**  para comprobar el kernel y la versión de linux que tenemos instalada

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-21.png)

## Cerrando la máquina virtual

Para salir de la máquina virtual no podemos cerrar la ventana sin más, sino que lo tenemos que hacer como si se tratara de un ordenador real. Seleccionamos la opción de **shut-down** en el menú de la derecha de la barra superior:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-ubuntu-15.10/images/qemu-ubuntu-15.10-22.png)

La máquina virtual se cerrará sola

# Haciendo pruebas

Para **mantener siempre la imagen inicial limpia**, la copiamos a un disco nuevo, **disk.qcow2**, que será nuestro disco de trabajo. Hacemos:

```
cp disk-ubuntu-15.10-ini.qcow2 disk.qcow2
```

Ahora lanzamos **la máquina virtual con el nuevo disco** y ya podemos trabajar

```
qemu-system-x86_64 -enable-kvm -m 2048 -vga qxl -daemonize ~/machines/ubuntu/disk.qcow2
```

Cuando necesitemos hacer nuevas pruebas partiendo de cero, repetimos este proceso: copiamos el disco inicial a uno de trabajo y lanzamos la máquina sobre ese disco

# Instalando Ubuntu de 32 bits

# Notas
Hay un bug en la ejecución de imágenes de **linux de 32 bits**. Para que funcionen bien hay que poner **-cpu host** : 
```
qemu-system-x86_64 -enable-kvm -cpu host -m 2048 -vga qxl -daemonize ~/machines/ubuntu/disk-ubuntu-15.10-32.qcow2
```

# Links

* http://www.linux-kvm.org/page/SPICE

# Autor

* Juan González Gómez (Obijuan)

# Licencia

Licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)


