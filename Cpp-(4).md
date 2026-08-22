<a id="inicio-pagina-4"></a>

# C++ (4)

> Continuación de la hoja **C++**. Esta página reúne los apartados **8** del temario general.

## ⬅️ Páginas anteriores

- [Volver a C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Volver a C++ (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2))
- [Volver a C++ (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3))

## ➡️ Páginas siguientes

- [Ir a C++ (5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5))
- [Ir a C++ (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6))
- [Ir a C++ (7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7))
- [Ir a C++ (8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8))
- [Ir a C++ (9)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9))
- [Ir a C++ (10)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10))

---

<a id="indice-cpp-4"></a>

## 📑 Índice de esta página

8. [Biblioteca estándar: contenedores, utilidades y vocabulario](#8-biblioteca-estandar-contenedores-utilidades-y-vocabulario)
   - [8.1. std::string y std::string_view](#8-1-std-string-y-std-string-view)
   - [8.2. std::array y std::vector](#8-2-std-array-y-std-vector)
   - [8.3. deque, list y forward_list](#8-3-deque-list-y-forward-list)
   - [8.4. map, unordered_map, set y unordered_set](#8-4-map-unordered-map-set-y-unordered-set)
   - [8.5. stack, queue y priority_queue](#8-5-stack-queue-y-priority-queue)
   - [8.6. pair, tuple y structured bindings](#8-6-pair-tuple-y-structured-bindings)
   - [8.7. optional, variant y any](#8-7-optional-variant-y-any)
   - [8.8. chrono, filesystem y random](#8-8-chrono-filesystem-y-random)
   - [8.9. numeric, limits, bitset y utilidades numéricas](#8-9-numeric-limits-bitset-y-utilidades-numericas)
   - [8.10. Vistas no propietarias y lifetime](#8-10-vistas-no-propietarias-y-lifetime)
   - [8.11. Ficheros, streams y formateo](#8-11-ficheros-streams-y-formateo)

---

<a id="8-biblioteca-estandar-contenedores-utilidades-y-vocabulario"></a>

# 8. Biblioteca estándar: contenedores, utilidades y vocabulario

## 📚 Bibliografía y enlaces de interés


- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Biblioteca estándar: contenedores, utilidades y vocabulario**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Standard library](https://en.cppreference.com/w/cpp/standard_library) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Biblioteca estándar: contenedores, utilidades y vocabulario**.

La biblioteca estándar es parte esencial de C++. Antes de crear una estructura propia conviene conocer los tipos de vocabulario y contenedores que ya expresan ownership, ausencia, alternativas, tiempo, rutas o secuencias.
Este bloque agrupa los conceptos **8.1–8.11**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    SEC["8. Biblioteca estándar: contenedores, utilidades y vocabulario"]
    SEC --> A8_1["8.1. std::string y std::string_view"]
    click A8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-1-std-string-y-std-string-view" "Ir a 8.1"
    SEC --> A8_2["8.2. std::array y std::vector"]
    click A8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-std-array-y-std-vector" "Ir a 8.2"
    SEC --> A8_3["8.3. deque, list y forward_list"]
    click A8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-deque-list-y-forward-list" "Ir a 8.3"
    SEC --> A8_4["8.4. map, unordered_map, set y unordered_set"]
    click A8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-map-unordered-map-set-y-unordered-set" "Ir a 8.4"
    SEC --> A8_5["8.5. stack, queue y priority_queue"]
    click A8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-5-stack-queue-y-priority-queue" "Ir a 8.5"
    SEC --> A8_6["8.6. pair, tuple y structured bindings"]
    click A8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-6-pair-tuple-y-structured-bindings" "Ir a 8.6"
    SEC --> A8_7["8.7. optional, variant y any"]
    click A8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-7-optional-variant-y-any" "Ir a 8.7"
    SEC --> A8_8["8.8. chrono, filesystem y random"]
    click A8_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-8-chrono-filesystem-y-random" "Ir a 8.8"
    SEC --> A8_9["8.9. numeric, limits, bitset y utilidades numéricas"]
    click A8_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-9-numeric-limits-bitset-y-utilidades-numericas" "Ir a 8.9"
    SEC --> A8_10["8.10. Vistas no propietarias y lifetime"]
    click A8_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-vistas-no-propietarias-y-lifetime" "Ir a 8.10"
    SEC --> A8_11["8.11. Ficheros, streams y formateo"]
    click A8_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-ficheros-streams-y-formateo" "Ir a 8.11"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-biblioteca-estandar-contenedores-utilidades-y-vocabulario" "Ir al apartado 8"
```

### 📎 Recursos complementarios

- [cppreference — Containers](https://en.cppreference.com/w/cpp/container) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Biblioteca estándar: contenedores, utilidades y vocabulario**.
- [cppreference — Utilities](https://en.cppreference.com/w/cpp/utility) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Biblioteca estándar: contenedores, utilidades y vocabulario**.


<a id="8-1-std-string-y-std-string-view"></a>

## 8.1. std::string y std::string_view

> **Nivel orientativo:** 🟡 Intermedio

std::string posee caracteres; string_view es una vista no propietaria. La segunda evita copias para lectura, pero exige que la secuencia referenciada siga viva.

<a id="8-1-1-idea-intuitiva-y-objetivo"></a>

### 8.1.1. Idea intuitiva y objetivo

std::string posee caracteres; string_view es una vista no propietaria. La segunda evita copias para lectura, pero exige que la secuencia referenciada siga viva.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-1-2-conceptos-fundamentales"></a>

### 8.1.2. Conceptos fundamentales

- **ownership.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **size/data.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **substring.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **string_view lifetime.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-1-4-ejemplo-minimo"></a>

### 8.1.4. Ejemplo mínimo

```cpp
void log(std::string_view mensaje) {
    std::cout << mensaje << "\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="8-1-5-codigo-ejemplo-previsto"></a>

### 8.1.5. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **std::string y std::string_view** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-1-6-buenas-practicas"></a>

### 8.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-1-7-errores-frecuentes"></a>

### 8.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="8-1-8-mini-resumen"></a>

### 8.1.8. Mini resumen

- **Qué es:** std::string y std::string_view.
- **Idea central:** std::string posee caracteres; string_view es una vista no propietaria.
- **Recordatorio:** ownership.
- **Recordatorio:** size/data.
- **Recordatorio:** substring.
- **Recordatorio:** string_view lifetime.

<a id="8-1-9-conexiones-con-otros-apartados"></a>

### 8.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.2. std::array y std::vector](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-std-array-y-std-vector) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 8.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-1-11-siguiente-lectura-recomendada"></a>

### 8.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.2. std::array y std::vector](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-std-array-y-std-vector)

---

<a id="8-2-std-array-y-std-vector"></a>

## 8.2. std::array y std::vector

> **Nivel orientativo:** 🟡 Intermedio

array fija el tamaño en el tipo; vector gestiona un buffer dinámico contiguo. vector es una de las estructuras por defecto más importantes por su localidad y API.

### 🧠 Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N8_2["8.2. std::array y std::vector"]
    N8_2 --> N8_2_1["8.2.1. Idea intuitiva y objetivo"]
    N8_2_1 --> N8_2_2["8.2.2. Conceptos fundamentales"]
    N8_2_2 --> N8_2_3["8.2.3. Cómo interpretar este concepto en C++"]
    N8_2_3 --> N8_2_4["8.2.4. Ejemplo mínimo"]
    N8_2_4 --> N8_2_5["8.2.5. Código ejemplo previsto"]
    N8_2_5 --> N8_2_6["8.2.6. Imágenes y resultado visual previstos"]
    N8_2_6 --> N8_2_7["8.2.7. Buenas prácticas"]
    N8_2_7 --> N8_2_8["8.2.8. Errores frecuentes"]
    N8_2_8 --> N8_2_9["8.2.9. Mini resumen"]
    N8_2_9 --> N8_2_10["8.2.10. Conexiones con otros apartados"]
    N8_2_10 --> N8_2_11["8.2.11. Posibles relaciones con otras disciplinas"]
    N8_2_11 --> N8_2_12["8.2.12. Siguiente lectura recomendada"]
    click N8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-std-array-y-std-vector"
    click N8_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-1-idea-intuitiva-y-objetivo"
    click N8_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-2-conceptos-fundamentales"
    click N8_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-3-como-interpretar-este-concepto-en-cpp"
    click N8_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-4-ejemplo-minimo"
    click N8_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-5-codigo-ejemplo-previsto"
    click N8_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-6-imagenes-y-resultado-visual-previstos"
    click N8_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-7-buenas-practicas"
    click N8_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-8-errores-frecuentes"
    click N8_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-9-mini-resumen"
    click N8_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-10-conexiones-con-otros-apartados"
    click N8_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-11-posibles-relaciones-con-otras-disciplinas"
    click N8_2_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-12-siguiente-lectura-recomendada"
```

<a id="8-2-1-idea-intuitiva-y-objetivo"></a>

### 8.2.1. Idea intuitiva y objetivo

array fija el tamaño en el tipo; vector gestiona un buffer dinámico contiguo. vector es una de las estructuras por defecto más importantes por su localidad y API.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-2-2-conceptos-fundamentales"></a>

### 8.2.2. Conceptos fundamentales

- **size/capacity.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **push_back/emplace_back.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **reserve.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **invalidación de iteradores.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **contigüidad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-2-4-ejemplo-minimo"></a>

### 8.2.4. Ejemplo mínimo

```cpp
std::vector<double> medidas;
medidas.reserve(1000);
medidas.push_back(1.2);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="8-2-5-codigo-ejemplo-previsto"></a>

### 8.2.5. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **std::array y std::vector** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-2-6-imagenes-y-resultado-visual-previstos"></a>

### 8.2.6. Imágenes y resultado visual previstos

Animación capacity 1→2→4 mostrando realocación e invalidación.

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="8-2-7-buenas-practicas"></a>

### 8.2.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-2-8-errores-frecuentes"></a>

### 8.2.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="8-2-9-mini-resumen"></a>

### 8.2.9. Mini resumen

- **Qué es:** std::array y std::vector.
- **Idea central:** array fija el tamaño en el tipo; vector gestiona un buffer dinámico contiguo.
- **Recordatorio:** size/capacity.
- **Recordatorio:** push_back/emplace_back.
- **Recordatorio:** reserve.
- **Recordatorio:** invalidación de iteradores.

<a id="8-2-10-conexiones-con-otros-apartados"></a>

### 8.2.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.1. std::string y std::string_view](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-1-std-string-y-std-string-view) | Es el concepto anterior y aporta el contexto inmediato para **std::array y std::vector**. |
| [8.3. deque, list y forward_list](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-deque-list-y-forward-list) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-2-11-posibles-relaciones-con-otras-disciplinas"></a>

### 8.2.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-2-12-siguiente-lectura-recomendada"></a>

### 8.2.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.3. deque, list y forward_list](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-deque-list-y-forward-list)

---

<a id="8-3-deque-list-y-forward-list"></a>

## 8.3. deque, list y forward_list

> **Nivel orientativo:** 🟡 Intermedio

Estos contenedores tienen propiedades distintas de vector. No deben elegirse por intuición verbal sino por operaciones, invalidación, localidad y requisitos concretos.

### 🧠 Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N8_3["8.3. deque, list y forward_list"]
    N8_3 --> N8_3_1["8.3.1. Idea intuitiva y objetivo"]
    N8_3_1 --> N8_3_2["8.3.2. Conceptos fundamentales"]
    N8_3_2 --> N8_3_3["8.3.3. Cómo interpretar este concepto en C++"]
    N8_3_3 --> N8_3_4["8.3.4. Código ejemplo previsto"]
    N8_3_4 --> N8_3_5["8.3.5. Buenas prácticas"]
    N8_3_5 --> N8_3_6["8.3.6. Errores frecuentes"]
    N8_3_6 --> N8_3_7["8.3.7. Mini resumen"]
    N8_3_7 --> N8_3_8["8.3.8. Conexiones con otros apartados"]
    N8_3_8 --> N8_3_9["8.3.9. Posibles relaciones con otras disciplinas"]
    N8_3_9 --> N8_3_10["8.3.10. Siguiente lectura recomendada"]
    click N8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-deque-list-y-forward-list"
    click N8_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-1-idea-intuitiva-y-objetivo"
    click N8_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-2-conceptos-fundamentales"
    click N8_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-3-como-interpretar-este-concepto-en-cpp"
    click N8_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-4-codigo-ejemplo-previsto"
    click N8_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-5-buenas-practicas"
    click N8_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-6-errores-frecuentes"
    click N8_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-7-mini-resumen"
    click N8_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-8-conexiones-con-otros-apartados"
    click N8_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-9-posibles-relaciones-con-otras-disciplinas"
    click N8_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-10-siguiente-lectura-recomendada"
```

<a id="8-3-1-idea-intuitiva-y-objetivo"></a>

### 8.3.1. Idea intuitiva y objetivo

Estos contenedores tienen propiedades distintas de vector. No deben elegirse por intuición verbal sino por operaciones, invalidación, localidad y requisitos concretos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-3-2-conceptos-fundamentales"></a>

### 8.3.2. Conceptos fundamentales

- **deque.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **list.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **forward_list.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **localidad de memoria.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **coste de inserción no equivale a coste total.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-3-4-codigo-ejemplo-previsto"></a>

### 8.3.4. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **deque, list y forward_list** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-3-5-buenas-practicas"></a>

### 8.3.5. Buenas prácticas

Empezar por vector y cambiar cuando una necesidad medida justifique otra estructura.

<a id="8-3-6-errores-frecuentes"></a>

### 8.3.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="8-3-7-mini-resumen"></a>

### 8.3.7. Mini resumen

- **Qué es:** deque, list y forward_list.
- **Idea central:** Estos contenedores tienen propiedades distintas de vector.
- **Recordatorio:** deque.
- **Recordatorio:** list.
- **Recordatorio:** forward_list.
- **Recordatorio:** localidad de memoria.

<a id="8-3-8-conexiones-con-otros-apartados"></a>

### 8.3.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.2. std::array y std::vector](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-std-array-y-std-vector) | Es el concepto anterior y aporta el contexto inmediato para **deque, list y forward_list**. |
| [8.4. map, unordered_map, set y unordered_set](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-map-unordered-map-set-y-unordered-set) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-3-9-posibles-relaciones-con-otras-disciplinas"></a>

### 8.3.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-3-10-siguiente-lectura-recomendada"></a>

### 8.3.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.4. map, unordered_map, set y unordered_set](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-map-unordered-map-set-y-unordered-set)

---

<a id="8-4-map-unordered-map-set-y-unordered-set"></a>

## 8.4. map, unordered_map, set y unordered_set

> **Nivel orientativo:** 🟡 Intermedio

Los contenedores asociativos ordenados usan una relación de orden; los unordered usan hashing. La elección afecta orden de iteración, complejidad esperada, memoria y requisitos del tipo clave.

### 🧠 Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N8_4["8.4. map, unordered_map, set y unordered_set"]
    N8_4 --> N8_4_1["8.4.1. Idea intuitiva y objetivo"]
    N8_4_1 --> N8_4_2["8.4.2. Conceptos fundamentales"]
    N8_4_2 --> N8_4_3["8.4.3. Cómo interpretar este concepto en C++"]
    N8_4_3 --> N8_4_4["8.4.4. Ejemplo mínimo"]
    N8_4_4 --> N8_4_5["8.4.5. Código ejemplo previsto"]
    N8_4_5 --> N8_4_6["8.4.6. Buenas prácticas"]
    N8_4_6 --> N8_4_7["8.4.7. Errores frecuentes"]
    N8_4_7 --> N8_4_8["8.4.8. Mini resumen"]
    N8_4_8 --> N8_4_9["8.4.9. Conexiones con otros apartados"]
    N8_4_9 --> N8_4_10["8.4.10. Posibles relaciones con otras disciplinas"]
    N8_4_10 --> N8_4_11["8.4.11. Siguiente lectura recomendada"]
    click N8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-map-unordered-map-set-y-unordered-set"
    click N8_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-1-idea-intuitiva-y-objetivo"
    click N8_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-2-conceptos-fundamentales"
    click N8_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-3-como-interpretar-este-concepto-en-cpp"
    click N8_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-4-ejemplo-minimo"
    click N8_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-5-codigo-ejemplo-previsto"
    click N8_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-6-buenas-practicas"
    click N8_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-7-errores-frecuentes"
    click N8_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-8-mini-resumen"
    click N8_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-9-conexiones-con-otros-apartados"
    click N8_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-10-posibles-relaciones-con-otras-disciplinas"
    click N8_4_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-11-siguiente-lectura-recomendada"
```

<a id="8-4-1-idea-intuitiva-y-objetivo"></a>

### 8.4.1. Idea intuitiva y objetivo

Los contenedores asociativos ordenados usan una relación de orden; los unordered usan hashing. La elección afecta orden de iteración, complejidad esperada, memoria y requisitos del tipo clave.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-4-2-conceptos-fundamentales"></a>

### 8.4.2. Conceptos fundamentales

- **map/set.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **unordered_map/unordered_set.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **comparator.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **hash/equality.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **operator[] frente a at/find.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-4-4-ejemplo-minimo"></a>

### 8.4.4. Ejemplo mínimo

```cpp
std::unordered_map<std::string, double> lecturas;
lecturas["frontal"] = 0.8;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="8-4-5-codigo-ejemplo-previsto"></a>

### 8.4.5. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **map, unordered_map, set y unordered_set** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-4-6-buenas-practicas"></a>

### 8.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-4-7-errores-frecuentes"></a>

### 8.4.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="8-4-8-mini-resumen"></a>

### 8.4.8. Mini resumen

- **Qué es:** map, unordered_map, set y unordered_set.
- **Idea central:** Los contenedores asociativos ordenados usan una relación de orden; los unordered usan hashing.
- **Recordatorio:** map/set.
- **Recordatorio:** unordered_map/unordered_set.
- **Recordatorio:** comparator.
- **Recordatorio:** hash/equality.

<a id="8-4-9-conexiones-con-otros-apartados"></a>

### 8.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.3. deque, list y forward_list](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-deque-list-y-forward-list) | Es el concepto anterior y aporta el contexto inmediato para **map, unordered_map, set y unordered_set**. |
| [8.5. stack, queue y priority_queue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-5-stack-queue-y-priority-queue) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 8.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-4-11-siguiente-lectura-recomendada"></a>

### 8.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.5. stack, queue y priority_queue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-5-stack-queue-y-priority-queue)

---

<a id="8-5-stack-queue-y-priority-queue"></a>

## 8.5. stack, queue y priority_queue

> **Nivel orientativo:** 🟡 Intermedio

Son adaptadores que restringen la interfaz del contenedor subyacente para expresar LIFO, FIFO o prioridad. La wiki no desarrollará algoritmos de búsqueda; solo su interfaz y semántica.

<a id="8-5-1-idea-intuitiva-y-objetivo"></a>

### 8.5.1. Idea intuitiva y objetivo

Son adaptadores que restringen la interfaz del contenedor subyacente para expresar LIFO, FIFO o prioridad. La wiki no desarrollará algoritmos de búsqueda; solo su interfaz y semántica.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-5-2-conceptos-fundamentales"></a>

### 8.5.2. Conceptos fundamentales

- **stack.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **queue.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **priority_queue.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **top/front/back.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-5-4-codigo-ejemplo-previsto"></a>

### 8.5.4. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **stack, queue y priority_queue** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-5-5-buenas-practicas"></a>

### 8.5.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-5-6-errores-frecuentes"></a>

### 8.5.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="8-5-7-mini-resumen"></a>

### 8.5.7. Mini resumen

- **Qué es:** stack, queue y priority_queue.
- **Idea central:** Son adaptadores que restringen la interfaz del contenedor subyacente para expresar LIFO, FIFO o prioridad.
- **Recordatorio:** stack.
- **Recordatorio:** queue.
- **Recordatorio:** priority_queue.
- **Recordatorio:** top/front/back.

<a id="8-5-8-conexiones-con-otros-apartados"></a>

### 8.5.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.4. map, unordered_map, set y unordered_set](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-map-unordered-map-set-y-unordered-set) | Es el concepto anterior y aporta el contexto inmediato para **stack, queue y priority_queue**. |
| [8.6. pair, tuple y structured bindings](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-6-pair-tuple-y-structured-bindings) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-5-9-posibles-relaciones-con-otras-disciplinas"></a>

### 8.5.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-5-10-siguiente-lectura-recomendada"></a>

### 8.5.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.6. pair, tuple y structured bindings](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-6-pair-tuple-y-structured-bindings)

---

<a id="8-6-pair-tuple-y-structured-bindings"></a>

## 8.6. pair, tuple y structured bindings

> **Nivel orientativo:** 🟡 Intermedio

pair y tuple agrupan valores heterogéneos. Las structured bindings permiten nombrar sus componentes; si el resultado tiene significado de dominio, un struct con nombres suele ser más expresivo.

<a id="8-6-1-idea-intuitiva-y-objetivo"></a>

### 8.6.1. Idea intuitiva y objetivo

pair y tuple agrupan valores heterogéneos. Las structured bindings permiten nombrar sus componentes; si el resultado tiene significado de dominio, un struct con nombres suele ser más expresivo.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-6-2-conceptos-fundamentales"></a>

### 8.6.2. Conceptos fundamentales

- **std::pair.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::tuple.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::tie/get.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **structured bindings.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-6-4-ejemplo-minimo"></a>

### 8.6.4. Ejemplo mínimo

```cpp
auto [minimo, maximo] = std::minmax(3, 8);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="8-6-5-codigo-ejemplo-previsto"></a>

### 8.6.5. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **pair, tuple y structured bindings** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-6-6-buenas-practicas"></a>

### 8.6.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-6-7-errores-frecuentes"></a>

### 8.6.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="8-6-8-mini-resumen"></a>

### 8.6.8. Mini resumen

- **Qué es:** pair, tuple y structured bindings.
- **Idea central:** pair y tuple agrupan valores heterogéneos.
- **Recordatorio:** std::pair.
- **Recordatorio:** std::tuple.
- **Recordatorio:** std::tie/get.
- **Recordatorio:** structured bindings.

<a id="8-6-9-conexiones-con-otros-apartados"></a>

### 8.6.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.5. stack, queue y priority_queue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-5-stack-queue-y-priority-queue) | Es el concepto anterior y aporta el contexto inmediato para **pair, tuple y structured bindings**. |
| [8.7. optional, variant y any](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-7-optional-variant-y-any) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-6-10-posibles-relaciones-con-otras-disciplinas"></a>

### 8.6.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-6-11-siguiente-lectura-recomendada"></a>

### 8.6.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.7. optional, variant y any](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-7-optional-variant-y-any)

---

<a id="8-7-optional-variant-y-any"></a>

## 8.7. optional, variant y any

> **Nivel orientativo:** 🟡 Intermedio

optional representa presencia o ausencia; variant una alternativa cerrada entre tipos; any borrado de tipo abierto. Son herramientas distintas y deben escogerse según el contrato.

<a id="8-7-1-idea-intuitiva-y-objetivo"></a>

### 8.7.1. Idea intuitiva y objetivo

optional representa presencia o ausencia; variant una alternativa cerrada entre tipos; any borrado de tipo abierto. Son herramientas distintas y deben escogerse según el contrato.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-7-2-conceptos-fundamentales"></a>

### 8.7.2. Conceptos fundamentales

- **std::optional.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::variant.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::visit.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::any.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **evitar valores centinela.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-7-4-ejemplo-minimo"></a>

### 8.7.4. Ejemplo mínimo

```cpp
std::optional<double> buscar_distancia();
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="8-7-5-codigo-ejemplo-previsto"></a>

### 8.7.5. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **optional, variant y any** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-7-6-buenas-practicas"></a>

### 8.7.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-7-7-errores-frecuentes"></a>

### 8.7.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="8-7-8-mini-resumen"></a>

### 8.7.8. Mini resumen

- **Qué es:** optional, variant y any.
- **Idea central:** optional representa presencia o ausencia; variant una alternativa cerrada entre tipos; any borrado de tipo abierto.
- **Recordatorio:** std::optional.
- **Recordatorio:** std::variant.
- **Recordatorio:** std::visit.
- **Recordatorio:** std::any.

<a id="8-7-9-conexiones-con-otros-apartados"></a>

### 8.7.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.6. pair, tuple y structured bindings](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-6-pair-tuple-y-structured-bindings) | Es el concepto anterior y aporta el contexto inmediato para **optional, variant y any**. |
| [8.8. chrono, filesystem y random](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-8-chrono-filesystem-y-random) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-7-10-posibles-relaciones-con-otras-disciplinas"></a>

### 8.7.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-7-11-siguiente-lectura-recomendada"></a>

### 8.7.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.8. chrono, filesystem y random](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-8-chrono-filesystem-y-random)

---

<a id="8-8-chrono-filesystem-y-random"></a>

## 8.8. chrono, filesystem y random

> **Nivel orientativo:** 🟡 Intermedio

La biblioteca estándar también cubre tiempo, rutas y generación pseudoaleatoria. Utilizar estas abstracciones evita depender de formatos y APIs de plataforma para tareas comunes.

<a id="8-8-1-idea-intuitiva-y-objetivo"></a>

### 8.8.1. Idea intuitiva y objetivo

La biblioteca estándar también cubre tiempo, rutas y generación pseudoaleatoria. Utilizar estas abstracciones evita depender de formatos y APIs de plataforma para tareas comunes.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-8-2-conceptos-fundamentales"></a>

### 8.8.2. Conceptos fundamentales

- **std::chrono.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **duration/time_point.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::filesystem::path.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **random_device/mt19937/distributions.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-8-4-ejemplo-minimo"></a>

### 8.8.4. Ejemplo mínimo

```cpp
namespace fs = std::filesystem;
fs::path salida = "datos" / fs::path{"medidas.csv"};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="8-8-5-codigo-ejemplo-previsto"></a>

### 8.8.5. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **chrono, filesystem y random** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-8-6-buenas-practicas"></a>

### 8.8.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-8-7-errores-frecuentes"></a>

### 8.8.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="8-8-8-mini-resumen"></a>

### 8.8.8. Mini resumen

- **Qué es:** chrono, filesystem y random.
- **Idea central:** La biblioteca estándar también cubre tiempo, rutas y generación pseudoaleatoria.
- **Recordatorio:** std::chrono.
- **Recordatorio:** duration/time_point.
- **Recordatorio:** std::filesystem::path.
- **Recordatorio:** random_device/mt19937/distributions.

<a id="8-8-9-conexiones-con-otros-apartados"></a>

### 8.8.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.7. optional, variant y any](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-7-optional-variant-y-any) | Es el concepto anterior y aporta el contexto inmediato para **chrono, filesystem y random**. |
| [8.9. numeric, limits, bitset y utilidades numéricas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-9-numeric-limits-bitset-y-utilidades-numericas) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-8-10-posibles-relaciones-con-otras-disciplinas"></a>

### 8.8.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-8-11-siguiente-lectura-recomendada"></a>

### 8.8.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.9. numeric, limits, bitset y utilidades numéricas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-9-numeric-limits-bitset-y-utilidades-numericas)

---

<a id="8-9-numeric-limits-bitset-y-utilidades-numericas"></a>

## 8.9. numeric, limits, bitset y utilidades numéricas

> **Nivel orientativo:** 🟡 Intermedio

C++ ofrece acumulación, límites de representación, operaciones numéricas y estructuras de bits. Deben conocerse como herramientas de lenguaje/biblioteca, no como sustituto de una wiki de métodos matemáticos.

<a id="8-9-1-idea-intuitiva-y-objetivo"></a>

### 8.9.1. Idea intuitiva y objetivo

C++ ofrece acumulación, límites de representación, operaciones numéricas y estructuras de bits. Deben conocerse como herramientas de lenguaje/biblioteca, no como sustituto de una wiki de métodos matemáticos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-9-2-conceptos-fundamentales"></a>

### 8.9.2. Conceptos fundamentales

- **std::accumulate.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **numeric_limits.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::bitset.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **midpoint/lerp C++20.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-9-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.9.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-9-4-ejemplo-minimo"></a>

### 8.9.4. Ejemplo mínimo

```cpp
double suma = std::accumulate(v.begin(), v.end(), 0.0);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="8-9-5-codigo-ejemplo-previsto"></a>

### 8.9.5. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **numeric, limits, bitset y utilidades numéricas** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-9-6-buenas-practicas"></a>

### 8.9.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-9-7-errores-frecuentes"></a>

### 8.9.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="8-9-8-mini-resumen"></a>

### 8.9.8. Mini resumen

- **Qué es:** numeric, limits, bitset y utilidades numéricas.
- **Idea central:** C++ ofrece acumulación, límites de representación, operaciones numéricas y estructuras de bits.
- **Recordatorio:** std::accumulate.
- **Recordatorio:** numeric_limits.
- **Recordatorio:** std::bitset.
- **Recordatorio:** midpoint/lerp C++20.

<a id="8-9-9-conexiones-con-otros-apartados"></a>

### 8.9.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.8. chrono, filesystem y random](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-8-chrono-filesystem-y-random) | Es el concepto anterior y aporta el contexto inmediato para **numeric, limits, bitset y utilidades numéricas**. |
| [8.10. Vistas no propietarias y lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-vistas-no-propietarias-y-lifetime) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-9-10-posibles-relaciones-con-otras-disciplinas"></a>

### 8.9.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-9-11-siguiente-lectura-recomendada"></a>

### 8.9.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.10. Vistas no propietarias y lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-vistas-no-propietarias-y-lifetime)

---

<a id="8-10-vistas-no-propietarias-y-lifetime"></a>

## 8.10. Vistas no propietarias y lifetime

> **Nivel orientativo:** 🟡 Intermedio

span, string_view e iteradores permiten trabajar sin copiar, pero transfieren al programador la obligación de no superar la vida del objeto observado.

### 🧠 Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N8_10["8.10. Vistas no propietarias y lifetime"]
    N8_10 --> N8_10_1["8.10.1. Idea intuitiva y objetivo"]
    N8_10_1 --> N8_10_2["8.10.2. Conceptos fundamentales"]
    N8_10_2 --> N8_10_3["8.10.3. Cómo interpretar este concepto en C++"]
    N8_10_3 --> N8_10_4["8.10.4. Código ejemplo previsto"]
    N8_10_4 --> N8_10_5["8.10.5. Imágenes y resultado visual previstos"]
    N8_10_5 --> N8_10_6["8.10.6. Buenas prácticas"]
    N8_10_6 --> N8_10_7["8.10.7. Errores frecuentes"]
    N8_10_7 --> N8_10_8["8.10.8. Mini resumen"]
    N8_10_8 --> N8_10_9["8.10.9. Conexiones con otros apartados"]
    N8_10_9 --> N8_10_10["8.10.10. Posibles relaciones con otras disciplinas"]
    N8_10_10 --> N8_10_11["8.10.11. Siguiente lectura recomendada"]
    click N8_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-vistas-no-propietarias-y-lifetime"
    click N8_10_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-1-idea-intuitiva-y-objetivo"
    click N8_10_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-2-conceptos-fundamentales"
    click N8_10_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-3-como-interpretar-este-concepto-en-cpp"
    click N8_10_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-4-codigo-ejemplo-previsto"
    click N8_10_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-5-imagenes-y-resultado-visual-previstos"
    click N8_10_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-6-buenas-practicas"
    click N8_10_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-7-errores-frecuentes"
    click N8_10_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-8-mini-resumen"
    click N8_10_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-9-conexiones-con-otros-apartados"
    click N8_10_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-10-posibles-relaciones-con-otras-disciplinas"
    click N8_10_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-11-siguiente-lectura-recomendada"
```

<a id="8-10-1-idea-intuitiva-y-objetivo"></a>

### 8.10.1. Idea intuitiva y objetivo

span, string_view e iteradores permiten trabajar sin copiar, pero transfieren al programador la obligación de no superar la vida del objeto observado.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-10-2-conceptos-fundamentales"></a>

### 8.10.2. Conceptos fundamentales

- **std::span.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::string_view.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **iterator pairs.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **borrowed data.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-10-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.10.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-10-4-codigo-ejemplo-previsto"></a>

### 8.10.4. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **Vistas no propietarias y lifetime** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-10-5-imagenes-y-resultado-visual-previstos"></a>

### 8.10.5. Imágenes y resultado visual previstos

Diagrama propietario → vista → destrucción del propietario → vista inválida.

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="8-10-6-buenas-practicas"></a>

### 8.10.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-10-7-errores-frecuentes"></a>

### 8.10.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="8-10-8-mini-resumen"></a>

### 8.10.8. Mini resumen

- **Qué es:** Vistas no propietarias y lifetime.
- **Idea central:** span, string_view e iteradores permiten trabajar sin copiar, pero transfieren al programador la obligación de no superar la vida del objeto observado.
- **Recordatorio:** std::span.
- **Recordatorio:** std::string_view.
- **Recordatorio:** iterator pairs.
- **Recordatorio:** borrowed data.

<a id="8-10-9-conexiones-con-otros-apartados"></a>

### 8.10.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.9. numeric, limits, bitset y utilidades numéricas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-9-numeric-limits-bitset-y-utilidades-numericas) | Es el concepto anterior y aporta el contexto inmediato para **Vistas no propietarias y lifetime**. |
| [8.11. Ficheros, streams y formateo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-ficheros-streams-y-formateo) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-10-10-posibles-relaciones-con-otras-disciplinas"></a>

### 8.10.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-10-11-siguiente-lectura-recomendada"></a>

### 8.10.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8.11. Ficheros, streams y formateo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-ficheros-streams-y-formateo)

---

<a id="8-11-ficheros-streams-y-formateo"></a>

## 8.11. Ficheros, streams y formateo

> **Nivel orientativo:** 🟡 Intermedio

ifstream y ofstream aplican el mismo modelo de streams a archivos y se benefician de RAII: al destruir el stream se cierra el archivo. Los estados de error deben comprobarse y las rutas deben representarse con std::filesystem::path cuando corresponda.

### 🧠 Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N8_11["8.11. Ficheros, streams y formateo"]
    N8_11 --> N8_11_1["8.11.1. Idea intuitiva y objetivo"]
    N8_11_1 --> N8_11_2["8.11.2. Conceptos fundamentales"]
    N8_11_2 --> N8_11_3["8.11.3. Cómo interpretar este concepto en C++"]
    N8_11_3 --> N8_11_4["8.11.4. Ejemplo mínimo"]
    N8_11_4 --> N8_11_5["8.11.5. Código ejemplo previsto"]
    N8_11_5 --> N8_11_6["8.11.6. Vídeo previsto"]
    N8_11_6 --> N8_11_7["8.11.7. Buenas prácticas"]
    N8_11_7 --> N8_11_8["8.11.8. Errores frecuentes"]
    N8_11_8 --> N8_11_9["8.11.9. Mini resumen"]
    N8_11_9 --> N8_11_10["8.11.10. Conexiones con otros apartados"]
    N8_11_10 --> N8_11_11["8.11.11. Posibles relaciones con otras disciplinas"]
    N8_11_11 --> N8_11_12["8.11.12. Siguiente lectura recomendada"]
    click N8_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-ficheros-streams-y-formateo"
    click N8_11_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-1-idea-intuitiva-y-objetivo"
    click N8_11_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-2-conceptos-fundamentales"
    click N8_11_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-3-como-interpretar-este-concepto-en-cpp"
    click N8_11_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-4-ejemplo-minimo"
    click N8_11_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-5-codigo-ejemplo-previsto"
    click N8_11_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-6-video-previsto"
    click N8_11_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-7-buenas-practicas"
    click N8_11_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-8-errores-frecuentes"
    click N8_11_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-9-mini-resumen"
    click N8_11_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-10-conexiones-con-otros-apartados"
    click N8_11_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-11-posibles-relaciones-con-otras-disciplinas"
    click N8_11_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-12-siguiente-lectura-recomendada"
```

<a id="8-11-1-idea-intuitiva-y-objetivo"></a>

### 8.11.1. Idea intuitiva y objetivo

ifstream y ofstream aplican el mismo modelo de streams a archivos y se benefician de RAII: al destruir el stream se cierra el archivo. Los estados de error deben comprobarse y las rutas deben representarse con std::filesystem::path cuando corresponda.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="8-11-2-conceptos-fundamentales"></a>

### 8.11.2. Conceptos fundamentales

- **std::ifstream.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::ofstream.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **open/fail/good.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **RAII de archivos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::filesystem::path.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **formateo de salida.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="8-11-3-como-interpretar-este-concepto-en-cpp"></a>

### 8.11.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="8-11-4-ejemplo-minimo"></a>

### 8.11.4. Ejemplo mínimo

```cpp
#include <fstream>

std::ofstream salida{"medidas.txt"};
if (!salida) {
    throw std::runtime_error{"No se pudo abrir medidas.txt"};
}
salida << 1.25 << "\n";
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="8-11-5-codigo-ejemplo-previsto"></a>

### 8.11.5. Código ejemplo previsto

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El código completo deberá aislar **Ficheros, streams y formateo** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="8-11-6-video-previsto"></a>

### 8.11.6. Vídeo previsto

Vídeo propio escribiendo un archivo, mostrando su contenido y provocando un error de ruta de forma controlada.

> **TODO:** definir la ruta de este recurso cuando exista en el repositorio.
El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="8-11-7-buenas-practicas"></a>

### 8.11.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="8-11-8-errores-frecuentes"></a>

### 8.11.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="8-11-9-mini-resumen"></a>

### 8.11.9. Mini resumen

- **Qué es:** Ficheros, streams y formateo.
- **Idea central:** ifstream y ofstream aplican el mismo modelo de streams a archivos y se benefician de RAII: al destruir el stream se cierra el archivo.
- **Recordatorio:** std::ifstream.
- **Recordatorio:** std::ofstream.
- **Recordatorio:** open/fail/good.
- **Recordatorio:** RAII de archivos.

<a id="8-11-10-conexiones-con-otros-apartados"></a>

### 8.11.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [8.10. Vistas no propietarias y lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-vistas-no-propietarias-y-lifetime) | Es el concepto anterior y aporta el contexto inmediato para **Ficheros, streams y formateo**. |
| [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores) | Conecta este concepto con **Iteradores, algoritmos, lambdas y ranges**, donde la misma base se utiliza desde otra perspectiva. |

<a id="8-11-11-posibles-relaciones-con-otras-disciplinas"></a>

### 8.11.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="8-11-12-siguiente-lectura-recomendada"></a>

### 8.11.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [9. Iteradores, algoritmos, lambdas y ranges](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-iteradores-algoritmos-lambdas-y-ranges)

---

## 📝 Mini resumen del apartado 8

- Puedo explicar **8.1. std::string y std::string_view** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.2. std::array y std::vector** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.3. deque, list y forward_list** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.4. map, unordered_map, set y unordered_set** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.5. stack, queue y priority_queue** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.6. pair, tuple y structured bindings** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.7. optional, variant y any** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.8. chrono, filesystem y random** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.9. numeric, limits, bitset y utilidades numéricas** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.10. Vistas no propietarias y lifetime** y reconocer un ejemplo correcto de uso.
- Puedo explicar **8.11. Ficheros, streams y formateo** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#8-biblioteca-estandar-contenedores-utilidades-y-vocabulario)
---

<a id="continuacion"></a>

---

## ➡️ Continuación de la hoja

### [C++ (5) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5))

- **9–10. Iteradores, algoritmos, lambdas y ranges → Templates, concepts y metaprogramación**

### [C++ (6) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6))

- **11–12. Preprocesador, translation units, linkage y organización física → Errores, excepciones, contratos y comportamiento indefinido**

### [C++ (7) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7))

- **13. Modelo avanzado del lenguaje y C++20**

### [C++ (8) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8))

- **14–15. Compiladores, CMake y estructura de proyectos → Debugging, sanitizers, análisis estático y testing**

### [C++ (9) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9))

- **16–17. Eigen y consumo de bibliotecas externas → Rendimiento, coste y diseño eficiente**

### [C++ (10) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10))

- **18. Síntesis, práctica integradora y conexiones**

[⬆️ Volver al índice de esta página](#indice-cpp-4)  
[🏠 Volver al índice principal de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#indice)
