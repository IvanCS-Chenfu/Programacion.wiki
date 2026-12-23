# 🌍 Programación

Rutas desde el uso y administración de Linux hasta la programación en C++ y Python. Linux parte de cero en terminal; C++ y Python parten de cero en programación. C++ usa Linux como prerrequisito de entorno. Python puede seguirse por separado y enlaza con Linux cuando necesita explicar terminal, archivos o procesos.

Esta primera versión cubre la teoría completa prevista para los tres temas. Los códigos prácticos completos, ejercicios, figuras finales y vídeos que falten se describen con TODOs concretos; esos recursos se desarrollarán después, subapartado por subapartado.

## 🎯 Temas del repositorio

| Tema | Hoja principal | Alcance |
|---|---|---|
| 🐧 Linux | [Linux](Linux) | Terminal, administración, diagnóstico, seguridad y automatización en Ubuntu 24.04 |
| 💻 C++ | [C++](Cpp) | Fundamentos, clases, proyectos, concurrencia, paralelismo y GPU condicionada |
| 🐍 Python | [Python](Python) | Desde sintaxis básica hasta objetos, tipado, metaprogramación, concurrencia y herramientas propias de Python |

## 📚 Hojas disponibles

| Tema y hoja | Qué aprenderás | Nivel |
|---|---|---|
| [Linux: terminal, archivos y datos](Linux) | Shell, comandos, rutas, redirecciones y texto | Inicial |
| [Linux: sistema y procesos](Linux-Sistema) | Usuarios, permisos, paquetes, procesos y diagnóstico | Inicial → intermedio |
| [Linux: red, servicios y entorno](Linux-Red-y-Servicios) | Conectividad, SSH, systemd y variables de shell | Intermedio |
| [Linux: Bash y automatización](Linux-Bash) | Scripts, argumentos, errores y ejecución programada | Intermedio |
| [Linux: administración y seguridad](Linux-Administracion) | Arranque, almacenamiento, copias, firewall y recuperación | Intermedio |
| [Linux: Trabajo Final](Linux-Trabajo-Final) | Integrar configuración, observación, automatización y diagnóstico | Integrador; recursos prácticos pendientes |
| [C++: fundamentos, tipos y funciones](Cpp) | Fuente y ejecutable, tipos, control de flujo y funciones | Inicial |
| [C++: objetos y biblioteca estándar](Cpp-Objetos) | Referencias, clases, `public`/`private`, gestión de recursos y genéricos | Inicial → intermedio |
| [C++: organización, herramientas y aplicaciones](Cpp-Proyectos) | Organización, CMake, depuración, pruebas y rendimiento | Intermedio |
| [C++: concurrencia, OpenMP y GPU](Cpp-Paralelismo) | Threads, barreras, sincronización, SIMD y offloading | Intermedio → avanzado |
| [C++: Trabajo Final](Cpp-Trabajo-Final) | Diseñar una aplicación con pruebas y rutas de ejecución comparables | Integrador; código práctico pendiente |
| [Python: fundamentos, valores y control](Python) | Intérprete, tipos, colecciones y flujo de control | Inicial |
| [Python: funciones, módulos y entorno](Python-Funciones) | Funciones, paquetes, intérpretes, entornos y dependencias | Inicial → intermedio |
| [Python: objetos, clases e iteración](Python-Objetos) | Modelo de datos, clases, protocolos e iteradores | Intermedio |
| [Python: tipos y metaprogramación](Python-Avanzado) | Decoradores, anotaciones, genéricos, descriptores y metaclases | Avanzado |
| [Python: concurrencia, intérprete y Trabajo Final](Python-Ejecucion) | Async, threads, procesos, implementación y entrega integradora | Avanzado |

## 🧠 Mapa global de conocimiento

```mermaid
flowchart LR
    L["Linux: sistema y entorno"] --> C["C++: fundamentos y diseño"]
    C --> CP["C++: herramientas"] --> CX["C++: concurrencia y paralelismo"] --> CF["C++: Trabajo Final"]
    L --> LF["Linux: Trabajo Final"]
    L -. "apoyo con terminal y procesos" .-> PY["Python: fundamentos y lenguaje"]
    PY --> PA["Python: abstracciones y ejecución"] --> PF["Python: Trabajo Final"]
    click L "Linux" "Abrir Linux"
    click C "Cpp" "Abrir C++"
    click CP "Cpp-Proyectos" "Abrir herramientas C++"
    click CX "Cpp-Paralelismo" "Abrir paralelismo C++"
    click CF "Cpp-Trabajo-Final" "Abrir Trabajo Final de C++"
    click LF "Linux-Trabajo-Final" "Abrir Trabajo Final de Linux"
    click PY "Python" "Abrir Python"
    click PA "Python-Avanzado" "Abrir Python avanzado"
    click PF "Python-Ejecucion#py-16" "Abrir Trabajo Final de Python"
```

Linux es prerrequisito del recorrido de C++ y apoyo contextual para ejecutar y diagnosticar programas. Python puede estudiarse independientemente de Linux. Los índices maestros de [Linux](Linux#indice-maestro), [C++](Cpp#indice-maestro-del-tema) y [Python](Python#indice-maestro-del-tema) desglosan todos sus apartados y subapartados.

## 🧭 Ruta de lectura

1. Recorre [Linux](Linux) en orden para aprender terminal, archivos, administración y diagnóstico.
2. Continúa por [C++](Cpp) si quieres aprender ese lenguaje; aprovecha las bases de Linux para construir y depurar.
3. Recorre [Python](Python) desde cero; sus hojas avanzan desde el primer programa hasta mecanismos avanzados y herramientas del lenguaje.
4. Completa el Trabajo Final del tema elegido para integrar su recorrido.

## 🧪 Prácticas y recursos pendientes

Cada apartado y subapartado especifica sus recursos pendientes y el propósito pedagógico. Los TODOs no representan materiales ya disponibles. La grabación de los vídeos corresponde al usuario; Codex puede preparar guiones y escenarios. En C++, el offloading a GPU requiere hardware y toolchain compatibles y comprobar la ejecución real en el dispositivo.

## 🌐 Accesos

- 💻 [Repositorio Programacion](https://github.com/IvanCS-Chenfu/Programacion)
- 🏠 [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
