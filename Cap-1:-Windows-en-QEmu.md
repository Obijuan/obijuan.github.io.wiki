# Introducción
Para desarrollar **software libre multiplataforma** es muy útil disponer de una **máquina virtual** Windows donde poder hacer pruebas y solucionar errores de portabilidad. También es muy útil para aprender sobre cómo realizar compilación cruzada desde Linux a windows

[QEMU](http://wiki.qemu.org) es una máquina virtual libre (licencia GPL) que nos permite probar diferentes sistemas operativos de forma segura, sin que podamos romper nada

# Instalando Windows 7 en Qemu

Estas instrucciones las estoy ejecutando desde un ordenador GNU/Linux con **Ubuntu 15.10**:

```bash
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 15.10
Release:	15.10
Codename:	wily
```

con este kernel:

```bash
$ uname -a
Linux dagobah 4.2.0-27-generic #32-Ubuntu SMP 
Fri Jan 22 04:49:08 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux
```

* **Instalar qemu**:
```
$ sudo apt-get install qemu
```



# Referencias
* [Guide to running Linux in qemu](https://www.reddit.com/r/archlinux/comments/1fg3y9/guide_to_running_windows_7_in_qemu/)
* [QEMU](http://wiki.qemu.org)
