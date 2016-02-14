# Introducción
Para desarrollar **software libre multiplataforma** es muy útil disponer de una **máquina virtual** Windows donde poder hacer pruebas y solucionar errores de portabilidad. También es muy útil para aprender sobre cómo realizar compilación cruzada desde Linux a windows

[QEMU](http://wiki.qemu.org) es una **máquina virtual libre** (licencia GPL) que nos permite probar diferentes sistemas operativos de forma segura, sin que podamos romper nada

# Instalando y configurando QEMU

Estas instrucciones las estoy ejecutando desde un ordenador GNU/Linux con **Ubuntu 15.10**:

```bash
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 15.10
Release:	15.10
Codename:	wily
```

con este **kernel**:

```bash
$ uname -a
Linux dagobah 4.2.0-27-generic #32-Ubuntu SMP 
Fri Jan 22 04:49:08 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux
```
Para realizar la instalación hay que seguir los siguientes paso:

* **Instalar qemu**:
    ```
$ sudo apt-get install qemu
    ```

* **Crear un disco virtual de 40GB**:

    En nuestro home creamos el directorio **machines/windows** y entramos en él:
    ```
mkdir machines
cd machines/
mkdir windows
cd windows/
    ```

    Ahora creamos un disco de **40G**, de tipo **qcow2** que tiene un tamaño dinámico y crece según vayamos añadiendo cosas

    ```
$ qemu-img create -f qcow2 disk.qcow2 40G
Formatting 'disk.qcow2', fmt=qcow2 size=42949672960 encryption=off 
cluster_size=65536 lazy_refcounts=off refcount_bits=16
    ```

    A partir de ahora **~/machines/windows** será nuestro **directorio de trabajo**

* **Cargar el modulo KVM** para que vaya más rápido:
    ```bash
$ sudo modprobe kvm_intel
    ```
    Podemos comprobar si ya está cargado con:

    ```bash
$ lsmod | grep kvm
kvm_intel             167936  0
kvm                   512000  1 kvm_intel
    ```

    Para hacer que se **cargue al arrancar** el ordenador, editamos el fichero **/etc/modprobe.d/kvm.conf**:
    ```bash
$ sudo gedit /etc/modprobe.d/kvm.conf
    ```

    y añadimos el módulo:
    ```
kvm_intel
    ```

**¡Nuestra máquina virtual está lista!**

# Instalando Windows 7 en QEMU

* **Copiar la imagen ISO con Windows 7 al directorio de trabajo** ~/machines/windows

    Cambiarle el nombre a **install.iso**

* **Lanzar la máquina virtual**:
   ```
$ qemu-system-x86_64 -enable-kvm -m 4096 -cdrom install.iso -boot d disk.qcow2
   ```
   El parámetro **-m 4096** indica que usaremos **4GB** de memoria RAM

   Comenzará a ejecutarse la instalación de Windows 7:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-1.png)

   Al cabo de unos segundos nos aparecerá esta ventana para seleccionar el idioma y el pais. Yo siempre me instalo los SO en inglés:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-2.png)

   En la imagen ISO de instalación están todos los tipos de windows 7 para instalar. Seleccionamos (por ejemplo) la versión **Home Premium** para 64 bits:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-3.png)

   En la siguiente pantalla seleccionamos la **instalación custom**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-4.png)

   Y a continuación directamente le damos a **next**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-5.png)

   La instalación comienza. Tardará unos minutos:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-6.png)

   Al completar la instalación nos pedirá el **nombre del usuario**. Ponemos el que queramos, por ejemplo **smith**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-7.png)

   y no pondremos **ningún passowrd**, ya que este windows lo usaremos para hacer pruebas de desarrollo en una máquina virtual, por lo que le damos a **next**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-8.png)

   En la siguiente pantalla le damos directamente a **next** (yo estoy usando una imagen iso legal, bajada de la web oficial de Microsoft, que ya viene activada)

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-9.png)

   Pinchamos el "**ask me later**", para que no nos de la brasa:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-10.png)

   Establecemos el **huso horario** y la hora:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-11.png)

   Seleccionamos "**home network**":

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-12.png)

   Comienza a **configurarse el escritorio**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-13.png)

   y finalmente **ya tenemos el windows 7 listo**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-14.png)

   Para terminar **lo cerramos** como si se tratase de un ordenador real. Desde el menú principal pinchamos en **shutdown**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-15.png)

   **Comienza a cerrarse** y al cabo de unos segundos se cierra también la ventana de QEMU:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-16.png)

