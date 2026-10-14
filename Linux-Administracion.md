# Linux — mantenimiento y seguridad

> Anterior: [Bash y automatización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash)

## Índice de esta página

1. [Arranque, almacenamiento y mantenimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#9-arranque-almacenamiento-y-mantenimiento)
2. [Seguridad y operación cotidiana](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#10-seguridad-y-operacion-cotidiana)

<a name="9-arranque-almacenamiento-y-mantenimiento"></a>

## 9. Arranque, almacenamiento y mantenimiento

### 9.1. Arranque y recuperación inicial

El firmware inicia el proceso de arranque; después se carga el kernel y el sistema de inicio prepara servicios. En Ubuntu 24.04, `systemd` es el gestor de inicio habitual. Para investigar un arranque lento o fallido, primero se reúnen datos de la sesión actual antes de cambiar unidades.

El proceso incluye firmware, gestor de arranque, kernel y servicios de usuario, aunque sus detalles cambian entre equipos. Un problema de arranque puede ocurrir antes o después de que `systemd` esté disponible. Distinguir la etapa evita aplicar soluciones de servicios a un fallo del cargador o del sistema de archivos.

> **Ejemplo previsto:** se hará en el futuro.

`systemd-analyze` resume tiempos; una unidad fallida necesita su propio estado y registros para conocer la causa. En un contenedor sin `systemd` estas órdenes pueden no funcionar. **Error frecuente:** desactivar una unidad fallida sin averiguar si otra depende de ella. **En resumen:** documenta el fallo, identifica la unidad y cambia una cosa cada vez. **Relacionado:** [servicios y journal](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#7-servicios-entorno-y-configuracion-de-shell). [Fuentes: manual de `systemd-analyze`](https://www.freedesktop.org/software/systemd/man/255/systemd-analyze.html), [manual de `systemctl`](https://www.freedesktop.org/software/systemd/man/255/systemctl.html).

### 9.2. Dispositivo, sistema de archivos y montaje

Un disco puede contener particiones; sobre una partición u otro volumen puede haber un sistema de archivos, que se incorpora al árbol de rutas mediante un punto de montaje. `lsblk` muestra dispositivos de bloques; `findmnt` muestra montajes; `df` informa del espacio disponible en sistemas montados y `du` estima el uso de una ruta. Son vistas distintas.

Un punto de montaje es una ruta existente cuyo contenido visible pasa a representar otro sistema de archivos mientras el volumen esté montado. `/etc/fstab` puede definir montajes persistentes, pero un error allí puede afectar al arranque. Primero se inspecciona el identificador del volumen y se prueba el montaje de forma reversible.

> **Ejemplo previsto:** se hará en el futuro.

Los ejemplos futuros de particionado o formateo deberán realizarse únicamente en un disco virtual desechable. **Error frecuente:** comparar directamente `du` y `df` sin considerar archivos borrados aún abiertos, reservas y metadatos. **En resumen:** identifica primero el dispositivo y el montaje, luego mide el espacio desde la vista adecuada. **Relacionado:** [árbol de archivos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-sistema-de-archivos-y-operaciones-con-archivos). [Fuentes: manual de GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html), [manual de `findmnt`](https://man7.org/linux/man-pages/man8/findmnt.8.html).

### 9.3. Copias, restauración y actualizaciones

Una copia útil tiene alcance definido, destino separado y una prueba de restauración. `tar` crea un archivo; `sha256sum` detecta cambios posteriores en sus bytes, pero un checksum por sí solo no demuestra que los archivos puedan restaurarse. En el futuro se practicará con datos desechables.

La política de copias debe considerar frecuencia, retención, destino y tiempo aceptable para recuperar. Una copia en el mismo equipo puede ayudar ante un borrado accidental, pero no ante la pérdida del dispositivo. Las actualizaciones se planifican según el impacto del reinicio y el servicio que puedan interrumpir.

> **Ejemplo previsto:** se hará en el futuro.

Las actualizaciones de Ubuntu se consultan con `apt update` y `apt list --upgradable`; aplicar `apt upgrade` modifica paquetes y puede requerir reiniciar servicios. Lee antes la lista de cambios en un equipo importante. **Error frecuente:** mantener la copia en el mismo disco y considerarla protección frente a un fallo físico. **En resumen:** separa origen y destino y comprueba una restauración real. **Relacionado:** [APT](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#4-usuarios-permisos-y-software). [Fuentes: Ubuntu, copias con scripts](https://ubuntu.com/server/docs/reference/backups/), [Ubuntu, paquetes](https://ubuntu.com/server/docs/how-to/software/package-management/).

### Ejemplo integrado del apartado

Se hará en el futuro.

<a name="10-seguridad-y-operacion-cotidiana"></a>

## 10. Seguridad y operación cotidiana

### 10.1. Mínimos privilegios y mantenimiento

Ejecuta tareas ordinarias con una cuenta normal y reserva `sudo` para cambios que lo necesiten. Revisa permisos de archivos, grupos y servicios activos antes de ampliar el acceso. Mantener paquetes al día también forma parte del mantenimiento; Ubuntu puede incorporar correcciones de seguridad a versiones de paquete que conservan su número de versión principal.

Reducir privilegios limita el daño de errores y de procesos comprometidos. La revisión periódica incluye cuentas que aún necesitan acceso, permisos de datos, paquetes pendientes y servicios que ya no se usan. Cualquier cambio debe tener un motivo y una forma de comprobar su efecto.

> **Ejemplo previsto:** se hará en el futuro.

La lista de paquetes actualizables depende de un índice local reciente. **Error frecuente:** juzgar la seguridad solo por la versión principal de un programa, sin revisar la revisión del paquete distribuido por Ubuntu. **En resumen:** limita permisos y examina el estado real del sistema. **Relacionado:** [usuarios y permisos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#4-usuarios-permisos-y-software). [Fuentes: Ubuntu, usuarios](https://ubuntu.com/server/docs/security-users/), [Ubuntu, gestión de paquetes](https://ubuntu.com/server/docs/how-to/software/package-management/), [Ubuntu, versiones y parches](https://documentation.ubuntu.com/security/security-features/network/version-banners/).

### 10.2. Servicios expuestos y firewall

Un servicio puede escuchar solo en la interfaz local o en una dirección accesible desde la red. En Ubuntu, `ufw` ofrece una interfaz sencilla para reglas de firewall; su estado inicial puede ser inactivo. Activarlo en una sesión SSH sin permitir antes ese acceso puede cortar la conexión. Primero se inspeccionan los servicios y reglas existentes.

Un firewall filtra tráfico según reglas, pero no corrige vulnerabilidades del servicio ni sustituye una autenticación adecuada. La exposición se evalúa combinando dirección de escucha, red, reglas y comprobación desde otro host. En IPv6 también deben revisarse las reglas pertinentes si la máquina tiene conectividad IPv6.

> **Ejemplo previsto:** se hará en el futuro.

En una máquina virtual, planifica una regla y comprueba su efecto con un segundo equipo de prueba. La documentación oficial describe `ufw --dry-run` para ver reglas sin aplicarlas. **Error frecuente:** creer que cerrar un puerto en el firewall detiene el proceso que escucha, o que un servicio escuchando siempre es accesible desde fuera. **En resumen:** revisa servicio, dirección, firewall y prueba externa. **Relacionado:** [red y puertos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#6-red-y-acceso-remoto). [Fuentes: Ubuntu, firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/index.html), [Ubuntu, puertos abiertos](https://documentation.ubuntu.com/security/security-features/network/open-ports/).

### 10.3. Cambios y recuperación

Para operar con criterio, registra estado inicial, hipótesis, cambio, prueba y forma de volver atrás. Si un servicio falla, consulta `systemctl status` y `journalctl -u`; si una conexión falla, separa DNS, ruta, puerto y autenticación. Si falta espacio, compara `df`, `du` y archivos abiertos antes de borrar datos.

Un procedimiento repetible empieza por medir el estado inicial y formular una hipótesis comprobable. Después se aplica un solo cambio y se vuelve a medir. Si el resultado empeora o no responde a la hipótesis, se revierte antes de probar otra intervención.

> **Ejemplo previsto:** se hará en el futuro.

Una nota breve de incidente puede contener: hora, síntoma, comandos de inspección, observaciones, cambio aplicado y resultado. **Error frecuente:** modificar simultáneamente permisos, firewall y configuración del servicio; después no se sabe qué resolvió el fallo. **En resumen:** cada cambio necesita una prueba observable y un plan de recuperación. **Relacionado:** [diagnóstico del sistema](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#5-procesos-y-diagnostico-del-sistema). [Fuentes: manual de `journalctl`](https://www.freedesktop.org/software/systemd/man/255/journalctl.html), [Ubuntu, firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/index.html).

### Ejemplo integrado del apartado

Se hará en el futuro.

## Navegación

- Anterior: [Bash y automatización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash)
- Siguiente: [Trabajo Final](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final)
