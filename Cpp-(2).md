<a id="inicio-pagina-2"></a>

# C++ (2)

> Continuación de la hoja **C++**. Esta página contiene los apartados **3 a 5**.

## ⬅️ Páginas anteriores

- [Volver a la página 1 de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)

## ➡️ Página siguiente

- [Ir a C++ (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3))

---

<a id="indice-pagina-2"></a>

## 📑 Índice de esta página

3. **[Control de flujo, ámbito y decisiones](#3-control-de-flujo-ambito-y-decisiones)**
   - [3.1. if, else y condiciones](#3-1-if-else-y-condiciones)
   - [3.2. switch y estados discretos](#3-2-switch-y-estados-discretos)
   - [3.3. for, while y do-while](#3-3-for-while-y-do-while)
   - [3.4. range-for, break y continue](#3-4-range-for-break-y-continue)
   - [3.5. Ámbito de bloque y vida local](#3-5-ambito-de-bloque-y-vida-local)
4. **[Funciones, interfaces y descomposición del programa](#4-funciones-interfaces-y-descomposicion-del-programa)**
   - [4.1. Declarar, definir y llamar funciones](#4-1-declarar-definir-y-llamar-funciones)
   - [4.2. Parámetros por valor](#4-2-parametros-por-valor)
   - [4.3. Referencias y const reference como parámetros](#4-3-referencias-y-const-reference-como-parametros)
   - [4.4. Valores de retorno y múltiples resultados](#4-4-valores-de-retorno-y-multiples-resultados)
   - [4.5. Sobrecarga y argumentos por defecto](#4-5-sobrecarga-y-argumentos-por-defecto)
   - [4.6. Funciones inline, constexpr y noexcept](#4-6-funciones-inline-constexpr-y-noexcept)
   - [4.7. Punteros a función, lambdas y std::function](#4-7-punteros-a-funcion-lambdas-y-std-function)
   - [4.8. Recursión](#4-8-recursion)
5. **[Referencias, punteros, arrays y tiempo de vida](#5-referencias-punteros-arrays-y-tiempo-de-vida)**
   - [5.1. Direcciones, referencias y alias](#5-1-direcciones-referencias-y-alias)
   - [5.2. Punteros y nullptr](#5-2-punteros-y-nullptr)
   - [5.3. Arrays nativos y aritmética de punteros](#5-3-arrays-nativos-y-aritmetica-de-punteros)
   - [5.4. std::array, std::vector y std::span como alternativas modernas](#5-4-std-array-std-vector-y-std-span-como-alternativas-modernas)
   - [5.5. Duración de almacenamiento](#5-5-duracion-de-almacenamiento)
   - [5.6. Tiempo de vida y referencias colgantes](#5-6-tiempo-de-vida-y-referencias-colgantes)
   - [5.7. new/delete y por qué no son el estilo por defecto](#5-7-new-delete-y-por-que-no-son-el-estilo-por-defecto)
   - [5.8. Memoria contigua, sizeof y alignof](#5-8-memoria-contigua-sizeof-y-alignof)
   - [5.9. Modelo mental de ownership](#5-9-modelo-mental-de-ownership)

---

<a id="3-control-de-flujo-ambito-y-decisiones"></a>

# 3. Control de flujo, ámbito y decisiones

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Control de flujo, ámbito y decisiones**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Statements](https://en.cppreference.com/w/cpp/language/statements) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Control de flujo, ámbito y decisiones**.

Un programa útil decide y repite. Este apartado enseña las estructuras de control sin convertirlas en recetas rígidas: el objetivo es expresar condiciones de forma clara y mantener ámbitos pequeños.

Este bloque agrupa los conceptos **3.1–3.5**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["3. Control de flujo, ámbito y decisiones"]
    MAIN --> T1["3.1. if, else y condiciones"]
    MAIN --> T2["3.2. switch y estados discretos"]
    MAIN --> T3["3.3. for, while y do-while"]
    MAIN --> T4["3.4. range-for, break y continue"]
    MAIN --> T5["3.5. Ámbito de bloque y vida local"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-control-de-flujo-ambito-y-decisiones" "Ir al apartado 3"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-1-if-else-y-condiciones" "Ir a 3.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-2-switch-y-estados-discretos" "Ir a 3.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-3-for-while-y-do-while" "Ir a 3.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-range-for-break-y-continue" "Ir a 3.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-5-ambito-de-bloque-y-vida-local" "Ir a 3.5"
```

<a id="3-1-if-else-y-condiciones"></a>

## 3.1. if, else y condiciones

> **Nivel orientativo:** 🟢 Básico

if ejecuta un bloque cuando una expresión contextual se interpreta como verdadera. Conviene que la condición exprese una pregunta reconocible y no mezcle demasiadas responsabilidades.

<a id="3-1-1-idea-intuitiva-y-objetivo"></a>

### 3.1.1. Idea intuitiva y objetivo

if ejecuta un bloque cuando una expresión contextual se interpreta como verdadera. Conviene que la condición exprese una pregunta reconocible y no mezcle demasiadas responsabilidades.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="3-1-2-conceptos-fundamentales"></a>

### 3.1.2. Conceptos fundamentales

- **if.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **else if.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **else.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **condiciones compuestas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **variables de inicialización en if.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="3-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 3.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="3-1-4-ejemplo-minimo"></a>

### 3.1.4. Ejemplo mínimo

```cpp
if (distancia < distancia_segura) {
    detener();
} else {
    avanzar();
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="3-1-5-codigo-ejemplo-previsto"></a>

### 3.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/03_control_de_flujo_ambito_y_decisiones/01_if_else_y_condiciones.cpp`

El código completo deberá aislar **if, else y condiciones** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="3-1-6-buenas-practicas"></a>

### 3.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="3-1-7-errores-frecuentes"></a>

### 3.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="3-1-8-mini-resumen"></a>

### 3.1.8. Mini resumen

- **Qué es:** if, else y condiciones.
- **Idea central:** if ejecuta un bloque cuando una expresión contextual se interpreta como verdadera.
- **Recordatorio:** if.
- **Recordatorio:** else if.
- **Recordatorio:** else.
- **Recordatorio:** condiciones compuestas.

<a id="3-1-9-conexiones-con-otros-apartados"></a>

### 3.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [3.2. switch y estados discretos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-2-switch-y-estados-discretos) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="3-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 3.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="3-1-11-siguiente-lectura-recomendada"></a>

### 3.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [3.2. switch y estados discretos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-2-switch-y-estados-discretos)

---

<a id="3-2-switch-y-estados-discretos"></a>

## 3.2. switch y estados discretos

> **Nivel orientativo:** 🟢 Básico

switch es apropiado cuando una misma expresión integral o enumerada selecciona entre alternativas discretas. enum class combina especialmente bien con switch porque evita valores mágicos.

<a id="3-2-1-idea-intuitiva-y-objetivo"></a>

### 3.2.1. Idea intuitiva y objetivo

switch es apropiado cuando una misma expresión integral o enumerada selecciona entre alternativas discretas. enum class combina especialmente bien con switch porque evita valores mágicos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="3-2-2-conceptos-fundamentales"></a>

### 3.2.2. Conceptos fundamentales

- **case.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **break.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **default.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **fallthrough intencional.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **switch con enum class.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="3-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 3.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="3-2-4-ejemplo-minimo"></a>

### 3.2.4. Ejemplo mínimo

```cpp
enum class Estado { detenido, moviendo, error };

switch (estado) {
case Estado::detenido: break;
case Estado::moviendo: actualizar(); break;
case Estado::error: recuperar(); break;
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="3-2-5-codigo-ejemplo-previsto"></a>

### 3.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/03_control_de_flujo_ambito_y_decisiones/02_switch_y_estados_discretos.cpp`

El código completo deberá aislar **switch y estados discretos** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="3-2-6-buenas-practicas"></a>

### 3.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="3-2-7-errores-frecuentes"></a>

### 3.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="3-2-8-mini-resumen"></a>

### 3.2.8. Mini resumen

- **Qué es:** switch y estados discretos.
- **Idea central:** switch es apropiado cuando una misma expresión integral o enumerada selecciona entre alternativas discretas.
- **Recordatorio:** case.
- **Recordatorio:** break.
- **Recordatorio:** default.
- **Recordatorio:** fallthrough intencional.

<a id="3-2-9-conexiones-con-otros-apartados"></a>

### 3.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [3.1. if, else y condiciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-1-if-else-y-condiciones) | Es el concepto anterior y aporta el contexto inmediato para **switch y estados discretos**. |
| [3.3. for, while y do-while](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-3-for-while-y-do-while) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="3-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 3.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="3-2-11-siguiente-lectura-recomendada"></a>

### 3.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [3.3. for, while y do-while](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-3-for-while-y-do-while)

---

<a id="3-3-for-while-y-do-while"></a>

## 3.3. for, while y do-while

> **Nivel orientativo:** 🟢 Básico

Los bucles expresan repetición. for suele encajar cuando la progresión está clara; while cuando domina una condición; do-while cuando el cuerpo debe ejecutarse al menos una vez.

<a id="3-3-1-idea-intuitiva-y-objetivo"></a>

### 3.3.1. Idea intuitiva y objetivo

Los bucles expresan repetición. for suele encajar cuando la progresión está clara; while cuando domina una condición; do-while cuando el cuerpo debe ejecutarse al menos una vez.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="3-3-2-conceptos-fundamentales"></a>

### 3.3.2. Conceptos fundamentales

- **for clásico.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **while.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **do-while.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **invariantes.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **condiciones de terminación.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="3-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 3.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="3-3-4-ejemplo-minimo"></a>

### 3.3.4. Ejemplo mínimo

```cpp
for (int i = 0; i < 5; ++i) {
    std::cout << i << "\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="3-3-5-codigo-ejemplo-previsto"></a>

### 3.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/03_control_de_flujo_ambito_y_decisiones/03_for_while_y_do_while.cpp`

El código completo deberá aislar **for, while y do-while** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="3-3-6-buenas-practicas"></a>

### 3.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="3-3-7-errores-frecuentes"></a>

### 3.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="3-3-8-mini-resumen"></a>

### 3.3.8. Mini resumen

- **Qué es:** for, while y do-while.
- **Idea central:** Los bucles expresan repetición.
- **Recordatorio:** for clásico.
- **Recordatorio:** while.
- **Recordatorio:** do-while.
- **Recordatorio:** invariantes.

<a id="3-3-9-conexiones-con-otros-apartados"></a>

### 3.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [3.2. switch y estados discretos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-2-switch-y-estados-discretos) | Es el concepto anterior y aporta el contexto inmediato para **for, while y do-while**. |
| [3.4. range-for, break y continue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-range-for-break-y-continue) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="3-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 3.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="3-3-11-siguiente-lectura-recomendada"></a>

### 3.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [3.4. range-for, break y continue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-range-for-break-y-continue)

---

<a id="3-4-range-for-break-y-continue"></a>

## 3.4. range-for, break y continue

> **Nivel orientativo:** 🟢 Básico

El range-for evita manipular índices cuando solo se necesita recorrer una secuencia. break termina el bucle y continue salta a la siguiente iteración; ambos deben utilizarse con intención clara.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N3_4["3.4. range-for, break y continue"]
    N3_4 --> N3_4_1["3.4.1. Idea intuitiva y objetivo"]
    N3_4_1 --> N3_4_2["3.4.2. Conceptos fundamentales"]
    N3_4_2 --> N3_4_3["3.4.3. Cómo interpretar este concepto en C++"]
    N3_4_3 --> N3_4_4["3.4.4. Ejemplo mínimo"]
    N3_4_4 --> N3_4_5["3.4.5. Código ejemplo previsto"]
    N3_4_5 --> N3_4_6["3.4.6. Buenas prácticas"]
    N3_4_6 --> N3_4_7["3.4.7. Errores frecuentes"]
    N3_4_7 --> N3_4_8["3.4.8. Mini resumen"]
    N3_4_8 --> N3_4_9["3.4.9. Conexiones con otros apartados"]
    N3_4_9 --> N3_4_10["3.4.10. Posibles relaciones con otras disciplinas"]
    N3_4_10 --> N3_4_11["3.4.11. Siguiente lectura recomendada"]
    click N3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-range-for-break-y-continue"
    click N3_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-1-idea-intuitiva-y-objetivo"
    click N3_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-2-conceptos-fundamentales"
    click N3_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-3-como-interpretar-este-concepto-en-cpp"
    click N3_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-4-ejemplo-minimo"
    click N3_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-5-codigo-ejemplo-previsto"
    click N3_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-6-buenas-practicas"
    click N3_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-7-errores-frecuentes"
    click N3_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-8-mini-resumen"
    click N3_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-9-conexiones-con-otros-apartados"
    click N3_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-10-posibles-relaciones-con-otras-disciplinas"
    click N3_4_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-11-siguiente-lectura-recomendada"
```

<a id="3-4-1-idea-intuitiva-y-objetivo"></a>

### 3.4.1. Idea intuitiva y objetivo

El range-for evita manipular índices cuando solo se necesita recorrer una secuencia. break termina el bucle y continue salta a la siguiente iteración; ambos deben utilizarse con intención clara.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="3-4-2-conceptos-fundamentales"></a>

### 3.4.2. Conceptos fundamentales

- **for (auto x : rango).** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **auto& para modificar.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **const auto& para leer sin copiar.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **break.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **continue.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="3-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 3.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="3-4-4-ejemplo-minimo"></a>

### 3.4.4. Ejemplo mínimo

```cpp
for (const auto& medida : medidas) {
    if (medida < 0.0) continue;
    procesar(medida);
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="3-4-5-codigo-ejemplo-previsto"></a>

### 3.4.5. Código ejemplo previsto

**Ruta prevista:** `C++/03_control_de_flujo_ambito_y_decisiones/04_range_for_break_y_continue.cpp`

El código completo deberá aislar **range-for, break y continue** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="3-4-6-buenas-practicas"></a>

### 3.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="3-4-7-errores-frecuentes"></a>

### 3.4.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="3-4-8-mini-resumen"></a>

### 3.4.8. Mini resumen

- **Qué es:** range-for, break y continue.
- **Idea central:** El range-for evita manipular índices cuando solo se necesita recorrer una secuencia.
- **Recordatorio:** for (auto x : rango).
- **Recordatorio:** auto& para modificar.
- **Recordatorio:** const auto& para leer sin copiar.
- **Recordatorio:** break.

<a id="3-4-9-conexiones-con-otros-apartados"></a>

### 3.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [3.3. for, while y do-while](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-3-for-while-y-do-while) | Es el concepto anterior y aporta el contexto inmediato para **range-for, break y continue**. |
| [3.5. Ámbito de bloque y vida local](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-5-ambito-de-bloque-y-vida-local) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="3-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 3.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="3-4-11-siguiente-lectura-recomendada"></a>

### 3.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [3.5. Ámbito de bloque y vida local](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-5-ambito-de-bloque-y-vida-local)

---

<a id="3-5-ambito-de-bloque-y-vida-local"></a>

## 3.5. Ámbito de bloque y vida local

> **Nivel orientativo:** 🟢 Básico

Las llaves crean ámbitos. Mantener variables cerca del punto donde se usan reduce dependencias y facilita comprender cuándo se destruyen los objetos automáticos.

<a id="3-5-1-idea-intuitiva-y-objetivo"></a>

### 3.5.1. Idea intuitiva y objetivo

Las llaves crean ámbitos. Mantener variables cerca del punto donde se usan reduce dependencias y facilita comprender cuándo se destruyen los objetos automáticos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="3-5-2-conceptos-fundamentales"></a>

### 3.5.2. Conceptos fundamentales

- **scope de bloque.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **shadowing.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **variables temporales.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **destrucción al salir del ámbito.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="3-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 3.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="3-5-4-ejemplo-minimo"></a>

### 3.5.4. Ejemplo mínimo

```cpp
if (auto lectura = leer_sensor(); lectura.es_valida()) {
    usar(lectura);
} // lectura deja de estar en ámbito aquí
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="3-5-5-codigo-ejemplo-previsto"></a>

### 3.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/03_control_de_flujo_ambito_y_decisiones/05_ambito_de_bloque_y_vida_local.cpp`

El código completo deberá aislar **Ámbito de bloque y vida local** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="3-5-6-buenas-practicas"></a>

### 3.5.6. Buenas prácticas

Declarar la variable en el ámbito mínimo que cubra su uso.

<a id="3-5-7-errores-frecuentes"></a>

### 3.5.7. Errores frecuentes

Reutilizar un mismo nombre en ámbitos anidados hasta ocultar variables importantes.

<a id="3-5-8-mini-resumen"></a>

### 3.5.8. Mini resumen

- **Qué es:** Ámbito de bloque y vida local.
- **Idea central:** Las llaves crean ámbitos.
- **Recordatorio:** scope de bloque.
- **Recordatorio:** shadowing.
- **Recordatorio:** variables temporales.
- **Recordatorio:** destrucción al salir del ámbito.

<a id="3-5-9-conexiones-con-otros-apartados"></a>

### 3.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [3.4. range-for, break y continue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-range-for-break-y-continue) | Es el concepto anterior y aporta el contexto inmediato para **Ámbito de bloque y vida local**. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="3-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 3.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="3-5-11-siguiente-lectura-recomendada"></a>

### 3.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [4. Funciones, interfaces y descomposición del programa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-funciones-interfaces-y-descomposicion-del-programa)

---

## 🧠 Qué deberías saber después del apartado 3

- [ ] Puedo explicar **3.1. if, else y condiciones** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **3.2. switch y estados discretos** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **3.3. for, while y do-while** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **3.4. range-for, break y continue** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **3.5. Ámbito de bloque y vida local** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#3-control-de-flujo-ambito-y-decisiones)

---

<a id="4-funciones-interfaces-y-descomposicion-del-programa"></a>

# 4. Funciones, interfaces y descomposición del programa

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Funciones, interfaces y descomposición del programa**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Functions](https://en.cppreference.com/w/cpp/language/functions) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Funciones, interfaces y descomposición del programa**.
- [C++ Core Guidelines — Functions](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-functions) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.

Las funciones son la primera herramienta seria para controlar complejidad. Separan responsabilidades, expresan contratos y permiten reutilizar comportamiento sin duplicarlo.

Este bloque agrupa los conceptos **4.1–4.8**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["4. Funciones, interfaces y descomposición del programa"]
    MAIN --> T1["4.1. Declarar, definir y llamar funciones"]
    MAIN --> T2["4.2. Parámetros por valor"]
    MAIN --> T3["4.3. Referencias y const reference como parámetros"]
    MAIN --> T4["4.4. Valores de retorno y múltiples resultados"]
    MAIN --> T5["4.5. Sobrecarga y argumentos por defecto"]
    MAIN --> T6["4.6. Funciones inline, constexpr y noexcept"]
    MAIN --> T7["4.7. Punteros a función, lambdas y std::function"]
    MAIN --> T8["4.8. Recursión"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-funciones-interfaces-y-descomposicion-del-programa" "Ir al apartado 4"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones" "Ir a 4.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-2-parametros-por-valor" "Ir a 4.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-3-referencias-y-const-reference-como-parametros" "Ir a 4.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-4-valores-de-retorno-y-multiples-resultados" "Ir a 4.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-5-sobrecarga-y-argumentos-por-defecto" "Ir a 4.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-6-funciones-inline-constexpr-y-noexcept" "Ir a 4.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-punteros-a-funcion-lambdas-y-std-function" "Ir a 4.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-8-recursion" "Ir a 4.8"
```

<a id="4-1-declarar-definir-y-llamar-funciones"></a>

## 4.1. Declarar, definir y llamar funciones

> **Nivel orientativo:** 🟢 Básico → 🟡 Intermedio

Una declaración comunica una interfaz; una definición proporciona el cuerpo. El compilador debe conocer una declaración antes de comprobar una llamada.

<a id="4-1-1-idea-intuitiva-y-objetivo"></a>

### 4.1.1. Idea intuitiva y objetivo

Una declaración comunica una interfaz; una definición proporciona el cuerpo. El compilador debe conocer una declaración antes de comprobar una llamada.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="4-1-2-conceptos-fundamentales"></a>

### 4.1.2. Conceptos fundamentales

- **firma.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tipo de retorno.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **parámetros.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **declaración previa.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **definición.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="4-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 4.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="4-1-4-ejemplo-minimo"></a>

### 4.1.4. Ejemplo mínimo

```cpp
double media(double a, double b);

double media(double a, double b) {
    return (a + b) / 2.0;
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="4-1-5-codigo-ejemplo-previsto"></a>

### 4.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/04_funciones_interfaces_y_descomposicion_del_programa/01_declarar_definir_y_llamar_funciones.cpp`

El código completo deberá aislar **Declarar, definir y llamar funciones** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="4-1-6-buenas-practicas"></a>

### 4.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="4-1-7-errores-frecuentes"></a>

### 4.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="4-1-8-mini-resumen"></a>

### 4.1.8. Mini resumen

- **Qué es:** Declarar, definir y llamar funciones.
- **Idea central:** Una declaración comunica una interfaz; una definición proporciona el cuerpo.
- **Recordatorio:** firma.
- **Recordatorio:** tipo de retorno.
- **Recordatorio:** parámetros.
- **Recordatorio:** declaración previa.

<a id="4-1-9-conexiones-con-otros-apartados"></a>

### 4.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [4.2. Parámetros por valor](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-2-parametros-por-valor) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="4-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 4.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="4-1-11-siguiente-lectura-recomendada"></a>

### 4.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [4.2. Parámetros por valor](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-2-parametros-por-valor)

---

<a id="4-2-parametros-por-valor"></a>

## 4.2. Parámetros por valor

> **Nivel orientativo:** 🟢 Básico → 🟡 Intermedio

El paso por valor crea un parámetro independiente. Es ideal para tipos pequeños y para funciones que necesitan poseer o modificar su propia copia.

<a id="4-2-1-idea-intuitiva-y-objetivo"></a>

### 4.2.1. Idea intuitiva y objetivo

El paso por valor crea un parámetro independiente. Es ideal para tipos pequeños y para funciones que necesitan poseer o modificar su propia copia.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="4-2-2-conceptos-fundamentales"></a>

### 4.2.2. Conceptos fundamentales

- **copia/movimiento hacia el parámetro.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **aislamiento.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tipos pequeños.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **semántica de valor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="4-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 4.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="4-2-4-ejemplo-minimo"></a>

### 4.2.4. Ejemplo mínimo

```cpp
double saturar(double valor, double limite) {
    if (valor > limite) valor = limite;
    return valor;
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="4-2-5-codigo-ejemplo-previsto"></a>

### 4.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/04_funciones_interfaces_y_descomposicion_del_programa/02_parametros_por_valor.cpp`

El código completo deberá aislar **Parámetros por valor** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="4-2-6-buenas-practicas"></a>

### 4.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="4-2-7-errores-frecuentes"></a>

### 4.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="4-2-8-mini-resumen"></a>

### 4.2.8. Mini resumen

- **Qué es:** Parámetros por valor.
- **Idea central:** El paso por valor crea un parámetro independiente.
- **Recordatorio:** copia/movimiento hacia el parámetro.
- **Recordatorio:** aislamiento.
- **Recordatorio:** tipos pequeños.
- **Recordatorio:** semántica de valor.

<a id="4-2-9-conexiones-con-otros-apartados"></a>

### 4.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Es el concepto anterior y aporta el contexto inmediato para **Parámetros por valor**. |
| [4.3. Referencias y const reference como parámetros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-3-referencias-y-const-reference-como-parametros) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="4-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 4.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="4-2-11-siguiente-lectura-recomendada"></a>

### 4.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [4.3. Referencias y const reference como parámetros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-3-referencias-y-const-reference-como-parametros)

---

<a id="4-3-referencias-y-const-reference-como-parametros"></a>

## 4.3. Referencias y const reference como parámetros

> **Nivel orientativo:** 🟢 Básico → 🟡 Intermedio

Una referencia permite trabajar con un objeto existente. const T& evita copiar objetos potencialmente grandes y expresa que la función no debe modificarlos a través de esa referencia.

<a id="4-3-1-idea-intuitiva-y-objetivo"></a>

### 4.3.1. Idea intuitiva y objetivo

Una referencia permite trabajar con un objeto existente. const T& evita copiar objetos potencialmente grandes y expresa que la función no debe modificarlos a través de esa referencia.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="4-3-2-conceptos-fundamentales"></a>

### 4.3.2. Conceptos fundamentales

- **T& para salida/modificación.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **const T& para lectura.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **evitar referencias colgantes.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **claridad de ownership.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="4-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 4.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="4-3-4-ejemplo-minimo"></a>

### 4.3.4. Ejemplo mínimo

```cpp
void imprimir(const std::string& texto) {
    std::cout << texto << "\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="4-3-5-codigo-ejemplo-previsto"></a>

### 4.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/04_funciones_interfaces_y_descomposicion_del_programa/03_referencias_y_const_reference_como_parametros.cpp`

El código completo deberá aislar **Referencias y const reference como parámetros** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="4-3-6-buenas-practicas"></a>

### 4.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="4-3-7-errores-frecuentes"></a>

### 4.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="4-3-8-mini-resumen"></a>

### 4.3.8. Mini resumen

- **Qué es:** Referencias y const reference como parámetros.
- **Idea central:** Una referencia permite trabajar con un objeto existente.
- **Recordatorio:** T& para salida/modificación.
- **Recordatorio:** const T& para lectura.
- **Recordatorio:** evitar referencias colgantes.
- **Recordatorio:** claridad de ownership.

<a id="4-3-9-conexiones-con-otros-apartados"></a>

### 4.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [4.2. Parámetros por valor](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-2-parametros-por-valor) | Es el concepto anterior y aporta el contexto inmediato para **Referencias y const reference como parámetros**. |
| [4.4. Valores de retorno y múltiples resultados](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-4-valores-de-retorno-y-multiples-resultados) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="4-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 4.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="4-3-11-siguiente-lectura-recomendada"></a>

### 4.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [4.4. Valores de retorno y múltiples resultados](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-4-valores-de-retorno-y-multiples-resultados)

---

<a id="4-4-valores-de-retorno-y-multiples-resultados"></a>

## 4.4. Valores de retorno y múltiples resultados

> **Nivel orientativo:** 🟢 Básico → 🟡 Intermedio

Devolver valores suele producir interfaces más claras que modificar muchos parámetros de salida. C++ puede devolver structs, pairs, tuples y objetos grandes gracias a optimizaciones y move semantics.

<a id="4-4-1-idea-intuitiva-y-objetivo"></a>

### 4.4.1. Idea intuitiva y objetivo

Devolver valores suele producir interfaces más claras que modificar muchos parámetros de salida. C++ puede devolver structs, pairs, tuples y objetos grandes gracias a optimizaciones y move semantics.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="4-4-2-conceptos-fundamentales"></a>

### 4.4.2. Conceptos fundamentales

- **return por valor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **struct de resultado.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::pair/std::tuple.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **RVO/copy elision.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="4-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 4.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="4-4-4-ejemplo-minimo"></a>

### 4.4.4. Ejemplo mínimo

```cpp
struct Resultado { double media; double maximo; };

Resultado analizar(const std::vector<double>& v);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="4-4-5-codigo-ejemplo-previsto"></a>

### 4.4.5. Código ejemplo previsto

**Ruta prevista:** `C++/04_funciones_interfaces_y_descomposicion_del_programa/04_valores_de_retorno_y_multiples_resultados.cpp`

El código completo deberá aislar **Valores de retorno y múltiples resultados** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="4-4-6-buenas-practicas"></a>

### 4.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="4-4-7-errores-frecuentes"></a>

### 4.4.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="4-4-8-mini-resumen"></a>

### 4.4.8. Mini resumen

- **Qué es:** Valores de retorno y múltiples resultados.
- **Idea central:** Devolver valores suele producir interfaces más claras que modificar muchos parámetros de salida.
- **Recordatorio:** return por valor.
- **Recordatorio:** struct de resultado.
- **Recordatorio:** std::pair/std::tuple.
- **Recordatorio:** RVO/copy elision.

<a id="4-4-9-conexiones-con-otros-apartados"></a>

### 4.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [4.3. Referencias y const reference como parámetros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-3-referencias-y-const-reference-como-parametros) | Es el concepto anterior y aporta el contexto inmediato para **Valores de retorno y múltiples resultados**. |
| [4.5. Sobrecarga y argumentos por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-5-sobrecarga-y-argumentos-por-defecto) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="4-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 4.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="4-4-11-siguiente-lectura-recomendada"></a>

### 4.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [4.5. Sobrecarga y argumentos por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-5-sobrecarga-y-argumentos-por-defecto)

---

<a id="4-5-sobrecarga-y-argumentos-por-defecto"></a>

## 4.5. Sobrecarga y argumentos por defecto

> **Nivel orientativo:** 🟢 Básico → 🟡 Intermedio

La sobrecarga permite varias funciones con el mismo nombre cuando representan la misma operación conceptual para parámetros distintos. Los argumentos por defecto reducen variantes triviales, pero pueden ocultar decisiones si se abusa de ellos.

<a id="4-5-1-idea-intuitiva-y-objetivo"></a>

### 4.5.1. Idea intuitiva y objetivo

La sobrecarga permite varias funciones con el mismo nombre cuando representan la misma operación conceptual para parámetros distintos. Los argumentos por defecto reducen variantes triviales, pero pueden ocultar decisiones si se abusa de ellos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="4-5-2-conceptos-fundamentales"></a>

### 4.5.2. Conceptos fundamentales

- **overload resolution.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **conversiones durante resolución.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **default arguments.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **ambigüedad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="4-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 4.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="4-5-4-ejemplo-minimo"></a>

### 4.5.4. Ejemplo mínimo

```cpp
void registrar(int valor);
void registrar(double valor);
void registrar(std::string_view texto);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="4-5-5-codigo-ejemplo-previsto"></a>

### 4.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/04_funciones_interfaces_y_descomposicion_del_programa/05_sobrecarga_y_argumentos_por_defecto.cpp`

El código completo deberá aislar **Sobrecarga y argumentos por defecto** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="4-5-6-buenas-practicas"></a>

### 4.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="4-5-7-errores-frecuentes"></a>

### 4.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="4-5-8-mini-resumen"></a>

### 4.5.8. Mini resumen

- **Qué es:** Sobrecarga y argumentos por defecto.
- **Idea central:** La sobrecarga permite varias funciones con el mismo nombre cuando representan la misma operación conceptual para parámetros distintos.
- **Recordatorio:** overload resolution.
- **Recordatorio:** conversiones durante resolución.
- **Recordatorio:** default arguments.
- **Recordatorio:** ambigüedad.

<a id="4-5-9-conexiones-con-otros-apartados"></a>

### 4.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [4.4. Valores de retorno y múltiples resultados](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-4-valores-de-retorno-y-multiples-resultados) | Es el concepto anterior y aporta el contexto inmediato para **Sobrecarga y argumentos por defecto**. |
| [4.6. Funciones inline, constexpr y noexcept](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-6-funciones-inline-constexpr-y-noexcept) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="4-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 4.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="4-5-11-siguiente-lectura-recomendada"></a>

### 4.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [4.6. Funciones inline, constexpr y noexcept](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-6-funciones-inline-constexpr-y-noexcept)

---

<a id="4-6-funciones-inline-constexpr-y-noexcept"></a>

## 4.6. Funciones inline, constexpr y noexcept

> **Nivel orientativo:** 🟢 Básico → 🟡 Intermedio

inline ya no debe entenderse como una orden de rendimiento; su papel de lenguaje incluye permitir ciertas definiciones repetidas entre translation units. constexpr habilita evaluación constante y noexcept expresa una garantía sobre excepciones.

<a id="4-6-1-idea-intuitiva-y-objetivo"></a>

### 4.6.1. Idea intuitiva y objetivo

inline ya no debe entenderse como una orden de rendimiento; su papel de lenguaje incluye permitir ciertas definiciones repetidas entre translation units. constexpr habilita evaluación constante y noexcept expresa una garantía sobre excepciones.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="4-6-2-conceptos-fundamentales"></a>

### 4.6.2. Conceptos fundamentales

- **inline.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **constexpr function.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **noexcept.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **interfaz y optimización.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="4-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 4.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="4-6-4-ejemplo-minimo"></a>

### 4.6.4. Ejemplo mínimo

```cpp
constexpr int cuadrado(int x) noexcept {
    return x * x;
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="4-6-5-codigo-ejemplo-previsto"></a>

### 4.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/04_funciones_interfaces_y_descomposicion_del_programa/06_funciones_inline_constexpr_y_noexcept.cpp`

El código completo deberá aislar **Funciones inline, constexpr y noexcept** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="4-6-6-buenas-practicas"></a>

### 4.6.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="4-6-7-errores-frecuentes"></a>

### 4.6.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="4-6-8-mini-resumen"></a>

### 4.6.8. Mini resumen

- **Qué es:** Funciones inline, constexpr y noexcept.
- **Idea central:** inline ya no debe entenderse como una orden de rendimiento; su papel de lenguaje incluye permitir ciertas definiciones repetidas entre translation units.
- **Recordatorio:** inline.
- **Recordatorio:** constexpr function.
- **Recordatorio:** noexcept.
- **Recordatorio:** interfaz y optimización.

<a id="4-6-9-conexiones-con-otros-apartados"></a>

### 4.6.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [4.5. Sobrecarga y argumentos por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-5-sobrecarga-y-argumentos-por-defecto) | Es el concepto anterior y aporta el contexto inmediato para **Funciones inline, constexpr y noexcept**. |
| [4.7. Punteros a función, lambdas y std::function](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-punteros-a-funcion-lambdas-y-std-function) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="4-6-10-posibles-relaciones-con-otras-disciplinas"></a>

### 4.6.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="4-6-11-siguiente-lectura-recomendada"></a>

### 4.6.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [4.7. Punteros a función, lambdas y std::function](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-punteros-a-funcion-lambdas-y-std-function)

---

<a id="4-7-punteros-a-funcion-lambdas-y-std-function"></a>

## 4.7. Punteros a función, lambdas y std::function

> **Nivel orientativo:** 🟢 Básico → 🟡 Intermedio

C++ puede tratar comportamiento como dato. Los punteros a función son la forma más simple; las lambdas pueden capturar contexto; std::function ofrece type erasure a cambio de coste y flexibilidad.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N4_7["4.7. Punteros a función, lambdas y std::function"]
    N4_7 --> N4_7_1["4.7.1. Idea intuitiva y objetivo"]
    N4_7_1 --> N4_7_2["4.7.2. Conceptos fundamentales"]
    N4_7_2 --> N4_7_3["4.7.3. Cómo interpretar este concepto en C++"]
    N4_7_3 --> N4_7_4["4.7.4. Ejemplo mínimo"]
    N4_7_4 --> N4_7_5["4.7.5. Código ejemplo previsto"]
    N4_7_5 --> N4_7_6["4.7.6. Buenas prácticas"]
    N4_7_6 --> N4_7_7["4.7.7. Errores frecuentes"]
    N4_7_7 --> N4_7_8["4.7.8. Mini resumen"]
    N4_7_8 --> N4_7_9["4.7.9. Conexiones con otros apartados"]
    N4_7_9 --> N4_7_10["4.7.10. Posibles relaciones con otras disciplinas"]
    N4_7_10 --> N4_7_11["4.7.11. Siguiente lectura recomendada"]
    click N4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-punteros-a-funcion-lambdas-y-std-function"
    click N4_7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-1-idea-intuitiva-y-objetivo"
    click N4_7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-2-conceptos-fundamentales"
    click N4_7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-3-como-interpretar-este-concepto-en-cpp"
    click N4_7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-4-ejemplo-minimo"
    click N4_7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-5-codigo-ejemplo-previsto"
    click N4_7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-6-buenas-practicas"
    click N4_7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-7-errores-frecuentes"
    click N4_7_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-8-mini-resumen"
    click N4_7_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-9-conexiones-con-otros-apartados"
    click N4_7_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-10-posibles-relaciones-con-otras-disciplinas"
    click N4_7_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-11-siguiente-lectura-recomendada"
```

<a id="4-7-1-idea-intuitiva-y-objetivo"></a>

### 4.7.1. Idea intuitiva y objetivo

C++ puede tratar comportamiento como dato. Los punteros a función son la forma más simple; las lambdas pueden capturar contexto; std::function ofrece type erasure a cambio de coste y flexibilidad.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="4-7-2-conceptos-fundamentales"></a>

### 4.7.2. Conceptos fundamentales

- **function pointer.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **lambda.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **capturas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **callable.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::function.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="4-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 4.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="4-7-4-ejemplo-minimo"></a>

### 4.7.4. Ejemplo mínimo

```cpp
auto mayor_que = [limite = 10](int x) {
    return x > limite;
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="4-7-5-codigo-ejemplo-previsto"></a>

### 4.7.5. Código ejemplo previsto

**Ruta prevista:** `C++/04_funciones_interfaces_y_descomposicion_del_programa/07_punteros_a_funcion_lambdas_y_std_function.cpp`

El código completo deberá aislar **Punteros a función, lambdas y std::function** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="4-7-6-buenas-practicas"></a>

### 4.7.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="4-7-7-errores-frecuentes"></a>

### 4.7.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="4-7-8-mini-resumen"></a>

### 4.7.8. Mini resumen

- **Qué es:** Punteros a función, lambdas y std::function.
- **Idea central:** C++ puede tratar comportamiento como dato.
- **Recordatorio:** function pointer.
- **Recordatorio:** lambda.
- **Recordatorio:** capturas.
- **Recordatorio:** callable.

<a id="4-7-9-conexiones-con-otros-apartados"></a>

### 4.7.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [4.6. Funciones inline, constexpr y noexcept](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-6-funciones-inline-constexpr-y-noexcept) | Es el concepto anterior y aporta el contexto inmediato para **Punteros a función, lambdas y std::function**. |
| [4.8. Recursión](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-8-recursion) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="4-7-10-posibles-relaciones-con-otras-disciplinas"></a>

### 4.7.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="4-7-11-siguiente-lectura-recomendada"></a>

### 4.7.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [4.8. Recursión](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-8-recursion)

---

<a id="4-8-recursion"></a>

## 4.8. Recursión

> **Nivel orientativo:** 🟢 Básico → 🟡 Intermedio

Una función recursiva se llama a sí misma y necesita un caso base. Es útil para expresar estructuras naturalmente recursivas, aunque no sustituye automáticamente a un bucle.

<a id="4-8-1-idea-intuitiva-y-objetivo"></a>

### 4.8.1. Idea intuitiva y objetivo

Una función recursiva se llama a sí misma y necesita un caso base. Es útil para expresar estructuras naturalmente recursivas, aunque no sustituye automáticamente a un bucle.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="4-8-2-conceptos-fundamentales"></a>

### 4.8.2. Conceptos fundamentales

- **caso base.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **progreso hacia el caso base.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **stack de llamadas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **riesgo de profundidad excesiva.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="4-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 4.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="4-8-4-ejemplo-minimo"></a>

### 4.8.4. Ejemplo mínimo

```cpp
unsigned factorial(unsigned n) {
    return n < 2 ? 1u : n * factorial(n - 1);
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="4-8-5-codigo-ejemplo-previsto"></a>

### 4.8.5. Código ejemplo previsto

**Ruta prevista:** `C++/04_funciones_interfaces_y_descomposicion_del_programa/08_recursion.cpp`

El código completo deberá aislar **Recursión** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="4-8-6-buenas-practicas"></a>

### 4.8.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="4-8-7-errores-frecuentes"></a>

### 4.8.7. Errores frecuentes

Recursión sin caso base, o usar recursión profunda cuando una iteración simple es más segura.

<a id="4-8-8-mini-resumen"></a>

### 4.8.8. Mini resumen

- **Qué es:** Recursión.
- **Idea central:** Una función recursiva se llama a sí misma y necesita un caso base.
- **Recordatorio:** caso base.
- **Recordatorio:** progreso hacia el caso base.
- **Recordatorio:** stack de llamadas.
- **Recordatorio:** riesgo de profundidad excesiva.

<a id="4-8-9-conexiones-con-otros-apartados"></a>

### 4.8.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [4.7. Punteros a función, lambdas y std::function](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-punteros-a-funcion-lambdas-y-std-function) | Es el concepto anterior y aporta el contexto inmediato para **Recursión**. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="4-8-10-posibles-relaciones-con-otras-disciplinas"></a>

### 4.8.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="4-8-11-siguiente-lectura-recomendada"></a>

### 4.8.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [5. Referencias, punteros, arrays y tiempo de vida](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-referencias-punteros-arrays-y-tiempo-de-vida)

---

## 🧠 Qué deberías saber después del apartado 4

- [ ] Puedo explicar **4.1. Declarar, definir y llamar funciones** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **4.2. Parámetros por valor** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **4.3. Referencias y const reference como parámetros** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **4.4. Valores de retorno y múltiples resultados** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **4.5. Sobrecarga y argumentos por defecto** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **4.6. Funciones inline, constexpr y noexcept** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **4.7. Punteros a función, lambdas y std::function** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **4.8. Recursión** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#4-funciones-interfaces-y-descomposicion-del-programa)

---

<a id="5-referencias-punteros-arrays-y-tiempo-de-vida"></a>

# 5. Referencias, punteros, arrays y tiempo de vida

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Referencias, punteros, arrays y tiempo de vida**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — References](https://en.cppreference.com/w/cpp/language/reference) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Referencias, punteros, arrays y tiempo de vida**.
- [cppreference — Pointers](https://en.cppreference.com/w/cpp/language/pointer) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Referencias, punteros, arrays y tiempo de vida**.
- [cppreference — Object lifetime](https://en.cppreference.com/w/cpp/language/lifetime) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Referencias, punteros, arrays y tiempo de vida**.

Este es uno de los bloques centrales de C++. Se estudia el modelo mental necesario para distinguir objeto, dirección, referencia, propiedad y tiempo de vida sin enseñar gestión manual como estilo por defecto.

Este bloque agrupa los conceptos **5.1–5.9**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["5. Referencias, punteros, arrays y tiempo de vida"]
    MAIN --> T1["5.1. Direcciones, referencias y alias"]
    MAIN --> T2["5.2. Punteros y nullptr"]
    MAIN --> T3["5.3. Arrays nativos y aritmética de punteros"]
    MAIN --> T4["5.4. std::array, std::vector y std::span como alternativas modernas"]
    MAIN --> T5["5.5. Duración de almacenamiento"]
    MAIN --> T6["5.6. Tiempo de vida y referencias colgantes"]
    MAIN --> T7["5.7. new/delete y por qué no son el estilo por defecto"]
    MAIN --> T8["5.8. Memoria contigua, sizeof y alignof"]
    MAIN --> T9["5.9. Modelo mental de ownership"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-referencias-punteros-arrays-y-tiempo-de-vida" "Ir al apartado 5"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias" "Ir a 5.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-punteros-y-nullptr" "Ir a 5.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-arrays-nativos-y-aritmetica-de-punteros" "Ir a 5.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-std-array-std-vector-y-std-span-como-alternativas-modernas" "Ir a 5.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-5-duracion-de-almacenamiento" "Ir a 5.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-tiempo-de-vida-y-referencias-colgantes" "Ir a 5.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-7-new-delete-y-por-que-no-son-el-estilo-por-defecto" "Ir a 5.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-memoria-contigua-sizeof-y-alignof" "Ir a 5.8"
    click T9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-modelo-mental-de-ownership" "Ir a 5.9"
```

<a id="5-1-direcciones-referencias-y-alias"></a>

## 5.1. Direcciones, referencias y alias

> **Nivel orientativo:** 🟡 Intermedio

Dos expresiones pueden designar el mismo objeto. Una referencia es un alias que debe vincularse a un objeto válido en su inicialización; no es un contenedor nullable como un puntero.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N5_1["5.1. Direcciones, referencias y alias"]
    N5_1 --> N5_1_1["5.1.1. Idea intuitiva y objetivo"]
    N5_1_1 --> N5_1_2["5.1.2. Conceptos fundamentales"]
    N5_1_2 --> N5_1_3["5.1.3. Cómo interpretar este concepto en C++"]
    N5_1_3 --> N5_1_4["5.1.4. Ejemplo mínimo"]
    N5_1_4 --> N5_1_5["5.1.5. Código ejemplo previsto"]
    N5_1_5 --> N5_1_6["5.1.6. Imágenes y resultado visual previstos"]
    N5_1_6 --> N5_1_7["5.1.7. Buenas prácticas"]
    N5_1_7 --> N5_1_8["5.1.8. Errores frecuentes"]
    N5_1_8 --> N5_1_9["5.1.9. Mini resumen"]
    N5_1_9 --> N5_1_10["5.1.10. Conexiones con otros apartados"]
    N5_1_10 --> N5_1_11["5.1.11. Posibles relaciones con otras disciplinas"]
    N5_1_11 --> N5_1_12["5.1.12. Siguiente lectura recomendada"]
    click N5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias"
    click N5_1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-1-idea-intuitiva-y-objetivo"
    click N5_1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-2-conceptos-fundamentales"
    click N5_1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-3-como-interpretar-este-concepto-en-cpp"
    click N5_1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-4-ejemplo-minimo"
    click N5_1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-5-codigo-ejemplo-previsto"
    click N5_1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-6-imagenes-y-resultado-visual-previstos"
    click N5_1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-7-buenas-practicas"
    click N5_1_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-8-errores-frecuentes"
    click N5_1_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-9-mini-resumen"
    click N5_1_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-10-conexiones-con-otros-apartados"
    click N5_1_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-11-posibles-relaciones-con-otras-disciplinas"
    click N5_1_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-12-siguiente-lectura-recomendada"
```

<a id="5-1-1-idea-intuitiva-y-objetivo"></a>

### 5.1.1. Idea intuitiva y objetivo

Dos expresiones pueden designar el mismo objeto. Una referencia es un alias que debe vincularse a un objeto válido en su inicialización; no es un contenedor nullable como un puntero.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="5-1-2-conceptos-fundamentales"></a>

### 5.1.2. Conceptos fundamentales

- **operador &.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **T&.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **aliasing conceptual.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **referencia no re-asignable.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="5-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 5.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="5-1-4-ejemplo-minimo"></a>

### 5.1.4. Ejemplo mínimo

```cpp
int velocidad = 10;
int& ref = velocidad;
ref = 20; // velocidad pasa a valer 20
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="5-1-5-codigo-ejemplo-previsto"></a>

### 5.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/05_referencias_punteros_arrays_y_tiempo_de_vida/01_direcciones_referencias_y_alias.cpp`

El código completo deberá aislar **Direcciones, referencias y alias** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="5-1-6-imagenes-y-resultado-visual-previstos"></a>

### 5.1.6. Imágenes y resultado visual previstos

Diagrama propio con dos nombres apuntando al mismo objeto.

**Ruta prevista:** `C++/assets/05_referencias_punteros_arrays_y_tiempo_de_vida/01_direcciones_referencias_y_alias.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="5-1-7-buenas-practicas"></a>

### 5.1.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="5-1-8-errores-frecuentes"></a>

### 5.1.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="5-1-9-mini-resumen"></a>

### 5.1.9. Mini resumen

- **Qué es:** Direcciones, referencias y alias.
- **Idea central:** Dos expresiones pueden designar el mismo objeto.
- **Recordatorio:** operador &.
- **Recordatorio:** T&.
- **Recordatorio:** aliasing conceptual.
- **Recordatorio:** referencia no re-asignable.

<a id="5-1-10-conexiones-con-otros-apartados"></a>

### 5.1.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [5.2. Punteros y nullptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-punteros-y-nullptr) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="5-1-11-posibles-relaciones-con-otras-disciplinas"></a>

### 5.1.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="5-1-12-siguiente-lectura-recomendada"></a>

### 5.1.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [5.2. Punteros y nullptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-punteros-y-nullptr)

---

<a id="5-2-punteros-y-nullptr"></a>

## 5.2. Punteros y nullptr

> **Nivel orientativo:** 🟡 Intermedio

Un puntero contiene una dirección y puede representar ausencia mediante nullptr. Desreferenciar solo es válido cuando el puntero designa un objeto vivo del tipo adecuado.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N5_2["5.2. Punteros y nullptr"]
    N5_2 --> N5_2_1["5.2.1. Idea intuitiva y objetivo"]
    N5_2_1 --> N5_2_2["5.2.2. Conceptos fundamentales"]
    N5_2_2 --> N5_2_3["5.2.3. Cómo interpretar este concepto en C++"]
    N5_2_3 --> N5_2_4["5.2.4. Ejemplo mínimo"]
    N5_2_4 --> N5_2_5["5.2.5. Código ejemplo previsto"]
    N5_2_5 --> N5_2_6["5.2.6. Imágenes y resultado visual previstos"]
    N5_2_6 --> N5_2_7["5.2.7. Buenas prácticas"]
    N5_2_7 --> N5_2_8["5.2.8. Errores frecuentes"]
    N5_2_8 --> N5_2_9["5.2.9. Mini resumen"]
    N5_2_9 --> N5_2_10["5.2.10. Conexiones con otros apartados"]
    N5_2_10 --> N5_2_11["5.2.11. Posibles relaciones con otras disciplinas"]
    N5_2_11 --> N5_2_12["5.2.12. Siguiente lectura recomendada"]
    click N5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-punteros-y-nullptr"
    click N5_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-1-idea-intuitiva-y-objetivo"
    click N5_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-2-conceptos-fundamentales"
    click N5_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-3-como-interpretar-este-concepto-en-cpp"
    click N5_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-4-ejemplo-minimo"
    click N5_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-5-codigo-ejemplo-previsto"
    click N5_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-6-imagenes-y-resultado-visual-previstos"
    click N5_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-7-buenas-practicas"
    click N5_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-8-errores-frecuentes"
    click N5_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-9-mini-resumen"
    click N5_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-10-conexiones-con-otros-apartados"
    click N5_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-11-posibles-relaciones-con-otras-disciplinas"
    click N5_2_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-12-siguiente-lectura-recomendada"
```

<a id="5-2-1-idea-intuitiva-y-objetivo"></a>

### 5.2.1. Idea intuitiva y objetivo

Un puntero contiene una dirección y puede representar ausencia mediante nullptr. Desreferenciar solo es válido cuando el puntero designa un objeto vivo del tipo adecuado.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="5-2-2-conceptos-fundamentales"></a>

### 5.2.2. Conceptos fundamentales

- **T*.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **&objeto.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- ***ptr.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **->.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **nullptr.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **puntero no propietario.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="5-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 5.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="5-2-4-ejemplo-minimo"></a>

### 5.2.4. Ejemplo mínimo

```cpp
int valor = 42;
int* ptr = &valor;
if (ptr != nullptr) {
    std::cout << *ptr << "\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="5-2-5-codigo-ejemplo-previsto"></a>

### 5.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/05_referencias_punteros_arrays_y_tiempo_de_vida/02_punteros_y_nullptr.cpp`

El código completo deberá aislar **Punteros y nullptr** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="5-2-6-imagenes-y-resultado-visual-previstos"></a>

### 5.2.6. Imágenes y resultado visual previstos

Esquema de memoria: variable, dirección y puntero.

**Ruta prevista:** `C++/assets/05_referencias_punteros_arrays_y_tiempo_de_vida/02_punteros_y_nullptr.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="5-2-7-buenas-practicas"></a>

### 5.2.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="5-2-8-errores-frecuentes"></a>

### 5.2.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="5-2-9-mini-resumen"></a>

### 5.2.9. Mini resumen

- **Qué es:** Punteros y nullptr.
- **Idea central:** Un puntero contiene una dirección y puede representar ausencia mediante nullptr.
- **Recordatorio:** T*.
- **Recordatorio:** &objeto.
- **Recordatorio:** *ptr.
- **Recordatorio:** ->.

<a id="5-2-10-conexiones-con-otros-apartados"></a>

### 5.2.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Es el concepto anterior y aporta el contexto inmediato para **Punteros y nullptr**. |
| [5.3. Arrays nativos y aritmética de punteros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-arrays-nativos-y-aritmetica-de-punteros) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="5-2-11-posibles-relaciones-con-otras-disciplinas"></a>

### 5.2.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="5-2-12-siguiente-lectura-recomendada"></a>

### 5.2.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [5.3. Arrays nativos y aritmética de punteros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-arrays-nativos-y-aritmetica-de-punteros)

---

<a id="5-3-arrays-nativos-y-aritmetica-de-punteros"></a>

## 5.3. Arrays nativos y aritmética de punteros

> **Nivel orientativo:** 🟡 Intermedio

Los arrays nativos existen y son fundamentales para comprender interoperabilidad y memoria contigua, pero para código de aplicación suelen preferirse std::array, std::vector y std::span. La aritmética de punteros solo es válida dentro de reglas estrictas.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N5_3["5.3. Arrays nativos y aritmética de punteros"]
    N5_3 --> N5_3_1["5.3.1. Idea intuitiva y objetivo"]
    N5_3_1 --> N5_3_2["5.3.2. Conceptos fundamentales"]
    N5_3_2 --> N5_3_3["5.3.3. Cómo interpretar este concepto en C++"]
    N5_3_3 --> N5_3_4["5.3.4. Ejemplo mínimo"]
    N5_3_4 --> N5_3_5["5.3.5. Código ejemplo previsto"]
    N5_3_5 --> N5_3_6["5.3.6. Buenas prácticas"]
    N5_3_6 --> N5_3_7["5.3.7. Errores frecuentes"]
    N5_3_7 --> N5_3_8["5.3.8. Mini resumen"]
    N5_3_8 --> N5_3_9["5.3.9. Conexiones con otros apartados"]
    N5_3_9 --> N5_3_10["5.3.10. Posibles relaciones con otras disciplinas"]
    N5_3_10 --> N5_3_11["5.3.11. Siguiente lectura recomendada"]
    click N5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-arrays-nativos-y-aritmetica-de-punteros"
    click N5_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-1-idea-intuitiva-y-objetivo"
    click N5_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-2-conceptos-fundamentales"
    click N5_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-3-como-interpretar-este-concepto-en-cpp"
    click N5_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-4-ejemplo-minimo"
    click N5_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-5-codigo-ejemplo-previsto"
    click N5_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-6-buenas-practicas"
    click N5_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-7-errores-frecuentes"
    click N5_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-8-mini-resumen"
    click N5_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-9-conexiones-con-otros-apartados"
    click N5_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-10-posibles-relaciones-con-otras-disciplinas"
    click N5_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-11-siguiente-lectura-recomendada"
```

<a id="5-3-1-idea-intuitiva-y-objetivo"></a>

### 5.3.1. Idea intuitiva y objetivo

Los arrays nativos existen y son fundamentales para comprender interoperabilidad y memoria contigua, pero para código de aplicación suelen preferirse std::array, std::vector y std::span. La aritmética de punteros solo es válida dentro de reglas estrictas.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="5-3-2-conceptos-fundamentales"></a>

### 5.3.2. Conceptos fundamentales

- **T[N].** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **decay a puntero en algunos contextos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **índices.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **pointer arithmetic.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **límites.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="5-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 5.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="5-3-4-ejemplo-minimo"></a>

### 5.3.4. Ejemplo mínimo

```cpp
int datos[3]{10, 20, 30};
int* p = datos;
std::cout << *(p + 1) << "\n";
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="5-3-5-codigo-ejemplo-previsto"></a>

### 5.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/05_referencias_punteros_arrays_y_tiempo_de_vida/03_arrays_nativos_y_aritmetica_de_punteros.cpp`

El código completo deberá aislar **Arrays nativos y aritmética de punteros** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="5-3-6-buenas-practicas"></a>

### 5.3.6. Buenas prácticas

Preferir contenedores estándar y vistas cuando no se requiere una API de bajo nivel.

<a id="5-3-7-errores-frecuentes"></a>

### 5.3.7. Errores frecuentes

Suponer que un puntero conserva información del tamaño del array.

---

<a id="5-3-8-mini-resumen"></a>

### 5.3.8. Mini resumen

- **Qué es:** Arrays nativos y aritmética de punteros.
- **Idea central:** Los arrays nativos existen y son fundamentales para comprender interoperabilidad y memoria contigua, pero para código de aplicación suelen preferirse std::array, std::vector y std::span.
- **Recordatorio:** T[N].
- **Recordatorio:** decay a puntero en algunos contextos.
- **Recordatorio:** índices.
- **Recordatorio:** pointer arithmetic.

<a id="5-3-9-conexiones-con-otros-apartados"></a>

### 5.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [5.2. Punteros y nullptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-punteros-y-nullptr) | Es el concepto anterior y aporta el contexto inmediato para **Arrays nativos y aritmética de punteros**. |
| [5.4. std::array, std::vector y std::span como alternativas modernas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-std-array-std-vector-y-std-span-como-alternativas-modernas) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="5-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 5.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="5-3-11-siguiente-lectura-recomendada"></a>

### 5.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [5.4. std::array, std::vector y std::span como alternativas modernas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-std-array-std-vector-y-std-span-como-alternativas-modernas)

---

<a id="5-4-std-array-std-vector-y-std-span-como-alternativas-modernas"></a>

## 5.4. std::array, std::vector y std::span como alternativas modernas

> **Nivel orientativo:** 🟡 Intermedio

std::array representa tamaño fijo conocido en compilación; std::vector tamaño dinámico contiguo y con ownership; std::span es una vista no propietaria sobre una secuencia contigua.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N5_4["5.4. std::array, std::vector y std::span como alternativas modernas"]
    N5_4 --> N5_4_1["5.4.1. Idea intuitiva y objetivo"]
    N5_4_1 --> N5_4_2["5.4.2. Conceptos fundamentales"]
    N5_4_2 --> N5_4_3["5.4.3. Cómo interpretar este concepto en C++"]
    N5_4_3 --> N5_4_4["5.4.4. Ejemplo mínimo"]
    N5_4_4 --> N5_4_5["5.4.5. Código ejemplo previsto"]
    N5_4_5 --> N5_4_6["5.4.6. Buenas prácticas"]
    N5_4_6 --> N5_4_7["5.4.7. Errores frecuentes"]
    N5_4_7 --> N5_4_8["5.4.8. Mini resumen"]
    N5_4_8 --> N5_4_9["5.4.9. Conexiones con otros apartados"]
    N5_4_9 --> N5_4_10["5.4.10. Posibles relaciones con otras disciplinas"]
    N5_4_10 --> N5_4_11["5.4.11. Siguiente lectura recomendada"]
    click N5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-std-array-std-vector-y-std-span-como-alternativas-modernas"
    click N5_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-1-idea-intuitiva-y-objetivo"
    click N5_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-2-conceptos-fundamentales"
    click N5_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-3-como-interpretar-este-concepto-en-cpp"
    click N5_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-4-ejemplo-minimo"
    click N5_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-5-codigo-ejemplo-previsto"
    click N5_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-6-buenas-practicas"
    click N5_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-7-errores-frecuentes"
    click N5_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-8-mini-resumen"
    click N5_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-9-conexiones-con-otros-apartados"
    click N5_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-10-posibles-relaciones-con-otras-disciplinas"
    click N5_4_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-11-siguiente-lectura-recomendada"
```

<a id="5-4-1-idea-intuitiva-y-objetivo"></a>

### 5.4.1. Idea intuitiva y objetivo

std::array representa tamaño fijo conocido en compilación; std::vector tamaño dinámico contiguo y con ownership; std::span es una vista no propietaria sobre una secuencia contigua.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="5-4-2-conceptos-fundamentales"></a>

### 5.4.2. Conceptos fundamentales

- **ownership.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tamaño fijo/dinámico.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **contigüidad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **vistas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **evitar par puntero+tamaño.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="5-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 5.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="5-4-4-ejemplo-minimo"></a>

### 5.4.4. Ejemplo mínimo

```cpp
void procesar(std::span<const double> datos) {
    for (double x : datos) std::cout << x << "\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="5-4-5-codigo-ejemplo-previsto"></a>

### 5.4.5. Código ejemplo previsto

**Ruta prevista:** `C++/05_referencias_punteros_arrays_y_tiempo_de_vida/04_std_array_std_vector_y_std_span_como_alternativas_modernas.cpp`

El código completo deberá aislar **std::array, std::vector y std::span como alternativas modernas** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="5-4-6-buenas-practicas"></a>

### 5.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="5-4-7-errores-frecuentes"></a>

### 5.4.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="5-4-8-mini-resumen"></a>

### 5.4.8. Mini resumen

- **Qué es:** std::array, std::vector y std::span como alternativas modernas.
- **Idea central:** std::array representa tamaño fijo conocido en compilación; std::vector tamaño dinámico contiguo y con ownership; std::span es una vista no propietaria sobre una secuencia contigua.
- **Recordatorio:** ownership.
- **Recordatorio:** tamaño fijo/dinámico.
- **Recordatorio:** contigüidad.
- **Recordatorio:** vistas.

<a id="5-4-9-conexiones-con-otros-apartados"></a>

### 5.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [5.3. Arrays nativos y aritmética de punteros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-arrays-nativos-y-aritmetica-de-punteros) | Es el concepto anterior y aporta el contexto inmediato para **std::array, std::vector y std::span como alternativas modernas**. |
| [5.5. Duración de almacenamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-5-duracion-de-almacenamiento) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="5-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 5.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="5-4-11-siguiente-lectura-recomendada"></a>

### 5.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [5.5. Duración de almacenamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-5-duracion-de-almacenamiento)

---

<a id="5-5-duracion-de-almacenamiento"></a>

## 5.5. Duración de almacenamiento

> **Nivel orientativo:** 🟡 Intermedio

C++ distingue duración automática, estática, thread y dinámica. La palabra informal 'stack' ayuda a imaginar muchos objetos locales, pero las reglas del lenguaje se expresan en términos de storage duration y lifetime.

<a id="5-5-1-idea-intuitiva-y-objetivo"></a>

### 5.5.1. Idea intuitiva y objetivo

C++ distingue duración automática, estática, thread y dinámica. La palabra informal 'stack' ayuda a imaginar muchos objetos locales, pero las reglas del lenguaje se expresan en términos de storage duration y lifetime.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="5-5-2-conceptos-fundamentales"></a>

### 5.5.2. Conceptos fundamentales

- **automatic storage duration.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **static storage duration.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **thread storage duration.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **dynamic storage duration.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="5-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 5.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="5-5-4-ejemplo-minimo"></a>

### 5.5.4. Ejemplo mínimo

```cpp
void f() {
    int local = 0;          // automática
    static int llamadas=0; // estática
    ++llamadas;
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="5-5-5-codigo-ejemplo-previsto"></a>

### 5.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/05_referencias_punteros_arrays_y_tiempo_de_vida/05_duracion_de_almacenamiento.cpp`

El código completo deberá aislar **Duración de almacenamiento** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="5-5-6-buenas-practicas"></a>

### 5.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="5-5-7-errores-frecuentes"></a>

### 5.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="5-5-8-mini-resumen"></a>

### 5.5.8. Mini resumen

- **Qué es:** Duración de almacenamiento.
- **Idea central:** C++ distingue duración automática, estática, thread y dinámica.
- **Recordatorio:** automatic storage duration.
- **Recordatorio:** static storage duration.
- **Recordatorio:** thread storage duration.
- **Recordatorio:** dynamic storage duration.

<a id="5-5-9-conexiones-con-otros-apartados"></a>

### 5.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [5.4. std::array, std::vector y std::span como alternativas modernas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-std-array-std-vector-y-std-span-como-alternativas-modernas) | Es el concepto anterior y aporta el contexto inmediato para **Duración de almacenamiento**. |
| [5.6. Tiempo de vida y referencias colgantes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-tiempo-de-vida-y-referencias-colgantes) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="5-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 5.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="5-5-11-siguiente-lectura-recomendada"></a>

### 5.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [5.6. Tiempo de vida y referencias colgantes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-tiempo-de-vida-y-referencias-colgantes)

---

<a id="5-6-tiempo-de-vida-y-referencias-colgantes"></a>

## 5.6. Tiempo de vida y referencias colgantes

> **Nivel orientativo:** 🟡 Intermedio

Una dirección puede seguir siendo numéricamente la misma después de que el objeto haya muerto, pero usarla como si el objeto siguiera vivo puede ser inválido. El lifetime es una propiedad semántica, no solo una cuestión de memoria reservada.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N5_6["5.6. Tiempo de vida y referencias colgantes"]
    N5_6 --> N5_6_1["5.6.1. Idea intuitiva y objetivo"]
    N5_6_1 --> N5_6_2["5.6.2. Conceptos fundamentales"]
    N5_6_2 --> N5_6_3["5.6.3. Cómo interpretar este concepto en C++"]
    N5_6_3 --> N5_6_4["5.6.4. Ejemplo mínimo"]
    N5_6_4 --> N5_6_5["5.6.5. Código ejemplo previsto"]
    N5_6_5 --> N5_6_6["5.6.6. Imágenes y resultado visual previstos"]
    N5_6_6 --> N5_6_7["5.6.7. Buenas prácticas"]
    N5_6_7 --> N5_6_8["5.6.8. Errores frecuentes"]
    N5_6_8 --> N5_6_9["5.6.9. Mini resumen"]
    N5_6_9 --> N5_6_10["5.6.10. Conexiones con otros apartados"]
    N5_6_10 --> N5_6_11["5.6.11. Posibles relaciones con otras disciplinas"]
    N5_6_11 --> N5_6_12["5.6.12. Siguiente lectura recomendada"]
    click N5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-tiempo-de-vida-y-referencias-colgantes"
    click N5_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-1-idea-intuitiva-y-objetivo"
    click N5_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-2-conceptos-fundamentales"
    click N5_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-3-como-interpretar-este-concepto-en-cpp"
    click N5_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-4-ejemplo-minimo"
    click N5_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-5-codigo-ejemplo-previsto"
    click N5_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-6-imagenes-y-resultado-visual-previstos"
    click N5_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-7-buenas-practicas"
    click N5_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-8-errores-frecuentes"
    click N5_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-9-mini-resumen"
    click N5_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-10-conexiones-con-otros-apartados"
    click N5_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-11-posibles-relaciones-con-otras-disciplinas"
    click N5_6_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-12-siguiente-lectura-recomendada"
```

<a id="5-6-1-idea-intuitiva-y-objetivo"></a>

### 5.6.1. Idea intuitiva y objetivo

Una dirección puede seguir siendo numéricamente la misma después de que el objeto haya muerto, pero usarla como si el objeto siguiera vivo puede ser inválido. El lifetime es una propiedad semántica, no solo una cuestión de memoria reservada.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="5-6-2-conceptos-fundamentales"></a>

### 5.6.2. Conceptos fundamentales

- **lifetime.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **dangling pointer/reference.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **temporales.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **lifetime extension limitado.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="5-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 5.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="5-6-4-ejemplo-minimo"></a>

### 5.6.4. Ejemplo mínimo

```cpp
const int& r = 42; // la referencia const extiende la vida de este temporal
std::cout << r << "\n";
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="5-6-5-codigo-ejemplo-previsto"></a>

### 5.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/05_referencias_punteros_arrays_y_tiempo_de_vida/06_tiempo_de_vida_y_referencias_colgantes.cpp`

El código completo deberá aislar **Tiempo de vida y referencias colgantes** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="5-6-6-imagenes-y-resultado-visual-previstos"></a>

### 5.6.6. Imágenes y resultado visual previstos

Línea temporal: construcción → objeto vivo → destrucción → referencia colgante.

**Ruta prevista:** `C++/assets/05_referencias_punteros_arrays_y_tiempo_de_vida/06_tiempo_de_vida_y_referencias_colgantes.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="5-6-7-buenas-practicas"></a>

### 5.6.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="5-6-8-errores-frecuentes"></a>

### 5.6.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="5-6-9-mini-resumen"></a>

### 5.6.9. Mini resumen

- **Qué es:** Tiempo de vida y referencias colgantes.
- **Idea central:** Una dirección puede seguir siendo numéricamente la misma después de que el objeto haya muerto, pero usarla como si el objeto siguiera vivo puede ser inválido.
- **Recordatorio:** lifetime.
- **Recordatorio:** dangling pointer/reference.
- **Recordatorio:** temporales.
- **Recordatorio:** lifetime extension limitado.

<a id="5-6-10-conexiones-con-otros-apartados"></a>

### 5.6.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [5.5. Duración de almacenamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-5-duracion-de-almacenamiento) | Es el concepto anterior y aporta el contexto inmediato para **Tiempo de vida y referencias colgantes**. |
| [5.7. new/delete y por qué no son el estilo por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-7-new-delete-y-por-que-no-son-el-estilo-por-defecto) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="5-6-11-posibles-relaciones-con-otras-disciplinas"></a>

### 5.6.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="5-6-12-siguiente-lectura-recomendada"></a>

### 5.6.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [5.7. new/delete y por qué no son el estilo por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-7-new-delete-y-por-que-no-son-el-estilo-por-defecto)

---

<a id="5-7-new-delete-y-por-que-no-son-el-estilo-por-defecto"></a>

## 5.7. new/delete y por qué no son el estilo por defecto

> **Nivel orientativo:** 🟡 Intermedio

Las expresiones new y delete forman parte del lenguaje y deben reconocerse, pero el código moderno suele delegar ownership en objetos RAII y contenedores. Gestionar manualmente memoria multiplica caminos de error.

<a id="5-7-1-idea-intuitiva-y-objetivo"></a>

### 5.7.1. Idea intuitiva y objetivo

Las expresiones new y delete forman parte del lenguaje y deben reconocerse, pero el código moderno suele delegar ownership en objetos RAII y contenedores. Gestionar manualmente memoria multiplica caminos de error.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="5-7-2-conceptos-fundamentales"></a>

### 5.7.2. Conceptos fundamentales

- **new-expression.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **delete-expression.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **new[]/delete[].** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **fugas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **double delete.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="5-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 5.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="5-7-4-ejemplo-minimo"></a>

### 5.7.4. Ejemplo mínimo

```cpp
auto valor = std::make_unique<int>(42); // preferencia habitual
std::cout << *valor << "\n";
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="5-7-5-codigo-ejemplo-previsto"></a>

### 5.7.5. Código ejemplo previsto

**Ruta prevista:** `C++/05_referencias_punteros_arrays_y_tiempo_de_vida/07_new_delete_y_por_que_no_son_el_estilo_por_defecto.cpp`

El código completo deberá aislar **new/delete y por qué no son el estilo por defecto** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="5-7-6-buenas-practicas"></a>

### 5.7.6. Buenas prácticas

Usar contenedores y smart pointers para expresar ownership.

<a id="5-7-7-errores-frecuentes"></a>

### 5.7.7. Errores frecuentes

Introducir new/delete manualmente cuando std::vector o std::unique_ptr resuelven el problema.

---

<a id="5-7-8-mini-resumen"></a>

### 5.7.8. Mini resumen

- **Qué es:** new/delete y por qué no son el estilo por defecto.
- **Idea central:** Las expresiones new y delete forman parte del lenguaje y deben reconocerse, pero el código moderno suele delegar ownership en objetos RAII y contenedores.
- **Recordatorio:** new-expression.
- **Recordatorio:** delete-expression.
- **Recordatorio:** new[]/delete[].
- **Recordatorio:** fugas.

<a id="5-7-9-conexiones-con-otros-apartados"></a>

### 5.7.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [5.6. Tiempo de vida y referencias colgantes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-tiempo-de-vida-y-referencias-colgantes) | Es el concepto anterior y aporta el contexto inmediato para **new/delete y por qué no son el estilo por defecto**. |
| [5.8. Memoria contigua, sizeof y alignof](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-memoria-contigua-sizeof-y-alignof) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="5-7-10-posibles-relaciones-con-otras-disciplinas"></a>

### 5.7.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="5-7-11-siguiente-lectura-recomendada"></a>

### 5.7.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [5.8. Memoria contigua, sizeof y alignof](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-memoria-contigua-sizeof-y-alignof)

---

<a id="5-8-memoria-contigua-sizeof-y-alignof"></a>

## 5.8. Memoria contigua, sizeof y alignof

> **Nivel orientativo:** 🟡 Intermedio

sizeof informa del tamaño de representación de un tipo u objeto; alignof de su requisito de alineación. Estos valores importan en estructuras, buffers y rendimiento, pero no deben confundirse con 'cantidad de información útil'.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N5_8["5.8. Memoria contigua, sizeof y alignof"]
    N5_8 --> N5_8_1["5.8.1. Idea intuitiva y objetivo"]
    N5_8_1 --> N5_8_2["5.8.2. Conceptos fundamentales"]
    N5_8_2 --> N5_8_3["5.8.3. Cómo interpretar este concepto en C++"]
    N5_8_3 --> N5_8_4["5.8.4. Ejemplo mínimo"]
    N5_8_4 --> N5_8_5["5.8.5. Código ejemplo previsto"]
    N5_8_5 --> N5_8_6["5.8.6. Imágenes y resultado visual previstos"]
    N5_8_6 --> N5_8_7["5.8.7. Buenas prácticas"]
    N5_8_7 --> N5_8_8["5.8.8. Errores frecuentes"]
    N5_8_8 --> N5_8_9["5.8.9. Mini resumen"]
    N5_8_9 --> N5_8_10["5.8.10. Conexiones con otros apartados"]
    N5_8_10 --> N5_8_11["5.8.11. Posibles relaciones con otras disciplinas"]
    N5_8_11 --> N5_8_12["5.8.12. Siguiente lectura recomendada"]
    click N5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-memoria-contigua-sizeof-y-alignof"
    click N5_8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-1-idea-intuitiva-y-objetivo"
    click N5_8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-2-conceptos-fundamentales"
    click N5_8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-3-como-interpretar-este-concepto-en-cpp"
    click N5_8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-4-ejemplo-minimo"
    click N5_8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-5-codigo-ejemplo-previsto"
    click N5_8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-6-imagenes-y-resultado-visual-previstos"
    click N5_8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-7-buenas-practicas"
    click N5_8_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-8-errores-frecuentes"
    click N5_8_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-9-mini-resumen"
    click N5_8_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-10-conexiones-con-otros-apartados"
    click N5_8_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-11-posibles-relaciones-con-otras-disciplinas"
    click N5_8_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-12-siguiente-lectura-recomendada"
```

<a id="5-8-1-idea-intuitiva-y-objetivo"></a>

### 5.8.1. Idea intuitiva y objetivo

sizeof informa del tamaño de representación de un tipo u objeto; alignof de su requisito de alineación. Estos valores importan en estructuras, buffers y rendimiento, pero no deben confundirse con 'cantidad de información útil'.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="5-8-2-conceptos-fundamentales"></a>

### 5.8.2. Conceptos fundamentales

- **sizeof.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **alignof.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **contigüidad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **padding como anticipo.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="5-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 5.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="5-8-4-ejemplo-minimo"></a>

### 5.8.4. Ejemplo mínimo

```cpp
std::cout << sizeof(double) << "\n";
std::cout << alignof(double) << "\n";
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="5-8-5-codigo-ejemplo-previsto"></a>

### 5.8.5. Código ejemplo previsto

**Ruta prevista:** `C++/05_referencias_punteros_arrays_y_tiempo_de_vida/08_memoria_contigua_sizeof_y_alignof.cpp`

El código completo deberá aislar **Memoria contigua, sizeof y alignof** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="5-8-6-imagenes-y-resultado-visual-previstos"></a>

### 5.8.6. Imágenes y resultado visual previstos

Captura comparando sizeof de varios tipos en la plataforma Ubuntu usada.

**Ruta prevista:** `C++/assets/05_referencias_punteros_arrays_y_tiempo_de_vida/08_memoria_contigua_sizeof_y_alignof.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="5-8-7-buenas-practicas"></a>

### 5.8.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="5-8-8-errores-frecuentes"></a>

### 5.8.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="5-8-9-mini-resumen"></a>

### 5.8.9. Mini resumen

- **Qué es:** Memoria contigua, sizeof y alignof.
- **Idea central:** sizeof informa del tamaño de representación de un tipo u objeto; alignof de su requisito de alineación.
- **Recordatorio:** sizeof.
- **Recordatorio:** alignof.
- **Recordatorio:** contigüidad.
- **Recordatorio:** padding como anticipo.

<a id="5-8-10-conexiones-con-otros-apartados"></a>

### 5.8.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [5.7. new/delete y por qué no son el estilo por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-7-new-delete-y-por-que-no-son-el-estilo-por-defecto) | Es el concepto anterior y aporta el contexto inmediato para **Memoria contigua, sizeof y alignof**. |
| [5.9. Modelo mental de ownership](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-modelo-mental-de-ownership) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="5-8-11-posibles-relaciones-con-otras-disciplinas"></a>

### 5.8.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="5-8-12-siguiente-lectura-recomendada"></a>

### 5.8.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [5.9. Modelo mental de ownership](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-modelo-mental-de-ownership)

---

<a id="5-9-modelo-mental-de-ownership"></a>

## 5.9. Modelo mental de ownership

> **Nivel orientativo:** 🟡 Intermedio

Antes de entrar en RAII formal conviene clasificar cada acceso: propietario, compartido o no propietario. Un puntero crudo no debería dejar dudas sobre quién destruye el recurso.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N5_9["5.9. Modelo mental de ownership"]
    N5_9 --> N5_9_1["5.9.1. Idea intuitiva y objetivo"]
    N5_9_1 --> N5_9_2["5.9.2. Conceptos fundamentales"]
    N5_9_2 --> N5_9_3["5.9.3. Cómo interpretar este concepto en C++"]
    N5_9_3 --> N5_9_4["5.9.4. Código ejemplo previsto"]
    N5_9_4 --> N5_9_5["5.9.5. Imágenes y resultado visual previstos"]
    N5_9_5 --> N5_9_6["5.9.6. Buenas prácticas"]
    N5_9_6 --> N5_9_7["5.9.7. Errores frecuentes"]
    N5_9_7 --> N5_9_8["5.9.8. Mini resumen"]
    N5_9_8 --> N5_9_9["5.9.9. Conexiones con otros apartados"]
    N5_9_9 --> N5_9_10["5.9.10. Posibles relaciones con otras disciplinas"]
    N5_9_10 --> N5_9_11["5.9.11. Siguiente lectura recomendada"]
    click N5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-modelo-mental-de-ownership"
    click N5_9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-1-idea-intuitiva-y-objetivo"
    click N5_9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-2-conceptos-fundamentales"
    click N5_9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-3-como-interpretar-este-concepto-en-cpp"
    click N5_9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-4-codigo-ejemplo-previsto"
    click N5_9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-5-imagenes-y-resultado-visual-previstos"
    click N5_9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-6-buenas-practicas"
    click N5_9_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-7-errores-frecuentes"
    click N5_9_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-8-mini-resumen"
    click N5_9_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-9-conexiones-con-otros-apartados"
    click N5_9_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-10-posibles-relaciones-con-otras-disciplinas"
    click N5_9_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-11-siguiente-lectura-recomendada"
```

<a id="5-9-1-idea-intuitiva-y-objetivo"></a>

### 5.9.1. Idea intuitiva y objetivo

Antes de entrar en RAII formal conviene clasificar cada acceso: propietario, compartido o no propietario. Un puntero crudo no debería dejar dudas sobre quién destruye el recurso.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="5-9-2-conceptos-fundamentales"></a>

### 5.9.2. Conceptos fundamentales

- **owner.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **borrow/view.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **transferencia.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **propiedad compartida solo cuando sea real.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="5-9-3-como-interpretar-este-concepto-en-cpp"></a>

### 5.9.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="5-9-4-codigo-ejemplo-previsto"></a>

### 5.9.4. Código ejemplo previsto

**Ruta prevista:** `C++/05_referencias_punteros_arrays_y_tiempo_de_vida/09_modelo_mental_de_ownership.cpp`

El código completo deberá aislar **Modelo mental de ownership** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="5-9-5-imagenes-y-resultado-visual-previstos"></a>

### 5.9.5. Imágenes y resultado visual previstos

Árbol de decisión ownership → unique_ptr / shared_ptr / referencia-span-puntero no propietario.

**Ruta prevista:** `C++/assets/05_referencias_punteros_arrays_y_tiempo_de_vida/09_modelo_mental_de_ownership.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="5-9-6-buenas-practicas"></a>

### 5.9.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="5-9-7-errores-frecuentes"></a>

### 5.9.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="5-9-8-mini-resumen"></a>

### 5.9.8. Mini resumen

- **Qué es:** Modelo mental de ownership.
- **Idea central:** Antes de entrar en RAII formal conviene clasificar cada acceso: propietario, compartido o no propietario.
- **Recordatorio:** owner.
- **Recordatorio:** borrow/view.
- **Recordatorio:** transferencia.
- **Recordatorio:** propiedad compartida solo cuando sea real.

<a id="5-9-9-conexiones-con-otros-apartados"></a>

### 5.9.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [5.8. Memoria contigua, sizeof y alignof](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-memoria-contigua-sizeof-y-alignof) | Es el concepto anterior y aporta el contexto inmediato para **Modelo mental de ownership**. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="5-9-10-posibles-relaciones-con-otras-disciplinas"></a>

### 5.9.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="5-9-11-siguiente-lectura-recomendada"></a>

### 5.9.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6. Clases, objetos y diseño orientado a objetos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-clases-objetos-y-diseno-orientado-a-objetos)

---

## 🧠 Qué deberías saber después del apartado 5

- [ ] Puedo explicar **5.1. Direcciones, referencias y alias** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **5.2. Punteros y nullptr** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **5.3. Arrays nativos y aritmética de punteros** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **5.4. std::array, std::vector y std::span como alternativas modernas** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **5.5. Duración de almacenamiento** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **5.6. Tiempo de vida y referencias colgantes** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **5.7. new/delete y por qué no son el estilo por defecto** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **5.8. Memoria contigua, sizeof y alignof** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **5.9. Modelo mental de ownership** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#5-referencias-punteros-arrays-y-tiempo-de-vida)
---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [C++ (3) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3))

La siguiente página continúa con:

- **6. Clases, objetos y diseño orientado a objetos**
- **6.1. class, struct, miembros y encapsulación**

> **Siguiente lectura recomendada:**  
> [6.1. class, struct, miembros y encapsulación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-class-struct-miembros-y-encapsulacion)

---

[⬆️ Volver al índice de esta página](#indice-pagina-2)  
[⬅️ Volver a la página anterior](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
