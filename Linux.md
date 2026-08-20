<a id="inicio"></a>
<a id="linux"></a>

# Linux

> Hoja explicativa de la wiki **Programación** dedicada al uso práctico de Ubuntu/Linux desde terminal, Bash/Shell scripting, administración básica, herramientas de desarrollo, Git y GitHub.
>
> **Estado de la hoja:** borrador estructural avanzado. Los ejemplos breves necesarios para entender los conceptos están incluidos; los códigos grandes, imágenes y vídeos se crearán posteriormente y aparecen como `TODO`.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Programación / herramientas de desarrollo |
| Hoja | Linux |
| Entorno principal | Ubuntu/Linux |
| Shell principal | Bash |
| Nivel | Básico → Intermedio → Avanzado práctico |
| Requisitos | Manejo básico de ordenador; programación no obligatoria para empezar |
| Herramientas | Terminal, Bash, GNU Coreutils, systemd, OpenSSH, Git, GitHub |
| Aplicaciones | Desarrollo, automatización, servidores, diagnóstico, administración y colaboración |
| Código grande | TODO |
| Imágenes/GIF | TODO |
| Vídeos | TODO |

---

## 🧭 Antes de leer esta página

No es necesario dominar C++ o Python para comenzar. Cuando Linux interactúe con esos lenguajes se enlazará a sus hojas para evitar repetir teoría:

- [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)

Esta hoja **no explica ROS2 como tema propio**. Puede aparecer alguna referencia contextual cuando sea útil, pero ROS2 pertenece a su repositorio específico. Tampoco desarrolla programación POSIX/kernel en C/C++; esa materia queda fuera del alcance de esta wiki.

---

<a id="indice-linux-1"></a>

## 📑 Índice general

> Los apartados principales muestran el temario; **los enlaces están en los subapartados**, siguiendo el formato de la hoja de Grafos.

1. **Linux, terminal y shell**
   - [1.1. Linux, distribución, terminal y shell](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-1-linux-distribucion-terminal-y-shell)
   - [1.2. Abrir una terminal y leer el prompt](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-2-abrir-una-terminal-y-leer-el-prompt)
   - [1.3. Anatomía de un comando: orden, opciones y argumentos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-3-anatomia-de-un-comando-orden-opciones-y-argumentos)
   - [1.4. Ayuda integrada: man, --help, info, apropos y whatis](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-4-ayuda-integrada-man-help-info-apropos-y-whatis)
   - [1.5. Historial, autocompletado y atajos de terminal](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-5-historial-autocompletado-y-atajos-de-terminal)
2. **Sistema de archivos y navegación**
   - [2.1. El árbol de directorios de Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-1-el-arbol-de-directorios-de-linux)
   - [2.2. pwd, ls, cd y tree](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-2-pwd-ls-cd-y-tree)
   - [2.3. Rutas absolutas, relativas, ., .. y ~](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-3-rutas-absolutas-relativas-y)
   - [2.4. Archivos ocultos y nombres en Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-4-archivos-ocultos-y-nombres-en-linux)
   - [2.5. Montajes y la idea de “todo bajo /”](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-5-montajes-y-la-idea-de-todo-bajo)
3. **Archivos, directorios y contenido de texto**
   - [3.1. Crear, copiar, mover y eliminar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-1-crear-copiar-mover-y-eliminar)
   - [3.2. Leer archivos: cat, less, head, tail, nl y wc](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-2-leer-archivos-cat-less-head-tail-nl-y-wc)
   - [3.3. Editar desde terminal: nano y nociones de Vim](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-3-editar-desde-terminal-nano-y-nociones-de-vim)
   - [3.4. Enlaces simbólicos y enlaces duros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-4-enlaces-simbolicos-y-enlaces-duros)
   - [3.5. Identificar archivos con file y stat](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-5-identificar-archivos-con-file-y-stat)
   - [3.6. Comodines y expansiones de nombres](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-6-comodines-y-expansiones-de-nombres)
4. **Entrada/salida, redirecciones, búsqueda y procesamiento de texto**
   - [4.1. stdin, stdout y stderr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-1-stdin-stdout-y-stderr)
   - [4.2. Redirecciones: >, >>, <, 2> y &>](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-2-redirecciones-2-y-y)
   - [4.3. Pipelines con | y tee](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-3-pipelines-con-y-tee)
   - [4.4. Buscar dentro de texto con grep y expresiones regulares](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-4-buscar-dentro-de-texto-con-grep-y-expresiones-regulares)
   - [4.5. Buscar archivos: find, locate, which, type y whereis](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-5-buscar-archivos-find-locate-which-type-y-whereis)
   - [4.6. Ordenar y transformar: sort, uniq, cut, tr, paste y column](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-6-ordenar-y-transformar-sort-uniq-cut-tr-paste-y-column)
   - [4.7. xargs y nombres de archivo seguros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-7-xargs-y-nombres-de-archivo-seguros)
5. **Usuarios, grupos, permisos y sudo**
   - [5.1. Usuarios, grupos e identidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-1-usuarios-grupos-e-identidad)
   - [5.2. Modelo rwx para usuario, grupo y otros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-2-modelo-rwx-para-usuario-grupo-y-otros)
   - [5.3. chmod: forma simbólica y octal](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-3-chmod-forma-simbolica-y-octal)
   - [5.4. chown y chgrp](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-4-chown-y-chgrp)
   - [5.5. sudo y el usuario root](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-5-sudo-y-el-usuario-root)
   - [5.6. umask y permisos por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-6-umask-y-permisos-por-defecto)
   - [5.7. Permisos en directorios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-7-permisos-en-directorios)
   - [5.8. ACLs: permisos adicionales cuando rwx no basta](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-8-acls-permisos-adicionales-cuando-rwx-no-basta)
6. **Procesos, trabajos y señales**
   - [6.1. Proceso, PID, PPID y árbol de procesos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-1-proceso-pid-ppid-y-arbol-de-procesos)
   - [6.2. Inspeccionar procesos con ps, top y htop](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-2-inspeccionar-procesos-con-ps-top-y-htop)
   - [6.3. Foreground, background, jobs, fg y bg](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-3-foreground-background-jobs-fg-y-bg)
   - [6.4. Señales: kill, pkill y Ctrl+C](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-4-senales-kill-pkill-y-ctrlc)
   - [6.5. nohup, disown y sesiones persistentes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-5-nohup-disown-y-sesiones-persistentes)
   - [6.6. Prioridad: nice y renice](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-6-prioridad-nice-y-renice)
7. **Información del sistema, almacenamiento, paquetes y compresión**
   - [7.1. Identificar sistema y recursos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-1-identificar-sistema-y-recursos)
   - [7.2. Espacio, discos y montajes: df, du, lsblk y findmnt](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-2-espacio-discos-y-montajes-df-du-lsblk-y-findmnt)
   - [7.3. tar, gzip, xz y zip](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-3-tar-gzip-xz-y-zip)
   - [7.4. APT: update, install, remove, search y upgrade](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-4-apt-update-install-remove-search-y-upgrade)
   - [7.5. dpkg y paquetes .deb](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-5-dpkg-y-paquetes-deb)
   - [7.6. Snap y otros formatos de distribución](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-6-snap-y-otros-formatos-de-distribucion)
8. **Red, diagnóstico y acceso remoto**
   - [8.1. Direcciones, rutas, DNS y conectividad básica](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-1-direcciones-rutas-dns-y-conectividad-basica)
   - [8.2. Puertos y sockets con ss](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-2-puertos-y-sockets-con-ss)
   - [8.3. SSH: iniciar una sesión remota](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-3-ssh-iniciar-una-sesion-remota)
   - [8.4. Claves SSH y ssh-agent](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-4-claves-ssh-y-ssh-agent)
   - [8.5. Copiar y sincronizar: scp, sftp y rsync](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-5-copiar-y-sincronizar-scp-sftp-y-rsync)
   - [8.6. Ejecutar órdenes remotas y túneles SSH](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-6-ejecutar-ordenes-remotas-y-tuneles-ssh)
   - [8.7. Firewall básico con UFW](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-7-firewall-basico-con-ufw)
9. **Servicios, systemd y logs**
   - [9.1. Qué es systemd y qué es una unidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-1-que-es-systemd-y-que-es-una-unidad)
   - [9.2. start, stop, restart, reload, enable y disable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-2-start-stop-restart-reload-enable-y-disable)
   - [9.3. Leer el estado de un servicio](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-3-leer-el-estado-de-un-servicio)
   - [9.4. journalctl: filtrar logs de systemd](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-4-journalctl-filtrar-logs-de-systemd)
   - [9.5. /var/log, dmesg y estrategia de diagnóstico](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-5-var-log-dmesg-y-estrategia-de-diagnostico)
   - [9.6. Crear un servicio propio: visión general](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-6-crear-un-servicio-propio-vision-general)
10. **Variables de entorno, PATH, .bashrc y archivos de inicio**
   - [10.1. Variables de shell y variables de entorno](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-1-variables-de-shell-y-variables-de-entorno)
   - [10.2. PATH y resolución de comandos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-2-path-y-resolucion-de-comandos)
   - [10.3. Shell interactiva, login shell y archivos de inicio](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-3-shell-interactiva-login-shell-y-archivos-de-inicio)
   - [10.4. Qué poner en ~/.bashrc](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-4-que-poner-en-bashrc)
   - [10.5. Aliases y funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-5-aliases-y-funciones)
   - [10.6. Personalizar el prompt PS1](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-6-personalizar-el-prompt-ps1)
   - [10.7. source y recargar configuración](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-7-source-y-recargar-configuracion)
   - [10.8. Scripts personales en ~/.local/bin](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-8-scripts-personales-en-local-bin)
   - [10.9. Buenas prácticas de configuración](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-9-buenas-practicas-de-configuracion)
