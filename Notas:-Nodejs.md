## Instalación

Estoy en **Ubuntu 15.10**. He instalado **nodejs 5.x** con estos comandos ([Instrucciones aquí](https://nodejs.org/en/download/package-manager/)):

```
$ curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```
Comprobamos que está instalado:

```
$ nodejs --version
v5.11.0
```

## Ejemplo hola mundo

* Bajamos el directorio de ejemplos de Víctor díaz:

```
$ git clone https://github.com/Obijuan/de_cocinicas_con_nodejs.git
```

* Entramos en la carpeta 01_bienvenido_mr_node

```
$ cd 01_bienvenido_mr_node/
```

* Instalamos las dependencias:

```
$ npm install 
```

* Ejecutamos el ejemplo hola mundo:

```
$ node main.js 
Bienvenido Mr. Node
####hola 
#####hola 
#####hola 
#####hola
...
```

## Referencias
* [de_cocinicas_con_nodejs](https://github.com/Obijuan/de_cocinicas_con_nodejs)
