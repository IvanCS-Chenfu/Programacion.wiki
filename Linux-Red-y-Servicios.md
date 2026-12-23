# 🐧 Linux — Red, servicios y entorno

> **Referencia:** Ubuntu 24.04 LTS. Los conceptos generales se distinguen de los procedimientos específicos de Ubuntu. La edición actual desarrolla teoría; las prácticas, scripts y vídeos están planificados.

⬅️ [Identidad, software y procesos](Linux-Sistema) · ➡️ [Bash y automatización](Linux-Bash)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Bloque | Red, servicios y entorno |
| Antes de leer | [Identidad, software y procesos](Linux-Sistema) |
| Al terminar | Separar un problema de resolución, conectividad, escucha, autenticación o estado del servicio. |

## 🧭 Antes de leer

Necesitarás reconocer procesos, usuarios y permisos. Una sesión remota y una unidad de systemd usan esas mismas bases.

## 📑 Índice de esta hoja

- [6. Red y acceso remoto](#apartado-6)

  - [6.1. Dirección, ruta, DNS y puerto](#subapartado-6-1)

  - [6.2. Conexiones y puertos locales](#subapartado-6-2)

  - [6.3. SSH y transferencia](#subapartado-6-3)

- [7. Servicios, entorno y configuración de shell](#apartado-7)

  - [7.1. Unidades y estado de servicios](#subapartado-7-1)

  - [7.2. Registros con `journalctl`](#subapartado-7-2)

  - [7.3. Variables, `PATH` y archivos de inicio](#subapartado-7-3)

<a id="apartado-6"></a>

## 6. Red y acceso remoto

¿Dónde se interrumpe una conexión y cómo se identifica el servidor correcto? Este apartado reúne **Dirección, ruta, DNS y puerto**, **Conexiones y puertos locales** y **SSH y transferencia**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Nombre DNS"] --> B["Dirección y ruta"] --> C["Puerto y escucha"] --> D["SSH y autenticación"]
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#subapartado-6-1" "Ir al subapartado 6.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#subapartado-6-1" "Ir al subapartado 6.1"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#subapartado-6-2" "Ir al subapartado 6.2"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#subapartado-6-3" "Ir al subapartado 6.3"
```

<a id="subapartado-6-1"></a>

### 6.1. Dirección, ruta, DNS y puerto

Una dirección IP identifica una interfaz en una red. La tabla de rutas indica por dónde se envían paquetes; DNS traduce nombres a direcciones; un puerto distingue servicios en un host. Para investigar conectividad, se comprueba cada capa por separado.

<a id="subsubapartado-6-1-1"></a>

#### 6.1.1. Capas de una conexión

Una conexión puede fallar aunque DNS resuelva: quizá no exista ruta hacia el destino, el servicio no escuche o una regla filtre el tráfico. También puede ocurrir lo contrario: una dirección IP responde mientras falla la resolución del nombre. Separar esas observaciones acota el problema.

| Etapa | Si falla, investiga |
|---|---|
| Nombre → dirección | Resolución DNS |
| Dirección → destino | Ruta y conectividad |
| Destino → servicio | Puerto, escucha y filtrado |

<a id="subsubapartado-6-1-2"></a>

#### 6.1.2. Diagnóstico por etapas

La configuración de red de Ubuntu puede estar gestionada por componentes distintos según la instalación. No edites archivos de red ni reinicies servicios a ciegas en una sesión remota.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** distinguir en un servicio de prueba un fallo de DNS, de ruta y de puerto. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Atribuir a DNS cualquier fallo de conexión sin probar primero dirección, ruta y servicio | Comprueba por separado resolución de nombre, ruta y disponibilidad del servicio. |

#### 💡 Resumen

Separa resolución de nombres, llegada al host y disponibilidad del puerto.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [servicios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#apartado-7) | Un puerto solo tiene sentido junto al servicio que escucha. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, conceptos de red](https://ubuntu.com/server/docs/explanation/networking/networking-key-concepts/) | Relación entre dirección IP, DNS, ruta y servicio. |
| [manual de `ip`](https://man7.org/linux/man-pages/man8/ip.8.html) | Inspección de direcciones y rutas IP. |

<a id="subapartado-6-2"></a>

### 6.2. Conexiones y puertos locales

Un proceso que escucha en un puerto puede aceptar conexiones según su dirección de escucha, la red y el firewall. `ss` permite ver sockets sin modificar la configuración.

#### 6.2.1. Escucha local y externa

TCP establece una conexión; UDP no sigue el mismo modelo de conexión. Una aplicación que escucha en todas las interfaces tiene una superficie de acceso diferente de otra limitada a loopback. El puerto identifica un extremo del servicio, pero no garantiza que una aplicación responda correctamente.

#### 6.2.2. Observación de sockets

`-l` muestra sockets en escucha; `-n` conserva direcciones y puertos numéricos. Para identificar procesos ajenos quizá hagan falta privilegios con `ss -tulnp`.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** comparar la escucha en loopback con la escucha en una interfaz de red. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Asumir que un servicio accesible en `127.0.0.1` también lo es desde otra máquina | Comprueba dirección de escucha y acceso desde otro equipo de prueba. |

#### 💡 Resumen

Dirección de escucha y reglas de red son comprobaciones distintas.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [seguridad de servicios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-10) | Relaciona sockets visibles con la exposición de servicios. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, puertos abiertos](https://documentation.ubuntu.com/security/security-features/network/open-ports/) | Identificación de puertos abiertos en Ubuntu. |
| [manual de `ss`](https://man7.org/linux/man-pages/man8/ss.8.html) | Inspección de sockets con `ss`. |

<a id="subapartado-6-3"></a>

### 6.3. SSH y transferencia

SSH ofrece una sesión remota cifrada. El cliente y el servidor son componentes distintos: tener el comando `ssh` no significa que la máquina acepte conexiones entrantes. Usa un servidor de prueba bajo tu control y verifica su identidad antes de aceptar una clave de host nueva.

#### 6.3.1. Servidor y cliente SSH

La clave de host identifica al servidor y se recuerda en `known_hosts`; la clave de usuario sirve para autenticarse. Son funciones distintas. Una transferencia con `scp` depende tanto de la autenticación como de los permisos del directorio de destino. Antes de habilitar el servidor SSH, revisa quién podrá conectarse y desde qué red.

#### 6.3.2. Identidad y transferencia

Una conexión real requiere identificar correctamente usuario y servidor. La autenticación puede usar claves o contraseña según la configuración del servidor.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** conectar dos máquinas de prueba, verificar la clave de host y copiar un archivo comprobando el destino. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Desactivar la comprobación de claves de host para silenciar una advertencia sin investigar su causa | Verifica la identidad del servidor antes de aceptar o reemplazar su clave de host. |

#### 💡 Resumen

Confirma destino, identidad y ruta de copia.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [permisos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#apartado-4) | La sesión y la copia remotas dependen también de permisos. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, servidor OpenSSH](https://ubuntu.com/server/docs/openssh-server/) | Cliente, servidor y transferencia con OpenSSH. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** recorrido DNS, dirección, ruta y puerto para separar fallos de conexión.
>
> **TODO — Vídeo:** sesión SSH y transferencia entre máquinas de prueba con comprobación de destino.

---

<a id="apartado-7"></a>

## 7. Servicios, entorno y configuración de shell

¿Qué cambia en el sistema y qué pertenece solo a una sesión de shell? Este apartado reúne **Unidades y estado de servicios**, **Registros con `journalctl`** y **Variables, `PATH` y archivos de inicio**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Unidad de systemd"] --> B["Proceso y estado"] --> C["Journal"]
    D["Bash y entorno"] --> E["PATH y resolución"]
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#subapartado-7-1" "Ir al subapartado 7.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#subapartado-7-1" "Ir al subapartado 7.1"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#subapartado-7-2" "Ir al subapartado 7.2"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#subapartado-7-3" "Ir al subapartado 7.3"
    click E "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#subapartado-7-3" "Ir al subapartado 7.3"
```

<a id="subapartado-7-1"></a>

### 7.1. Unidades y estado de servicios

`systemd` gestiona unidades, entre ellas servicios y timers. `systemctl status` muestra el estado actual; `enable` configura el arranque automático, que es distinto de `start`, que intenta iniciar el servicio ahora. Antes de cambiar un servicio, conviene consultar su estado y dependencias.

#### 7.1.1. Unidad y proceso

Las unidades expresan relaciones de dependencia y orden de inicio. Una unidad puede estar cargada pero inactiva, activa pero no habilitada para el próximo arranque, o habilitada y fallar al arrancar. Por ello `status`, `is-enabled` y los registros responden preguntas diferentes.

| Pregunta | Vista |
|---|---|
| ¿Está funcionando ahora? | Estado de la unidad |
| ¿Se iniciará automáticamente? | Habilitación de la unidad |
| ¿Por qué falló? | Registros de la unidad |

#### 7.1.2. Estado actual y próximo arranque

En un contenedor o subsistema sin `systemd` como PID 1, `systemctl` puede no funcionar; usa una instalación normal o máquina virtual para esta práctica.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** consultar una unidad de prueba y contrastar estado actual con habilitación al arranque. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Interpretar `enabled` como prueba de que el servicio está funcionando | Consulta el estado actual y la habilitación de arranque por separado. |

#### 💡 Resumen

Distingue configuración de arranque, estado actual y resultado observado.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [arranque](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-9) | La habilitación determina parte del comportamiento al arrancar. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de `systemctl`](https://www.freedesktop.org/software/systemd/man/255/systemctl.html) | Diferencia entre estado, inicio y habilitación de unidades. |

<a id="subapartado-7-2"></a>

### 7.2. Registros con `journalctl`

El journal recoge mensajes de unidades y procesos que lo usan. Conviene filtrar por unidad, arranque o intervalo temporal antes de leer grandes volúmenes de registros.

#### 7.2.1. Origen y alcance del journal

El journal facilita filtrar por unidad y por arranque, pero el tiempo de conservación depende de la configuración y del espacio disponible. Para investigar un fallo antiguo puede ser necesario revisar registros persistentes o archivos bajo `/var/log`. Un extracto aislado no debe perder el contexto temporal.

#### 7.2.2. Contexto temporal del error

Si el journal informa de un error, conserva su hora y contexto y compáralos con el estado de la unidad. Un registro antiguo puede no explicar un fallo actual.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** filtrar los mensajes de una unidad y relacionarlos con el arranque y la hora del fallo. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Reiniciar un servicio antes de leer el error y perder el contexto inmediato | Lee y conserva los mensajes de la ventana temporal del fallo antes de reiniciar. |

#### 💡 Resumen

Une síntoma, estado y registro en la misma ventana temporal.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [diagnóstico](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#apartado-5) | Los registros permiten comprobar hipótesis de diagnóstico. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de `journalctl`](https://www.freedesktop.org/software/systemd/man/255/journalctl.html) | Consulta y filtrado de registros del journal. |

<a id="subapartado-7-3"></a>

### 7.3. Variables, `PATH` y archivos de inicio

Una variable de shell vive en la shell actual; con `export` puede pasar al entorno de procesos hijos. `PATH` enumera directorios donde la shell busca ejecutables por nombre. `type -a` permite ver qué encontrará Bash.

#### 7.3.1. Variables y procesos hijos

Una asignación de variable afecta a la shell que la realiza; `export` la incluye en el entorno de procesos hijos, pero no modifica procesos ya iniciados. Un alias suele ser una comodidad interactiva, mientras una función puede expresar una operación con parámetros. Los archivos de inicio se eligen según la forma de abrir Bash.

#### 7.3.2. PATH y archivos de inicio

En Bash interactivo se suele usar `~/.bashrc` para aliases y funciones personales. La lectura de archivos de inicio depende de si la shell es interactiva y de login; comprueba el caso concreto antes de editar.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** crear una función temporal y comprobar qué entorno y ruta de búsqueda recibe un proceso hijo. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Añadir `.` a `PATH` o anteponer rutas no confiables, permitiendo ejecutar archivos inesperados | Mantén en `PATH` directorios confiables y comprueba qué ejecutable se resolverá. |

#### 💡 Resumen

Identifica el alcance de una variable y la ruta real del comando.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [scripts](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#apartado-8) | Los scripts reciben un entorno que puede diferir del interactivo. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de Bash, entorno y archivos de inicio](https://www.gnu.org/software/bash/manual/bash.html) | Entorno, búsqueda en `PATH` y archivos de inicio de Bash. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** relación unidad-proceso-journal y búsqueda en PATH para separar sistema y sesión.
>
> **TODO — Vídeo:** diagnóstico de un servicio de prueba desde su estado hasta el registro pertinente.

---

## 🧭 Navegación

- ⬅️ [Identidad, software y procesos](Linux-Sistema)
- ➡️ [Bash y automatización](Linux-Bash)
- 🐧 [Volver al índice maestro de Linux](Linux#indice-maestro)
- 🏠 [Inicio de la wiki de Programación](Home)