11. **Bash scripting: fundamentos**
   - [11.1. Shebang, permisos y formas de ejecutar un script](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-1-shebang-permisos-y-formas-de-ejecutar-un-script)
   - [11.2. Variables, comillas y expansiones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-2-variables-comillas-y-expansiones)
   - [11.3. Parámetros posicionales: $0, $1, $#, $@ y $?](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-3-parametros-posicionales-0-1-y)
   - [11.4. Leer entrada con read](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-4-leer-entrada-con-read)
   - [11.5. Tests, [[ ]], comparaciones y aritmética](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-5-tests-comparaciones-y-aritmetica)
   - [11.6. if, elif, else y case](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-6-if-elif-else-y-case)
   - [11.7. Bucles for, while y lectura línea a línea](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-7-bucles-for-while-y-lectura-linea-a-linea)
   - [11.8. Funciones, local y valores de retorno](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-8-funciones-local-y-valores-de-retorno)
   - [11.9. Arrays indexados y asociativos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-9-arrays-indexados-y-asociativos)
   - [11.10. Sustitución de comandos y sustitución de procesos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-10-sustitucion-de-comandos-y-sustitucion-de-procesos)
12. **Bash robusto y automatización**
   - [12.1. Estados de salida, &&, ||, ; y agrupación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-1-estados-de-salida-yy-y-agrupacion)
   - [12.2. set -euo pipefail: utilidad y límites](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-2-set-euo-pipefail-utilidad-y-limites)
   - [12.3. trap y limpieza al salir](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-3-trap-y-limpieza-al-salir)
   - [12.4. Archivos temporales con mktemp](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-4-archivos-temporales-con-mktemp)
   - [12.5. Opciones de línea de comandos con getopts](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-5-opciones-de-linea-de-comandos-con-getopts)
   - [12.6. Logs, depuración y ShellCheck](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-6-logs-depuracion-y-shellcheck)
   - [12.7. Automatización con cron](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-7-automatizacion-con-cron)
   - [12.8. Timers de systemd](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-8-timers-de-systemd)
   - [12.9. Patrón de un script mantenible](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-9-patron-de-un-script-mantenible)
13. **Herramientas de desarrollo en Linux**
   - [13.1. Paquetes de desarrollo y build-essential](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-1-paquetes-de-desarrollo-y-build-essential)
   - [13.2. Compilar desde terminal con gcc y g++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-2-compilar-desde-terminal-con-gcc-y-g)
   - [13.3. GNU Make](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-3-gnu-make)
   - [13.4. CMake desde la terminal](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-4-cmake-desde-la-terminal)
   - [13.5. Ejecutar Python desde Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-5-ejecutar-python-desde-linux)
   - [13.6. Depuración con GDB](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-6-depuracion-con-gdb)
   - [13.7. Memoria y rendimiento con Valgrind](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-7-memoria-y-rendimiento-con-valgrind)
   - [13.8. strace, ltrace y lsof](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-8-strace-ltrace-y-lsof)
   - [13.9. tmux y sesiones de trabajo persistentes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-9-tmux-y-sesiones-de-trabajo-persistentes)
14. **Git: control de versiones desde la terminal**
   - [14.1. Qué problema resuelve Git y modelo de estados](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-1-que-problema-resuelve-git-y-modelo-de-estados)
   - [14.2. Instalación y configuración inicial](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-2-instalacion-y-configuracion-inicial)
   - [14.3. Crear o clonar repositorios: init y clone](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-3-crear-o-clonar-repositorios-init-y-clone)
   - [14.4. status, add y commit](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-4-status-add-y-commit)
   - [14.5. diff, log y show](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-5-diff-log-y-show)
   - [14.6. .gitignore y archivos que no deben versionarse](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-6-gitignore-y-archivos-que-no-deben-versionarse)
   - [14.7. Ramas: branch, switch y merge](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-7-ramas-branch-switch-y-merge)
   - [14.8. Conflictos de merge](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-8-conflictos-de-merge)
   - [14.9. Remotos: remote, fetch, pull y push](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-9-remotos-remote-fetch-pull-y-push)
   - [14.10. Tags](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-10-tags)
   - [14.11. stash](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-11-stash)
   - [14.12. restore, reset y revert](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-12-restore-reset-y-revert)
   - [14.13. rebase y cherry-pick](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-13-rebase-y-cherry-pick)
   - [14.14. reflog y recuperación de errores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-14-reflog-y-recuperacion-de-errores)
   - [14.15. Buenas prácticas de historial y flujo de trabajo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-15-buenas-practicas-de-historial-y-flujo-de-trabajo)
15. **GitHub: colaboración, autenticación y automatización**
   - [15.1. Git frente a GitHub](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-1-git-frente-a-github)
   - [15.2. Autenticación: SSH y tokens](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-2-autenticacion-ssh-y-tokens)
   - [15.3. Crear un remoto y publicar una rama](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-3-crear-un-remoto-y-publicar-una-rama)
   - [15.4. Forks y pull requests](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-4-forks-y-pull-requests)
   - [15.5. Issues, revisiones y organización del trabajo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-5-issues-revisiones-y-organizacion-del-trabajo)
   - [15.6. Tags y Releases](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-6-tags-y-releases)
   - [15.7. Qué es GitHub Actions](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-7-que-es-github-actions)
   - [15.8. Workflow YAML mínimo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-8-workflow-yaml-minimo)
   - [15.9. Secrets, permisos y seguridad de Actions](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-9-secrets-permisos-y-seguridad-de-actions)
16. **Ejercicios y proyecto final de Linux**
   - [16.1. Ejercicios de terminal y archivos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-1-ejercicios-de-terminal-y-archivos)
   - [16.2. Ejercicios de Bash](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-2-ejercicios-de-bash)
   - [16.3. Ejercicios de sistema y diagnóstico](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-3-ejercicios-de-sistema-y-diagnostico)
   - [16.4. Ejercicios de Git y GitHub](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-4-ejercicios-de-git-y-github)
   - [16.5. Proyecto final: preparar y mantener un entorno reproducible](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-5-proyecto-final-preparar-y-mantener-un-entorno-reproducible)
17. **Resumen, recursos previstos y conexiones**
   - [17.1. Modelo mental de trabajo en Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-1-modelo-mental-de-trabajo-en-linux)
   - [17.2. Referencia rápida de comandos por objetivo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-2-referencia-rapida-de-comandos-por-objetivo)
   - [17.3. Inventario de códigos, imágenes y vídeos pendientes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-3-inventario-de-codigos-imagenes-y-videos-pendientes)
   - [17.4. Conexiones con C++ y Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-4-conexiones-con-c-y-python)
   - [17.5. Siguientes pasos recomendados](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-5-siguientes-pasos-recomendados)

---

## 🧠 Mapa mental general de la hoja

> El mapa organiza los apartados en paralelo, como en la hoja de Grafos. Los nodos usan enlaces absolutos para que sigan funcionando dentro del visor Mermaid de GitHub.

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    L([Linux])
    subgraph SG17["17. Resumen, recursos previstos y conexiones"]
        direction LR
        S17N["17. Resumen, recursos previstos y conexiones"]
        S17_1["17.1. Modelo mental de trabajo en Linux"]
        S17N --> S17_1
        S17_2["17.2. Referencia rápida<br/>de comandos por objetivo"]
        S17_1 --> S17_2
        S17_3["17.3. Inventario de códigos,<br/>imágenes y vídeos pendientes"]
        S17_2 --> S17_3
        S17_4["17.4. Conexiones con C++ y Python"]
        S17_3 --> S17_4
        S17_5["17.5. Siguientes pasos recomendados"]
        S17_4 --> S17_5
    end
    subgraph SG16["16. Ejercicios y proyecto final de Linux"]
        direction LR
        S16N["16. Ejercicios y proyecto final de Linux"]
        S16_1["16.1. Ejercicios de terminal y archivos"]
        S16N --> S16_1
        S16_2["16.2. Ejercicios de Bash"]
        S16_1 --> S16_2
        S16_3["16.3. Ejercicios de sistema y diagnóstico"]
        S16_2 --> S16_3
        S16_4["16.4. Ejercicios de Git y GitHub"]
        S16_3 --> S16_4
        S16_5["16.5. Proyecto final: preparar<br/>y mantener un entorno reproducible"]
        S16_4 --> S16_5
    end
    subgraph SG15["15. GitHub: colaboración, autenticación y automatización"]
        direction LR
        S15N["15. GitHub: colaboración, autenticación y automatización"]
        S15_1["15.1. Git frente a GitHub"]
        S15N --> S15_1
        S15_2["15.2. Autenticación: SSH y tokens"]
        S15_1 --> S15_2
        S15_3["15.3. Crear un remoto y publicar una rama"]
        S15_2 --> S15_3
        S15_4["15.4. Forks y pull requests"]
        S15_3 --> S15_4
        S15_5["15.5. Issues, revisiones<br/>y organización del trabajo"]
        S15_4 --> S15_5
        S15_6["15.6. Tags y Releases"]
        S15_5 --> S15_6
        S15_7["15.7. Qué es GitHub Actions"]
        S15_6 --> S15_7
        S15_8["15.8. Workflow YAML mínimo"]
        S15_7 --> S15_8
        S15_9["15.9. Secrets, permisos y seguridad de Actions"]
        S15_8 --> S15_9
    end
    subgraph SG14["14. Git: control de versiones desde la terminal"]
        direction LR
        S14N["14. Git: control de versiones desde la terminal"]
        S14_1["14.1. Qué problema resuelve<br/>Git y modelo de estados"]
        S14N --> S14_1
        S14_2["14.2. Instalación y configuración inicial"]
        S14_1 --> S14_2
        S14_3["14.3. Crear o clonar<br/>repositorios: init y clone"]
        S14_2 --> S14_3
        S14_4["14.4. status, add y commit"]
        S14_3 --> S14_4
        S14_5["14.5. diff, log y show"]
        S14_4 --> S14_5
        S14_6["14.6. .gitignore y archivos<br/>que no deben versionarse"]
        S14_5 --> S14_6
        S14_7["14.7. Ramas: branch, switch y merge"]
        S14_6 --> S14_7
        S14_8["14.8. Conflictos de merge"]
        S14_7 --> S14_8
        S14_9["14.9. Remotos: remote, fetch, pull y push"]
        S14_8 --> S14_9
        S14_10["14.10. Tags"]
        S14_9 --> S14_10
        S14_11["14.11. stash"]
        S14_10 --> S14_11
        S14_12["14.12. restore, reset y revert"]
        S14_11 --> S14_12
        S14_13["14.13. rebase y cherry-pick"]
        S14_12 --> S14_13
        S14_14["14.14. reflog y recuperación de errores"]
        S14_13 --> S14_14
        S14_15["14.15. Buenas prácticas de<br/>historial y flujo de trabajo"]
        S14_14 --> S14_15
    end
    subgraph SG13["13. Herramientas de desarrollo en Linux"]
        direction LR
        S13N["13. Herramientas de desarrollo en Linux"]
        S13_1["13.1. Paquetes de desarrollo y build-essential"]
        S13N --> S13_1
        S13_2["13.2. Compilar desde terminal con gcc y g++"]
        S13_1 --> S13_2
        S13_3["13.3. GNU Make"]
        S13_2 --> S13_3
        S13_4["13.4. CMake desde la terminal"]
        S13_3 --> S13_4
        S13_5["13.5. Ejecutar Python desde Linux"]
        S13_4 --> S13_5
        S13_6["13.6. Depuración con GDB"]
        S13_5 --> S13_6
        S13_7["13.7. Memoria y rendimiento con Valgrind"]
        S13_6 --> S13_7
        S13_8["13.8. strace, ltrace y lsof"]
        S13_7 --> S13_8
        S13_9["13.9. tmux y sesiones de trabajo persistentes"]
        S13_8 --> S13_9
    end
    subgraph SG12["12. Bash robusto y automatización"]
        direction LR
        S12N["12. Bash robusto y automatización"]
        S12_1["12.1. Estados de salida,<br/>&&, ||, ; y agrupación"]
        S12N --> S12_1
        S12_2["12.2. set -euo pipefail: utilidad y límites"]
        S12_1 --> S12_2
        S12_3["12.3. trap y limpieza al salir"]
        S12_2 --> S12_3
        S12_4["12.4. Archivos temporales con mktemp"]
        S12_3 --> S12_4
        S12_5["12.5. Opciones de línea<br/>de comandos con getopts"]
        S12_4 --> S12_5
        S12_6["12.6. Logs, depuración y ShellCheck"]
        S12_5 --> S12_6
        S12_7["12.7. Automatización con cron"]
        S12_6 --> S12_7
        S12_8["12.8. Timers de systemd"]
        S12_7 --> S12_8
        S12_9["12.9. Patrón de un script mantenible"]
        S12_8 --> S12_9
    end
    subgraph SG11["11. Bash scripting: fundamentos"]
        direction LR
        S11N["11. Bash scripting: fundamentos"]
        S11_1["11.1. Shebang, permisos y<br/>formas de ejecutar un script"]
        S11N --> S11_1
        S11_2["11.2. Variables, comillas y expansiones"]
        S11_1 --> S11_2
        S11_3["11.3. Parámetros posicionales: $0,<br/>$1, $#, $@ y $?"]
        S11_2 --> S11_3
        S11_4["11.4. Leer entrada con read"]
        S11_3 --> S11_4
        S11_5["11.5. Tests, [[ ]], comparaciones y aritmética"]
        S11_4 --> S11_5
        S11_6["11.6. if, elif, else y case"]
        S11_5 --> S11_6
        S11_7["11.7. Bucles for, while<br/>y lectura línea a línea"]
        S11_6 --> S11_7
        S11_8["11.8. Funciones, local y valores de retorno"]
        S11_7 --> S11_8
        S11_9["11.9. Arrays indexados y asociativos"]
        S11_8 --> S11_9
        S11_10["11.10. Sustitución de comandos<br/>y sustitución de procesos"]
        S11_9 --> S11_10
    end
    subgraph SG10["10. Variables de entorno, PATH, .bashrc y archivos de inicio"]
        direction LR
        S10N["10. Variables de entorno, PATH, .bashrc y archivos de inicio"]
        S10_1["10.1. Variables de shell<br/>y variables de entorno"]
        S10N --> S10_1
        S10_2["10.2. PATH y resolución de comandos"]
        S10_1 --> S10_2
        S10_3["10.3. Shell interactiva, login<br/>shell y archivos de inicio"]
        S10_2 --> S10_3
        S10_4["10.4. Qué poner en ~/.bashrc"]
        S10_3 --> S10_4
        S10_5["10.5. Aliases y funciones"]
        S10_4 --> S10_5
        S10_6["10.6. Personalizar el prompt PS1"]
        S10_5 --> S10_6
        S10_7["10.7. source y recargar configuración"]
        S10_6 --> S10_7
        S10_8["10.8. Scripts personales en ~/.local/bin"]
        S10_7 --> S10_8
        S10_9["10.9. Buenas prácticas de configuración"]
        S10_8 --> S10_9
    end
    subgraph SG9["9. Servicios, systemd y logs"]
        direction LR
        S9N["9. Servicios, systemd y logs"]
        S9_1["9.1. Qué es systemd y qué es una unidad"]
        S9N --> S9_1
        S9_2["9.2. start, stop, restart,<br/>reload, enable y disable"]
        S9_1 --> S9_2
        S9_3["9.3. Leer el estado de un servicio"]
        S9_2 --> S9_3
        S9_4["9.4. journalctl: filtrar logs de systemd"]
        S9_3 --> S9_4
        S9_5["9.5. /var/log, dmesg<br/>y estrategia de diagnóstico"]
        S9_4 --> S9_5
        S9_6["9.6. Crear un servicio propio: visión general"]
        S9_5 --> S9_6
    end
    subgraph SG8["8. Red, diagnóstico y acceso remoto"]
        direction LR
        S8N["8. Red, diagnóstico y acceso remoto"]
        S8_1["8.1. Direcciones, rutas,<br/>DNS y conectividad básica"]
        S8N --> S8_1
        S8_2["8.2. Puertos y sockets con ss"]
        S8_1 --> S8_2
        S8_3["8.3. SSH: iniciar una sesión remota"]
        S8_2 --> S8_3
        S8_4["8.4. Claves SSH y ssh-agent"]
        S8_3 --> S8_4
        S8_5["8.5. Copiar y sincronizar: scp, sftp y rsync"]
        S8_4 --> S8_5
        S8_6["8.6. Ejecutar órdenes remotas y túneles SSH"]
        S8_5 --> S8_6
        S8_7["8.7. Firewall básico con UFW"]
        S8_6 --> S8_7
    end
    subgraph SG7["7. Información del sistema, almacenamiento, paquetes y compresión"]
        direction LR
        S7N["7. Información del sistema, almacenamiento, paquetes y compresión"]
        S7_1["7.1. Identificar sistema y recursos"]
        S7N --> S7_1
        S7_2["7.2. Espacio, discos y montajes:<br/>df, du, lsblk y findmnt"]
        S7_1 --> S7_2
        S7_3["7.3. tar, gzip, xz y zip"]
        S7_2 --> S7_3
        S7_4["7.4. APT: update, install,<br/>remove, search y upgrade"]
        S7_3 --> S7_4
        S7_5["7.5. dpkg y paquetes .deb"]
        S7_4 --> S7_5
        S7_6["7.6. Snap y otros formatos de distribución"]
        S7_5 --> S7_6
    end
    subgraph SG6["6. Procesos, trabajos y señales"]
        direction LR
        S6N["6. Procesos, trabajos y señales"]
        S6_1["6.1. Proceso, PID, PPID y árbol de procesos"]
        S6N --> S6_1
        S6_2["6.2. Inspeccionar procesos con ps, top y htop"]
        S6_1 --> S6_2
        S6_3["6.3. Foreground, background, jobs, fg y bg"]
        S6_2 --> S6_3
        S6_4["6.4. Señales: kill, pkill y Ctrl+C"]
        S6_3 --> S6_4
        S6_5["6.5. nohup, disown y sesiones persistentes"]
        S6_4 --> S6_5
        S6_6["6.6. Prioridad: nice y renice"]
        S6_5 --> S6_6
    end
    subgraph SG5["5. Usuarios, grupos, permisos y sudo"]
        direction LR
        S5N["5. Usuarios, grupos, permisos y sudo"]
        S5_1["5.1. Usuarios, grupos e identidad"]
        S5N --> S5_1
        S5_2["5.2. Modelo rwx para usuario, grupo y otros"]
        S5_1 --> S5_2
        S5_3["5.3. chmod: forma simbólica y octal"]
        S5_2 --> S5_3
        S5_4["5.4. chown y chgrp"]
        S5_3 --> S5_4
        S5_5["5.5. sudo y el usuario root"]
        S5_4 --> S5_5
        S5_6["5.6. umask y permisos por defecto"]
        S5_5 --> S5_6
        S5_7["5.7. Permisos en directorios"]
        S5_6 --> S5_7
        S5_8["5.8. ACLs: permisos adicionales<br/>cuando rwx no basta"]
        S5_7 --> S5_8
    end
    subgraph SG4["4. Entrada/salida, redirecciones, búsqueda y procesamiento de texto"]
        direction LR
        S4N["4. Entrada/salida, redirecciones, búsqueda y procesamiento de texto"]
        S4_1["4.1. stdin, stdout y stderr"]
        S4N --> S4_1
        S4_2["4.2. Redirecciones: >, >>, <, 2> y &>"]
        S4_1 --> S4_2
        S4_3["4.3. Pipelines con | y tee"]
        S4_2 --> S4_3
        S4_4["4.4. Buscar dentro de texto<br/>con grep y expresiones regulares"]
        S4_3 --> S4_4
        S4_5["4.5. Buscar archivos: find,<br/>locate, which, type y whereis"]
        S4_4 --> S4_5
        S4_6["4.6. Ordenar y transformar: sort,<br/>uniq, cut, tr, paste y column"]
        S4_5 --> S4_6
        S4_7["4.7. xargs y nombres de archivo seguros"]
        S4_6 --> S4_7
    end
    subgraph SG3["3. Archivos, directorios y contenido de texto"]
        direction LR
        S3N["3. Archivos, directorios y contenido de texto"]
        S3_1["3.1. Crear, copiar, mover y eliminar"]
        S3N --> S3_1
        S3_2["3.2. Leer archivos: cat, less,<br/>head, tail, nl y wc"]
        S3_1 --> S3_2
        S3_3["3.3. Editar desde terminal:<br/>nano y nociones de Vim"]
        S3_2 --> S3_3
        S3_4["3.4. Enlaces simbólicos y enlaces duros"]
        S3_3 --> S3_4
        S3_5["3.5. Identificar archivos con file y stat"]
        S3_4 --> S3_5
        S3_6["3.6. Comodines y expansiones de nombres"]
        S3_5 --> S3_6
    end
    subgraph SG2["2. Sistema de archivos y navegación"]
        direction LR
        S2N["2. Sistema de archivos y navegación"]
        S2_1["2.1. El árbol de directorios de Linux"]
        S2N --> S2_1
        S2_2["2.2. pwd, ls, cd y tree"]
        S2_1 --> S2_2
        S2_3["2.3. Rutas absolutas, relativas, ., .. y ~"]
        S2_2 --> S2_3
        S2_4["2.4. Archivos ocultos y nombres en Linux"]
        S2_3 --> S2_4
        S2_5["2.5. Montajes y la idea de “todo bajo /”"]
        S2_4 --> S2_5
    end
    subgraph SG1["1. Linux, terminal y shell"]
        direction LR
        S1N["1. Linux, terminal y shell"]
        S1_1["1.1. Linux, distribución, terminal y shell"]
        S1N --> S1_1
        S1_2["1.2. Abrir una terminal y leer el prompt"]
        S1_1 --> S1_2
        S1_3["1.3. Anatomía de un<br/>comando: orden, opciones y argumentos"]
        S1_2 --> S1_3
        S1_4["1.4. Ayuda integrada: man,<br/>--help, info, apropos y whatis"]
        S1_3 --> S1_4
        S1_5["1.5. Historial, autocompletado<br/>y atajos de terminal"]
        S1_4 --> S1_5
    end
    L --> S17N
    L --> S16N
    L --> S15N
    L --> S14N
    L --> S13N
    L --> S12N
    L --> S11N
    L --> S10N
    L --> S9N
    L --> S8N
    L --> S7N
    L --> S6N
    L --> S5N
    L --> S4N
    L --> S3N
    L --> S2N
    L --> S1N
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class S1N section;
    class S1_1 item;
    class S1_2 item;
    class S1_3 item;
    class S1_4 item;
    class S1_5 item;
    class S2N section;
    class S2_1 item;
    class S2_2 item;
    class S2_3 item;
    class S2_4 item;
    class S2_5 item;
    class S3N section;
    class S3_1 item;
    class S3_2 item;
    class S3_3 item;
    class S3_4 item;
    class S3_5 item;
    class S3_6 item;
    class S4N section;
    class S4_1 item;
    class S4_2 item;
    class S4_3 item;
    class S4_4 item;
    class S4_5 item;
    class S4_6 item;
    class S4_7 item;
    class S5N section;
    class S5_1 item;
    class S5_2 item;
    class S5_3 item;
    class S5_4 item;
    class S5_5 item;
    class S5_6 item;
    class S5_7 item;
    class S5_8 item;
    class S6N section;
    class S6_1 item;
    class S6_2 item;
    class S6_3 item;
    class S6_4 item;
    class S6_5 item;
    class S6_6 item;
    class S7N section;
    class S7_1 item;
    class S7_2 item;
    class S7_3 item;
    class S7_4 item;
    class S7_5 item;
    class S7_6 item;
    class S8N section;
    class S8_1 item;
    class S8_2 item;
    class S8_3 item;
    class S8_4 item;
    class S8_5 item;
    class S8_6 item;
    class S8_7 item;
    class S9N section;
    class S9_1 item;
    class S9_2 item;
    class S9_3 item;
    class S9_4 item;
    class S9_5 item;
    class S9_6 item;
    class S10N section;
    class S10_1 item;
    class S10_2 item;
    class S10_3 item;
    class S10_4 item;
    class S10_5 item;
    class S10_6 item;
    class S10_7 item;
    class S10_8 item;
    class S10_9 item;
    class S11N section;
    class S11_1 item;
    class S11_2 item;
    class S11_3 item;
    class S11_4 item;
    class S11_5 item;
    class S11_6 item;
    class S11_7 item;
    class S11_8 item;
    class S11_9 item;
    class S11_10 item;
    class S12N section;
    class S12_1 item;
    class S12_2 item;
    class S12_3 item;
    class S12_4 item;
    class S12_5 item;
    class S12_6 item;
    class S12_7 item;
    class S12_8 item;
    class S12_9 item;
    class S13N section;
    class S13_1 item;
    class S13_2 item;
    class S13_3 item;
    class S13_4 item;
    class S13_5 item;
    class S13_6 item;
    class S13_7 item;
    class S13_8 item;
    class S13_9 item;
    class S14N section;
    class S14_1 item;
    class S14_2 item;
    class S14_3 item;
    class S14_4 item;
    class S14_5 item;
    class S14_6 item;
    class S14_7 item;
    class S14_8 item;
    class S14_9 item;
    class S14_10 item;
    class S14_11 item;
    class S14_12 item;
    class S14_13 item;
    class S14_14 item;
    class S14_15 item;
    class S15N section;
    class S15_1 item;
    class S15_2 item;
    class S15_3 item;
    class S15_4 item;
    class S15_5 item;
    class S15_6 item;
    class S15_7 item;
    class S15_8 item;
    class S15_9 item;
    class S16N section;
    class S16_1 item;
    class S16_2 item;
    class S16_3 item;
    class S16_4 item;
    class S16_5 item;
    class S17N section;
    class S17_1 item;
    class S17_2 item;
    class S17_3 item;
    class S17_4 item;
    class S17_5 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click S1N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-linux-terminal-y-shell" "Ir a 1. Linux, terminal y shell"
    click S1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-1-linux-distribucion-terminal-y-shell" "Ir a 1.1. Linux, distribución, terminal y shell"
    click S1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-2-abrir-una-terminal-y-leer-el-prompt" "Ir a 1.2. Abrir una terminal y leer el prompt"
    click S1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-3-anatomia-de-un-comando-orden-opciones-y-argumentos" "Ir a 1.3. Anatomía de un comando: orden, opciones y argumentos"
    click S1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-4-ayuda-integrada-man-help-info-apropos-y-whatis" "Ir a 1.4. Ayuda integrada: man, --help, info, apropos y whatis"
    click S1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-5-historial-autocompletado-y-atajos-de-terminal" "Ir a 1.5. Historial, autocompletado y atajos de terminal"
    click S2N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-sistema-de-archivos-y-navegacion" "Ir a 2. Sistema de archivos y navegación"
    click S2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-1-el-arbol-de-directorios-de-linux" "Ir a 2.1. El árbol de directorios de Linux"
    click S2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-2-pwd-ls-cd-y-tree" "Ir a 2.2. pwd, ls, cd y tree"
    click S2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-3-rutas-absolutas-relativas-y" "Ir a 2.3. Rutas absolutas, relativas, ., .. y ~"
    click S2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-4-archivos-ocultos-y-nombres-en-linux" "Ir a 2.4. Archivos ocultos y nombres en Linux"
    click S2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-5-montajes-y-la-idea-de-todo-bajo" "Ir a 2.5. Montajes y la idea de “todo bajo /”"
    click S3N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-archivos-directorios-y-contenido-de-texto" "Ir a 3. Archivos, directorios y contenido de texto"
    click S3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-1-crear-copiar-mover-y-eliminar" "Ir a 3.1. Crear, copiar, mover y eliminar"
    click S3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-2-leer-archivos-cat-less-head-tail-nl-y-wc" "Ir a 3.2. Leer archivos: cat, less, head, tail, nl y wc"
    click S3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-3-editar-desde-terminal-nano-y-nociones-de-vim" "Ir a 3.3. Editar desde terminal: nano y nociones de Vim"
    click S3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-4-enlaces-simbolicos-y-enlaces-duros" "Ir a 3.4. Enlaces simbólicos y enlaces duros"
    click S3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-5-identificar-archivos-con-file-y-stat" "Ir a 3.5. Identificar archivos con file y stat"
    click S3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-6-comodines-y-expansiones-de-nombres" "Ir a 3.6. Comodines y expansiones de nombres"
    click S4N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-entrada-salida-redirecciones-busqueda-y-procesamiento-de-texto" "Ir a 4. Entrada/salida, redirecciones, búsqueda y procesamiento de texto"
    click S4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-1-stdin-stdout-y-stderr" "Ir a 4.1. stdin, stdout y stderr"
    click S4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-2-redirecciones-2-y-y" "Ir a 4.2. Redirecciones: >, >>, <, 2> y &>"
    click S4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-3-pipelines-con-y-tee" "Ir a 4.3. Pipelines con | y tee"
    click S4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-4-buscar-dentro-de-texto-con-grep-y-expresiones-regulares" "Ir a 4.4. Buscar dentro de texto con grep y expresiones regulares"
    click S4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-5-buscar-archivos-find-locate-which-type-y-whereis" "Ir a 4.5. Buscar archivos: find, locate, which, type y whereis"
    click S4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-6-ordenar-y-transformar-sort-uniq-cut-tr-paste-y-column" "Ir a 4.6. Ordenar y transformar: sort, uniq, cut, tr, paste y column"
    click S4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-7-xargs-y-nombres-de-archivo-seguros" "Ir a 4.7. xargs y nombres de archivo seguros"
    click S5N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-usuarios-grupos-permisos-y-sudo" "Ir a 5. Usuarios, grupos, permisos y sudo"
    click S5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-1-usuarios-grupos-e-identidad" "Ir a 5.1. Usuarios, grupos e identidad"
    click S5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-2-modelo-rwx-para-usuario-grupo-y-otros" "Ir a 5.2. Modelo rwx para usuario, grupo y otros"
    click S5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-3-chmod-forma-simbolica-y-octal" "Ir a 5.3. chmod: forma simbólica y octal"
    click S5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-4-chown-y-chgrp" "Ir a 5.4. chown y chgrp"
    click S5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-5-sudo-y-el-usuario-root" "Ir a 5.5. sudo y el usuario root"
    click S5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-6-umask-y-permisos-por-defecto" "Ir a 5.6. umask y permisos por defecto"
    click S5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-7-permisos-en-directorios" "Ir a 5.7. Permisos en directorios"
    click S5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-8-acls-permisos-adicionales-cuando-rwx-no-basta" "Ir a 5.8. ACLs: permisos adicionales cuando rwx no basta"
    click S6N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-procesos-trabajos-y-senales" "Ir a 6. Procesos, trabajos y señales"
    click S6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-1-proceso-pid-ppid-y-arbol-de-procesos" "Ir a 6.1. Proceso, PID, PPID y árbol de procesos"
    click S6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-2-inspeccionar-procesos-con-ps-top-y-htop" "Ir a 6.2. Inspeccionar procesos con ps, top y htop"
    click S6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-3-foreground-background-jobs-fg-y-bg" "Ir a 6.3. Foreground, background, jobs, fg y bg"
    click S6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-4-senales-kill-pkill-y-ctrlc" "Ir a 6.4. Señales: kill, pkill y Ctrl+C"
    click S6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-5-nohup-disown-y-sesiones-persistentes" "Ir a 6.5. nohup, disown y sesiones persistentes"
    click S6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-6-prioridad-nice-y-renice" "Ir a 6.6. Prioridad: nice y renice"
    click S7N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-informacion-del-sistema-almacenamiento-paquetes-y-compresion" "Ir a 7. Información del sistema, almacenamiento, paquetes y compresión"
    click S7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-1-identificar-sistema-y-recursos" "Ir a 7.1. Identificar sistema y recursos"
    click S7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-2-espacio-discos-y-montajes-df-du-lsblk-y-findmnt" "Ir a 7.2. Espacio, discos y montajes: df, du, lsblk y findmnt"
    click S7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-3-tar-gzip-xz-y-zip" "Ir a 7.3. tar, gzip, xz y zip"
    click S7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-4-apt-update-install-remove-search-y-upgrade" "Ir a 7.4. APT: update, install, remove, search y upgrade"
    click S7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-5-dpkg-y-paquetes-deb" "Ir a 7.5. dpkg y paquetes .deb"
    click S7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#7-6-snap-y-otros-formatos-de-distribucion" "Ir a 7.6. Snap y otros formatos de distribución"
    click S8N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-red-diagnostico-y-acceso-remoto" "Ir a 8. Red, diagnóstico y acceso remoto"
    click S8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-1-direcciones-rutas-dns-y-conectividad-basica" "Ir a 8.1. Direcciones, rutas, DNS y conectividad básica"
    click S8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-2-puertos-y-sockets-con-ss" "Ir a 8.2. Puertos y sockets con ss"
    click S8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-3-ssh-iniciar-una-sesion-remota" "Ir a 8.3. SSH: iniciar una sesión remota"
    click S8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-4-claves-ssh-y-ssh-agent" "Ir a 8.4. Claves SSH y ssh-agent"
    click S8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-5-copiar-y-sincronizar-scp-sftp-y-rsync" "Ir a 8.5. Copiar y sincronizar: scp, sftp y rsync"
    click S8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-6-ejecutar-ordenes-remotas-y-tuneles-ssh" "Ir a 8.6. Ejecutar órdenes remotas y túneles SSH"
    click S8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#8-7-firewall-basico-con-ufw" "Ir a 8.7. Firewall básico con UFW"
    click S9N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-servicios-systemd-y-logs" "Ir a 9. Servicios, systemd y logs"
    click S9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-1-que-es-systemd-y-que-es-una-unidad" "Ir a 9.1. Qué es systemd y qué es una unidad"
    click S9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-2-start-stop-restart-reload-enable-y-disable" "Ir a 9.2. start, stop, restart, reload, enable y disable"
    click S9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-3-leer-el-estado-de-un-servicio" "Ir a 9.3. Leer el estado de un servicio"
    click S9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-4-journalctl-filtrar-logs-de-systemd" "Ir a 9.4. journalctl: filtrar logs de systemd"
    click S9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-5-var-log-dmesg-y-estrategia-de-diagnostico" "Ir a 9.5. /var/log, dmesg y estrategia de diagnóstico"
    click S9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#9-6-crear-un-servicio-propio-vision-general" "Ir a 9.6. Crear un servicio propio: visión general"
    click S10N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-variables-de-entorno-path-bashrc-y-archivos-de-inicio" "Ir a 10. Variables de entorno, PATH, .bashrc y archivos de inicio"
    click S10_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-1-variables-de-shell-y-variables-de-entorno" "Ir a 10.1. Variables de shell y variables de entorno"
    click S10_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-2-path-y-resolucion-de-comandos" "Ir a 10.2. PATH y resolución de comandos"
    click S10_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-3-shell-interactiva-login-shell-y-archivos-de-inicio" "Ir a 10.3. Shell interactiva, login shell y archivos de inicio"
    click S10_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-4-que-poner-en-bashrc" "Ir a 10.4. Qué poner en ~/.bashrc"
    click S10_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-5-aliases-y-funciones" "Ir a 10.5. Aliases y funciones"
    click S10_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-6-personalizar-el-prompt-ps1" "Ir a 10.6. Personalizar el prompt PS1"
    click S10_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-7-source-y-recargar-configuracion" "Ir a 10.7. source y recargar configuración"
    click S10_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-8-scripts-personales-en-local-bin" "Ir a 10.8. Scripts personales en ~/.local/bin"
    click S10_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4)#10-9-buenas-practicas-de-configuracion" "Ir a 10.9. Buenas prácticas de configuración"
    click S11N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-bash-scripting-fundamentos" "Ir a 11. Bash scripting: fundamentos"
    click S11_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-1-shebang-permisos-y-formas-de-ejecutar-un-script" "Ir a 11.1. Shebang, permisos y formas de ejecutar un script"
    click S11_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-2-variables-comillas-y-expansiones" "Ir a 11.2. Variables, comillas y expansiones"
    click S11_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-3-parametros-posicionales-0-1-y" "Ir a 11.3. Parámetros posicionales: $0, $1, $#, $@ y $?"
    click S11_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-4-leer-entrada-con-read" "Ir a 11.4. Leer entrada con read"
    click S11_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-5-tests-comparaciones-y-aritmetica" "Ir a 11.5. Tests, [[ ]], comparaciones y aritmética"
    click S11_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-6-if-elif-else-y-case" "Ir a 11.6. if, elif, else y case"
    click S11_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-7-bucles-for-while-y-lectura-linea-a-linea" "Ir a 11.7. Bucles for, while y lectura línea a línea"
    click S11_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-8-funciones-local-y-valores-de-retorno" "Ir a 11.8. Funciones, local y valores de retorno"
    click S11_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-9-arrays-indexados-y-asociativos" "Ir a 11.9. Arrays indexados y asociativos"
    click S11_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-10-sustitucion-de-comandos-y-sustitucion-de-procesos" "Ir a 11.10. Sustitución de comandos y sustitución de procesos"
    click S12N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-bash-robusto-y-automatizacion" "Ir a 12. Bash robusto y automatización"
    click S12_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-1-estados-de-salida-yy-y-agrupacion" "Ir a 12.1. Estados de salida, &&, ||, ; y agrupación"
    click S12_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-2-set-euo-pipefail-utilidad-y-limites" "Ir a 12.2. set -euo pipefail: utilidad y límites"
    click S12_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-3-trap-y-limpieza-al-salir" "Ir a 12.3. trap y limpieza al salir"
    click S12_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-4-archivos-temporales-con-mktemp" "Ir a 12.4. Archivos temporales con mktemp"
    click S12_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-5-opciones-de-linea-de-comandos-con-getopts" "Ir a 12.5. Opciones de línea de comandos con getopts"
    click S12_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-6-logs-depuracion-y-shellcheck" "Ir a 12.6. Logs, depuración y ShellCheck"
    click S12_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-7-automatizacion-con-cron" "Ir a 12.7. Automatización con cron"
    click S12_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-8-timers-de-systemd" "Ir a 12.8. Timers de systemd"
    click S12_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-9-patron-de-un-script-mantenible" "Ir a 12.9. Patrón de un script mantenible"
    click S13N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-herramientas-de-desarrollo-en-linux" "Ir a 13. Herramientas de desarrollo en Linux"
    click S13_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-1-paquetes-de-desarrollo-y-build-essential" "Ir a 13.1. Paquetes de desarrollo y build-essential"
    click S13_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-2-compilar-desde-terminal-con-gcc-y-g" "Ir a 13.2. Compilar desde terminal con gcc y g++"
    click S13_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-3-gnu-make" "Ir a 13.3. GNU Make"
    click S13_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-4-cmake-desde-la-terminal" "Ir a 13.4. CMake desde la terminal"
    click S13_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-5-ejecutar-python-desde-linux" "Ir a 13.5. Ejecutar Python desde Linux"
    click S13_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-6-depuracion-con-gdb" "Ir a 13.6. Depuración con GDB"
    click S13_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-7-memoria-y-rendimiento-con-valgrind" "Ir a 13.7. Memoria y rendimiento con Valgrind"
    click S13_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-8-strace-ltrace-y-lsof" "Ir a 13.8. strace, ltrace y lsof"
    click S13_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-9-tmux-y-sesiones-de-trabajo-persistentes" "Ir a 13.9. tmux y sesiones de trabajo persistentes"
    click S14N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-git-control-de-versiones-desde-la-terminal" "Ir a 14. Git: control de versiones desde la terminal"
    click S14_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-1-que-problema-resuelve-git-y-modelo-de-estados" "Ir a 14.1. Qué problema resuelve Git y modelo de estados"
    click S14_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-2-instalacion-y-configuracion-inicial" "Ir a 14.2. Instalación y configuración inicial"
    click S14_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-3-crear-o-clonar-repositorios-init-y-clone" "Ir a 14.3. Crear o clonar repositorios: init y clone"
    click S14_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-4-status-add-y-commit" "Ir a 14.4. status, add y commit"
    click S14_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-5-diff-log-y-show" "Ir a 14.5. diff, log y show"
    click S14_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-6-gitignore-y-archivos-que-no-deben-versionarse" "Ir a 14.6. .gitignore y archivos que no deben versionarse"
    click S14_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-7-ramas-branch-switch-y-merge" "Ir a 14.7. Ramas: branch, switch y merge"
    click S14_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-8-conflictos-de-merge" "Ir a 14.8. Conflictos de merge"
    click S14_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-9-remotos-remote-fetch-pull-y-push" "Ir a 14.9. Remotos: remote, fetch, pull y push"
    click S14_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-10-tags" "Ir a 14.10. Tags"
    click S14_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-11-stash" "Ir a 14.11. stash"
    click S14_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-12-restore-reset-y-revert" "Ir a 14.12. restore, reset y revert"
    click S14_13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-13-rebase-y-cherry-pick" "Ir a 14.13. rebase y cherry-pick"
    click S14_14 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-14-reflog-y-recuperacion-de-errores" "Ir a 14.14. reflog y recuperación de errores"
    click S14_15 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-15-buenas-practicas-de-historial-y-flujo-de-trabajo" "Ir a 14.15. Buenas prácticas de historial y flujo de trabajo"
    click S15N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-github-colaboracion-autenticacion-y-automatizacion" "Ir a 15. GitHub: colaboración, autenticación y automatización"
    click S15_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-1-git-frente-a-github" "Ir a 15.1. Git frente a GitHub"
    click S15_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-2-autenticacion-ssh-y-tokens" "Ir a 15.2. Autenticación: SSH y tokens"
    click S15_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-3-crear-un-remoto-y-publicar-una-rama" "Ir a 15.3. Crear un remoto y publicar una rama"
    click S15_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-4-forks-y-pull-requests" "Ir a 15.4. Forks y pull requests"
    click S15_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-5-issues-revisiones-y-organizacion-del-trabajo" "Ir a 15.5. Issues, revisiones y organización del trabajo"
    click S15_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-6-tags-y-releases" "Ir a 15.6. Tags y Releases"
    click S15_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-7-que-es-github-actions" "Ir a 15.7. Qué es GitHub Actions"
    click S15_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-8-workflow-yaml-minimo" "Ir a 15.8. Workflow YAML mínimo"
    click S15_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-9-secrets-permisos-y-seguridad-de-actions" "Ir a 15.9. Secrets, permisos y seguridad de Actions"
    click S16N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-ejercicios-y-proyecto-final-de-linux" "Ir a 16. Ejercicios y proyecto final de Linux"
    click S16_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-1-ejercicios-de-terminal-y-archivos" "Ir a 16.1. Ejercicios de terminal y archivos"
    click S16_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-2-ejercicios-de-bash" "Ir a 16.2. Ejercicios de Bash"
    click S16_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-3-ejercicios-de-sistema-y-diagnostico" "Ir a 16.3. Ejercicios de sistema y diagnóstico"
    click S16_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-4-ejercicios-de-git-y-github" "Ir a 16.4. Ejercicios de Git y GitHub"
    click S16_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-5-proyecto-final-preparar-y-mantener-un-entorno-reproducible" "Ir a 16.5. Proyecto final: preparar y mantener un entorno reproducible"
    click S17N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-resumen-recursos-previstos-y-conexiones" "Ir a 17. Resumen, recursos previstos y conexiones"
    click S17_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-1-modelo-mental-de-trabajo-en-linux" "Ir a 17.1. Modelo mental de trabajo en Linux"
    click S17_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-2-referencia-rapida-de-comandos-por-objetivo" "Ir a 17.2. Referencia rápida de comandos por objetivo"
    click S17_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-3-inventario-de-codigos-imagenes-y-videos-pendientes" "Ir a 17.3. Inventario de códigos, imágenes y vídeos pendientes"
    click S17_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-4-conexiones-con-c-y-python" "Ir a 17.4. Conexiones con C++ y Python"
    click S17_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-5-siguientes-pasos-recomendados" "Ir a 17.5. Siguientes pasos recomendados"