# Arrancando Windows 7

Para **lanzar la máquina virtual** con windows 7 ya instalado, ejecutamos el siguiente comando:
```
$ qemu-system-x86_64 -enable-kvm -m 4096 -vga std -daemonize ~/machines/windows/disk.qcow2
```
Para que el proceso sea más rápido, es mejor crear un script llamado **windows.sh** que ejecute el comando entero

Al lanzar el script se nos abrirá la **máquina virtual con Windows 7**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-start-1.png)

# Configurando Windows 7

## Configurando la resolución de la pantalla

Abrimos el **menú principal** y escribimos "**resolution**". Pinchamos en la primera opción, que dice "**adjust screen resolution**"

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-configuration-1.png)

Nos aparece la ventana que nos permite **cambiar la resolución**. Por defecto está en 800x600:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-configuration-2.png)

Pinchamos en **Resolution** y establecemos la resolución que queramos (yo usaré **1280 x 720**)

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-configuration-3.png)

Pinchamos en **ok** y luego en **Keep changes**. Ahora la ventana de QEMU será más grande:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-configuration-4.png)

# Instalando Firefox (opcional)
Instalaremos el **navegador Firefox**, que es libre. En mi naturaleza está el usar todas las herramientas libres que sean posibles, no lo puedo evitar ;-)

Abrimos el **internet explorer** y ponemos firefox en el buscador. Pinchamos en el enlace ([Firefox](https://www.mozilla.org/es-ES/firefox/new/))

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-firefox-1.png)

Pinchamos en el **botón de descarga**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-firefox-2.png)

Y luego pinchamos en **instalar**. Comienza la descarga e instalación:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-firefox-3.png)

Indicamos que **no queremos importar nada** de Internet explorer:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-firefox-4.png)

Se habrá creado un **enlace en el escritorio**. Cerramos el IE y abrimos el **Firefox**:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-install-firefox-5.png)

**¡Ya estamos listos para navegar!**

# Acceso a la línea de comandos

La **línea de comandos** la utilizaremos mucho para compilar y hacer pruebas. Las instrucciones para ejecutarla y configurarla son las siguientes:

* Acceder al **menú principal** y escribir **cmd** en la línea de búsqueda:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-cmd-1.png)

* **Arrancar la línea de comandos**. Pinchar en la primera opción: cmd. Aparecerá la línea de comandos, que se abre en nuestro directorio de trabajo (home): ** c:\home\smith**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-cmd-2.png)

* **Anclar la línea de comandos a la barra inferior**. Para ello pinchamos con el botón derecho sobre el icono de la linea de comandos en la barra inferior y le damos a la opción "**pin this program to taskbar**"

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-cmd-3.png)

* **Cambiar el tipo de letra**. La letra por defecto de la línea de comandos es un poco fea. Para cambiarla, pulsar con el botón derecho sobre la propia línea de comandos y elegir la opción "**properties**"

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-cmd-4.png)

   Aparecerá el menú con el tipo de letra actual y su tamaño:

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-cmd-5.png)

   Seleccionamos la letra "**Lucida Console**" y **tamaño 14**. Le damos al ok

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-cmd-6.png)

* **¡¡Ya tenemos la consola lista!!**

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/qemu-windows7/images/qemu-windows7-cmd-7.png)

# Authors
* Juan González (Obijuan)  

# License
![](https://github.com/Obijuan/platformio-simplez/raw/master/doc/images/bq-logo-cc-sa-small-150px.png)

Licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)


# Referencias
* [Guide to running Linux in qemu](https://www.reddit.com/r/archlinux/comments/1fg3y9/guide_to_running_windows_7_in_qemu/). Estupendo documento en inglés, en el que me he basado para hacer la guía de instalación de QEMU **¡Gracias!**

* [QEMU](http://wiki.qemu.org). Máquina virtual libre
