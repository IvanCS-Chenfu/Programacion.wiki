<a id="inicio-pagina-8"></a>

# C++ (8)

> Continuación de la hoja **C++**. Esta página contiene los apartados **14 a 15**.

## ⬅️ Páginas anteriores

- [Volver a la página 1 de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Volver a C++ (7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7))

## ➡️ Página siguiente

- [Ir a C++ (9)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9))

---

<a id="indice-pagina-8"></a>

## 📑 Índice de esta página

14. **[Compiladores, CMake y estructura de proyectos](#14-compiladores-cmake-y-estructura-de-proyectos)**
   - [14.1. Opciones de compilación útiles](#14-1-opciones-de-compilacion-utiles)
   - [14.2. Estructura src/include/tests](#14-2-estructura-src-include-tests)
   - [14.3. CMake mínimo y targets](#14-3-cmake-minimo-y-targets)
   - [14.4. Bibliotecas con add_library](#14-4-bibliotecas-con-add-library)
   - [14.5. PUBLIC, PRIVATE e INTERFACE](#14-5-public-private-e-interface)
   - [14.6. Configure, build y generators](#14-6-configure-build-y-generators)
   - [14.7. Dependencias externas](#14-7-dependencias-externas)
   - [14.8. Instalación, export y paquetes](#14-8-instalacion-export-y-paquetes)
15. **[Debugging, sanitizers, análisis estático y testing](#15-debugging-sanitizers-analisis-estatico-y-testing)**
   - [15.1. Warnings como primera línea de defensa](#15-1-warnings-como-primera-linea-de-defensa)
   - [15.2. GDB: breakpoints, step, backtrace y variables](#15-2-gdb-breakpoints-step-backtrace-y-variables)
   - [15.3. AddressSanitizer y UBSan](#15-3-addresssanitizer-y-ubsan)
   - [15.4. Valgrind como herramienta complementaria](#15-4-valgrind-como-herramienta-complementaria)
   - [15.5. clang-format y clang-tidy](#15-5-clang-format-y-clang-tidy)
   - [15.6. GoogleTest: unidades y fixtures](#15-6-googletest-unidades-y-fixtures)
   - [15.7. CTest e integración con CMake](#15-7-ctest-e-integracion-con-cmake)
   - [15.8. Diseño para testabilidad](#15-8-diseno-para-testabilidad)

---

<a id="14-compiladores-cmake-y-estructura-de-proyectos"></a>

# 14. Compiladores, CMake y estructura de proyectos

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Compiladores, CMake y estructura de proyectos**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [CMake — Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/) — Documentación oficial de CMake para targets, dependencias y construcción reproducible de proyectos C++.
- [CMake — target_link_libraries](https://cmake.org/cmake/help/latest/command/target_link_libraries.html) — Documentación oficial de CMake para targets, dependencias y construcción reproducible de proyectos C++.
- [GCC — C++ dialect options](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html) — Documentación del compilador principal utilizado en esta wiki sobre estándares, opciones, diagnóstico y construcción.

Un proyecto real necesita una construcción reproducible. Aquí se pasa de un único g++ manual a targets de CMake, bibliotecas, opciones por target y configuraciones de build.

Este bloque agrupa los conceptos **14.1–14.8**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["14. Compiladores, CMake y estructura de proyectos"]
    MAIN --> T1["14.1. Opciones de compilación útiles"]
    MAIN --> T2["14.2. Estructura src/include/tests"]
    MAIN --> T3["14.3. CMake mínimo y targets"]
    MAIN --> T4["14.4. Bibliotecas con add_library"]
    MAIN --> T5["14.5. PUBLIC, PRIVATE e INTERFACE"]
    MAIN --> T6["14.6. Configure, build y generators"]
    MAIN --> T7["14.7. Dependencias externas"]
    MAIN --> T8["14.8. Instalación, export y paquetes"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-compiladores-cmake-y-estructura-de-proyectos" "Ir al apartado 14"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles" "Ir a 14.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-estructura-src-include-tests" "Ir a 14.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-cmake-minimo-y-targets" "Ir a 14.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-4-bibliotecas-con-add-library" "Ir a 14.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-public-private-e-interface" "Ir a 14.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-configure-build-y-generators" "Ir a 14.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-7-dependencias-externas" "Ir a 14.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-8-instalacion-export-y-paquetes" "Ir a 14.8"
```

<a id="14-1-opciones-de-compilacion-utiles"></a>

## 14.1. Opciones de compilación útiles

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

El comando de desarrollo debe activar el estándar elegido, warnings y símbolos de depuración. Las opciones exactas pertenecen al compilador y no deben incrustarse indiscriminadamente en código fuente.

<a id="14-1-1-idea-intuitiva-y-objetivo"></a>

### 14.1.1. Idea intuitiva y objetivo

El comando de desarrollo debe activar el estándar elegido, warnings y símbolos de depuración. Las opciones exactas pertenecen al compilador y no deben incrustarse indiscriminadamente en código fuente.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="14-1-2-conceptos-fundamentales"></a>

### 14.1.2. Conceptos fundamentales

- **-std=c++20.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **-Wall -Wextra -Wpedantic.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **-g.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **-O0/-O2 como contextos distintos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="14-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 14.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="14-1-4-ejemplo-minimo"></a>

### 14.1.4. Ejemplo mínimo

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -g main.cpp -o app
```

<a id="14-1-5-codigo-ejemplo-previsto"></a>

### 14.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/14_compiladores_cmake_y_estructura_de_proyectos/01_opciones_de_compilacion_utiles.cpp`

El código completo deberá aislar **Opciones de compilación útiles** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="14-1-6-buenas-practicas"></a>

### 14.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="14-1-7-errores-frecuentes"></a>

### 14.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="14-1-8-mini-resumen"></a>

### 14.1.8. Mini resumen

- **Qué es:** Opciones de compilación útiles.
- **Idea central:** El comando de desarrollo debe activar el estándar elegido, warnings y símbolos de depuración.
- **Recordatorio:** -std=c++20.
- **Recordatorio:** -Wall -Wextra -Wpedantic.
- **Recordatorio:** -g.
- **Recordatorio:** -O0/-O2 como contextos distintos.

<a id="14-1-9-conexiones-con-otros-apartados"></a>

### 14.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [14.2. Estructura src/include/tests](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-estructura-src-include-tests) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="14-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 14.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="14-1-11-siguiente-lectura-recomendada"></a>

### 14.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [14.2. Estructura src/include/tests](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-estructura-src-include-tests)

---

<a id="14-2-estructura-src-include-tests"></a>

## 14.2. Estructura src/include/tests

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Separar headers públicos, fuentes y tests hace visible la arquitectura. No existe una única estructura obligatoria, pero la elegida debe corresponder a targets reales.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N14_2["14.2. Estructura src/include/tests"]
    N14_2 --> N14_2_1["14.2.1. Idea intuitiva y objetivo"]
    N14_2_1 --> N14_2_2["14.2.2. Conceptos fundamentales"]
    N14_2_2 --> N14_2_3["14.2.3. Cómo interpretar este concepto en C++"]
    N14_2_3 --> N14_2_4["14.2.4. Código ejemplo previsto"]
    N14_2_4 --> N14_2_5["14.2.5. Imágenes y resultado visual previstos"]
    N14_2_5 --> N14_2_6["14.2.6. Buenas prácticas"]
    N14_2_6 --> N14_2_7["14.2.7. Errores frecuentes"]
    N14_2_7 --> N14_2_8["14.2.8. Mini resumen"]
    N14_2_8 --> N14_2_9["14.2.9. Conexiones con otros apartados"]
    N14_2_9 --> N14_2_10["14.2.10. Posibles relaciones con otras disciplinas"]
    N14_2_10 --> N14_2_11["14.2.11. Siguiente lectura recomendada"]
    click N14_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-estructura-src-include-tests"
    click N14_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-1-idea-intuitiva-y-objetivo"
    click N14_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-2-conceptos-fundamentales"
    click N14_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-3-como-interpretar-este-concepto-en-cpp"
    click N14_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-4-codigo-ejemplo-previsto"
    click N14_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-5-imagenes-y-resultado-visual-previstos"
    click N14_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-6-buenas-practicas"
    click N14_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-7-errores-frecuentes"
    click N14_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-8-mini-resumen"
    click N14_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-9-conexiones-con-otros-apartados"
    click N14_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-10-posibles-relaciones-con-otras-disciplinas"
    click N14_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-11-siguiente-lectura-recomendada"
```

<a id="14-2-1-idea-intuitiva-y-objetivo"></a>

### 14.2.1. Idea intuitiva y objetivo

Separar headers públicos, fuentes y tests hace visible la arquitectura. No existe una única estructura obligatoria, pero la elegida debe corresponder a targets reales.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="14-2-2-conceptos-fundamentales"></a>

### 14.2.2. Conceptos fundamentales

- **include/<proyecto>.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **src.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tests.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **apps/examples si hacen falta.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="14-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 14.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="14-2-4-codigo-ejemplo-previsto"></a>

### 14.2.4. Código ejemplo previsto

**Ruta prevista:** `C++/14_compiladores_cmake_y_estructura_de_proyectos/02_estructura_src_include_tests.cpp`

El código completo deberá aislar **Estructura src/include/tests** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="14-2-5-imagenes-y-resultado-visual-previstos"></a>

### 14.2.5. Imágenes y resultado visual previstos

Árbol de directorios de un proyecto de biblioteca + ejecutable.

**Ruta prevista:** `C++/assets/14_compiladores_cmake_y_estructura_de_proyectos/02_estructura_src_include_tests.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="14-2-6-buenas-practicas"></a>

### 14.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="14-2-7-errores-frecuentes"></a>

### 14.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="14-2-8-mini-resumen"></a>

### 14.2.8. Mini resumen

- **Qué es:** Estructura src/include/tests.
- **Idea central:** Separar headers públicos, fuentes y tests hace visible la arquitectura.
- **Recordatorio:** include/<proyecto>.
- **Recordatorio:** src.
- **Recordatorio:** tests.
- **Recordatorio:** apps/examples si hacen falta.

<a id="14-2-9-conexiones-con-otros-apartados"></a>

### 14.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Es el concepto anterior y aporta el contexto inmediato para **Estructura src/include/tests**. |
| [14.3. CMake mínimo y targets](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-cmake-minimo-y-targets) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="14-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 14.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="14-2-11-siguiente-lectura-recomendada"></a>

### 14.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [14.3. CMake mínimo y targets](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-cmake-minimo-y-targets)

---

<a id="14-3-cmake-minimo-y-targets"></a>

## 14.3. CMake mínimo y targets

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

CMake describe targets y sus propiedades; no debe tratarse como una lista global de flags. Un ejecutable o biblioteca es la unidad sobre la que se adjuntan fuentes, includes, features y dependencias.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N14_3["14.3. CMake mínimo y targets"]
    N14_3 --> N14_3_1["14.3.1. Idea intuitiva y objetivo"]
    N14_3_1 --> N14_3_2["14.3.2. Conceptos fundamentales"]
    N14_3_2 --> N14_3_3["14.3.3. Cómo interpretar este concepto en C++"]
    N14_3_3 --> N14_3_4["14.3.4. Ejemplo mínimo"]
    N14_3_4 --> N14_3_5["14.3.5. Código ejemplo previsto"]
    N14_3_5 --> N14_3_6["14.3.6. Buenas prácticas"]
    N14_3_6 --> N14_3_7["14.3.7. Errores frecuentes"]
    N14_3_7 --> N14_3_8["14.3.8. Mini resumen"]
    N14_3_8 --> N14_3_9["14.3.9. Conexiones con otros apartados"]
    N14_3_9 --> N14_3_10["14.3.10. Posibles relaciones con otras disciplinas"]
    N14_3_10 --> N14_3_11["14.3.11. Siguiente lectura recomendada"]
    click N14_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-cmake-minimo-y-targets"
    click N14_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-1-idea-intuitiva-y-objetivo"
    click N14_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-2-conceptos-fundamentales"
    click N14_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-3-como-interpretar-este-concepto-en-cpp"
    click N14_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-4-ejemplo-minimo"
    click N14_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-5-codigo-ejemplo-previsto"
    click N14_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-6-buenas-practicas"
    click N14_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-7-errores-frecuentes"
    click N14_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-8-mini-resumen"
    click N14_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-9-conexiones-con-otros-apartados"
    click N14_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-10-posibles-relaciones-con-otras-disciplinas"
    click N14_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-11-siguiente-lectura-recomendada"
```

<a id="14-3-1-idea-intuitiva-y-objetivo"></a>

### 14.3.1. Idea intuitiva y objetivo

CMake describe targets y sus propiedades; no debe tratarse como una lista global de flags. Un ejecutable o biblioteca es la unidad sobre la que se adjuntan fuentes, includes, features y dependencias.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="14-3-2-conceptos-fundamentales"></a>

### 14.3.2. Conceptos fundamentales

- **cmake_minimum_required.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **project.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **add_executable.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **target_compile_features.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="14-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 14.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="14-3-4-ejemplo-minimo"></a>

### 14.3.4. Ejemplo mínimo

```cmake
cmake_minimum_required(VERSION 3.20)
project(demo LANGUAGES CXX)
add_executable(demo src/main.cpp)
target_compile_features(demo PRIVATE cxx_std_20)
```

<a id="14-3-5-codigo-ejemplo-previsto"></a>

### 14.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/14_compiladores_cmake_y_estructura_de_proyectos/03_cmake_minimo_y_targets.cpp`

El código completo deberá aislar **CMake mínimo y targets** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="14-3-6-buenas-practicas"></a>

### 14.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="14-3-7-errores-frecuentes"></a>

### 14.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="14-3-8-mini-resumen"></a>

### 14.3.8. Mini resumen

- **Qué es:** CMake mínimo y targets.
- **Idea central:** CMake describe targets y sus propiedades; no debe tratarse como una lista global de flags.
- **Recordatorio:** cmake_minimum_required.
- **Recordatorio:** project.
- **Recordatorio:** add_executable.
- **Recordatorio:** target_compile_features.

<a id="14-3-9-conexiones-con-otros-apartados"></a>

### 14.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [14.2. Estructura src/include/tests](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-estructura-src-include-tests) | Es el concepto anterior y aporta el contexto inmediato para **CMake mínimo y targets**. |
| [14.4. Bibliotecas con add_library](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-4-bibliotecas-con-add-library) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="14-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 14.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="14-3-11-siguiente-lectura-recomendada"></a>

### 14.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [14.4. Bibliotecas con add_library](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-4-bibliotecas-con-add-library)

---

<a id="14-4-bibliotecas-con-add-library"></a>

## 14.4. Bibliotecas con add_library

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Separar lógica en una biblioteca facilita testearla y reutilizarla. STATIC, SHARED, OBJECT e INTERFACE tienen propósitos distintos.

<a id="14-4-1-idea-intuitiva-y-objetivo"></a>

### 14.4.1. Idea intuitiva y objetivo

Separar lógica en una biblioteca facilita testearla y reutilizarla. STATIC, SHARED, OBJECT e INTERFACE tienen propósitos distintos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="14-4-2-conceptos-fundamentales"></a>

### 14.4.2. Conceptos fundamentales

- **add_library.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **STATIC/SHARED.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **INTERFACE.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **alias targets.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="14-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 14.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="14-4-4-ejemplo-minimo"></a>

### 14.4.4. Ejemplo mínimo

```cpp
add_library(robot_core src/robot.cpp)
add_library(robot::core ALIAS robot_core)
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="14-4-5-codigo-ejemplo-previsto"></a>

### 14.4.5. Código ejemplo previsto

**Ruta prevista:** `C++/14_compiladores_cmake_y_estructura_de_proyectos/04_bibliotecas_con_add_library.cpp`

El código completo deberá aislar **Bibliotecas con add_library** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="14-4-6-buenas-practicas"></a>

### 14.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="14-4-7-errores-frecuentes"></a>

### 14.4.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="14-4-8-mini-resumen"></a>

### 14.4.8. Mini resumen

- **Qué es:** Bibliotecas con add_library.
- **Idea central:** Separar lógica en una biblioteca facilita testearla y reutilizarla.
- **Recordatorio:** add_library.
- **Recordatorio:** STATIC/SHARED.
- **Recordatorio:** INTERFACE.
- **Recordatorio:** alias targets.

<a id="14-4-9-conexiones-con-otros-apartados"></a>

### 14.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [14.3. CMake mínimo y targets](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-cmake-minimo-y-targets) | Es el concepto anterior y aporta el contexto inmediato para **Bibliotecas con add_library**. |
| [14.5. PUBLIC, PRIVATE e INTERFACE](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-public-private-e-interface) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="14-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 14.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="14-4-11-siguiente-lectura-recomendada"></a>

### 14.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [14.5. PUBLIC, PRIVATE e INTERFACE](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-public-private-e-interface)

---

<a id="14-5-public-private-e-interface"></a>

## 14.5. PUBLIC, PRIVATE e INTERFACE

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Estas palabras modelan requirements de uso. Una dependencia PRIVATE afecta al target; PUBLIC también a consumidores; INTERFACE solo a consumidores.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N14_5["14.5. PUBLIC, PRIVATE e INTERFACE"]
    N14_5 --> N14_5_1["14.5.1. Idea intuitiva y objetivo"]
    N14_5_1 --> N14_5_2["14.5.2. Conceptos fundamentales"]
    N14_5_2 --> N14_5_3["14.5.3. Cómo interpretar este concepto en C++"]
    N14_5_3 --> N14_5_4["14.5.4. Ejemplo mínimo"]
    N14_5_4 --> N14_5_5["14.5.5. Código ejemplo previsto"]
    N14_5_5 --> N14_5_6["14.5.6. Imágenes y resultado visual previstos"]
    N14_5_6 --> N14_5_7["14.5.7. Buenas prácticas"]
    N14_5_7 --> N14_5_8["14.5.8. Errores frecuentes"]
    N14_5_8 --> N14_5_9["14.5.9. Mini resumen"]
    N14_5_9 --> N14_5_10["14.5.10. Conexiones con otros apartados"]
    N14_5_10 --> N14_5_11["14.5.11. Posibles relaciones con otras disciplinas"]
    N14_5_11 --> N14_5_12["14.5.12. Siguiente lectura recomendada"]
    click N14_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-public-private-e-interface"
    click N14_5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-1-idea-intuitiva-y-objetivo"
    click N14_5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-2-conceptos-fundamentales"
    click N14_5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-3-como-interpretar-este-concepto-en-cpp"
    click N14_5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-4-ejemplo-minimo"
    click N14_5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-5-codigo-ejemplo-previsto"
    click N14_5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-6-imagenes-y-resultado-visual-previstos"
    click N14_5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-7-buenas-practicas"
    click N14_5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-8-errores-frecuentes"
    click N14_5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-9-mini-resumen"
    click N14_5_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-10-conexiones-con-otros-apartados"
    click N14_5_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-11-posibles-relaciones-con-otras-disciplinas"
    click N14_5_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-12-siguiente-lectura-recomendada"
```

<a id="14-5-1-idea-intuitiva-y-objetivo"></a>

### 14.5.1. Idea intuitiva y objetivo

Estas palabras modelan requirements de uso. Una dependencia PRIVATE afecta al target; PUBLIC también a consumidores; INTERFACE solo a consumidores.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="14-5-2-conceptos-fundamentales"></a>

### 14.5.2. Conceptos fundamentales

- **usage requirements.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **include directories.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **link libraries.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **compile definitions.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="14-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 14.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="14-5-4-ejemplo-minimo"></a>

### 14.5.4. Ejemplo mínimo

```cmake
target_include_directories(robot_core
    PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)

target_link_libraries(app PRIVATE robot::core)
```

<a id="14-5-5-codigo-ejemplo-previsto"></a>

### 14.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/14_compiladores_cmake_y_estructura_de_proyectos/05_public_private_e_interface.cpp`

El código completo deberá aislar **PUBLIC, PRIVATE e INTERFACE** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="14-5-6-imagenes-y-resultado-visual-previstos"></a>

### 14.5.6. Imágenes y resultado visual previstos

Diagrama de propagación de usage requirements.

**Ruta prevista:** `C++/assets/14_compiladores_cmake_y_estructura_de_proyectos/05_public_private_e_interface.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="14-5-7-buenas-practicas"></a>

### 14.5.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="14-5-8-errores-frecuentes"></a>

### 14.5.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="14-5-9-mini-resumen"></a>

### 14.5.9. Mini resumen

- **Qué es:** PUBLIC, PRIVATE e INTERFACE.
- **Idea central:** Estas palabras modelan requirements de uso.
- **Recordatorio:** usage requirements.
- **Recordatorio:** include directories.
- **Recordatorio:** link libraries.
- **Recordatorio:** compile definitions.

<a id="14-5-10-conexiones-con-otros-apartados"></a>

### 14.5.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [14.4. Bibliotecas con add_library](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-4-bibliotecas-con-add-library) | Es el concepto anterior y aporta el contexto inmediato para **PUBLIC, PRIVATE e INTERFACE**. |
| [14.6. Configure, build y generators](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-configure-build-y-generators) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="14-5-11-posibles-relaciones-con-otras-disciplinas"></a>

### 14.5.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="14-5-12-siguiente-lectura-recomendada"></a>

### 14.5.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [14.6. Configure, build y generators](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-configure-build-y-generators)

---

<a id="14-6-configure-build-y-generators"></a>

## 14.6. Configure, build y generators

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

La construcción out-of-source mantiene artefactos fuera del código. -S/-B configura y cmake --build invoca el build tool generado; Ninja es una opción habitual en Linux.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N14_6["14.6. Configure, build y generators"]
    N14_6 --> N14_6_1["14.6.1. Idea intuitiva y objetivo"]
    N14_6_1 --> N14_6_2["14.6.2. Conceptos fundamentales"]
    N14_6_2 --> N14_6_3["14.6.3. Cómo interpretar este concepto en C++"]
    N14_6_3 --> N14_6_4["14.6.4. Ejemplo mínimo"]
    N14_6_4 --> N14_6_5["14.6.5. Código ejemplo previsto"]
    N14_6_5 --> N14_6_6["14.6.6. Vídeo previsto"]
    N14_6_6 --> N14_6_7["14.6.7. Buenas prácticas"]
    N14_6_7 --> N14_6_8["14.6.8. Errores frecuentes"]
    N14_6_8 --> N14_6_9["14.6.9. Mini resumen"]
    N14_6_9 --> N14_6_10["14.6.10. Conexiones con otros apartados"]
    N14_6_10 --> N14_6_11["14.6.11. Posibles relaciones con otras disciplinas"]
    N14_6_11 --> N14_6_12["14.6.12. Siguiente lectura recomendada"]
    click N14_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-configure-build-y-generators"
    click N14_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-1-idea-intuitiva-y-objetivo"
    click N14_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-2-conceptos-fundamentales"
    click N14_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-3-como-interpretar-este-concepto-en-cpp"
    click N14_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-4-ejemplo-minimo"
    click N14_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-5-codigo-ejemplo-previsto"
    click N14_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-6-video-previsto"
    click N14_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-7-buenas-practicas"
    click N14_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-8-errores-frecuentes"
    click N14_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-9-mini-resumen"
    click N14_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-10-conexiones-con-otros-apartados"
    click N14_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-11-posibles-relaciones-con-otras-disciplinas"
    click N14_6_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-12-siguiente-lectura-recomendada"
```

<a id="14-6-1-idea-intuitiva-y-objetivo"></a>

### 14.6.1. Idea intuitiva y objetivo

La construcción out-of-source mantiene artefactos fuera del código. -S/-B configura y cmake --build invoca el build tool generado; Ninja es una opción habitual en Linux.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="14-6-2-conceptos-fundamentales"></a>

### 14.6.2. Conceptos fundamentales

- **cmake -S . -B build.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **cmake --build build.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Ninja/Make.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **CMAKE_BUILD_TYPE en generadores single-config.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="14-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 14.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="14-6-4-ejemplo-minimo"></a>

### 14.6.4. Ejemplo mínimo

```cpp
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="14-6-5-codigo-ejemplo-previsto"></a>

### 14.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/14_compiladores_cmake_y_estructura_de_proyectos/06_configure_build_y_generators.cpp`

El código completo deberá aislar **Configure, build y generators** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="14-6-6-video-previsto"></a>

### 14.6.6. Vídeo previsto

Vídeo propio creando build/, compilando, modificando una fuente y recompilando incrementalmente.

**Ruta prevista:** `C++/assets/14_compiladores_cmake_y_estructura_de_proyectos/06_configure_build_y_generators.mp4`

El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="14-6-7-buenas-practicas"></a>

### 14.6.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="14-6-8-errores-frecuentes"></a>

### 14.6.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="14-6-9-mini-resumen"></a>

### 14.6.9. Mini resumen

- **Qué es:** Configure, build y generators.
- **Idea central:** La construcción out-of-source mantiene artefactos fuera del código.
- **Recordatorio:** cmake -S . -B build.
- **Recordatorio:** cmake --build build.
- **Recordatorio:** Ninja/Make.
- **Recordatorio:** CMAKE_BUILD_TYPE en generadores single-config.

<a id="14-6-10-conexiones-con-otros-apartados"></a>

### 14.6.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [14.5. PUBLIC, PRIVATE e INTERFACE](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-public-private-e-interface) | Es el concepto anterior y aporta el contexto inmediato para **Configure, build y generators**. |
| [14.7. Dependencias externas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-7-dependencias-externas) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="14-6-11-posibles-relaciones-con-otras-disciplinas"></a>

### 14.6.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="14-6-12-siguiente-lectura-recomendada"></a>

### 14.6.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [14.7. Dependencias externas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-7-dependencias-externas)

---

<a id="14-7-dependencias-externas"></a>

## 14.7. Dependencias externas

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

find_package y FetchContent son mecanismos comunes, pero la política de dependencias debe ser explícita y reproducible. Siempre que sea posible se enlazan targets importados, no rutas y flags manuales.

<a id="14-7-1-idea-intuitiva-y-objetivo"></a>

### 14.7.1. Idea intuitiva y objetivo

find_package y FetchContent son mecanismos comunes, pero la política de dependencias debe ser explícita y reproducible. Siempre que sea posible se enlazan targets importados, no rutas y flags manuales.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="14-7-2-conceptos-fundamentales"></a>

### 14.7.2. Conceptos fundamentales

- **find_package.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **imported targets.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **FetchContent.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **versiones de dependencia.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="14-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 14.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="14-7-4-codigo-ejemplo-previsto"></a>

### 14.7.4. Código ejemplo previsto

**Ruta prevista:** `C++/14_compiladores_cmake_y_estructura_de_proyectos/07_dependencias_externas.cpp`

El código completo deberá aislar **Dependencias externas** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="14-7-5-buenas-practicas"></a>

### 14.7.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="14-7-6-errores-frecuentes"></a>

### 14.7.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="14-7-7-mini-resumen"></a>

### 14.7.7. Mini resumen

- **Qué es:** Dependencias externas.
- **Idea central:** find_package y FetchContent son mecanismos comunes, pero la política de dependencias debe ser explícita y reproducible.
- **Recordatorio:** find_package.
- **Recordatorio:** imported targets.
- **Recordatorio:** FetchContent.
- **Recordatorio:** versiones de dependencia.

<a id="14-7-8-conexiones-con-otros-apartados"></a>

### 14.7.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [14.6. Configure, build y generators](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-configure-build-y-generators) | Es el concepto anterior y aporta el contexto inmediato para **Dependencias externas**. |
| [14.8. Instalación, export y paquetes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-8-instalacion-export-y-paquetes) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="14-7-9-posibles-relaciones-con-otras-disciplinas"></a>

### 14.7.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="14-7-10-siguiente-lectura-recomendada"></a>

### 14.7.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [14.8. Instalación, export y paquetes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-8-instalacion-export-y-paquetes)

---

<a id="14-8-instalacion-export-y-paquetes"></a>

## 14.8. Instalación, export y paquetes

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Una biblioteca reutilizable puede definir reglas de install y export para que otros proyectos la encuentren. Este tema es avanzado pero importante para comprender ecosistemas CMake grandes.

<a id="14-8-1-idea-intuitiva-y-objetivo"></a>

### 14.8.1. Idea intuitiva y objetivo

Una biblioteca reutilizable puede definir reglas de install y export para que otros proyectos la encuentren. Este tema es avanzado pero importante para comprender ecosistemas CMake grandes.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="14-8-2-conceptos-fundamentales"></a>

### 14.8.2. Conceptos fundamentales

- **install(TARGETS).** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **install(EXPORT).** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **package config.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **relocatable packages.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="14-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 14.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="14-8-4-codigo-ejemplo-previsto"></a>

### 14.8.4. Código ejemplo previsto

**Ruta prevista:** `C++/14_compiladores_cmake_y_estructura_de_proyectos/08_instalacion_export_y_paquetes.cpp`

El código completo deberá aislar **Instalación, export y paquetes** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="14-8-5-buenas-practicas"></a>

### 14.8.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="14-8-6-errores-frecuentes"></a>

### 14.8.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="14-8-7-mini-resumen"></a>

### 14.8.7. Mini resumen

- **Qué es:** Instalación, export y paquetes.
- **Idea central:** Una biblioteca reutilizable puede definir reglas de install y export para que otros proyectos la encuentren.
- **Recordatorio:** install(TARGETS).
- **Recordatorio:** install(EXPORT).
- **Recordatorio:** package config.
- **Recordatorio:** relocatable packages.

<a id="14-8-8-conexiones-con-otros-apartados"></a>

### 14.8.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [14.7. Dependencias externas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-7-dependencias-externas) | Es el concepto anterior y aporta el contexto inmediato para **Instalación, export y paquetes**. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="14-8-9-posibles-relaciones-con-otras-disciplinas"></a>

### 14.8.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="14-8-10-siguiente-lectura-recomendada"></a>

### 14.8.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [15. Debugging, sanitizers, análisis estático y testing](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-debugging-sanitizers-analisis-estatico-y-testing)

---

## 🧠 Qué deberías saber después del apartado 14

- [ ] Puedo explicar **14.1. Opciones de compilación útiles** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **14.2. Estructura src/include/tests** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **14.3. CMake mínimo y targets** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **14.4. Bibliotecas con add_library** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **14.5. PUBLIC, PRIVATE e INTERFACE** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **14.6. Configure, build y generators** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **14.7. Dependencias externas** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **14.8. Instalación, export y paquetes** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#14-compiladores-cmake-y-estructura-de-proyectos)

---

<a id="15-debugging-sanitizers-analisis-estatico-y-testing"></a>

# 15. Debugging, sanitizers, análisis estático y testing

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Debugging, sanitizers, análisis estático y testing**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [Clang — AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — Documentación de Clang/LLVM para sanitizers, análisis, diagnóstico y herramientas del ecosistema C++.
- [Clang — UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) — Documentación de Clang/LLVM para sanitizers, análisis, diagnóstico y herramientas del ecosistema C++.
- [Clang documentation](https://clang.llvm.org/docs/) — Documentación de Clang/LLVM para sanitizers, análisis, diagnóstico y herramientas del ecosistema C++.
- [GoogleTest — User Guide](https://google.github.io/googletest/) — Documentación oficial de GoogleTest para pruebas unitarias, fixtures e integración con CMake.
- [GoogleTest — CMake quickstart](https://google.github.io/googletest/quickstart-cmake.html) — Documentación oficial de CMake para targets, dependencias y construcción reproducible de proyectos C++.

La calidad no depende de leer el código y confiar. Se combinan warnings, debugger, sanitizers, análisis estático, formateo y tests automáticos.

Este bloque agrupa los conceptos **15.1–15.8**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["15. Debugging, sanitizers, análisis estático y testing"]
    MAIN --> T1["15.1. Warnings como primera línea de defensa"]
    MAIN --> T2["15.2. GDB: breakpoints, step, backtrace y variables"]
    MAIN --> T3["15.3. AddressSanitizer y UBSan"]
    MAIN --> T4["15.4. Valgrind como herramienta complementaria"]
    MAIN --> T5["15.5. clang-format y clang-tidy"]
    MAIN --> T6["15.6. GoogleTest: unidades y fixtures"]
    MAIN --> T7["15.7. CTest e integración con CMake"]
    MAIN --> T8["15.8. Diseño para testabilidad"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-debugging-sanitizers-analisis-estatico-y-testing" "Ir al apartado 15"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa" "Ir a 15.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-gdb-breakpoints-step-backtrace-y-variables" "Ir a 15.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-addresssanitizer-y-ubsan" "Ir a 15.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-4-valgrind-como-herramienta-complementaria" "Ir a 15.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-5-clang-format-y-clang-tidy" "Ir a 15.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-googletest-unidades-y-fixtures" "Ir a 15.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-ctest-e-integracion-con-cmake" "Ir a 15.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-8-diseno-para-testabilidad" "Ir a 15.8"
```

<a id="15-1-warnings-como-primera-linea-de-defensa"></a>

## 15.1. Warnings como primera línea de defensa

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Un build limpio de warnings relevantes reduce errores baratos. No se recomienda silenciar una advertencia sin comprenderla.

<a id="15-1-1-idea-intuitiva-y-objetivo"></a>

### 15.1.1. Idea intuitiva y objetivo

Un build limpio de warnings relevantes reduce errores baratos. No se recomienda silenciar una advertencia sin comprenderla.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="15-1-2-conceptos-fundamentales"></a>

### 15.1.2. Conceptos fundamentales

- **Wall/Wextra/Wpedantic.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **warnings por target.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Werror en contextos controlados.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="15-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 15.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="15-1-4-codigo-ejemplo-previsto"></a>

### 15.1.4. Código ejemplo previsto

**Ruta prevista:** `C++/15_debugging_sanitizers_analisis_estatico_y_testing/01_warnings_como_primera_linea_de_defensa.cpp`

El código completo deberá aislar **Warnings como primera línea de defensa** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="15-1-5-buenas-practicas"></a>

### 15.1.5. Buenas prácticas

Corregir la causa o documentar una supresión localizada y justificada.

<a id="15-1-6-errores-frecuentes"></a>

### 15.1.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="15-1-7-mini-resumen"></a>

### 15.1.7. Mini resumen

- **Qué es:** Warnings como primera línea de defensa.
- **Idea central:** Un build limpio de warnings relevantes reduce errores baratos.
- **Recordatorio:** Wall/Wextra/Wpedantic.
- **Recordatorio:** warnings por target.
- **Recordatorio:** Werror en contextos controlados.

<a id="15-1-8-conexiones-con-otros-apartados"></a>

### 15.1.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [15.2. GDB: breakpoints, step, backtrace y variables](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-gdb-breakpoints-step-backtrace-y-variables) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="15-1-9-posibles-relaciones-con-otras-disciplinas"></a>

### 15.1.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="15-1-10-siguiente-lectura-recomendada"></a>

### 15.1.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [15.2. GDB: breakpoints, step, backtrace y variables](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-gdb-breakpoints-step-backtrace-y-variables)

---

<a id="15-2-gdb-breakpoints-step-backtrace-y-variables"></a>

## 15.2. GDB: breakpoints, step, backtrace y variables

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

GDB permite detener el proceso y observar estado real. Compilar con -g preserva información útil para relacionar instrucciones con el código fuente.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N15_2["15.2. GDB: breakpoints, step, backtrace y variables"]
    N15_2 --> N15_2_1["15.2.1. Idea intuitiva y objetivo"]
    N15_2_1 --> N15_2_2["15.2.2. Conceptos fundamentales"]
    N15_2_2 --> N15_2_3["15.2.3. Cómo interpretar este concepto en C++"]
    N15_2_3 --> N15_2_4["15.2.4. Ejemplo mínimo"]
    N15_2_4 --> N15_2_5["15.2.5. Código ejemplo previsto"]
    N15_2_5 --> N15_2_6["15.2.6. Vídeo previsto"]
    N15_2_6 --> N15_2_7["15.2.7. Buenas prácticas"]
    N15_2_7 --> N15_2_8["15.2.8. Errores frecuentes"]
    N15_2_8 --> N15_2_9["15.2.9. Mini resumen"]
    N15_2_9 --> N15_2_10["15.2.10. Conexiones con otros apartados"]
    N15_2_10 --> N15_2_11["15.2.11. Posibles relaciones con otras disciplinas"]
    N15_2_11 --> N15_2_12["15.2.12. Siguiente lectura recomendada"]
    click N15_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-gdb-breakpoints-step-backtrace-y-variables"
    click N15_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-1-idea-intuitiva-y-objetivo"
    click N15_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-2-conceptos-fundamentales"
    click N15_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-3-como-interpretar-este-concepto-en-cpp"
    click N15_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-4-ejemplo-minimo"
    click N15_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-5-codigo-ejemplo-previsto"
    click N15_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-6-video-previsto"
    click N15_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-7-buenas-practicas"
    click N15_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-8-errores-frecuentes"
    click N15_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-9-mini-resumen"
    click N15_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-10-conexiones-con-otros-apartados"
    click N15_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-11-posibles-relaciones-con-otras-disciplinas"
    click N15_2_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-12-siguiente-lectura-recomendada"
```

<a id="15-2-1-idea-intuitiva-y-objetivo"></a>

### 15.2.1. Idea intuitiva y objetivo

GDB permite detener el proceso y observar estado real. Compilar con -g preserva información útil para relacionar instrucciones con el código fuente.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="15-2-2-conceptos-fundamentales"></a>

### 15.2.2. Conceptos fundamentales

- **break.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **run.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **next/step.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **print.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **backtrace.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **watch.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="15-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 15.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="15-2-4-ejemplo-minimo"></a>

### 15.2.4. Ejemplo mínimo

```bash
g++ -std=c++20 -g demo.cpp -o demo
gdb ./demo
```

<a id="15-2-5-codigo-ejemplo-previsto"></a>

### 15.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/15_debugging_sanitizers_analisis_estatico_y_testing/02_gdb_breakpoints_step_backtrace_y_variables.cpp`

El código completo deberá aislar **GDB: breakpoints, step, backtrace y variables** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="15-2-6-video-previsto"></a>

### 15.2.6. Vídeo previsto

Vídeo propio con un bug lógico sencillo, breakpoint, inspección y corrección.

**Ruta prevista:** `C++/assets/15_debugging_sanitizers_analisis_estatico_y_testing/02_gdb_breakpoints_step_backtrace_y_variables.mp4`

El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="15-2-7-buenas-practicas"></a>

### 15.2.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="15-2-8-errores-frecuentes"></a>

### 15.2.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="15-2-9-mini-resumen"></a>

### 15.2.9. Mini resumen

- **Qué es:** GDB: breakpoints, step, backtrace y variables.
- **Idea central:** GDB permite detener el proceso y observar estado real.
- **Recordatorio:** break.
- **Recordatorio:** run.
- **Recordatorio:** next/step.
- **Recordatorio:** print.

<a id="15-2-10-conexiones-con-otros-apartados"></a>

### 15.2.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Es el concepto anterior y aporta el contexto inmediato para **GDB: breakpoints, step, backtrace y variables**. |
| [15.3. AddressSanitizer y UBSan](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-addresssanitizer-y-ubsan) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="15-2-11-posibles-relaciones-con-otras-disciplinas"></a>

### 15.2.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="15-2-12-siguiente-lectura-recomendada"></a>

### 15.2.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [15.3. AddressSanitizer y UBSan](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-addresssanitizer-y-ubsan)

---

<a id="15-3-addresssanitizer-y-ubsan"></a>

## 15.3. AddressSanitizer y UBSan

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

ASan instrumenta accesos de memoria; UBSan añade comprobaciones de varias formas de comportamiento indefinido. Son herramientas de test, no características que deban quedar activas en un binario de producción sin evaluar el contexto.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N15_3["15.3. AddressSanitizer y UBSan"]
    N15_3 --> N15_3_1["15.3.1. Idea intuitiva y objetivo"]
    N15_3_1 --> N15_3_2["15.3.2. Conceptos fundamentales"]
    N15_3_2 --> N15_3_3["15.3.3. Cómo interpretar este concepto en C++"]
    N15_3_3 --> N15_3_4["15.3.4. Ejemplo mínimo"]
    N15_3_4 --> N15_3_5["15.3.5. Código ejemplo previsto"]
    N15_3_5 --> N15_3_6["15.3.6. Buenas prácticas"]
    N15_3_6 --> N15_3_7["15.3.7. Errores frecuentes"]
    N15_3_7 --> N15_3_8["15.3.8. Mini resumen"]
    N15_3_8 --> N15_3_9["15.3.9. Conexiones con otros apartados"]
    N15_3_9 --> N15_3_10["15.3.10. Posibles relaciones con otras disciplinas"]
    N15_3_10 --> N15_3_11["15.3.11. Siguiente lectura recomendada"]
    click N15_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-addresssanitizer-y-ubsan"
    click N15_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-1-idea-intuitiva-y-objetivo"
    click N15_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-2-conceptos-fundamentales"
    click N15_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-3-como-interpretar-este-concepto-en-cpp"
    click N15_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-4-ejemplo-minimo"
    click N15_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-5-codigo-ejemplo-previsto"
    click N15_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-6-buenas-practicas"
    click N15_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-7-errores-frecuentes"
    click N15_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-8-mini-resumen"
    click N15_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-9-conexiones-con-otros-apartados"
    click N15_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-10-posibles-relaciones-con-otras-disciplinas"
    click N15_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-11-siguiente-lectura-recomendada"
```

<a id="15-3-1-idea-intuitiva-y-objetivo"></a>

### 15.3.1. Idea intuitiva y objetivo

ASan instrumenta accesos de memoria; UBSan añade comprobaciones de varias formas de comportamiento indefinido. Son herramientas de test, no características que deban quedar activas en un binario de producción sin evaluar el contexto.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="15-3-2-conceptos-fundamentales"></a>

### 15.3.2. Conceptos fundamentales

- **-fsanitize=address.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **-fsanitize=undefined.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **-fno-omit-frame-pointer.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **stack traces.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="15-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 15.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="15-3-4-ejemplo-minimo"></a>

### 15.3.4. Ejemplo mínimo

```bash
g++ -std=c++20 -O1 -g -fsanitize=address,undefined demo.cpp -o demo
```

<a id="15-3-5-codigo-ejemplo-previsto"></a>

### 15.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/15_debugging_sanitizers_analisis_estatico_y_testing/03_addresssanitizer_y_ubsan.cpp`

El código completo deberá aislar **AddressSanitizer y UBSan** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="15-3-6-buenas-practicas"></a>

### 15.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="15-3-7-errores-frecuentes"></a>

### 15.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="15-3-8-mini-resumen"></a>

### 15.3.8. Mini resumen

- **Qué es:** AddressSanitizer y UBSan.
- **Idea central:** ASan instrumenta accesos de memoria; UBSan añade comprobaciones de varias formas de comportamiento indefinido.
- **Recordatorio:** -fsanitize=address.
- **Recordatorio:** -fsanitize=undefined.
- **Recordatorio:** -fno-omit-frame-pointer.
- **Recordatorio:** stack traces.

<a id="15-3-9-conexiones-con-otros-apartados"></a>

### 15.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [15.2. GDB: breakpoints, step, backtrace y variables](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-gdb-breakpoints-step-backtrace-y-variables) | Es el concepto anterior y aporta el contexto inmediato para **AddressSanitizer y UBSan**. |
| [15.4. Valgrind como herramienta complementaria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-4-valgrind-como-herramienta-complementaria) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="15-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 15.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="15-3-11-siguiente-lectura-recomendada"></a>

### 15.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [15.4. Valgrind como herramienta complementaria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-4-valgrind-como-herramienta-complementaria)

---

<a id="15-4-valgrind-como-herramienta-complementaria"></a>

## 15.4. Valgrind como herramienta complementaria

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

En Linux, Valgrind puede instrumentar ejecución sin recompilar de la misma forma que un sanitizer y sigue siendo útil para ciertos análisis. Se presenta como complemento, no como sustituto automático de ASan.

<a id="15-4-1-idea-intuitiva-y-objetivo"></a>

### 15.4.1. Idea intuitiva y objetivo

En Linux, Valgrind puede instrumentar ejecución sin recompilar de la misma forma que un sanitizer y sigue siendo útil para ciertos análisis. Se presenta como complemento, no como sustituto automático de ASan.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="15-4-2-conceptos-fundamentales"></a>

### 15.4.2. Conceptos fundamentales

- **Memcheck.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **coste de ejecución.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **diagnósticos de memoria.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="15-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 15.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="15-4-4-codigo-ejemplo-previsto"></a>

### 15.4.4. Código ejemplo previsto

**Ruta prevista:** `C++/15_debugging_sanitizers_analisis_estatico_y_testing/04_valgrind_como_herramienta_complementaria.cpp`

El código completo deberá aislar **Valgrind como herramienta complementaria** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="15-4-5-buenas-practicas"></a>

### 15.4.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="15-4-6-errores-frecuentes"></a>

### 15.4.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="15-4-7-mini-resumen"></a>

### 15.4.7. Mini resumen

- **Qué es:** Valgrind como herramienta complementaria.
- **Idea central:** En Linux, Valgrind puede instrumentar ejecución sin recompilar de la misma forma que un sanitizer y sigue siendo útil para ciertos análisis.
- **Recordatorio:** Memcheck.
- **Recordatorio:** coste de ejecución.
- **Recordatorio:** diagnósticos de memoria.

<a id="15-4-8-conexiones-con-otros-apartados"></a>

### 15.4.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [15.3. AddressSanitizer y UBSan](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-addresssanitizer-y-ubsan) | Es el concepto anterior y aporta el contexto inmediato para **Valgrind como herramienta complementaria**. |
| [15.5. clang-format y clang-tidy](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-5-clang-format-y-clang-tidy) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="15-4-9-posibles-relaciones-con-otras-disciplinas"></a>

### 15.4.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="15-4-10-siguiente-lectura-recomendada"></a>

### 15.4.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [15.5. clang-format y clang-tidy](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-5-clang-format-y-clang-tidy)

---

<a id="15-5-clang-format-y-clang-tidy"></a>

## 15.5. clang-format y clang-tidy

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

clang-format automatiza formato; clang-tidy ejecuta checks estáticos y modernizaciones. Separar estilo mecánico de decisiones semánticas reduce discusiones y ruido en revisiones.

<a id="15-5-1-idea-intuitiva-y-objetivo"></a>

### 15.5.1. Idea intuitiva y objetivo

clang-format automatiza formato; clang-tidy ejecuta checks estáticos y modernizaciones. Separar estilo mecánico de decisiones semánticas reduce discusiones y ruido en revisiones.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="15-5-2-conceptos-fundamentales"></a>

### 15.5.2. Conceptos fundamentales

- **configuración .clang-format.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **checks.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **fixes revisables.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **CI futura.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="15-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 15.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="15-5-4-codigo-ejemplo-previsto"></a>

### 15.5.4. Código ejemplo previsto

**Ruta prevista:** `C++/15_debugging_sanitizers_analisis_estatico_y_testing/05_clang_format_y_clang_tidy.cpp`

El código completo deberá aislar **clang-format y clang-tidy** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="15-5-5-buenas-practicas"></a>

### 15.5.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="15-5-6-errores-frecuentes"></a>

### 15.5.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="15-5-7-mini-resumen"></a>

### 15.5.7. Mini resumen

- **Qué es:** clang-format y clang-tidy.
- **Idea central:** clang-format automatiza formato; clang-tidy ejecuta checks estáticos y modernizaciones.
- **Recordatorio:** configuración .clang-format.
- **Recordatorio:** checks.
- **Recordatorio:** fixes revisables.
- **Recordatorio:** CI futura.

<a id="15-5-8-conexiones-con-otros-apartados"></a>

### 15.5.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [15.4. Valgrind como herramienta complementaria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-4-valgrind-como-herramienta-complementaria) | Es el concepto anterior y aporta el contexto inmediato para **clang-format y clang-tidy**. |
| [15.6. GoogleTest: unidades y fixtures](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-googletest-unidades-y-fixtures) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="15-5-9-posibles-relaciones-con-otras-disciplinas"></a>

### 15.5.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="15-5-10-siguiente-lectura-recomendada"></a>

### 15.5.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [15.6. GoogleTest: unidades y fixtures](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-googletest-unidades-y-fixtures)

---

<a id="15-6-googletest-unidades-y-fixtures"></a>

## 15.6. GoogleTest: unidades y fixtures

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Un test unitario verifica una unidad pequeña con entradas controladas. GoogleTest proporciona TEST, TEST_F y familias de EXPECT/ASSERT.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N15_6["15.6. GoogleTest: unidades y fixtures"]
    N15_6 --> N15_6_1["15.6.1. Idea intuitiva y objetivo"]
    N15_6_1 --> N15_6_2["15.6.2. Conceptos fundamentales"]
    N15_6_2 --> N15_6_3["15.6.3. Cómo interpretar este concepto en C++"]
    N15_6_3 --> N15_6_4["15.6.4. Ejemplo mínimo"]
    N15_6_4 --> N15_6_5["15.6.5. Código ejemplo previsto"]
    N15_6_5 --> N15_6_6["15.6.6. Buenas prácticas"]
    N15_6_6 --> N15_6_7["15.6.7. Errores frecuentes"]
    N15_6_7 --> N15_6_8["15.6.8. Mini resumen"]
    N15_6_8 --> N15_6_9["15.6.9. Conexiones con otros apartados"]
    N15_6_9 --> N15_6_10["15.6.10. Posibles relaciones con otras disciplinas"]
    N15_6_10 --> N15_6_11["15.6.11. Siguiente lectura recomendada"]
    click N15_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-googletest-unidades-y-fixtures"
    click N15_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-1-idea-intuitiva-y-objetivo"
    click N15_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-2-conceptos-fundamentales"
    click N15_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-3-como-interpretar-este-concepto-en-cpp"
    click N15_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-4-ejemplo-minimo"
    click N15_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-5-codigo-ejemplo-previsto"
    click N15_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-6-buenas-practicas"
    click N15_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-7-errores-frecuentes"
    click N15_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-8-mini-resumen"
    click N15_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-9-conexiones-con-otros-apartados"
    click N15_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-10-posibles-relaciones-con-otras-disciplinas"
    click N15_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-11-siguiente-lectura-recomendada"
```

<a id="15-6-1-idea-intuitiva-y-objetivo"></a>

### 15.6.1. Idea intuitiva y objetivo

Un test unitario verifica una unidad pequeña con entradas controladas. GoogleTest proporciona TEST, TEST_F y familias de EXPECT/ASSERT.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="15-6-2-conceptos-fundamentales"></a>

### 15.6.2. Conceptos fundamentales

- **TEST.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **EXPECT_EQ.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **ASSERT_TRUE.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **fixtures.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **independencia de tests.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="15-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 15.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="15-6-4-ejemplo-minimo"></a>

### 15.6.4. Ejemplo mínimo

```cpp
#include <gtest/gtest.h>

TEST(Suma, DosPositivos) {
    EXPECT_EQ(suma(2, 3), 5);
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="15-6-5-codigo-ejemplo-previsto"></a>

### 15.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/15_debugging_sanitizers_analisis_estatico_y_testing/06_googletest_unidades_y_fixtures.cpp`

El código completo deberá aislar **GoogleTest: unidades y fixtures** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="15-6-6-buenas-practicas"></a>

### 15.6.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="15-6-7-errores-frecuentes"></a>

### 15.6.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="15-6-8-mini-resumen"></a>

### 15.6.8. Mini resumen

- **Qué es:** GoogleTest: unidades y fixtures.
- **Idea central:** Un test unitario verifica una unidad pequeña con entradas controladas.
- **Recordatorio:** TEST.
- **Recordatorio:** EXPECT_EQ.
- **Recordatorio:** ASSERT_TRUE.
- **Recordatorio:** fixtures.

<a id="15-6-9-conexiones-con-otros-apartados"></a>

### 15.6.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [15.5. clang-format y clang-tidy](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-5-clang-format-y-clang-tidy) | Es el concepto anterior y aporta el contexto inmediato para **GoogleTest: unidades y fixtures**. |
| [15.7. CTest e integración con CMake](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-ctest-e-integracion-con-cmake) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="15-6-10-posibles-relaciones-con-otras-disciplinas"></a>

### 15.6.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="15-6-11-siguiente-lectura-recomendada"></a>

### 15.6.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [15.7. CTest e integración con CMake](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-ctest-e-integracion-con-cmake)

---

<a id="15-7-ctest-e-integracion-con-cmake"></a>

## 15.7. CTest e integración con CMake

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

enable_testing y gtest_discover_tests permiten que el build system descubra y ejecute tests desde ctest, evitando scripts ad hoc.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N15_7["15.7. CTest e integración con CMake"]
    N15_7 --> N15_7_1["15.7.1. Idea intuitiva y objetivo"]
    N15_7_1 --> N15_7_2["15.7.2. Conceptos fundamentales"]
    N15_7_2 --> N15_7_3["15.7.3. Cómo interpretar este concepto en C++"]
    N15_7_3 --> N15_7_4["15.7.4. Ejemplo mínimo"]
    N15_7_4 --> N15_7_5["15.7.5. Código ejemplo previsto"]
    N15_7_5 --> N15_7_6["15.7.6. Buenas prácticas"]
    N15_7_6 --> N15_7_7["15.7.7. Errores frecuentes"]
    N15_7_7 --> N15_7_8["15.7.8. Mini resumen"]
    N15_7_8 --> N15_7_9["15.7.9. Conexiones con otros apartados"]
    N15_7_9 --> N15_7_10["15.7.10. Posibles relaciones con otras disciplinas"]
    N15_7_10 --> N15_7_11["15.7.11. Siguiente lectura recomendada"]
    click N15_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-ctest-e-integracion-con-cmake"
    click N15_7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-1-idea-intuitiva-y-objetivo"
    click N15_7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-2-conceptos-fundamentales"
    click N15_7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-3-como-interpretar-este-concepto-en-cpp"
    click N15_7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-4-ejemplo-minimo"
    click N15_7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-5-codigo-ejemplo-previsto"
    click N15_7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-6-buenas-practicas"
    click N15_7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-7-errores-frecuentes"
    click N15_7_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-8-mini-resumen"
    click N15_7_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-9-conexiones-con-otros-apartados"
    click N15_7_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-10-posibles-relaciones-con-otras-disciplinas"
    click N15_7_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-11-siguiente-lectura-recomendada"
```

<a id="15-7-1-idea-intuitiva-y-objetivo"></a>

### 15.7.1. Idea intuitiva y objetivo

enable_testing y gtest_discover_tests permiten que el build system descubra y ejecute tests desde ctest, evitando scripts ad hoc.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="15-7-2-conceptos-fundamentales"></a>

### 15.7.2. Conceptos fundamentales

- **enable_testing.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **GTest::gtest_main.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **gtest_discover_tests.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **ctest.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="15-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 15.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="15-7-4-ejemplo-minimo"></a>

### 15.7.4. Ejemplo mínimo

```bash
cmake --build build
ctest --test-dir build --output-on-failure
```

<a id="15-7-5-codigo-ejemplo-previsto"></a>

### 15.7.5. Código ejemplo previsto

**Ruta prevista:** `C++/15_debugging_sanitizers_analisis_estatico_y_testing/07_ctest_e_integracion_con_cmake.cpp`

El código completo deberá aislar **CTest e integración con CMake** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="15-7-6-buenas-practicas"></a>

### 15.7.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="15-7-7-errores-frecuentes"></a>

### 15.7.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="15-7-8-mini-resumen"></a>

### 15.7.8. Mini resumen

- **Qué es:** CTest e integración con CMake.
- **Idea central:** enable_testing y gtest_discover_tests permiten que el build system descubra y ejecute tests desde ctest, evitando scripts ad hoc.
- **Recordatorio:** enable_testing.
- **Recordatorio:** GTest::gtest_main.
- **Recordatorio:** gtest_discover_tests.
- **Recordatorio:** ctest.

<a id="15-7-9-conexiones-con-otros-apartados"></a>

### 15.7.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [15.6. GoogleTest: unidades y fixtures](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-googletest-unidades-y-fixtures) | Es el concepto anterior y aporta el contexto inmediato para **CTest e integración con CMake**. |
| [15.8. Diseño para testabilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-8-diseno-para-testabilidad) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="15-7-10-posibles-relaciones-con-otras-disciplinas"></a>

### 15.7.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="15-7-11-siguiente-lectura-recomendada"></a>

### 15.7.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [15.8. Diseño para testabilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-8-diseno-para-testabilidad)

---

<a id="15-8-diseno-para-testabilidad"></a>

## 15.8. Diseño para testabilidad

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

El código testeable suele tener dependencias explícitas, funciones pequeñas y separación entre lógica pura y efectos externos. Esto es una consecuencia de buen diseño, no una técnica aislada de tests.

<a id="15-8-1-idea-intuitiva-y-objetivo"></a>

### 15.8.1. Idea intuitiva y objetivo

El código testeable suele tener dependencias explícitas, funciones pequeñas y separación entre lógica pura y efectos externos. Esto es una consecuencia de buen diseño, no una técnica aislada de tests.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="15-8-2-conceptos-fundamentales"></a>

### 15.8.2. Conceptos fundamentales

- **dependency injection.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **interfaces.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **pure functions cuando encajan.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **evitar globals ocultos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="15-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 15.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="15-8-4-codigo-ejemplo-previsto"></a>

### 15.8.4. Código ejemplo previsto

**Ruta prevista:** `C++/15_debugging_sanitizers_analisis_estatico_y_testing/08_diseno_para_testabilidad.cpp`

El código completo deberá aislar **Diseño para testabilidad** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="15-8-5-buenas-practicas"></a>

### 15.8.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="15-8-6-errores-frecuentes"></a>

### 15.8.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="15-8-7-mini-resumen"></a>

### 15.8.7. Mini resumen

- **Qué es:** Diseño para testabilidad.
- **Idea central:** El código testeable suele tener dependencias explícitas, funciones pequeñas y separación entre lógica pura y efectos externos.
- **Recordatorio:** dependency injection.
- **Recordatorio:** interfaces.
- **Recordatorio:** pure functions cuando encajan.
- **Recordatorio:** evitar globals ocultos.

<a id="15-8-8-conexiones-con-otros-apartados"></a>

### 15.8.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [15.7. CTest e integración con CMake](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-ctest-e-integracion-con-cmake) | Es el concepto anterior y aporta el contexto inmediato para **Diseño para testabilidad**. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="15-8-9-posibles-relaciones-con-otras-disciplinas"></a>

### 15.8.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="15-8-10-siguiente-lectura-recomendada"></a>

### 15.8.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [16. Eigen y consumo de bibliotecas externas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-eigen-y-consumo-de-bibliotecas-externas)

---

## 🧠 Qué deberías saber después del apartado 15

- [ ] Puedo explicar **15.1. Warnings como primera línea de defensa** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **15.2. GDB: breakpoints, step, backtrace y variables** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **15.3. AddressSanitizer y UBSan** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **15.4. Valgrind como herramienta complementaria** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **15.5. clang-format y clang-tidy** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **15.6. GoogleTest: unidades y fixtures** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **15.7. CTest e integración con CMake** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **15.8. Diseño para testabilidad** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#15-debugging-sanitizers-analisis-estatico-y-testing)
---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [C++ (9) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9))

La siguiente página continúa con:

- **16. Eigen y consumo de bibliotecas externas**
- **16.1. Qué aporta una biblioteca externa**

> **Siguiente lectura recomendada:**  
> [16.1. Qué aporta una biblioteca externa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-1-que-aporta-una-biblioteca-externa)

---

[⬆️ Volver al índice de esta página](#indice-pagina-8)  
[⬅️ Volver a la página anterior](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7))  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