```

---

## Convención de la hoja

- La numeración representa conceptos reales del temario.
- Los apartados principales del índice no son enlaces; sus subapartados sí.
- Cada apartado principal comienza con contexto, bibliografía comentada y un mapa Mermaid de sus subapartados.
- Los ejemplos pequeños se incluyen dentro de la explicación.
- Los códigos grandes, imágenes y vídeos quedan como `TODO` hasta que existan realmente en el repositorio.
- Las referencias a C++ y Python son conexiones internas, **no bibliografía**.
- Los comandos con privilegios o capacidad destructiva se acompañan de contexto y precauciones.

---

<a id="1-linux-terminal-y-shell"></a>

# 1. Linux, terminal y shell

Linux es el entorno sobre el que se apoyan muchas herramientas de desarrollo, servidores y sistemas embebidos. En esta hoja se usará **Ubuntu/Linux** como entorno principal y **Bash** como shell de referencia. El objetivo no es estudiar el kernel ni programación POSIX en C/C++, sino aprender a trabajar con soltura desde la terminal, comprender qué hace cada comando y construir automatizaciones mantenibles.

Antes de memorizar órdenes conviene separar cuatro ideas: **Linux** es el núcleo del sistema, **Ubuntu** es una distribución que integra ese núcleo con paquetes y herramientas, una **terminal** es la interfaz donde escribimos texto y una **shell** como Bash interpreta lo que escribimos. Esta distinción evita muchos errores conceptuales posteriores.

## Bibliografía y enlaces de interés

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Referencia oficial de Bash: sintaxis, expansión, variables, redirecciones, control de trabajos y scripts.
- [Ubuntu — The Linux command line for beginners](https://ubuntu.com/tutorials/command-line-for-beginners) — Introducción práctica a la terminal en Ubuntu y a los comandos más comunes.
- [Linux man-pages](https://www.kernel.org/doc/man-pages/) — Colección de páginas de manual del proyecto Linux man-pages, útil para consultar llamadas, formatos y utilidades.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC1["1. Linux, terminal y shell"]
    L --> SEC1
    SEC1 --> A1_1["1.1. Linux, distribución, terminal y shell"]
    SEC1 --> A1_2["1.2. Abrir una terminal y leer el prompt"]
    SEC1 --> A1_3["1.3. Anatomía de un<br/>comando: orden, opciones y argumentos"]
    SEC1 --> A1_4["1.4. Ayuda integrada: man,<br/>--help, info, apropos y whatis"]
    SEC1 --> A1_5["1.5. Historial, autocompletado<br/>y atajos de terminal"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC1 section;
    class A1_1 item;
    class A1_2 item;
    class A1_3 item;
    class A1_4 item;
    class A1_5 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-linux-terminal-y-shell" "Ir al apartado 1"
    click A1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-1-linux-distribucion-terminal-y-shell" "Ir a 1.1"
    click A1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-2-abrir-una-terminal-y-leer-el-prompt" "Ir a 1.2"
    click A1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-3-anatomia-de-un-comando-orden-opciones-y-argumentos" "Ir a 1.3"
    click A1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-4-ayuda-integrada-man-help-info-apropos-y-whatis" "Ir a 1.4"
    click A1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#1-5-historial-autocompletado-y-atajos-de-terminal" "Ir a 1.5"
```

