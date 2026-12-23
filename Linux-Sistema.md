# 🐧 Linux — Identidad, software y procesos

> **Referencia:** Ubuntu 24.04 LTS. Los conceptos generales se distinguen de los procedimientos específicos de Ubuntu. La edición actual desarrolla teoría; las prácticas, scripts y vídeos están planificados.

⬅️ [Primer contacto: terminal, archivos y datos](Linux) · ➡️ [Red, servicios y entorno](Linux-Red-y-Servicios)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Bloque | Identidad, software y procesos |
| Antes de leer | [Primer contacto: terminal, archivos y datos](Linux) |
| Al terminar | Explicar qué identidad usa un proceso, cómo se concede acceso y cómo se investiga un síntoma de recursos. |

## 🧭 Antes de leer

Retoma rutas y redirecciones: los permisos se aplican a archivos y los procesos producen salidas que pueden inspeccionarse.

## 📑 Índice de esta hoja

- [4. Usuarios, permisos y software](#apartado-4)

  - [4.1. Identidad, grupos y privilegios](#subapartado-4-1)

  - [4.2. Permisos de archivos y directorios](#subapartado-4-2)

  - [4.3. Paquetes y archivos comprimidos](#subapartado-4-3)

- [5. Procesos y diagnóstico del sistema](#apartado-5)

  - [5.1. Procesos, trabajos y señales](#subapartado-5-1)

  - [5.2. Recursos y dispositivos](#subapartado-5-2)

  - [5.3. Diagnóstico basado en evidencia](#subapartado-5-3)

<a id="apartado-4"></a>

## 4. Usuarios, permisos y software

¿Quién puede hacer qué y de dónde procede el software instalado? Este apartado reúne **Identidad, grupos y privilegios**, **Permisos de archivos y directorios** y **Paquetes y archivos comprimidos**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Identidad y grupos"] --> B["Permisos y privilegios"]
    C["Fuentes APT"] --> D["Paquetes"]
    B --> E["Acceso efectivo"]
    D --> E
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-4-1" "Ir al subapartado 4.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-4-2" "Ir al subapartado 4.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-4-3" "Ir al subapartado 4.3"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-4-3" "Ir al subapartado 4.3"
    click E "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-4-2" "Ir al subapartado 4.2"
```

<a id="subapartado-4-1"></a>

### 4.1. Identidad, grupos y privilegios

Linux identifica procesos y archivos mediante usuarios y grupos. La cuenta `root` dispone de privilegios administrativos; `sudo` permite ejecutar una orden autorizada con otros privilegios, normalmente los de `root`. Conviene inspeccionar la identidad antes de cambiar permisos.

#### 4.1.1. Identidad efectiva

La identidad que importa para el acceso no siempre coincide con el nombre visible en el prompt: un proceso puede ejecutarse con otra identidad o pertenecer a varios grupos. `sudo` debe aplicarse a una acción concreta y verificable, no a una sesión completa por comodidad.

#### 4.1.2. Elevación justificada

`getent` consulta las bases de identidades configuradas, que pueden incluir fuentes externas. En Ubuntu, `adduser` y `addgroup` gestionan cuentas locales cuando hay una necesidad real; crear usuarios modifica el sistema y se practica mejor en una máquina virtual.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** inspeccionar identidad y grupos en una máquina virtual antes de una operación administrativa reversible. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Usar `sudo` para resolver un problema que solo requiere trabajar en una carpeta propia | Averigua qué permiso falta y usa una cuenta ordinaria para tareas propias. |

#### 💡 Resumen

Averigua quién ejecuta una orden y qué privilegios necesita.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [seguridad cotidiana](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-10) | Aplica el principio de mínimos privilegios a cuentas y procesos. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, gestión de usuarios](https://ubuntu.com/server/docs/security-users/) | Cuentas, grupos y uso de `sudo` en Ubuntu. |

<a id="subapartado-4-2"></a>

### 4.2. Permisos de archivos y directorios

Los permisos básicos se expresan para propietario (`u`), grupo (`g`) y otros (`o`) con lectura (`r`), escritura (`w`) y ejecución o búsqueda (`x`). En un directorio, `x` permite atravesarlo; `w` junto con `x` permite modificar sus entradas, aunque el archivo interior no sea escribible.

#### 4.2.1. Permisos básicos

En un archivo, `r` permite leer contenido, `w` modificarlo y `x` ejecutarlo cuando el formato y el sistema lo permiten. En un directorio, `r` permite listar nombres, `x` atravesarlo y `w` modificar entradas junto con `x`. Las ACL pueden añadir reglas cuando el esquema propietario-grupo-otros no basta.

| Permiso | En archivo | En directorio |
|---|---|---|
| `r` | Leer contenido | Listar nombres |
| `w` | Modificar contenido | Crear o retirar entradas junto con `x` |
| `x` | Ejecutar cuando proceda | Atravesar y buscar una entrada |

#### 4.2.2. Directorios, umask y ACL

`chmod` modifica permisos; `chown` cambia propietario y suele requerir privilegios. `umask` influye en los permisos iniciales.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** diagnosticar un acceso denegado a un archivo y a un directorio sin recurrir a permisos globales. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Aplicar `chmod 777` para evitar investigar quién necesita acceso | Identifica al usuario o grupo que necesita acceso y concede solo los permisos necesarios. |

#### 💡 Resumen

Concede el permiso mínimo al sujeto correcto.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [archivos y enlaces](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#apartado-2) | Sitúa los permisos en el árbol de archivos y sus enlaces. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [GNU Coreutils, permisos](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html) | Permisos de archivo y directorio. |
| [Ubuntu, usuarios](https://ubuntu.com/server/docs/security-users/) | Gestión de usuarios en Ubuntu. |

<a id="subapartado-4-3"></a>

### 4.3. Paquetes y archivos comprimidos

Ubuntu usa APT para consultar repositorios y gestionar paquetes. `apt update` actualiza el índice local de paquetes; `apt upgrade` actualiza paquetes instalados conforme a ese índice. Antes de instalar, conviene inspeccionar el nombre y la procedencia del paquete.

#### 4.3.1. Índice y paquetes APT

APT obtiene metadatos de fuentes configuradas y resuelve dependencias al instalar o actualizar. El origen del paquete importa: añadir una fuente externa cambia a quién se confía software del sistema.

#### 4.3.2. Archivado y restauración

Un archivo `tar` agrupa entradas; la compresión puede reducir su tamaño. Consultar la lista permite reconocer las rutas incluidas, pero no demuestra que una restauración completa funcione. Esa prueba se hará con datos desechables y comprobará el contenido recuperado.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** consultar procedencia de un paquete e instalarlo y retirarlo en un entorno aislado; inspeccionar un archivo comprimido. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Confundir actualizar el índice (`update`) con instalar actualizaciones (`upgrade`) | `update` renueva el índice local; `upgrade` aplica actualizaciones a paquetes. |

#### 💡 Resumen

Consulta antes de instalar y verifica que una copia pueda leerse.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [copias y mantenimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-9) | Una copia requiere archivado y prueba de restauración. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, paquetes](https://ubuntu.com/server/docs/how-to/software/package-management/) | Diferencia entre `apt update` y `apt upgrade`. |
| [Ubuntu, copias con scripts](https://ubuntu.com/server/docs/reference/backups/) | Archivado y restauración de copias. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** matriz de permisos de archivo y directorio para distinguir lectura, escritura y búsqueda.
>
> **TODO — Vídeo:** diagnóstico de un permiso denegado antes de elevar privilegios.

---

<a id="apartado-5"></a>

## 5. Procesos y diagnóstico del sistema

¿Cómo pasar de un síntoma a una causa comprobable? Este apartado reúne **Procesos, trabajos y señales**, **Recursos y dispositivos** y **Diagnóstico basado en evidencia**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Síntoma"] --> B["Proceso y estado"] --> C["Recursos"] --> D["Registros"] --> E["Hipótesis comprobada"]
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-5-3" "Ir al subapartado 5.3"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-5-1" "Ir al subapartado 5.1"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-5-2" "Ir al subapartado 5.2"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-5-3" "Ir al subapartado 5.3"
    click E "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#subapartado-5-3" "Ir al subapartado 5.3"
```

<a id="subapartado-5-1"></a>

### 5.1. Procesos, trabajos y señales

Un proceso tiene un identificador (PID), un proceso padre y un estado. La shell puede mantener trabajos en primer plano o segundo plano. `Ctrl+C` suele enviar `SIGINT` al proceso en primer plano; `kill` envía una señal al PID indicado. `SIGTERM` solicita una terminación controlada, mientras `SIGKILL` no permite limpieza normal.

#### 5.1.1. Proceso y trabajo

Un trabajo es la forma en que una shell controla una o varias órdenes; un proceso es una entidad del sistema con PID. Una señal solicita una acción, pero no garantiza que el proceso haya terminado inmediatamente. La prioridad de planificación puede modificarse con `nice` o `renice`, sin que ello asigne recursos exclusivos.

#### 5.1.2. Señales y prioridad

`$!` representa el PID del último trabajo lanzado en segundo plano. El estado de salida permite saber si el proceso terminó con normalidad o por una señal.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** iniciar un proceso controlado, localizar su PID y solicitar su terminación normal. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Lanzar `kill -9` como primera respuesta sin investigar ni permitir limpieza | Identifica el PID y solicita primero una terminación que permita limpieza normal. |

#### 💡 Resumen

Identifica el proceso y empieza por la señal menos brusca.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [servicios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#apartado-7) | Los servicios ejecutan procesos y gestionan su ciclo de vida. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de Bash, control de trabajos](https://www.gnu.org/software/bash/manual/bash.html) | Control de trabajos de Bash. |
| [manual de Linux, señales](https://man7.org/linux/man-pages/man7/signal.7.html) | Significado de las señales de proceso. |

<a id="subapartado-5-2"></a>

### 5.2. Recursos y dispositivos

`ps` muestra procesos; `top` ofrece una vista dinámica. `free -h` resume memoria, `df -h` espacio por sistema de archivos y `lsblk` la estructura de dispositivos de bloques. Ninguna de estas mediciones por sí sola demuestra la causa de un problema.

#### 5.2.1. Vistas del consumo

La memoria disponible no equivale a memoria totalmente libre: el kernel usa cachés que puede recuperar. En almacenamiento, `df` observa espacio del sistema de archivos y `du` estima los bloques atribuidos a una ruta. Esta diferencia ayuda a investigar archivos borrados que siguen abiertos por un proceso.

| Vista | Qué responde |
|---|---|
| `ps` / `top` | ¿Qué procesos están activos y qué recursos usan? |
| `free` | ¿Cuánta memoria está disponible? |
| `df` | ¿Qué espacio informa cada sistema de archivos? |
| `du` | ¿Qué uso estima una ruta? |

#### 5.2.2. Interpretar medidas juntas

Un proceso puede consumir CPU, esperar E/S o estar bloqueado; compara observaciones a lo largo del tiempo.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** observar CPU, memoria y espacio durante un proceso de prueba sin atribuir una causa a un solo indicador. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Interpretar toda memoria usada como pérdida de memoria sin tener en cuenta cachés | Compara memoria disponible, cachés y evolución temporal antes de concluir. |

#### 💡 Resumen

Reúne varias señales antes de concluir.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [almacenamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-9) | Relaciona medidas de espacio con dispositivos y montajes. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Linux `proc`](https://man7.org/linux/man-pages/man5/proc.5.html) | Datos de procesos expuestos por `/proc`. |
| [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html) | Mediciones de espacio con `df` y `du`. |

<a id="subapartado-5-3"></a>

### 5.3. Diagnóstico basado en evidencia

Parte de un síntoma reproducible: qué falló, cuándo, para qué usuario y con qué mensaje. Comprueba primero el código de salida, el estado del proceso y el espacio disponible; después consulta registros del servicio o del sistema si procede.

#### 5.3.1. Del síntoma a la hipótesis

Los registros deben leerse con hora, unidad y arranque pertinentes. Un mensaje puede ser consecuencia de otra falla anterior; conviene reconstruir la secuencia en vez de elegir la primera línea que contenga «error». Registrar qué se comprobó evita repetir pruebas y facilita deshacer cambios.

#### 5.3.2. Registros y cambios controlados

El acceso a algunos registros depende de los permisos. `journalctl -b` limita la consulta al arranque actual; `-p warning` filtra por prioridad.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** investigar un fallo reproducible registrando hora, estado, hipótesis y comprobación. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Cambiar varias configuraciones a la vez sin conservar el síntoma original | Conserva el síntoma inicial, formula una hipótesis y modifica una variable cada vez. |

#### 💡 Resumen

Registra hipótesis, comprobación y resultado antes de modificar el sistema.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [servicios y registros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#apartado-7) | El estado y los registros de una unidad aportan evidencia del fallo. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de `journalctl`](https://www.freedesktop.org/software/systemd/man/255/journalctl.html) | Filtrado temporal y por unidad del journal. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** relación padre-hijo y estados relevantes de procesos para interpretar la inspección.
>
> **TODO — Vídeo:** investigación de un proceso de prueba que no responde hasta detenerlo con control.

---

## 🧭 Navegación

- ⬅️ [Primer contacto: terminal, archivos y datos](Linux)
- ➡️ [Red, servicios y entorno](Linux-Red-y-Servicios)
- 🐧 [Volver al índice maestro de Linux](Linux#indice-maestro)
- 🏠 [Inicio de la wiki de Programación](Home)
