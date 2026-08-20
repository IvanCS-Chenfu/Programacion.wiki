<a id="inicio-pagina-9"></a>

# C++ (9)

> Continuación de la hoja **C++**. Esta página contiene los apartados **16 a 17**.

## ⬅️ Páginas anteriores

- [Volver a la página 1 de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Volver a C++ (8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8))

## ➡️ Página siguiente

- [Ir a C++ (10)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10))

---

<a id="indice-pagina-9"></a>

## 📑 Índice de esta página

16. **[Eigen y consumo de bibliotecas externas](#16-eigen-y-consumo-de-bibliotecas-externas)**
   - [16.1. Qué aporta una biblioteca externa](#16-1-que-aporta-una-biblioteca-externa)
   - [16.2. Eigen como biblioteca header-only](#16-2-eigen-como-biblioteca-header-only)
   - [16.3. Operaciones básicas con Eigen](#16-3-operaciones-basicas-con-eigen)
   - [16.4. Alineamiento, expresiones y temporales en Eigen](#16-4-alineamiento-expresiones-y-temporales-en-eigen)
   - [16.5. Integración con CMake](#16-5-integracion-con-cmake)
17. **[Rendimiento, coste y diseño eficiente](#17-rendimiento-coste-y-diseno-eficiente)**
   - [17.1. Medir antes de optimizar](#17-1-medir-antes-de-optimizar)
   - [17.2. Copias, movimientos y asignaciones](#17-2-copias-movimientos-y-asignaciones)
   - [17.3. Capacidad y reservas](#17-3-capacidad-y-reservas)
   - [17.4. Localidad de memoria](#17-4-localidad-de-memoria)
   - [17.5. Optimización del compilador](#17-5-optimizacion-del-compilador)
   - [17.6. Assembly como herramienta puntual](#17-6-assembly-como-herramienta-puntual)
   - [17.7. Zero-cost abstractions como objetivo de diseño](#17-7-zero-cost-abstractions-como-objetivo-de-diseno)
   - [17.8. Rendimiento frente a seguridad y mantenibilidad](#17-8-rendimiento-frente-a-seguridad-y-mantenibilidad)

---

<a id="16-eigen-y-consumo-de-bibliotecas-externas"></a>

# 16. Eigen y consumo de bibliotecas externas

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Eigen y consumo de bibliotecas externas**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [Eigen — Getting started](https://eigen.tuxfamily.org/dox/GettingStarted.html) — Documentación oficial de Eigen para matrices, vectores y uso de una biblioteca C++ basada intensivamente en templates.
- [Eigen — Documentation](https://eigen.tuxfamily.org/dox/) — Documentación oficial de Eigen para matrices, vectores y uso de una biblioteca C++ basada intensivamente en templates.
- [Matrices de Transformación — wiki relacionada](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) — Hoja relacionada del proyecto para la teoría matemática; aquí solo se estudia su implementación y uso desde C++.

Eigen se usa aquí como ejemplo importante de biblioteca C++ moderna y como puente hacia cálculo numérico. La teoría matemática no se duplica: matrices y transformaciones se enlazan con Métodos Matemáticos.

Este bloque agrupa los conceptos **16.1–16.5**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["16. Eigen y consumo de bibliotecas externas"]
    MAIN --> T1["16.1. Qué aporta una biblioteca externa"]
    MAIN --> T2["16.2. Eigen como biblioteca header-only"]
    MAIN --> T3["16.3. Operaciones básicas con Eigen"]
    MAIN --> T4["16.4. Alineamiento, expresiones y temporales en Eigen"]
    MAIN --> T5["16.5. Integración con CMake"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-eigen-y-consumo-de-bibliotecas-externas" "Ir al apartado 16"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-1-que-aporta-una-biblioteca-externa" "Ir a 16.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-eigen-como-biblioteca-header-only" "Ir a 16.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-operaciones-basicas-con-eigen" "Ir a 16.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-alineamiento-expresiones-y-temporales-en-eigen" "Ir a 16.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-integracion-con-cmake" "Ir a 16.5"
```

<a id="16-1-que-aporta-una-biblioteca-externa"></a>

## 16.1. Qué aporta una biblioteca externa

> **Nivel orientativo:** 🟡 Intermedio

Una dependencia externa incorpora una API, requisitos de compilación, versión y licencia. Consumirla correctamente implica entender su modelo de tipos y cómo se integra en CMake.

<a id="16-1-1-idea-intuitiva-y-objetivo"></a>

### 16.1.1. Idea intuitiva y objetivo

Una dependencia externa incorpora una API, requisitos de compilación, versión y licencia. Consumirla correctamente implica entender su modelo de tipos y cómo se integra en CMake.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="16-1-2-conceptos-fundamentales"></a>

### 16.1.2. Conceptos fundamentales

- **headers.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **linking si aplica.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **versionado.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **licencia.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **documentación oficial.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="16-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 16.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="16-1-4-codigo-ejemplo-previsto"></a>

### 16.1.4. Código ejemplo previsto

**Ruta prevista:** `C++/16_eigen_y_consumo_de_bibliotecas_externas/01_que_aporta_una_biblioteca_externa.cpp`

El código completo deberá aislar **Qué aporta una biblioteca externa** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="16-1-5-buenas-practicas"></a>

### 16.1.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="16-1-6-errores-frecuentes"></a>

### 16.1.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="16-1-7-mini-resumen"></a>

### 16.1.7. Mini resumen

- **Qué es:** Qué aporta una biblioteca externa.
- **Idea central:** Una dependencia externa incorpora una API, requisitos de compilación, versión y licencia.
- **Recordatorio:** headers.
- **Recordatorio:** linking si aplica.
- **Recordatorio:** versionado.
- **Recordatorio:** licencia.

<a id="16-1-8-conexiones-con-otros-apartados"></a>

### 16.1.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [16.2. Eigen como biblioteca header-only](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-eigen-como-biblioteca-header-only) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="16-1-9-posibles-relaciones-con-otras-disciplinas"></a>

### 16.1.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="16-1-10-siguiente-lectura-recomendada"></a>

### 16.1.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [16.2. Eigen como biblioteca header-only](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-eigen-como-biblioteca-header-only)

---

<a id="16-2-eigen-como-biblioteca-header-only"></a>

## 16.2. Eigen como biblioteca header-only

> **Nivel orientativo:** 🟡 Intermedio

Eigen proporciona tipos de matrices y vectores principalmente mediante templates en headers. Esto hace visible por qué templates y compilación de headers importan en proyectos reales.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N16_2["16.2. Eigen como biblioteca header-only"]
    N16_2 --> N16_2_1["16.2.1. Idea intuitiva y objetivo"]
    N16_2_1 --> N16_2_2["16.2.2. Conceptos fundamentales"]
    N16_2_2 --> N16_2_3["16.2.3. Cómo interpretar este concepto en C++"]
    N16_2_3 --> N16_2_4["16.2.4. Ejemplo mínimo"]
    N16_2_4 --> N16_2_5["16.2.5. Código ejemplo previsto"]
    N16_2_5 --> N16_2_6["16.2.6. Buenas prácticas"]
    N16_2_6 --> N16_2_7["16.2.7. Errores frecuentes"]
    N16_2_7 --> N16_2_8["16.2.8. Mini resumen"]
    N16_2_8 --> N16_2_9["16.2.9. Conexiones con otros apartados"]
    N16_2_9 --> N16_2_10["16.2.10. Posibles relaciones con otras disciplinas"]
    N16_2_10 --> N16_2_11["16.2.11. Siguiente lectura recomendada"]
    click N16_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-eigen-como-biblioteca-header-only"
    click N16_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-1-idea-intuitiva-y-objetivo"
    click N16_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-2-conceptos-fundamentales"
    click N16_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-3-como-interpretar-este-concepto-en-cpp"
    click N16_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-4-ejemplo-minimo"
    click N16_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-5-codigo-ejemplo-previsto"
    click N16_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-6-buenas-practicas"
    click N16_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-7-errores-frecuentes"
    click N16_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-8-mini-resumen"
    click N16_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-9-conexiones-con-otros-apartados"
    click N16_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-10-posibles-relaciones-con-otras-disciplinas"
    click N16_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-11-siguiente-lectura-recomendada"
```

<a id="16-2-1-idea-intuitiva-y-objetivo"></a>

### 16.2.1. Idea intuitiva y objetivo

Eigen proporciona tipos de matrices y vectores principalmente mediante templates en headers. Esto hace visible por qué templates y compilación de headers importan en proyectos reales.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="16-2-2-conceptos-fundamentales"></a>

### 16.2.2. Conceptos fundamentales

- **Eigen::Matrix.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **VectorXd/MatrixXd.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **fixed-size vs dynamic.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **templates.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="16-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 16.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="16-2-4-ejemplo-minimo"></a>

### 16.2.4. Ejemplo mínimo

```cpp
#include <Eigen/Dense>

Eigen::Vector3d p{1.0, 2.0, 3.0};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="16-2-5-codigo-ejemplo-previsto"></a>

### 16.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/16_eigen_y_consumo_de_bibliotecas_externas/02_eigen_como_biblioteca_header_only.cpp`

El código completo deberá aislar **Eigen como biblioteca header-only** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="16-2-6-buenas-practicas"></a>

### 16.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="16-2-7-errores-frecuentes"></a>

### 16.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="16-2-8-mini-resumen"></a>

### 16.2.8. Mini resumen

- **Qué es:** Eigen como biblioteca header-only.
- **Idea central:** Eigen proporciona tipos de matrices y vectores principalmente mediante templates en headers.
- **Recordatorio:** Eigen::Matrix.
- **Recordatorio:** VectorXd/MatrixXd.
- **Recordatorio:** fixed-size vs dynamic.
- **Recordatorio:** templates.

<a id="16-2-9-conexiones-con-otros-apartados"></a>

### 16.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [16.1. Qué aporta una biblioteca externa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-1-que-aporta-una-biblioteca-externa) | Es el concepto anterior y aporta el contexto inmediato para **Eigen como biblioteca header-only**. |
| [16.3. Operaciones básicas con Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-operaciones-basicas-con-eigen) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="16-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 16.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="16-2-11-siguiente-lectura-recomendada"></a>

### 16.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [16.3. Operaciones básicas con Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-operaciones-basicas-con-eigen)

---

<a id="16-3-operaciones-basicas-con-eigen"></a>

## 16.3. Operaciones básicas con Eigen

> **Nivel orientativo:** 🟡 Intermedio

La wiki solo cubre uso C++: construcción, acceso, operaciones y tipos. El significado matemático profundo de rotaciones, transformaciones o álgebra lineal se delega a sus wikis.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N16_3["16.3. Operaciones básicas con Eigen"]
    N16_3 --> N16_3_1["16.3.1. Idea intuitiva y objetivo"]
    N16_3_1 --> N16_3_2["16.3.2. Conceptos fundamentales"]
    N16_3_2 --> N16_3_3["16.3.3. Cómo interpretar este concepto en C++"]
    N16_3_3 --> N16_3_4["16.3.4. Ejemplo mínimo"]
    N16_3_4 --> N16_3_5["16.3.5. Código ejemplo previsto"]
    N16_3_5 --> N16_3_6["16.3.6. Buenas prácticas"]
    N16_3_6 --> N16_3_7["16.3.7. Errores frecuentes"]
    N16_3_7 --> N16_3_8["16.3.8. Mini resumen"]
    N16_3_8 --> N16_3_9["16.3.9. Conexiones con otros apartados"]
    N16_3_9 --> N16_3_10["16.3.10. Posibles relaciones con otras disciplinas"]
    N16_3_10 --> N16_3_11["16.3.11. Siguiente lectura recomendada"]
    click N16_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-operaciones-basicas-con-eigen"
    click N16_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-1-idea-intuitiva-y-objetivo"
    click N16_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-2-conceptos-fundamentales"
    click N16_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-3-como-interpretar-este-concepto-en-cpp"
    click N16_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-4-ejemplo-minimo"
    click N16_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-5-codigo-ejemplo-previsto"
    click N16_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-6-buenas-practicas"
    click N16_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-7-errores-frecuentes"
    click N16_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-8-mini-resumen"
    click N16_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-9-conexiones-con-otros-apartados"
    click N16_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-10-posibles-relaciones-con-otras-disciplinas"
    click N16_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-11-siguiente-lectura-recomendada"
```

<a id="16-3-1-idea-intuitiva-y-objetivo"></a>

### 16.3.1. Idea intuitiva y objetivo

La wiki solo cubre uso C++: construcción, acceso, operaciones y tipos. El significado matemático profundo de rotaciones, transformaciones o álgebra lineal se delega a sus wikis.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="16-3-2-conceptos-fundamentales"></a>

### 16.3.2. Conceptos fundamentales

- **suma/producto.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **transpose.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **norm.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **bloques.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **coeficientes.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="16-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 16.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="16-3-4-ejemplo-minimo"></a>

### 16.3.4. Ejemplo mínimo

```cpp
Eigen::Matrix3d R = Eigen::Matrix3d::Identity();
Eigen::Vector3d q = R * p;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="16-3-5-codigo-ejemplo-previsto"></a>

### 16.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/16_eigen_y_consumo_de_bibliotecas_externas/03_operaciones_basicas_con_eigen.cpp`

El código completo deberá aislar **Operaciones básicas con Eigen** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="16-3-6-buenas-practicas"></a>

### 16.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="16-3-7-errores-frecuentes"></a>

### 16.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="16-3-8-mini-resumen"></a>

### 16.3.8. Mini resumen

- **Qué es:** Operaciones básicas con Eigen.
- **Idea central:** La wiki solo cubre uso C++: construcción, acceso, operaciones y tipos.
- **Recordatorio:** suma/producto.
- **Recordatorio:** transpose.
- **Recordatorio:** norm.
- **Recordatorio:** bloques.

<a id="16-3-9-conexiones-con-otros-apartados"></a>

### 16.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [16.2. Eigen como biblioteca header-only](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-eigen-como-biblioteca-header-only) | Es el concepto anterior y aporta el contexto inmediato para **Operaciones básicas con Eigen**. |
| [16.4. Alineamiento, expresiones y temporales en Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-alineamiento-expresiones-y-temporales-en-eigen) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="16-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 16.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="16-3-11-siguiente-lectura-recomendada"></a>

### 16.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [16.4. Alineamiento, expresiones y temporales en Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-alineamiento-expresiones-y-temporales-en-eigen)

---

<a id="16-4-alineamiento-expresiones-y-temporales-en-eigen"></a>

## 16.4. Alineamiento, expresiones y temporales en Eigen

> **Nivel orientativo:** 🟡 Intermedio

Bibliotecas de alto rendimiento pueden explotar alineamiento y expression templates. Eigen sirve para observar cómo conceptos avanzados de C++ tienen consecuencias prácticas.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N16_4["16.4. Alineamiento, expresiones y temporales en Eigen"]
    N16_4 --> N16_4_1["16.4.1. Idea intuitiva y objetivo"]
    N16_4_1 --> N16_4_2["16.4.2. Conceptos fundamentales"]
    N16_4_2 --> N16_4_3["16.4.3. Cómo interpretar este concepto en C++"]
    N16_4_3 --> N16_4_4["16.4.4. Código ejemplo previsto"]
    N16_4_4 --> N16_4_5["16.4.5. Buenas prácticas"]
    N16_4_5 --> N16_4_6["16.4.6. Errores frecuentes"]
    N16_4_6 --> N16_4_7["16.4.7. Mini resumen"]
    N16_4_7 --> N16_4_8["16.4.8. Conexiones con otros apartados"]
    N16_4_8 --> N16_4_9["16.4.9. Posibles relaciones con otras disciplinas"]
    N16_4_9 --> N16_4_10["16.4.10. Siguiente lectura recomendada"]
    click N16_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-alineamiento-expresiones-y-temporales-en-eigen"
    click N16_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-1-idea-intuitiva-y-objetivo"
    click N16_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-2-conceptos-fundamentales"
    click N16_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-3-como-interpretar-este-concepto-en-cpp"
    click N16_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-4-codigo-ejemplo-previsto"
    click N16_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-5-buenas-practicas"
    click N16_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-6-errores-frecuentes"
    click N16_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-7-mini-resumen"
    click N16_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-8-conexiones-con-otros-apartados"
    click N16_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-9-posibles-relaciones-con-otras-disciplinas"
    click N16_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-10-siguiente-lectura-recomendada"
```

<a id="16-4-1-idea-intuitiva-y-objetivo"></a>

### 16.4.1. Idea intuitiva y objetivo

Bibliotecas de alto rendimiento pueden explotar alineamiento y expression templates. Eigen sirve para observar cómo conceptos avanzados de C++ tienen consecuencias prácticas.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="16-4-2-conceptos-fundamentales"></a>

### 16.4.2. Conceptos fundamentales

- **expression templates.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **lazy evaluation conceptual.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **aliasing de expresiones.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **eval() cuando corresponda.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="16-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 16.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="16-4-4-codigo-ejemplo-previsto"></a>

### 16.4.4. Código ejemplo previsto

**Ruta prevista:** `C++/16_eigen_y_consumo_de_bibliotecas_externas/04_alineamiento_expresiones_y_temporales_en_eigen.cpp`

El código completo deberá aislar **Alineamiento, expresiones y temporales en Eigen** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="16-4-5-buenas-practicas"></a>

### 16.4.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="16-4-6-errores-frecuentes"></a>

### 16.4.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="16-4-7-mini-resumen"></a>

### 16.4.7. Mini resumen

- **Qué es:** Alineamiento, expresiones y temporales en Eigen.
- **Idea central:** Bibliotecas de alto rendimiento pueden explotar alineamiento y expression templates.
- **Recordatorio:** expression templates.
- **Recordatorio:** lazy evaluation conceptual.
- **Recordatorio:** aliasing de expresiones.
- **Recordatorio:** eval() cuando corresponda.

<a id="16-4-8-conexiones-con-otros-apartados"></a>

### 16.4.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [16.3. Operaciones básicas con Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-operaciones-basicas-con-eigen) | Es el concepto anterior y aporta el contexto inmediato para **Alineamiento, expresiones y temporales en Eigen**. |
| [16.5. Integración con CMake](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-integracion-con-cmake) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="16-4-9-posibles-relaciones-con-otras-disciplinas"></a>

### 16.4.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="16-4-10-siguiente-lectura-recomendada"></a>

### 16.4.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [16.5. Integración con CMake](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-integracion-con-cmake)

---

<a id="16-5-integracion-con-cmake"></a>

## 16.5. Integración con CMake

> **Nivel orientativo:** 🟡 Intermedio

La forma preferida es encontrar el paquete y enlazar su target importado, de modo que los requisitos de include se propaguen como propiedades de CMake.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N16_5["16.5. Integración con CMake"]
    N16_5 --> N16_5_1["16.5.1. Idea intuitiva y objetivo"]
    N16_5_1 --> N16_5_2["16.5.2. Conceptos fundamentales"]
    N16_5_2 --> N16_5_3["16.5.3. Cómo interpretar este concepto en C++"]
    N16_5_3 --> N16_5_4["16.5.4. Ejemplo mínimo"]
    N16_5_4 --> N16_5_5["16.5.5. Código ejemplo previsto"]
    N16_5_5 --> N16_5_6["16.5.6. Buenas prácticas"]
    N16_5_6 --> N16_5_7["16.5.7. Errores frecuentes"]
    N16_5_7 --> N16_5_8["16.5.8. Mini resumen"]
    N16_5_8 --> N16_5_9["16.5.9. Conexiones con otros apartados"]
    N16_5_9 --> N16_5_10["16.5.10. Posibles relaciones con otras disciplinas"]
    N16_5_10 --> N16_5_11["16.5.11. Siguiente lectura recomendada"]
    click N16_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-integracion-con-cmake"
    click N16_5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-1-idea-intuitiva-y-objetivo"
    click N16_5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-2-conceptos-fundamentales"
    click N16_5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-3-como-interpretar-este-concepto-en-cpp"
    click N16_5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-4-ejemplo-minimo"
    click N16_5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-5-codigo-ejemplo-previsto"
    click N16_5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-6-buenas-practicas"
    click N16_5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-7-errores-frecuentes"
    click N16_5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-8-mini-resumen"
    click N16_5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-9-conexiones-con-otros-apartados"
    click N16_5_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-10-posibles-relaciones-con-otras-disciplinas"
    click N16_5_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-11-siguiente-lectura-recomendada"
```

<a id="16-5-1-idea-intuitiva-y-objetivo"></a>

### 16.5.1. Idea intuitiva y objetivo

La forma preferida es encontrar el paquete y enlazar su target importado, de modo que los requisitos de include se propaguen como propiedades de CMake.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="16-5-2-conceptos-fundamentales"></a>

### 16.5.2. Conceptos fundamentales

- **find_package(Eigen3).** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Eigen3::Eigen.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **target_link_libraries.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="16-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 16.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="16-5-4-ejemplo-minimo"></a>

### 16.5.4. Ejemplo mínimo

```cmake
find_package(Eigen3 REQUIRED)
target_link_libraries(app PRIVATE Eigen3::Eigen)
```

<a id="16-5-5-codigo-ejemplo-previsto"></a>

### 16.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/16_eigen_y_consumo_de_bibliotecas_externas/05_integracion_con_cmake.cpp`

El código completo deberá aislar **Integración con CMake** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="16-5-6-buenas-practicas"></a>

### 16.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="16-5-7-errores-frecuentes"></a>

### 16.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="16-5-8-mini-resumen"></a>

### 16.5.8. Mini resumen

- **Qué es:** Integración con CMake.
- **Idea central:** La forma preferida es encontrar el paquete y enlazar su target importado, de modo que los requisitos de include se propaguen como propiedades de CMake.
- **Recordatorio:** find_package(Eigen3).
- **Recordatorio:** Eigen3::Eigen.
- **Recordatorio:** target_link_libraries.

<a id="16-5-9-conexiones-con-otros-apartados"></a>

### 16.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [16.4. Alineamiento, expresiones y temporales en Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-alineamiento-expresiones-y-temporales-en-eigen) | Es el concepto anterior y aporta el contexto inmediato para **Integración con CMake**. |
| [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates) | Conecta este concepto con **Templates, concepts y metaprogramación**, donde la misma base se utiliza desde otra perspectiva. |

<a id="16-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 16.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="16-5-11-siguiente-lectura-recomendada"></a>

### 16.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [17. Rendimiento, coste y diseño eficiente](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-rendimiento-coste-y-diseno-eficiente)

---

## 🧠 Qué deberías saber después del apartado 16

- [ ] Puedo explicar **16.1. Qué aporta una biblioteca externa** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **16.2. Eigen como biblioteca header-only** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **16.3. Operaciones básicas con Eigen** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **16.4. Alineamiento, expresiones y temporales en Eigen** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **16.5. Integración con CMake** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#16-eigen-y-consumo-de-bibliotecas-externas)

---

<a id="17-rendimiento-coste-y-diseno-eficiente"></a>

# 17. Rendimiento, coste y diseño eficiente

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Rendimiento, coste y diseño eficiente**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [GCC — Optimize options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html) — Documentación del compilador principal utilizado en esta wiki sobre estándares, opciones, diagnóstico y construcción.
- [C++ Core Guidelines — Performance](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-performance) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.

C++ permite controlar costes, pero optimizar sin medir suele empeorar el diseño. Este apartado enseña a razonar sobre asignaciones, copias, localidad y opciones del compilador sin convertir la wiki en un curso de microarquitectura.

Este bloque agrupa los conceptos **17.1–17.8**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["17. Rendimiento, coste y diseño eficiente"]
    MAIN --> T1["17.1. Medir antes de optimizar"]
    MAIN --> T2["17.2. Copias, movimientos y asignaciones"]
    MAIN --> T3["17.3. Capacidad y reservas"]
    MAIN --> T4["17.4. Localidad de memoria"]
    MAIN --> T5["17.5. Optimización del compilador"]
    MAIN --> T6["17.6. Assembly como herramienta puntual"]
    MAIN --> T7["17.7. Zero-cost abstractions como objetivo de diseño"]
    MAIN --> T8["17.8. Rendimiento frente a seguridad y mantenibilidad"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-rendimiento-coste-y-diseno-eficiente" "Ir al apartado 17"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar" "Ir a 17.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-2-copias-movimientos-y-asignaciones" "Ir a 17.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-3-capacidad-y-reservas" "Ir a 17.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-localidad-de-memoria" "Ir a 17.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-5-optimizacion-del-compilador" "Ir a 17.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-assembly-como-herramienta-puntual" "Ir a 17.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-7-zero-cost-abstractions-como-objetivo-de-diseno" "Ir a 17.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-rendimiento-frente-a-seguridad-y-mantenibilidad" "Ir a 17.8"
```

<a id="17-1-medir-antes-de-optimizar"></a>

## 17.1. Medir antes de optimizar

> **Nivel orientativo:** 🔴 Avanzado

Primero se define un objetivo, después se mide una carga representativa y solo entonces se modifica el cuello de botella. Una intuición no medida puede optimizar la parte equivocada.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N17_1["17.1. Medir antes de optimizar"]
    N17_1 --> N17_1_1["17.1.1. Idea intuitiva y objetivo"]
    N17_1_1 --> N17_1_2["17.1.2. Conceptos fundamentales"]
    N17_1_2 --> N17_1_3["17.1.3. Cómo interpretar este concepto en C++"]
    N17_1_3 --> N17_1_4["17.1.4. Código ejemplo previsto"]
    N17_1_4 --> N17_1_5["17.1.5. Imágenes y resultado visual previstos"]
    N17_1_5 --> N17_1_6["17.1.6. Buenas prácticas"]
    N17_1_6 --> N17_1_7["17.1.7. Errores frecuentes"]
    N17_1_7 --> N17_1_8["17.1.8. Mini resumen"]
    N17_1_8 --> N17_1_9["17.1.9. Conexiones con otros apartados"]
    N17_1_9 --> N17_1_10["17.1.10. Posibles relaciones con otras disciplinas"]
    N17_1_10 --> N17_1_11["17.1.11. Siguiente lectura recomendada"]
    click N17_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar"
    click N17_1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-1-idea-intuitiva-y-objetivo"
    click N17_1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-2-conceptos-fundamentales"
    click N17_1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-3-como-interpretar-este-concepto-en-cpp"
    click N17_1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-4-codigo-ejemplo-previsto"
    click N17_1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-5-imagenes-y-resultado-visual-previstos"
    click N17_1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-6-buenas-practicas"
    click N17_1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-7-errores-frecuentes"
    click N17_1_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-8-mini-resumen"
    click N17_1_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-9-conexiones-con-otros-apartados"
    click N17_1_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-10-posibles-relaciones-con-otras-disciplinas"
    click N17_1_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-11-siguiente-lectura-recomendada"
```

<a id="17-1-1-idea-intuitiva-y-objetivo"></a>

### 17.1.1. Idea intuitiva y objetivo

Primero se define un objetivo, después se mide una carga representativa y solo entonces se modifica el cuello de botella. Una intuición no medida puede optimizar la parte equivocada.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="17-1-2-conceptos-fundamentales"></a>

### 17.1.2. Conceptos fundamentales

- **benchmark.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **profiling.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **baseline.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **regresión de rendimiento.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="17-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 17.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="17-1-4-codigo-ejemplo-previsto"></a>

### 17.1.4. Código ejemplo previsto

**Ruta prevista:** `C++/17_rendimiento_coste_y_diseno_eficiente/01_medir_antes_de_optimizar.cpp`

El código completo deberá aislar **Medir antes de optimizar** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="17-1-5-imagenes-y-resultado-visual-previstos"></a>

### 17.1.5. Imágenes y resultado visual previstos

Ciclo correcto → medir → localizar → cambiar → volver a medir.

**Ruta prevista:** `C++/assets/17_rendimiento_coste_y_diseno_eficiente/01_medir_antes_de_optimizar.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="17-1-6-buenas-practicas"></a>

### 17.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="17-1-7-errores-frecuentes"></a>

### 17.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="17-1-8-mini-resumen"></a>

### 17.1.8. Mini resumen

- **Qué es:** Medir antes de optimizar.
- **Idea central:** Primero se define un objetivo, después se mide una carga representativa y solo entonces se modifica el cuello de botella.
- **Recordatorio:** benchmark.
- **Recordatorio:** profiling.
- **Recordatorio:** baseline.
- **Recordatorio:** regresión de rendimiento.

<a id="17-1-9-conexiones-con-otros-apartados"></a>

### 17.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [17.2. Copias, movimientos y asignaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-2-copias-movimientos-y-asignaciones) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="17-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 17.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="17-1-11-siguiente-lectura-recomendada"></a>

### 17.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [17.2. Copias, movimientos y asignaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-2-copias-movimientos-y-asignaciones)

---

<a id="17-2-copias-movimientos-y-asignaciones"></a>

## 17.2. Copias, movimientos y asignaciones

> **Nivel orientativo:** 🔴 Avanzado

Copiar datos grandes puede ser costoso, pero eliminar copias indiscriminadamente también puede complicar APIs. Return by value, move y copy elision permiten mantener semántica de valor eficiente.

<a id="17-2-1-idea-intuitiva-y-objetivo"></a>

### 17.2.1. Idea intuitiva y objetivo

Copiar datos grandes puede ser costoso, pero eliminar copias indiscriminadamente también puede complicar APIs. Return by value, move y copy elision permiten mantener semántica de valor eficiente.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="17-2-2-conceptos-fundamentales"></a>

### 17.2.2. Conceptos fundamentales

- **copy elision.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **move.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **pass by value/const ref según contrato.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **small types.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="17-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 17.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="17-2-4-codigo-ejemplo-previsto"></a>

### 17.2.4. Código ejemplo previsto

**Ruta prevista:** `C++/17_rendimiento_coste_y_diseno_eficiente/02_copias_movimientos_y_asignaciones.cpp`

El código completo deberá aislar **Copias, movimientos y asignaciones** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="17-2-5-buenas-practicas"></a>

### 17.2.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="17-2-6-errores-frecuentes"></a>

### 17.2.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="17-2-7-mini-resumen"></a>

### 17.2.7. Mini resumen

- **Qué es:** Copias, movimientos y asignaciones.
- **Idea central:** Copiar datos grandes puede ser costoso, pero eliminar copias indiscriminadamente también puede complicar APIs.
- **Recordatorio:** copy elision.
- **Recordatorio:** move.
- **Recordatorio:** pass by value/const ref según contrato.
- **Recordatorio:** small types.

<a id="17-2-8-conexiones-con-otros-apartados"></a>

### 17.2.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar) | Es el concepto anterior y aporta el contexto inmediato para **Copias, movimientos y asignaciones**. |
| [17.3. Capacidad y reservas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-3-capacidad-y-reservas) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="17-2-9-posibles-relaciones-con-otras-disciplinas"></a>

### 17.2.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="17-2-10-siguiente-lectura-recomendada"></a>

### 17.2.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [17.3. Capacidad y reservas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-3-capacidad-y-reservas)

---

<a id="17-3-capacidad-y-reservas"></a>

## 17.3. Capacidad y reservas

> **Nivel orientativo:** 🔴 Avanzado

Contenedores dinámicos pueden realocar al crecer. reserve permite anticipar capacidad cuando existe una estimación razonable, evitando realocaciones repetidas.

<a id="17-3-1-idea-intuitiva-y-objetivo"></a>

### 17.3.1. Idea intuitiva y objetivo

Contenedores dinámicos pueden realocar al crecer. reserve permite anticipar capacidad cuando existe una estimación razonable, evitando realocaciones repetidas.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="17-3-2-conceptos-fundamentales"></a>

### 17.3.2. Conceptos fundamentales

- **vector::reserve.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **capacity.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **reallocation.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **iterator invalidation.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="17-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 17.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="17-3-4-ejemplo-minimo"></a>

### 17.3.4. Ejemplo mínimo

```cpp
std::vector<Pose> trayectoria;
trayectoria.reserve(10'000);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="17-3-5-codigo-ejemplo-previsto"></a>

### 17.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/17_rendimiento_coste_y_diseno_eficiente/03_capacidad_y_reservas.cpp`

El código completo deberá aislar **Capacidad y reservas** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="17-3-6-buenas-practicas"></a>

### 17.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="17-3-7-errores-frecuentes"></a>

### 17.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="17-3-8-mini-resumen"></a>

### 17.3.8. Mini resumen

- **Qué es:** Capacidad y reservas.
- **Idea central:** Contenedores dinámicos pueden realocar al crecer.
- **Recordatorio:** vector::reserve.
- **Recordatorio:** capacity.
- **Recordatorio:** reallocation.
- **Recordatorio:** iterator invalidation.

<a id="17-3-9-conexiones-con-otros-apartados"></a>

### 17.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [17.2. Copias, movimientos y asignaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-2-copias-movimientos-y-asignaciones) | Es el concepto anterior y aporta el contexto inmediato para **Capacidad y reservas**. |
| [17.4. Localidad de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-localidad-de-memoria) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="17-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 17.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="17-3-11-siguiente-lectura-recomendada"></a>

### 17.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [17.4. Localidad de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-localidad-de-memoria)

---

<a id="17-4-localidad-de-memoria"></a>

## 17.4. Localidad de memoria

> **Nivel orientativo:** 🔴 Avanzado

El coste real no depende solo del número de operaciones. Datos contiguos suelen aprovechar mejor cachés que estructuras dispersas, motivo por el que vector es un excelente punto de partida.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N17_4["17.4. Localidad de memoria"]
    N17_4 --> N17_4_1["17.4.1. Idea intuitiva y objetivo"]
    N17_4_1 --> N17_4_2["17.4.2. Conceptos fundamentales"]
    N17_4_2 --> N17_4_3["17.4.3. Cómo interpretar este concepto en C++"]
    N17_4_3 --> N17_4_4["17.4.4. Código ejemplo previsto"]
    N17_4_4 --> N17_4_5["17.4.5. Buenas prácticas"]
    N17_4_5 --> N17_4_6["17.4.6. Errores frecuentes"]
    N17_4_6 --> N17_4_7["17.4.7. Mini resumen"]
    N17_4_7 --> N17_4_8["17.4.8. Conexiones con otros apartados"]
    N17_4_8 --> N17_4_9["17.4.9. Posibles relaciones con otras disciplinas"]
    N17_4_9 --> N17_4_10["17.4.10. Siguiente lectura recomendada"]
    click N17_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-localidad-de-memoria"
    click N17_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-1-idea-intuitiva-y-objetivo"
    click N17_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-2-conceptos-fundamentales"
    click N17_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-3-como-interpretar-este-concepto-en-cpp"
    click N17_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-4-codigo-ejemplo-previsto"
    click N17_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-5-buenas-practicas"
    click N17_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-6-errores-frecuentes"
    click N17_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-7-mini-resumen"
    click N17_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-8-conexiones-con-otros-apartados"
    click N17_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-9-posibles-relaciones-con-otras-disciplinas"
    click N17_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-10-siguiente-lectura-recomendada"
```

<a id="17-4-1-idea-intuitiva-y-objetivo"></a>

### 17.4.1. Idea intuitiva y objetivo

El coste real no depende solo del número de operaciones. Datos contiguos suelen aprovechar mejor cachés que estructuras dispersas, motivo por el que vector es un excelente punto de partida.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="17-4-2-conceptos-fundamentales"></a>

### 17.4.2. Conceptos fundamentales

- **contiguous storage.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **cache locality.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **indirection.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **layout.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="17-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 17.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="17-4-4-codigo-ejemplo-previsto"></a>

### 17.4.4. Código ejemplo previsto

**Ruta prevista:** `C++/17_rendimiento_coste_y_diseno_eficiente/04_localidad_de_memoria.cpp`

El código completo deberá aislar **Localidad de memoria** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="17-4-5-buenas-practicas"></a>

### 17.4.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="17-4-6-errores-frecuentes"></a>

### 17.4.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="17-4-7-mini-resumen"></a>

### 17.4.7. Mini resumen

- **Qué es:** Localidad de memoria.
- **Idea central:** El coste real no depende solo del número de operaciones.
- **Recordatorio:** contiguous storage.
- **Recordatorio:** cache locality.
- **Recordatorio:** indirection.
- **Recordatorio:** layout.

<a id="17-4-8-conexiones-con-otros-apartados"></a>

### 17.4.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [17.3. Capacidad y reservas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-3-capacidad-y-reservas) | Es el concepto anterior y aporta el contexto inmediato para **Localidad de memoria**. |
| [17.5. Optimización del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-5-optimizacion-del-compilador) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="17-4-9-posibles-relaciones-con-otras-disciplinas"></a>

### 17.4.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="17-4-10-siguiente-lectura-recomendada"></a>

### 17.4.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [17.5. Optimización del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-5-optimizacion-del-compilador)

---

<a id="17-5-optimizacion-del-compilador"></a>

## 17.5. Optimización del compilador

> **Nivel orientativo:** 🔴 Avanzado

-O0 favorece debugging y -O2 suele ser un punto razonable para builds optimizados; flags concretos deben evaluarse con el toolchain. El lenguaje aplica la as-if rule: el compilador puede transformar mientras preserve comportamiento observable.

<a id="17-5-1-idea-intuitiva-y-objetivo"></a>

### 17.5.1. Idea intuitiva y objetivo

-O0 favorece debugging y -O2 suele ser un punto razonable para builds optimizados; flags concretos deben evaluarse con el toolchain. El lenguaje aplica la as-if rule: el compilador puede transformar mientras preserve comportamiento observable.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="17-5-2-conceptos-fundamentales"></a>

### 17.5.2. Conceptos fundamentales

- **-O0/-O2/-O3 como opciones del compilador.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **as-if rule.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **inlining como decisión del compilador.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="17-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 17.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="17-5-4-ejemplo-minimo"></a>

### 17.5.4. Ejemplo mínimo

```bash
g++ -std=c++20 -O2 app.cpp -o app
```

<a id="17-5-5-codigo-ejemplo-previsto"></a>

### 17.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/17_rendimiento_coste_y_diseno_eficiente/05_optimizacion_del_compilador.cpp`

El código completo deberá aislar **Optimización del compilador** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="17-5-6-buenas-practicas"></a>

### 17.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="17-5-7-errores-frecuentes"></a>

### 17.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="17-5-8-mini-resumen"></a>

### 17.5.8. Mini resumen

- **Qué es:** Optimización del compilador.
- **Idea central:** -O0 favorece debugging y -O2 suele ser un punto razonable para builds optimizados; flags concretos deben evaluarse con el toolchain.
- **Recordatorio:** -O0/-O2/-O3 como opciones del compilador.
- **Recordatorio:** as-if rule.
- **Recordatorio:** inlining como decisión del compilador.

<a id="17-5-9-conexiones-con-otros-apartados"></a>

### 17.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [17.4. Localidad de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-localidad-de-memoria) | Es el concepto anterior y aporta el contexto inmediato para **Optimización del compilador**. |
| [17.6. Assembly como herramienta puntual](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-assembly-como-herramienta-puntual) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="17-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 17.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="17-5-11-siguiente-lectura-recomendada"></a>

### 17.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [17.6. Assembly como herramienta puntual](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-assembly-como-herramienta-puntual)

---

<a id="17-6-assembly-como-herramienta-puntual"></a>

## 17.6. Assembly como herramienta puntual

> **Nivel orientativo:** 🔴 Avanzado

No se enseña ensamblador como lenguaje. Se puede observar salida generada cuando ayude a comprobar una hipótesis sobre inlining, constantes o virtual dispatch, siempre recordando que cambia con compilador, versión, arquitectura y flags.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N17_6["17.6. Assembly como herramienta puntual"]
    N17_6 --> N17_6_1["17.6.1. Idea intuitiva y objetivo"]
    N17_6_1 --> N17_6_2["17.6.2. Conceptos fundamentales"]
    N17_6_2 --> N17_6_3["17.6.3. Cómo interpretar este concepto en C++"]
    N17_6_3 --> N17_6_4["17.6.4. Código ejemplo previsto"]
    N17_6_4 --> N17_6_5["17.6.5. Imágenes y resultado visual previstos"]
    N17_6_5 --> N17_6_6["17.6.6. Buenas prácticas"]
    N17_6_6 --> N17_6_7["17.6.7. Errores frecuentes"]
    N17_6_7 --> N17_6_8["17.6.8. Mini resumen"]
    N17_6_8 --> N17_6_9["17.6.9. Conexiones con otros apartados"]
    N17_6_9 --> N17_6_10["17.6.10. Posibles relaciones con otras disciplinas"]
    N17_6_10 --> N17_6_11["17.6.11. Siguiente lectura recomendada"]
    click N17_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-assembly-como-herramienta-puntual"
    click N17_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-1-idea-intuitiva-y-objetivo"
    click N17_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-2-conceptos-fundamentales"
    click N17_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-3-como-interpretar-este-concepto-en-cpp"
    click N17_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-4-codigo-ejemplo-previsto"
    click N17_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-5-imagenes-y-resultado-visual-previstos"
    click N17_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-6-buenas-practicas"
    click N17_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-7-errores-frecuentes"
    click N17_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-8-mini-resumen"
    click N17_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-9-conexiones-con-otros-apartados"
    click N17_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-10-posibles-relaciones-con-otras-disciplinas"
    click N17_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-11-siguiente-lectura-recomendada"
```

<a id="17-6-1-idea-intuitiva-y-objetivo"></a>

### 17.6.1. Idea intuitiva y objetivo

No se enseña ensamblador como lenguaje. Se puede observar salida generada cuando ayude a comprobar una hipótesis sobre inlining, constantes o virtual dispatch, siempre recordando que cambia con compilador, versión, arquitectura y flags.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="17-6-2-conceptos-fundamentales"></a>

### 17.6.2. Conceptos fundamentales

- **objdump/compilador como inspección.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **no inferir reglas del estándar desde una única salida.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="17-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 17.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="17-6-4-codigo-ejemplo-previsto"></a>

### 17.6.4. Código ejemplo previsto

**Ruta prevista:** `C++/17_rendimiento_coste_y_diseno_eficiente/06_assembly_como_herramienta_puntual.cpp`

El código completo deberá aislar **Assembly como herramienta puntual** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="17-6-5-imagenes-y-resultado-visual-previstos"></a>

### 17.6.5. Imágenes y resultado visual previstos

Captura puntual C++ → fragmento de assembly anotado, solo en demos avanzadas.

**Ruta prevista:** `C++/assets/17_rendimiento_coste_y_diseno_eficiente/06_assembly_como_herramienta_puntual.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="17-6-6-buenas-practicas"></a>

### 17.6.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="17-6-7-errores-frecuentes"></a>

### 17.6.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="17-6-8-mini-resumen"></a>

### 17.6.8. Mini resumen

- **Qué es:** Assembly como herramienta puntual.
- **Idea central:** No se enseña ensamblador como lenguaje.
- **Recordatorio:** objdump/compilador como inspección.
- **Recordatorio:** no inferir reglas del estándar desde una única salida.

<a id="17-6-9-conexiones-con-otros-apartados"></a>

### 17.6.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [17.5. Optimización del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-5-optimizacion-del-compilador) | Es el concepto anterior y aporta el contexto inmediato para **Assembly como herramienta puntual**. |
| [17.7. Zero-cost abstractions como objetivo de diseño](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-7-zero-cost-abstractions-como-objetivo-de-diseno) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="17-6-10-posibles-relaciones-con-otras-disciplinas"></a>

### 17.6.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="17-6-11-siguiente-lectura-recomendada"></a>

### 17.6.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [17.7. Zero-cost abstractions como objetivo de diseño](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-7-zero-cost-abstractions-como-objetivo-de-diseno)

---

<a id="17-7-zero-cost-abstractions-como-objetivo-de-diseno"></a>

## 17.7. Zero-cost abstractions como objetivo de diseño

> **Nivel orientativo:** 🔴 Avanzado

Muchas abstracciones de C++ buscan no pagar por funcionalidades que no se usan y permitir optimización equivalente a una implementación manual razonable. No significa que toda abstracción sea gratis.

<a id="17-7-1-idea-intuitiva-y-objetivo"></a>

### 17.7.1. Idea intuitiva y objetivo

Muchas abstracciones de C++ buscan no pagar por funcionalidades que no se usan y permitir optimización equivalente a una implementación manual razonable. No significa que toda abstracción sea gratis.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="17-7-2-conceptos-fundamentales"></a>

### 17.7.2. Conceptos fundamentales

- **templates.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **RAII.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **iteradores/ranges.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **virtual dispatch tiene un modelo de coste distinto.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="17-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 17.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="17-7-4-codigo-ejemplo-previsto"></a>

### 17.7.4. Código ejemplo previsto

**Ruta prevista:** `C++/17_rendimiento_coste_y_diseno_eficiente/07_zero_cost_abstractions_como_objetivo_de_diseno.cpp`

El código completo deberá aislar **Zero-cost abstractions como objetivo de diseño** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="17-7-5-buenas-practicas"></a>

### 17.7.5. Buenas prácticas

Elegir primero la abstracción que exprese el problema y medir si el coste resulta relevante.

<a id="17-7-6-errores-frecuentes"></a>

### 17.7.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="17-7-7-mini-resumen"></a>

### 17.7.7. Mini resumen

- **Qué es:** Zero-cost abstractions como objetivo de diseño.
- **Idea central:** Muchas abstracciones de C++ buscan no pagar por funcionalidades que no se usan y permitir optimización equivalente a una implementación manual razonable.
- **Recordatorio:** templates.
- **Recordatorio:** RAII.
- **Recordatorio:** iteradores/ranges.
- **Recordatorio:** virtual dispatch tiene un modelo de coste distinto.

<a id="17-7-8-conexiones-con-otros-apartados"></a>

### 17.7.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [17.6. Assembly como herramienta puntual](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-assembly-como-herramienta-puntual) | Es el concepto anterior y aporta el contexto inmediato para **Zero-cost abstractions como objetivo de diseño**. |
| [17.8. Rendimiento frente a seguridad y mantenibilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-rendimiento-frente-a-seguridad-y-mantenibilidad) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="17-7-9-posibles-relaciones-con-otras-disciplinas"></a>

### 17.7.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="17-7-10-siguiente-lectura-recomendada"></a>

### 17.7.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [17.8. Rendimiento frente a seguridad y mantenibilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-rendimiento-frente-a-seguridad-y-mantenibilidad)

---

<a id="17-8-rendimiento-frente-a-seguridad-y-mantenibilidad"></a>

## 17.8. Rendimiento frente a seguridad y mantenibilidad

> **Nivel orientativo:** 🔴 Avanzado

Un cambio de rendimiento debe preservar invariantes, claridad y pruebas. Los sanitizers y tests deben seguir formando parte del proceso incluso cuando el código se optimiza.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N17_8["17.8. Rendimiento frente a seguridad y mantenibilidad"]
    N17_8 --> N17_8_1["17.8.1. Idea intuitiva y objetivo"]
    N17_8_1 --> N17_8_2["17.8.2. Conceptos fundamentales"]
    N17_8_2 --> N17_8_3["17.8.3. Cómo interpretar este concepto en C++"]
    N17_8_3 --> N17_8_4["17.8.4. Código ejemplo previsto"]
    N17_8_4 --> N17_8_5["17.8.5. Buenas prácticas"]
    N17_8_5 --> N17_8_6["17.8.6. Errores frecuentes"]
    N17_8_6 --> N17_8_7["17.8.7. Mini resumen"]
    N17_8_7 --> N17_8_8["17.8.8. Conexiones con otros apartados"]
    N17_8_8 --> N17_8_9["17.8.9. Posibles relaciones con otras disciplinas"]
    N17_8_9 --> N17_8_10["17.8.10. Siguiente lectura recomendada"]
    click N17_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-rendimiento-frente-a-seguridad-y-mantenibilidad"
    click N17_8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-1-idea-intuitiva-y-objetivo"
    click N17_8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-2-conceptos-fundamentales"
    click N17_8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-3-como-interpretar-este-concepto-en-cpp"
    click N17_8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-4-codigo-ejemplo-previsto"
    click N17_8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-5-buenas-practicas"
    click N17_8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-6-errores-frecuentes"
    click N17_8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-7-mini-resumen"
    click N17_8_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-8-conexiones-con-otros-apartados"
    click N17_8_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-9-posibles-relaciones-con-otras-disciplinas"
    click N17_8_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-10-siguiente-lectura-recomendada"
```

<a id="17-8-1-idea-intuitiva-y-objetivo"></a>

### 17.8.1. Idea intuitiva y objetivo

Un cambio de rendimiento debe preservar invariantes, claridad y pruebas. Los sanitizers y tests deben seguir formando parte del proceso incluso cuando el código se optimiza.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="17-8-2-conceptos-fundamentales"></a>

### 17.8.2. Conceptos fundamentales

- **trade-offs explícitos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **documentar precondiciones.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tests de regresión.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="17-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 17.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="17-8-4-codigo-ejemplo-previsto"></a>

### 17.8.4. Código ejemplo previsto

**Ruta prevista:** `C++/17_rendimiento_coste_y_diseno_eficiente/08_rendimiento_frente_a_seguridad_y_mantenibilidad.cpp`

El código completo deberá aislar **Rendimiento frente a seguridad y mantenibilidad** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="17-8-5-buenas-practicas"></a>

### 17.8.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="17-8-6-errores-frecuentes"></a>

### 17.8.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="17-8-7-mini-resumen"></a>

### 17.8.7. Mini resumen

- **Qué es:** Rendimiento frente a seguridad y mantenibilidad.
- **Idea central:** Un cambio de rendimiento debe preservar invariantes, claridad y pruebas.
- **Recordatorio:** trade-offs explícitos.
- **Recordatorio:** documentar precondiciones.
- **Recordatorio:** tests de regresión.

<a id="17-8-8-conexiones-con-otros-apartados"></a>

### 17.8.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [17.7. Zero-cost abstractions como objetivo de diseño](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-7-zero-cost-abstractions-como-objetivo-de-diseno) | Es el concepto anterior y aporta el contexto inmediato para **Rendimiento frente a seguridad y mantenibilidad**. |
| [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue) | Conecta este concepto con **Modelo avanzado del lenguaje y C++20**, donde la misma base se utiliza desde otra perspectiva. |

<a id="17-8-9-posibles-relaciones-con-otras-disciplinas"></a>

### 17.8.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="17-8-10-siguiente-lectura-recomendada"></a>

### 17.8.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [18. Proyecto integrador, mapa de códigos y conexiones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-proyecto-integrador-mapa-de-codigos-y-conexiones)

---

## 🧠 Qué deberías saber después del apartado 17

- [ ] Puedo explicar **17.1. Medir antes de optimizar** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **17.2. Copias, movimientos y asignaciones** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **17.3. Capacidad y reservas** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **17.4. Localidad de memoria** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **17.5. Optimización del compilador** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **17.6. Assembly como herramienta puntual** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **17.7. Zero-cost abstractions como objetivo de diseño** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **17.8. Rendimiento frente a seguridad y mantenibilidad** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#17-rendimiento-coste-y-diseno-eficiente)
---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [C++ (10) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10))

La siguiente página continúa con:

- **18. Proyecto integrador, mapa de códigos y conexiones**
- **18.1. Proyecto final: simulador de robot 2D en C++ puro**

> **Siguiente lectura recomendada:**  
> [18.1. Proyecto final: simulador de robot 2D en C++ puro](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-proyecto-final-simulador-de-robot-2d-en-cpp-puro)

---

[⬆️ Volver al índice de esta página](#indice-pagina-9)  
[⬅️ Volver a la página anterior](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8))  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