<a id="1-1-linux-distribucion-terminal-y-shell"></a>

## 1.1. Linux, distribución, terminal y shell

Una forma útil de visualizar el entorno es:

```text
Usuario
  ↓ escribe órdenes
Terminal
  ↓ entrega texto
Shell (Bash)
  ↓ ejecuta programas y builtins
Sistema Ubuntu/Linux
  ↓
Kernel + hardware
```

La terminal no “entiende” `cd`, `grep` o `git`: presenta entrada y salida. Quien interpreta la línea es la shell. Algunos nombres, como `cd`, son **builtins** de Bash; otros, como `/usr/bin/grep`, son ejecutables externos. Puedes comprobarlo con `type`:

```bash
type cd
type grep
```

Esta diferencia será importante al estudiar variables, procesos y scripts. También explica por qué cambiar de shell puede modificar detalles de sintaxis o comportamiento aunque sigas usando el mismo Linux.

---

<a id="1-2-abrir-una-terminal-y-leer-el-prompt"></a>

## 1.2. Abrir una terminal y leer el prompt

En Ubuntu, una terminal suele mostrar un prompt parecido a:

```text
ivan@equipo:~/proyecto$
```

Normalmente aparecen el usuario, el nombre de la máquina y el directorio actual. El símbolo `$` suele representar una shell de usuario normal; `#` se asocia habitualmente a una shell con privilegios de `root`. **No debe interpretarse como una invitación a trabajar siempre como root.**

