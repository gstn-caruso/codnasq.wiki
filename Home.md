Conformational diversity of Native State database Quaternary

## Setup del proyecto

### Descargar Cuis

1. [Descargar la VM acá.](https://github.com/OpenSmalltalk/opensmalltalk-vm/releases/download/201901172323/squeak.cog.spur_linux64x64_201901172323.tar.gz)

> El link es la VM para linux 64-bit, para otros sistemas operativos, [puede encontrarse acá](https://github.com/OpenSmalltalk/opensmalltalk-vm/releases), debes descargar la que se llame squeak.cog.spur_"TU SISTEMA OPERATIVO"_xxxx.tar.gz


2. Desde una consola, clonar el repositorio de Cuis usando git.

```
git clone --depth 1 https://github.com/Cuis-Smalltalk/Cuis-Smalltalk-Dev.git
```

### Instalar Cuis-Web y codnasq

1. Desde una consola, clonar el repositorio de cuis-web

```
git clone --depth 1 https://github.com/gstn-caruso/cuis-web.git
```

2. Luego, hay que hacer lo mismo para codnasq

```
git clone --depth 1 https://github.com/gstn-caruso/codnasq.git
```

3. Finalmente hay que abrir cuis e instalar las dependencias.

Para hacer esto, hay que descomprimir el archivo llamado `squeak.cog.spur_linux64x64_201901172323.tar.gz`,
dentro de la carpeta descomprimida, va a haber un archivo llamado `squeak`, esta es la máquina virtual de Smalltalk, abrimos una consola y ejecutamos:

```
squeak <ruta donde clonamos Cuis-Smalltalk-Dev>/Cuis5.0-3720.image
```

Esto significa con `squeak`, ejecutamos `Cuis5.0-3720.image`.
> [Si te interesa saber qué es la imagen, acá hay un link útil](https://stackoverflow.com/a/3561184/11185428)

Esto nos va a abrir Cuis, y vamos a ver algo así:

![Captura de pantalla de cuis](https://github.com/gstn-caruso/codnasq/blob/master/docs/setup-1.png)

Primero cargamos Cuis-web (framework web usado para crear Codnasq)

![Cargando cuis-web en cuis](https://github.com/gstn-caruso/codnasq/blob/master/docs/setup-2.gif)

Luego podemos cargar el código de Codnasq

![Cargando codnasq en cuis](https://github.com/gstn-caruso/codnasq/blob/master/docs/setup-3.gif)

Y finalmente levantamos el servidor ejecutando, en un workspace (Click izquierdo en algún lado (menú del mundo) -> Open... -> Workspace)

```
CuisWebApplication start
```

![Captura de pantalla ejecutando codnasq](https://github.com/gstn-caruso/codnasq/blob/master/docs/setup-4.png)


Y luego hacemos Do it (Ctrl+d ó click derecho -> Do it)

Finalmente podemos ir a (la página de codnasq local)[http://localhost:8080]


### Actualizaciones

Para cargar las actualizaciones lo único que tenemos que hacer es:
1. Git pull en el directorio respectivo a la dependencia, (ej, si hubo una actualización en cuis-web, vamos a donde clonamos cuis-web y hacemos git pull).
2. Repetir el proceso de carga de las dependencias en cuis. (Arrastrar y soltar; click en install)

