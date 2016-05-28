# Mis notas

## Compilando paquetes de ubuntu

Como paquete ejemplo, elegimos el [sl](http://packages.ubuntu.com/wily/sl), que es para consola

* **Instalamos las herramientas para compilar**:

```
sudo apt-get install build-essential dpkg-dev 
```

* **Obtenemos las fuentes** ejecutando este comando:

```
$ apt-get source sl
```

* **Instalamos sus dependencias para que compile**:
```
$ sudo apt-get build-dep sl
```

* **Entrar en el directorio del paquete**:

```
$ cd sl-3.03/
```

* **Compilar**:

```
$ dpkg-buildpackage -rfakeroot -uc -b
```

En el directorio superior nos aparece el paquete **sl_3.03-17_amd64.deb** compilado, listo para ser instalado

## Cross-compilando paquetes para ubuntu phone

* Nos situamos en el directorio raiz desde donde hemos descargado el paquete sl:

```
$ pwd
/home/obijuan/development/debian-packages
$ ls *.dsc
sl_3.03-17.dsc
```

* Instalamos las utilidades para cross-compilar:

```
$ sudo apt-get install ubuntu-dev-tools sbuild
```

* Generamos la firma. Sólo se hace una vez:
```
$ gpg --gen-key --no-use-agent
[...]
$ sbuild-update --keygen
```

* Configurar el entorno para cross-compilar. La arquitectura destino es **armhf**:
```
$ mk-sbuild --skip-proposed --target armhf vivid
```

* Hacer la cross-compilación!

```
$ sbuild -A -d vivid --host armhf sl_3.03-17.dsc
```
Al terminar nos habrá generado, entre otros, el fichero **sl_3.03-17_armhf.deb** con el paquete cross-compilado

* Copiar el paquete sl_3.03-17_armhf.deb al directorio Download de ubuntu phone

* Instalar el paquete:

Abrir phablet-shell y entrar en el directorio Download:

```
phablet@ubuntu-phablet:~$ cd Downloads/
phablet@ubuntu-phablet:~/Downloads$ ls
sl_3.03-17_armhf.deb
phablet@ubuntu-phablet:~/Downloads$
```

Lo instalamos con:

```
phablet@ubuntu-phablet:~/Downloads$ sudo dpkg -i sl_3.03-17_armhf.deb
```

* **Ejecutar sl**:

El ejecutable se instala en /usr/games (no está en el path):

```
phablet@ubuntu-phablet:~/Downloads$ /usr/games/sl
```
Veremos la máquina pasar :-)

![](https://github.com/Obijuan/obijuan.github.io/raw/master/notes/ubuntu-phone-cross-compiling/ubuntu-phone-sl-cmd-1.png)

* **Ejecutar en local en el ubuntu phone**:

Desde el terminal local de ubuntu phone hacemos lo mismo. En este vídeo se puede ver el resultado:

[![Click to see the youtube video](http://img.youtube.com/vi/yHevtrA6ZIs/0.jpg)](https://www.youtube.com/watch?v=yHevtrA6ZIs)



### Referencias

* [Ubuntu package search](http://packages.ubuntu.com/)
* [Obteniendo las fuentes de un paquete](http://askubuntu.com/questions/28372/how-do-i-get-and-modify-the-source-code-of-packages-installed-through-apt-get)
* [Compilando](https://help.ubuntu.com/community/CompilingSoftware)
* [Simple Build](https://wiki.ubuntu.com/SimpleSbuild)
* [Cross-compile](https://wiki.ubuntu.com/Touch/CrossCompile)

## Trasteando con la tablet de ubuntu

* **Problema**:
Parto de una tablet ubuntu flahseada por Jesus. La conecto al PC y NO hace nada. No detecta ni siquiera que hay algo conectado al usb (ni con lsusb ni con dmesg desde el PC se ve nada). Está como deshabilitado

Como no tenemos acceso a la tablet, para ponerla en modo escritura y poder instalar con apt-get install, hay que ejecutar el siguiente comando desde la terminal de la tablet:

```
phabet@ubuntu-phablet:~$ touch /userdata/.writable_image
```

Lo siguiente es conseguir acceder por ssh

$ android-gadget-service enable ssh

No consigo conectarme de ninguna de las maneras...


### Referencias
* [Gitbook: BQ Aquaris E 4.5 Ubuntu phone](https://gurucubano.gitbooks.io/bq-aquaris-e-4-5-ubuntu-phone/content/en//chapter1.html)

# Testing todo task
- [ ] Hola
- [ ] probando