Los comandos se ejecutan pulsando `Enter`. La salida normal aparece en la misma terminal y el prompt vuelve cuando el proceso termina o queda en segundo plano.

Comandos iniciales útiles:

```bash
whoami
hostname
pwd
echo "$SHELL"
```

El objetivo es que el lector pueda identificar quién está ejecutando la orden, en qué máquina, desde qué ruta y con qué shell.

---

<a id="1-3-anatomia-de-un-comando-orden-opciones-y-argumentos"></a>

## 1.3. Anatomía de un comando: orden, opciones y argumentos

La forma habitual de una orden es:

```text
comando [opciones] [argumentos]
```

Por ejemplo:

```bash
ls -lah /etc
```

- `ls` es el comando.
- `-l`, `-a` y `-h` son opciones agrupadas.
- `/etc` es el argumento sobre el que trabaja.

No todos los programas usan exactamente la misma convención. Muchas herramientas GNU admiten formas cortas (`-a`) y largas (`--all`). Por eso conviene consultar la ayuda en lugar de asumir que una opción significa lo mismo en programas distintos.

Los espacios separan palabras para la shell. Si un argumento contiene espacios debe protegerse, normalmente con comillas:

```bash
mkdir "Proyecto de prueba"
```

Las reglas de comillas se desarrollan con detalle en Bash scripting porque determinan cuándo se expanden variables, comodines y sustituciones.

