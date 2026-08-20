<a id="inicio-pagina-6"></a>

# C++ (6)

> Continuación de la hoja **C++**. Esta página contiene los apartados **11 a 12**.

## ⬅️ Páginas anteriores

- [Volver a la página 1 de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Volver a C++ (5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5))

## ➡️ Página siguiente

- [Ir a C++ (7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7))

---

<a id="indice-pagina-6"></a>

## 📑 Índice de esta página

11. **[Preprocesador, translation units, linkage y organización física](#11-preprocesador-translation-units-linkage-y-organizacion-fisica)**
   - [11.1. Preprocesador y directivas](#11-1-preprocesador-y-directivas)
   - [11.2. Headers, include guards y pragma once](#11-2-headers-include-guards-y-pragma-once)
   - [11.3. Translation units](#11-3-translation-units)
   - [11.4. Declaración, definición y ODR](#11-4-declaracion-definicion-y-odr)
   - [11.5. Linkage: internal, external y nombres](#11-5-linkage-internal-external-y-nombres)
   - [11.6. Namespaces y ADL](#11-6-namespaces-y-adl)
   - [11.7. Separar .hpp y .cpp](#11-7-separar-hpp-y-cpp)
   - [11.8. Bibliotecas estáticas, compartidas y ABI](#11-8-bibliotecas-estaticas-compartidas-y-abi)
   - [11.9. Modules C++20](#11-9-modules-cpp20)
12. **[Errores, excepciones, contratos y comportamiento indefinido](#12-errores-excepciones-contratos-y-comportamiento-indefinido)**
   - [12.1. Errores de compilación, linker, runtime y lógica](#12-1-errores-de-compilacion-linker-runtime-y-logica)
   - [12.2. Excepciones: throw, try y catch](#12-2-excepciones-throw-try-y-catch)
   - [12.3. noexcept y destructores](#12-3-noexcept-y-destructores)
   - [12.4. Errores esperables: optional, códigos y tipos de resultado](#12-4-errores-esperables-optional-codigos-y-tipos-de-resultado)
   - [12.5. assert y precondiciones internas](#12-5-assert-y-precondiciones-internas)
   - [12.6. Undefined, unspecified e implementation-defined](#12-6-undefined-unspecified-e-implementation-defined)
   - [12.7. Errores de memoria y sanitizers como conexión](#12-7-errores-de-memoria-y-sanitizers-como-conexion)

---

<a id="11-preprocesador-translation-units-linkage-y-organizacion-fisica"></a>

# 11. Preprocesador, translation units, linkage y organización física

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Preprocesador, translation units, linkage y organización física**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Phases of translation](https://en.cppreference.com/w/cpp/language/translation_phases) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Preprocesador, translation units, linkage y organización física**.
- [cppreference — Definitions and ODR](https://en.cppreference.com/w/cpp/language/definition) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Preprocesador, translation units, linkage y organización física**.
- [cppreference — Storage duration and linkage](https://en.cppreference.com/w/cpp/language/storage_duration) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Preprocesador, translation units, linkage y organización física**.

Para entender proyectos grandes hay que comprender cómo varios archivos terminan formando un programa y por qué headers, definiciones, símbolos y linkage obedecen reglas precisas.

Este bloque agrupa los conceptos **11.1–11.9**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["11. Preprocesador, translation units, linkage y organización física"]
    MAIN --> T1["11.1. Preprocesador y directivas"]
    MAIN --> T2["11.2. Headers, include guards y pragma once"]
    MAIN --> T3["11.3. Translation units"]
    MAIN --> T4["11.4. Declaración, definición y ODR"]
    MAIN --> T5["11.5. Linkage: internal, external y nombres"]
    MAIN --> T6["11.6. Namespaces y ADL"]
    MAIN --> T7["11.7. Separar .hpp y .cpp"]
    MAIN --> T8["11.8. Bibliotecas estáticas, compartidas y ABI"]
    MAIN --> T9["11.9. Modules C++20"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-preprocesador-translation-units-linkage-y-organizacion-fisica" "Ir al apartado 11"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-1-preprocesador-y-directivas" "Ir a 11.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-2-headers-include-guards-y-pragma-once" "Ir a 11.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-translation-units" "Ir a 11.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-4-declaracion-definicion-y-odr" "Ir a 11.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-linkage-internal-external-y-nombres" "Ir a 11.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-6-namespaces-y-adl" "Ir a 11.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-separar-hpp-y-cpp" "Ir a 11.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-8-bibliotecas-estaticas-compartidas-y-abi" "Ir a 11.8"
    click T9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-modules-cpp20" "Ir a 11.9"
```

<a id="11-1-preprocesador-y-directivas"></a>

## 11.1. Preprocesador y directivas

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

El preprocesador transforma texto antes de la compilación propiamente dicha. include, define y compilación condicional son herramientas potentes pero operan fuera del sistema de tipos.

<a id="11-1-1-idea-intuitiva-y-objetivo"></a>

### 11.1.1. Idea intuitiva y objetivo

El preprocesador transforma texto antes de la compilación propiamente dicha. include, define y compilación condicional son herramientas potentes pero operan fuera del sistema de tipos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="11-1-2-conceptos-fundamentales"></a>

### 11.1.2. Conceptos fundamentales

- **#include.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **#define.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **#if/#ifdef.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **macros de función.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **__FILE__/__LINE__.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="11-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 11.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="11-1-4-ejemplo-minimo"></a>

### 11.1.4. Ejemplo mínimo

```cpp
#define CPP_WIKI_VERSION 1

#if CPP_WIKI_VERSION >= 1
// ...
#endif
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="11-1-5-codigo-ejemplo-previsto"></a>

### 11.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/11_preprocesador_translation_units_linkage_y_organizacion_fisica/01_preprocesador_y_directivas.cpp`

El código completo deberá aislar **Preprocesador y directivas** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="11-1-6-buenas-practicas"></a>

### 11.1.6. Buenas prácticas

Preferir constexpr, funciones y templates a macros cuando el sistema de tipos puede resolver el problema.

<a id="11-1-7-errores-frecuentes"></a>

### 11.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="11-1-8-mini-resumen"></a>

### 11.1.8. Mini resumen

- **Qué es:** Preprocesador y directivas.
- **Idea central:** El preprocesador transforma texto antes de la compilación propiamente dicha.
- **Recordatorio:** #include.
- **Recordatorio:** #define.
- **Recordatorio:** #if/#ifdef.
- **Recordatorio:** macros de función.

<a id="11-1-9-conexiones-con-otros-apartados"></a>

### 11.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [11.2. Headers, include guards y pragma once](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-2-headers-include-guards-y-pragma-once) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="11-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 11.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="11-1-11-siguiente-lectura-recomendada"></a>

### 11.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [11.2. Headers, include guards y pragma once](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-2-headers-include-guards-y-pragma-once)

---

<a id="11-2-headers-include-guards-y-pragma-once"></a>

## 11.2. Headers, include guards y pragma once

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Un header comunica declaraciones compartidas. Los guards evitan inclusiones múltiples dentro de una translation unit; #pragma once es ampliamente soportado pero no forma parte del estándar de lenguaje.

<a id="11-2-1-idea-intuitiva-y-objetivo"></a>

### 11.2.1. Idea intuitiva y objetivo

Un header comunica declaraciones compartidas. Los guards evitan inclusiones múltiples dentro de una translation unit; #pragma once es ampliamente soportado pero no forma parte del estándar de lenguaje.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="11-2-2-conceptos-fundamentales"></a>

### 11.2.2. Conceptos fundamentales

- **header.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **#ifndef/#define/#endif.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **#pragma once.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **dependencias mínimas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="11-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 11.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="11-2-4-ejemplo-minimo"></a>

### 11.2.4. Ejemplo mínimo

```cpp
#ifndef ROBOT_HPP
#define ROBOT_HPP
class Robot {};
#endif
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="11-2-5-codigo-ejemplo-previsto"></a>

### 11.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/11_preprocesador_translation_units_linkage_y_organizacion_fisica/02_headers_include_guards_y_pragma_once.cpp`

El código completo deberá aislar **Headers, include guards y pragma once** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="11-2-6-buenas-practicas"></a>

### 11.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="11-2-7-errores-frecuentes"></a>

### 11.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="11-2-8-mini-resumen"></a>

### 11.2.8. Mini resumen

- **Qué es:** Headers, include guards y pragma once.
- **Idea central:** Un header comunica declaraciones compartidas.
- **Recordatorio:** header.
- **Recordatorio:** #ifndef/#define/#endif.
- **Recordatorio:** #pragma once.
- **Recordatorio:** dependencias mínimas.

<a id="11-2-9-conexiones-con-otros-apartados"></a>

### 11.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [11.1. Preprocesador y directivas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-1-preprocesador-y-directivas) | Es el concepto anterior y aporta el contexto inmediato para **Headers, include guards y pragma once**. |
| [11.3. Translation units](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-translation-units) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="11-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 11.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="11-2-11-siguiente-lectura-recomendada"></a>

### 11.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [11.3. Translation units](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-translation-units)

---

<a id="11-3-translation-units"></a>

## 11.3. Translation units

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Después del preprocesado, cada fuente genera una translation unit que se compila de forma separada. Este modelo explica tiempos de compilación y la necesidad de que las declaraciones coincidan.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N11_3["11.3. Translation units"]
    N11_3 --> N11_3_1["11.3.1. Idea intuitiva y objetivo"]
    N11_3_1 --> N11_3_2["11.3.2. Conceptos fundamentales"]
    N11_3_2 --> N11_3_3["11.3.3. Cómo interpretar este concepto en C++"]
    N11_3_3 --> N11_3_4["11.3.4. Código ejemplo previsto"]
    N11_3_4 --> N11_3_5["11.3.5. Imágenes y resultado visual previstos"]
    N11_3_5 --> N11_3_6["11.3.6. Buenas prácticas"]
    N11_3_6 --> N11_3_7["11.3.7. Errores frecuentes"]
    N11_3_7 --> N11_3_8["11.3.8. Mini resumen"]
    N11_3_8 --> N11_3_9["11.3.9. Conexiones con otros apartados"]
    N11_3_9 --> N11_3_10["11.3.10. Posibles relaciones con otras disciplinas"]
    N11_3_10 --> N11_3_11["11.3.11. Siguiente lectura recomendada"]
    click N11_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-translation-units"
    click N11_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-1-idea-intuitiva-y-objetivo"
    click N11_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-2-conceptos-fundamentales"
    click N11_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-3-como-interpretar-este-concepto-en-cpp"
    click N11_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-4-codigo-ejemplo-previsto"
    click N11_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-5-imagenes-y-resultado-visual-previstos"
    click N11_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-6-buenas-practicas"
    click N11_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-7-errores-frecuentes"
    click N11_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-8-mini-resumen"
    click N11_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-9-conexiones-con-otros-apartados"
    click N11_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-10-posibles-relaciones-con-otras-disciplinas"
    click N11_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-11-siguiente-lectura-recomendada"
```

<a id="11-3-1-idea-intuitiva-y-objetivo"></a>

### 11.3.1. Idea intuitiva y objetivo

Después del preprocesado, cada fuente genera una translation unit que se compila de forma separada. Este modelo explica tiempos de compilación y la necesidad de que las declaraciones coincidan.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="11-3-2-conceptos-fundamentales"></a>

### 11.3.2. Conceptos fundamentales

- **source + includes.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **compilación separada.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **object file.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **símbolos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="11-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 11.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="11-3-4-codigo-ejemplo-previsto"></a>

### 11.3.4. Código ejemplo previsto

**Ruta prevista:** `C++/11_preprocesador_translation_units_linkage_y_organizacion_fisica/03_translation_units.cpp`

El código completo deberá aislar **Translation units** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="11-3-5-imagenes-y-resultado-visual-previstos"></a>

### 11.3.5. Imágenes y resultado visual previstos

Tres .cpp → tres translation units → .o → linker.

**Ruta prevista:** `C++/assets/11_preprocesador_translation_units_linkage_y_organizacion_fisica/03_translation_units.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="11-3-6-buenas-practicas"></a>

### 11.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="11-3-7-errores-frecuentes"></a>

### 11.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="11-3-8-mini-resumen"></a>

### 11.3.8. Mini resumen

- **Qué es:** Translation units.
- **Idea central:** Después del preprocesado, cada fuente genera una translation unit que se compila de forma separada.
- **Recordatorio:** source + includes.
- **Recordatorio:** compilación separada.
- **Recordatorio:** object file.
- **Recordatorio:** símbolos.

<a id="11-3-9-conexiones-con-otros-apartados"></a>

### 11.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [11.2. Headers, include guards y pragma once](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-2-headers-include-guards-y-pragma-once) | Es el concepto anterior y aporta el contexto inmediato para **Translation units**. |
| [11.4. Declaración, definición y ODR](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-4-declaracion-definicion-y-odr) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="11-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 11.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="11-3-11-siguiente-lectura-recomendada"></a>

### 11.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [11.4. Declaración, definición y ODR](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-4-declaracion-definicion-y-odr)

---

<a id="11-4-declaracion-definicion-y-odr"></a>

## 11.4. Declaración, definición y ODR

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

La One Definition Rule controla cuántas definiciones pueden existir y cuándo deben ser equivalentes. Errores típicos aparecen al definir variables o funciones no-inline en headers incluidos por varios .cpp.

<a id="11-4-1-idea-intuitiva-y-objetivo"></a>

### 11.4.1. Idea intuitiva y objetivo

La One Definition Rule controla cuántas definiciones pueden existir y cuándo deben ser equivalentes. Errores típicos aparecen al definir variables o funciones no-inline en headers incluidos por varios .cpp.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="11-4-2-conceptos-fundamentales"></a>

### 11.4.2. Conceptos fundamentales

- **declaration.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **definition.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **ODR-use.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **inline entities.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **templates.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="11-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 11.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="11-4-4-codigo-ejemplo-previsto"></a>

### 11.4.4. Código ejemplo previsto

**Ruta prevista:** `C++/11_preprocesador_translation_units_linkage_y_organizacion_fisica/04_declaracion_definicion_y_odr.cpp`

El código completo deberá aislar **Declaración, definición y ODR** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="11-4-5-buenas-practicas"></a>

### 11.4.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="11-4-6-errores-frecuentes"></a>

### 11.4.6. Errores frecuentes

Definir una variable global no-inline en un header y obtener multiple definition al enlazar.

---

<a id="11-4-7-mini-resumen"></a>

### 11.4.7. Mini resumen

- **Qué es:** Declaración, definición y ODR.
- **Idea central:** La One Definition Rule controla cuántas definiciones pueden existir y cuándo deben ser equivalentes.
- **Recordatorio:** declaration.
- **Recordatorio:** definition.
- **Recordatorio:** ODR-use.
- **Recordatorio:** inline entities.

<a id="11-4-8-conexiones-con-otros-apartados"></a>

### 11.4.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [11.3. Translation units](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-translation-units) | Es el concepto anterior y aporta el contexto inmediato para **Declaración, definición y ODR**. |
| [11.5. Linkage: internal, external y nombres](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-linkage-internal-external-y-nombres) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="11-4-9-posibles-relaciones-con-otras-disciplinas"></a>

### 11.4.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="11-4-10-siguiente-lectura-recomendada"></a>

### 11.4.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [11.5. Linkage: internal, external y nombres](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-linkage-internal-external-y-nombres)

---

<a id="11-5-linkage-internal-external-y-nombres"></a>

## 11.5. Linkage: internal, external y nombres

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Linkage determina cuándo declaraciones en distintos lugares se refieren a la misma entidad. namespace-scope, static, inline y unnamed namespaces interactúan con estas reglas.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N11_5["11.5. Linkage: internal, external y nombres"]
    N11_5 --> N11_5_1["11.5.1. Idea intuitiva y objetivo"]
    N11_5_1 --> N11_5_2["11.5.2. Conceptos fundamentales"]
    N11_5_2 --> N11_5_3["11.5.3. Cómo interpretar este concepto en C++"]
    N11_5_3 --> N11_5_4["11.5.4. Código ejemplo previsto"]
    N11_5_4 --> N11_5_5["11.5.5. Buenas prácticas"]
    N11_5_5 --> N11_5_6["11.5.6. Errores frecuentes"]
    N11_5_6 --> N11_5_7["11.5.7. Mini resumen"]
    N11_5_7 --> N11_5_8["11.5.8. Conexiones con otros apartados"]
    N11_5_8 --> N11_5_9["11.5.9. Posibles relaciones con otras disciplinas"]
    N11_5_9 --> N11_5_10["11.5.10. Siguiente lectura recomendada"]
    click N11_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-linkage-internal-external-y-nombres"
    click N11_5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-1-idea-intuitiva-y-objetivo"
    click N11_5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-2-conceptos-fundamentales"
    click N11_5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-3-como-interpretar-este-concepto-en-cpp"
    click N11_5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-4-codigo-ejemplo-previsto"
    click N11_5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-5-buenas-practicas"
    click N11_5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-6-errores-frecuentes"
    click N11_5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-7-mini-resumen"
    click N11_5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-8-conexiones-con-otros-apartados"
    click N11_5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-9-posibles-relaciones-con-otras-disciplinas"
    click N11_5_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-10-siguiente-lectura-recomendada"
```

<a id="11-5-1-idea-intuitiva-y-objetivo"></a>

### 11.5.1. Idea intuitiva y objetivo

Linkage determina cuándo declaraciones en distintos lugares se refieren a la misma entidad. namespace-scope, static, inline y unnamed namespaces interactúan con estas reglas.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="11-5-2-conceptos-fundamentales"></a>

### 11.5.2. Conceptos fundamentales

- **external linkage.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **internal linkage.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **no linkage.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **unnamed namespace.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **static a nivel de namespace.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="11-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 11.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="11-5-4-codigo-ejemplo-previsto"></a>

### 11.5.4. Código ejemplo previsto

**Ruta prevista:** `C++/11_preprocesador_translation_units_linkage_y_organizacion_fisica/05_linkage_internal_external_y_nombres.cpp`

El código completo deberá aislar **Linkage: internal, external y nombres** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="11-5-5-buenas-practicas"></a>

### 11.5.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="11-5-6-errores-frecuentes"></a>

### 11.5.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="11-5-7-mini-resumen"></a>

### 11.5.7. Mini resumen

- **Qué es:** Linkage: internal, external y nombres.
- **Idea central:** Linkage determina cuándo declaraciones en distintos lugares se refieren a la misma entidad.
- **Recordatorio:** external linkage.
- **Recordatorio:** internal linkage.
- **Recordatorio:** no linkage.
- **Recordatorio:** unnamed namespace.

<a id="11-5-8-conexiones-con-otros-apartados"></a>

### 11.5.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [11.4. Declaración, definición y ODR](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-4-declaracion-definicion-y-odr) | Es el concepto anterior y aporta el contexto inmediato para **Linkage: internal, external y nombres**. |
| [11.6. Namespaces y ADL](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-6-namespaces-y-adl) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="11-5-9-posibles-relaciones-con-otras-disciplinas"></a>

### 11.5.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="11-5-10-siguiente-lectura-recomendada"></a>

### 11.5.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [11.6. Namespaces y ADL](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-6-namespaces-y-adl)

---

<a id="11-6-namespaces-y-adl"></a>

## 11.6. Namespaces y ADL

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Los namespaces organizan nombres y evitan colisiones. La búsqueda de nombres incluye reglas como argument-dependent lookup, relevante para operadores y funciones genéricas.

<a id="11-6-1-idea-intuitiva-y-objetivo"></a>

### 11.6.1. Idea intuitiva y objetivo

Los namespaces organizan nombres y evitan colisiones. La búsqueda de nombres incluye reglas como argument-dependent lookup, relevante para operadores y funciones genéricas.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="11-6-2-conceptos-fundamentales"></a>

### 11.6.2. Conceptos fundamentales

- **namespace.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **qualified name.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **using declaration.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **namespace alias.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **ADL.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="11-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 11.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="11-6-4-ejemplo-minimo"></a>

### 11.6.4. Ejemplo mínimo

```cpp
namespace robotica {
struct Pose {};
void imprimir(const Pose&);
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="11-6-5-codigo-ejemplo-previsto"></a>

### 11.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/11_preprocesador_translation_units_linkage_y_organizacion_fisica/06_namespaces_y_adl.cpp`

El código completo deberá aislar **Namespaces y ADL** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="11-6-6-buenas-practicas"></a>

### 11.6.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="11-6-7-errores-frecuentes"></a>

### 11.6.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="11-6-8-mini-resumen"></a>

### 11.6.8. Mini resumen

- **Qué es:** Namespaces y ADL.
- **Idea central:** Los namespaces organizan nombres y evitan colisiones.
- **Recordatorio:** namespace.
- **Recordatorio:** qualified name.
- **Recordatorio:** using declaration.
- **Recordatorio:** namespace alias.

<a id="11-6-9-conexiones-con-otros-apartados"></a>

### 11.6.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [11.5. Linkage: internal, external y nombres](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-linkage-internal-external-y-nombres) | Es el concepto anterior y aporta el contexto inmediato para **Namespaces y ADL**. |
| [11.7. Separar .hpp y .cpp](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-separar-hpp-y-cpp) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="11-6-10-posibles-relaciones-con-otras-disciplinas"></a>

### 11.6.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="11-6-11-siguiente-lectura-recomendada"></a>

### 11.6.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [11.7. Separar .hpp y .cpp](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-separar-hpp-y-cpp)

---

<a id="11-7-separar-hpp-y-cpp"></a>

## 11.7. Separar .hpp y .cpp

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

La separación clásica mantiene interfaz en headers e implementación en fuentes. No siempre es obligatoria: templates suelen requerir definiciones visibles y algunas clases pequeñas pueden ser header-only.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N11_7["11.7. Separar .hpp y .cpp"]
    N11_7 --> N11_7_1["11.7.1. Idea intuitiva y objetivo"]
    N11_7_1 --> N11_7_2["11.7.2. Conceptos fundamentales"]
    N11_7_2 --> N11_7_3["11.7.3. Cómo interpretar este concepto en C++"]
    N11_7_3 --> N11_7_4["11.7.4. Código ejemplo previsto"]
    N11_7_4 --> N11_7_5["11.7.5. Imágenes y resultado visual previstos"]
    N11_7_5 --> N11_7_6["11.7.6. Buenas prácticas"]
    N11_7_6 --> N11_7_7["11.7.7. Errores frecuentes"]
    N11_7_7 --> N11_7_8["11.7.8. Mini resumen"]
    N11_7_8 --> N11_7_9["11.7.9. Conexiones con otros apartados"]
    N11_7_9 --> N11_7_10["11.7.10. Posibles relaciones con otras disciplinas"]
    N11_7_10 --> N11_7_11["11.7.11. Siguiente lectura recomendada"]
    click N11_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-separar-hpp-y-cpp"
    click N11_7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-1-idea-intuitiva-y-objetivo"
    click N11_7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-2-conceptos-fundamentales"
    click N11_7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-3-como-interpretar-este-concepto-en-cpp"
    click N11_7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-4-codigo-ejemplo-previsto"
    click N11_7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-5-imagenes-y-resultado-visual-previstos"
    click N11_7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-6-buenas-practicas"
    click N11_7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-7-errores-frecuentes"
    click N11_7_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-8-mini-resumen"
    click N11_7_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-9-conexiones-con-otros-apartados"
    click N11_7_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-10-posibles-relaciones-con-otras-disciplinas"
    click N11_7_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-11-siguiente-lectura-recomendada"
```

<a id="11-7-1-idea-intuitiva-y-objetivo"></a>

### 11.7.1. Idea intuitiva y objetivo

La separación clásica mantiene interfaz en headers e implementación en fuentes. No siempre es obligatoria: templates suelen requerir definiciones visibles y algunas clases pequeñas pueden ser header-only.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="11-7-2-conceptos-fundamentales"></a>

### 11.7.2. Conceptos fundamentales

- **public API.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **implementation details.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **forward declarations.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **dependencias.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="11-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 11.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="11-7-4-codigo-ejemplo-previsto"></a>

### 11.7.4. Código ejemplo previsto

**Ruta prevista:** `C++/11_preprocesador_translation_units_linkage_y_organizacion_fisica/07_separar_hpp_y_cpp.cpp`

El código completo deberá aislar **Separar .hpp y .cpp** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="11-7-5-imagenes-y-resultado-visual-previstos"></a>

### 11.7.5. Imágenes y resultado visual previstos

Árbol include/robot/robot.hpp + src/robot.cpp + src/main.cpp.

**Ruta prevista:** `C++/assets/11_preprocesador_translation_units_linkage_y_organizacion_fisica/07_separar_hpp_y_cpp.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="11-7-6-buenas-practicas"></a>

### 11.7.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="11-7-7-errores-frecuentes"></a>

### 11.7.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="11-7-8-mini-resumen"></a>

### 11.7.8. Mini resumen

- **Qué es:** Separar .hpp y .cpp.
- **Idea central:** La separación clásica mantiene interfaz en headers e implementación en fuentes.
- **Recordatorio:** public API.
- **Recordatorio:** implementation details.
- **Recordatorio:** forward declarations.
- **Recordatorio:** dependencias.

<a id="11-7-9-conexiones-con-otros-apartados"></a>

### 11.7.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [11.6. Namespaces y ADL](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-6-namespaces-y-adl) | Es el concepto anterior y aporta el contexto inmediato para **Separar .hpp y .cpp**. |
| [11.8. Bibliotecas estáticas, compartidas y ABI](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-8-bibliotecas-estaticas-compartidas-y-abi) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="11-7-10-posibles-relaciones-con-otras-disciplinas"></a>

### 11.7.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="11-7-11-siguiente-lectura-recomendada"></a>

### 11.7.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [11.8. Bibliotecas estáticas, compartidas y ABI](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-8-bibliotecas-estaticas-compartidas-y-abi)

---

<a id="11-8-bibliotecas-estaticas-compartidas-y-abi"></a>

## 11.8. Bibliotecas estáticas, compartidas y ABI

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

El linker puede incorporar archivos objeto desde bibliotecas estáticas o referenciar bibliotecas compartidas. En interfaces binarias aparecen preocupaciones adicionales de ABI, visibilidad y compatibilidad.

<a id="11-8-1-idea-intuitiva-y-objetivo"></a>

### 11.8.1. Idea intuitiva y objetivo

El linker puede incorporar archivos objeto desde bibliotecas estáticas o referenciar bibliotecas compartidas. En interfaces binarias aparecen preocupaciones adicionales de ABI, visibilidad y compatibilidad.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="11-8-2-conceptos-fundamentales"></a>

### 11.8.2. Conceptos fundamentales

- **archive .a.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **shared object .so.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **link-time.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **runtime loader.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **ABI como contrato externo.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="11-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 11.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="11-8-4-codigo-ejemplo-previsto"></a>

### 11.8.4. Código ejemplo previsto

**Ruta prevista:** `C++/11_preprocesador_translation_units_linkage_y_organizacion_fisica/08_bibliotecas_estaticas_compartidas_y_abi.cpp`

El código completo deberá aislar **Bibliotecas estáticas, compartidas y ABI** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="11-8-5-buenas-practicas"></a>

### 11.8.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="11-8-6-errores-frecuentes"></a>

### 11.8.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="11-8-7-mini-resumen"></a>

### 11.8.7. Mini resumen

- **Qué es:** Bibliotecas estáticas, compartidas y ABI.
- **Idea central:** El linker puede incorporar archivos objeto desde bibliotecas estáticas o referenciar bibliotecas compartidas.
- **Recordatorio:** archive .a.
- **Recordatorio:** shared object .so.
- **Recordatorio:** link-time.
- **Recordatorio:** runtime loader.

<a id="11-8-8-conexiones-con-otros-apartados"></a>

### 11.8.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [11.7. Separar .hpp y .cpp](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-separar-hpp-y-cpp) | Es el concepto anterior y aporta el contexto inmediato para **Bibliotecas estáticas, compartidas y ABI**. |
| [11.9. Modules C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-modules-cpp20) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="11-8-9-posibles-relaciones-con-otras-disciplinas"></a>

### 11.8.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="11-8-10-siguiente-lectura-recomendada"></a>

### 11.8.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [11.9. Modules C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-modules-cpp20)

---

<a id="11-9-modules-cpp20"></a>

## 11.9. Modules C++20

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Los modules ofrecen un modelo alternativo a la inclusión textual de headers. Son parte de C++20, pero su integración práctica depende del toolchain y build system, por lo que se enseñan después de dominar translation units tradicionales.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N11_9["11.9. Modules C++20"]
    N11_9 --> N11_9_1["11.9.1. Idea intuitiva y objetivo"]
    N11_9_1 --> N11_9_2["11.9.2. Conceptos fundamentales"]
    N11_9_2 --> N11_9_3["11.9.3. Cómo interpretar este concepto en C++"]
    N11_9_3 --> N11_9_4["11.9.4. Ejemplo mínimo"]
    N11_9_4 --> N11_9_5["11.9.5. Código ejemplo previsto"]
    N11_9_5 --> N11_9_6["11.9.6. Imágenes y resultado visual previstos"]
    N11_9_6 --> N11_9_7["11.9.7. Buenas prácticas"]
    N11_9_7 --> N11_9_8["11.9.8. Errores frecuentes"]
    N11_9_8 --> N11_9_9["11.9.9. Mini resumen"]
    N11_9_9 --> N11_9_10["11.9.10. Conexiones con otros apartados"]
    N11_9_10 --> N11_9_11["11.9.11. Posibles relaciones con otras disciplinas"]
    N11_9_11 --> N11_9_12["11.9.12. Siguiente lectura recomendada"]
    click N11_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-modules-cpp20"
    click N11_9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-1-idea-intuitiva-y-objetivo"
    click N11_9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-2-conceptos-fundamentales"
    click N11_9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-3-como-interpretar-este-concepto-en-cpp"
    click N11_9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-4-ejemplo-minimo"
    click N11_9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-5-codigo-ejemplo-previsto"
    click N11_9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-6-imagenes-y-resultado-visual-previstos"
    click N11_9_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-7-buenas-practicas"
    click N11_9_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-8-errores-frecuentes"
    click N11_9_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-9-mini-resumen"
    click N11_9_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-10-conexiones-con-otros-apartados"
    click N11_9_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-11-posibles-relaciones-con-otras-disciplinas"
    click N11_9_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-12-siguiente-lectura-recomendada"
```

<a id="11-9-1-idea-intuitiva-y-objetivo"></a>

### 11.9.1. Idea intuitiva y objetivo

Los modules ofrecen un modelo alternativo a la inclusión textual de headers. Son parte de C++20, pero su integración práctica depende del toolchain y build system, por lo que se enseñan después de dominar translation units tradicionales.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="11-9-2-conceptos-fundamentales"></a>

### 11.9.2. Conceptos fundamentales

- **module interface unit.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **export.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **import.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **BMI/artefactos de compilador.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **diferencia con #include.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="11-9-3-como-interpretar-este-concepto-en-cpp"></a>

### 11.9.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="11-9-4-ejemplo-minimo"></a>

### 11.9.4. Ejemplo mínimo

```cpp
export module geometria;

export double cuadrado(double x) { return x * x; }
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="11-9-5-codigo-ejemplo-previsto"></a>

### 11.9.5. Código ejemplo previsto

**Ruta prevista:** `C++/11_preprocesador_translation_units_linkage_y_organizacion_fisica/09_modules_cpp20.cpp`

El código completo deberá aislar **Modules C++20** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="11-9-6-imagenes-y-resultado-visual-previstos"></a>

### 11.9.6. Imágenes y resultado visual previstos

Comparación conceptual include textual frente a import de module.

**Ruta prevista:** `C++/assets/11_preprocesador_translation_units_linkage_y_organizacion_fisica/09_modules_cpp20.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="11-9-7-buenas-practicas"></a>

### 11.9.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="11-9-8-errores-frecuentes"></a>

### 11.9.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="11-9-9-mini-resumen"></a>

### 11.9.9. Mini resumen

- **Qué es:** Modules C++20.
- **Idea central:** Los modules ofrecen un modelo alternativo a la inclusión textual de headers.
- **Recordatorio:** module interface unit.
- **Recordatorio:** export.
- **Recordatorio:** import.
- **Recordatorio:** BMI/artefactos de compilador.

<a id="11-9-10-conexiones-con-otros-apartados"></a>

### 11.9.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [11.8. Bibliotecas estáticas, compartidas y ABI](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-8-bibliotecas-estaticas-compartidas-y-abi) | Es el concepto anterior y aporta el contexto inmediato para **Modules C++20**. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="11-9-11-posibles-relaciones-con-otras-disciplinas"></a>

### 11.9.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="11-9-12-siguiente-lectura-recomendada"></a>

### 11.9.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [12. Errores, excepciones, contratos y comportamiento indefinido](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-errores-excepciones-contratos-y-comportamiento-indefinido)

---

## 🧠 Qué deberías saber después del apartado 11

- [ ] Puedo explicar **11.1. Preprocesador y directivas** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **11.2. Headers, include guards y pragma once** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **11.3. Translation units** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **11.4. Declaración, definición y ODR** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **11.5. Linkage: internal, external y nombres** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **11.6. Namespaces y ADL** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **11.7. Separar .hpp y .cpp** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **11.8. Bibliotecas estáticas, compartidas y ABI** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **11.9. Modules C++20** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#11-preprocesador-translation-units-linkage-y-organizacion-fisica)

---

<a id="12-errores-excepciones-contratos-y-comportamiento-indefinido"></a>

# 12. Errores, excepciones, contratos y comportamiento indefinido

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Errores, excepciones, contratos y comportamiento indefinido**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Exceptions](https://en.cppreference.com/w/cpp/language/exceptions) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Errores, excepciones, contratos y comportamiento indefinido**.
- [cppreference — Undefined behavior](https://en.cppreference.com/w/cpp/language/ub) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Errores, excepciones, contratos y comportamiento indefinido**.
- [Clang — UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) — Documentación de Clang/LLVM para sanitizers, análisis, diagnóstico y herramientas del ecosistema C++.

Un programa robusto no solo produce resultados correctos en el camino feliz. Debe distinguir fallos de compilación, errores recuperables, violaciones de precondiciones y comportamientos que el estándar no define.

Este bloque agrupa los conceptos **12.1–12.7**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["12. Errores, excepciones, contratos y comportamiento indefinido"]
    MAIN --> T1["12.1. Errores de compilación, linker, runtime y lógica"]
    MAIN --> T2["12.2. Excepciones: throw, try y catch"]
    MAIN --> T3["12.3. noexcept y destructores"]
    MAIN --> T4["12.4. Errores esperables: optional, códigos y tipos de resultado"]
    MAIN --> T5["12.5. assert y precondiciones internas"]
    MAIN --> T6["12.6. Undefined, unspecified e implementation-defined"]
    MAIN --> T7["12.7. Errores de memoria y sanitizers como conexión"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-errores-excepciones-contratos-y-comportamiento-indefinido" "Ir al apartado 12"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-errores-de-compilacion-linker-runtime-y-logica" "Ir a 12.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-2-excepciones-throw-try-y-catch" "Ir a 12.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-noexcept-y-destructores" "Ir a 12.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-4-errores-esperables-optional-codigos-y-tipos-de-resultado" "Ir a 12.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-5-assert-y-precondiciones-internas" "Ir a 12.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-undefined-unspecified-e-implementation-defined" "Ir a 12.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-errores-de-memoria-y-sanitizers-como-conexion" "Ir a 12.7"
```

<a id="12-1-errores-de-compilacion-linker-runtime-y-logica"></a>

## 12.1. Errores de compilación, linker, runtime y lógica

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Clasificar el fallo orienta la herramienta correcta. El compilador diagnostica sintaxis/tipos; el linker símbolos; sanitizers y debugger ayudan en runtime; los tests detectan muchas desviaciones lógicas.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N12_1["12.1. Errores de compilación, linker, runtime y lógica"]
    N12_1 --> N12_1_1["12.1.1. Idea intuitiva y objetivo"]
    N12_1_1 --> N12_1_2["12.1.2. Conceptos fundamentales"]
    N12_1_2 --> N12_1_3["12.1.3. Cómo interpretar este concepto en C++"]
    N12_1_3 --> N12_1_4["12.1.4. Código ejemplo previsto"]
    N12_1_4 --> N12_1_5["12.1.5. Imágenes y resultado visual previstos"]
    N12_1_5 --> N12_1_6["12.1.6. Buenas prácticas"]
    N12_1_6 --> N12_1_7["12.1.7. Errores frecuentes"]
    N12_1_7 --> N12_1_8["12.1.8. Mini resumen"]
    N12_1_8 --> N12_1_9["12.1.9. Conexiones con otros apartados"]
    N12_1_9 --> N12_1_10["12.1.10. Posibles relaciones con otras disciplinas"]
    N12_1_10 --> N12_1_11["12.1.11. Siguiente lectura recomendada"]
    click N12_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-errores-de-compilacion-linker-runtime-y-logica"
    click N12_1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-1-idea-intuitiva-y-objetivo"
    click N12_1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-2-conceptos-fundamentales"
    click N12_1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-3-como-interpretar-este-concepto-en-cpp"
    click N12_1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-4-codigo-ejemplo-previsto"
    click N12_1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-5-imagenes-y-resultado-visual-previstos"
    click N12_1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-6-buenas-practicas"
    click N12_1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-7-errores-frecuentes"
    click N12_1_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-8-mini-resumen"
    click N12_1_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-9-conexiones-con-otros-apartados"
    click N12_1_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-10-posibles-relaciones-con-otras-disciplinas"
    click N12_1_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-11-siguiente-lectura-recomendada"
```

<a id="12-1-1-idea-intuitiva-y-objetivo"></a>

### 12.1.1. Idea intuitiva y objetivo

Clasificar el fallo orienta la herramienta correcta. El compilador diagnostica sintaxis/tipos; el linker símbolos; sanitizers y debugger ayudan en runtime; los tests detectan muchas desviaciones lógicas.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="12-1-2-conceptos-fundamentales"></a>

### 12.1.2. Conceptos fundamentales

- **compile-time.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **link-time.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **runtime.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **logical error.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="12-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 12.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="12-1-4-codigo-ejemplo-previsto"></a>

### 12.1.4. Código ejemplo previsto

**Ruta prevista:** `C++/12_errores_excepciones_contratos_y_comportamiento_indefinido/01_errores_de_compilacion_linker_runtime_y_logica.cpp`

El código completo deberá aislar **Errores de compilación, linker, runtime y lógica** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="12-1-5-imagenes-y-resultado-visual-previstos"></a>

### 12.1.5. Imágenes y resultado visual previstos

Árbol diagnóstico según fase del fallo.

**Ruta prevista:** `C++/assets/12_errores_excepciones_contratos_y_comportamiento_indefinido/01_errores_de_compilacion_linker_runtime_y_logica.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="12-1-6-buenas-practicas"></a>

### 12.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="12-1-7-errores-frecuentes"></a>

### 12.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="12-1-8-mini-resumen"></a>

### 12.1.8. Mini resumen

- **Qué es:** Errores de compilación, linker, runtime y lógica.
- **Idea central:** Clasificar el fallo orienta la herramienta correcta.
- **Recordatorio:** compile-time.
- **Recordatorio:** link-time.
- **Recordatorio:** runtime.
- **Recordatorio:** logical error.

<a id="12-1-9-conexiones-con-otros-apartados"></a>

### 12.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [12.2. Excepciones: throw, try y catch](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-2-excepciones-throw-try-y-catch) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="12-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 12.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="12-1-11-siguiente-lectura-recomendada"></a>

### 12.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [12.2. Excepciones: throw, try y catch](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-2-excepciones-throw-try-y-catch)

---

<a id="12-2-excepciones-throw-try-y-catch"></a>

## 12.2. Excepciones: throw, try y catch

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Una excepción transfiere control hasta un handler compatible y destruye correctamente objetos automáticos durante stack unwinding. Debe representar fallos excepcionales del contrato elegido, no flujo normal arbitrario.

<a id="12-2-1-idea-intuitiva-y-objetivo"></a>

### 12.2.1. Idea intuitiva y objetivo

Una excepción transfiere control hasta un handler compatible y destruye correctamente objetos automáticos durante stack unwinding. Debe representar fallos excepcionales del contrato elegido, no flujo normal arbitrario.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="12-2-2-conceptos-fundamentales"></a>

### 12.2.2. Conceptos fundamentales

- **throw.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **try/catch.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **stack unwinding.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **catch por const reference.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **jerarquía std::exception.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="12-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 12.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="12-2-4-ejemplo-minimo"></a>

### 12.2.4. Ejemplo mínimo

```cpp
try {
    cargar_configuracion();
} catch (const std::exception& e) {
    std::cerr << e.what() << "\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="12-2-5-codigo-ejemplo-previsto"></a>

### 12.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/12_errores_excepciones_contratos_y_comportamiento_indefinido/02_excepciones_throw_try_y_catch.cpp`

El código completo deberá aislar **Excepciones: throw, try y catch** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="12-2-6-buenas-practicas"></a>

### 12.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="12-2-7-errores-frecuentes"></a>

### 12.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="12-2-8-mini-resumen"></a>

### 12.2.8. Mini resumen

- **Qué es:** Excepciones: throw, try y catch.
- **Idea central:** Una excepción transfiere control hasta un handler compatible y destruye correctamente objetos automáticos durante stack unwinding.
- **Recordatorio:** throw.
- **Recordatorio:** try/catch.
- **Recordatorio:** stack unwinding.
- **Recordatorio:** catch por const reference.

<a id="12-2-9-conexiones-con-otros-apartados"></a>

### 12.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [12.1. Errores de compilación, linker, runtime y lógica](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-errores-de-compilacion-linker-runtime-y-logica) | Es el concepto anterior y aporta el contexto inmediato para **Excepciones: throw, try y catch**. |
| [12.3. noexcept y destructores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-noexcept-y-destructores) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="12-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 12.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="12-2-11-siguiente-lectura-recomendada"></a>

### 12.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [12.3. noexcept y destructores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-noexcept-y-destructores)

---

<a id="12-3-noexcept-y-destructores"></a>

## 12.3. noexcept y destructores

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

noexcept forma parte del contrato de una función. También influye en decisiones de la biblioteca estándar, por ejemplo al elegir mover o copiar elementos durante ciertas realocaciones.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N12_3["12.3. noexcept y destructores"]
    N12_3 --> N12_3_1["12.3.1. Idea intuitiva y objetivo"]
    N12_3_1 --> N12_3_2["12.3.2. Conceptos fundamentales"]
    N12_3_2 --> N12_3_3["12.3.3. Cómo interpretar este concepto en C++"]
    N12_3_3 --> N12_3_4["12.3.4. Ejemplo mínimo"]
    N12_3_4 --> N12_3_5["12.3.5. Código ejemplo previsto"]
    N12_3_5 --> N12_3_6["12.3.6. Buenas prácticas"]
    N12_3_6 --> N12_3_7["12.3.7. Errores frecuentes"]
    N12_3_7 --> N12_3_8["12.3.8. Mini resumen"]
    N12_3_8 --> N12_3_9["12.3.9. Conexiones con otros apartados"]
    N12_3_9 --> N12_3_10["12.3.10. Posibles relaciones con otras disciplinas"]
    N12_3_10 --> N12_3_11["12.3.11. Siguiente lectura recomendada"]
    click N12_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-noexcept-y-destructores"
    click N12_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-1-idea-intuitiva-y-objetivo"
    click N12_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-2-conceptos-fundamentales"
    click N12_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-3-como-interpretar-este-concepto-en-cpp"
    click N12_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-4-ejemplo-minimo"
    click N12_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-5-codigo-ejemplo-previsto"
    click N12_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-6-buenas-practicas"
    click N12_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-7-errores-frecuentes"
    click N12_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-8-mini-resumen"
    click N12_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-9-conexiones-con-otros-apartados"
    click N12_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-10-posibles-relaciones-con-otras-disciplinas"
    click N12_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-11-siguiente-lectura-recomendada"
```

<a id="12-3-1-idea-intuitiva-y-objetivo"></a>

### 12.3.1. Idea intuitiva y objetivo

noexcept forma parte del contrato de una función. También influye en decisiones de la biblioteca estándar, por ejemplo al elegir mover o copiar elementos durante ciertas realocaciones.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="12-3-2-conceptos-fundamentales"></a>

### 12.3.2. Conceptos fundamentales

- **noexcept specifier.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **noexcept operator.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **destructores no lanzadores.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **move noexcept.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="12-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 12.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="12-3-4-ejemplo-minimo"></a>

### 12.3.4. Ejemplo mínimo

```cpp
Robot(Robot&&) noexcept = default;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="12-3-5-codigo-ejemplo-previsto"></a>

### 12.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/12_errores_excepciones_contratos_y_comportamiento_indefinido/03_noexcept_y_destructores.cpp`

El código completo deberá aislar **noexcept y destructores** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="12-3-6-buenas-practicas"></a>

### 12.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="12-3-7-errores-frecuentes"></a>

### 12.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="12-3-8-mini-resumen"></a>

### 12.3.8. Mini resumen

- **Qué es:** noexcept y destructores.
- **Idea central:** noexcept forma parte del contrato de una función.
- **Recordatorio:** noexcept specifier.
- **Recordatorio:** noexcept operator.
- **Recordatorio:** destructores no lanzadores.
- **Recordatorio:** move noexcept.

<a id="12-3-9-conexiones-con-otros-apartados"></a>

### 12.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [12.2. Excepciones: throw, try y catch](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-2-excepciones-throw-try-y-catch) | Es el concepto anterior y aporta el contexto inmediato para **noexcept y destructores**. |
| [12.4. Errores esperables: optional, códigos y tipos de resultado](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-4-errores-esperables-optional-codigos-y-tipos-de-resultado) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="12-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 12.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="12-3-11-siguiente-lectura-recomendada"></a>

### 12.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [12.4. Errores esperables: optional, códigos y tipos de resultado](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-4-errores-esperables-optional-codigos-y-tipos-de-resultado)

---

<a id="12-4-errores-esperables-optional-codigos-y-tipos-de-resultado"></a>

## 12.4. Errores esperables: optional, códigos y tipos de resultado

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

No todo fallo necesita excepción. Ausencia esperable puede expresarse con optional; APIs del sistema pueden usar error_code; un tipo resultado propio puede transportar valor o error. std::expected pertenece a un estándar posterior a C++20 y se presenta como evolución.

<a id="12-4-1-idea-intuitiva-y-objetivo"></a>

### 12.4.1. Idea intuitiva y objetivo

No todo fallo necesita excepción. Ausencia esperable puede expresarse con optional; APIs del sistema pueden usar error_code; un tipo resultado propio puede transportar valor o error. std::expected pertenece a un estándar posterior a C++20 y se presenta como evolución.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="12-4-2-conceptos-fundamentales"></a>

### 12.4.2. Conceptos fundamentales

- **optional.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::error_code.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **result types.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **expected como referencia posterior.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="12-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 12.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="12-4-4-codigo-ejemplo-previsto"></a>

### 12.4.4. Código ejemplo previsto

**Ruta prevista:** `C++/12_errores_excepciones_contratos_y_comportamiento_indefinido/04_errores_esperables_optional_codigos_y_tipos_de_resultado.cpp`

El código completo deberá aislar **Errores esperables: optional, códigos y tipos de resultado** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="12-4-5-buenas-practicas"></a>

### 12.4.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="12-4-6-errores-frecuentes"></a>

### 12.4.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="12-4-7-mini-resumen"></a>

### 12.4.7. Mini resumen

- **Qué es:** Errores esperables: optional, códigos y tipos de resultado.
- **Idea central:** No todo fallo necesita excepción.
- **Recordatorio:** optional.
- **Recordatorio:** std::error_code.
- **Recordatorio:** result types.
- **Recordatorio:** expected como referencia posterior.

<a id="12-4-8-conexiones-con-otros-apartados"></a>

### 12.4.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [12.3. noexcept y destructores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-noexcept-y-destructores) | Es el concepto anterior y aporta el contexto inmediato para **Errores esperables: optional, códigos y tipos de resultado**. |
| [12.5. assert y precondiciones internas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-5-assert-y-precondiciones-internas) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="12-4-9-posibles-relaciones-con-otras-disciplinas"></a>

### 12.4.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="12-4-10-siguiente-lectura-recomendada"></a>

### 12.4.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [12.5. assert y precondiciones internas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-5-assert-y-precondiciones-internas)

---

<a id="12-5-assert-y-precondiciones-internas"></a>

## 12.5. assert y precondiciones internas

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

assert documenta y verifica supuestos internos en builds donde está activo. No debe usarse para validar entrada externa que necesita gestión de error en producción.

<a id="12-5-1-idea-intuitiva-y-objetivo"></a>

### 12.5.1. Idea intuitiva y objetivo

assert documenta y verifica supuestos internos en builds donde está activo. No debe usarse para validar entrada externa que necesita gestión de error en producción.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="12-5-2-conceptos-fundamentales"></a>

### 12.5.2. Conceptos fundamentales

- **cassert.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **NDEBUG.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **precondition.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **invariant.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="12-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 12.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="12-5-4-ejemplo-minimo"></a>

### 12.5.4. Ejemplo mínimo

```cpp
assert(indice < datos.size());
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="12-5-5-codigo-ejemplo-previsto"></a>

### 12.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/12_errores_excepciones_contratos_y_comportamiento_indefinido/05_assert_y_precondiciones_internas.cpp`

El código completo deberá aislar **assert y precondiciones internas** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="12-5-6-buenas-practicas"></a>

### 12.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="12-5-7-errores-frecuentes"></a>

### 12.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="12-5-8-mini-resumen"></a>

### 12.5.8. Mini resumen

- **Qué es:** assert y precondiciones internas.
- **Idea central:** assert documenta y verifica supuestos internos en builds donde está activo.
- **Recordatorio:** cassert.
- **Recordatorio:** NDEBUG.
- **Recordatorio:** precondition.
- **Recordatorio:** invariant.

<a id="12-5-9-conexiones-con-otros-apartados"></a>

### 12.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [12.4. Errores esperables: optional, códigos y tipos de resultado](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-4-errores-esperables-optional-codigos-y-tipos-de-resultado) | Es el concepto anterior y aporta el contexto inmediato para **assert y precondiciones internas**. |
| [12.6. Undefined, unspecified e implementation-defined](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-undefined-unspecified-e-implementation-defined) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="12-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 12.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="12-5-11-siguiente-lectura-recomendada"></a>

### 12.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [12.6. Undefined, unspecified e implementation-defined](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-undefined-unspecified-e-implementation-defined)

---

<a id="12-6-undefined-unspecified-e-implementation-defined"></a>

## 12.6. Undefined, unspecified e implementation-defined

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Estas categorías no son sinónimas. El comportamiento indefinido no impone requisitos al programa; unspecified ofrece un conjunto de posibilidades; implementation-defined exige que la implementación documente su elección.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N12_6["12.6. Undefined, unspecified e implementation-defined"]
    N12_6 --> N12_6_1["12.6.1. Idea intuitiva y objetivo"]
    N12_6_1 --> N12_6_2["12.6.2. Conceptos fundamentales"]
    N12_6_2 --> N12_6_3["12.6.3. Cómo interpretar este concepto en C++"]
    N12_6_3 --> N12_6_4["12.6.4. Código ejemplo previsto"]
    N12_6_4 --> N12_6_5["12.6.5. Imágenes y resultado visual previstos"]
    N12_6_5 --> N12_6_6["12.6.6. Buenas prácticas"]
    N12_6_6 --> N12_6_7["12.6.7. Errores frecuentes"]
    N12_6_7 --> N12_6_8["12.6.8. Mini resumen"]
    N12_6_8 --> N12_6_9["12.6.9. Conexiones con otros apartados"]
    N12_6_9 --> N12_6_10["12.6.10. Posibles relaciones con otras disciplinas"]
    N12_6_10 --> N12_6_11["12.6.11. Siguiente lectura recomendada"]
    click N12_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-undefined-unspecified-e-implementation-defined"
    click N12_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-1-idea-intuitiva-y-objetivo"
    click N12_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-2-conceptos-fundamentales"
    click N12_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-3-como-interpretar-este-concepto-en-cpp"
    click N12_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-4-codigo-ejemplo-previsto"
    click N12_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-5-imagenes-y-resultado-visual-previstos"
    click N12_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-6-buenas-practicas"
    click N12_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-7-errores-frecuentes"
    click N12_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-8-mini-resumen"
    click N12_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-9-conexiones-con-otros-apartados"
    click N12_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-10-posibles-relaciones-con-otras-disciplinas"
    click N12_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-11-siguiente-lectura-recomendada"
```

<a id="12-6-1-idea-intuitiva-y-objetivo"></a>

### 12.6.1. Idea intuitiva y objetivo

Estas categorías no son sinónimas. El comportamiento indefinido no impone requisitos al programa; unspecified ofrece un conjunto de posibilidades; implementation-defined exige que la implementación documente su elección.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="12-6-2-conceptos-fundamentales"></a>

### 12.6.2. Conceptos fundamentales

- **undefined behavior.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **unspecified behavior.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **implementation-defined behavior.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **portabilidad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="12-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 12.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="12-6-4-codigo-ejemplo-previsto"></a>

### 12.6.4. Código ejemplo previsto

**Ruta prevista:** `C++/12_errores_excepciones_contratos_y_comportamiento_indefinido/06_undefined_unspecified_e_implementation_defined.cpp`

El código completo deberá aislar **Undefined, unspecified e implementation-defined** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="12-6-5-imagenes-y-resultado-visual-previstos"></a>

### 12.6.5. Imágenes y resultado visual previstos

Tabla comparativa de las tres categorías.

**Ruta prevista:** `C++/assets/12_errores_excepciones_contratos_y_comportamiento_indefinido/06_undefined_unspecified_e_implementation_defined.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="12-6-6-buenas-practicas"></a>

### 12.6.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="12-6-7-errores-frecuentes"></a>

### 12.6.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="12-6-8-mini-resumen"></a>

### 12.6.8. Mini resumen

- **Qué es:** Undefined, unspecified e implementation-defined.
- **Idea central:** Estas categorías no son sinónimas.
- **Recordatorio:** undefined behavior.
- **Recordatorio:** unspecified behavior.
- **Recordatorio:** implementation-defined behavior.
- **Recordatorio:** portabilidad.

<a id="12-6-9-conexiones-con-otros-apartados"></a>

### 12.6.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [12.5. assert y precondiciones internas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-5-assert-y-precondiciones-internas) | Es el concepto anterior y aporta el contexto inmediato para **Undefined, unspecified e implementation-defined**. |
| [12.7. Errores de memoria y sanitizers como conexión](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-errores-de-memoria-y-sanitizers-como-conexion) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="12-6-10-posibles-relaciones-con-otras-disciplinas"></a>

### 12.6.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="12-6-11-siguiente-lectura-recomendada"></a>

### 12.6.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [12.7. Errores de memoria y sanitizers como conexión](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-errores-de-memoria-y-sanitizers-como-conexion)

---

<a id="12-7-errores-de-memoria-y-sanitizers-como-conexion"></a>

## 12.7. Errores de memoria y sanitizers como conexión

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Out-of-bounds, use-after-free, null dereference o ciertas operaciones aritméticas pueden detectarse durante pruebas mediante sanitizers. Las herramientas se desarrollan más adelante, pero aquí se explica qué clase de error buscan.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N12_7["12.7. Errores de memoria y sanitizers como conexión"]
    N12_7 --> N12_7_1["12.7.1. Idea intuitiva y objetivo"]
    N12_7_1 --> N12_7_2["12.7.2. Conceptos fundamentales"]
    N12_7_2 --> N12_7_3["12.7.3. Cómo interpretar este concepto en C++"]
    N12_7_3 --> N12_7_4["12.7.4. Ejemplo mínimo"]
    N12_7_4 --> N12_7_5["12.7.5. Código ejemplo previsto"]
    N12_7_5 --> N12_7_6["12.7.6. Vídeo previsto"]
    N12_7_6 --> N12_7_7["12.7.7. Buenas prácticas"]
    N12_7_7 --> N12_7_8["12.7.8. Errores frecuentes"]
    N12_7_8 --> N12_7_9["12.7.9. Mini resumen"]
    N12_7_9 --> N12_7_10["12.7.10. Conexiones con otros apartados"]
    N12_7_10 --> N12_7_11["12.7.11. Posibles relaciones con otras disciplinas"]
    N12_7_11 --> N12_7_12["12.7.12. Siguiente lectura recomendada"]
    click N12_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-errores-de-memoria-y-sanitizers-como-conexion"
    click N12_7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-1-idea-intuitiva-y-objetivo"
    click N12_7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-2-conceptos-fundamentales"
    click N12_7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-3-como-interpretar-este-concepto-en-cpp"
    click N12_7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-4-ejemplo-minimo"
    click N12_7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-5-codigo-ejemplo-previsto"
    click N12_7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-6-video-previsto"
    click N12_7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-7-buenas-practicas"
    click N12_7_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-8-errores-frecuentes"
    click N12_7_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-9-mini-resumen"
    click N12_7_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-10-conexiones-con-otros-apartados"
    click N12_7_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-11-posibles-relaciones-con-otras-disciplinas"
    click N12_7_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-12-siguiente-lectura-recomendada"
```

<a id="12-7-1-idea-intuitiva-y-objetivo"></a>

### 12.7.1. Idea intuitiva y objetivo

Out-of-bounds, use-after-free, null dereference o ciertas operaciones aritméticas pueden detectarse durante pruebas mediante sanitizers. Las herramientas se desarrollan más adelante, pero aquí se explica qué clase de error buscan.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="12-7-2-conceptos-fundamentales"></a>

### 12.7.2. Conceptos fundamentales

- **ASan.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **UBSan.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **diagnósticos en runtime.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **reproducibilidad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="12-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 12.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="12-7-4-ejemplo-minimo"></a>

### 12.7.4. Ejemplo mínimo

```bash
g++ -std=c++20 -g -fsanitize=address,undefined demo.cpp -o demo
```

<a id="12-7-5-codigo-ejemplo-previsto"></a>

### 12.7.5. Código ejemplo previsto

**Ruta prevista:** `C++/12_errores_excepciones_contratos_y_comportamiento_indefinido/07_errores_de_memoria_y_sanitizers_como_conexion.cpp`

El código completo deberá aislar **Errores de memoria y sanitizers como conexión** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="12-7-6-video-previsto"></a>

### 12.7.6. Vídeo previsto

Vídeo propio provocando intencionadamente un acceso fuera de rango en una demo aislada y leyendo el informe del sanitizer.

**Ruta prevista:** `C++/assets/12_errores_excepciones_contratos_y_comportamiento_indefinido/07_errores_de_memoria_y_sanitizers_como_conexion.mp4`

El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="12-7-7-buenas-practicas"></a>

### 12.7.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="12-7-8-errores-frecuentes"></a>

### 12.7.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="12-7-9-mini-resumen"></a>

### 12.7.9. Mini resumen

- **Qué es:** Errores de memoria y sanitizers como conexión.
- **Idea central:** Out-of-bounds, use-after-free, null dereference o ciertas operaciones aritméticas pueden detectarse durante pruebas mediante sanitizers.
- **Recordatorio:** ASan.
- **Recordatorio:** UBSan.
- **Recordatorio:** diagnósticos en runtime.
- **Recordatorio:** reproducibilidad.

<a id="12-7-10-conexiones-con-otros-apartados"></a>

### 12.7.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [12.6. Undefined, unspecified e implementation-defined](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-undefined-unspecified-e-implementation-defined) | Es el concepto anterior y aporta el contexto inmediato para **Errores de memoria y sanitizers como conexión**. |
| [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa) | Conecta este concepto con **Debugging, sanitizers, análisis estático y testing**, donde la misma base se utiliza desde otra perspectiva. |

<a id="12-7-11-posibles-relaciones-con-otras-disciplinas"></a>

### 12.7.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="12-7-12-siguiente-lectura-recomendada"></a>

### 12.7.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13. Modelo avanzado del lenguaje y C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-modelo-avanzado-del-lenguaje-y-cpp20)

---

## 🧠 Qué deberías saber después del apartado 12

- [ ] Puedo explicar **12.1. Errores de compilación, linker, runtime y lógica** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **12.2. Excepciones: throw, try y catch** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **12.3. noexcept y destructores** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **12.4. Errores esperables: optional, códigos y tipos de resultado** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **12.5. assert y precondiciones internas** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **12.6. Undefined, unspecified e implementation-defined** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **12.7. Errores de memoria y sanitizers como conexión** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#12-errores-excepciones-contratos-y-comportamiento-indefinido)
---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [C++ (7) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7))

La siguiente página continúa con:

- **13. Modelo avanzado del lenguaje y C++20**
- **13.1. lvalue, xvalue, prvalue y glvalue**

> **Siguiente lectura recomendada:**  
> [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue)

---

[⬆️ Volver al índice de esta página](#indice-pagina-6)  
[⬅️ Volver a la página anterior](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5))  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
