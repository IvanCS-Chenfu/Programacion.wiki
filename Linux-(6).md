<a id="inicio-linux-6"></a>

# Linux (6)

> Continuación de la hoja **Linux**. Esta página desarrolla los apartados **13 a 14**.

## ⬅️ Páginas anteriores

- [Volver a Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
- [Volver a Linux (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2))
- [Volver a Linux (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3))
- [Volver a Linux (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4))
- [Volver a Linux (5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5))

## ➡️ Página siguiente

- [Ir a Linux (7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7))

---

<a id="indice-linux-6"></a>

## 📑 Índice de esta página

13. **Herramientas de desarrollo en Linux**
   - [13.1. Paquetes de desarrollo y build-essential](#13-1-paquetes-de-desarrollo-y-build-essential)
   - [13.2. Compilar desde terminal con gcc y g++](#13-2-compilar-desde-terminal-con-gcc-y-g)
   - [13.3. GNU Make](#13-3-gnu-make)
   - [13.4. CMake desde la terminal](#13-4-cmake-desde-la-terminal)
   - [13.5. Ejecutar Python desde Linux](#13-5-ejecutar-python-desde-linux)
   - [13.6. Depuración con GDB](#13-6-depuracion-con-gdb)
   - [13.7. Memoria y rendimiento con Valgrind](#13-7-memoria-y-rendimiento-con-valgrind)
   - [13.8. strace, ltrace y lsof](#13-8-strace-ltrace-y-lsof)
   - [13.9. tmux y sesiones de trabajo persistentes](#13-9-tmux-y-sesiones-de-trabajo-persistentes)
14. **Git: control de versiones desde la terminal**
   - [14.1. Qué problema resuelve Git y modelo de estados](#14-1-que-problema-resuelve-git-y-modelo-de-estados)
   - [14.2. Instalación y configuración inicial](#14-2-instalacion-y-configuracion-inicial)
   - [14.3. Crear o clonar repositorios: init y clone](#14-3-crear-o-clonar-repositorios-init-y-clone)
   - [14.4. status, add y commit](#14-4-status-add-y-commit)
   - [14.5. diff, log y show](#14-5-diff-log-y-show)
   - [14.6. .gitignore y archivos que no deben versionarse](#14-6-gitignore-y-archivos-que-no-deben-versionarse)
   - [14.7. Ramas: branch, switch y merge](#14-7-ramas-branch-switch-y-merge)
   - [14.8. Conflictos de merge](#14-8-conflictos-de-merge)
   - [14.9. Remotos: remote, fetch, pull y push](#14-9-remotos-remote-fetch-pull-y-push)
   - [14.10. Tags](#14-10-tags)
   - [14.11. stash](#14-11-stash)
   - [14.12. restore, reset y revert](#14-12-restore-reset-y-revert)
   - [14.13. rebase y cherry-pick](#14-13-rebase-y-cherry-pick)
   - [14.14. reflog y recuperación de errores](#14-14-reflog-y-recuperacion-de-errores)
   - [14.15. Buenas prácticas de historial y flujo de trabajo](#14-15-buenas-practicas-de-historial-y-flujo-de-trabajo)

---


<a id="13-herramientas-de-desarrollo-en-linux"></a>

# 13. Herramientas de desarrollo en Linux

Linux ofrece un ecosistema muy amplio de compiladores, build systems y herramientas de diagnóstico. Esta sección explica **cómo utilizarlas desde terminal** y cómo encajan en el flujo Linux; no vuelve a enseñar C++ o Python. Cuando un concepto pertenezca al lenguaje, se enlaza a sus hojas correspondientes.

## Bibliografía y enlaces de interés

- [GCC online documentation](https://gcc.gnu.org/onlinedocs/) — Documentación oficial de GCC y sus opciones.
- [GNU Make Manual](https://www.gnu.org/software/make/manual/) — Referencia oficial de GNU Make.
- [CMake Documentation](https://cmake.org/cmake/help/latest/) — Documentación oficial de CMake.
- [GDB Documentation](https://sourceware.org/gdb/documentation/) — Manual y documentación del depurador GNU GDB.
- [Valgrind Documentation](https://valgrind.org/docs/manual/manual.html) — Manual oficial de Valgrind.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC13["13. Herramientas de desarrollo en Linux"]
    L --> SEC13
    SEC13 --> A13_1["13.1. Paquetes de desarrollo y build-essential"]
    SEC13 --> A13_2["13.2. Compilar desde terminal con gcc y g++"]
    SEC13 --> A13_3["13.3. GNU Make"]
    SEC13 --> A13_4["13.4. CMake desde la terminal"]
    SEC13 --> A13_5["13.5. Ejecutar Python desde Linux"]
    SEC13 --> A13_6["13.6. Depuración con GDB"]
    SEC13 --> A13_7["13.7. Memoria y rendimiento con Valgrind"]
    SEC13 --> A13_8["13.8. strace, ltrace y lsof"]
    SEC13 --> A13_9["13.9. tmux y sesiones de trabajo persistentes"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC13 section;
    class A13_1 item;
    class A13_2 item;
    class A13_3 item;
    class A13_4 item;
    class A13_5 item;
    class A13_6 item;
    class A13_7 item;
    class A13_8 item;
    class A13_9 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-herramientas-de-desarrollo-en-linux" "Ir al apartado 13"
    click A13_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-1-paquetes-de-desarrollo-y-build-essential" "Ir a 13.1"
    click A13_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-2-compilar-desde-terminal-con-gcc-y-g" "Ir a 13.2"
    click A13_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-3-gnu-make" "Ir a 13.3"
    click A13_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-4-cmake-desde-la-terminal" "Ir a 13.4"
    click A13_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-5-ejecutar-python-desde-linux" "Ir a 13.5"
    click A13_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-6-depuracion-con-gdb" "Ir a 13.6"
    click A13_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-7-memoria-y-rendimiento-con-valgrind" "Ir a 13.7"
    click A13_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-8-strace-ltrace-y-lsof" "Ir a 13.8"
    click A13_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-9-tmux-y-sesiones-de-trabajo-persistentes" "Ir a 13.9"
```

<a id="13-1-paquetes-de-desarrollo-y-build-essential"></a>

## 13.1. Paquetes de desarrollo y build-essential

En Ubuntu, un entorno C/C++ básico suele comenzar con:

```bash
sudo apt update
sudo apt install build-essential
```

`build-essential` instala un conjunto de herramientas comunes de compilación. Antes de instalar paquetes debe comprobarse qué necesita realmente el proyecto y su documentación.

Las versiones importan. Para verificar:

```bash
gcc --version
g++ --version
make --version
```

---

<a id="13-2-compilar-desde-terminal-con-gcc-y-g"></a>

## 13.2. Compilar desde terminal con gcc y g++

Ejemplo mínimo de uso del compilador:

```bash
g++ -std=c++20 -Wall -Wextra main.cpp -o programa
./programa
```

Aquí interesa el **flujo Linux**: archivo fuente → compilador → ejecutable → ejecución. La sintaxis y conceptos del lenguaje C++ pertenecen a la hoja [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp) y no se repiten aquí.

Las opciones de advertencia ayudan a detectar problemas; no deben desactivarse únicamente para “conseguir que compile”.

---

<a id="13-3-gnu-make"></a>

## 13.3. GNU Make

`make` automatiza reglas de construcción descritas normalmente en un `Makefile`:

```bash
make
make clean
make -j"$(nproc)"
```

No todo proyecto usa Make directamente. CMake, Meson u otros sistemas pueden generar archivos para un backend de construcción.

El objetivo aquí es saber reconocer `make`, ejecutar targets y leer un error de build; diseñar Makefiles complejos puede tratarse aparte si el proyecto lo necesita.

---

<a id="13-4-cmake-desde-la-terminal"></a>

## 13.4. CMake desde la terminal

Desde Linux, el patrón moderno recomendado separa fuente y build:

```bash
cmake -S . -B build
cmake --build build
```

Después se ejecutan artefactos desde el directorio correspondiente. Esta hoja **no desarrolla CMake en profundidad** para evitar duplicar contenido que corresponde a la parte de C++/construcción. Consulta la hoja [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp) para el contexto del lenguaje y los apartados de construcción disponibles allí.

Si en C++ se amplía o concreta un apartado exclusivo de CMake, este enlace deberá actualizarse al ancla exacta.

---

<a id="13-5-ejecutar-python-desde-linux"></a>

## 13.5. Ejecutar Python desde Linux

Comandos habituales:

```bash
python3 --version
python3 script.py
command -v python3
```

La gestión de paquetes, sintaxis, módulos, entornos y programación Python se desarrolla en la hoja [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python). Aquí interesa distinguir el intérprete que se está ejecutando y desde qué `$PATH` se resuelve.

Cuando un proyecto usa un entorno virtual, el prompt y `command -v python` ayudan a comprobar que se está utilizando el intérprete previsto.

---

<a id="13-6-depuracion-con-gdb"></a>

## 13.6. Depuración con GDB

Para depurar C/C++ es habitual compilar con símbolos y abrir GDB:

```bash
g++ -g main.cpp -o programa
gdb ./programa
```

Dentro de GDB, comandos como `break`, `run`, `next`, `step`, `print` y `backtrace` permiten inspeccionar ejecución.

El concepto de variables, funciones, memoria o punteros pertenece a [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp); aquí se muestra la herramienta Linux que permite observarlos durante ejecución.

---

<a id="13-7-memoria-y-rendimiento-con-valgrind"></a>

## 13.7. Memoria y rendimiento con Valgrind

Una ejecución típica de Memcheck:

```bash
valgrind --leak-check=full ./programa
```

Valgrind puede detectar accesos inválidos y fugas en programas compatibles, aunque introduce una sobrecarga considerable. Debe compilarse con símbolos de depuración para obtener trazas más útiles.

No todos los errores de memoria se explican solo con Valgrind; sanitizers del compilador son otra herramienta complementaria.

---

<a id="13-8-strace-ltrace-y-lsof"></a>

## 13.8. strace, ltrace y lsof

`strace` observa llamadas al sistema de un proceso:

```bash
strace -f -o traza.txt ./programa
```

`lsof` ayuda a ver archivos y sockets abiertos:

```bash
lsof -p PID
lsof -i :8080
```

`ltrace`, cuando está disponible, puede observar llamadas a bibliotecas dinámicas. Estas herramientas son especialmente útiles cuando un programa falla por archivos inexistentes, permisos, librerías, red o recursos externos.

---

<a id="13-9-tmux-y-sesiones-de-trabajo-persistentes"></a>

## 13.9. tmux y sesiones de trabajo persistentes

`tmux` crea sesiones de terminal persistentes. Flujo básico:

```bash
tmux new -s trabajo
# desconectar: Ctrl+b, d
tmux attach -t trabajo
```

Es útil en conexiones SSH, compilaciones largas y sesiones con varias ventanas. No debe usarse para sustituir servicios cuando un proceso realmente necesita ejecutarse de forma gestionada y automática; para eso systemd es una herramienta más adecuada.

---

## Recursos previstos del apartado

- **Código grande:** `TODO` — Proyecto pequeño compilado/depurado desde terminal, con build y diagnóstico de un fallo reproducible.
- **Imagen:** `TODO` — Flujo fuente → CMake/Make → compilador → binario → GDB/Valgrind/strace.
- **Vídeo:** `TODO` — Sesión real de diagnóstico usando GDB y strace sobre un ejemplo pequeño.

---


<a id="14-git-control-de-versiones-desde-la-terminal"></a>

# 14. Git: control de versiones desde la terminal

Git es una herramienta multiplataforma, no una característica exclusiva de Linux, pero encaja naturalmente en esta hoja porque gran parte del trabajo diario se realiza desde la terminal. El objetivo es comprender el **modelo de estados e historial**, no memorizar una secuencia de `add`/`commit`/`push`. Se estudian repositorios locales, ramas, remotos, recuperación y operaciones avanzadas antes de pasar a GitHub.

## Bibliografía y enlaces de interés

- [Git Reference](https://git-scm.com/docs) — Documentación oficial de todos los comandos Git.
- [Pro Git Book](https://git-scm.com/book/en/v2) — Libro oficial/gratuito con fundamentos, ramas, remotos, flujos y herramientas avanzadas.
- [git — reset, restore and revert](https://git-scm.com/docs/git) — La documentación general de Git diferencia explícitamente `reset`, `restore` y `revert`.
- [git-rebase Documentation](https://git-scm.com/docs/git-rebase) — Referencia oficial de rebase y resolución/continuación/abortado.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC14["14. Git: control de versiones desde la terminal"]
    L --> SEC14
    SEC14 --> A14_1["14.1. Qué problema resuelve<br/>Git y modelo de estados"]
    SEC14 --> A14_2["14.2. Instalación y configuración inicial"]
    SEC14 --> A14_3["14.3. Crear o clonar repositorios: init y clone"]
    SEC14 --> A14_4["14.4. status, add y commit"]
    SEC14 --> A14_5["14.5. diff, log y show"]
    SEC14 --> A14_6["14.6. .gitignore y archivos<br/>que no deben versionarse"]
    SEC14 --> A14_7["14.7. Ramas: branch, switch y merge"]
    SEC14 --> A14_8["14.8. Conflictos de merge"]
    SEC14 --> A14_9["14.9. Remotos: remote, fetch, pull y push"]
    SEC14 --> A14_10["14.10. Tags"]
    SEC14 --> A14_11["14.11. stash"]
    SEC14 --> A14_12["14.12. restore, reset y revert"]
    SEC14 --> A14_13["14.13. rebase y cherry-pick"]
    SEC14 --> A14_14["14.14. reflog y recuperación de errores"]
    SEC14 --> A14_15["14.15. Buenas prácticas de<br/>historial y flujo de trabajo"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC14 section;
    class A14_1 item;
    class A14_2 item;
    class A14_3 item;
    class A14_4 item;
    class A14_5 item;
    class A14_6 item;
    class A14_7 item;
    class A14_8 item;
    class A14_9 item;
    class A14_10 item;
    class A14_11 item;
    class A14_12 item;
    class A14_13 item;
    class A14_14 item;
    class A14_15 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC14 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-git-control-de-versiones-desde-la-terminal" "Ir al apartado 14"
    click A14_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-1-que-problema-resuelve-git-y-modelo-de-estados" "Ir a 14.1"
    click A14_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-2-instalacion-y-configuracion-inicial" "Ir a 14.2"
    click A14_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-3-crear-o-clonar-repositorios-init-y-clone" "Ir a 14.3"
    click A14_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-4-status-add-y-commit" "Ir a 14.4"
    click A14_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-5-diff-log-y-show" "Ir a 14.5"
    click A14_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-6-gitignore-y-archivos-que-no-deben-versionarse" "Ir a 14.6"
    click A14_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-7-ramas-branch-switch-y-merge" "Ir a 14.7"
    click A14_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-8-conflictos-de-merge" "Ir a 14.8"
    click A14_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-9-remotos-remote-fetch-pull-y-push" "Ir a 14.9"
    click A14_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-10-tags" "Ir a 14.10"
    click A14_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-11-stash" "Ir a 14.11"
    click A14_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-12-restore-reset-y-revert" "Ir a 14.12"
    click A14_13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-13-rebase-y-cherry-pick" "Ir a 14.13"
    click A14_14 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-14-reflog-y-recuperacion-de-errores" "Ir a 14.14"
    click A14_15 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#14-15-buenas-practicas-de-historial-y-flujo-de-trabajo" "Ir a 14.15"
```

<a id="14-1-que-problema-resuelve-git-y-modelo-de-estados"></a>

## 14.1. Qué problema resuelve Git y modelo de estados

Git registra **snapshots** del proyecto y permite crear historias de cambios, comparar versiones y trabajar en ramas.

Modelo mental inicial:

```text
Working tree
    ↓ git add
Index / staging area
    ↓ git commit
Repositorio local
    ↕ fetch / push
Repositorio remoto
```

`git status` es el comando de orientación principal: indica rama, cambios preparados, no preparados y archivos no seguidos.

---

<a id="14-2-instalacion-y-configuracion-inicial"></a>

## 14.2. Instalación y configuración inicial

En Ubuntu:

```bash
sudo apt install git
git --version
```

Identidad para commits:

```bash
git config --global user.name "Nombre"
git config --global user.email "correo@example.com"
```

Consultar configuración efectiva:

```bash
git config --list --show-origin
```

No conviene copiar configuraciones globales sin entenderlas, especialmente opciones de firma, credenciales, proxies o aliases destructivos.

---

<a id="14-3-crear-o-clonar-repositorios-init-y-clone"></a>

## 14.3. Crear o clonar repositorios: init y clone

Crear un repositorio en una carpeta existente:

```bash
git init
```

Clonar uno remoto:

```bash
git clone URL
```

Clonar descarga historial y configura normalmente un remoto llamado `origin`. `git init` no publica nada por sí solo y no crea automáticamente un repositorio en GitHub.

---

<a id="14-4-status-add-y-commit"></a>

## 14.4. status, add y commit

Flujo básico consciente:

```bash
git status
git add archivo.cpp
git diff --staged
git commit -m "Añade validación de entrada"
```

`git add` prepara **contenido** para el siguiente commit. Si modificas el archivo después de añadirlo, puede haber una versión staged y otra distinta en working tree.

Los commits deben representar cambios coherentes y mensajes que expliquen la intención, no solo “cambios” o “update”.

---

<a id="14-5-diff-log-y-show"></a>

## 14.5. diff, log y show

Inspección antes y después de commits:

```bash
git diff
git diff --staged
git log --oneline --graph --decorate --all
git show HEAD
```

`diff` sin opciones compara normalmente working tree con index; `--staged` compara index con el commit actual. Comprender esta diferencia hace visible el modelo de tres zonas.

---

<a id="14-6-gitignore-y-archivos-que-no-deben-versionarse"></a>

## 14.6. .gitignore y archivos que no deben versionarse

`.gitignore` describe patrones de archivos no seguidos que Git debe ignorar, por ejemplo builds, cachés o archivos generados:

```gitignore
build/
*.log
__pycache__/
```

No sirve para “desversionar mágicamente” un archivo ya trackeado. Tampoco es un sistema de seguridad: un secreto que ya fue committeado puede seguir existiendo en el historial.

---

<a id="14-7-ramas-branch-switch-y-merge"></a>

## 14.7. Ramas: branch, switch y merge

Crear y cambiar a una rama:

```bash
git switch -c feature/nueva-opcion
```

Listar:

```bash
git branch
```

Integrar en otra rama:

```bash
git switch main
git merge feature/nueva-opcion
```

Una rama es esencialmente un nombre móvil que apunta a un commit. Esta idea es más útil que imaginar que Git “copia toda la carpeta” cada vez que creas una rama.

---

<a id="14-8-conflictos-de-merge"></a>

## 14.8. Conflictos de merge

Un conflicto aparece cuando Git no puede decidir automáticamente cómo combinar cambios. El archivo puede contener marcadores:

```text
<<<<<<< HEAD
...
=======
...
>>>>>>> otra-rama
```

El usuario debe editar el contenido final correcto, marcarlo como resuelto con `git add` y completar la operación. No se resuelve un conflicto borrando marcadores al azar: hay que comprender qué intención tenía cada lado.

Si el merge no debe continuar:

```bash
git merge --abort
```

---

<a id="14-9-remotos-remote-fetch-pull-y-push"></a>

## 14.9. Remotos: remote, fetch, pull y push

Consultar remotos:

```bash
git remote -v
```

`fetch` descarga referencias y objetos sin integrar automáticamente en tu rama actual:

```bash
git fetch origin
```

`pull` combina descarga e integración según configuración; `push` publica commits/referencias:

```bash
git push -u origin mi-rama
```

Separar mentalmente `fetch` de la integración ayuda a entender qué cambios vienen del servidor y cuándo afectan a tu rama.

---

<a id="14-10-tags"></a>

## 14.10. Tags

Los tags nombran puntos concretos del historial, normalmente versiones:

```bash
git tag -a v1.0.0 -m "Versión 1.0.0"
git push origin v1.0.0
```

Una rama suele avanzar; un tag de release debería permanecer estable. GitHub puede usar tags como base para Releases, que se estudian en el siguiente apartado principal.

---

<a id="14-11-stash"></a>

## 14.11. stash

`git stash` guarda temporalmente cambios del working tree/index para poder cambiar de contexto:

```bash
git stash push -m "WIP: parser"
git stash list
git stash pop
```

No debe convertirse en un almacén permanente de trabajo olvidado. Para trabajo significativo, una rama y commits claros suelen ser más fáciles de recuperar y compartir.

---

<a id="14-12-restore-reset-y-revert"></a>

## 14.12. restore, reset y revert

Son comandos relacionados con “deshacer”, pero no equivalentes:

- `git restore`: restaura contenido de archivos/index.
- `git reset`: puede mover `HEAD` y modificar index/working tree según el modo.
- `git revert`: crea un nuevo commit que invierte otro commit.

Ejemplos prudentes:

```bash
git restore archivo.txt
git restore --staged archivo.txt
git revert COMMIT
```

`git reset --hard` puede descartar cambios no guardados y debe usarse solo cuando se entiende exactamente qué se perderá.

---

<a id="14-13-rebase-y-cherry-pick"></a>

## 14.13. rebase y cherry-pick

`rebase` reaplica commits sobre una nueva base y puede producir un historial lineal:

```bash
git rebase main
```

Si hay conflicto:

```bash
git rebase --continue
git rebase --abort
```

`cherry-pick` aplica un commit concreto sobre la rama actual:

```bash
git cherry-pick COMMIT
```

Como rebase reescribe commits, debe coordinarse cuidadosamente cuando la historia ya es compartida.

---

<a id="14-14-reflog-y-recuperacion-de-errores"></a>

## 14.14. reflog y recuperación de errores

`reflog` registra movimientos recientes de referencias locales:

```bash
git reflog
```

Puede ayudar a encontrar un commit que “desapareció” tras un reset o rebase. Después de localizar el hash correcto, se puede crear una rama de rescate antes de seguir manipulando el historial:

```bash
git branch rescate HASH
```

La primera reacción ante un error de Git debería ser **no ejecutar más comandos destructivos** hasta entender el estado actual.

---

<a id="14-15-buenas-practicas-de-historial-y-flujo-de-trabajo"></a>

## 14.15. Buenas prácticas de historial y flujo de trabajo

Principios útiles:

- `git status` antes y después de operaciones importantes;
- commits pequeños pero completos;
- revisar `git diff --staged` antes de commit;
- ramas para cambios independientes;
- no versionar secretos ni artefactos generados innecesarios;
- sincronizar antes de una integración importante;
- preferir `revert` sobre reescritura cuando un commit público debe deshacerse de forma trazable.

No existe un único flujo universal. Equipos distintos pueden usar trunk-based development, ramas de features u otras políticas.

---

## Recursos previstos del apartado

- **Código/repositorio de práctica:** `TODO` — Repositorio didáctico con historial preparado para ramas, merge conflict, rebase y recuperación con reflog.
- **Imagen/GIF:** `TODO` — Working tree → staging → commit → remote y movimiento de ramas.
- **Vídeo:** `TODO` — Historia completa: rama, commits, conflicto, merge, revert y rescate con reflog.

---


---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Linux (7) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7))

La siguiente página comienza con:

- **15. GitHub: colaboración, autenticación y automatización**
- [15.1. Git frente a GitHub](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-1-git-frente-a-github)

[⬆️ Volver al índice de esta página](#indice-linux-6)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
