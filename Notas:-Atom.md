## Teclas
* **_Ctrl-shift-p_** : abrir paleta de comandos
* **_Ctrl-,_** : Abrir los settings
* **_Ctrl-o_** : Abrir fichero (file-> open)
* **_Ctrl-s_** : Grabar fichero
* **_Ctrl-\_** : Expandir/ocultar el arbol de ficheros (de la izquierda) (View/Toogle-tree-view)
* **_Ctrl_T_** : Abrir diálogo para búsqueda de ficheros en el proyecto actual
* **_Ctrl_G_** : Ir a una posición indicada: 30:3
* **_Ctrl-F_** : Búsqueda y reemplazado. F3 para pasar al siguiente
** **_Ctrl-Shift-F_** : Búsqueda en todo el proyecto

### Github
* **Ctrl-Alt-Z**: Equivalente al comando git checkout HEAD — <path> and git reset HEAD — <path>
* **Ctrl-Shift-B**: Equivalente a git status
* **Alt-G, O**: Abrir el fichero en github
* **Ctrl-Shift-M**: Previsualizar el markdown

## Packages
* **Ctrl-Alt-R**: Recargar la ventana (para que se re-ejecute el paquete)

### Pane
* **Ctrl-K, y luego flecha derecha**: Dividr el panel verticalmente
* **Ctrl-K, y luego flecha abajo**: Divir el panel horizontalmente

### Snippets
* **_ALT-shift-s_**: Ver todos los snippets del fichero actual

### Movimiento texto
* **_Ctrl-Flecha arriba_**: Mover la línea actual hacia arriba
* **_Ctrl-Flecha abajo_**: Mover la línea actual hacia abajo
* **_Ctrl-J_**: Unir la línea de abajo con la actual

### Desplazamientos
* **_Ctrl-Flecha derecha_** : Moverse una palabra a la derecha
* **_Ctrl_Flecha izquierda_** : Moverse una palabra a la izquierda
* **_Ctrl-M_**: Mover cursor de un paréntesis al más cercano

### Selección
* **_Shift-Flecha derecha_**: Ampliar la seleccion al siguiente caracter
* **_Shift-Flecha izquierda_**: Ampliar la selección al caracter anterior
* **_Shift-Flecha arriba_**: Ampliar la seleccion a la linea superior
* **_Shift-Flecha abajo_**: Ampliar la selección a la línea inferior
* **_Ctrl-L_**: Seleccionar la línea entera
* **_Ctrl-A_**: Seleccionar el buffer entero
* **_Ctrl-D_**: Seleccionar una palabra
* **_Ctrl-Alt-M_**: seleccionar todo lo que está dentro de los paréntesis (o brackets, llaves...)

### Borrar texto
* **_Ctrl+Shift+K_**: Borrar la línea actual
* **_Alt-D_**: Borrar hasta el final de la palabra

### Multiples cursores
* **_Ctrl+click_**: Crear un cursor nuevo
* **_Ctrl+D_**: Seleccionar la siguiente palabra igual a la selección actual

### Bookmark
* **_Ctrl-shift-F2_**: Cambiar el bookmark de una línea
* **_Ctrl-F2_**: Ver todos los bookmarks
* **_F2_**: Navegar entre los bookmarks

## Tree-view
Una vez que el tree-view tiene el foco (línea azul vertical), con el botón derecha aparecen opciones para añadir ficheros, crear directorios, borrar ficheros, etc... Muy útil si estás trabajando en entorno multiplataforma

Tiene una opción para obtener el path completo de un fichero
Otra opción interesante es abrir el fichero en el explorador de ficheros!!!!

## Creación snippets

[Atom web](http://flight-manual.atom.io/using-atom/sections/snippets/)

## Scope names

[Scope names](https://atom.io/packages/file-types)

## Desarrollo de un paquete

* Arrancar la paleta de comandos: Ctrl-Shift-P
* Ejecutar el comando: Package generator: Generate package
* (O también se puede ejecutar desde el menú package/package-generator/Generate package)
* Introducir la ruta y el nombre del paquete
* Editar el package.json
* Crear el programa principal en la carpeta lib

Para sacar una release:
* apm publish minor



## Referencias
* [Manual de Atom](http://flight-manual.atom.io/)
