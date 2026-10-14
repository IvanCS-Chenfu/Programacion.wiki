# Linux — red, servicios y entorno

> Anterior: [usuarios, software y procesos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema)

## Índice de esta página

1. [Red y acceso remoto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#6-red-y-acceso-remoto)
2. [Servicios, entorno y configuración de shell](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#7-servicios-entorno-y-configuracion-de-shell)

<a name="6-red-y-acceso-remoto"></a>

## 6. Red y acceso remoto

### 6.1. Dirección, ruta, DNS y puerto

Una dirección IP identifica una interfaz en una red. La tabla de rutas indica por dónde se envían paquetes; DNS traduce nombres a direcciones; un puerto distingue servicios en un host. Para investigar conectividad, se comprueba cada capa por separado.

Una conexión puede fallar aunque DNS resuelva: quizá no exista ruta hacia el destino, el servicio no escuche o una regla filtre el tráfico. También puede ocurrir lo contrario: una dirección IP responde mientras falla la resolución del nombre. Separar esas observaciones acota el problema.

> **Ejemplo previsto:** se hará en el futuro.

La configuración de red de Ubuntu puede estar gestionada por componentes distintos según la instalación. No edites archivos de red ni reinicies servicios a ciegas en una sesión remota. **Error frecuente:** atribuir a DNS cualquier fallo de conexión sin probar primero dirección, ruta y servicio. **En resumen:** separa resolución de nombres, llegada al host y disponibilidad del puerto. **Relacionado:** [servicios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#7-servicios-entorno-y-configuracion-de-shell). [Fuentes: Ubuntu, introducción a la terminal](https://ubuntu.com/server/docs/tutorial/welcome-to-the-terminal/), [manual de `ip`](https://man7.org/linux/man-pages/man8/ip.8.html).

### 6.2. Conexiones y puertos locales

Un proceso que escucha en un puerto puede aceptar conexiones según su dirección de escucha, la red y el firewall. `ss` permite ver sockets sin modificar la configuración.

TCP establece una conexión; UDP no sigue el mismo modelo de conexión. Una aplicación que escucha en todas las interfaces tiene una superficie de acceso diferente de otra limitada a loopback. El puerto identifica un extremo del servicio, pero no garantiza que una aplicación responda correctamente.

> **Ejemplo previsto:** se hará en el futuro.

`-l` muestra sockets en escucha; `-n` conserva direcciones y puertos numéricos. Para identificar procesos ajenos quizá hagan falta privilegios con `ss -tulnp`. **Error frecuente:** asumir que un servicio accesible en `127.0.0.1` también lo es desde otra máquina. **En resumen:** dirección de escucha y reglas de red son comprobaciones distintas. **Relacionado:** [seguridad de servicios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#10-seguridad-y-operacion-cotidiana). [Fuentes: Ubuntu, puertos abiertos](https://documentation.ubuntu.com/security/security-features/network/open-ports/), [manual de `ss`](https://man7.org/linux/man-pages/man8/ss.8.html).

### 6.3. SSH y transferencia

SSH ofrece una sesión remota cifrada. El cliente y el servidor son componentes distintos: tener el comando `ssh` no significa que la máquina acepte conexiones entrantes. Usa un servidor de prueba bajo tu control y verifica su identidad antes de aceptar una clave de host nueva.

La clave de host identifica al servidor y se recuerda en `known_hosts`; la clave de usuario sirve para autenticarse. Son funciones distintas. Una transferencia con `scp` depende tanto de la autenticación como de los permisos del directorio de destino. Antes de habilitar el servidor SSH, revisa quién podrá conectarse y desde qué red.

> **Ejemplo previsto:** se hará en el futuro.

Una conexión real requiere identificar correctamente usuario y servidor. La autenticación puede usar claves o contraseña según la configuración del servidor. **Error frecuente:** desactivar la comprobación de claves de host para silenciar una advertencia sin investigar su causa. **En resumen:** confirma destino, identidad y ruta de copia. **Relacionado:** [permisos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#4-usuarios-permisos-y-software). [Fuente: Ubuntu, servidor OpenSSH](https://ubuntu.com/server/docs/openssh-server/).

### Ejemplo integrado del apartado

Se hará en el futuro.

<a name="7-servicios-entorno-y-configuracion-de-shell"></a>

## 7. Servicios, entorno y configuración de shell

### 7.1. Unidades y estado de servicios

`systemd` gestiona unidades, entre ellas servicios y timers. `systemctl status` muestra el estado actual; `enable` configura el arranque automático, que es distinto de `start`, que intenta iniciar el servicio ahora. Antes de cambiar un servicio, conviene consultar su estado y dependencias.

Las unidades expresan relaciones de dependencia y orden de inicio. Una unidad puede estar cargada pero inactiva, activa pero no habilitada para el próximo arranque, o habilitada y fallar al arrancar. Por ello `status`, `is-enabled` y los registros responden preguntas diferentes.

> **Ejemplo previsto:** se hará en el futuro.

En un contenedor o subsistema sin `systemd` como PID 1, `systemctl` puede no funcionar; usa una instalación normal o máquina virtual para esta práctica. **Error frecuente:** interpretar `enabled` como prueba de que el servicio está funcionando. **En resumen:** distingue configuración de arranque, estado actual y resultado observado. **Relacionado:** [arranque](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#9-arranque-almacenamiento-y-mantenimiento). [Fuente: manual de `systemctl`](https://www.freedesktop.org/software/systemd/man/255/systemctl.html).

### 7.2. Registros con `journalctl`

El journal recoge mensajes de unidades y procesos que lo usan. Conviene filtrar por unidad, arranque o intervalo temporal antes de leer grandes volúmenes de registros.

El journal facilita filtrar por unidad y por arranque, pero el tiempo de conservación depende de la configuración y del espacio disponible. Para investigar un fallo antiguo puede ser necesario revisar registros persistentes o archivos bajo `/var/log`. Un extracto aislado no debe perder el contexto temporal.

> **Ejemplo previsto:** se hará en el futuro.

Si el journal informa de un error, conserva su hora y contexto y compáralos con el estado de la unidad. Un registro antiguo puede no explicar un fallo actual. **Error frecuente:** reiniciar un servicio antes de leer el error y perder el contexto inmediato. **En resumen:** une síntoma, estado y registro en la misma ventana temporal. **Relacionado:** [diagnóstico](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#5-procesos-y-diagnostico-del-sistema). [Fuente: manual de `journalctl`](https://www.freedesktop.org/software/systemd/man/255/journalctl.html).

### 7.3. Variables, `PATH` y archivos de inicio

Una variable de shell vive en la shell actual; con `export` puede pasar al entorno de procesos hijos. `PATH` enumera directorios donde la shell busca ejecutables por nombre. `type -a` permite ver qué encontrará Bash.

Una asignación de variable afecta a la shell que la realiza; `export` la incluye en el entorno de procesos hijos, pero no modifica procesos ya iniciados. Un alias suele ser una comodidad interactiva, mientras una función puede expresar una operación con parámetros. Los archivos de inicio se eligen según la forma de abrir Bash.

> **Ejemplo previsto:** se hará en el futuro.

En Bash interactivo se suele usar `~/.bashrc` para aliases y funciones personales. La lectura de archivos de inicio depende de si la shell es interactiva y de login; comprueba el caso concreto antes de editar. **Error frecuente:** añadir `.` a `PATH` o anteponer rutas no confiables, permitiendo ejecutar archivos inesperados. **En resumen:** identifica el alcance de una variable y la ruta real del comando. **Relacionado:** [scripts](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#8-bash-y-automatizacion). [Fuente: manual de Bash, entorno y archivos de inicio](https://www.gnu.org/software/bash/manual/bash.html).

### Ejemplo integrado del apartado

Se hará en el futuro.

## Navegación

- Anterior: [usuarios, software y procesos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema)
- Siguiente: [Bash y automatización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash)
