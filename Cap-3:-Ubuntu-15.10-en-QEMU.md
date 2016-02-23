# Introducción

En el desarrollo de algunas aplicaciones es muy útil **disponer de una máquina virtual con un linux "limpio"** rencién instalado, para hacer pruebas. En mi caso lo necesito para probar si los scripts de cross-compilación automática de los proyectos [libusb-cross-builder](https://github.com/bqlabs/libusb-cross-builder) y [libftdi-cross-builder](https://github.com/bqlabs/libftdi-cross-builder) funcionan correctamente en una máquina limpia

# Notas

[Download the Ubuntu 15.10 iso (64-bits)](http://www.ubuntu.com/download/desktop/thank-you?country=ES&version=15.10&architecture=amd64)

Seguir los mismos pasos que las notas del capítulo 1, pero usando la imagen iso de ubuntu

* **Crear el directorio machines/ubuntu** y entrar en él

```
cd machines
mkdir ubuntu
cd ubuntu
```
* **Crear un disco de 10GB**: