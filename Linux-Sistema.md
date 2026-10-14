# Linux — usuarios, software y procesos

> Anterior: [terminal, archivos y flujos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)

## Índice de esta página

1. [Usuarios, permisos y software](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#4-usuarios-permisos-y-software)
2. [Procesos y diagnóstico del sistema](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#5-procesos-y-diagnostico-del-sistema)

<a name="4-usuarios-permisos-y-software"></a>

## 4. Usuarios, permisos y software

### 4.1. Identidad, grupos y privilegios

Linux identifica procesos y archivos mediante usuarios y grupos. La cuenta `root` dispone de privilegios administrativos; `sudo` permite ejecutar una orden autorizada con otros privilegios, normalmente los de `root`. Conviene inspeccionar la identidad antes de cambiar permisos.

La identidad que importa para el acceso no siempre coincide con el nombre visible en el prompt: un proceso puede ejecutarse con otra identidad o pertenecer a varios grupos. `sudo` debe aplicarse a una acción concreta y verificable, no a una sesión completa por comodidad.

> **Ejemplo previsto:** se hará en el futuro.

`getent` consulta las bases de identidades configuradas, que pueden incluir fuentes externas. En Ubuntu, `adduser` y `addgroup` gestionan cuentas locales cuando hay una necesidad real; crear usuarios modifica el sistema y se practica mejor en una máquina virtual. **Error frecuente:** usar `sudo` para resolver un problema que solo requiere trabajar en una carpeta propia. **En resumen:** averigua quién ejecuta una orden y qué privilegios necesita. **Relacionado:** [seguridad cotidiana](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#10-seguridad-y-operacion-cotidiana). [Fuente: Ubuntu, gestión de usuarios](https://ubuntu.com/server/docs/security-users/).

### 4.2. Permisos de archivos y directorios

Los permisos básicos se expresan para propietario (`u`), grupo (`g`) y otros (`o`) con lectura (`r`), escritura (`w`) y ejecución o búsqueda (`x`). En un directorio, `x` permite atravesarlo; `w` junto con `x` permite modificar sus entradas, aunque el archivo interior no sea escribible.

En un archivo, `r` permite leer contenido, `w` modificarlo y `x` ejecutarlo cuando el formato y el sistema lo permiten. En un directorio, `r` permite listar nombres, `x` atravesarlo y `w` modificar entradas junto con `x`. Las ACL pueden añadir reglas cuando el esquema propietario-grupo-otros no basta.

> **Ejemplo previsto:** se hará en el futuro.

`chmod` modifica permisos; `chown` cambia propietario y suele requerir privilegios. `umask` influye en los permisos iniciales. **Error frecuente:** aplicar `chmod 777` para evitar investigar quién necesita acceso. **En resumen:** concede el permiso mínimo al sujeto correcto. **Relacionado:** [archivos y enlaces](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-sistema-de-archivos-y-operaciones-con-archivos). [Fuentes: GNU Coreutils, permisos](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html), [Ubuntu, usuarios](https://ubuntu.com/server/docs/security-users/).

### 4.3. Paquetes y archivos comprimidos

Ubuntu usa APT para consultar repositorios y gestionar paquetes. `apt update` actualiza el índice local de paquetes; `apt upgrade` actualiza paquetes instalados conforme a ese índice. Antes de instalar, conviene inspeccionar el nombre y la procedencia del paquete.

APT obtiene metadatos de fuentes configuradas y resuelve dependencias al instalar o actualizar. El origen del paquete importa: añadir una fuente externa cambia a quién se confía software del sistema. Un archivo `tar` agrupa entradas; la compresión reduce tamaño, pero ni el archivado ni una suma de comprobación reemplazan una prueba de restauración.

> **Ejemplo previsto:** se hará en el futuro.

El archivado y la compresión pueden practicarse con datos desechables. La lista de entradas de un archivo comprimido permite revisar su contenido sin restaurarlo, aunque no demuestra que la recuperación completa funcione.

La lista del archivo no equivale a comprobar una restauración. **Error frecuente:** confundir actualizar el índice (`update`) con instalar actualizaciones (`upgrade`). **En resumen:** consulta antes de instalar y verifica que una copia pueda leerse. **Relacionado:** [copias y mantenimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#9-arranque-almacenamiento-y-mantenimiento). [Fuentes: Ubuntu, paquetes](https://ubuntu.com/server/docs/how-to/software/package-management/), [Ubuntu, copias con scripts](https://ubuntu.com/server/docs/reference/backups/).

### Ejemplo integrado del apartado

Se hará en el futuro.

<a name="5-procesos-y-diagnostico-del-sistema"></a>

## 5. Procesos y diagnóstico del sistema

### 5.1. Procesos, trabajos y señales

Un proceso tiene un identificador (PID), un proceso padre y un estado. La shell puede mantener trabajos en primer plano o segundo plano. `Ctrl+C` suele enviar `SIGINT` al proceso en primer plano; `kill` envía una señal al PID indicado. `SIGTERM` solicita una terminación controlada, mientras `SIGKILL` no permite limpieza normal.

Un trabajo es la forma en que una shell controla una o varias órdenes; un proceso es una entidad del sistema con PID. Una señal solicita una acción, pero no garantiza que el proceso haya terminado inmediatamente. La prioridad de planificación puede modificarse con `nice` o `renice`, sin que ello asigne recursos exclusivos.

> **Ejemplo previsto:** se hará en el futuro.

`$!` representa el PID del último trabajo lanzado en segundo plano. El estado de salida permite saber si el proceso terminó con normalidad o por una señal. **Error frecuente:** lanzar `kill -9` como primera respuesta sin investigar ni permitir limpieza. **En resumen:** identifica el proceso y empieza por la señal menos brusca. **Relacionado:** [servicios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#7-servicios-entorno-y-configuracion-de-shell). [Fuentes: manual de Bash, control de trabajos](https://www.gnu.org/software/bash/manual/bash.html), [manual de Linux, señales](https://man7.org/linux/man-pages/man7/signal.7.html).

### 5.2. Recursos y dispositivos

`ps` muestra procesos; `top` ofrece una vista dinámica. `free -h` resume memoria, `df -h` espacio por sistema de archivos y `lsblk` la estructura de dispositivos de bloques. Ninguna de estas mediciones por sí sola demuestra la causa de un problema.

La memoria disponible no equivale a memoria totalmente libre: el kernel usa cachés que puede recuperar. En almacenamiento, `df` observa espacio del sistema de archivos y `du` estima los bloques atribuidos a una ruta. Esta diferencia ayuda a investigar archivos borrados que siguen abiertos por un proceso.

> **Ejemplo previsto:** se hará en el futuro.

Un proceso puede consumir CPU, esperar E/S o estar bloqueado; compara observaciones a lo largo del tiempo. **Error frecuente:** interpretar toda memoria usada como pérdida de memoria sin tener en cuenta cachés. **En resumen:** reúne varias señales antes de concluir. **Relacionado:** [almacenamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#9-arranque-almacenamiento-y-mantenimiento). [Fuentes: Linux `proc`](https://man7.org/linux/man-pages/man5/proc.5.html), [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html).

### 5.3. Diagnóstico basado en evidencia

Parte de un síntoma reproducible: qué falló, cuándo, para qué usuario y con qué mensaje. Comprueba primero el código de salida, el estado del proceso y el espacio disponible; después consulta registros del servicio o del sistema si procede.

Los registros deben leerse con hora, unidad y arranque pertinentes. Un mensaje puede ser consecuencia de otra falla anterior; conviene reconstruir la secuencia en vez de elegir la primera línea que contenga «error». Registrar qué se comprobó evita repetir pruebas y facilita deshacer cambios.

> **Ejemplo previsto:** se hará en el futuro.

El acceso a algunos registros depende de los permisos. `journalctl -b` limita la consulta al arranque actual; `-p warning` filtra por prioridad. **Error frecuente:** cambiar varias configuraciones a la vez sin conservar el síntoma original. **En resumen:** registra hipótesis, comprobación y resultado antes de modificar el sistema. **Relacionado:** [servicios y registros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#7-servicios-entorno-y-configuracion-de-shell). [Fuente: manual de `journalctl`](https://www.freedesktop.org/software/systemd/man/255/journalctl.html).

### Ejemplo integrado del apartado

Se hará en el futuro.

## Navegación

- Anterior: [terminal, archivos y flujos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
- Siguiente: [red, servicios y entorno](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios)
