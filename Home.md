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

TODO

### Referencias

* [Ubuntu package search](http://packages.ubuntu.com/)
* [Obteniendo las fuentes de un paquete](http://askubuntu.com/questions/28372/how-do-i-get-and-modify-the-source-code-of-packages-installed-through-apt-get)
* [Compilando](https://help.ubuntu.com/community/CompilingSoftware)
* [Simple Build](https://wiki.ubuntu.com/SimpleSbuild)
* [Cross-compile](https://wiki.ubuntu.com/Touch/CrossCompile)

