<a id="inicio-linux-6"></a>

# Linux (6)

> Continuación de la hoja **Linux**. Esta página reúne los apartados **13** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
- [Volver a Linux (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2))
- [Volver a Linux (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3))
- [Volver a Linux (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4))
- [Volver a Linux (5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5))

## ➡️ Páginas siguientes

- [Ir a Linux (7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7))

---

<a id="indice-linux-6"></a>

## 📑 Índice de esta página

13. [Herramientas de desarrollo en Linux](#13-herramientas-de-desarrollo-en-linux)
   - [13.1. Paquetes de desarrollo y build-essential](#13-1-paquetes-de-desarrollo-y-build-essential)
   - [13.2. Compilar desde terminal con gcc y g++](#13-2-compilar-desde-terminal-con-gcc-y-g)
   - [13.3. GNU Make](#13-3-gnu-make)
   - [13.4. CMake desde la terminal](#13-4-cmake-desde-la-terminal)
   - [13.5. Ejecutar Python desde Linux](#13-5-ejecutar-python-desde-linux)
   - [13.6. Depuración con GDB](#13-6-depuracion-con-gdb)
   - [13.7. Memoria y rendimiento con Valgrind](#13-7-memoria-y-rendimiento-con-valgrind)
   - [13.8. strace, ltrace y lsof](#13-8-strace-ltrace-y-lsof)
   - [13.9. tmux y sesiones de trabajo persistentes](#13-9-tmux-y-sesiones-de-trabajo-persistentes)

---

<a id="13-herramientas-de-desarrollo-en-linux"></a>

# 13. Herramientas de desarrollo en Linux

Linux ofrece un ecosistema muy amplio de compiladores, build systems y herramientas de diagnóstico. Esta sección explica **cómo utilizarlas desde terminal** y cómo encajan en el flujo Linux; no vuelve a enseñar C++ o Python. Cuando un concepto pertenezca al lenguaje, se enlaza a sus hojas correspondientes.

## 📚 Bibliografía y enlaces de interés

- [GCC online documentation](https://gcc.gnu.org/onlinedocs/) — Documentación oficial de GCC y sus opciones.
- [GNU Make Manual](https://www.gnu.org/software/make/manual/) — Referencia oficial de GNU Make.
- [CMake Documentation](https://cmake.org/cmake/help/latest/) — Documentación oficial de CMake.
- [GDB Documentation](https://sourceware.org/gdb/documentation/) — Manual y documentación del depurador GNU GDB.
- [Valgrind Documentation](https://valgrind.org/docs/manual/manual.html) — Manual oficial de Valgrind.

## 🧠 Mapa del apartado 13

```mermaid
flowchart LR
    SEC["13. Herramientas de desarrollo en Linux"]
    SEC --> A13_1["13.1. Paquetes de desarrollo y build-essential"]
    click A13_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-1-paquetes-de-desarrollo-y-build-essential" "Ir a 13.1"
    SEC --> A13_2["13.2. Compilar desde terminal con gcc y g++"]
    click A13_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-2-compilar-desde-terminal-con-gcc-y-g" "Ir a 13.2"
    SEC --> A13_3["13.3. GNU Make"]
    click A13_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-3-gnu-make" "Ir a 13.3"
    SEC --> A13_4["13.4. CMake desde la terminal"]
    click A13_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-4-cmake-desde-la-terminal" "Ir a 13.4"
    SEC --> A13_5["13.5. Ejecutar Python desde Linux"]
    click A13_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-5-ejecutar-python-desde-linux" "Ir a 13.5"
    SEC --> A13_6["13.6. Depuración con GDB"]
    click A13_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-6-depuracion-con-gdb" "Ir a 13.6"
    SEC --> A13_7["13.7. Memoria y rendimiento con Valgrind"]
    click A13_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-7-memoria-y-rendimiento-con-valgrind" "Ir a 13.7"
    SEC --> A13_8["13.8. strace, ltrace y lsof"]
    click A13_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-8-strace-ltrace-y-lsof" "Ir a 13.8"
    SEC --> A13_9["13.9. tmux y sesiones de trabajo persistentes"]
    click A13_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-9-tmux-y-sesiones-de-trabajo-persistentes" "Ir a 13.9"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-herramientas-de-desarrollo-en-linux" "Ir al apartado 13"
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

## ➡️ Continuación de la hoja

### [Linux (7) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7))

- **14–15. Ejercicios y práctica integradora de Linux → Resumen, recursos previstos y conexiones**

[⬆️ Volver al índice de esta página](#indice-linux-6)  
[🏠 Volver al índice principal de Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#indice)
