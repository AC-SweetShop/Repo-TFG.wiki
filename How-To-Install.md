# Herramientas y Entornos.
## Instalación Python.
### Sistemas Debian
1. Comprobamos la versión actual de pyhton instalada.
```bash
$ python --version
```
2. Una vez comprobemos la versión actual procedemos a actualizar y a instalar Python 3.6
```bash
$ sudo apt-get update
$ sudo apt-get install python3.6
```

En **Ubuntu 14.04** y **Ubuntu 16.04** Python 3.6 deberá ser descargado a través de un PPA (Personal Package Archive). Introducir en la terminal los siguientes comandos:
```bash
$ sudo add-apt-repository ppa:deadsnakes/ppa
$ sudo apt-get update
$ sudo apt-get install python3.6
```

### Arch Linux.
```bash
pacman -S python
```

### Compilar Python desde Source.
Obtenemos  el Gzipped source tarball de la pagina oficial con **wget**
```bash
$ wget https://www.python.org/ftp/python/3.6.5/Python-3.6.5.tgz
```
Descomprimimos el tarball y entramos en la carpeta
```bash
$ tar xvf Python-3.6.5.tgz
$ cd Python-3.6.5
```

Preparamos la construcción del paquete con el archivo 'configure' incluido en el directorio.
```bash
$ ./configure --enable-optimizations --with-ensurepip=install
```

Construimos Python con el comando 'make'. La opción -j nos permite separar la construcción
en hilos paralelos para acelerar su compilación.
```bash
$ make -j 8
```
## Instalación Anaconda Navigator.
Anaconda Navigator es una suite de código abierto que abarca una serie de aplicaciones, librerías y conceptos diseñados para el desarrollo de Data Science con Python. Funciona como un gestor de entorno, por la colección de más de 720 paquetes de código abierto.


![anaconda_data_science](https://blog.desdelinux.net/wp-content/uploads/2017/09/Anaconda-Distribution-Diagram-1068x689.png)  


Para instalar Anaconda Navigator, serán necesarias una serie de Dependencias para Qt (framework para aplicaciones de escritorio). Para instalar las dependecias ejecutamos el siguiente comando en función al sistema que tengamos instalado.
#### Debian
```bash
apt-get install libgl1-mesa-glx libegl1-mesa libxrandr2 libxrandr2 libxss1 libxcursor1 libxcomposite1 libasound2 libxi6 libxtst6
```
#### ArchLinux
```bash
pacman -Sy libxau libxi libxss libxtst libxcursor libxcomposite libxdamage libxfixes libxrandr libxrender mesa-libgl  alsa-lib libglvnd
```
Lo siguiente que deberemos hacer es descargar la versión que deseemos de Anaconda de la página oficial:

- [Descargar Anaconda para Linux](https://www.anaconda.com/distribution/#download-section)

Una vez se haya descargado podemos verificar la integridad del archivo descargado con el siguiente comando:
```bash
sha256sum /path/filename
```
El hash que nos devuelve tenemos que vereficarlo y comprobarlo con los hashes de las versiones incluidas en el siguiente enlace:

- [Comprobar Hashes de instalación Anaconda](https://docs.anaconda.com/anaconda/install/hashes/)  

Si el hash coincide querrá decir que la integridad de los datos es correcta.

Lo siguiente que deberemos hacer es introducir el siguiente comando para comenzar con la instalación de Anaconda
```bash
bash Anaconda3-2019.03-Linux-x86_64.sh
```
A partir de aquí el instalador nos dirá algo como  “In order to continue the installation process, please review the license agreement.” Pulsaremos Enter y veremos los terminos de la licencia.
Una vez dentro de las condiciones, bajamos hasta abajo del todo e introducimos "Yes" para aceptar.

En el siguiente paso el instalador nos preguntará si queremos instalar Anaconda en la localización por defecto.
Para abortar o cambiar el destino podemos pulsar CTRL-C. Si se acepta el lugar por defecto es instalador nos mostrará algo como:

```bash
PREFIX=/home/<user>/anaconda<2 or 3>
```

Para finalizar el instalador nos preguntará si queremos iniciar Anaconda a través de 'conda init'. Es recomendable elegir esta opción para comprobar que todo se ha instalado correctamente.
![portal_anaconda](https://cdn-images-1.medium.com/max/1000/1*dJ1YgepH0ZcoRQ1fHPbyHQ.png)  


## Clonar Repositorio.
Para clonar el repositorio, vamos a la carpeta donde queramos que se guarden los cambios en local.
Ejecutamos el comando **git clone** y una vez ejecutado se nos creará una carpeta con el nombre del Repositorio.
```bash
git clone https://github.com/AC-SweetShop/Repo-TFG.git
```

## Apertura de documentos.
Para abrir los documentos, abrimos la suite Anaconda-Navigator. Para ello ejecutamos el siguiente comando por terminal:
```bash
anaconda-navigator
```

Una vez se abrá el portal, abrimos el notebook de Jupyter. Una vez allí nos desplazamos por los directorios del repositorio local y abrimos el documento que nos interese consultar y/o modificar