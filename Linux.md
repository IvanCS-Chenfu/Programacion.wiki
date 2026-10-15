# Linux en Ubuntu 24.04

Este tema comienza sin experiencia previa y avanza hasta tareas habituales de administración y automatización. Linux es el kernel; Ubuntu es una distribución que integra el kernel con utilidades, servicios y gestión de paquetes. La terminal muestra una interfaz de texto y Bash interpreta los comandos introducidos en ella. El recorrido distingue conceptos generales de Linux de procedimientos concretos de Ubuntu 24.04.

<a name="indice-del-tema"></a>

## Índice del tema

1. [Linux, terminal y comandos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-linux-terminal-y-comandos)
2. [Sistema de archivos y operaciones con archivos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-sistema-de-archivos-y-operaciones-con-archivos)
3. [Flujos de datos y procesamiento de texto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-flujos-de-datos-y-procesamiento-de-texto)
4. [Usuarios, permisos y software](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#4-usuarios-permisos-y-software)
5. [Procesos y diagnóstico del sistema](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#5-procesos-y-diagnostico-del-sistema)
6. [Red y acceso remoto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#6-red-y-acceso-remoto)
7. [Servicios, entorno y configuración de shell](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#7-servicios-entorno-y-configuracion-de-shell)
8. [Bash y automatización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#8-bash-y-automatizacion)
9. [Arranque, almacenamiento y mantenimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#9-arranque-almacenamiento-y-mantenimiento)
10. [Seguridad y operación cotidiana](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#10-seguridad-y-operacion-cotidiana)
11. [Trabajo Final](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final#11-trabajo-final)

## Mapa del tema

```mermaid
flowchart LR
    A[Terminal y archivos] --> B[Flujos y texto]
    B --> C[Permisos y procesos]
    C --> D[Red y servicios]
    D --> E[Bash y automatización]
    E --> F[Mantenimiento y seguridad]
    F --> G[Trabajo Final]
```

Cada bloque usa lo aprendido antes. El mapa muestra dependencias; los enlaces del índice permiten navegar.

<a name="1-linux-terminal-y-comandos"></a>

## 1. Linux, terminal y comandos

### 1.1. Sistema, distribución, terminal y shell

#### Introducción

Al empezar en Linux es fácil llamar «terminal» a todo lo que aparece en pantalla. Separar el sistema, la distribución, la terminal y la shell ayuda a entender qué parte procesa una orden y por qué algunas instrucciones dependen de Ubuntu 24.04. Al terminar este subapartado podrás distinguir esas piezas e identificar el entorno que estás usando.

#### Mapa del subapartado

1. [Kernel y distribución](#1-1-kernel-y-distribucion): qué aporta cada uno.
2. [Terminal y shell](#1-1-terminal-y-shell): cómo llega una orden al sistema.
3. [Identificar el entorno](#1-1-identificar-el-entorno): qué datos conviene comprobar.

<a name="1-1-kernel-y-distribucion"></a>

#### Kernel y distribución

El kernel gestiona recursos del sistema y atiende las solicitudes de los procesos. Una distribución reúne ese kernel con herramientas, servicios y un método para instalar software. Ubuntu 24.04 es la distribución de referencia de este tema.

Esta distinción permite separar conceptos generales, como proceso o archivo, de procedimientos propios de una distribución. Por ejemplo, APT es el gestor de paquetes utilizado en Ubuntu; no todos los sistemas Linux ofrecen las mismas herramientas de gestión.

<a name="1-1-terminal-y-shell"></a>

#### Terminal y shell

La terminal ofrece una interfaz de texto. La shell recibe lo que escribes, interpreta su sintaxis y ejecuta las acciones correspondientes; en este recorrido usaremos Bash. La terminal muestra los resultados, pero no interpreta por sí misma una orden como `cd`.

El *prompt* indica que la shell está esperando una orden. Su aspecto depende de la configuración y no permite identificar con seguridad la distribución o la shell en uso.

<a name="1-1-identificar-el-entorno"></a>

#### Identificar el entorno

El archivo `/etc/os-release` contiene información para identificar el sistema operativo y la distribución. La variable `$SHELL` suele indicar la shell configurada para la cuenta, pero no demuestra cuál interpreta la sesión actual. En Bash, `$BASH_VERSION` permite comprobar que la sesión está usando esa shell.

Antes de seguir instrucciones específicas de Ubuntu o Bash, conviene comprobar estos datos. Así sabrás qué parte de una explicación se aplica a tu equipo y cuál depende del entorno de referencia.

#### Ejemplo integrado

Se hará en el futuro.

#### Errores frecuentes

- **Confundir la terminal con la shell:** la terminal presenta la interfaz; la shell interpreta la entrada.
- **Deducir la distribución por el escritorio o el *prompt*:** su apariencia puede cambiar y no identifica el sistema con fiabilidad.
- **Tomar `$SHELL` como prueba de la shell actual:** indica la configuración de la cuenta, que puede diferir de la sesión abierta.

#### Resumen

El kernel, la distribución, la terminal y la shell cumplen funciones distintas. Identificar Ubuntu y comprobar que la sesión usa Bash permite seguir las instrucciones de este tema con el contexto correcto.

#### Contenido relacionado

- [Servicios, entorno y configuración de shell](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#7-servicios-entorno-y-configuracion-de-shell): profundiza en las variables y archivos de inicio de Bash.

#### Bibliografía

- [Especificación de `os-release`](https://www.freedesktop.org/software/systemd/man/latest/os-release.html): identificación de sistemas operativos y distribuciones.
- [Manual de Bash](https://www.gnu.org/software/bash/manual/bash.html): función de la shell como intérprete de órdenes.
- [Variables de Bash](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html): significado de `$SHELL` y `$BASH_VERSION`.
- [Gestión de paquetes en Ubuntu](https://ubuntu.com/server/docs/how-to/software/package-management/): uso de APT en la distribución de referencia.

### 1.2. Forma de un comando y ayuda

Una orden suele tener un nombre, opciones y argumentos. La shell separa las palabras y aplica expansiones antes de ejecutar el programa; por eso las comillas importan. Antes de copiar una orden desconocida, conviene consultar su ayuda.

Hay comandos internos de Bash, ejecutables externos, funciones y aliases. Pueden compartir nombre y tener comportamientos distintos. Las opciones cortas suelen comenzar por un guion y las largas por dos, pero esta convención depende del programa.

> **Ejemplo previsto:** se hará en el futuro.

`type` revela si un nombre es un builtin, alias o programa. `man` muestra documentación local cuando está instalada; `--help` es habitual, pero no universal. **Error frecuente:** suponer que todas las órdenes aceptan las mismas opciones. **En resumen:** identifica qué se ejecutará y lee la ayuda de esa herramienta. **Relacionado:** [rutas y archivos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-sistema-de-archivos-y-operaciones-con-archivos). [Fuentes: manual de Bash](https://www.gnu.org/software/bash/manual/bash.html), [manual de GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html).

### 1.3. Historial y práctica segura

Las flechas recuperan comandos previos y Tab puede completar nombres. Antes de pulsar Intro, revisa ruta, comodines y opciones, sobre todo si hay `sudo`, redirecciones o borrado. Para practicar en el futuro se usará una carpeta separada de los datos personales.

La finalización con Tab reduce errores de escritura, pero no confirma que el destino sea correcto. Un historial tampoco es una auditoría fiable: puede omitir comandos y depende de la configuración de la sesión.

> **Ejemplo previsto:** se hará en el futuro.

El directorio actual se debe comprobar antes de actuar. El historial puede contener datos sensibles si se escribieron en la línea de comandos; evita poner contraseñas allí. **Error frecuente:** repetir desde el historial una orden que apuntaba a otra carpeta. **En resumen:** inspecciona contexto y efectos antes de ejecutar. **Relacionado:** [seguridad cotidiana](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#10-seguridad-y-operacion-cotidiana). [Fuente: manual de Bash, historial](https://www.gnu.org/software/bash/manual/bash.html).

### Ejemplo integrado del apartado

Se hará en el futuro.

<a name="2-sistema-de-archivos-y-operaciones-con-archivos"></a>

## 2. Sistema de archivos y operaciones con archivos

### 2.1. Árbol y rutas

Linux presenta los archivos bajo `/`. Una ruta absoluta empieza en `/`; una relativa se interpreta desde el directorio actual. `.` representa el directorio actual y `..` su padre. `~` se expande al directorio personal en el contexto adecuado de la shell..

El árbol visible puede reunir varios sistemas de archivos: un volumen montado aparece bajo un directorio sin crear una segunda raíz. `/etc` suele contener configuración, `/var` datos variables y `/home` directorios personales; estas convenciones orientan, pero una instalación puede añadir otros montajes.

> **Ejemplo previsto:** se hará en el futuro.

`/etc` suele alojar configuración del sistema; el directorio personal contiene los archivos del usuario. **Error frecuente:** creer que `cd ..` siempre conduce al directorio personal. **En resumen:** una ruta relativa depende del punto de partida. **Relacionado:** [montajes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#9-arranque-almacenamiento-y-mantenimiento). [Fuentes: tutorial de terminal de Ubuntu](https://ubuntu.com/server/docs/tutorial/welcome-to-the-terminal/), [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html).

### 2.2. Crear, leer, mover y borrar

Al trabajar con archivos conviene usar una carpeta de práctica. `mkdir` crea directorios; `cp` copia, `mv` mueve o renombra y `rm` elimina sin papelera. `cat`, `head`, `tail` y `less` ayudan a leer archivos de distinto tamaño.

Copiar crea otro archivo con contenido propio; mover dentro de un mismo sistema de archivos puede renombrar una entrada sin copiar datos. Eliminar un nombre no siempre libera el espacio de inmediato: un proceso puede mantener abierto el archivo.

> **Ejemplo previsto:** se hará en el futuro.

`--` separa opciones de nombres que puedan empezar por guion. Después de cada cambio conviene comprobar el resultado. **Error frecuente:** usar `rm -r` sin verificar la ruta expandida. **En resumen:** confirma destino y resultado de cada operación. **Relacionado:** [copias de seguridad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#9-arranque-almacenamiento-y-mantenimiento). [Fuente: GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html).

### 2.3. Patrones, enlaces y metadatos

La shell expande `*.txt` a nombres coincidentes antes de invocar un programa. Los nombres que empiezan por punto suelen ocultarse en una lista normal; `ls -a` los muestra. Un enlace simbólico guarda una ruta hacia otro archivo; un enlace duro es otra entrada para el mismo objeto dentro de un sistema de archivos compatible.

Los comodines se aplican a nombres, no al contenido. Si un patrón no encuentra coincidencias, Bash puede dejarlo literal según su configuración; conviene inspeccionar su expansión antes de una operación destructiva. Los enlaces simbólicos pueden cruzar sistemas de archivos y apuntar a destinos inexistentes.

> **Ejemplo previsto:** se hará en el futuro.

`stat` informa de tamaño, permisos y marcas de tiempo. **Error frecuente:** confundir un enlace simbólico con una copia: si desaparece su destino, el enlace puede quedar roto. **En resumen:** nombre, contenido, enlace y metadatos no son lo mismo. **Relacionado:** [permisos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#4-usuarios-permisos-y-software). [Fuente: GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html).

### Ejemplo integrado del apartado

Se hará en el futuro.

<a name="3-flujos-de-datos-y-procesamiento-de-texto"></a>

## 3. Flujos de datos y procesamiento de texto

### 3.1. Tres flujos y redirecciones

Un proceso suele recibir datos por la entrada estándar (descriptor 0) y escribir por la salida estándar (1) o de error (2). `>` crea o **trunca** un archivo de salida; `>>` agrega; `2>` redirige errores. El orden de las redirecciones importa.

Las redirecciones las prepara la shell antes de iniciar el comando. Una salida enviada a archivo puede dejar de aparecer en pantalla, y un proceso puede fallar aunque haya producido datos parciales. Separar salida normal y diagnósticos facilita analizar cada flujo.

> **Ejemplo previsto:** se hará en el futuro.

**Error frecuente:** usar `>` sobre un archivo que se quería conservar. **En resumen:** decide por separado dónde irán datos y diagnósticos. **Relacionado:** [códigos de salida en Bash](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#8-bash-y-automatizacion). [Fuente: manual de Bash, redirecciones](https://www.gnu.org/software/bash/manual/html_node/Redirections.html).

### 3.2. Tuberías

`|` conecta la salida estándar de un comando con la entrada estándar del siguiente. El flujo de error no entra en la tubería salvo que se redirija de forma explícita. `tee` permite ver y guardar simultáneamente.

Una tubería procesa datos sin un archivo intermedio. En Bash, el estado de la tubería suele ser el del último comando; `pipefail` cambia esa regla para permitir detectar fallos de componentes anteriores.

> **Ejemplo previsto:** se hará en el futuro.

`sort` agrupa líneas iguales antes de que `uniq -c` cuente las repeticiones contiguas. **Error frecuente:** usar `uniq` sobre datos sin ordenar y esperar un recuento global. **En resumen:** una tubería compone transformaciones pequeñas con un orden deliberado. **Relacionado:** [scripts Bash](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#8-bash-y-automatizacion). [Fuentes: manual de Bash](https://www.gnu.org/software/bash/manual/bash.html), [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html).

### 3.3. Búsqueda y transformación

`grep` selecciona líneas; `cut` extrae campos; `sort` y `uniq` ordenan y agrupan; `wc` cuenta. `find` recorre rutas. Para nombres con espacios o saltos de línea, usa terminación nula cuando encadenes `find` con herramientas que la admitan.

Las expresiones regulares de `grep` describen contenido; los glob de la shell describen nombres de archivo. `sort` puede variar su orden según la locale. Una transformación fiable documenta las condiciones que afectan a su resultado.

> **Ejemplo previsto:** se hará en el futuro.

**Error frecuente:** analizar registros usando únicamente espacios como separadores sin comprobar su formato. **En resumen:** primero conoce la estructura del dato, luego elige el filtro. **Relacionado:** [diagnóstico de procesos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#5-procesos-y-diagnostico-del-sistema). [Fuentes: manual de GNU grep](https://www.gnu.org/software/grep/manual/grep.html), [manual de GNU findutils](https://www.gnu.org/software/findutils/manual/html_mono/find.html).

### Ejemplo integrado del apartado

Se hará en el futuro.

## Continuar

Siguiente: [Usuarios, permisos, software y procesos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema).