---

<a id="1-4-ayuda-integrada-man-help-info-apropos-y-whatis"></a>

## 1.4. Ayuda integrada: man, --help, info, apropos y whatis

Linux está diseñado para poder consultarse desde la propia terminal. Las herramientas básicas son:

```bash
man ls
ls --help
info coreutils
apropos "copy files"
whatis chmod
```

`man` abre la página de manual; `--help` suele dar una referencia compacta; `info` puede ofrecer documentación GNU más extensa; `apropos` busca por descripción; `whatis` muestra una explicación breve.

Dentro de `man`, normalmente se navega con las teclas de `less`: `/texto` busca, `n` avanza al siguiente resultado y `q` sale.

Una buena costumbre es aprender **cómo descubrir una opción** en vez de memorizar cientos. Cuando una orden puede borrar datos o modificar permisos, consultar primero su manual reduce el riesgo de ejecutar algo distinto a lo esperado.

---

<a id="1-5-historial-autocompletado-y-atajos-de-terminal"></a>

## 1.5. Historial, autocompletado y atajos de terminal

Bash mantiene un historial de comandos que permite recuperar trabajo anterior:

```bash
history
```

Con las flechas `↑` y `↓` se recorren órdenes previas. `Ctrl+R` inicia una búsqueda inversa. `Tab` completa comandos, rutas y, dependiendo de la configuración, opciones.

