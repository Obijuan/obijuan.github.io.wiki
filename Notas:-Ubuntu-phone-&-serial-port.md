**Objetivo**: Tener acceso al puerto serie (chip ftdi serial) desde el ubuntu phone. Poder enviar información serie a la tarjeta ZUM o icezum, así como recibir de ellos

## Paso 1: Localizar drivers cargados en el kernel (ubuntu laptop)

En el pc, cuando no está la zum conectada se obtiene esto:

```
$ lsmod | grep ftdi


```

Al conectar la zum:

```
$ lsmod | grep ftdi
ftdi_sio               53248  0
usbserial              53248  1 ftdi_sio
```

Ya tenemos localizados los 2 drivers necesarios:  **usbserial** y **ftdi_sio**

Buscando en [ubuntu packages](http://packages.ubuntu.com/), nos encontramos con que los ficheros: **/lib/modules/4.2.0-16-generic/kernel/drivers/usb/serial/ftdi_sio.ko** y **/lib/modules/4.2.0-16-generic/kernel/drivers/usb/serial/usbserial.ko** se encuentra en el paquete [linux-image-extra-4.2.0-16-generic](http://packages.ubuntu.com/wily/linux-image-extra-4.2.0-16-generic)

Al realizar lo mismo en un ubuntu phone, no aparecen estos drivers:

```
phablet@ubuntu-phablet:~$ lsmod
Module                  Size  Used by
phablet@ubuntu-phablet:~$
```

Al conectar la zum sigue sin aparecer nada. Si ejecutamos el comando **dmesg**, aparece esto al final:

```
phablet@ubuntu-phablet:~$ sudo dmesg
[...]
[42595.895635] [USBPHY]slew calibration:FM_OUT =328,x=4195,value=4
[42596.484460] usb 1-1: new full-speed USB device number 4 using musb-hdrc
```
## Paso 2: Cross-compilar kernel ubuntu phone

Las **fuentes del kernel** del **ubuntu-phone** están en este repo: [Aquaris-E4.5 Ubuntu](https://github.com/bq/aquaris-E4.5/tree/aquaris-E4.5-ubuntu-master)

Los ficheros de los módulos están localizados:
* [ftdi_sio.c](https://github.com/bq/aquaris-E4.5/blob/aquaris-E4.5-ubuntu-master/kernel/drivers/usb/serial/ftdi_sio.c) 
* [usb-serial.c](https://github.com/bq/aquaris-E4.5/blob/aquaris-E4.5-ubuntu-master/kernel/drivers/usb/serial/usb-serial.c)

Dudas:
* ¿Cómo se configura para que se incluyan esos módulos?

Inicialmente vamos a probar una compilación del repo tal cual, a ver qué pasa. Seguimos las instrucciones del Readme:

* Instalar dependencias:

```
$ sudo apt-get install gcc-arm-linux-androideabi abootimg
```

* Clonar repo:
```
$ git clone https://github.com/bq/aquaris-E4.5.git
```

* Entrar y cambiar a la rama de ubuntu:

```
$ cd aquaris-E4.5/
$ git checkout aquaris-E4.5-ubuntu-master
```

* Build the kernel:

```
$ ./makeMtk -t krillin n k
```

Si todo va bien se obtendrá un mensaje final como este:

```
[...]
  OBJCOPY arch/arm/boot/zImage
  Kernel: arch/arm/boot/zImage is ready
**** Successfully built kernel ****
**** Generate download images ****
Checking memory usage DONE!
                    ==> [OK]    2016/03/28 12:21:01
```

* Crear la imagen para flashearla:

```
$ cd testboot
$ ./mkbootimg.sh krillin
reading config file bootimg.cfg
reading kernel from ../out/target/product/krillin/kernel_krillin.bin
reading ramdisk from initrd.img
Writing Boot Image boot.img
```

* Flashear la imagen:

Arrancar en el modo fast-boot y ejecutar el comando:

```
$ fastboot flash boot boot.img
< waiting for device >
sending 'boot' (10006 KB)...
OKAY [  0.360s]
writing 'boot'...
OKAY [  1.042s]
finished. total time: 1.402s
```

* Arrancar:

Al arrancar y abrir una terminal tenemos:

```
phablet@ubuntu-phablet:~$ uname -a
Linux ubuntu-phablet 3.4.67 #1 SMP PREEMPT Mon Mar 28 12:20:45 CEST 2016 1.2.1_20140721-1138 armv7l armv7l armv7l GNU/Linux
phablet@ubuntu-phablet:~$
```

Es la fecha y hora de la generación de la imagen del kernel. ¡Se nos ha compilado y grabado el kernel! :-)

## Paso 3: Configurar drivers del puerto serie en kernel

objetivo: Activar estas opciones en el fichero de configuración:

USB_SERIAL_FTDI_SIO  
USB_SERIAL  

Donde??

Para saberlo, vamos a seguir la pista a un driver que se haya compilado.  Elegimos otg, que está dentro de usb. Los ficheros .o compilados se encuentran en este enlace: **aquaris-E4.5/out/target/product/krillin/obj/KERNEL_OBJ/drivers/usb/otg**. Elegimos el otg.o, cuyas fuentes están aquí: https://github.com/bq/aquaris-E4.5/tree/aquaris-E4.5/kernel/drivers/usb/otg 

Mirando en el Makefile de ese directorio, vemos esto en la línea 9:

```
obj-$(CONFIG_USB_OTG_UTILS)	+= otg.o
```

Es decir, que sólo se genera el fichero otg.o si la etiqueta CONFIG_USB_OTG_UTILS está puesta a y.
Vamos a ver dónde se define esta etiqueta

```
obijuan@bq-dagobah ~/development/aquaris-E4.5
$ grep -R CONFIG_USB_OTG_UTILS * > test.txt
```

Y entre toda la información encontramos estas líneas:

```
mediatek/config/mt6582/autoconfig/kconfig/platform:CONFIG_USB_OTG_UTILS=y
mediatek/config/krillin/autoconfig/kconfig/project:CONFIG_USB_OTG_UTILS=y
```
Parece claro. Hay que modificar el fichero project de krilling.

https://github.com/bq/aquaris-E4.5/blob/aquaris-E4.5-ubuntu-master/mediatek/config/krillin/autoconfig/kconfig/project

En la línea 1725 añado esto:
```
#
# USB port drivers
#
CONFIG_USB_SERIAL=y
CONFIG_USB_SERIAL_FTDI_SIO=y
```

Sin embargo, al compilar se produce este error:

```
USB Serial Converter support (USB_SERIAL) [Y/n/m/?] y
  USB Serial Console device support (USB_SERIAL_CONSOLE) [N/y/?] (NEW) aborted!

Console input/output is redirected. Run 'make oldconfig' to update configuration.

/home/obijuan/development/aquaris-E4.5/kernel/scripts/kconfig/Makefile:33: recipe for target 'silentoldconfig' failed
make[5]: *** [silentoldconfig] Error 1
/home/obijuan/development/aquaris-E4.5/kernel/Makefile:507: recipe for target 'silentoldconfig' failed
make[4]: *** [silentoldconfig] Error 2
make[3]: *** No rule to make target 'include/config/auto.conf', needed by 'include/config/kernel.release'.  Stop.
Makefile:130: recipe for target 'sub-make' failed
make[2]: *** [sub-make] Error 2
out/target/product/krillin/obj/KERNEL_OBJ/kernel_krillin.bin does NOT exist!
cp: cannot stat ‘out/target/product/krillin/obj/KERNEL_OBJ/kernel_krillin.bin’: No such file or directory
                    ==> [FAIL]  2016/03/28 17:20:35
mediatek/build/makemtk.mk:845: recipe for target 'kernel' failed
make[1]: *** [kernel] Error 1
mediatek/build/makemtk.mk:529: recipe for target 'remake' failed
make: *** [remake] Error 2
```

He definido CONFIG_USB_SERIAL_CONSOLE=n, pero da error en la siguiente etiqueta: CONFIG_USB_EZUSB  
Así que he las he puesto todas a n para que siga avanzando en la compilación:

```
CONFIG_USB_SERIAL=y
CONFIG_USB_SERIAL_FTDI_SIO=y
CONFIG_USB_SERIAL_CONSOLE=n
CONFIG_USB_EZUSB=n
CONFIG_USB_SERIAL_GENERIC=n
CONFIG_USB_SERIAL_AIRCABLE=n
CONFIG_USB_SERIAL_ARK3116=n
CONFIG_USB_SERIAL_BELKIN=n


CONFIG_USB_SERIAL_CH341=n
CONFIG_USB_SERIAL_CP210X=n
CONFIG_USB_SERIAL_CYBERJACK=n
CONFIG_USB_SERIAL_CYPRESS_M8=n
CONFIG_USB_SERIAL_DEBUG=n
CONFIG_USB_SERIAL_DIGI_ACCELEPORT=n
CONFIG_USB_SERIAL_EDGEPORT=n
CONFIG_USB_SERIAL_EDGEPORT_TI=n
CONFIG_USB_SERIAL_EMPEG=n
CONFIG_USB_SERIAL_F81232=n

CONFIG_USB_SERIAL_FUNSOFT=n
CONFIG_USB_SERIAL_GARMIN=n
CONFIG_USB_SERIAL_HP4X=n
CONFIG_USB_SERIAL_IPAQ=n
CONFIG_USB_SERIAL_IPW=n
CONFIG_USB_SERIAL_IR=n
CONFIG_USB_SERIAL_IUU=n
CONFIG_USB_SERIAL_KEYSPAN=n
CONFIG_USB_SERIAL_KEYSPAN_PDA=n
CONFIG_USB_SERIAL_KLSI=n
CONFIG_USB_SERIAL_KOBIL_SCT=n
CONFIG_USB_SERIAL_MCT_U232=n
CONFIG_USB_SERIAL_METRO=n
CONFIG_USB_SERIAL_MOS7720=n
CONFIG_USB_SERIAL_MOS7840=n
CONFIG_USB_SERIAL_MOTOROLA=n
CONFIG_USB_SERIAL_NAVMAN=n
CONFIG_USB_SERIAL_OMNINET=n
CONFIG_USB_SERIAL_OPTICON=n
CONFIG_USB_SERIAL_OPTION=n
CONFIG_USB_SERIAL_OTI6858=n
CONFIG_USB_SERIAL_PL2303=n
CONFIG_USB_SERIAL_QCAUX=n
CONFIG_USB_SERIAL_QUALCOMM=n
CONFIG_USB_SERIAL_SAFE=n
CONFIG_USB_SERIAL_SIEMENS_MPI=n
CONFIG_USB_SERIAL_SIERRAWIRELESS=n
CONFIG_USB_SERIAL_SPCP8X5=n
CONFIG_USB_SERIAL_SSU100=n
CONFIG_USB_SERIAL_SYMBOL=n
CONFIG_USB_SERIAL_WWAN=n
CONFIG_USB_SERIAL_TI=n
CONFIG_USB_SERIAL_VISOR=n
CONFIG_USB_SERIAL_WHITEHEAT=n
CONFIG_USB_SERIAL_XIRCOM=n
CONFIG_USB_SERIAL_VIVOPAY_SERIAL=n
CONFIG_USB_SERIAL_ZIO=n
CONFIG_USB_SERIAL_QUATECH2=n
CONFIG_USB_SERIAL_QUATECH_USB2=n
```

y.... siiiiiiiiiiiiiiiiiiiiii!!!! Ha compilado!!!!!!!!!!!!!!!!!!!

```
 OBJCOPY arch/arm/boot/zImage
  Kernel: arch/arm/boot/zImage is ready
**** Successfully built kernel ****
**** Generate download images ****
Checking memory usage DONE!
                    ==> [OK]    2016/03/28 17:49:12
```

