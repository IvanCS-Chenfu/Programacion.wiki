<a id="inicio-pagina-5"></a>

# C++ (5)

> Continuación de la hoja **C++**. Esta página contiene los apartados **9 a 10**.

## ⬅️ Páginas anteriores

- [Volver a la página 1 de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Volver a C++ (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4))

## ➡️ Página siguiente

- [Ir a C++ (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6))

---

<a id="indice-pagina-5"></a>

## 📑 Índice de esta página

9. **[Iteradores, algoritmos, lambdas y ranges](#9-iteradores-algoritmos-lambdas-y-ranges)**
   - [9.1. Modelo de iteradores](#9-1-modelo-de-iteradores)
   - [9.2. Algoritmos no modificadores](#9-2-algoritmos-no-modificadores)
   - [9.3. Algoritmos modificadores y ordenación](#9-3-algoritmos-modificadores-y-ordenacion)
   - [9.4. Lambdas en profundidad](#9-4-lambdas-en-profundidad)
   - [9.5. Ranges C++20](#9-5-ranges-cpp20)
   - [9.6. Views y evaluación perezosa](#9-6-views-y-evaluacion-perezosa)
   - [9.7. Complejidad y elección de herramientas](#9-7-complejidad-y-eleccion-de-herramientas)
10. **[Templates, concepts y metaprogramación](#10-templates-concepts-y-metaprogramacion)**
   - [10.1. Function templates y class templates](#10-1-function-templates-y-class-templates)
   - [10.2. Deducción, CTAD y deduction guides](#10-2-deduccion-ctad-y-deduction-guides)
   - [10.3. Especialización y partial specialization](#10-3-especializacion-y-partial-specialization)
   - [10.4. Parameter packs y variadic templates](#10-4-parameter-packs-y-variadic-templates)
   - [10.5. Fold expressions](#10-5-fold-expressions)
   - [10.6. Type traits y programación en compilación](#10-6-type-traits-y-programacion-en-compilacion)
   - [10.7. SFINAE y std::enable_if](#10-7-sfinae-y-std-enable-if)
   - [10.8. Concepts y requires](#10-8-concepts-y-requires)
   - [10.9. Perfect forwarding y std::forward](#10-9-perfect-forwarding-y-std-forward)
   - [10.10. Metaprogramación avanzada, CRTP y técnicas de diseño](#10-10-metaprogramacion-avanzada-crtp-y-tecnicas-de-diseno)

---

<a id="9-iteradores-algoritmos-lambdas-y-ranges"></a>

# 9. Iteradores, algoritmos, lambdas y ranges

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Iteradores, algoritmos, lambdas y ranges**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Algorithms](https://en.cppreference.com/w/cpp/algorithm) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Iteradores, algoritmos, lambdas y ranges**.
- [cppreference — Iterators](https://en.cppreference.com/w/cpp/iterator) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Iteradores, algoritmos, lambdas y ranges**.
- [cppreference — Ranges](https://en.cppreference.com/w/cpp/ranges) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Iteradores, algoritmos, lambdas y ranges**.

La STL separa datos y algoritmos mediante iteradores y, desde C++20, ranges y views. El objetivo es aprender a componer operaciones de biblioteca sin reimplementar algoritmos genéricos.

Este bloque agrupa los conceptos **9.1–9.7**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["9. Iteradores, algoritmos, lambdas y ranges"]
    MAIN --> T1["9.1. Modelo de iteradores"]
    MAIN --> T2["9.2. Algoritmos no modificadores"]
    MAIN --> T3["9.3. Algoritmos modificadores y ordenación"]
    MAIN --> T4["9.4. Lambdas en profundidad"]
    MAIN --> T5["9.5. Ranges C++20"]
    MAIN --> T6["9.6. Views y evaluación perezosa"]
    MAIN --> T7["9.7. Complejidad y elección de herramientas"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-iteradores-algoritmos-lambdas-y-ranges" "Ir al apartado 9"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores" "Ir a 9.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-algoritmos-no-modificadores" "Ir a 9.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-algoritmos-modificadores-y-ordenacion" "Ir a 9.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-lambdas-en-profundidad" "Ir a 9.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-ranges-cpp20" "Ir a 9.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-views-y-evaluacion-perezosa" "Ir a 9.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-7-complejidad-y-eleccion-de-herramientas" "Ir a 9.7"
```

<a id="9-1-modelo-de-iteradores"></a>

## 9.1. Modelo de iteradores

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Un iterador generaliza la idea de posición dentro de una secuencia. begin y end delimitan un rango medio abierto [begin,end), patrón que permite representar también secuencias vacías.

<a id="9-1-1-idea-intuitiva-y-objetivo"></a>

### 9.1.1. Idea intuitiva y objetivo

Un iterador generaliza la idea de posición dentro de una secuencia. begin y end delimitan un rango medio abierto [begin,end), patrón que permite representar también secuencias vacías.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="9-1-2-conceptos-fundamentales"></a>

### 9.1.2. Conceptos fundamentales

- **dereference.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **increment.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **sentinel/end.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **categorías de iterador.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **invalidación.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="9-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 9.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="9-1-4-ejemplo-minimo"></a>

### 9.1.4. Ejemplo mínimo

```cpp
for (auto it = datos.begin(); it != datos.end(); ++it) {
    std::cout << *it << "\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="9-1-5-codigo-ejemplo-previsto"></a>

### 9.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/09_iteradores_algoritmos_lambdas_y_ranges/01_modelo_de_iteradores.cpp`

El código completo deberá aislar **Modelo de iteradores** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="9-1-6-buenas-practicas"></a>

### 9.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="9-1-7-errores-frecuentes"></a>

### 9.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="9-1-8-mini-resumen"></a>

### 9.1.8. Mini resumen

- **Qué es:** Modelo de iteradores.
- **Idea central:** Un iterador generaliza la idea de posición dentro de una secuencia.
- **Recordatorio:** dereference.
- **Recordatorio:** increment.
- **Recordatorio:** sentinel/end.
- **Recordatorio:** categorías de iterador.

<a id="9-1-9-conexiones-con-otros-apartados"></a>

### 9.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [9.2. Algoritmos no modificadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-algoritmos-no-modificadores) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="9-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 9.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="9-1-11-siguiente-lectura-recomendada"></a>

### 9.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [9.2. Algoritmos no modificadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-algoritmos-no-modificadores)

---

<a id="9-2-algoritmos-no-modificadores"></a>

## 9.2. Algoritmos no modificadores

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

find, count, all_of, any_of y similares expresan consultas sobre rangos. Usarlos hace visible la intención y reduce bucles manuales propensos a errores.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N9_2["9.2. Algoritmos no modificadores"]
    N9_2 --> N9_2_1["9.2.1. Idea intuitiva y objetivo"]
    N9_2_1 --> N9_2_2["9.2.2. Conceptos fundamentales"]
    N9_2_2 --> N9_2_3["9.2.3. Cómo interpretar este concepto en C++"]
    N9_2_3 --> N9_2_4["9.2.4. Ejemplo mínimo"]
    N9_2_4 --> N9_2_5["9.2.5. Código ejemplo previsto"]
    N9_2_5 --> N9_2_6["9.2.6. Buenas prácticas"]
    N9_2_6 --> N9_2_7["9.2.7. Errores frecuentes"]
    N9_2_7 --> N9_2_8["9.2.8. Mini resumen"]
    N9_2_8 --> N9_2_9["9.2.9. Conexiones con otros apartados"]
    N9_2_9 --> N9_2_10["9.2.10. Posibles relaciones con otras disciplinas"]
    N9_2_10 --> N9_2_11["9.2.11. Siguiente lectura recomendada"]
    click N9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-algoritmos-no-modificadores"
    click N9_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-1-idea-intuitiva-y-objetivo"
    click N9_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-2-conceptos-fundamentales"
    click N9_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-3-como-interpretar-este-concepto-en-cpp"
    click N9_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-4-ejemplo-minimo"
    click N9_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-5-codigo-ejemplo-previsto"
    click N9_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-6-buenas-practicas"
    click N9_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-7-errores-frecuentes"
    click N9_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-8-mini-resumen"
    click N9_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-9-conexiones-con-otros-apartados"
    click N9_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-10-posibles-relaciones-con-otras-disciplinas"
    click N9_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-11-siguiente-lectura-recomendada"
```

<a id="9-2-1-idea-intuitiva-y-objetivo"></a>

### 9.2.1. Idea intuitiva y objetivo

find, count, all_of, any_of y similares expresan consultas sobre rangos. Usarlos hace visible la intención y reduce bucles manuales propensos a errores.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="9-2-2-conceptos-fundamentales"></a>

### 9.2.2. Conceptos fundamentales

- **find/find_if.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **count/count_if.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **all_of/any_of/none_of.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="9-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 9.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="9-2-4-ejemplo-minimo"></a>

### 9.2.4. Ejemplo mínimo

```cpp
auto it = std::find_if(v.begin(), v.end(), [](double x){ return x < 0.0; });
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="9-2-5-codigo-ejemplo-previsto"></a>

### 9.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/09_iteradores_algoritmos_lambdas_y_ranges/02_algoritmos_no_modificadores.cpp`

El código completo deberá aislar **Algoritmos no modificadores** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="9-2-6-buenas-practicas"></a>

### 9.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="9-2-7-errores-frecuentes"></a>

### 9.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="9-2-8-mini-resumen"></a>

### 9.2.8. Mini resumen

- **Qué es:** Algoritmos no modificadores.
- **Idea central:** find, count, all_of, any_of y similares expresan consultas sobre rangos.
- **Recordatorio:** find/find_if.
- **Recordatorio:** count/count_if.
- **Recordatorio:** all_of/any_of/none_of.

<a id="9-2-9-conexiones-con-otros-apartados"></a>

### 9.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Es el concepto anterior y aporta el contexto inmediato para **Algoritmos no modificadores**. |
| [9.3. Algoritmos modificadores y ordenación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-algoritmos-modificadores-y-ordenacion) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="9-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 9.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="9-2-11-siguiente-lectura-recomendada"></a>

### 9.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [9.3. Algoritmos modificadores y ordenación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-algoritmos-modificadores-y-ordenacion)

---

<a id="9-3-algoritmos-modificadores-y-ordenacion"></a>

## 9.3. Algoritmos modificadores y ordenación

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

copy, transform, remove, sort y otros operan mediante contratos definidos. El patrón erase-remove debe reconocerse en C++20, aunque algunas APIs modernas ofrecen funciones auxiliares.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N9_3["9.3. Algoritmos modificadores y ordenación"]
    N9_3 --> N9_3_1["9.3.1. Idea intuitiva y objetivo"]
    N9_3_1 --> N9_3_2["9.3.2. Conceptos fundamentales"]
    N9_3_2 --> N9_3_3["9.3.3. Cómo interpretar este concepto en C++"]
    N9_3_3 --> N9_3_4["9.3.4. Ejemplo mínimo"]
    N9_3_4 --> N9_3_5["9.3.5. Código ejemplo previsto"]
    N9_3_5 --> N9_3_6["9.3.6. Buenas prácticas"]
    N9_3_6 --> N9_3_7["9.3.7. Errores frecuentes"]
    N9_3_7 --> N9_3_8["9.3.8. Mini resumen"]
    N9_3_8 --> N9_3_9["9.3.9. Conexiones con otros apartados"]
    N9_3_9 --> N9_3_10["9.3.10. Posibles relaciones con otras disciplinas"]
    N9_3_10 --> N9_3_11["9.3.11. Siguiente lectura recomendada"]
    click N9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-algoritmos-modificadores-y-ordenacion"
    click N9_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-1-idea-intuitiva-y-objetivo"
    click N9_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-2-conceptos-fundamentales"
    click N9_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-3-como-interpretar-este-concepto-en-cpp"
    click N9_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-4-ejemplo-minimo"
    click N9_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-5-codigo-ejemplo-previsto"
    click N9_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-6-buenas-practicas"
    click N9_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-7-errores-frecuentes"
    click N9_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-8-mini-resumen"
    click N9_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-9-conexiones-con-otros-apartados"
    click N9_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-10-posibles-relaciones-con-otras-disciplinas"
    click N9_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-11-siguiente-lectura-recomendada"
```

<a id="9-3-1-idea-intuitiva-y-objetivo"></a>

### 9.3.1. Idea intuitiva y objetivo

copy, transform, remove, sort y otros operan mediante contratos definidos. El patrón erase-remove debe reconocerse en C++20, aunque algunas APIs modernas ofrecen funciones auxiliares.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="9-3-2-conceptos-fundamentales"></a>

### 9.3.2. Conceptos fundamentales

- **transform.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **copy.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **remove.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **erase.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **sort.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **stable_sort.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="9-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 9.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="9-3-4-ejemplo-minimo"></a>

### 9.3.4. Ejemplo mínimo

```cpp
std::ranges::sort(datos);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="9-3-5-codigo-ejemplo-previsto"></a>

### 9.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/09_iteradores_algoritmos_lambdas_y_ranges/03_algoritmos_modificadores_y_ordenacion.cpp`

El código completo deberá aislar **Algoritmos modificadores y ordenación** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="9-3-6-buenas-practicas"></a>

### 9.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="9-3-7-errores-frecuentes"></a>

### 9.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="9-3-8-mini-resumen"></a>

### 9.3.8. Mini resumen

- **Qué es:** Algoritmos modificadores y ordenación.
- **Idea central:** copy, transform, remove, sort y otros operan mediante contratos definidos.
- **Recordatorio:** transform.
- **Recordatorio:** copy.
- **Recordatorio:** remove.
- **Recordatorio:** erase.

<a id="9-3-9-conexiones-con-otros-apartados"></a>

### 9.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [9.2. Algoritmos no modificadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-algoritmos-no-modificadores) | Es el concepto anterior y aporta el contexto inmediato para **Algoritmos modificadores y ordenación**. |
| [9.4. Lambdas en profundidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-lambdas-en-profundidad) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="9-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 9.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="9-3-11-siguiente-lectura-recomendada"></a>

### 9.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [9.4. Lambdas en profundidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-lambdas-en-profundidad)

---

<a id="9-4-lambdas-en-profundidad"></a>

## 9.4. Lambdas en profundidad

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Una lambda crea un objeto función anónimo. Las capturas determinan qué contexto forma parte del cierre y si se copia o referencia, por lo que también tienen implicaciones de lifetime.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N9_4["9.4. Lambdas en profundidad"]
    N9_4 --> N9_4_1["9.4.1. Idea intuitiva y objetivo"]
    N9_4_1 --> N9_4_2["9.4.2. Conceptos fundamentales"]
    N9_4_2 --> N9_4_3["9.4.3. Cómo interpretar este concepto en C++"]
    N9_4_3 --> N9_4_4["9.4.4. Ejemplo mínimo"]
    N9_4_4 --> N9_4_5["9.4.5. Código ejemplo previsto"]
    N9_4_5 --> N9_4_6["9.4.6. Buenas prácticas"]
    N9_4_6 --> N9_4_7["9.4.7. Errores frecuentes"]
    N9_4_7 --> N9_4_8["9.4.8. Mini resumen"]
    N9_4_8 --> N9_4_9["9.4.9. Conexiones con otros apartados"]
    N9_4_9 --> N9_4_10["9.4.10. Posibles relaciones con otras disciplinas"]
    N9_4_10 --> N9_4_11["9.4.11. Siguiente lectura recomendada"]
    click N9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-lambdas-en-profundidad"
    click N9_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-1-idea-intuitiva-y-objetivo"
    click N9_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-2-conceptos-fundamentales"
    click N9_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-3-como-interpretar-este-concepto-en-cpp"
    click N9_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-4-ejemplo-minimo"
    click N9_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-5-codigo-ejemplo-previsto"
    click N9_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-6-buenas-practicas"
    click N9_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-7-errores-frecuentes"
    click N9_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-8-mini-resumen"
    click N9_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-9-conexiones-con-otros-apartados"
    click N9_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-10-posibles-relaciones-con-otras-disciplinas"
    click N9_4_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-11-siguiente-lectura-recomendada"
```

<a id="9-4-1-idea-intuitiva-y-objetivo"></a>

### 9.4.1. Idea intuitiva y objetivo

Una lambda crea un objeto función anónimo. Las capturas determinan qué contexto forma parte del cierre y si se copia o referencia, por lo que también tienen implicaciones de lifetime.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="9-4-2-conceptos-fundamentales"></a>

### 9.4.2. Conceptos fundamentales

- **[].** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **[=].** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **[&].** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **capturas explícitas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **mutable.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **generic lambda.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **init-capture.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="9-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 9.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="9-4-4-ejemplo-minimo"></a>

### 9.4.4. Ejemplo mínimo

```cpp
auto escalar = [factor = 2.0](double x) { return factor * x; };
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="9-4-5-codigo-ejemplo-previsto"></a>

### 9.4.5. Código ejemplo previsto

**Ruta prevista:** `C++/09_iteradores_algoritmos_lambdas_y_ranges/04_lambdas_en_profundidad.cpp`

El código completo deberá aislar **Lambdas en profundidad** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="9-4-6-buenas-practicas"></a>

### 9.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="9-4-7-errores-frecuentes"></a>

### 9.4.7. Errores frecuentes

Capturar por referencia datos que morirán antes que la lambda.

---

<a id="9-4-8-mini-resumen"></a>

### 9.4.8. Mini resumen

- **Qué es:** Lambdas en profundidad.
- **Idea central:** Una lambda crea un objeto función anónimo.
- **Recordatorio:** [].
- **Recordatorio:** [=].
- **Recordatorio:** [&].
- **Recordatorio:** capturas explícitas.

<a id="9-4-9-conexiones-con-otros-apartados"></a>

### 9.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [9.3. Algoritmos modificadores y ordenación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-algoritmos-modificadores-y-ordenacion) | Es el concepto anterior y aporta el contexto inmediato para **Lambdas en profundidad**. |
| [9.5. Ranges C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-ranges-cpp20) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="9-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 9.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="9-4-11-siguiente-lectura-recomendada"></a>

### 9.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [9.5. Ranges C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-ranges-cpp20)

---

<a id="9-5-ranges-cpp20"></a>

## 9.5. Ranges C++20

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

La biblioteca ranges permite pasar rangos directamente, usar projections y mejorar composición y restricciones de tipos. No elimina los iteradores: construye una interfaz más segura sobre ellos.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N9_5["9.5. Ranges C++20"]
    N9_5 --> N9_5_1["9.5.1. Idea intuitiva y objetivo"]
    N9_5_1 --> N9_5_2["9.5.2. Conceptos fundamentales"]
    N9_5_2 --> N9_5_3["9.5.3. Cómo interpretar este concepto en C++"]
    N9_5_3 --> N9_5_4["9.5.4. Ejemplo mínimo"]
    N9_5_4 --> N9_5_5["9.5.5. Código ejemplo previsto"]
    N9_5_5 --> N9_5_6["9.5.6. Buenas prácticas"]
    N9_5_6 --> N9_5_7["9.5.7. Errores frecuentes"]
    N9_5_7 --> N9_5_8["9.5.8. Mini resumen"]
    N9_5_8 --> N9_5_9["9.5.9. Conexiones con otros apartados"]
    N9_5_9 --> N9_5_10["9.5.10. Posibles relaciones con otras disciplinas"]
    N9_5_10 --> N9_5_11["9.5.11. Siguiente lectura recomendada"]
    click N9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-ranges-cpp20"
    click N9_5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-1-idea-intuitiva-y-objetivo"
    click N9_5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-2-conceptos-fundamentales"
    click N9_5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-3-como-interpretar-este-concepto-en-cpp"
    click N9_5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-4-ejemplo-minimo"
    click N9_5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-5-codigo-ejemplo-previsto"
    click N9_5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-6-buenas-practicas"
    click N9_5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-7-errores-frecuentes"
    click N9_5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-8-mini-resumen"
    click N9_5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-9-conexiones-con-otros-apartados"
    click N9_5_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-10-posibles-relaciones-con-otras-disciplinas"
    click N9_5_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-11-siguiente-lectura-recomendada"
```

<a id="9-5-1-idea-intuitiva-y-objetivo"></a>

### 9.5.1. Idea intuitiva y objetivo

La biblioteca ranges permite pasar rangos directamente, usar projections y mejorar composición y restricciones de tipos. No elimina los iteradores: construye una interfaz más segura sobre ellos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="9-5-2-conceptos-fundamentales"></a>

### 9.5.2. Conceptos fundamentales

- **std::ranges::sort.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **range concepts.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **sentinels.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **projections.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="9-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 9.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="9-5-4-ejemplo-minimo"></a>

### 9.5.4. Ejemplo mínimo

```cpp
std::ranges::sort(personas, {}, &Persona::edad);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="9-5-5-codigo-ejemplo-previsto"></a>

### 9.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/09_iteradores_algoritmos_lambdas_y_ranges/05_ranges_cpp20.cpp`

El código completo deberá aislar **Ranges C++20** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="9-5-6-buenas-practicas"></a>

### 9.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="9-5-7-errores-frecuentes"></a>

### 9.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="9-5-8-mini-resumen"></a>

### 9.5.8. Mini resumen

- **Qué es:** Ranges C++20.
- **Idea central:** La biblioteca ranges permite pasar rangos directamente, usar projections y mejorar composición y restricciones de tipos.
- **Recordatorio:** std::ranges::sort.
- **Recordatorio:** range concepts.
- **Recordatorio:** sentinels.
- **Recordatorio:** projections.

<a id="9-5-9-conexiones-con-otros-apartados"></a>

### 9.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [9.4. Lambdas en profundidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-lambdas-en-profundidad) | Es el concepto anterior y aporta el contexto inmediato para **Ranges C++20**. |
| [9.6. Views y evaluación perezosa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-views-y-evaluacion-perezosa) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="9-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 9.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="9-5-11-siguiente-lectura-recomendada"></a>

### 9.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [9.6. Views y evaluación perezosa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-views-y-evaluacion-perezosa)

---

<a id="9-6-views-y-evaluacion-perezosa"></a>

## 9.6. Views y evaluación perezosa

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Las views describen transformaciones ligeras que normalmente no poseen los elementos. Pueden encadenarse y evaluarse al iterar, lo que reduce temporales pero exige entender lifetime.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N9_6["9.6. Views y evaluación perezosa"]
    N9_6 --> N9_6_1["9.6.1. Idea intuitiva y objetivo"]
    N9_6_1 --> N9_6_2["9.6.2. Conceptos fundamentales"]
    N9_6_2 --> N9_6_3["9.6.3. Cómo interpretar este concepto en C++"]
    N9_6_3 --> N9_6_4["9.6.4. Ejemplo mínimo"]
    N9_6_4 --> N9_6_5["9.6.5. Código ejemplo previsto"]
    N9_6_5 --> N9_6_6["9.6.6. Imágenes y resultado visual previstos"]
    N9_6_6 --> N9_6_7["9.6.7. Buenas prácticas"]
    N9_6_7 --> N9_6_8["9.6.8. Errores frecuentes"]
    N9_6_8 --> N9_6_9["9.6.9. Mini resumen"]
    N9_6_9 --> N9_6_10["9.6.10. Conexiones con otros apartados"]
    N9_6_10 --> N9_6_11["9.6.11. Posibles relaciones con otras disciplinas"]
    N9_6_11 --> N9_6_12["9.6.12. Siguiente lectura recomendada"]
    click N9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-views-y-evaluacion-perezosa"
    click N9_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-1-idea-intuitiva-y-objetivo"
    click N9_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-2-conceptos-fundamentales"
    click N9_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-3-como-interpretar-este-concepto-en-cpp"
    click N9_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-4-ejemplo-minimo"
    click N9_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-5-codigo-ejemplo-previsto"
    click N9_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-6-imagenes-y-resultado-visual-previstos"
    click N9_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-7-buenas-practicas"
    click N9_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-8-errores-frecuentes"
    click N9_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-9-mini-resumen"
    click N9_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-10-conexiones-con-otros-apartados"
    click N9_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-11-posibles-relaciones-con-otras-disciplinas"
    click N9_6_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-12-siguiente-lectura-recomendada"
```

<a id="9-6-1-idea-intuitiva-y-objetivo"></a>

### 9.6.1. Idea intuitiva y objetivo

Las views describen transformaciones ligeras que normalmente no poseen los elementos. Pueden encadenarse y evaluarse al iterar, lo que reduce temporales pero exige entender lifetime.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="9-6-2-conceptos-fundamentales"></a>

### 9.6.2. Conceptos fundamentales

- **views::filter.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **views::transform.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **views::take.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **lazy evaluation.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="9-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 9.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="9-6-4-ejemplo-minimo"></a>

### 9.6.4. Ejemplo mínimo

```cpp
auto positivos = datos
    | std::views::filter([](int x){ return x > 0; })
    | std::views::transform([](int x){ return x * x; });
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="9-6-5-codigo-ejemplo-previsto"></a>

### 9.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/09_iteradores_algoritmos_lambdas_y_ranges/06_views_y_evaluacion_perezosa.cpp`

El código completo deberá aislar **Views y evaluación perezosa** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="9-6-6-imagenes-y-resultado-visual-previstos"></a>

### 9.6.6. Imágenes y resultado visual previstos

Pipeline datos → filter → transform → consumidor.

**Ruta prevista:** `C++/assets/09_iteradores_algoritmos_lambdas_y_ranges/06_views_y_evaluacion_perezosa.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="9-6-7-buenas-practicas"></a>

### 9.6.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="9-6-8-errores-frecuentes"></a>

### 9.6.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="9-6-9-mini-resumen"></a>

### 9.6.9. Mini resumen

- **Qué es:** Views y evaluación perezosa.
- **Idea central:** Las views describen transformaciones ligeras que normalmente no poseen los elementos.
- **Recordatorio:** views::filter.
- **Recordatorio:** views::transform.
- **Recordatorio:** views::take.
- **Recordatorio:** lazy evaluation.

<a id="9-6-10-conexiones-con-otros-apartados"></a>

### 9.6.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [9.5. Ranges C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-ranges-cpp20) | Es el concepto anterior y aporta el contexto inmediato para **Views y evaluación perezosa**. |
| [9.7. Complejidad y elección de herramientas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-7-complejidad-y-eleccion-de-herramientas) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="9-6-11-posibles-relaciones-con-otras-disciplinas"></a>

### 9.6.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="9-6-12-siguiente-lectura-recomendada"></a>

### 9.6.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [9.7. Complejidad y elección de herramientas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-7-complejidad-y-eleccion-de-herramientas)

---

<a id="9-7-complejidad-y-eleccion-de-herramientas"></a>

## 9.7. Complejidad y elección de herramientas

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

La referencia de cada algoritmo expresa requisitos y complejidad. Esta wiki enseña a leer esos contratos, mientras que la teoría de algoritmos se desarrollará fuera de este repositorio.

<a id="9-7-1-idea-intuitiva-y-objetivo"></a>

### 9.7.1. Idea intuitiva y objetivo

La referencia de cada algoritmo expresa requisitos y complejidad. Esta wiki enseña a leer esos contratos, mientras que la teoría de algoritmos se desarrollará fuera de este repositorio.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="9-7-2-conceptos-fundamentales"></a>

### 9.7.2. Conceptos fundamentales

- **Big-O como contrato práctico.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **precondiciones.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **requisitos de iterador.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **medir antes de optimizar.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="9-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 9.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="9-7-4-codigo-ejemplo-previsto"></a>

### 9.7.4. Código ejemplo previsto

**Ruta prevista:** `C++/09_iteradores_algoritmos_lambdas_y_ranges/07_complejidad_y_eleccion_de_herramientas.cpp`

El código completo deberá aislar **Complejidad y elección de herramientas** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="9-7-5-buenas-practicas"></a>

### 9.7.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="9-7-6-errores-frecuentes"></a>

### 9.7.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="9-7-7-mini-resumen"></a>

### 9.7.7. Mini resumen

- **Qué es:** Complejidad y elección de herramientas.
- **Idea central:** La referencia de cada algoritmo expresa requisitos y complejidad.
- **Recordatorio:** Big-O como contrato práctico.
- **Recordatorio:** precondiciones.
- **Recordatorio:** requisitos de iterador.
- **Recordatorio:** medir antes de optimizar.

<a id="9-7-8-conexiones-con-otros-apartados"></a>

### 9.7.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [9.6. Views y evaluación perezosa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-views-y-evaluacion-perezosa) | Es el concepto anterior y aporta el contexto inmediato para **Complejidad y elección de herramientas**. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="9-7-9-posibles-relaciones-con-otras-disciplinas"></a>

### 9.7.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="9-7-10-siguiente-lectura-recomendada"></a>

### 9.7.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10. Templates, concepts y metaprogramación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-templates-concepts-y-metaprogramacion)

---

## 🧠 Qué deberías saber después del apartado 9

- [ ] Puedo explicar **9.1. Modelo de iteradores** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **9.2. Algoritmos no modificadores** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **9.3. Algoritmos modificadores y ordenación** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **9.4. Lambdas en profundidad** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **9.5. Ranges C++20** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **9.6. Views y evaluación perezosa** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **9.7. Complejidad y elección de herramientas** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#9-iteradores-algoritmos-lambdas-y-ranges)

---

<a id="10-templates-concepts-y-metaprogramacion"></a>

# 10. Templates, concepts y metaprogramación

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Templates, concepts y metaprogramación**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Templates](https://en.cppreference.com/w/cpp/language/templates) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Templates, concepts y metaprogramación**.
- [cppreference — Concepts](https://en.cppreference.com/w/cpp/language/constraints) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Templates, concepts y metaprogramación**.
- [cppreference — Type traits](https://en.cppreference.com/w/cpp/meta) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Templates, concepts y metaprogramación**.

La programación genérica es una de las características definitorias de C++. Se estudia desde templates básicos hasta técnicas avanzadas, manteniendo como objetivo principal expresar restricciones y generar código verificable.

Este bloque agrupa los conceptos **10.1–10.10**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["10. Templates, concepts y metaprogramación"]
    MAIN --> T1["10.1. Function templates y class templates"]
    MAIN --> T2["10.2. Deducción, CTAD y deduction guides"]
    MAIN --> T3["10.3. Especialización y partial specialization"]
    MAIN --> T4["10.4. Parameter packs y variadic templates"]
    MAIN --> T5["10.5. Fold expressions"]
    MAIN --> T6["10.6. Type traits y programación en compilación"]
    MAIN --> T7["10.7. SFINAE y std::enable_if"]
    MAIN --> T8["10.8. Concepts y requires"]
    MAIN --> T9["10.9. Perfect forwarding y std::forward"]
    MAIN --> T10["10.10. Metaprogramación avanzada, CRTP y técnicas de diseño"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-templates-concepts-y-metaprogramacion" "Ir al apartado 10"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates" "Ir a 10.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-2-deduccion-ctad-y-deduction-guides" "Ir a 10.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-3-especializacion-y-partial-specialization" "Ir a 10.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-parameter-packs-y-variadic-templates" "Ir a 10.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-5-fold-expressions" "Ir a 10.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-6-type-traits-y-programacion-en-compilacion" "Ir a 10.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-sfinae-y-std-enable-if" "Ir a 10.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-concepts-y-requires" "Ir a 10.8"
    click T9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-perfect-forwarding-y-std-forward" "Ir a 10.9"
    click T10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-10-metaprogramacion-avanzada-crtp-y-tecnicas-de-diseno" "Ir a 10.10"
```

<a id="10-1-function-templates-y-class-templates"></a>

## 10.1. Function templates y class templates

> **Nivel orientativo:** 🔴 Avanzado

Un template describe una familia de funciones o tipos parametrizados. La instanciación produce entidades concretas para argumentos específicos.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N10_1["10.1. Function templates y class templates"]
    N10_1 --> N10_1_1["10.1.1. Idea intuitiva y objetivo"]
    N10_1_1 --> N10_1_2["10.1.2. Conceptos fundamentales"]
    N10_1_2 --> N10_1_3["10.1.3. Cómo interpretar este concepto en C++"]
    N10_1_3 --> N10_1_4["10.1.4. Ejemplo mínimo"]
    N10_1_4 --> N10_1_5["10.1.5. Código ejemplo previsto"]
    N10_1_5 --> N10_1_6["10.1.6. Buenas prácticas"]
    N10_1_6 --> N10_1_7["10.1.7. Errores frecuentes"]
    N10_1_7 --> N10_1_8["10.1.8. Mini resumen"]
    N10_1_8 --> N10_1_9["10.1.9. Conexiones con otros apartados"]
    N10_1_9 --> N10_1_10["10.1.10. Posibles relaciones con otras disciplinas"]
    N10_1_10 --> N10_1_11["10.1.11. Siguiente lectura recomendada"]
    click N10_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates"
    click N10_1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-1-idea-intuitiva-y-objetivo"
    click N10_1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-2-conceptos-fundamentales"
    click N10_1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-3-como-interpretar-este-concepto-en-cpp"
    click N10_1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-4-ejemplo-minimo"
    click N10_1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-5-codigo-ejemplo-previsto"
    click N10_1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-6-buenas-practicas"
    click N10_1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-7-errores-frecuentes"
    click N10_1_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-8-mini-resumen"
    click N10_1_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-9-conexiones-con-otros-apartados"
    click N10_1_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-10-posibles-relaciones-con-otras-disciplinas"
    click N10_1_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-11-siguiente-lectura-recomendada"
```

<a id="10-1-1-idea-intuitiva-y-objetivo"></a>

### 10.1.1. Idea intuitiva y objetivo

Un template describe una familia de funciones o tipos parametrizados. La instanciación produce entidades concretas para argumentos específicos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-1-2-conceptos-fundamentales"></a>

### 10.1.2. Conceptos fundamentales

- **template<typename T>.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **instanciación.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **deducción.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **class template.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-1-4-ejemplo-minimo"></a>

### 10.1.4. Ejemplo mínimo

```cpp
template<typename T>
T maximo(T a, T b) { return a < b ? b : a; }
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="10-1-5-codigo-ejemplo-previsto"></a>

### 10.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/01_function_templates_y_class_templates.cpp`

El código completo deberá aislar **Function templates y class templates** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-1-6-buenas-practicas"></a>

### 10.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="10-1-7-errores-frecuentes"></a>

### 10.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="10-1-8-mini-resumen"></a>

### 10.1.8. Mini resumen

- **Qué es:** Function templates y class templates.
- **Idea central:** Un template describe una familia de funciones o tipos parametrizados.
- **Recordatorio:** template<typename T>.
- **Recordatorio:** instanciación.
- **Recordatorio:** deducción.
- **Recordatorio:** class template.

<a id="10-1-9-conexiones-con-otros-apartados"></a>

### 10.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.2. Deducción, CTAD y deduction guides](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-2-deduccion-ctad-y-deduction-guides) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 10.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-1-11-siguiente-lectura-recomendada"></a>

### 10.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10.2. Deducción, CTAD y deduction guides](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-2-deduccion-ctad-y-deduction-guides)

---

<a id="10-2-deduccion-ctad-y-deduction-guides"></a>

## 10.2. Deducción, CTAD y deduction guides

> **Nivel orientativo:** 🔴 Avanzado

El compilador puede deducir argumentos de template desde parámetros de función y, en ciertos casos, desde constructores de clases. Los deduction guides permiten controlar esta deducción.

<a id="10-2-1-idea-intuitiva-y-objetivo"></a>

### 10.2.1. Idea intuitiva y objetivo

El compilador puede deducir argumentos de template desde parámetros de función y, en ciertos casos, desde constructores de clases. Los deduction guides permiten controlar esta deducción.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-2-2-conceptos-fundamentales"></a>

### 10.2.2. Conceptos fundamentales

- **template argument deduction.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **CTAD.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **deduction guide.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **fallos de deducción.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-2-4-ejemplo-minimo"></a>

### 10.2.4. Ejemplo mínimo

```cpp
std::pair p{1, 2.5}; // std::pair<int, double>
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="10-2-5-codigo-ejemplo-previsto"></a>

### 10.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/02_deduccion_ctad_y_deduction_guides.cpp`

El código completo deberá aislar **Deducción, CTAD y deduction guides** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-2-6-buenas-practicas"></a>

### 10.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="10-2-7-errores-frecuentes"></a>

### 10.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="10-2-8-mini-resumen"></a>

### 10.2.8. Mini resumen

- **Qué es:** Deducción, CTAD y deduction guides.
- **Idea central:** El compilador puede deducir argumentos de template desde parámetros de función y, en ciertos casos, desde constructores de clases.
- **Recordatorio:** template argument deduction.
- **Recordatorio:** CTAD.
- **Recordatorio:** deduction guide.
- **Recordatorio:** fallos de deducción.

<a id="10-2-9-conexiones-con-otros-apartados"></a>

### 10.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Es el concepto anterior y aporta el contexto inmediato para **Deducción, CTAD y deduction guides**. |
| [10.3. Especialización y partial specialization](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-3-especializacion-y-partial-specialization) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 10.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-2-11-siguiente-lectura-recomendada"></a>

### 10.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10.3. Especialización y partial specialization](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-3-especializacion-y-partial-specialization)

---

<a id="10-3-especializacion-y-partial-specialization"></a>

## 10.3. Especialización y partial specialization

> **Nivel orientativo:** 🔴 Avanzado

La especialización permite cambiar una implementación para ciertos argumentos. Las funciones y clases tienen reglas diferentes; sobrecargar suele ser preferible a especializar funciones cuando expresa mejor la intención.

<a id="10-3-1-idea-intuitiva-y-objetivo"></a>

### 10.3.1. Idea intuitiva y objetivo

La especialización permite cambiar una implementación para ciertos argumentos. Las funciones y clases tienen reglas diferentes; sobrecargar suele ser preferible a especializar funciones cuando expresa mejor la intención.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-3-2-conceptos-fundamentales"></a>

### 10.3.2. Conceptos fundamentales

- **full specialization.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **partial specialization de class templates.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **overload vs specialization.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-3-4-ejemplo-minimo"></a>

### 10.3.4. Ejemplo mínimo

```cpp
template<typename T> struct EsPuntero { static constexpr bool valor = false; };
template<typename T> struct EsPuntero<T*> { static constexpr bool valor = true; };
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="10-3-5-codigo-ejemplo-previsto"></a>

### 10.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/03_especializacion_y_partial_specialization.cpp`

El código completo deberá aislar **Especialización y partial specialization** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-3-6-buenas-practicas"></a>

### 10.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="10-3-7-errores-frecuentes"></a>

### 10.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="10-3-8-mini-resumen"></a>

### 10.3.8. Mini resumen

- **Qué es:** Especialización y partial specialization.
- **Idea central:** La especialización permite cambiar una implementación para ciertos argumentos.
- **Recordatorio:** full specialization.
- **Recordatorio:** partial specialization de class templates.
- **Recordatorio:** overload vs specialization.

<a id="10-3-9-conexiones-con-otros-apartados"></a>

### 10.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.2. Deducción, CTAD y deduction guides](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-2-deduccion-ctad-y-deduction-guides) | Es el concepto anterior y aporta el contexto inmediato para **Especialización y partial specialization**. |
| [10.4. Parameter packs y variadic templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-parameter-packs-y-variadic-templates) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 10.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-3-11-siguiente-lectura-recomendada"></a>

### 10.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10.4. Parameter packs y variadic templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-parameter-packs-y-variadic-templates)

---

<a id="10-4-parameter-packs-y-variadic-templates"></a>

## 10.4. Parameter packs y variadic templates

> **Nivel orientativo:** 🔴 Avanzado

Los parameter packs permiten recibir un número variable de tipos o valores en tiempo de compilación. Son la base de muchas utilidades genéricas modernas.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N10_4["10.4. Parameter packs y variadic templates"]
    N10_4 --> N10_4_1["10.4.1. Idea intuitiva y objetivo"]
    N10_4_1 --> N10_4_2["10.4.2. Conceptos fundamentales"]
    N10_4_2 --> N10_4_3["10.4.3. Cómo interpretar este concepto en C++"]
    N10_4_3 --> N10_4_4["10.4.4. Ejemplo mínimo"]
    N10_4_4 --> N10_4_5["10.4.5. Código ejemplo previsto"]
    N10_4_5 --> N10_4_6["10.4.6. Buenas prácticas"]
    N10_4_6 --> N10_4_7["10.4.7. Errores frecuentes"]
    N10_4_7 --> N10_4_8["10.4.8. Mini resumen"]
    N10_4_8 --> N10_4_9["10.4.9. Conexiones con otros apartados"]
    N10_4_9 --> N10_4_10["10.4.10. Posibles relaciones con otras disciplinas"]
    N10_4_10 --> N10_4_11["10.4.11. Siguiente lectura recomendada"]
    click N10_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-parameter-packs-y-variadic-templates"
    click N10_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-1-idea-intuitiva-y-objetivo"
    click N10_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-2-conceptos-fundamentales"
    click N10_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-3-como-interpretar-este-concepto-en-cpp"
    click N10_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-4-ejemplo-minimo"
    click N10_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-5-codigo-ejemplo-previsto"
    click N10_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-6-buenas-practicas"
    click N10_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-7-errores-frecuentes"
    click N10_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-8-mini-resumen"
    click N10_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-9-conexiones-con-otros-apartados"
    click N10_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-10-posibles-relaciones-con-otras-disciplinas"
    click N10_4_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-11-siguiente-lectura-recomendada"
```

<a id="10-4-1-idea-intuitiva-y-objetivo"></a>

### 10.4.1. Idea intuitiva y objetivo

Los parameter packs permiten recibir un número variable de tipos o valores en tiempo de compilación. Son la base de muchas utilidades genéricas modernas.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-4-2-conceptos-fundamentales"></a>

### 10.4.2. Conceptos fundamentales

- **typename... Ts.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **sizeof....** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **pack expansion.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **perfect forwarding.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-4-4-ejemplo-minimo"></a>

### 10.4.4. Ejemplo mínimo

```cpp
template<typename... Ts>
void imprimir(Ts&&... xs) {
    (std::cout << ... << xs) << "\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="10-4-5-codigo-ejemplo-previsto"></a>

### 10.4.5. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/04_parameter_packs_y_variadic_templates.cpp`

El código completo deberá aislar **Parameter packs y variadic templates** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-4-6-buenas-practicas"></a>

### 10.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="10-4-7-errores-frecuentes"></a>

### 10.4.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="10-4-8-mini-resumen"></a>

### 10.4.8. Mini resumen

- **Qué es:** Parameter packs y variadic templates.
- **Idea central:** Los parameter packs permiten recibir un número variable de tipos o valores en tiempo de compilación.
- **Recordatorio:** typename... Ts.
- **Recordatorio:** sizeof....
- **Recordatorio:** pack expansion.
- **Recordatorio:** perfect forwarding.

<a id="10-4-9-conexiones-con-otros-apartados"></a>

### 10.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.3. Especialización y partial specialization](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-3-especializacion-y-partial-specialization) | Es el concepto anterior y aporta el contexto inmediato para **Parameter packs y variadic templates**. |
| [10.5. Fold expressions](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-5-fold-expressions) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 10.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-4-11-siguiente-lectura-recomendada"></a>

### 10.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10.5. Fold expressions](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-5-fold-expressions)

---

<a id="10-5-fold-expressions"></a>

## 10.5. Fold expressions

> **Nivel orientativo:** 🔴 Avanzado

Una fold expression reduce un pack mediante un operador. Debe comprenderse qué variante es izquierda/derecha y qué ocurre con packs vacíos.

<a id="10-5-1-idea-intuitiva-y-objetivo"></a>

### 10.5.1. Idea intuitiva y objetivo

Una fold expression reduce un pack mediante un operador. Debe comprenderse qué variante es izquierda/derecha y qué ocurre con packs vacíos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-5-2-conceptos-fundamentales"></a>

### 10.5.2. Conceptos fundamentales

- **unary/binary fold.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **left/right fold.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **identidad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-5-4-ejemplo-minimo"></a>

### 10.5.4. Ejemplo mínimo

```cpp
template<typename... Ts>
auto suma(Ts... xs) { return (xs + ...); }
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="10-5-5-codigo-ejemplo-previsto"></a>

### 10.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/05_fold_expressions.cpp`

El código completo deberá aislar **Fold expressions** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-5-6-buenas-practicas"></a>

### 10.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="10-5-7-errores-frecuentes"></a>

### 10.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="10-5-8-mini-resumen"></a>

### 10.5.8. Mini resumen

- **Qué es:** Fold expressions.
- **Idea central:** Una fold expression reduce un pack mediante un operador.
- **Recordatorio:** unary/binary fold.
- **Recordatorio:** left/right fold.
- **Recordatorio:** identidad.

<a id="10-5-9-conexiones-con-otros-apartados"></a>

### 10.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.4. Parameter packs y variadic templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-parameter-packs-y-variadic-templates) | Es el concepto anterior y aporta el contexto inmediato para **Fold expressions**. |
| [10.6. Type traits y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-6-type-traits-y-programacion-en-compilacion) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 10.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-5-11-siguiente-lectura-recomendada"></a>

### 10.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10.6. Type traits y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-6-type-traits-y-programacion-en-compilacion)

---

<a id="10-6-type-traits-y-programacion-en-compilacion"></a>

## 10.6. Type traits y programación en compilación

> **Nivel orientativo:** 🔴 Avanzado

type_traits permite preguntar y transformar propiedades de tipos. Es una capa fundamental de muchas bibliotecas genéricas y de los propios concepts.

<a id="10-6-1-idea-intuitiva-y-objetivo"></a>

### 10.6.1. Idea intuitiva y objetivo

type_traits permite preguntar y transformar propiedades de tipos. Es una capa fundamental de muchas bibliotecas genéricas y de los propios concepts.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-6-2-conceptos-fundamentales"></a>

### 10.6.2. Conceptos fundamentales

- **is_same.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **is_integral.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **remove_reference.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **conditional.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **integral_constant.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-6-4-ejemplo-minimo"></a>

### 10.6.4. Ejemplo mínimo

```cpp
static_assert(std::is_integral_v<int>);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="10-6-5-codigo-ejemplo-previsto"></a>

### 10.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/06_type_traits_y_programacion_en_compilacion.cpp`

El código completo deberá aislar **Type traits y programación en compilación** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-6-6-buenas-practicas"></a>

### 10.6.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="10-6-7-errores-frecuentes"></a>

### 10.6.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="10-6-8-mini-resumen"></a>

### 10.6.8. Mini resumen

- **Qué es:** Type traits y programación en compilación.
- **Idea central:** type_traits permite preguntar y transformar propiedades de tipos.
- **Recordatorio:** is_same.
- **Recordatorio:** is_integral.
- **Recordatorio:** remove_reference.
- **Recordatorio:** conditional.

<a id="10-6-9-conexiones-con-otros-apartados"></a>

### 10.6.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.5. Fold expressions](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-5-fold-expressions) | Es el concepto anterior y aporta el contexto inmediato para **Type traits y programación en compilación**. |
| [10.7. SFINAE y std::enable_if](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-sfinae-y-std-enable-if) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-6-10-posibles-relaciones-con-otras-disciplinas"></a>

### 10.6.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-6-11-siguiente-lectura-recomendada"></a>

### 10.6.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10.7. SFINAE y std::enable_if](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-sfinae-y-std-enable-if)

---

<a id="10-7-sfinae-y-std-enable-if"></a>

## 10.7. SFINAE y std::enable_if

> **Nivel orientativo:** 🔴 Avanzado

SFINAE fue durante años una técnica central para retirar candidatos inválidos de la resolución de sobrecarga. Sigue siendo necesario leerlo en código existente, aunque concepts suele producir interfaces y diagnósticos más claros.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N10_7["10.7. SFINAE y std::enable_if"]
    N10_7 --> N10_7_1["10.7.1. Idea intuitiva y objetivo"]
    N10_7_1 --> N10_7_2["10.7.2. Conceptos fundamentales"]
    N10_7_2 --> N10_7_3["10.7.3. Cómo interpretar este concepto en C++"]
    N10_7_3 --> N10_7_4["10.7.4. Código ejemplo previsto"]
    N10_7_4 --> N10_7_5["10.7.5. Buenas prácticas"]
    N10_7_5 --> N10_7_6["10.7.6. Errores frecuentes"]
    N10_7_6 --> N10_7_7["10.7.7. Mini resumen"]
    N10_7_7 --> N10_7_8["10.7.8. Conexiones con otros apartados"]
    N10_7_8 --> N10_7_9["10.7.9. Posibles relaciones con otras disciplinas"]
    N10_7_9 --> N10_7_10["10.7.10. Siguiente lectura recomendada"]
    click N10_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-sfinae-y-std-enable-if"
    click N10_7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-1-idea-intuitiva-y-objetivo"
    click N10_7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-2-conceptos-fundamentales"
    click N10_7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-3-como-interpretar-este-concepto-en-cpp"
    click N10_7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-4-codigo-ejemplo-previsto"
    click N10_7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-5-buenas-practicas"
    click N10_7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-6-errores-frecuentes"
    click N10_7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-7-mini-resumen"
    click N10_7_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-8-conexiones-con-otros-apartados"
    click N10_7_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-9-posibles-relaciones-con-otras-disciplinas"
    click N10_7_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-10-siguiente-lectura-recomendada"
```

<a id="10-7-1-idea-intuitiva-y-objetivo"></a>

### 10.7.1. Idea intuitiva y objetivo

SFINAE fue durante años una técnica central para retirar candidatos inválidos de la resolución de sobrecarga. Sigue siendo necesario leerlo en código existente, aunque concepts suele producir interfaces y diagnósticos más claros.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-7-2-conceptos-fundamentales"></a>

### 10.7.2. Conceptos fundamentales

- **substitution failure.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **enable_if.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **void_t.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **detection idiom.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-7-4-codigo-ejemplo-previsto"></a>

### 10.7.4. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/07_sfinae_y_std_enable_if.cpp`

El código completo deberá aislar **SFINAE y std::enable_if** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-7-5-buenas-practicas"></a>

### 10.7.5. Buenas prácticas

En C++20, preferir concepts/requires cuando expresen directamente la restricción.

<a id="10-7-6-errores-frecuentes"></a>

### 10.7.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="10-7-7-mini-resumen"></a>

### 10.7.7. Mini resumen

- **Qué es:** SFINAE y std::enable_if.
- **Idea central:** SFINAE fue durante años una técnica central para retirar candidatos inválidos de la resolución de sobrecarga.
- **Recordatorio:** substitution failure.
- **Recordatorio:** enable_if.
- **Recordatorio:** void_t.
- **Recordatorio:** detection idiom.

<a id="10-7-8-conexiones-con-otros-apartados"></a>

### 10.7.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.6. Type traits y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-6-type-traits-y-programacion-en-compilacion) | Es el concepto anterior y aporta el contexto inmediato para **SFINAE y std::enable_if**. |
| [10.8. Concepts y requires](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-concepts-y-requires) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-7-9-posibles-relaciones-con-otras-disciplinas"></a>

### 10.7.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-7-10-siguiente-lectura-recomendada"></a>

### 10.7.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10.8. Concepts y requires](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-concepts-y-requires)

---

<a id="10-8-concepts-y-requires"></a>

## 10.8. Concepts y requires

> **Nivel orientativo:** 🔴 Avanzado

Un concept nombra una condición sobre tipos o expresiones. Permite que la interfaz diga qué necesita un algoritmo en vez de depender de errores profundos durante instanciación.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N10_8["10.8. Concepts y requires"]
    N10_8 --> N10_8_1["10.8.1. Idea intuitiva y objetivo"]
    N10_8_1 --> N10_8_2["10.8.2. Conceptos fundamentales"]
    N10_8_2 --> N10_8_3["10.8.3. Cómo interpretar este concepto en C++"]
    N10_8_3 --> N10_8_4["10.8.4. Ejemplo mínimo"]
    N10_8_4 --> N10_8_5["10.8.5. Código ejemplo previsto"]
    N10_8_5 --> N10_8_6["10.8.6. Buenas prácticas"]
    N10_8_6 --> N10_8_7["10.8.7. Errores frecuentes"]
    N10_8_7 --> N10_8_8["10.8.8. Mini resumen"]
    N10_8_8 --> N10_8_9["10.8.9. Conexiones con otros apartados"]
    N10_8_9 --> N10_8_10["10.8.10. Posibles relaciones con otras disciplinas"]
    N10_8_10 --> N10_8_11["10.8.11. Siguiente lectura recomendada"]
    click N10_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-concepts-y-requires"
    click N10_8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-1-idea-intuitiva-y-objetivo"
    click N10_8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-2-conceptos-fundamentales"
    click N10_8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-3-como-interpretar-este-concepto-en-cpp"
    click N10_8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-4-ejemplo-minimo"
    click N10_8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-5-codigo-ejemplo-previsto"
    click N10_8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-6-buenas-practicas"
    click N10_8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-7-errores-frecuentes"
    click N10_8_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-8-mini-resumen"
    click N10_8_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-9-conexiones-con-otros-apartados"
    click N10_8_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-10-posibles-relaciones-con-otras-disciplinas"
    click N10_8_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-11-siguiente-lectura-recomendada"
```

<a id="10-8-1-idea-intuitiva-y-objetivo"></a>

### 10.8.1. Idea intuitiva y objetivo

Un concept nombra una condición sobre tipos o expresiones. Permite que la interfaz diga qué necesita un algoritmo en vez de depender de errores profundos durante instanciación.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-8-2-conceptos-fundamentales"></a>

### 10.8.2. Conceptos fundamentales

- **concept.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **requires clause.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **requires expression.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **standard concepts.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-8-4-ejemplo-minimo"></a>

### 10.8.4. Ejemplo mínimo

```cpp
template<typename T>
concept Numerico = std::integral<T> || std::floating_point<T>;

template<Numerico T>
T doble(T x) { return x + x; }
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="10-8-5-codigo-ejemplo-previsto"></a>

### 10.8.5. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/08_concepts_y_requires.cpp`

El código completo deberá aislar **Concepts y requires** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-8-6-buenas-practicas"></a>

### 10.8.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="10-8-7-errores-frecuentes"></a>

### 10.8.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="10-8-8-mini-resumen"></a>

### 10.8.8. Mini resumen

- **Qué es:** Concepts y requires.
- **Idea central:** Un concept nombra una condición sobre tipos o expresiones.
- **Recordatorio:** concept.
- **Recordatorio:** requires clause.
- **Recordatorio:** requires expression.
- **Recordatorio:** standard concepts.

<a id="10-8-9-conexiones-con-otros-apartados"></a>

### 10.8.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.7. SFINAE y std::enable_if](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-sfinae-y-std-enable-if) | Es el concepto anterior y aporta el contexto inmediato para **Concepts y requires**. |
| [10.9. Perfect forwarding y std::forward](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-perfect-forwarding-y-std-forward) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-8-10-posibles-relaciones-con-otras-disciplinas"></a>

### 10.8.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-8-11-siguiente-lectura-recomendada"></a>

### 10.8.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10.9. Perfect forwarding y std::forward](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-perfect-forwarding-y-std-forward)

---

<a id="10-9-perfect-forwarding-y-std-forward"></a>

## 10.9. Perfect forwarding y std::forward

> **Nivel orientativo:** 🔴 Avanzado

En plantillas, una forwarding reference puede preservar la categoría de valor original. std::forward no mueve siempre: reexpresa el argumento con la categoría que recibió.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N10_9["10.9. Perfect forwarding y std::forward"]
    N10_9 --> N10_9_1["10.9.1. Idea intuitiva y objetivo"]
    N10_9_1 --> N10_9_2["10.9.2. Conceptos fundamentales"]
    N10_9_2 --> N10_9_3["10.9.3. Cómo interpretar este concepto en C++"]
    N10_9_3 --> N10_9_4["10.9.4. Ejemplo mínimo"]
    N10_9_4 --> N10_9_5["10.9.5. Código ejemplo previsto"]
    N10_9_5 --> N10_9_6["10.9.6. Buenas prácticas"]
    N10_9_6 --> N10_9_7["10.9.7. Errores frecuentes"]
    N10_9_7 --> N10_9_8["10.9.8. Mini resumen"]
    N10_9_8 --> N10_9_9["10.9.9. Conexiones con otros apartados"]
    N10_9_9 --> N10_9_10["10.9.10. Posibles relaciones con otras disciplinas"]
    N10_9_10 --> N10_9_11["10.9.11. Siguiente lectura recomendada"]
    click N10_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-perfect-forwarding-y-std-forward"
    click N10_9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-1-idea-intuitiva-y-objetivo"
    click N10_9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-2-conceptos-fundamentales"
    click N10_9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-3-como-interpretar-este-concepto-en-cpp"
    click N10_9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-4-ejemplo-minimo"
    click N10_9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-5-codigo-ejemplo-previsto"
    click N10_9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-6-buenas-practicas"
    click N10_9_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-7-errores-frecuentes"
    click N10_9_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-8-mini-resumen"
    click N10_9_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-9-conexiones-con-otros-apartados"
    click N10_9_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-10-posibles-relaciones-con-otras-disciplinas"
    click N10_9_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-11-siguiente-lectura-recomendada"
```

<a id="10-9-1-idea-intuitiva-y-objetivo"></a>

### 10.9.1. Idea intuitiva y objetivo

En plantillas, una forwarding reference puede preservar la categoría de valor original. std::forward no mueve siempre: reexpresa el argumento con la categoría que recibió.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-9-2-conceptos-fundamentales"></a>

### 10.9.2. Conceptos fundamentales

- **T&& con deducción.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **reference collapsing.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::forward.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **factory wrappers.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-9-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.9.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-9-4-ejemplo-minimo"></a>

### 10.9.4. Ejemplo mínimo

```cpp
template<class F, class... Args>
decltype(auto) invocar(F&& f, Args&&... args) {
    return std::forward<F>(f)(std::forward<Args>(args)...);
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="10-9-5-codigo-ejemplo-previsto"></a>

### 10.9.5. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/09_perfect_forwarding_y_std_forward.cpp`

El código completo deberá aislar **Perfect forwarding y std::forward** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-9-6-buenas-practicas"></a>

### 10.9.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="10-9-7-errores-frecuentes"></a>

### 10.9.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="10-9-8-mini-resumen"></a>

### 10.9.8. Mini resumen

- **Qué es:** Perfect forwarding y std::forward.
- **Idea central:** En plantillas, una forwarding reference puede preservar la categoría de valor original.
- **Recordatorio:** T&& con deducción.
- **Recordatorio:** reference collapsing.
- **Recordatorio:** std::forward.
- **Recordatorio:** factory wrappers.

<a id="10-9-9-conexiones-con-otros-apartados"></a>

### 10.9.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.8. Concepts y requires](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-concepts-y-requires) | Es el concepto anterior y aporta el contexto inmediato para **Perfect forwarding y std::forward**. |
| [10.10. Metaprogramación avanzada, CRTP y técnicas de diseño](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-10-metaprogramacion-avanzada-crtp-y-tecnicas-de-diseno) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-9-10-posibles-relaciones-con-otras-disciplinas"></a>

### 10.9.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-9-11-siguiente-lectura-recomendada"></a>

### 10.9.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [10.10. Metaprogramación avanzada, CRTP y técnicas de diseño](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-10-metaprogramacion-avanzada-crtp-y-tecnicas-de-diseno)

---

<a id="10-10-metaprogramacion-avanzada-crtp-y-tecnicas-de-diseno"></a>

## 10.10. Metaprogramación avanzada, CRTP y técnicas de diseño

> **Nivel orientativo:** 🔴 Avanzado

La metaprogramación avanzada combina traits, templates, constexpr, especialización y patrones como CRTP. Debe utilizarse cuando reduce duplicación o mueve comprobaciones al compilador, no para demostrar sofisticación.

<a id="10-10-1-idea-intuitiva-y-objetivo"></a>

### 10.10.1. Idea intuitiva y objetivo

La metaprogramación avanzada combina traits, templates, constexpr, especialización y patrones como CRTP. Debe utilizarse cuando reduce duplicación o mueve comprobaciones al compilador, no para demostrar sofisticación.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="10-10-2-conceptos-fundamentales"></a>

### 10.10.2. Conceptos fundamentales

- **CRTP.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **policy classes.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tag dispatch.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **compile-time data structures.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **detección y reflexión limitada sin depender de características posteriores.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="10-10-3-como-interpretar-este-concepto-en-cpp"></a>

### 10.10.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="10-10-4-ejemplo-minimo"></a>

### 10.10.4. Ejemplo mínimo

```cpp
template<class Derived>
class Comparable {
public:
    friend bool operator!=(const Derived& a, const Derived& b) { return !(a == b); }
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="10-10-5-codigo-ejemplo-previsto"></a>

### 10.10.5. Código ejemplo previsto

**Ruta prevista:** `C++/10_templates_concepts_y_metaprogramacion/10_metaprogramacion_avanzada_crtp_y_tecnicas_de_diseno.cpp`

El código completo deberá aislar **Metaprogramación avanzada, CRTP y técnicas de diseño** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="10-10-6-buenas-practicas"></a>

### 10.10.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="10-10-7-errores-frecuentes"></a>

### 10.10.7. Errores frecuentes

Construir capas de templates opacas donde una función normal o un concept simple resolverían el problema.

<a id="10-10-8-mini-resumen"></a>

### 10.10.8. Mini resumen

- **Qué es:** Metaprogramación avanzada, CRTP y técnicas de diseño.
- **Idea central:** La metaprogramación avanzada combina traits, templates, constexpr, especialización y patrones como CRTP.
- **Recordatorio:** CRTP.
- **Recordatorio:** policy classes.
- **Recordatorio:** tag dispatch.
- **Recordatorio:** compile-time data structures.

<a id="10-10-9-conexiones-con-otros-apartados"></a>

### 10.10.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [10.9. Perfect forwarding y std::forward](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-perfect-forwarding-y-std-forward) | Es el concepto anterior y aporta el contexto inmediato para **Metaprogramación avanzada, CRTP y técnicas de diseño**. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="10-10-10-posibles-relaciones-con-otras-disciplinas"></a>

### 10.10.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="10-10-11-siguiente-lectura-recomendada"></a>

### 10.10.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [11. Preprocesador, translation units, linkage y organización física](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-preprocesador-translation-units-linkage-y-organizacion-fisica)

---

## 🧠 Qué deberías saber después del apartado 10

- [ ] Puedo explicar **10.1. Function templates y class templates** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **10.2. Deducción, CTAD y deduction guides** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **10.3. Especialización y partial specialization** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **10.4. Parameter packs y variadic templates** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **10.5. Fold expressions** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **10.6. Type traits y programación en compilación** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **10.7. SFINAE y std::enable_if** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **10.8. Concepts y requires** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **10.9. Perfect forwarding y std::forward** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **10.10. Metaprogramación avanzada, CRTP y técnicas de diseño** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#10-templates-concepts-y-metaprogramacion)
---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [C++ (6) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6))

La siguiente página continúa con:

- **11. Preprocesador, translation units, linkage y organización física**
- **11.1. Preprocesador y directivas**

> **Siguiente lectura recomendada:**  
> [11.1. Preprocesador y directivas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-1-preprocesador-y-directivas)

---

[⬆️ Volver al índice de esta página](#indice-pagina-5)  
[⬅️ Volver a la página anterior](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4))  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