Atajos especialmente útiles:

| Atajo | Efecto habitual |
|---|---|
| `Ctrl+C` | envía una interrupción al proceso en primer plano |
| `Ctrl+L` | limpia visualmente la terminal |
| `Ctrl+A` / `Ctrl+E` | inicio / final de la línea |
| `Ctrl+U` / `Ctrl+K` | borra hacia el inicio / final |
| `Ctrl+W` | borra la palabra anterior |
| `Ctrl+R` | busca en el historial |

Más adelante se verá que `Ctrl+C` no “cierra la terminal”: normalmente provoca que el terminal envíe la señal `SIGINT` al proceso foreground.

---

## Recursos previstos del apartado

- **Imagen/GIF:** `TODO` — Comparación visual terminal → shell → comandos → sistema.
- **Vídeo:** `TODO` — Sesión corta abriendo terminal, usando ayuda, historial, autocompletado y atajos.

---


<a id="2-sistema-de-archivos-y-navegacion"></a>

# 2. Sistema de archivos y navegación

En Linux casi todo se organiza a partir de un único árbol cuya raíz es `/`. No existen letras de unidad como `C:` o `D:`; distintos discos y sistemas de archivos se integran mediante puntos de montaje. Entender esta jerarquía y dominar rutas absolutas/relativas es requisito para trabajar con compiladores, scripts, Git, servicios y configuración del sistema.

## Bibliografía y enlaces de interés

