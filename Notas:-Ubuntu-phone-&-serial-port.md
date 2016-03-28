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


