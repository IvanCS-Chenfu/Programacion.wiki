<a id="inicio-linux-4"></a>

# Linux (4)

> Continuación de la hoja **Linux**. Esta página desarrolla los apartados **9 a 10**.

## ⬅️ Páginas anteriores

- [Volver a Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
- [Volver a Linux (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2))
- [Volver a Linux (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3))

## ➡️ Página siguiente

- [Ir a Linux (5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5))

---

<a id="indice-linux-4"></a>

## 📑 Índice de esta página

9. **Servicios, systemd y logs**
   - [9.1. Qué es systemd y qué es una unidad](#9-1-que-es-systemd-y-que-es-una-unidad)
   - [9.2. start, stop, restart, reload, enable y disable](#9-2-start-stop-restart-reload-enable-y-disable)
   - [9.3. Leer el estado de un servicio](#9-3-leer-el-estado-de-un-servicio)
   - [9.4. journalctl: filtrar logs de systemd](#9-4-journalctl-filtrar-logs-de-systemd)
   - [9.5. /var/log, dmesg y estrategia de diagnóstico](#9-5-var-log-dmesg-y-estrategia-de-diagnostico)
   - [9.6. Crear un servicio propio: visión general](#9-6-crear-un-servicio-propio-vision-general)
10. **Variables de entorno, PATH, .bashrc y archivos de inicio**
   - [10.1. Variables de shell y variables de entorno](#10-1-variables-de-shell-y-variables-de-entorno)
   - [10.2. PATH y resolución de comandos](#10-2-path-y-resolucion-de-comandos)
   - [10.3. Shell interactiva, login shell y archivos de inicio](#10-3-shell-interactiva-login-shell-y-archivos-de-inicio)
   - [10.4. Qué poner en ~/.bashrc](#10-4-que-poner-en-bashrc)
   - [10.5. Aliases y funciones](#10-5-aliases-y-funciones)
   - [10.6. Personalizar el prompt PS1](#10-6-personalizar-el-prompt-ps1)
   - [10.7. source y recargar configuración](#10-7-source-y-recargar-configuracion)
   - [10.8. Scripts personales en ~/.local/bin](#10-8-scripts-personales-en-local-bin)
   - [10.9. Buenas prácticas de configuración](#10-9-buenas-practicas-de-configuracion)

---


<a id="9-servicios-systemd-y-logs"></a>

# 9. Servicios, systemd y logs

En Ubuntu moderno, systemd coordina gran parte del arranque y la gestión de servicios. Saber consultar unidades, iniciar/detener servicios y leer el journal es mucho más útil que “reiniciar el ordenador” ante cualquier problema. La meta es aprender un método de diagnóstico: estado → logs → configuración → acción.

## Bibliografía y enlaces de interés

- [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — Referencia oficial para inspeccionar y controlar unidades systemd.
- [journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — Documentación oficial para consultar el journal.
- [systemd.unit manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) — Explica unidades, dependencias y archivos de configuración de systemd.
- [dmesg(1) — Linux manual page](https://man7.org/linux/man-pages/man1/dmesg.1.html) — Referencia para mensajes del buffer del kernel.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC9["9. Servicios, systemd y logs"]
    L --> SEC9
    SEC9 --> A9_1["9.1. Qué es systemd y qué es una unidad"]
    SEC9 --> A9_2["9.2. start, stop, restart,<br/>reload, enable y disable"]
    SEC9 --> A9_3["9.3. Leer el estado de un servicio"]
    SEC9 --> A9_4["9.4. journalctl: filtrar logs de systemd"]
    SEC9 --> A9_5["9.5. /var/log, dmesg y estrategia de diagnóstico"]
    SEC9 --> A9_6["9.6. Crear un servicio propio: visión general"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC9 section;
    class A9_1 item;
    class A9_2 item;
    class A9_3 item;
    class A9_4 item;
    class A9_5 item;
    class A9_6 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-servicios-systemd-y-logs" "Ir al apartado 9"
    click A9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-1-que-es-systemd-y-que-es-una-unidad" "Ir a 9.1"
    click A9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-2-start-stop-restart-reload-enable-y-disable" "Ir a 9.2"
    click A9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-3-leer-el-estado-de-un-servicio" "Ir a 9.3"
    click A9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-4-journalctl-filtrar-logs-de-systemd" "Ir a 9.4"
    click A9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-5-var-log-dmesg-y-estrategia-de-diagnostico" "Ir a 9.5"
    click A9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-6-crear-un-servicio-propio-vision-general" "Ir a 9.6"
```

<a id="9-1-que-es-systemd-y-que-es-una-unidad"></a>

## 9.1. Qué es systemd y qué es una unidad

Una **unidad** es un recurso gestionado por systemd: servicios (`.service`), temporizadores (`.timer`), sockets, montajes y otros tipos.

Ejemplos de consulta:

```bash
systemctl list-units --type=service
systemctl status ssh
```

No todos los programas que se ejecutan en Linux son servicios systemd. Una aplicación lanzada desde tu terminal sigue siendo un proceso normal, aunque pueda existir también una unidad para ejecutarla como servicio.

---

<a id="9-2-start-stop-restart-reload-enable-y-disable"></a>

## 9.2. start, stop, restart, reload, enable y disable

Comandos típicos:

```bash
sudo systemctl start servicio
sudo systemctl stop servicio
sudo systemctl restart servicio
sudo systemctl reload servicio
sudo systemctl enable servicio
```

`start` actúa ahora; `enable` configura normalmente el arranque automático según las dependencias definidas. No son equivalentes.

`reload` solo funciona si el servicio admite recargar configuración sin reiniciar. Antes de reiniciar un servicio importante conviene conocer el impacto sobre usuarios o procesos dependientes.

---

<a id="9-3-leer-el-estado-de-un-servicio"></a>

## 9.3. Leer el estado de un servicio

`systemctl status` combina información valiosa: si está cargado, activo, PID principal, últimas líneas de log y motivo de fallo.

```bash
systemctl status nombre.service
```

Si aparece `failed`, el siguiente paso normalmente no es reinstalar el paquete, sino leer el journal específico y revisar la configuración que el mensaje señale.

---

<a id="9-4-journalctl-filtrar-logs-de-systemd"></a>

## 9.4. journalctl: filtrar logs de systemd

Ejemplos:

```bash
journalctl -u ssh.service
journalctl -u ssh.service -b
journalctl -u ssh.service -f
journalctl -p warning..alert
```

`-b` limita al arranque actual y `-f` sigue nuevas entradas. También puede filtrarse por tiempo.

El journal contiene información potencialmente sensible; compartir logs públicamente requiere revisar tokens, direcciones, nombres de usuario o rutas privadas.

---

<a id="9-5-var-log-dmesg-y-estrategia-de-diagnostico"></a>

## 9.5. /var/log, dmesg y estrategia de diagnóstico

Aunque systemd-journald centraliza muchos mensajes, todavía existen archivos bajo `/var/log` según la aplicación y la configuración.

`dmesg` consulta mensajes del kernel, muy útiles para hardware, drivers y eventos de bajo nivel:

```bash
sudo dmesg --level=err,warn
```

Estrategia recomendada:

```text
1. reproducir el problema
2. comprobar estado
3. leer logs recientes
4. identificar el primer error significativo
5. corregir una causa concreta
6. volver a probar
```

Esto evita cambiar varias cosas a la vez sin saber cuál resolvió o empeoró el problema.

---

<a id="9-6-crear-un-servicio-propio-vision-general"></a>

## 9.6. Crear un servicio propio: visión general

Un archivo `.service` puede describir cómo ejecutar una aplicación, con qué usuario, cuándo arrancar y qué hacer al fallar. Ejemplo mínimo conceptual:

```ini
[Service]
ExecStart=/ruta/al/programa
Restart=on-failure
```

No se desarrollará aquí un servicio complejo todavía. Cuando se cree el ejemplo grande de la wiki se incluirán usuario no privilegiado, directorio de trabajo, variables, dependencias y logs, evitando el patrón inseguro de ejecutar cualquier script como root.

---

## Recursos previstos del apartado

- **Código grande:** `TODO` — Servicio systemd de una aplicación de demostración con logs y reinicio controlado.
- **Imagen:** `TODO` — Flujo `systemctl status` → `journalctl` → configuración → reinicio.
- **Vídeo:** `TODO` — Diagnóstico guiado de un servicio que falla por una ruta incorrecta.

---


<a id="10-variables-de-entorno-path-bashrc-y-archivos-de-inicio"></a>

# 10. Variables de entorno, PATH, .bashrc y archivos de inicio

Gran parte de la “configuración de terminal” vive en variables de entorno y archivos que Bash lee al iniciarse. Este apartado explica cómo se resuelven comandos mediante `$PATH`, qué diferencia hay entre `.bashrc` y archivos de login, cómo crear aliases y funciones y dónde colocar scripts personales. La regla general será **configurar lo mínimo necesario y saber qué archivo se está ejecutando**.

## Bibliografía y enlaces de interés

- [GNU Bash — Bash Startup Files](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html) — Referencia oficial sobre `.bashrc`, `.profile`, `.bash_profile` y distintos tipos de shell.
- [GNU Bash — Shell Variables](https://www.gnu.org/software/bash/manual/html_node/Shell-Variables.html) — Variables especiales y de entorno utilizadas por Bash.
- [GNU Bash — Bourne Shell Builtins](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html) — Documenta builtins como `export`, `source`/`.` y otros.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC10["10. Variables de entorno, PATH, .bashrc y archivos de inicio"]
    L --> SEC10
    SEC10 --> A10_1["10.1. Variables de shell y variables de entorno"]
    SEC10 --> A10_2["10.2. PATH y resolución de comandos"]
    SEC10 --> A10_3["10.3. Shell interactiva, login<br/>shell y archivos de inicio"]
    SEC10 --> A10_4["10.4. Qué poner en ~/.bashrc"]
    SEC10 --> A10_5["10.5. Aliases y funciones"]
    SEC10 --> A10_6["10.6. Personalizar el prompt PS1"]
    SEC10 --> A10_7["10.7. source y recargar configuración"]
    SEC10 --> A10_8["10.8. Scripts personales en ~/.local/bin"]
    SEC10 --> A10_9["10.9. Buenas prácticas de configuración"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC10 section;
    class A10_1 item;
    class A10_2 item;
    class A10_3 item;
    class A10_4 item;
    class A10_5 item;
    class A10_6 item;
    class A10_7 item;
    class A10_8 item;
    class A10_9 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-variables-de-entorno-path-bashrc-y-archivos-de-inicio" "Ir al apartado 10"
    click A10_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-1-variables-de-shell-y-variables-de-entorno" "Ir a 10.1"
    click A10_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-2-path-y-resolucion-de-comandos" "Ir a 10.2"
    click A10_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-3-shell-interactiva-login-shell-y-archivos-de-inicio" "Ir a 10.3"
    click A10_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-4-que-poner-en-bashrc" "Ir a 10.4"
    click A10_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-5-aliases-y-funciones" "Ir a 10.5"
    click A10_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-6-personalizar-el-prompt-ps1" "Ir a 10.6"
    click A10_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-7-source-y-recargar-configuracion" "Ir a 10.7"
    click A10_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-8-scripts-personales-en-local-bin" "Ir a 10.8"
    click A10_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-9-buenas-practicas-de-configuracion" "Ir a 10.9"
```

<a id="10-1-variables-de-shell-y-variables-de-entorno"></a>

## 10.1. Variables de shell y variables de entorno

Una variable de shell:

```bash
proyecto="demo"
echo "$proyecto"
```

no se transmite automáticamente a procesos hijos. `export` la incorpora al entorno:

```bash
export MODO="desarrollo"
```

Se puede inspeccionar con:

```bash
printenv MODO
env | sort
```

Las variables de entorno son una forma habitual de configurar programas sin modificar su código, pero no deben utilizarse como excusa para exponer secretos en logs o comandos visibles.

---

<a id="10-2-path-y-resolucion-de-comandos"></a>

## 10.2. PATH y resolución de comandos

`PATH` contiene directorios separados por `:` donde la shell busca ejecutables:

```bash
echo "$PATH"
type -a python3
command -v git
```

Para añadir scripts personales:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

El orden importa: si dos directorios contienen un ejecutable con el mismo nombre, normalmente se usa el primero encontrado.

Añadir `.` al principio de `$PATH` puede hacer que un archivo malicioso del directorio actual suplante un comando esperado, por lo que no es una configuración recomendable de forma general.

---

<a id="10-3-shell-interactiva-login-shell-y-archivos-de-inicio"></a>

## 10.3. Shell interactiva, login shell y archivos de inicio

Bash no lee siempre los mismos archivos. De forma simplificada:

```text
login shell        → /etc/profile → ~/.bash_profile / ~/.bash_login / ~/.profile
interactive no-login → ~/.bashrc
```

En Ubuntu es habitual que `.profile` termine cargando `.bashrc` cuando corresponde, pero el comportamiento debe comprobarse en la configuración real.

Esta distinción explica por qué una variable “funciona al abrir una terminal” pero no en otro contexto, o por qué un script ejecutado por systemd no hereda la misma configuración interactiva.

---

<a id="10-4-que-poner-en-bashrc"></a>

## 10.4. Qué poner en ~/.bashrc

`.bashrc` es apropiado para configuración de shells interactivas, por ejemplo:

```bash
alias ll='ls -alF'
export EDITOR=nano
```

También puede cargar otros archivos propios:

```bash
[ -f "$HOME/.bash_aliases" ] && source "$HOME/.bash_aliases"
```

Conviene evitar tareas lentas, comandos que imprimen mucha salida, lanzamientos de aplicaciones o cambios globales inesperados cada vez que se abre una shell. Un `.bashrc` enorme y lleno de efectos secundarios dificulta depurar problemas.

---

<a id="10-5-aliases-y-funciones"></a>

## 10.5. Aliases y funciones

Un alias sustituye texto al inicio de una orden:

```bash
alias gs='git status'
```

Es ideal para abreviaturas sencillas. Cuando hay argumentos, lógica o varias órdenes, una función suele ser más clara:

```bash
mkcd() {
    mkdir -p "$1" && cd "$1"
}
```

Los alias no deben ocultar de forma peligrosa el comportamiento de comandos destructivos. Es mejor aprender primero el comando real y usar abreviaturas después.

---

<a id="10-6-personalizar-el-prompt-ps1"></a>

## 10.6. Personalizar el prompt PS1

`PS1` controla el prompt interactivo. Un ejemplo sencillo:

```bash
PS1='\u@\h:\w\$ '
```

Bash reconoce secuencias como `\u` (usuario), `\h` (host) y `\w` (ruta). Un prompt puede incorporar estado de Git u otros datos, pero ejecutar comandos costosos en cada redibujado puede volver lenta la terminal.

La personalización debe mejorar contexto y legibilidad, no ocultar información importante.

---

<a id="10-7-source-y-recargar-configuracion"></a>

## 10.7. source y recargar configuración

Tras editar `.bashrc` puede cargarse en la shell actual:

```bash
source ~/.bashrc
# equivalente habitual:
. ~/.bashrc
```

`source` ejecuta el archivo **en la shell actual**, por lo que puede modificar variables, funciones y directorio actual. En cambio, ejecutar un script como proceso separado no puede cambiar de forma permanente el entorno de su proceso padre.

Esta diferencia explica por qué un script que hace `cd` no deja a tu terminal en otro directorio al terminar.

---

<a id="10-8-scripts-personales-en-local-bin"></a>

## 10.8. Scripts personales en ~/.local/bin

Una organización práctica es guardar utilidades ejecutables del usuario en:

```text
~/.local/bin/
```

si ese directorio está en `$PATH`. Así puedes ejecutar:

```bash
mi_herramienta
```

sin copiar scripts a `/usr/local/bin` ni necesitar `sudo`.

Para herramientas compartidas por todo el sistema puede tener sentido `/usr/local/bin`, pero debe existir una política clara de instalación y actualización.

---

<a id="10-9-buenas-practicas-de-configuracion"></a>

## 10.9. Buenas prácticas de configuración

Algunas reglas ayudan a mantener un entorno reproducible:

- comentar bloques no obvios;
- separar aliases y funciones si crecen demasiado;
- comprobar si un archivo/directorio existe antes de usarlo;
- no guardar tokens directamente en `.bashrc` si hay alternativas más seguras;
- versionar configuraciones públicas con cuidado de no incluir secretos;
- distinguir configuración interactiva de configuración de servicios/scripts.

Si una herramienta necesita un entorno especial, suele ser mejor documentarlo cerca del proyecto que llenar `.bashrc` con ajustes globales difíciles de rastrear.

---

## Recursos previstos del apartado

- **Código grande:** `TODO` — Configuración modular de `.bashrc` con aliases, funciones y `$PATH` personal.
- **Imagen:** `TODO` — Diagrama login shell vs interactive non-login shell y archivos que se leen.
- **Vídeo:** `TODO` — Añadir una función a `.bashrc`, recargarla y comprobar resolución con `type`.

---


---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Linux (5) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5))

La siguiente página comienza con:

- **11. Bash scripting: fundamentos**
- [11.1. Shebang, permisos y formas de ejecutar un script](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-1-shebang-permisos-y-formas-de-ejecutar-un-script)

[⬆️ Volver al índice de esta página](#indice-linux-4)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
