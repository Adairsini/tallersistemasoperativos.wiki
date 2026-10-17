
# Unidad I: Introducción a los sistemas operativos

## 1. Historia de los SO

Los sistemas operativos surgieron para facilitar el uso de las computadoras y administrar sus recursos. En sus inicios, los programas se ejecutaban manualmente y era necesario que los operadores realizaran gran parte del trabajo. Con el tiempo aparecieron los sistemas por lotes, los sistemas multiusuario y las interfaces gráficas.

Con el avance de la tecnología, los sistemas operativos se volvieron más rápidos, seguros y fáciles de utilizar. Actualmente, sistemas como Windows, Linux y macOS permiten administrar aplicaciones, archivos, memoria y dispositivos, tanto en computadoras personales como en servidores.

## 2. Estructura de los SO

La estructura de un sistema operativo está formada por diferentes componentes que trabajan en conjunto para garantizar el funcionamiento correcto de una computadora.

- **Kernel:** es el núcleo del sistema operativo y administra los recursos principales del equipo.
- **Gestión de procesos:** controla la ejecución de los programas y distribuye el tiempo del procesador.
- **Gestión de memoria:** asigna y libera memoria para que los programas puedan funcionar correctamente.
- **Sistema de archivos:** organiza la información mediante archivos y directorios.
- **Controladores:** permiten la comunicación entre el sistema operativo y los dispositivos de hardware.
- **Interfaz de usuario:** permite que las personas interactúen con el sistema mediante comandos o elementos gráficos.

Una buena estructura permite que el sistema operativo funcione de manera eficiente, mantenga la estabilidad del equipo y administre los recursos disponibles.

## 3. Interfaces de comandos locales

Las interfaces de línea de comandos (CLI, por sus siglas en inglés) permiten controlar una computadora mediante instrucciones escritas en una terminal. Son útiles para administrar archivos, ejecutar programas y automatizar tareas.

### CMD

CMD es el intérprete de comandos tradicional de Windows. Permite realizar operaciones básicas sobre archivos y directorios, así como consultar información del sistema.

Ejemplos de comandos:

```bat
dir
cd
mkdir
```

- `dir`: muestra los archivos y directorios.
- `cd`: permite cambiar de directorio.
- `mkdir`: crea un nuevo directorio.

### Bash

Bash es un intérprete de comandos utilizado principalmente en sistemas Linux. Permite ejecutar instrucciones, combinar comandos y crear scripts para automatizar tareas.

Ejemplos de comandos:

```bash
ls
pwd
mkdir
```

- `ls`: muestra los archivos y directorios.
- `pwd`: muestra la ruta del directorio actual.
- `mkdir`: crea un nuevo directorio.

### PowerShell

PowerShell es una herramienta desarrollada por Microsoft para administrar sistemas y automatizar tareas. Se caracteriza por permitir la manipulación de información mediante objetos y comandos especializados.

Ejemplos de comandos:

```powershell
Get-ChildItem
Get-Location
New-Item
```

- `Get-ChildItem`: muestra archivos y directorios.
- `Get-Location`: muestra la ubicación actual.
- `New-Item`: crea archivos o directorios.

Estas tres interfaces permiten administrar recursos del sistema, aunque sus comandos y su sintaxis pueden variar según el entorno.

## 4. Variables de entorno

Las variables de entorno son valores que almacenan información utilizada por el sistema operativo y las aplicaciones. Sirven para configurar programas, definir rutas y facilitar la ejecución de diferentes tareas.

Algunos ejemplos son:

- `PATH`: contiene las rutas donde el sistema busca programas ejecutables.
- `HOME`: identifica el directorio personal en muchos sistemas Linux.
- `TEMP`: indica una ubicación utilizada para almacenar archivos temporales en Windows.

Para consultar la variable `PATH` en Bash se utiliza el siguiente comando:

```bash
echo "$PATH"
```

Las variables de entorno son importantes porque permiten configurar aplicaciones sin modificar directamente su código. También facilitan la automatización y la administración de sistemas. Algunas variables pueden ser temporales y otras pueden configurarse para mantenerse entre sesiones.
