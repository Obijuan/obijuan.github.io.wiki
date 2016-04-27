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

## Entrada por consola: ejemplo 02-random

```javascript
var stdin = process.openStdin();

function ask() {
  console.log("Escribe (Enter fin): ");
}

ask();

//-- Callback function. Se ejecuta cada vez que se ha introducido un texto nuevo
function answer(d) {
  console.log("Has escrito: ---" + d.toString().trim() + '---');
  ask()
}

stdin.addListener("data", answer);
```

## Modo interactivo: Ejemplo 3

Ejecutando nodejs directamente se abre el modo interactivo:

```
$ node
> 
```

Cargamos nuestro programa con .load main.js. Y podemos probar las funciones definidas:

```
> .load main.js
> suma(2, 3)
resultado: 5
undefined
>
```


## Lecciones aprendidas

* Sacar mensajes en la consola
```javascript
console.log("Probando ejemplo hola mundo 1");
```

Al ejecutar en terminal, salen por el terminal. Si se ejecutan desde Atom, salen en la consola del "navegador" (que se muestra con View/developer/toggle developer tools)

* Declaración de una función

```javascript
function test1() {
  console.log("Function test1")
}
```

* Imprimir en stdout

```javascript
function test3() {
  process.stdout.write('.')
}
```
Saca el carácter directamente por la salida estándar, pero NO POR LA CONSOLA DE ATOM. Cuando se ejecuta desde un terminal de comandos se ven los mensajes

* Temporizaciones:

Ejecuta la función test1() cada segundo. Y la test3() cada 100 ms

```javascript
setInterval(test1, 1000);
setInterval(test3, 100);
```

* Las funciones son objetos

Podemos imprimir un mensaje cada 1 seg incrustando la función como un objeto:

```javascript
setInterval( function() { console.log("hola");}, 100);
```

* Listas:

```javascript
var l = ["hola", "k", "ase", 2];
l[0]
```

* Diccionarios:

```javascript
var obj = {primero:"hola", segundo:"caca", tercer: "adios"};
obj["primero"];
```

* Carga de módulos:

```
var repl = require("repl");
```


## Referencias
* [de_cocinicas_con_nodejs](https://github.com/Obijuan/de_cocinicas_con_nodejs)