- [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html) — Especificación de referencia sobre el propósito de los directorios principales de sistemas tipo Unix.
- [hier(7) — Linux manual page](https://man7.org/linux/man-pages/man7/hier.7.html) — Resumen práctico de la jerarquía tradicional de directorios Linux.
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/) — Documentación oficial para `pwd`, `ls`, `mkdir`, `cp`, `mv` y muchas utilidades de archivos.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC2["2. Sistema de archivos y navegación"]
    L --> SEC2
    SEC2 --> A2_1["2.1. El árbol de directorios de Linux"]
    SEC2 --> A2_2["2.2. pwd, ls, cd y tree"]
    SEC2 --> A2_3["2.3. Rutas absolutas, relativas, ., .. y ~"]
    SEC2 --> A2_4["2.4. Archivos ocultos y nombres en Linux"]
    SEC2 --> A2_5["2.5. Montajes y la idea de “todo bajo /”"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC2 section;
    class A2_1 item;
    class A2_2 item;
    class A2_3 item;
    class A2_4 item;
    class A2_5 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-sistema-de-archivos-y-navegacion" "Ir al apartado 2"
    click A2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-1-el-arbol-de-directorios-de-linux" "Ir a 2.1"
    click A2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-2-pwd-ls-cd-y-tree" "Ir a 2.2"
    click A2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-3-rutas-absolutas-relativas-y" "Ir a 2.3"
    click A2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-4-archivos-ocultos-y-nombres-en-linux" "Ir a 2.4"
    click A2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#2-5-montajes-y-la-idea-de-todo-bajo" "Ir a 2.5"
```

<a id="2-1-el-arbol-de-directorios-de-linux"></a>

## 2.1. El árbol de directorios de Linux

Los directorios más importantes no se memorizan como una lista aislada; conviene asociarlos con su función:

| Ruta | Idea principal |
|---|---|
| `/` | raíz de todo el árbol |
| `/home` | directorios personales de usuarios |
| `/root` | home del usuario `root` |
| `/etc` | configuración del sistema y servicios |
| `/var` | datos variables: logs, colas, cachés, etc. |
| `/tmp` | temporales, con políticas de limpieza propias |
| `/usr` | programas, librerías y datos compartidos del sistema |
| `/opt` | software adicional/autocontenido |
| `/dev` | dispositivos representados como archivos especiales |
| `/proc` | vista virtual de procesos y estado del kernel |
| `/sys` | información e interfaces del kernel/dispositivos |
| `/mnt`, `/media` | puntos de montaje habituales |

No conviene editar o borrar contenido de directorios de sistema “porque parece que sobra”. Muchos archivos son gestionados por paquetes, servicios o el propio sistema.

---

<a id="2-2-pwd-ls-cd-y-tree"></a>

## 2.2. pwd, ls, cd y tree

Las tres órdenes básicas de navegación son:

```bash
pwd
ls
cd /ruta/destino
```

`pwd` indica el directorio actual. `ls` lista contenido y admite opciones muy útiles:

```bash
ls -l
ls -la
ls -lh
```

`cd` cambia de directorio. Algunos destinos frecuentes:

```bash
cd ~      # home
cd ..     # padre
cd -      # directorio anterior
cd /      # raíz
```

`tree`, si está instalado, muestra una estructura jerárquica y resulta excelente para explicar proyectos:

```bash
tree -L 2
```

Antes de ejecutar órdenes destructivas, `pwd` y `ls` sirven como verificación rápida de contexto.

---

<a id="2-3-rutas-absolutas-relativas-y"></a>

## 2.3. Rutas absolutas, relativas, ., .. y ~

Una **ruta absoluta** comienza en `/` y no depende del directorio actual:

```text
/home/ivan/proyectos/demo/main.cpp
```

Una **ruta relativa** se interpreta desde el directorio actual:

```text
./demo/main.cpp
../config.yaml
```

Símbolos clave:

- `.`: directorio actual.
- `..`: directorio padre.
- `~`: home del usuario, expandido por la shell.
- `~/scripts`: ruta cómoda a una carpeta dentro del home.

Esta diferencia es crucial en scripts. Un script puede ejecutarse desde un directorio distinto al lugar donde está guardado, así que asumir que `./archivo` siempre se refiere a un archivo junto al script produce errores frecuentes.

---

<a id="2-4-archivos-ocultos-y-nombres-en-linux"></a>

## 2.4. Archivos ocultos y nombres en Linux

En Linux, un nombre que empieza por `.` se considera oculto para listados normales:

```text
.bashrc
.gitconfig
.config/
```

No existe un atributo mágico separado: el punto forma parte del nombre. Para verlos:

```bash
ls -a
```

Las extensiones (`.txt`, `.sh`, `.cpp`) son una convención útil, pero el kernel no decide cómo ejecutar un archivo únicamente por su extensión. Un script puede llamarse `backup` sin `.sh` si tiene permisos adecuados y un shebang válido.

Los nombres distinguen mayúsculas y minúsculas: `Datos.txt` y `datos.txt` son nombres distintos en sistemas de archivos Linux habituales.

---

<a id="2-5-montajes-y-la-idea-de-todo-bajo"></a>

## 2.5. Montajes y la idea de “todo bajo /”

Un disco, partición, memoria USB o recurso remoto se integra en el árbol asociándolo a un directorio denominado **punto de montaje**. Por ejemplo, una partición puede aparecer bajo `/mnt/datos` y una memoria extraíble bajo `/media/usuario/...`.

Esto permite que las aplicaciones trabajen con rutas normales sin tener que usar una sintaxis distinta para cada dispositivo.

Comandos que se estudiarán después:

```bash
lsblk
findmnt
df -h
```

Para principiantes, montar y desmontar manualmente requiere cuidado: no se debe desconectar un sistema de archivos con escrituras pendientes. La explicación práctica completa se incluye en el apartado de almacenamiento.

---

## Recursos previstos del apartado

- **Imagen:** `TODO` — Árbol visual desde `/` destacando `/home`, `/etc`, `/var`, `/usr`, `/proc` y `/dev`.
- **Vídeo:** `TODO` — Navegación por rutas absolutas/relativas y lectura de un árbol de proyecto.

---


<a id="3-archivos-directorios-y-contenido-de-texto"></a>

# 3. Archivos, directorios y contenido de texto

Una vez entendido dónde estamos dentro del árbol, el siguiente paso es manipular archivos con seguridad. Aquí se estudian creación, copia, movimiento, borrado, inspección de contenido, enlaces y expansiones de nombres. Los comandos son sencillos, pero sus combinaciones pueden afectar muchos archivos a la vez, por lo que se insiste en comprobar rutas y comodines antes de borrar o sobrescribir.

## Bibliografía y enlaces de interés

- [GNU Coreutils — File utilities](https://www.gnu.org/software/coreutils/manual/html_node/Basic-operations.html) — Documentación oficial de operaciones básicas sobre archivos y directorios.
- [GNU Coreutils — Output of entire files](https://www.gnu.org/software/coreutils/manual/html_node/Output-of-entire-files.html) — Referencia para utilidades de lectura de archivos como `cat` y relacionadas.
- [GNU Bash — Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html) — Explica globbing y cómo Bash expande patrones como `*` y `?` antes de ejecutar un programa.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC3["3. Archivos, directorios y contenido de texto"]
    L --> SEC3
    SEC3 --> A3_1["3.1. Crear, copiar, mover y eliminar"]
    SEC3 --> A3_2["3.2. Leer archivos: cat, less, head, tail, nl y wc"]
    SEC3 --> A3_3["3.3. Editar desde terminal: nano y nociones de Vim"]
    SEC3 --> A3_4["3.4. Enlaces simbólicos y enlaces duros"]
    SEC3 --> A3_5["3.5. Identificar archivos con file y stat"]
    SEC3 --> A3_6["3.6. Comodines y expansiones de nombres"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC3 section;
    class A3_1 item;
    class A3_2 item;
    class A3_3 item;
    class A3_4 item;
    class A3_5 item;
    class A3_6 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-archivos-directorios-y-contenido-de-texto" "Ir al apartado 3"
    click A3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-1-crear-copiar-mover-y-eliminar" "Ir a 3.1"
    click A3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-2-leer-archivos-cat-less-head-tail-nl-y-wc" "Ir a 3.2"
    click A3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-3-editar-desde-terminal-nano-y-nociones-de-vim" "Ir a 3.3"
    click A3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-4-enlaces-simbolicos-y-enlaces-duros" "Ir a 3.4"
    click A3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-5-identificar-archivos-con-file-y-stat" "Ir a 3.5"
    click A3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-6-comodines-y-expansiones-de-nombres" "Ir a 3.6"
```

<a id="3-1-crear-copiar-mover-y-eliminar"></a>

## 3.1. Crear, copiar, mover y eliminar

Comandos fundamentales:

```bash
mkdir proyecto
touch proyecto/notas.txt
cp proyecto/notas.txt copia.txt
mv copia.txt proyecto/copia.txt
rm proyecto/copia.txt
```

Para directorios completos se usa normalmente `cp -r`. `rm -r` borra recursivamente y merece especial precaución porque **no existe una papelera universal en la línea de comandos**.

Antes de ejecutar un borrado amplio, es recomendable sustituir temporalmente `rm` por `printf '%s\n'` o `ls` para ver qué rutas está expandiendo la shell.

Ejemplo seguro de comprobación:

```bash
printf '%s\n' *.log
```

Solo después de verificar el conjunto tendría sentido decidir si se elimina.

---

<a id="3-2-leer-archivos-cat-less-head-tail-nl-y-wc"></a>

## 3.2. Leer archivos: cat, less, head, tail, nl y wc

No todos los archivos deben abrirse en un editor. Para inspección rápida:

```bash
cat README.md
less archivo.log
head -n 20 archivo.log
tail -n 20 archivo.log
wc -l archivo.log
nl -ba archivo.txt
```

`less` es preferible para archivos largos porque permite navegar sin cargar una interfaz de edición. `tail -f` resulta útil para seguir un archivo que crece mientras un programa está ejecutándose:

```bash
tail -f aplicacion.log
```

`wc` cuenta líneas, palabras o bytes y puede formar parte de pipelines. Estas utilidades serán especialmente útiles al estudiar logs y depuración.

---

<a id="3-3-editar-desde-terminal-nano-y-nociones-de-vim"></a>

## 3.3. Editar desde terminal: nano y nociones de Vim

La wiki no pretende convertir este apartado en un curso completo de editores, pero es importante poder modificar un archivo de configuración desde una terminal remota.

`nano` ofrece una entrada sencilla:

```bash
nano ~/.bashrc
```

Los atajos aparecen en la parte inferior; `^` representa `Ctrl`.

`vim`/`vi` está disponible en muchos entornos y usa modos. Para una intervención mínima conviene saber que `i` entra en inserción, `Esc` vuelve a modo normal, `:wq` guarda y sale y `:q!` sale descartando cambios.

Antes de editar archivos críticos de `/etc`, conviene entender quién los gestiona y hacer una copia o usar herramientas específicas cuando existan.

---

<a id="3-4-enlaces-simbolicos-y-enlaces-duros"></a>

## 3.4. Enlaces simbólicos y enlaces duros

`ln` permite crear referencias entre nombres. Un enlace simbólico guarda una ruta hacia otro archivo:

```bash
ln -s /ruta/real/config.yaml config_actual.yaml
```

Es flexible y puede apuntar a directorios o atravesar sistemas de archivos, pero queda “roto” si su destino desaparece o cambia de ubicación.

Un enlace duro crea otro nombre para el mismo inode:

```bash
ln original.txt alias.txt
```

Tiene restricciones: normalmente no se usa para directorios y no cruza sistemas de archivos. Para el trabajo cotidiano, los enlaces simbólicos son los más visibles y resultan frecuentes al seleccionar versiones, compartir configuraciones o exponer herramientas en un directorio incluido en `$PATH`.

---

<a id="3-5-identificar-archivos-con-file-y-stat"></a>

## 3.5. Identificar archivos con file y stat

El nombre no siempre revela qué contiene un archivo. `file` inspecciona su tipo probable:

```bash
file programa
file imagen.png
```

`stat` muestra metadatos como tamaño, permisos, timestamps e inode:

```bash
stat archivo.txt
```

Esto ayuda a diagnosticar situaciones en las que un archivo “parece correcto” por su nombre pero en realidad es otro formato, un enlace o un ejecutable diferente.

---

<a id="3-6-comodines-y-expansiones-de-nombres"></a>

## 3.6. Comodines y expansiones de nombres

Bash puede transformar patrones antes de lanzar el comando:

```bash
*.txt
foto?.png
archivo[0-9].log
```

Ejemplo:

```bash
ls *.md
```

`ls` no recibe literalmente `*.md` si hay coincidencias; Bash lo expande a una lista de nombres. Esto explica por qué un patrón puede convertirse en decenas de argumentos para `cp`, `mv` o `rm`.

También existe expansión de llaves:

```bash
mkdir -p proyecto/{src,include,tests,docs}
```

Las comillas cambian el comportamiento: `"*.txt"` impide el globbing y entrega el asterisco literalmente al programa.

---

## Recursos previstos del apartado

- **Código breve:** `Incluido` — Ejemplos de creación, lectura, enlaces y globbing.
- **Imagen/GIF:** `TODO` — Demostración de enlace simbólico válido y roto.
- **Vídeo:** `TODO` — Manipulación segura de archivos mostrando primero la expansión de comodines.

---


---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Linux (2) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2))

La siguiente página comienza con:

- **4. Entrada/salida, redirecciones, búsqueda y procesamiento de texto**
- [4.1. stdin, stdout y stderr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-1-stdin-stdout-y-stderr)

[⬆️ Volver al índice de esta página](#indice-linux-1)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
