<a id="inicio-pagina-7"></a>

# C++ (7)

> Continuación de la hoja **C++**. Esta página contiene los apartados **13 a 13**.

## ⬅️ Páginas anteriores

- [Volver a la página 1 de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Volver a C++ (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6))

## ➡️ Página siguiente

- [Ir a C++ (8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8))

---

<a id="indice-pagina-7"></a>

## 📑 Índice de esta página

13. **[Modelo avanzado del lenguaje y C++20](#13-modelo-avanzado-del-lenguaje-y-cpp20)**
   - [13.1. lvalue, xvalue, prvalue y glvalue](#13-1-lvalue-xvalue-prvalue-y-glvalue)
   - [13.2. Rvalue references y reference collapsing](#13-2-rvalue-references-y-reference-collapsing)
   - [13.3. std::move, std::forward y perfect forwarding](#13-3-std-move-std-forward-y-perfect-forwarding)
   - [13.4. Temporales, lifetime extension y dangling](#13-4-temporales-lifetime-extension-y-dangling)
   - [13.5. Copy elision y RVO](#13-5-copy-elision-y-rvo)
   - [13.6. Object representation, padding y alineamiento](#13-6-object-representation-padding-y-alineamiento)
   - [13.7. Aliasing, reinterpret_cast y acceso a bytes](#13-7-aliasing-reinterpret-cast-y-acceso-a-bytes)
   - [13.8. Placement new y gestión manual de lifetime](#13-8-placement-new-y-gestion-manual-de-lifetime)
   - [13.9. constexpr avanzada y programación en compilación](#13-9-constexpr-avanzada-y-programacion-en-compilacion)
   - [13.10. Coroutines C++20](#13-10-coroutines-cpp20)
   - [13.11. Attributes y metainformación del compilador](#13-11-attributes-y-metainformacion-del-compilador)
   - [13.12. Spaceship operator <=> y comparaciones](#13-12-spaceship-operator-y-comparaciones)
   - [13.13. User-defined literals](#13-13-user-defined-literals)
   - [13.14. Unions, bit-fields, endianness y representación](#13-14-unions-bit-fields-endianness-y-representacion)
   - [13.15. Allocators, std::pmr y estrategias de memoria](#13-15-allocators-std-pmr-y-estrategias-de-memoria)
   - [13.16. volatile y acceso a hardware: qué garantiza y qué no](#13-16-volatile-y-acceso-a-hardware-que-garantiza-y-que-no)

---

<a id="13-modelo-avanzado-del-lenguaje-y-cpp20"></a>

# 13. Modelo avanzado del lenguaje y C++20

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Modelo avanzado del lenguaje y C++20**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Value categories](https://en.cppreference.com/w/cpp/language/value_category) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Modelo avanzado del lenguaje y C++20**.
- [cppreference — Constant expressions](https://en.cppreference.com/w/cpp/language/constant_expression) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Modelo avanzado del lenguaje y C++20**.
- [cppreference — Coroutines](https://en.cppreference.com/w/cpp/language/coroutines) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Modelo avanzado del lenguaje y C++20**.
- [cppreference — Object](https://en.cppreference.com/w/cpp/language/object) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Modelo avanzado del lenguaje y C++20**.

Este bloque reúne conceptos que separan el uso competente de C++ de una comprensión profunda de sus reglas: categorías de valor, temporales, forwarding, representación de objetos, evaluación constante y coroutines.

Este bloque agrupa los conceptos **13.1–13.16**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["13. Modelo avanzado del lenguaje y C++20"]
    MAIN --> T1["13.1. lvalue, xvalue, prvalue y glvalue"]
    MAIN --> T2["13.2. Rvalue references y reference collapsing"]
    MAIN --> T3["13.3. std::move, std::forward y perfect forwarding"]
    MAIN --> T4["13.4. Temporales, lifetime extension y dangling"]
    MAIN --> T5["13.5. Copy elision y RVO"]
    MAIN --> T6["13.6. Object representation, padding y alineamiento"]
    MAIN --> T7["13.7. Aliasing, reinterpret_cast y acceso a bytes"]
    MAIN --> T8["13.8. Placement new y gestión manual de lifetime"]
    MAIN --> T9["13.9. constexpr avanzada y programación en compilación"]
    MAIN --> T10["13.10. Coroutines C++20"]
    MAIN --> T11["13.11. Attributes y metainformación del compilador"]
    MAIN --> T12["13.12. Spaceship operator &lt;=&gt; y comparaciones"]
    MAIN --> T13["13.13. User-defined literals"]
    MAIN --> T14["13.14. Unions, bit-fields, endianness y representación"]
    MAIN --> T15["13.15. Allocators, std::pmr y estrategias de memoria"]
    MAIN --> T16["13.16. volatile y acceso a hardware: qué garantiza y qué no"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-modelo-avanzado-del-lenguaje-y-cpp20" "Ir al apartado 13"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue" "Ir a 13.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-rvalue-references-y-reference-collapsing" "Ir a 13.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-std-move-std-forward-y-perfect-forwarding" "Ir a 13.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-temporales-lifetime-extension-y-dangling" "Ir a 13.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-copy-elision-y-rvo" "Ir a 13.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-object-representation-padding-y-alineamiento" "Ir a 13.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-7-aliasing-reinterpret-cast-y-acceso-a-bytes" "Ir a 13.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-placement-new-y-gestion-manual-de-lifetime" "Ir a 13.8"
    click T9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-9-constexpr-avanzada-y-programacion-en-compilacion" "Ir a 13.9"
    click T10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-coroutines-cpp20" "Ir a 13.10"
    click T11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-11-attributes-y-metainformacion-del-compilador" "Ir a 13.11"
    click T12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-12-spaceship-operator-y-comparaciones" "Ir a 13.12"
    click T13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-13-user-defined-literals" "Ir a 13.13"
    click T14 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-14-unions-bit-fields-endianness-y-representacion" "Ir a 13.14"
    click T15 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-allocators-std-pmr-y-estrategias-de-memoria" "Ir a 13.15"
    click T16 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-16-volatile-y-acceso-a-hardware-que-garantiza-y-que-no" "Ir a 13.16"
```

<a id="13-1-lvalue-xvalue-prvalue-y-glvalue"></a>

## 13.1. lvalue, xvalue, prvalue y glvalue

> **Nivel orientativo:** 🔴 Avanzado

Las categorías de valor describen propiedades de expresiones, no 'tipos de variable'. Son esenciales para sobrecarga, referencias, move semantics y lifetime de temporales.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N13_1["13.1. lvalue, xvalue, prvalue y glvalue"]
    N13_1 --> N13_1_1["13.1.1. Idea intuitiva y objetivo"]
    N13_1_1 --> N13_1_2["13.1.2. Conceptos fundamentales"]
    N13_1_2 --> N13_1_3["13.1.3. Cómo interpretar este concepto en C++"]
    N13_1_3 --> N13_1_4["13.1.4. Código ejemplo previsto"]
    N13_1_4 --> N13_1_5["13.1.5. Imágenes y resultado visual previstos"]
    N13_1_5 --> N13_1_6["13.1.6. Buenas prácticas"]
    N13_1_6 --> N13_1_7["13.1.7. Errores frecuentes"]
    N13_1_7 --> N13_1_8["13.1.8. Mini resumen"]
    N13_1_8 --> N13_1_9["13.1.9. Conexiones con otros apartados"]
    N13_1_9 --> N13_1_10["13.1.10. Posibles relaciones con otras disciplinas"]
    N13_1_10 --> N13_1_11["13.1.11. Siguiente lectura recomendada"]
    click N13_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue"
    click N13_1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-1-idea-intuitiva-y-objetivo"
    click N13_1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-2-conceptos-fundamentales"
    click N13_1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-3-como-interpretar-este-concepto-en-cpp"
    click N13_1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-4-codigo-ejemplo-previsto"
    click N13_1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-5-imagenes-y-resultado-visual-previstos"
    click N13_1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-6-buenas-practicas"
    click N13_1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-7-errores-frecuentes"
    click N13_1_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-8-mini-resumen"
    click N13_1_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-9-conexiones-con-otros-apartados"
    click N13_1_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-10-posibles-relaciones-con-otras-disciplinas"
    click N13_1_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-11-siguiente-lectura-recomendada"
```

<a id="13-1-1-idea-intuitiva-y-objetivo"></a>

### 13.1.1. Idea intuitiva y objetivo

Las categorías de valor describen propiedades de expresiones, no 'tipos de variable'. Son esenciales para sobrecarga, referencias, move semantics y lifetime de temporales.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-1-2-conceptos-fundamentales"></a>

### 13.1.2. Conceptos fundamentales

- **lvalue.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **xvalue.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **prvalue.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **glvalue.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **rvalue.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-1-4-codigo-ejemplo-previsto"></a>

### 13.1.4. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/01_lvalue_xvalue_prvalue_y_glvalue.cpp`

El código completo deberá aislar **lvalue, xvalue, prvalue y glvalue** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-1-5-imagenes-y-resultado-visual-previstos"></a>

### 13.1.5. Imágenes y resultado visual previstos

Árbol de categorías de valor y ejemplos de expresiones.

**Ruta prevista:** `C++/assets/13_modelo_avanzado_del_lenguaje_y_cpp20/01_lvalue_xvalue_prvalue_y_glvalue.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="13-1-6-buenas-practicas"></a>

### 13.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-1-7-errores-frecuentes"></a>

### 13.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-1-8-mini-resumen"></a>

### 13.1.8. Mini resumen

- **Qué es:** lvalue, xvalue, prvalue y glvalue.
- **Idea central:** Las categorías de valor describen propiedades de expresiones, no 'tipos de variable'.
- **Recordatorio:** lvalue.
- **Recordatorio:** xvalue.
- **Recordatorio:** prvalue.
- **Recordatorio:** glvalue.

<a id="13-1-9-conexiones-con-otros-apartados"></a>

### 13.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.2. Rvalue references y reference collapsing](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-rvalue-references-y-reference-collapsing) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-1-11-siguiente-lectura-recomendada"></a>

### 13.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.2. Rvalue references y reference collapsing](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-rvalue-references-y-reference-collapsing)

---

<a id="13-2-rvalue-references-y-reference-collapsing"></a>

## 13.2. Rvalue references y reference collapsing

> **Nivel orientativo:** 🔴 Avanzado

T&& puede ser una rvalue reference normal o una forwarding reference según exista deducción. Las reglas de collapsing determinan el tipo final cuando se combinan referencias.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N13_2["13.2. Rvalue references y reference collapsing"]
    N13_2 --> N13_2_1["13.2.1. Idea intuitiva y objetivo"]
    N13_2_1 --> N13_2_2["13.2.2. Conceptos fundamentales"]
    N13_2_2 --> N13_2_3["13.2.3. Cómo interpretar este concepto en C++"]
    N13_2_3 --> N13_2_4["13.2.4. Ejemplo mínimo"]
    N13_2_4 --> N13_2_5["13.2.5. Código ejemplo previsto"]
    N13_2_5 --> N13_2_6["13.2.6. Buenas prácticas"]
    N13_2_6 --> N13_2_7["13.2.7. Errores frecuentes"]
    N13_2_7 --> N13_2_8["13.2.8. Mini resumen"]
    N13_2_8 --> N13_2_9["13.2.9. Conexiones con otros apartados"]
    N13_2_9 --> N13_2_10["13.2.10. Posibles relaciones con otras disciplinas"]
    N13_2_10 --> N13_2_11["13.2.11. Siguiente lectura recomendada"]
    click N13_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-rvalue-references-y-reference-collapsing"
    click N13_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-1-idea-intuitiva-y-objetivo"
    click N13_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-2-conceptos-fundamentales"
    click N13_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-3-como-interpretar-este-concepto-en-cpp"
    click N13_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-4-ejemplo-minimo"
    click N13_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-5-codigo-ejemplo-previsto"
    click N13_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-6-buenas-practicas"
    click N13_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-7-errores-frecuentes"
    click N13_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-8-mini-resumen"
    click N13_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-9-conexiones-con-otros-apartados"
    click N13_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-10-posibles-relaciones-con-otras-disciplinas"
    click N13_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-11-siguiente-lectura-recomendada"
```

<a id="13-2-1-idea-intuitiva-y-objetivo"></a>

### 13.2.1. Idea intuitiva y objetivo

T&& puede ser una rvalue reference normal o una forwarding reference según exista deducción. Las reglas de collapsing determinan el tipo final cuando se combinan referencias.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-2-2-conceptos-fundamentales"></a>

### 13.2.2. Conceptos fundamentales

- **T&&.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **forwarding reference.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **& domina collapsing salvo &&+&&.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **deducción.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-2-4-ejemplo-minimo"></a>

### 13.2.4. Ejemplo mínimo

```cpp
template<class T>
void f(T&& x); // forwarding reference cuando T se deduce
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-2-5-codigo-ejemplo-previsto"></a>

### 13.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/02_rvalue_references_y_reference_collapsing.cpp`

El código completo deberá aislar **Rvalue references y reference collapsing** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-2-6-buenas-practicas"></a>

### 13.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-2-7-errores-frecuentes"></a>

### 13.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-2-8-mini-resumen"></a>

### 13.2.8. Mini resumen

- **Qué es:** Rvalue references y reference collapsing.
- **Idea central:** T&& puede ser una rvalue reference normal o una forwarding reference según exista deducción.
- **Recordatorio:** T&&.
- **Recordatorio:** forwarding reference.
- **Recordatorio:** & domina collapsing salvo &&+&&.
- **Recordatorio:** deducción.

<a id="13-2-9-conexiones-con-otros-apartados"></a>

### 13.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Es el concepto anterior y aporta el contexto inmediato para **Rvalue references y reference collapsing**. |
| [13.3. std::move, std::forward y perfect forwarding](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-std-move-std-forward-y-perfect-forwarding) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-2-11-siguiente-lectura-recomendada"></a>

### 13.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.3. std::move, std::forward y perfect forwarding](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-std-move-std-forward-y-perfect-forwarding)

---

<a id="13-3-std-move-std-forward-y-perfect-forwarding"></a>

## 13.3. std::move, std::forward y perfect forwarding

> **Nivel orientativo:** 🔴 Avanzado

std::move convierte una expresión en xvalue; no mueve datos por sí mismo. std::forward conserva la categoría original dentro de una plantilla genérica.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N13_3["13.3. std::move, std::forward y perfect forwarding"]
    N13_3 --> N13_3_1["13.3.1. Idea intuitiva y objetivo"]
    N13_3_1 --> N13_3_2["13.3.2. Conceptos fundamentales"]
    N13_3_2 --> N13_3_3["13.3.3. Cómo interpretar este concepto en C++"]
    N13_3_3 --> N13_3_4["13.3.4. Ejemplo mínimo"]
    N13_3_4 --> N13_3_5["13.3.5. Código ejemplo previsto"]
    N13_3_5 --> N13_3_6["13.3.6. Buenas prácticas"]
    N13_3_6 --> N13_3_7["13.3.7. Errores frecuentes"]
    N13_3_7 --> N13_3_8["13.3.8. Mini resumen"]
    N13_3_8 --> N13_3_9["13.3.9. Conexiones con otros apartados"]
    N13_3_9 --> N13_3_10["13.3.10. Posibles relaciones con otras disciplinas"]
    N13_3_10 --> N13_3_11["13.3.11. Siguiente lectura recomendada"]
    click N13_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-std-move-std-forward-y-perfect-forwarding"
    click N13_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-1-idea-intuitiva-y-objetivo"
    click N13_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-2-conceptos-fundamentales"
    click N13_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-3-como-interpretar-este-concepto-en-cpp"
    click N13_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-4-ejemplo-minimo"
    click N13_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-5-codigo-ejemplo-previsto"
    click N13_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-6-buenas-practicas"
    click N13_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-7-errores-frecuentes"
    click N13_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-8-mini-resumen"
    click N13_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-9-conexiones-con-otros-apartados"
    click N13_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-10-posibles-relaciones-con-otras-disciplinas"
    click N13_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-11-siguiente-lectura-recomendada"
```

<a id="13-3-1-idea-intuitiva-y-objetivo"></a>

### 13.3.1. Idea intuitiva y objetivo

std::move convierte una expresión en xvalue; no mueve datos por sí mismo. std::forward conserva la categoría original dentro de una plantilla genérica.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-3-2-conceptos-fundamentales"></a>

### 13.3.2. Conceptos fundamentales

- **cast semántico.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **move constructor seleccionado después.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **forwarding.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-3-4-ejemplo-minimo"></a>

### 13.3.4. Ejemplo mínimo

```cpp
destino = std::move(origen);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-3-5-codigo-ejemplo-previsto"></a>

### 13.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/03_std_move_std_forward_y_perfect_forwarding.cpp`

El código completo deberá aislar **std::move, std::forward y perfect forwarding** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-3-6-buenas-practicas"></a>

### 13.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-3-7-errores-frecuentes"></a>

### 13.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-3-8-mini-resumen"></a>

### 13.3.8. Mini resumen

- **Qué es:** std::move, std::forward y perfect forwarding.
- **Idea central:** std::move convierte una expresión en xvalue; no mueve datos por sí mismo.
- **Recordatorio:** cast semántico.
- **Recordatorio:** move constructor seleccionado después.
- **Recordatorio:** forwarding.

<a id="13-3-9-conexiones-con-otros-apartados"></a>

### 13.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.2. Rvalue references y reference collapsing](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-rvalue-references-y-reference-collapsing) | Es el concepto anterior y aporta el contexto inmediato para **std::move, std::forward y perfect forwarding**. |
| [13.4. Temporales, lifetime extension y dangling](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-temporales-lifetime-extension-y-dangling) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-3-11-siguiente-lectura-recomendada"></a>

### 13.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.4. Temporales, lifetime extension y dangling](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-temporales-lifetime-extension-y-dangling)

---

<a id="13-4-temporales-lifetime-extension-y-dangling"></a>

## 13.4. Temporales, lifetime extension y dangling

> **Nivel orientativo:** 🔴 Avanzado

Los temporales tienen reglas de materialización y destrucción. Una referencia const puede extender algunos lifetimes, pero devolver referencias a locales o guardar vistas a temporales sigue siendo peligroso.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N13_4["13.4. Temporales, lifetime extension y dangling"]
    N13_4 --> N13_4_1["13.4.1. Idea intuitiva y objetivo"]
    N13_4_1 --> N13_4_2["13.4.2. Conceptos fundamentales"]
    N13_4_2 --> N13_4_3["13.4.3. Cómo interpretar este concepto en C++"]
    N13_4_3 --> N13_4_4["13.4.4. Código ejemplo previsto"]
    N13_4_4 --> N13_4_5["13.4.5. Buenas prácticas"]
    N13_4_5 --> N13_4_6["13.4.6. Errores frecuentes"]
    N13_4_6 --> N13_4_7["13.4.7. Mini resumen"]
    N13_4_7 --> N13_4_8["13.4.8. Conexiones con otros apartados"]
    N13_4_8 --> N13_4_9["13.4.9. Posibles relaciones con otras disciplinas"]
    N13_4_9 --> N13_4_10["13.4.10. Siguiente lectura recomendada"]
    click N13_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-temporales-lifetime-extension-y-dangling"
    click N13_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-1-idea-intuitiva-y-objetivo"
    click N13_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-2-conceptos-fundamentales"
    click N13_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-3-como-interpretar-este-concepto-en-cpp"
    click N13_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-4-codigo-ejemplo-previsto"
    click N13_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-5-buenas-practicas"
    click N13_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-6-errores-frecuentes"
    click N13_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-7-mini-resumen"
    click N13_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-8-conexiones-con-otros-apartados"
    click N13_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-9-posibles-relaciones-con-otras-disciplinas"
    click N13_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-10-siguiente-lectura-recomendada"
```

<a id="13-4-1-idea-intuitiva-y-objetivo"></a>

### 13.4.1. Idea intuitiva y objetivo

Los temporales tienen reglas de materialización y destrucción. Una referencia const puede extender algunos lifetimes, pero devolver referencias a locales o guardar vistas a temporales sigue siendo peligroso.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-4-2-conceptos-fundamentales"></a>

### 13.4.2. Conceptos fundamentales

- **temporary materialization.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **lifetime extension.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **dangling view.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **return by value.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-4-4-codigo-ejemplo-previsto"></a>

### 13.4.4. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/04_temporales_lifetime_extension_y_dangling.cpp`

El código completo deberá aislar **Temporales, lifetime extension y dangling** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-4-5-buenas-practicas"></a>

### 13.4.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-4-6-errores-frecuentes"></a>

### 13.4.6. Errores frecuentes

Devolver `const std::string&` a una variable local.

---

<a id="13-4-7-mini-resumen"></a>

### 13.4.7. Mini resumen

- **Qué es:** Temporales, lifetime extension y dangling.
- **Idea central:** Los temporales tienen reglas de materialización y destrucción.
- **Recordatorio:** temporary materialization.
- **Recordatorio:** lifetime extension.
- **Recordatorio:** dangling view.
- **Recordatorio:** return by value.

<a id="13-4-8-conexiones-con-otros-apartados"></a>

### 13.4.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.3. std::move, std::forward y perfect forwarding](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-std-move-std-forward-y-perfect-forwarding) | Es el concepto anterior y aporta el contexto inmediato para **Temporales, lifetime extension y dangling**. |
| [13.5. Copy elision y RVO](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-copy-elision-y-rvo) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-4-9-posibles-relaciones-con-otras-disciplinas"></a>

### 13.4.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-4-10-siguiente-lectura-recomendada"></a>

### 13.4.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.5. Copy elision y RVO](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-copy-elision-y-rvo)

---

<a id="13-5-copy-elision-y-rvo"></a>

## 13.5. Copy elision y RVO

> **Nivel orientativo:** 🔴 Avanzado

C++ permite y en ciertos casos exige construir directamente el resultado en su destino. Por eso devolver objetos por valor es normalmente una interfaz eficiente y clara.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N13_5["13.5. Copy elision y RVO"]
    N13_5 --> N13_5_1["13.5.1. Idea intuitiva y objetivo"]
    N13_5_1 --> N13_5_2["13.5.2. Conceptos fundamentales"]
    N13_5_2 --> N13_5_3["13.5.3. Cómo interpretar este concepto en C++"]
    N13_5_3 --> N13_5_4["13.5.4. Ejemplo mínimo"]
    N13_5_4 --> N13_5_5["13.5.5. Código ejemplo previsto"]
    N13_5_5 --> N13_5_6["13.5.6. Buenas prácticas"]
    N13_5_6 --> N13_5_7["13.5.7. Errores frecuentes"]
    N13_5_7 --> N13_5_8["13.5.8. Mini resumen"]
    N13_5_8 --> N13_5_9["13.5.9. Conexiones con otros apartados"]
    N13_5_9 --> N13_5_10["13.5.10. Posibles relaciones con otras disciplinas"]
    N13_5_10 --> N13_5_11["13.5.11. Siguiente lectura recomendada"]
    click N13_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-copy-elision-y-rvo"
    click N13_5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-1-idea-intuitiva-y-objetivo"
    click N13_5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-2-conceptos-fundamentales"
    click N13_5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-3-como-interpretar-este-concepto-en-cpp"
    click N13_5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-4-ejemplo-minimo"
    click N13_5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-5-codigo-ejemplo-previsto"
    click N13_5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-6-buenas-practicas"
    click N13_5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-7-errores-frecuentes"
    click N13_5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-8-mini-resumen"
    click N13_5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-9-conexiones-con-otros-apartados"
    click N13_5_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-10-posibles-relaciones-con-otras-disciplinas"
    click N13_5_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-11-siguiente-lectura-recomendada"
```

<a id="13-5-1-idea-intuitiva-y-objetivo"></a>

### 13.5.1. Idea intuitiva y objetivo

C++ permite y en ciertos casos exige construir directamente el resultado en su destino. Por eso devolver objetos por valor es normalmente una interfaz eficiente y clara.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-5-2-conceptos-fundamentales"></a>

### 13.5.2. Conceptos fundamentales

- **RVO.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **NRVO.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **guaranteed copy elision C++17.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **no añadir std::move al return sin razón.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-5-4-ejemplo-minimo"></a>

### 13.5.4. Ejemplo mínimo

```cpp
Objeto crear() {
    return Objeto{};
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-5-5-codigo-ejemplo-previsto"></a>

### 13.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/05_copy_elision_y_rvo.cpp`

El código completo deberá aislar **Copy elision y RVO** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-5-6-buenas-practicas"></a>

### 13.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-5-7-errores-frecuentes"></a>

### 13.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-5-8-mini-resumen"></a>

### 13.5.8. Mini resumen

- **Qué es:** Copy elision y RVO.
- **Idea central:** C++ permite y en ciertos casos exige construir directamente el resultado en su destino.
- **Recordatorio:** RVO.
- **Recordatorio:** NRVO.
- **Recordatorio:** guaranteed copy elision C++17.
- **Recordatorio:** no añadir std::move al return sin razón.

<a id="13-5-9-conexiones-con-otros-apartados"></a>

### 13.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.4. Temporales, lifetime extension y dangling](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-temporales-lifetime-extension-y-dangling) | Es el concepto anterior y aporta el contexto inmediato para **Copy elision y RVO**. |
| [13.6. Object representation, padding y alineamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-object-representation-padding-y-alineamiento) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-5-11-siguiente-lectura-recomendada"></a>

### 13.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.6. Object representation, padding y alineamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-object-representation-padding-y-alineamiento)

---

<a id="13-6-object-representation-padding-y-alineamiento"></a>

## 13.6. Object representation, padding y alineamiento

> **Nivel orientativo:** 🔴 Avanzado

Un objeto ocupa una secuencia de bytes con un requisito de alineamiento; entre miembros puede existir padding. El layout depende de reglas del tipo y de la implementación.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N13_6["13.6. Object representation, padding y alineamiento"]
    N13_6 --> N13_6_1["13.6.1. Idea intuitiva y objetivo"]
    N13_6_1 --> N13_6_2["13.6.2. Conceptos fundamentales"]
    N13_6_2 --> N13_6_3["13.6.3. Cómo interpretar este concepto en C++"]
    N13_6_3 --> N13_6_4["13.6.4. Ejemplo mínimo"]
    N13_6_4 --> N13_6_5["13.6.5. Código ejemplo previsto"]
    N13_6_5 --> N13_6_6["13.6.6. Imágenes y resultado visual previstos"]
    N13_6_6 --> N13_6_7["13.6.7. Buenas prácticas"]
    N13_6_7 --> N13_6_8["13.6.8. Errores frecuentes"]
    N13_6_8 --> N13_6_9["13.6.9. Mini resumen"]
    N13_6_9 --> N13_6_10["13.6.10. Conexiones con otros apartados"]
    N13_6_10 --> N13_6_11["13.6.11. Posibles relaciones con otras disciplinas"]
    N13_6_11 --> N13_6_12["13.6.12. Siguiente lectura recomendada"]
    click N13_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-object-representation-padding-y-alineamiento"
    click N13_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-1-idea-intuitiva-y-objetivo"
    click N13_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-2-conceptos-fundamentales"
    click N13_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-3-como-interpretar-este-concepto-en-cpp"
    click N13_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-4-ejemplo-minimo"
    click N13_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-5-codigo-ejemplo-previsto"
    click N13_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-6-imagenes-y-resultado-visual-previstos"
    click N13_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-7-buenas-practicas"
    click N13_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-8-errores-frecuentes"
    click N13_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-9-mini-resumen"
    click N13_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-10-conexiones-con-otros-apartados"
    click N13_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-11-posibles-relaciones-con-otras-disciplinas"
    click N13_6_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-12-siguiente-lectura-recomendada"
```

<a id="13-6-1-idea-intuitiva-y-objetivo"></a>

### 13.6.1. Idea intuitiva y objetivo

Un objeto ocupa una secuencia de bytes con un requisito de alineamiento; entre miembros puede existir padding. El layout depende de reglas del tipo y de la implementación.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-6-2-conceptos-fundamentales"></a>

### 13.6.2. Conceptos fundamentales

- **object representation.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **padding.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **alignment.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **standard-layout como concepto.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-6-4-ejemplo-minimo"></a>

### 13.6.4. Ejemplo mínimo

```cpp
struct Dato { char etiqueta; int valor; };
std::cout << sizeof(Dato) << "\n";
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-6-5-codigo-ejemplo-previsto"></a>

### 13.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/06_object_representation_padding_y_alineamiento.cpp`

El código completo deberá aislar **Object representation, padding y alineamiento** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-6-6-imagenes-y-resultado-visual-previstos"></a>

### 13.6.6. Imágenes y resultado visual previstos

Diagrama de bytes mostrando padding posible, marcado como dependiente de plataforma.

**Ruta prevista:** `C++/assets/13_modelo_avanzado_del_lenguaje_y_cpp20/06_object_representation_padding_y_alineamiento.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="13-6-7-buenas-practicas"></a>

### 13.6.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-6-8-errores-frecuentes"></a>

### 13.6.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-6-9-mini-resumen"></a>

### 13.6.9. Mini resumen

- **Qué es:** Object representation, padding y alineamiento.
- **Idea central:** Un objeto ocupa una secuencia de bytes con un requisito de alineamiento; entre miembros puede existir padding.
- **Recordatorio:** object representation.
- **Recordatorio:** padding.
- **Recordatorio:** alignment.
- **Recordatorio:** standard-layout como concepto.

<a id="13-6-10-conexiones-con-otros-apartados"></a>

### 13.6.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.5. Copy elision y RVO](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-copy-elision-y-rvo) | Es el concepto anterior y aporta el contexto inmediato para **Object representation, padding y alineamiento**. |
| [13.7. Aliasing, reinterpret_cast y acceso a bytes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-7-aliasing-reinterpret-cast-y-acceso-a-bytes) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-6-11-posibles-relaciones-con-otras-disciplinas"></a>

### 13.6.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-6-12-siguiente-lectura-recomendada"></a>

### 13.6.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.7. Aliasing, reinterpret_cast y acceso a bytes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-7-aliasing-reinterpret-cast-y-acceso-a-bytes)

---

<a id="13-7-aliasing-reinterpret-cast-y-acceso-a-bytes"></a>

## 13.7. Aliasing, reinterpret_cast y acceso a bytes

> **Nivel orientativo:** 🔴 Avanzado

Interpretar la misma memoria mediante tipos no permitidos puede violar reglas de aliasing. reinterpret_cast no convierte mágicamente representación en un objeto válido del nuevo tipo.

<a id="13-7-1-idea-intuitiva-y-objetivo"></a>

### 13.7.1. Idea intuitiva y objetivo

Interpretar la misma memoria mediante tipos no permitidos puede violar reglas de aliasing. reinterpret_cast no convierte mágicamente representación en un objeto válido del nuevo tipo.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-7-2-conceptos-fundamentales"></a>

### 13.7.2. Conceptos fundamentales

- **type accessibility.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::byte.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **memcpy/bit_cast en casos adecuados.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **reinterpret_cast.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-7-4-codigo-ejemplo-previsto"></a>

### 13.7.4. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/07_aliasing_reinterpret_cast_y_acceso_a_bytes.cpp`

El código completo deberá aislar **Aliasing, reinterpret_cast y acceso a bytes** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-7-5-buenas-practicas"></a>

### 13.7.5. Buenas prácticas

Usar std::bit_cast para reinterpretación bit a bit cuando se cumplen sus requisitos (C++20).

<a id="13-7-6-errores-frecuentes"></a>

### 13.7.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-7-7-mini-resumen"></a>

### 13.7.7. Mini resumen

- **Qué es:** Aliasing, reinterpret_cast y acceso a bytes.
- **Idea central:** Interpretar la misma memoria mediante tipos no permitidos puede violar reglas de aliasing.
- **Recordatorio:** type accessibility.
- **Recordatorio:** std::byte.
- **Recordatorio:** memcpy/bit_cast en casos adecuados.
- **Recordatorio:** reinterpret_cast.

<a id="13-7-8-conexiones-con-otros-apartados"></a>

### 13.7.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.6. Object representation, padding y alineamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-object-representation-padding-y-alineamiento) | Es el concepto anterior y aporta el contexto inmediato para **Aliasing, reinterpret_cast y acceso a bytes**. |
| [13.8. Placement new y gestión manual de lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-placement-new-y-gestion-manual-de-lifetime) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-7-9-posibles-relaciones-con-otras-disciplinas"></a>

### 13.7.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-7-10-siguiente-lectura-recomendada"></a>

### 13.7.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.8. Placement new y gestión manual de lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-placement-new-y-gestion-manual-de-lifetime)

---

<a id="13-8-placement-new-y-gestion-manual-de-lifetime"></a>

## 13.8. Placement new y gestión manual de lifetime

> **Nivel orientativo:** 🔴 Avanzado

Placement new construye un objeto en almacenamiento ya existente. Es una técnica de infraestructura para allocators, arenas o contenedores; exige gestionar lifetime y destrucción con precisión.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N13_8["13.8. Placement new y gestión manual de lifetime"]
    N13_8 --> N13_8_1["13.8.1. Idea intuitiva y objetivo"]
    N13_8_1 --> N13_8_2["13.8.2. Conceptos fundamentales"]
    N13_8_2 --> N13_8_3["13.8.3. Cómo interpretar este concepto en C++"]
    N13_8_3 --> N13_8_4["13.8.4. Código ejemplo previsto"]
    N13_8_4 --> N13_8_5["13.8.5. Buenas prácticas"]
    N13_8_5 --> N13_8_6["13.8.6. Errores frecuentes"]
    N13_8_6 --> N13_8_7["13.8.7. Mini resumen"]
    N13_8_7 --> N13_8_8["13.8.8. Conexiones con otros apartados"]
    N13_8_8 --> N13_8_9["13.8.9. Posibles relaciones con otras disciplinas"]
    N13_8_9 --> N13_8_10["13.8.10. Siguiente lectura recomendada"]
    click N13_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-placement-new-y-gestion-manual-de-lifetime"
    click N13_8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-1-idea-intuitiva-y-objetivo"
    click N13_8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-2-conceptos-fundamentales"
    click N13_8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-3-como-interpretar-este-concepto-en-cpp"
    click N13_8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-4-codigo-ejemplo-previsto"
    click N13_8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-5-buenas-practicas"
    click N13_8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-6-errores-frecuentes"
    click N13_8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-7-mini-resumen"
    click N13_8_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-8-conexiones-con-otros-apartados"
    click N13_8_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-9-posibles-relaciones-con-otras-disciplinas"
    click N13_8_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-10-siguiente-lectura-recomendada"
```

<a id="13-8-1-idea-intuitiva-y-objetivo"></a>

### 13.8.1. Idea intuitiva y objetivo

Placement new construye un objeto en almacenamiento ya existente. Es una técnica de infraestructura para allocators, arenas o contenedores; exige gestionar lifetime y destrucción con precisión.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-8-2-conceptos-fundamentales"></a>

### 13.8.2. Conceptos fundamentales

- **raw storage.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **placement new.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **explicit destructor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::launder como tema relacionado.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-8-4-codigo-ejemplo-previsto"></a>

### 13.8.4. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/08_placement_new_y_gestion_manual_de_lifetime.cpp`

El código completo deberá aislar **Placement new y gestión manual de lifetime** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-8-5-buenas-practicas"></a>

### 13.8.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-8-6-errores-frecuentes"></a>

### 13.8.6. Errores frecuentes

Usarlo en código de aplicación cuando un contenedor estándar resuelve la necesidad.

---

<a id="13-8-7-mini-resumen"></a>

### 13.8.7. Mini resumen

- **Qué es:** Placement new y gestión manual de lifetime.
- **Idea central:** Placement new construye un objeto en almacenamiento ya existente.
- **Recordatorio:** raw storage.
- **Recordatorio:** placement new.
- **Recordatorio:** explicit destructor.
- **Recordatorio:** std::launder como tema relacionado.

<a id="13-8-8-conexiones-con-otros-apartados"></a>

### 13.8.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.7. Aliasing, reinterpret_cast y acceso a bytes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-7-aliasing-reinterpret-cast-y-acceso-a-bytes) | Es el concepto anterior y aporta el contexto inmediato para **Placement new y gestión manual de lifetime**. |
| [13.9. constexpr avanzada y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-9-constexpr-avanzada-y-programacion-en-compilacion) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-8-9-posibles-relaciones-con-otras-disciplinas"></a>

### 13.8.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-8-10-siguiente-lectura-recomendada"></a>

### 13.8.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.9. constexpr avanzada y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-9-constexpr-avanzada-y-programacion-en-compilacion)

---

<a id="13-9-constexpr-avanzada-y-programacion-en-compilacion"></a>

## 13.9. constexpr avanzada y programación en compilación

> **Nivel orientativo:** 🔴 Avanzado

C++20 amplía enormemente lo que puede ejecutarse en constant evaluation. Esto permite validar tablas, parsers pequeños o cálculos sin coste runtime cuando los datos son constantes.

<a id="13-9-1-idea-intuitiva-y-objetivo"></a>

### 13.9.1. Idea intuitiva y objetivo

C++20 amplía enormemente lo que puede ejecutarse en constant evaluation. Esto permite validar tablas, parsers pequeños o cálculos sin coste runtime cuando los datos son constantes.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-9-2-conceptos-fundamentales"></a>

### 13.9.2. Conceptos fundamentales

- **constexpr functions.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **if constexpr.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **consteval.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **static_assert.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **compile-time containers con límites.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-9-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.9.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-9-4-ejemplo-minimo"></a>

### 13.9.4. Ejemplo mínimo

```cpp
consteval int potencia2(int n) { return 1 << n; }
static_assert(potencia2(5) == 32);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-9-5-codigo-ejemplo-previsto"></a>

### 13.9.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/09_constexpr_avanzada_y_programacion_en_compilacion.cpp`

El código completo deberá aislar **constexpr avanzada y programación en compilación** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-9-6-buenas-practicas"></a>

### 13.9.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-9-7-errores-frecuentes"></a>

### 13.9.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-9-8-mini-resumen"></a>

### 13.9.8. Mini resumen

- **Qué es:** constexpr avanzada y programación en compilación.
- **Idea central:** C++20 amplía enormemente lo que puede ejecutarse en constant evaluation.
- **Recordatorio:** constexpr functions.
- **Recordatorio:** if constexpr.
- **Recordatorio:** consteval.
- **Recordatorio:** static_assert.

<a id="13-9-9-conexiones-con-otros-apartados"></a>

### 13.9.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.8. Placement new y gestión manual de lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-placement-new-y-gestion-manual-de-lifetime) | Es el concepto anterior y aporta el contexto inmediato para **constexpr avanzada y programación en compilación**. |
| [13.10. Coroutines C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-coroutines-cpp20) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-9-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.9.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-9-11-siguiente-lectura-recomendada"></a>

### 13.9.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.10. Coroutines C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-coroutines-cpp20)

---

<a id="13-10-coroutines-cpp20"></a>

## 13.10. Coroutines C++20

> **Nivel orientativo:** 🔴 Avanzado

Una coroutine puede suspender y reanudar ejecución. El lenguaje proporciona la mecánica —co_await, co_yield, co_return y promise types— pero no una abstracción de alto nivel única; normalmente se consume mediante una biblioteca.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N13_10["13.10. Coroutines C++20"]
    N13_10 --> N13_10_1["13.10.1. Idea intuitiva y objetivo"]
    N13_10_1 --> N13_10_2["13.10.2. Conceptos fundamentales"]
    N13_10_2 --> N13_10_3["13.10.3. Cómo interpretar este concepto en C++"]
    N13_10_3 --> N13_10_4["13.10.4. Código ejemplo previsto"]
    N13_10_4 --> N13_10_5["13.10.5. Imágenes y resultado visual previstos"]
    N13_10_5 --> N13_10_6["13.10.6. Buenas prácticas"]
    N13_10_6 --> N13_10_7["13.10.7. Errores frecuentes"]
    N13_10_7 --> N13_10_8["13.10.8. Mini resumen"]
    N13_10_8 --> N13_10_9["13.10.9. Conexiones con otros apartados"]
    N13_10_9 --> N13_10_10["13.10.10. Posibles relaciones con otras disciplinas"]
    N13_10_10 --> N13_10_11["13.10.11. Siguiente lectura recomendada"]
    click N13_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-coroutines-cpp20"
    click N13_10_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-1-idea-intuitiva-y-objetivo"
    click N13_10_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-2-conceptos-fundamentales"
    click N13_10_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-3-como-interpretar-este-concepto-en-cpp"
    click N13_10_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-4-codigo-ejemplo-previsto"
    click N13_10_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-5-imagenes-y-resultado-visual-previstos"
    click N13_10_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-6-buenas-practicas"
    click N13_10_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-7-errores-frecuentes"
    click N13_10_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-8-mini-resumen"
    click N13_10_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-9-conexiones-con-otros-apartados"
    click N13_10_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-10-posibles-relaciones-con-otras-disciplinas"
    click N13_10_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-11-siguiente-lectura-recomendada"
```

<a id="13-10-1-idea-intuitiva-y-objetivo"></a>

### 13.10.1. Idea intuitiva y objetivo

Una coroutine puede suspender y reanudar ejecución. El lenguaje proporciona la mecánica —co_await, co_yield, co_return y promise types— pero no una abstracción de alto nivel única; normalmente se consume mediante una biblioteca.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-10-2-conceptos-fundamentales"></a>

### 13.10.2. Conceptos fundamentales

- **coroutine frame.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **promise_type.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **co_await.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **co_yield.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **co_return.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-10-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.10.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-10-4-codigo-ejemplo-previsto"></a>

### 13.10.4. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/10_coroutines_cpp20.cpp`

El código completo deberá aislar **Coroutines C++20** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-10-5-imagenes-y-resultado-visual-previstos"></a>

### 13.10.5. Imágenes y resultado visual previstos

Estado: llamada → suspend → resume → final suspend → destrucción.

**Ruta prevista:** `C++/assets/13_modelo_avanzado_del_lenguaje_y_cpp20/10_coroutines_cpp20.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="13-10-6-buenas-practicas"></a>

### 13.10.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-10-7-errores-frecuentes"></a>

### 13.10.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="13-10-8-mini-resumen"></a>

### 13.10.8. Mini resumen

- **Qué es:** Coroutines C++20.
- **Idea central:** Una coroutine puede suspender y reanudar ejecución.
- **Recordatorio:** coroutine frame.
- **Recordatorio:** promise_type.
- **Recordatorio:** co_await.
- **Recordatorio:** co_yield.

<a id="13-10-9-conexiones-con-otros-apartados"></a>

### 13.10.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.9. constexpr avanzada y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-9-constexpr-avanzada-y-programacion-en-compilacion) | Es el concepto anterior y aporta el contexto inmediato para **Coroutines C++20**. |
| [13.11. Attributes y metainformación del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-11-attributes-y-metainformacion-del-compilador) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-10-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.10.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-10-11-siguiente-lectura-recomendada"></a>

### 13.10.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.11. Attributes y metainformación del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-11-attributes-y-metainformacion-del-compilador)

---

<a id="13-11-attributes-y-metainformacion-del-compilador"></a>

## 13.11. Attributes y metainformación del compilador

> **Nivel orientativo:** 🔴 Avanzado

Los atributos estándar permiten expresar propiedades como [[nodiscard]], [[maybe_unused]] o [[fallthrough]] sin convertirlas en lógica de negocio.

<a id="13-11-1-idea-intuitiva-y-objetivo"></a>

### 13.11.1. Idea intuitiva y objetivo

Los atributos estándar permiten expresar propiedades como [[nodiscard]], [[maybe_unused]] o [[fallthrough]] sin convertirlas en lógica de negocio.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-11-2-conceptos-fundamentales"></a>

### 13.11.2. Conceptos fundamentales

- **[[nodiscard]].** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **[[maybe_unused]].** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **[[fallthrough]].** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **[[deprecated]].** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-11-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.11.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-11-4-ejemplo-minimo"></a>

### 13.11.4. Ejemplo mínimo

```cpp
[[nodiscard]] bool guardar();
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-11-5-codigo-ejemplo-previsto"></a>

### 13.11.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/11_attributes_y_metainformacion_del_compilador.cpp`

El código completo deberá aislar **Attributes y metainformación del compilador** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-11-6-buenas-practicas"></a>

### 13.11.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-11-7-errores-frecuentes"></a>

### 13.11.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-11-8-mini-resumen"></a>

### 13.11.8. Mini resumen

- **Qué es:** Attributes y metainformación del compilador.
- **Idea central:** Los atributos estándar permiten expresar propiedades como [[nodiscard]], [[maybe_unused]] o [[fallthrough]] sin convertirlas en lógica de negocio.
- **Recordatorio:** [[nodiscard]].
- **Recordatorio:** [[maybe_unused]].
- **Recordatorio:** [[fallthrough]].
- **Recordatorio:** [[deprecated]].

<a id="13-11-9-conexiones-con-otros-apartados"></a>

### 13.11.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.10. Coroutines C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-coroutines-cpp20) | Es el concepto anterior y aporta el contexto inmediato para **Attributes y metainformación del compilador**. |
| [13.12. Spaceship operator <=> y comparaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-12-spaceship-operator-y-comparaciones) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-11-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.11.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-11-11-siguiente-lectura-recomendada"></a>

### 13.11.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.12. Spaceship operator <=> y comparaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-12-spaceship-operator-y-comparaciones)

---

<a id="13-12-spaceship-operator-y-comparaciones"></a>

## 13.12. Spaceship operator <=> y comparaciones

> **Nivel orientativo:** 🔴 Avanzado

C++20 introduce <=> para centralizar relaciones de orden cuando el tipo lo permite. Combinado con == puede reducir código repetitivo en tipos de valor.

<a id="13-12-1-idea-intuitiva-y-objetivo"></a>

### 13.12.1. Idea intuitiva y objetivo

C++20 introduce <=> para centralizar relaciones de orden cuando el tipo lo permite. Combinado con == puede reducir código repetitivo en tipos de valor.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-12-2-conceptos-fundamentales"></a>

### 13.12.2. Conceptos fundamentales

- **std::strong_ordering.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **defaulted comparisons.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **<=>.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-12-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.12.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-12-4-ejemplo-minimo"></a>

### 13.12.4. Ejemplo mínimo

```cpp
struct Punto {
    int x{}, y{};
    auto operator<=>(const Punto&) const = default;
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-12-5-codigo-ejemplo-previsto"></a>

### 13.12.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/12_spaceship_operator_y_comparaciones.cpp`

El código completo deberá aislar **Spaceship operator <=> y comparaciones** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-12-6-buenas-practicas"></a>

### 13.12.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-12-7-errores-frecuentes"></a>

### 13.12.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-12-8-mini-resumen"></a>

### 13.12.8. Mini resumen

- **Qué es:** Spaceship operator <=> y comparaciones.
- **Idea central:** C++20 introduce <=> para centralizar relaciones de orden cuando el tipo lo permite.
- **Recordatorio:** std::strong_ordering.
- **Recordatorio:** defaulted comparisons.
- **Recordatorio:** <=>.

<a id="13-12-9-conexiones-con-otros-apartados"></a>

### 13.12.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.11. Attributes y metainformación del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-11-attributes-y-metainformacion-del-compilador) | Es el concepto anterior y aporta el contexto inmediato para **Spaceship operator <=> y comparaciones**. |
| [13.13. User-defined literals](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-13-user-defined-literals) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-12-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.12.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-12-11-siguiente-lectura-recomendada"></a>

### 13.12.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.13. User-defined literals](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-13-user-defined-literals)

---

<a id="13-13-user-defined-literals"></a>

## 13.13. User-defined literals

> **Nivel orientativo:** 🔴 Avanzado

Los literales definidos por el usuario permiten que una notación como 2.5_m represente un tipo o conversión del dominio. Son útiles para unidades y DSL pequeñas cuando la semántica resulta inequívoca.

<a id="13-13-1-idea-intuitiva-y-objetivo"></a>

### 13.13.1. Idea intuitiva y objetivo

Los literales definidos por el usuario permiten que una notación como 2.5_m represente un tipo o conversión del dominio. Son útiles para unidades y DSL pequeñas cuando la semántica resulta inequívoca.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-13-2-conceptos-fundamentales"></a>

### 13.13.2. Conceptos fundamentales

- **operator"".** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **sufijos reservados.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tipos de retorno.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **unidades fuertes.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-13-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.13.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-13-4-ejemplo-minimo"></a>

### 13.13.4. Ejemplo mínimo

```cpp
constexpr long double operator""_m(long double x) { return x; }
auto distancia = 2.5_m;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-13-5-codigo-ejemplo-previsto"></a>

### 13.13.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/13_user_defined_literals.cpp`

El código completo deberá aislar **User-defined literals** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-13-6-buenas-practicas"></a>

### 13.13.6. Buenas prácticas

Reservarlos para dominios donde la notación mejora claramente legibilidad y seguridad.

<a id="13-13-7-errores-frecuentes"></a>

### 13.13.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-13-8-mini-resumen"></a>

### 13.13.8. Mini resumen

- **Qué es:** User-defined literals.
- **Idea central:** Los literales definidos por el usuario permiten que una notación como 2.
- **Recordatorio:** operator"".
- **Recordatorio:** sufijos reservados.
- **Recordatorio:** tipos de retorno.
- **Recordatorio:** unidades fuertes.

<a id="13-13-9-conexiones-con-otros-apartados"></a>

### 13.13.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.12. Spaceship operator <=> y comparaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-12-spaceship-operator-y-comparaciones) | Es el concepto anterior y aporta el contexto inmediato para **User-defined literals**. |
| [13.14. Unions, bit-fields, endianness y representación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-14-unions-bit-fields-endianness-y-representacion) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-13-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.13.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-13-11-siguiente-lectura-recomendada"></a>

### 13.13.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.14. Unions, bit-fields, endianness y representación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-14-unions-bit-fields-endianness-y-representacion)

---

<a id="13-14-unions-bit-fields-endianness-y-representacion"></a>

## 13.14. Unions, bit-fields, endianness y representación

> **Nivel orientativo:** 🔴 Avanzado

Un union permite que varios miembros compartan almacenamiento, pero solo el miembro activo puede usarse según las reglas aplicables. Bit-fields y endianness son detalles cercanos a protocolos/hardware y no deben tratarse como serialización portable automática.

<a id="13-14-1-idea-intuitiva-y-objetivo"></a>

### 13.14.1. Idea intuitiva y objetivo

Un union permite que varios miembros compartan almacenamiento, pero solo el miembro activo puede usarse según las reglas aplicables. Bit-fields y endianness son detalles cercanos a protocolos/hardware y no deben tratarse como serialización portable automática.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-14-2-conceptos-fundamentales"></a>

### 13.14.2. Conceptos fundamentales

- **union y miembro activo.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **bit-fields.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **endianness.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::endian C++20.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **serialización explícita.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-14-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.14.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-14-4-ejemplo-minimo"></a>

### 13.14.4. Ejemplo mínimo

```cpp
#include <bit>

if constexpr (std::endian::native == std::endian::little) {
    // La plataforma es little-endian.
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-14-5-codigo-ejemplo-previsto"></a>

### 13.14.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/14_unions_bit_fields_endianness_y_representacion.cpp`

El código completo deberá aislar **Unions, bit-fields, endianness y representación** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-14-6-buenas-practicas"></a>

### 13.14.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-14-7-errores-frecuentes"></a>

### 13.14.7. Errores frecuentes

Copiar una struct directamente a una red/archivo suponiendo layout, padding y endianness portables.

---

<a id="13-14-8-mini-resumen"></a>

### 13.14.8. Mini resumen

- **Qué es:** Unions, bit-fields, endianness y representación.
- **Idea central:** Un union permite que varios miembros compartan almacenamiento, pero solo el miembro activo puede usarse según las reglas aplicables.
- **Recordatorio:** union y miembro activo.
- **Recordatorio:** bit-fields.
- **Recordatorio:** endianness.
- **Recordatorio:** std::endian C++20.

<a id="13-14-9-conexiones-con-otros-apartados"></a>

### 13.14.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.13. User-defined literals](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-13-user-defined-literals) | Es el concepto anterior y aporta el contexto inmediato para **Unions, bit-fields, endianness y representación**. |
| [13.15. Allocators, std::pmr y estrategias de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-allocators-std-pmr-y-estrategias-de-memoria) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-14-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.14.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-14-11-siguiente-lectura-recomendada"></a>

### 13.14.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.15. Allocators, std::pmr y estrategias de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-allocators-std-pmr-y-estrategias-de-memoria)

---

<a id="13-15-allocators-std-pmr-y-estrategias-de-memoria"></a>

## 13.15. Allocators, std::pmr y estrategias de memoria

> **Nivel orientativo:** 🔴 Avanzado

La biblioteca estándar permite separar una estructura de datos de la estrategia de asignación. std::pmr ofrece recursos de memoria polimórficos útiles para arenas y cargas con requisitos de asignación particulares.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N13_15["13.15. Allocators, std::pmr y estrategias de memoria"]
    N13_15 --> N13_15_1["13.15.1. Idea intuitiva y objetivo"]
    N13_15_1 --> N13_15_2["13.15.2. Conceptos fundamentales"]
    N13_15_2 --> N13_15_3["13.15.3. Cómo interpretar este concepto en C++"]
    N13_15_3 --> N13_15_4["13.15.4. Ejemplo mínimo"]
    N13_15_4 --> N13_15_5["13.15.5. Código ejemplo previsto"]
    N13_15_5 --> N13_15_6["13.15.6. Buenas prácticas"]
    N13_15_6 --> N13_15_7["13.15.7. Errores frecuentes"]
    N13_15_7 --> N13_15_8["13.15.8. Mini resumen"]
    N13_15_8 --> N13_15_9["13.15.9. Conexiones con otros apartados"]
    N13_15_9 --> N13_15_10["13.15.10. Posibles relaciones con otras disciplinas"]
    N13_15_10 --> N13_15_11["13.15.11. Siguiente lectura recomendada"]
    click N13_15 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-allocators-std-pmr-y-estrategias-de-memoria"
    click N13_15_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-1-idea-intuitiva-y-objetivo"
    click N13_15_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-2-conceptos-fundamentales"
    click N13_15_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-3-como-interpretar-este-concepto-en-cpp"
    click N13_15_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-4-ejemplo-minimo"
    click N13_15_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-5-codigo-ejemplo-previsto"
    click N13_15_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-6-buenas-practicas"
    click N13_15_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-7-errores-frecuentes"
    click N13_15_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-8-mini-resumen"
    click N13_15_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-9-conexiones-con-otros-apartados"
    click N13_15_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-10-posibles-relaciones-con-otras-disciplinas"
    click N13_15_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-11-siguiente-lectura-recomendada"
```

<a id="13-15-1-idea-intuitiva-y-objetivo"></a>

### 13.15.1. Idea intuitiva y objetivo

La biblioteca estándar permite separar una estructura de datos de la estrategia de asignación. std::pmr ofrece recursos de memoria polimórficos útiles para arenas y cargas con requisitos de asignación particulares.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-15-2-conceptos-fundamentales"></a>

### 13.15.2. Conceptos fundamentales

- **Allocator model.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::pmr::memory_resource.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **monotonic_buffer_resource.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **pmr::vector.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **lifetime del recurso.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-15-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.15.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-15-4-ejemplo-minimo"></a>

### 13.15.4. Ejemplo mínimo

```cpp
#include <memory_resource>

std::byte buffer[4096];
std::pmr::monotonic_buffer_resource recurso{buffer, sizeof buffer};
std::pmr::vector<int> datos{&recurso};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-15-5-codigo-ejemplo-previsto"></a>

### 13.15.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/15_allocators_std_pmr_y_estrategias_de_memoria.cpp`

El código completo deberá aislar **Allocators, std::pmr y estrategias de memoria** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-15-6-buenas-practicas"></a>

### 13.15.6. Buenas prácticas

Usar allocators personalizados solo después de medir que la estrategia de asignación es relevante.

<a id="13-15-7-errores-frecuentes"></a>

### 13.15.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="13-15-8-mini-resumen"></a>

### 13.15.8. Mini resumen

- **Qué es:** Allocators, std::pmr y estrategias de memoria.
- **Idea central:** La biblioteca estándar permite separar una estructura de datos de la estrategia de asignación.
- **Recordatorio:** Allocator model.
- **Recordatorio:** std::pmr::memory_resource.
- **Recordatorio:** monotonic_buffer_resource.
- **Recordatorio:** pmr::vector.

<a id="13-15-9-conexiones-con-otros-apartados"></a>

### 13.15.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.14. Unions, bit-fields, endianness y representación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-14-unions-bit-fields-endianness-y-representacion) | Es el concepto anterior y aporta el contexto inmediato para **Allocators, std::pmr y estrategias de memoria**. |
| [13.16. volatile y acceso a hardware: qué garantiza y qué no](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-16-volatile-y-acceso-a-hardware-que-garantiza-y-que-no) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-15-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.15.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-15-11-siguiente-lectura-recomendada"></a>

### 13.15.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [13.16. volatile y acceso a hardware: qué garantiza y qué no](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-16-volatile-y-acceso-a-hardware-que-garantiza-y-que-no)

---

<a id="13-16-volatile-y-acceso-a-hardware-que-garantiza-y-que-no"></a>

## 13.16. volatile y acceso a hardware: qué garantiza y qué no

> **Nivel orientativo:** 🔴 Avanzado

volatile indica que ciertos accesos deben tratarse como observables según las reglas del lenguaje, pero no proporciona sincronización entre threads ni sustituye a atomics. Su uso moderno aparece sobre todo en contextos de bajo nivel y hardware, que tendrán repositorios especializados.

<a id="13-16-1-idea-intuitiva-y-objetivo"></a>

### 13.16.1. Idea intuitiva y objetivo

volatile indica que ciertos accesos deben tratarse como observables según las reglas del lenguaje, pero no proporciona sincronización entre threads ni sustituye a atomics. Su uso moderno aparece sobre todo en contextos de bajo nivel y hardware, que tendrán repositorios especializados.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="13-16-2-conceptos-fundamentales"></a>

### 13.16.2. Conceptos fundamentales

- **volatile-qualified access.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **no atomicidad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **no mutex.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **hardware/embedded como contexto.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="13-16-3-como-interpretar-este-concepto-en-cpp"></a>

### 13.16.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="13-16-4-ejemplo-minimo"></a>

### 13.16.4. Ejemplo mínimo

```cpp
volatile std::uint32_t* registro = /* dirección proporcionada por la plataforma */ nullptr;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="13-16-5-codigo-ejemplo-previsto"></a>

### 13.16.5. Código ejemplo previsto

**Ruta prevista:** `C++/13_modelo_avanzado_del_lenguaje_y_cpp20/16_volatile_y_acceso_a_hardware_que_garantiza_y_que_no.cpp`

El código completo deberá aislar **volatile y acceso a hardware: qué garantiza y qué no** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="13-16-6-buenas-practicas"></a>

### 13.16.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="13-16-7-errores-frecuentes"></a>

### 13.16.7. Errores frecuentes

Usar volatile como mecanismo de concurrencia entre threads.

<a id="13-16-8-mini-resumen"></a>

### 13.16.8. Mini resumen

- **Qué es:** volatile y acceso a hardware: qué garantiza y qué no.
- **Idea central:** volatile indica que ciertos accesos deben tratarse como observables según las reglas del lenguaje, pero no proporciona sincronización entre threads ni sustituye a atomics.
- **Recordatorio:** volatile-qualified access.
- **Recordatorio:** no atomicidad.
- **Recordatorio:** no mutex.
- **Recordatorio:** hardware/embedded como contexto.

<a id="13-16-9-conexiones-con-otros-apartados"></a>

### 13.16.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [13.15. Allocators, std::pmr y estrategias de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-allocators-std-pmr-y-estrategias-de-memoria) | Es el concepto anterior y aporta el contexto inmediato para **volatile y acceso a hardware: qué garantiza y qué no**. |
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Conecta este concepto con **Rendimiento, coste y diseño eficiente**, donde la misma base se utiliza desde otra perspectiva. |

<a id="13-16-10-posibles-relaciones-con-otras-disciplinas"></a>

### 13.16.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="13-16-11-siguiente-lectura-recomendada"></a>

### 13.16.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [14. Compiladores, CMake y estructura de proyectos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-compiladores-cmake-y-estructura-de-proyectos)

---

## 🧠 Qué deberías saber después del apartado 13

- [ ] Puedo explicar **13.1. lvalue, xvalue, prvalue y glvalue** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.2. Rvalue references y reference collapsing** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.3. std::move, std::forward y perfect forwarding** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.4. Temporales, lifetime extension y dangling** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.5. Copy elision y RVO** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.6. Object representation, padding y alineamiento** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.7. Aliasing, reinterpret_cast y acceso a bytes** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.8. Placement new y gestión manual de lifetime** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.9. constexpr avanzada y programación en compilación** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.10. Coroutines C++20** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.11. Attributes y metainformación del compilador** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.12. Spaceship operator <=> y comparaciones** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.13. User-defined literals** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.14. Unions, bit-fields, endianness y representación** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.15. Allocators, std::pmr y estrategias de memoria** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **13.16. volatile y acceso a hardware: qué garantiza y qué no** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#13-modelo-avanzado-del-lenguaje-y-cpp20)
---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [C++ (8) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8))

La siguiente página continúa con:

- **14. Compiladores, CMake y estructura de proyectos**
- **14.1. Opciones de compilación útiles**

> **Siguiente lectura recomendada:**  
> [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles)

---

[⬆️ Volver al índice de esta página](#indice-pagina-7)  
[⬅️ Volver a la página anterior](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6))  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
