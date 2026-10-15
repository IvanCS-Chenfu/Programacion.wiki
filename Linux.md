# 🐧 Linux — Primer contacto: terminal, archivos y datos

> **Referencia:** Ubuntu 24.04 LTS. Los conceptos generales se distinguen de los procedimientos específicos de Ubuntu. La edición actual desarrolla teoría; las prácticas, scripts y vídeos están planificados.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Desde primer contacto hasta uso y administración intermedia |
| Entorno | Ubuntu 24.04 LTS o laboratorio compatible |
| Requisitos | Manejo básico de archivos y carpetas; no se exige programar |
| Resultado | Comprender el sistema, diagnosticarlo y planificar automatizaciones Bash |

## 🧭 Antes de leer

Una máquina virtual o un equipo de prueba permitirá practicar más adelante sin alterar datos personales. Primero estudia las relaciones; las órdenes ejecutables y sus pruebas se añadirán en la fase práctica. C++ llegará después de este tema.

<a id="indice-maestro"></a>

## 📑 Índice maestro del tema

1. [Linux, terminal y comandos](Linux#apartado-1)
2. [Sistema de archivos y operaciones con archivos](Linux#apartado-2)
3. [Flujos de datos y procesamiento de texto](Linux#apartado-3)
4. [Usuarios, permisos y software](Linux-Sistema#apartado-4)
5. [Procesos y diagnóstico del sistema](Linux-Sistema#apartado-5)
6. [Red y acceso remoto](Linux-Red-y-Servicios#apartado-6)
7. [Servicios, entorno y configuración de shell](Linux-Red-y-Servicios#apartado-7)
8. [Bash y automatización](Linux-Bash#apartado-8)
9. [Arranque, almacenamiento y mantenimiento](Linux-Administracion#apartado-9)
10. [Seguridad y operación cotidiana](Linux-Administracion#apartado-10)
11. [Trabajo Final](Linux-Trabajo-Final#apartado-11)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["Terminal, archivos y flujos"] --> B["Identidad, paquetes y procesos"]
    B --> C["Red y servicios"]
    C --> D["Bash y automatización"]
    D --> E["Arranque, almacenamiento y seguridad"]
    E --> F["Trabajo Final"]
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux" "Abrir fundamentos"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema" "Abrir sistema"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios" "Abrir red y servicios"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash" "Abrir Bash"
    click E "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion" "Abrir administración"
    click F "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final" "Abrir trabajo final"
```

La ruta empieza por entender qué interpreta una orden y cómo se representan los datos. Con ese contexto se estudian identidades y procesos, después servicios y red. Bash automatiza tareas cuya observación y recuperación se comprenden en mantenimiento y seguridad.

<a id="apartado-1"></a>

## 1. Linux, terminal y comandos

¿Qué interpreta una orden y cómo se comprueba antes de ejecutarla? Este apartado reúne **Sistema, distribución, terminal y shell**, **Forma de un comando y ayuda** y **Historial y práctica segura**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Sistema y distribución"] --> B["Terminal y Bash"] --> C["Orden y ayuda"] --> D["Historial revisado"]
```

<a id="subapartado-1-1"></a>

### 1.1. Sistema, distribución, terminal y shell

La palabra «Linux» puede referirse al kernel o, en conversación cotidiana, a un sistema completo. Aquí separaremos las piezas para saber qué hace cada una y qué hay que comprobar antes de seguir instrucciones de Ubuntu 24.04.

**Mapa del subapartado:** sistema → distribución → terminal → shell → orden. La terminal presenta la sesión; Bash interpreta la línea introducida y solicita al sistema las operaciones necesarias.

| Pieza | Función en esta ruta |
|---|---|
| Kernel | Gestiona recursos y ofrece servicios a los procesos |
| Distribución Ubuntu | Integra kernel, herramientas y paquetes |
| Terminal | Presenta la sesión de texto |
| Bash | Interpreta la línea y organiza la ejecución |

#### 1.1.1. Kernel y distribución

El kernel gestiona recursos y ofrece servicios a los procesos. Una distribución reúne el kernel con herramientas, servicios y un método de instalación de software. Ubuntu 24.04 es la referencia de este recorrido; APT es su gestor de paquetes, pero no forma parte de todos los sistemas Linux.

#### 1.1.2. Terminal, shell y sesión

La terminal ofrece una interfaz de texto. La shell lee e interpreta órdenes; aquí usaremos Bash. El *prompt* solo indica que espera entrada y su aspecto depende de la configuración. El archivo `/etc/os-release` identifica la distribución; `$SHELL` suele nombrar la shell configurada para la cuenta, mientras `$BASH_VERSION` permite comprobar si la sesión está usando Bash.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Código:** identificar en una sesión de prueba la distribución y el intérprete activo; distinguirlos del emulador de terminal. Se realizará en un directorio de práctica y se comprobará su salida antes de publicarlo.

#### ⚠️ Errores frecuentes

- Confundir la terminal con Bash: la primera muestra la interfaz y el segundo interpreta órdenes.
- Deducir el sistema por el escritorio o el *prompt*: ambos pueden personalizarse.
- Interpretar `$SHELL` como prueba de la sesión actual: puede nombrar otra shell configurada para la cuenta.

#### 💡 Resumen

Identifica distribución e intérprete antes de aplicar instrucciones que dependen de ellos.

#### 🔗 Contenido relacionado

- [Variables y archivos de inicio](Linux-Red-y-Servicios#subapartado-7-3) — amplía el alcance de la sesión y del entorno.

#### 📚 Fuentes

- [Especificación de `os-release`](https://www.freedesktop.org/software/systemd/man/latest/os-release.html) — identificación de la distribución.
- [Manual de Bash](https://www.gnu.org/software/bash/manual/bash.html) — función de la shell y variables de Bash.
- [Gestión de paquetes de Ubuntu](https://ubuntu.com/server/docs/how-to/software/package-management/) — APT en Ubuntu.

<a id="subapartado-1-2"></a>

### 1.2. Forma de un comando y ayuda

Una orden suele tener un nombre, opciones y argumentos. La shell separa las palabras y aplica expansiones antes de ejecutar el programa; por eso las comillas importan. Antes de copiar una orden desconocida, conviene consultar su ayuda.

#### 1.2.1. Componentes de la orden

Hay comandos internos de Bash, ejecutables externos, funciones y aliases. Pueden compartir nombre y tener comportamientos distintos. Las opciones cortas suelen comenzar por un guion y las largas por dos, pero esta convención depende del programa.

#### 1.2.2. Ayuda y resolución del nombre

`type` revela si un nombre es un builtin, alias o programa. `man` muestra documentación local cuando está instalada; `--help` es habitual, pero no universal.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** consultar la ayuda de un builtin y de un ejecutable, y verificar qué implementación resolverá Bash. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Error frecuente

- Suponer que todas las órdenes aceptan las mismas opciones.

#### 💡 Resumen

Identifica qué se ejecutará y lee la ayuda de esa herramienta.

#### 🔗 Contenido relacionado

- [rutas y archivos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#apartado-2)

#### 📚 Fuentes

- [manual de Bash](https://www.gnu.org/software/bash/manual/bash.html), [manual de GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html)

<a id="subapartado-1-3"></a>

### 1.3. Historial y práctica segura

Las flechas recuperan comandos previos y Tab puede completar nombres. Antes de pulsar Intro, revisa ruta, comodines y opciones, sobre todo si hay `sudo`, redirecciones o borrado. Para practicar en el futuro se usará una carpeta separada de los datos personales.

#### 1.3.1. Recuperar y completar

La finalización con Tab reduce errores de escritura, pero no confirma que el destino sea correcto. Un historial tampoco es una auditoría fiable: puede omitir comandos y depende de la configuración de la sesión.

#### 1.3.2. Comprobar antes de ejecutar

El directorio actual se debe comprobar antes de actuar. El historial puede contener datos sensibles si se escribieron en la línea de comandos; evita poner contraseñas allí.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** navegar por el historial en un directorio desechable y revisar el efecto de una orden completada. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Error frecuente

- Repetir desde el historial una orden que apuntaba a otra carpeta.

#### 💡 Resumen

Inspecciona contexto y efectos antes de ejecutar.

#### 🔗 Contenido relacionado

- [seguridad cotidiana](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-10)

#### 📚 Fuentes

- [manual de Bash, historial](https://www.gnu.org/software/bash/manual/bash.html)

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** esquema de kernel, distribución, terminal y shell para identificar quién interpreta la entrada.
>
> **TODO — Vídeo:** demostración de ayuda, autocompletado e historial con revisión previa a Intro.

---

<a id="apartado-2"></a>

## 2. Sistema de archivos y operaciones con archivos

¿Cómo se localiza y modifica un archivo sin perder la referencia de dónde está? Este apartado reúne **Árbol y rutas**, **Crear, leer, mover y borrar** y **Patrones, enlaces y metadatos**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Directorio actual"] --> B["Ruta"] --> C["Archivo o enlace"] --> D["Operación y verificación"]
```

<a id="subapartado-2-1"></a>

### 2.1. Árbol y rutas

Linux presenta los archivos bajo `/`. Una ruta absoluta empieza en `/`; una relativa se interpreta desde el directorio actual. `.` representa el directorio actual y `..` su padre. `~` se expande al directorio personal en el contexto adecuado de la shell.

#### 2.1.1. Árbol y punto de partida

El árbol visible puede reunir varios sistemas de archivos: un volumen montado aparece bajo un directorio sin crear una segunda raíz. `/etc` suele contener configuración, `/var` datos variables y `/home` directorios personales; estas convenciones orientan, pero una instalación puede añadir otros montajes.

| Ruta | Interpretación |
|---|---|
| `/etc/hosts` | Comienza en la raíz `/` |
| `documentos/notas` | Parte del directorio actual |
| `../notas` | Parte del padre del directorio actual |

#### 2.1.2. Rutas y montajes

`/etc` suele alojar configuración del sistema; el directorio personal contiene los archivos del usuario.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** comparar una ruta absoluta y otra relativa desde dos directorios de trabajo. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Error frecuente

- Creer que `cd ..` siempre conduce al directorio personal.

#### 💡 Resumen

Una ruta relativa depende del punto de partida.

#### 🔗 Contenido relacionado

- [montajes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-9)

#### 📚 Fuentes

- [tutorial de terminal de Ubuntu](https://ubuntu.com/server/docs/tutorial/welcome-to-the-terminal/), [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html)

<a id="subapartado-2-2"></a>

### 2.2. Crear, leer, mover y borrar

Al trabajar con archivos conviene usar una carpeta de práctica. `mkdir` crea directorios; `cp` copia, `mv` mueve o renombra y `rm` elimina sin papelera. `cat`, `head`, `tail` y `less` ayudan a leer archivos de distinto tamaño.

#### 2.2.1. Operaciones y destino

Copiar crea otro archivo con contenido propio; mover dentro de un mismo sistema de archivos puede renombrar una entrada sin copiar datos. Eliminar un nombre no siempre libera el espacio de inmediato: un proceso puede mantener abierto el archivo.

#### 2.2.2. Verificación y borrado

`--` separa opciones de nombres que puedan empezar por guion. Después de cada cambio conviene comprobar el resultado.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** crear, copiar, mover y borrar archivos desechables, comprobando cada destino. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Error frecuente

- Usar `rm -r` sin verificar la ruta expandida.

#### 💡 Resumen

Confirma destino y resultado de cada operación.

#### 🔗 Contenido relacionado

- [copias de seguridad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-9)

#### 📚 Fuentes

- [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html)

<a id="subapartado-2-3"></a>

### 2.3. Patrones, enlaces y metadatos

La shell expande `*.txt` a nombres coincidentes antes de invocar un programa. Los nombres que empiezan por punto suelen ocultarse en una lista normal; `ls -a` los muestra. Un enlace simbólico guarda una ruta hacia otro archivo; un enlace duro es otra entrada para el mismo objeto dentro de un sistema de archivos compatible.

#### 2.3.1. Patrones y nombres

Los comodines se aplican a nombres, no al contenido. Si un patrón no encuentra coincidencias, Bash puede dejarlo literal según su configuración; conviene inspeccionar su expansión antes de una operación destructiva. Los enlaces simbólicos pueden cruzar sistemas de archivos y apuntar a destinos inexistentes.

#### 2.3.2. Enlaces y metadatos

`stat` informa de tamaño, permisos y marcas de tiempo.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** comparar un patrón, un enlace simbólico y uno duro en un árbol de prueba. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Error frecuente

- Confundir un enlace simbólico con una copia: si desaparece su destino, el enlace puede quedar roto.

#### 💡 Resumen

Nombre, contenido, enlace y metadatos no son lo mismo.

#### 🔗 Contenido relacionado

- [permisos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#apartado-4)

#### 📚 Fuentes

- [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html)

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** árbol con rutas absolutas, relativas y enlace simbólico para ver cómo cambia la referencia.
>
> **TODO — Vídeo:** recorrido por un árbol desechable para ver el efecto de copiar y mover.

---

<a id="apartado-3"></a>

## 3. Flujos de datos y procesamiento de texto

¿Por dónde entran y salen los datos y cómo se convierten en información útil? Este apartado reúne **Tres flujos y redirecciones**, **Tuberías** y **Búsqueda y transformación**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Entrada"] --> B["Proceso"] --> C["Salida normal"]
    B --> D["Errores"]
    C --> E["Filtro siguiente"]
```

<a id="subapartado-3-1"></a>

### 3.1. Tres flujos y redirecciones

Un proceso suele recibir datos por la entrada estándar (descriptor 0) y escribir por la salida estándar (1) o de error (2). `>` crea o **trunca** un archivo de salida; `>>` agrega; `2>` redirige errores. El orden de las redirecciones importa.

#### 3.1.1. Descriptores estándar

Las redirecciones las prepara la shell antes de iniciar el comando. Una salida enviada a archivo puede dejar de aparecer en pantalla, y un proceso puede fallar aunque haya producido datos parciales. Separar salida normal y diagnósticos facilita analizar cada flujo.

| Descriptor | Flujo habitual | Pregunta útil |
|---|---|---|
| `0` | Entrada estándar | ¿De dónde lee? |
| `1` | Salida estándar | ¿Dónde van los datos? |
| `2` | Error estándar | ¿Dónde van los diagnósticos? |

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** separar datos y diagnósticos en dos archivos de prueba y observar el efecto de sobrescribir o añadir. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Error frecuente

- Usar `>` sobre un archivo que se quería conservar.

#### 💡 Resumen

Decide por separado dónde irán datos y diagnósticos.

#### 🔗 Contenido relacionado

- [códigos de salida en Bash](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#apartado-8)

#### 📚 Fuentes

- [manual de Bash, redirecciones](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)

<a id="subapartado-3-2"></a>

### 3.2. Tuberías

`|` conecta la salida estándar de un comando con la entrada estándar del siguiente. El flujo de error no entra en la tubería salvo que se redirija de forma explícita. `tee` permite ver y guardar simultáneamente.

#### 3.2.1. Conexión de procesos

Una tubería procesa datos sin un archivo intermedio. En Bash, el estado de la tubería suele ser el del último comando; `pipefail` cambia esa regla para permitir detectar fallos de componentes anteriores.

#### 3.2.2. Estado y orden de filtros

`sort` agrupa líneas iguales antes de que `uniq -c` cuente las repeticiones contiguas.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** encadenar filtros sobre un registro de ejemplo y detectar un fallo en una etapa anterior. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Error frecuente

- Usar `uniq` sobre datos sin ordenar y esperar un recuento global.

#### 💡 Resumen

Una tubería compone transformaciones pequeñas con un orden deliberado.

#### 🔗 Contenido relacionado

- [scripts Bash](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#apartado-8)

#### 📚 Fuentes

- [manual de Bash](https://www.gnu.org/software/bash/manual/bash.html), [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html)

<a id="subapartado-3-3"></a>

### 3.3. Búsqueda y transformación

`grep` selecciona líneas; `cut` extrae campos; `sort` y `uniq` ordenan y agrupan; `wc` cuenta. `find` recorre rutas. Para nombres con espacios o saltos de línea, usa terminación nula cuando encadenes `find` con herramientas que la admitan.

#### 3.3.1. Herramientas según el dato

Las expresiones regulares de `grep` describen contenido; los glob de la shell describen nombres de archivo. `sort` puede variar su orden según la locale. Una transformación fiable documenta las condiciones que afectan a su resultado.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** filtrar un registro de ejemplo y comparar búsqueda de contenido con búsqueda de nombres. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Error frecuente

- Analizar registros usando únicamente espacios como separadores sin comprobar su formato.

#### 💡 Resumen

Primero conoce la estructura del dato, luego elige el filtro.

#### 🔗 Contenido relacionado

- [diagnóstico de procesos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#apartado-5)

#### 📚 Fuentes

- [manual de GNU grep](https://www.gnu.org/software/grep/manual/grep.html), [manual de GNU findutils](https://www.gnu.org/software/findutils/manual/html_mono/find.html)

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** tres flujos estándar y una tubería para seguir datos y diagnósticos.
>
> **TODO — Vídeo:** ejecución del filtrado de un registro con redirecciones observables.

---

## 🧭 Navegación

- ➡️ [Identidad, software y procesos](Linux-Sistema)
- Sigue el [índice maestro](#indice-maestro) para abrir cualquiera de las hojas.
- 🏠 [Inicio de la wiki de Programación](Home)
