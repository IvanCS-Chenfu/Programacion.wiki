<a id="inicio-linux-3"></a>

# Linux (3)

> Continuación de la hoja **Linux**. Esta página desarrolla los apartados **6 a 8**.

## ⬅️ Páginas anteriores

- [Volver a Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
- [Volver a Linux (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2))

## ➡️ Página siguiente

- [Ir a Linux (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4))

---

<a id="indice-linux-3"></a>

## 📑 Índice de esta página

6. **Procesos, trabajos y señales**
   - [6.1. Proceso, PID, PPID y árbol de procesos](#6-1-proceso-pid-ppid-y-arbol-de-procesos)
   - [6.2. Inspeccionar procesos con ps, top y htop](#6-2-inspeccionar-procesos-con-ps-top-y-htop)
   - [6.3. Foreground, background, jobs, fg y bg](#6-3-foreground-background-jobs-fg-y-bg)
   - [6.4. Señales: kill, pkill y Ctrl+C](#6-4-senales-kill-pkill-y-ctrlc)
   - [6.5. nohup, disown y sesiones persistentes](#6-5-nohup-disown-y-sesiones-persistentes)
   - [6.6. Prioridad: nice y renice](#6-6-prioridad-nice-y-renice)
7. **Información del sistema, almacenamiento, paquetes y compresión**
   - [7.1. Identificar sistema y recursos](#7-1-identificar-sistema-y-recursos)
   - [7.2. Espacio, discos y montajes: df, du, lsblk y findmnt](#7-2-espacio-discos-y-montajes-df-du-lsblk-y-findmnt)
   - [7.3. tar, gzip, xz y zip](#7-3-tar-gzip-xz-y-zip)
   - [7.4. APT: update, install, remove, search y upgrade](#7-4-apt-update-install-remove-search-y-upgrade)
   - [7.5. dpkg y paquetes .deb](#7-5-dpkg-y-paquetes-deb)
   - [7.6. Snap y otros formatos de distribución](#7-6-snap-y-otros-formatos-de-distribucion)
8. **Red, diagnóstico y acceso remoto**
   - [8.1. Direcciones, rutas, DNS y conectividad básica](#8-1-direcciones-rutas-dns-y-conectividad-basica)
   - [8.2. Puertos y sockets con ss](#8-2-puertos-y-sockets-con-ss)
   - [8.3. SSH: iniciar una sesión remota](#8-3-ssh-iniciar-una-sesion-remota)
   - [8.4. Claves SSH y ssh-agent](#8-4-claves-ssh-y-ssh-agent)
   - [8.5. Copiar y sincronizar: scp, sftp y rsync](#8-5-copiar-y-sincronizar-scp-sftp-y-rsync)
   - [8.6. Ejecutar órdenes remotas y túneles SSH](#8-6-ejecutar-ordenes-remotas-y-tuneles-ssh)
   - [8.7. Firewall básico con UFW](#8-7-firewall-basico-con-ufw)

---


<a id="6-procesos-trabajos-y-senales"></a>

# 6. Procesos, trabajos y señales

Cada programa en ejecución es un proceso con identificador, propietario, recursos y relaciones con otros procesos. La shell además gestiona “trabajos” en primer y segundo plano. Entender esta capa permite detener un programa colgado, dejar tareas largas ejecutándose, interpretar consumo de CPU/memoria y comprender qué ocurre realmente al pulsar `Ctrl+C`.

## Bibliografía y enlaces de interés

- [procps-ng documentation](https://gitlab.com/procps-ng/procps) — Proyecto que proporciona herramientas como `ps`, `top`, `free` y `uptime`.
- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Referencia de señales Linux como SIGINT, SIGTERM y SIGKILL.
- [GNU Bash — Job Control](https://www.gnu.org/software/bash/manual/html_node/Job-Control.html) — Documentación oficial sobre trabajos foreground/background en Bash.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC6["6. Procesos, trabajos y señales"]
    L --> SEC6
    SEC6 --> A6_1["6.1. Proceso, PID, PPID y árbol de procesos"]
    SEC6 --> A6_2["6.2. Inspeccionar procesos con ps, top y htop"]
    SEC6 --> A6_3["6.3. Foreground, background, jobs, fg y bg"]
    SEC6 --> A6_4["6.4. Señales: kill, pkill y Ctrl+C"]
    SEC6 --> A6_5["6.5. nohup, disown y sesiones persistentes"]
    SEC6 --> A6_6["6.6. Prioridad: nice y renice"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC6 section;
    class A6_1 item;
    class A6_2 item;
    class A6_3 item;
    class A6_4 item;
    class A6_5 item;
    class A6_6 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-procesos-trabajos-y-senales" "Ir al apartado 6"
    click A6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-1-proceso-pid-ppid-y-arbol-de-procesos" "Ir a 6.1"
    click A6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-2-inspeccionar-procesos-con-ps-top-y-htop" "Ir a 6.2"
    click A6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-3-foreground-background-jobs-fg-y-bg" "Ir a 6.3"
    click A6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-4-senales-kill-pkill-y-ctrlc" "Ir a 6.4"
    click A6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-5-nohup-disown-y-sesiones-persistentes" "Ir a 6.5"
    click A6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-6-prioridad-nice-y-renice" "Ir a 6.6"
```

<a id="6-1-proceso-pid-ppid-y-arbol-de-procesos"></a>

## 6.1. Proceso, PID, PPID y árbol de procesos

Cada proceso tiene un **PID**. Muchos procesos fueron creados por otro proceso, cuyo identificador se denomina **PPID**.

```bash
ps -o pid,ppid,user,stat,cmd -p $$
```

`$$` es una expansión de Bash relacionada con el PID de la shell. Herramientas como `pstree` ayudan a visualizar relaciones padre-hijo.

Pensar en un árbol de procesos resulta útil para entender terminales, shells, scripts que lanzan programas y servicios que crean procesos auxiliares.

---

<a id="6-2-inspeccionar-procesos-con-ps-top-y-htop"></a>

## 6.2. Inspeccionar procesos con ps, top y htop

`ps` produce una instantánea:

```bash
ps aux
ps -ef
```

`top` muestra una vista interactiva y actualizada. `htop`, si está instalado, ofrece una interfaz más amigable.

Campos habituales incluyen PID, usuario, porcentaje de CPU, memoria, estado y comando. Un consumo alto no implica automáticamente un error: primero hay que relacionarlo con la tarea que el proceso está realizando.

---

<a id="6-3-foreground-background-jobs-fg-y-bg"></a>

## 6.3. Foreground, background, jobs, fg y bg

Una orden normal se ejecuta en foreground y ocupa la interacción de la shell. Añadir `&` la inicia en background:

```bash
comando_largo &
```

Bash puede listar trabajos:

```bash
jobs
```

`Ctrl+Z` suele suspender el trabajo foreground. Después:

```bash
bg %1
fg %1
```

`bg` continúa en segundo plano y `fg` lo devuelve al primer plano. Este control pertenece a la shell y no debe confundirse con servicios del sistema.

---

<a id="6-4-senales-kill-pkill-y-ctrlc"></a>

## 6.4. Señales: kill, pkill y Ctrl+C

`kill` envía una señal; no significa necesariamente “matar inmediatamente”:

```bash
kill PID
kill -TERM PID
kill -INT PID
```

`SIGTERM` solicita una terminación que el proceso puede manejar y limpiar. `SIGKILL` no puede capturarse y debe reservarse para procesos que no responden a métodos normales:

```bash
kill -KILL PID
```

`pkill` selecciona por nombre/patrón, lo que exige verificar que no afectará procesos no deseados.

---

<a id="6-5-nohup-disown-y-sesiones-persistentes"></a>

## 6.5. nohup, disown y sesiones persistentes

Cerrar una terminal puede afectar a procesos asociados a ella. Para tareas largas existen varias estrategias.

`nohup` hace que un programa ignore normalmente `SIGHUP` y redirige salida si no se especifica otra cosa:

```bash
nohup comando > ejecucion.log 2>&1 &
```

`disown` puede desacoplar un job de la tabla de trabajos de Bash. Para trabajo interactivo remoto prolongado, herramientas como `tmux` suelen ser más cómodas porque permiten reconectar a una sesión completa.

---

<a id="6-6-prioridad-nice-y-renice"></a>

## 6.6. Prioridad: nice y renice

La prioridad de planificación puede ajustarse mediante un valor “nice”:

```bash
nice -n 10 comando
renice 10 -p PID
```

Un valor nice mayor suele significar menor prioridad relativa. Esto no sustituye a entender el cuello de botella: un proceso puede estar limitado por disco, red o espera y no por CPU.

Los permisos para aumentar prioridad son más restrictivos que para reducirla.

---

## Recursos previstos del apartado

- **Código/experimento:** `TODO` — Programa/proceso de prueba para observar PID, señales y foreground/background.
- **Vídeo:** `TODO` — Demostración `jobs` → `Ctrl+Z` → `bg` → `fg` → `SIGTERM`.

---


<a id="7-informacion-del-sistema-almacenamiento-paquetes-y-compresion"></a>

# 7. Información del sistema, almacenamiento, paquetes y compresión

Administrar un entorno de desarrollo exige saber qué sistema se está usando, cuánto espacio queda, qué discos existen y cómo se instala software. En Ubuntu, APT es la herramienta principal para paquetes `.deb`; otras tecnologías pueden coexistir, pero conviene entender primero el modelo de repositorios de la distribución.

## Bibliografía y enlaces de interés

- [Ubuntu Server — Package management](https://ubuntu.com/server/docs/package-management/) — Guía oficial para actualizar índices e instalar, actualizar y eliminar paquetes con APT.
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/) — Referencia para `df`, `du`, `uname` y utilidades básicas de sistema.
- [lsblk(8) — Linux manual page](https://man7.org/linux/man-pages/man8/lsblk.8.html) — Referencia de `lsblk` para enumerar dispositivos de bloques.
- [GNU Tar Manual](https://www.gnu.org/software/tar/manual/) — Documentación oficial de `tar` para archivos y compresión combinada.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC7["7. Información del sistema, almacenamiento, paquetes y compresión"]
    L --> SEC7
    SEC7 --> A7_1["7.1. Identificar sistema y recursos"]
    SEC7 --> A7_2["7.2. Espacio, discos y montajes:<br/>df, du, lsblk y findmnt"]
    SEC7 --> A7_3["7.3. tar, gzip, xz y zip"]
    SEC7 --> A7_4["7.4. APT: update, install,<br/>remove, search y upgrade"]
    SEC7 --> A7_5["7.5. dpkg y paquetes .deb"]
    SEC7 --> A7_6["7.6. Snap y otros formatos de distribución"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC7 section;
    class A7_1 item;
    class A7_2 item;
    class A7_3 item;
    class A7_4 item;
    class A7_5 item;
    class A7_6 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-informacion-del-sistema-almacenamiento-paquetes-y-compresion" "Ir al apartado 7"
    click A7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-1-identificar-sistema-y-recursos" "Ir a 7.1"
    click A7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-2-espacio-discos-y-montajes-df-du-lsblk-y-findmnt" "Ir a 7.2"
    click A7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-3-tar-gzip-xz-y-zip" "Ir a 7.3"
    click A7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-4-apt-update-install-remove-search-y-upgrade" "Ir a 7.4"
    click A7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-5-dpkg-y-paquetes-deb" "Ir a 7.5"
    click A7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-6-snap-y-otros-formatos-de-distribucion" "Ir a 7.6"
```

<a id="7-1-identificar-sistema-y-recursos"></a>

## 7.1. Identificar sistema y recursos

Comandos útiles:

```bash
uname -a
hostnamectl
lscpu
free -h
uptime
```

`uname` informa sobre kernel/arquitectura; `hostnamectl` resume host y sistema; `lscpu` describe CPU; `free` muestra memoria; `uptime` incluye tiempo encendido y carga media.

Para saber la versión de Ubuntu es frecuente consultar:

```bash
cat /etc/os-release
```

Esto resulta importante al seguir documentación: una instrucción para otra distribución o versión puede usar paquetes, rutas o servicios diferentes.

---

<a id="7-2-espacio-discos-y-montajes-df-du-lsblk-y-findmnt"></a>

## 7.2. Espacio, discos y montajes: df, du, lsblk y findmnt

No confundir:

```bash
df -h       # espacio de sistemas de archivos montados
du -sh dir  # espacio ocupado por contenido
lsblk       # dispositivos de bloques
findmnt     # montajes
```

Si `df` indica que una partición está llena, `du` ayuda a localizar qué directorios consumen espacio. `lsblk -f` puede mostrar sistemas de archivos y UUID.

Montar manualmente dispositivos requiere conocer el dispositivo correcto y un punto de montaje. En un equipo de escritorio, el sistema suele gestionar medios extraíbles automáticamente.

---

<a id="7-3-tar-gzip-xz-y-zip"></a>

## 7.3. tar, gzip, xz y zip

`tar` agrupa archivos; la compresión puede añadirse con distintas opciones:

```bash
tar -cf proyecto.tar proyecto/
tar -czf proyecto.tar.gz proyecto/
tar -xzf proyecto.tar.gz
```

Para ZIP:

```bash
zip -r proyecto.zip proyecto/
unzip proyecto.zip
```

Antes de extraer un archivo de origen desconocido es buena práctica inspeccionar su contenido cuando sea posible y evitar hacerlo directamente sobre directorios importantes.

---

<a id="7-4-apt-update-install-remove-search-y-upgrade"></a>

## 7.4. APT: update, install, remove, search y upgrade

Flujo típico:

```bash
sudo apt update
apt search paquete
apt show paquete
sudo apt install paquete
sudo apt remove paquete
```

`apt update` **no actualiza programas**; descarga la información más reciente de los repositorios. `apt upgrade` instala versiones nuevas de paquetes instalados según las reglas de APT.

En scripts automatizados suelen preferirse herramientas/interfaces pensadas para scripting, como `apt-get`, porque `apt` está orientado principalmente a uso interactivo. La wiki distinguirá ambos contextos.

---

<a id="7-5-dpkg-y-paquetes-deb"></a>

## 7.5. dpkg y paquetes .deb

`dpkg` trabaja a un nivel más bajo con paquetes Debian:

```bash
dpkg -l
sudo dpkg -i paquete.deb
```

Instalar un `.deb` manualmente puede introducir dependencias que todavía no están satisfechas. APT puede resolver dependencias cuando se usa adecuadamente, por lo que suele ser preferible para instalaciones normales.

No se deben descargar paquetes ejecutables de fuentes aleatorias solo porque una instrucción indique “instálalo con sudo”. La procedencia del paquete forma parte de la seguridad del sistema.

---

<a id="7-6-snap-y-otros-formatos-de-distribucion"></a>

## 7.6. Snap y otros formatos de distribución

Ubuntu puede usar Snap además de paquetes `.deb`. Comandos básicos:

```bash
snap list
snap info nombre
```

La wiki no profundiza en todas las tecnologías de empaquetado. Lo importante es saber **qué gestor instaló una aplicación**, porque la actualización, configuración y eliminación deben realizarse con el mecanismo correcto.

---

## Recursos previstos del apartado

- **Imagen:** `TODO` — Comparación conceptual `df` vs `du` vs `lsblk`.
- **Vídeo:** `TODO` — Instalar y eliminar una herramienta inocua con APT explicando `update` vs `upgrade`.

---


<a id="8-red-diagnostico-y-acceso-remoto"></a>

# 8. Red, diagnóstico y acceso remoto

La terminal es una herramienta esencial para diagnosticar conectividad y trabajar con equipos remotos. Este apartado cubre direcciones, rutas, DNS, puertos y protocolos básicos, y luego desarrolla SSH, claves, copia de archivos y `rsync`. No pretende sustituir a una hoja completa de redes; se centra en lo necesario para operar y depurar desde Linux.

## Bibliografía y enlaces de interés

- [ip(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ip.8.html) — Referencia de `ip` para direcciones, enlaces y rutas.
- [OpenSSH manual pages](https://man.openbsd.org/ssh) — Documentación oficial del cliente SSH y sus opciones.
- [rsync manual](https://download.samba.org/pub/rsync/rsync.1) — Referencia completa de sincronización con `rsync`.
- [curl documentation](https://curl.se/docs/) — Documentación oficial de `curl` para transferencias y pruebas HTTP/otros protocolos.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC8["8. Red, diagnóstico y acceso remoto"]
    L --> SEC8
    SEC8 --> A8_1["8.1. Direcciones, rutas, DNS y conectividad básica"]
    SEC8 --> A8_2["8.2. Puertos y sockets con ss"]
    SEC8 --> A8_3["8.3. SSH: iniciar una sesión remota"]
    SEC8 --> A8_4["8.4. Claves SSH y ssh-agent"]
    SEC8 --> A8_5["8.5. Copiar y sincronizar: scp, sftp y rsync"]
    SEC8 --> A8_6["8.6. Ejecutar órdenes remotas y túneles SSH"]
    SEC8 --> A8_7["8.7. Firewall básico con UFW"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC8 section;
    class A8_1 item;
    class A8_2 item;
    class A8_3 item;
    class A8_4 item;
    class A8_5 item;
    class A8_6 item;
    class A8_7 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-red-diagnostico-y-acceso-remoto" "Ir al apartado 8"
    click A8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-1-direcciones-rutas-dns-y-conectividad-basica" "Ir a 8.1"
    click A8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-2-puertos-y-sockets-con-ss" "Ir a 8.2"
    click A8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-3-ssh-iniciar-una-sesion-remota" "Ir a 8.3"
    click A8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-4-claves-ssh-y-ssh-agent" "Ir a 8.4"
    click A8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-5-copiar-y-sincronizar-scp-sftp-y-rsync" "Ir a 8.5"
    click A8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-6-ejecutar-ordenes-remotas-y-tuneles-ssh" "Ir a 8.6"
    click A8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-7-firewall-basico-con-ufw" "Ir a 8.7"
```

<a id="8-1-direcciones-rutas-dns-y-conectividad-basica"></a>

## 8.1. Direcciones, rutas, DNS y conectividad básica

Comandos habituales:

```bash
ip addr
ip route
ping -c 4 1.1.1.1
getent hosts github.com
```

Un diagnóstico útil separa capas. Si se llega a una IP pero no se resuelve un nombre, el problema puede estar en DNS. Si no existe una ruta adecuada, el nombre DNS no es el primer problema a resolver.

`traceroute`/`tracepath` pueden mostrar el camino aproximado; `dig` ofrece detalles de DNS cuando está instalado.

---

<a id="8-2-puertos-y-sockets-con-ss"></a>

## 8.2. Puertos y sockets con ss

`ss` permite inspeccionar sockets:

```bash
ss -tulpn
ss -ltn
```

- `-l`: escuchando.
- `-t`: TCP.
- `-u`: UDP.
- `-n`: no resolver nombres.
- `-p`: proceso asociado cuando hay permisos.

Si una aplicación “está arrancada” pero nadie puede conectarse, conviene comprobar si realmente escucha en el puerto esperado y en qué dirección (`127.0.0.1`, `0.0.0.0`, una IP concreta, IPv6, etc.).

---

<a id="8-3-ssh-iniciar-una-sesion-remota"></a>

## 8.3. SSH: iniciar una sesión remota

Sintaxis básica:

```bash
ssh usuario@servidor
ssh -p 2222 usuario@servidor
```

La primera conexión puede mostrar la huella de la clave del host. Aceptarla sin verificar en entornos sensibles elimina parte de la protección frente a suplantación. Las claves conocidas se almacenan normalmente en `~/.ssh/known_hosts`.

SSH cifra la sesión y se usa ampliamente para servidores, máquinas de desarrollo y dispositivos remotos.

---

<a id="8-4-claves-ssh-y-ssh-agent"></a>

## 8.4. Claves SSH y ssh-agent

Crear una clave moderna:

```bash
ssh-keygen -t ed25519 -C "equipo-personal"
```

Se generan una clave privada y una pública. **La privada no se comparte.** La pública puede instalarse en servidores o registrarse en servicios como GitHub.

`ssh-agent` puede mantener claves desbloqueadas durante una sesión. El archivo `~/.ssh/config` permite definir aliases y opciones por host para no repetir parámetros.

---

<a id="8-5-copiar-y-sincronizar-scp-sftp-y-rsync"></a>

## 8.5. Copiar y sincronizar: scp, sftp y rsync

Ejemplos:

```bash
scp archivo.txt usuario@host:/tmp/
sftp usuario@host
rsync -av --progress proyecto/ usuario@host:/srv/proyecto/
```

`rsync` es especialmente útil para sincronizar árboles porque puede transferir solo diferencias. La barra final importa:

```text
origen/   → contenido de origen
origen    → directorio origen como elemento
```

Antes de añadir `--delete`, conviene ejecutar una prueba con `--dry-run` y comprobar qué se eliminaría.

---

<a id="8-6-ejecutar-ordenes-remotas-y-tuneles-ssh"></a>

## 8.6. Ejecutar órdenes remotas y túneles SSH

SSH también puede ejecutar una orden sin abrir una shell interactiva:

```bash
ssh usuario@host 'uname -a'
```

El reenvío local permite acceder a un servicio remoto a través de un puerto local:

```bash
ssh -L 8080:localhost:8080 usuario@host
```

Los túneles son útiles para desarrollo y administración, pero hay que entender qué interfaz y puerto quedan expuestos. Una configuración incorrecta puede publicar un servicio que se pretendía mantener privado.

---

<a id="8-7-firewall-basico-con-ufw"></a>

## 8.7. Firewall básico con UFW

Ubuntu suele ofrecer UFW como interfaz sencilla de firewall:

```bash
sudo ufw status
```

Antes de activar reglas en una máquina remota por SSH hay que asegurar que el acceso SSH continuará permitido; de lo contrario, se puede perder la sesión y el acceso posterior.

La configuración de firewall avanzada y seguridad de red merece documentación específica. Aquí el objetivo es que el lector sepa comprobar estado y entienda la relación entre servicio escuchando, interfaz, puerto y filtrado.

---

## Recursos previstos del apartado

- **Código/guía práctica:** `TODO` — Laboratorio cliente-servidor sencillo para observar puertos con `ss` y transferir un archivo por SSH.
- **Imagen:** `TODO` — Mapa IP → ruta → DNS → puerto → proceso.
- **Vídeo:** `TODO` — Conexión SSH con clave y sincronización de carpeta mediante `rsync --dry-run`.

---


---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Linux (4) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4))

La siguiente página comienza con:

- **9. Servicios, systemd y logs**
- [9.1. Qué es systemd y qué es una unidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-1-que-es-systemd-y-que-es-una-unidad)

[⬆️ Volver al índice de esta página](#indice-linux-3)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
