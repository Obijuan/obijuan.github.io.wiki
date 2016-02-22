# Mis notas

## Compilando icestorm en windows

1. Compilar libusb
2. Compilar libftdi

[Web libftdi](http://www.intra2net.com/en/developer/libftdi/index.php)  

```
git clone git://developer.intra2net.com/libftdi
cd libftdi
mkdir build
cd build
cmake  -DCMAKE_INSTALL_PREFIX="/usr" -G "MSYS Makefiles" ../
make
make install
```
Instalar cmake:
* [Descarga instalador windows](https://cmake.org/files/v3.4/cmake-3.4.3-win32-x86.exe)

[Web cmake](https://cmake.org/)

[Drivers FTDI windows](http://www.ftdichip.com/Drivers/VCP.htm)

[Driver FTDI.exe](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2Fbqlabs%2Fhorus%2Fblob%2Fdevelop%2Fpkg%2Fwin32%2Fdrivers%2FCDM%2520v2.10.00%2520WHQL%2520Certified.exe&sa=D&sntz=1&usg=AFQjCNFUNdrq-gwyf1LXBp5tBEECBEjtBw)

Para arrancar QEMU mapeando los usb desde la máquina anfitriona a la virtual se usan los parámetros:
-usb -device usb-host,hostbus=2,hostaddr=3
Donde hostbus es el bus, y hostaddr el número de device. Ej:

```
qemu-system-x86_64 -enable-kvm -m 2048 -vga std -daemonize -soundhw ac97 -usb -device usb-host,hostbus=1,hostaddr=9 ~/machines/windows/disk.qcow2
```

## Icestorm

```
git clone https://github.com/cliffordwolf/icestorm.git
```

# Ubuntu en QEMU

[Download the Ubuntu 15.10 iso (64-bits)](http://www.ubuntu.com/download/desktop/thank-you?country=ES&version=15.10&architecture=amd64)

Seguir los mismos pasos que las notas del capítulo 1, pero usando la imagen iso de ubuntu

* **Crear el directorio machines/ubuntu** y entrar en él

```
cd machines
mkdir ubuntu
cd ubuntu
```
* **Crear un disco de 10GB**:

