<a id="inicio-pagina-3"></a>

# C++ (3)

> Continuación de la hoja **C++**. Esta página contiene los apartados **6 a 7**.

## ⬅️ Páginas anteriores

- [Volver a la página 1 de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Volver a C++ (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2))

## ➡️ Página siguiente

- [Ir a C++ (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4))

---

<a id="indice-pagina-3"></a>

## 📑 Índice de esta página

6. **[Clases, objetos y diseño orientado a objetos](#6-clases-objetos-y-diseno-orientado-a-objetos)**
   - [6.1. class, struct, miembros y encapsulación](#6-1-class-struct-miembros-y-encapsulacion)
   - [6.2. Constructores y listas de inicialización](#6-2-constructores-y-listas-de-inicializacion)
   - [6.3. Destructores y RAII dentro de una clase](#6-3-destructores-y-raii-dentro-de-una-clase)
   - [6.4. this, métodos const, static y friend](#6-4-this-metodos-const-static-y-friend)
   - [6.5. Sobrecarga de operadores](#6-5-sobrecarga-de-operadores)
   - [6.6. Herencia y relación is-a](#6-6-herencia-y-relacion-is-a)
   - [6.7. Polimorfismo dinámico y funciones virtuales](#6-7-polimorfismo-dinamico-y-funciones-virtuales)
   - [6.8. Object slicing y copias a través de la base](#6-8-object-slicing-y-copias-a-traves-de-la-base)
   - [6.9. Herencia múltiple, interfaces y virtual inheritance](#6-9-herencia-multiple-interfaces-y-virtual-inheritance)
   - [6.10. Composición, dependencia y diseño de tipos](#6-10-composicion-dependencia-y-diseno-de-tipos)
   - [6.11. PImpl, ocultación de implementación y estabilidad de interfaces](#6-11-pimpl-ocultacion-de-implementacion-y-estabilidad-de-interfaces)
7. **[Copy/move, RAII y gestión moderna de recursos](#7-copy-move-raii-y-gestion-moderna-de-recursos)**
   - [7.1. Special member functions y Rule of Zero/Three/Five](#7-1-special-member-functions-y-rule-of-zero-three-five)
   - [7.2. Semántica de copia](#7-2-semantica-de-copia)
   - [7.3. Semántica de movimiento](#7-3-semantica-de-movimiento)
   - [7.4. RAII más allá de memoria](#7-4-raii-mas-alla-de-memoria)
   - [7.5. std::unique_ptr](#7-5-std-unique-ptr)
   - [7.6. std::shared_ptr y std::weak_ptr](#7-6-std-shared-ptr-y-std-weak-ptr)
   - [7.7. Exception safety y recursos](#7-7-exception-safety-y-recursos)

---

<a id="6-clases-objetos-y-diseno-orientado-a-objetos"></a>

# 6. Clases, objetos y diseño orientado a objetos

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Clases, objetos y diseño orientado a objetos**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Classes](https://en.cppreference.com/w/cpp/language/classes) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Clases, objetos y diseño orientado a objetos**.
- [C++ Core Guidelines — Classes and class hierarchies](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-class) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.

La orientación a objetos en C++ no se reduce a herencia. El núcleo es diseñar tipos que mantengan invariantes, controlen recursos y expongan interfaces pequeñas y claras.

Este bloque agrupa los conceptos **6.1–6.11**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["6. Clases, objetos y diseño orientado a objetos"]
    MAIN --> T1["6.1. class, struct, miembros y encapsulación"]
    MAIN --> T2["6.2. Constructores y listas de inicialización"]
    MAIN --> T3["6.3. Destructores y RAII dentro de una clase"]
    MAIN --> T4["6.4. this, métodos const, static y friend"]
    MAIN --> T5["6.5. Sobrecarga de operadores"]
    MAIN --> T6["6.6. Herencia y relación is-a"]
    MAIN --> T7["6.7. Polimorfismo dinámico y funciones virtuales"]
    MAIN --> T8["6.8. Object slicing y copias a través de la base"]
    MAIN --> T9["6.9. Herencia múltiple, interfaces y virtual inheritance"]
    MAIN --> T10["6.10. Composición, dependencia y diseño de tipos"]
    MAIN --> T11["6.11. PImpl, ocultación de implementación y estabilidad de interfaces"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-clases-objetos-y-diseno-orientado-a-objetos" "Ir al apartado 6"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-class-struct-miembros-y-encapsulacion" "Ir a 6.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-constructores-y-listas-de-inicializacion" "Ir a 6.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-destructores-y-raii-dentro-de-una-clase" "Ir a 6.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-4-this-metodos-const-static-y-friend" "Ir a 6.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-5-sobrecarga-de-operadores" "Ir a 6.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-herencia-y-relacion-is-a" "Ir a 6.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-polimorfismo-dinamico-y-funciones-virtuales" "Ir a 6.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-8-object-slicing-y-copias-a-traves-de-la-base" "Ir a 6.8"
    click T9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-herencia-multiple-interfaces-y-virtual-inheritance" "Ir a 6.9"
    click T10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-10-composicion-dependencia-y-diseno-de-tipos" "Ir a 6.10"
    click T11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-11-pimpl-ocultacion-de-implementacion-y-estabilidad-de-interfaces" "Ir a 6.11"
```

<a id="6-1-class-struct-miembros-y-encapsulacion"></a>

## 6.1. class, struct, miembros y encapsulación

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

class y struct comparten casi toda la mecánica; difieren en accesos por defecto. Un tipo bien diseñado agrupa estado y operaciones que preservan sus invariantes.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N6_1["6.1. class, struct, miembros y encapsulación"]
    N6_1 --> N6_1_1["6.1.1. Idea intuitiva y objetivo"]
    N6_1_1 --> N6_1_2["6.1.2. Conceptos fundamentales"]
    N6_1_2 --> N6_1_3["6.1.3. Cómo interpretar este concepto en C++"]
    N6_1_3 --> N6_1_4["6.1.4. Ejemplo mínimo"]
    N6_1_4 --> N6_1_5["6.1.5. Código ejemplo previsto"]
    N6_1_5 --> N6_1_6["6.1.6. Buenas prácticas"]
    N6_1_6 --> N6_1_7["6.1.7. Errores frecuentes"]
    N6_1_7 --> N6_1_8["6.1.8. Mini resumen"]
    N6_1_8 --> N6_1_9["6.1.9. Conexiones con otros apartados"]
    N6_1_9 --> N6_1_10["6.1.10. Posibles relaciones con otras disciplinas"]
    N6_1_10 --> N6_1_11["6.1.11. Siguiente lectura recomendada"]
    click N6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-class-struct-miembros-y-encapsulacion"
    click N6_1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-1-idea-intuitiva-y-objetivo"
    click N6_1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-2-conceptos-fundamentales"
    click N6_1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-3-como-interpretar-este-concepto-en-cpp"
    click N6_1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-4-ejemplo-minimo"
    click N6_1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-5-codigo-ejemplo-previsto"
    click N6_1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-6-buenas-practicas"
    click N6_1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-7-errores-frecuentes"
    click N6_1_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-8-mini-resumen"
    click N6_1_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-9-conexiones-con-otros-apartados"
    click N6_1_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-10-posibles-relaciones-con-otras-disciplinas"
    click N6_1_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-11-siguiente-lectura-recomendada"
```

<a id="6-1-1-idea-intuitiva-y-objetivo"></a>

### 6.1.1. Idea intuitiva y objetivo

class y struct comparten casi toda la mecánica; difieren en accesos por defecto. Un tipo bien diseñado agrupa estado y operaciones que preservan sus invariantes.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-1-2-conceptos-fundamentales"></a>

### 6.1.2. Conceptos fundamentales

- **public/private/protected.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **miembros de datos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **métodos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **invariante.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-1-4-ejemplo-minimo"></a>

### 6.1.4. Ejemplo mínimo

```cpp
class Motor {
public:
    void fijar_velocidad(double v);
    double velocidad() const;
private:
    double velocidad_{0.0};
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="6-1-5-codigo-ejemplo-previsto"></a>

### 6.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/01_class_struct_miembros_y_encapsulacion.cpp`

El código completo deberá aislar **class, struct, miembros y encapsulación** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-1-6-buenas-practicas"></a>

### 6.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="6-1-7-errores-frecuentes"></a>

### 6.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="6-1-8-mini-resumen"></a>

### 6.1.8. Mini resumen

- **Qué es:** class, struct, miembros y encapsulación.
- **Idea central:** class y struct comparten casi toda la mecánica; difieren en accesos por defecto.
- **Recordatorio:** public/private/protected.
- **Recordatorio:** miembros de datos.
- **Recordatorio:** métodos.
- **Recordatorio:** invariante.

<a id="6-1-9-conexiones-con-otros-apartados"></a>

### 6.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.2. Constructores y listas de inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-constructores-y-listas-de-inicializacion) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 6.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-1-11-siguiente-lectura-recomendada"></a>

### 6.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.2. Constructores y listas de inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-constructores-y-listas-de-inicializacion)

---

<a id="6-2-constructores-y-listas-de-inicializacion"></a>

## 6.2. Constructores y listas de inicialización

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Los miembros se construyen antes de entrar en el cuerpo del constructor. La lista de inicialización expresa directamente cómo nace cada subobjeto y es obligatoria para referencias, const y miembros sin constructor por defecto adecuado.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N6_2["6.2. Constructores y listas de inicialización"]
    N6_2 --> N6_2_1["6.2.1. Idea intuitiva y objetivo"]
    N6_2_1 --> N6_2_2["6.2.2. Conceptos fundamentales"]
    N6_2_2 --> N6_2_3["6.2.3. Cómo interpretar este concepto en C++"]
    N6_2_3 --> N6_2_4["6.2.4. Ejemplo mínimo"]
    N6_2_4 --> N6_2_5["6.2.5. Código ejemplo previsto"]
    N6_2_5 --> N6_2_6["6.2.6. Buenas prácticas"]
    N6_2_6 --> N6_2_7["6.2.7. Errores frecuentes"]
    N6_2_7 --> N6_2_8["6.2.8. Mini resumen"]
    N6_2_8 --> N6_2_9["6.2.9. Conexiones con otros apartados"]
    N6_2_9 --> N6_2_10["6.2.10. Posibles relaciones con otras disciplinas"]
    N6_2_10 --> N6_2_11["6.2.11. Siguiente lectura recomendada"]
    click N6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-constructores-y-listas-de-inicializacion"
    click N6_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-1-idea-intuitiva-y-objetivo"
    click N6_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-2-conceptos-fundamentales"
    click N6_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-3-como-interpretar-este-concepto-en-cpp"
    click N6_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-4-ejemplo-minimo"
    click N6_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-5-codigo-ejemplo-previsto"
    click N6_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-6-buenas-practicas"
    click N6_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-7-errores-frecuentes"
    click N6_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-8-mini-resumen"
    click N6_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-9-conexiones-con-otros-apartados"
    click N6_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-10-posibles-relaciones-con-otras-disciplinas"
    click N6_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-11-siguiente-lectura-recomendada"
```

<a id="6-2-1-idea-intuitiva-y-objetivo"></a>

### 6.2.1. Idea intuitiva y objetivo

Los miembros se construyen antes de entrar en el cuerpo del constructor. La lista de inicialización expresa directamente cómo nace cada subobjeto y es obligatoria para referencias, const y miembros sin constructor por defecto adecuado.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-2-2-conceptos-fundamentales"></a>

### 6.2.2. Conceptos fundamentales

- **constructor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **member initializer list.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **orden real de inicialización.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **explicit.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-2-4-ejemplo-minimo"></a>

### 6.2.4. Ejemplo mínimo

```cpp
class Robot {
public:
    explicit Robot(std::string nombre)
        : nombre_(std::move(nombre)) {}
private:
    std::string nombre_;
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="6-2-5-codigo-ejemplo-previsto"></a>

### 6.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/02_constructores_y_listas_de_inicializacion.cpp`

El código completo deberá aislar **Constructores y listas de inicialización** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-2-6-buenas-practicas"></a>

### 6.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="6-2-7-errores-frecuentes"></a>

### 6.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="6-2-8-mini-resumen"></a>

### 6.2.8. Mini resumen

- **Qué es:** Constructores y listas de inicialización.
- **Idea central:** Los miembros se construyen antes de entrar en el cuerpo del constructor.
- **Recordatorio:** constructor.
- **Recordatorio:** member initializer list.
- **Recordatorio:** orden real de inicialización.
- **Recordatorio:** explicit.

<a id="6-2-9-conexiones-con-otros-apartados"></a>

### 6.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.1. class, struct, miembros y encapsulación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-class-struct-miembros-y-encapsulacion) | Es el concepto anterior y aporta el contexto inmediato para **Constructores y listas de inicialización**. |
| [6.3. Destructores y RAII dentro de una clase](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-destructores-y-raii-dentro-de-una-clase) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 6.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-2-11-siguiente-lectura-recomendada"></a>

### 6.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.3. Destructores y RAII dentro de una clase](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-destructores-y-raii-dentro-de-una-clase)

---

<a id="6-3-destructores-y-raii-dentro-de-una-clase"></a>

## 6.3. Destructores y RAII dentro de una clase

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

El destructor marca el final del lifetime y permite liberar recursos ligados al objeto. En muchos tipos modernos no debe escribirse porque los miembros ya gestionan correctamente sus recursos.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N6_3["6.3. Destructores y RAII dentro de una clase"]
    N6_3 --> N6_3_1["6.3.1. Idea intuitiva y objetivo"]
    N6_3_1 --> N6_3_2["6.3.2. Conceptos fundamentales"]
    N6_3_2 --> N6_3_3["6.3.3. Cómo interpretar este concepto en C++"]
    N6_3_3 --> N6_3_4["6.3.4. Ejemplo mínimo"]
    N6_3_4 --> N6_3_5["6.3.5. Código ejemplo previsto"]
    N6_3_5 --> N6_3_6["6.3.6. Buenas prácticas"]
    N6_3_6 --> N6_3_7["6.3.7. Errores frecuentes"]
    N6_3_7 --> N6_3_8["6.3.8. Mini resumen"]
    N6_3_8 --> N6_3_9["6.3.9. Conexiones con otros apartados"]
    N6_3_9 --> N6_3_10["6.3.10. Posibles relaciones con otras disciplinas"]
    N6_3_10 --> N6_3_11["6.3.11. Siguiente lectura recomendada"]
    click N6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-destructores-y-raii-dentro-de-una-clase"
    click N6_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-1-idea-intuitiva-y-objetivo"
    click N6_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-2-conceptos-fundamentales"
    click N6_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-3-como-interpretar-este-concepto-en-cpp"
    click N6_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-4-ejemplo-minimo"
    click N6_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-5-codigo-ejemplo-previsto"
    click N6_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-6-buenas-practicas"
    click N6_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-7-errores-frecuentes"
    click N6_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-8-mini-resumen"
    click N6_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-9-conexiones-con-otros-apartados"
    click N6_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-10-posibles-relaciones-con-otras-disciplinas"
    click N6_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-11-siguiente-lectura-recomendada"
```

<a id="6-3-1-idea-intuitiva-y-objetivo"></a>

### 6.3.1. Idea intuitiva y objetivo

El destructor marca el final del lifetime y permite liberar recursos ligados al objeto. En muchos tipos modernos no debe escribirse porque los miembros ya gestionan correctamente sus recursos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-3-2-conceptos-fundamentales"></a>

### 6.3.2. Conceptos fundamentales

- **~T().** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **destrucción inversa.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **miembros RAII.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Rule of Zero.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-3-4-ejemplo-minimo"></a>

### 6.3.4. Ejemplo mínimo

```cpp
class Archivo {
    std::ofstream salida_;
public:
    explicit Archivo(const std::filesystem::path& p) : salida_(p) {}
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="6-3-5-codigo-ejemplo-previsto"></a>

### 6.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/03_destructores_y_raii_dentro_de_una_clase.cpp`

El código completo deberá aislar **Destructores y RAII dentro de una clase** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-3-6-buenas-practicas"></a>

### 6.3.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="6-3-7-errores-frecuentes"></a>

### 6.3.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="6-3-8-mini-resumen"></a>

### 6.3.8. Mini resumen

- **Qué es:** Destructores y RAII dentro de una clase.
- **Idea central:** El destructor marca el final del lifetime y permite liberar recursos ligados al objeto.
- **Recordatorio:** ~T().
- **Recordatorio:** destrucción inversa.
- **Recordatorio:** miembros RAII.
- **Recordatorio:** Rule of Zero.

<a id="6-3-9-conexiones-con-otros-apartados"></a>

### 6.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.2. Constructores y listas de inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-constructores-y-listas-de-inicializacion) | Es el concepto anterior y aporta el contexto inmediato para **Destructores y RAII dentro de una clase**. |
| [6.4. this, métodos const, static y friend](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-4-this-metodos-const-static-y-friend) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 6.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-3-11-siguiente-lectura-recomendada"></a>

### 6.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.4. this, métodos const, static y friend](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-4-this-metodos-const-static-y-friend)

---

<a id="6-4-this-metodos-const-static-y-friend"></a>

## 6.4. this, métodos const, static y friend

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

this designa el objeto actual. Un método const promete no modificar el estado observable mediante ese acceso. Los miembros static pertenecen a la clase y friend concede acceso controlado, por lo que debe utilizarse con una razón concreta.

<a id="6-4-1-idea-intuitiva-y-objetivo"></a>

### 6.4.1. Idea intuitiva y objetivo

this designa el objeto actual. Un método const promete no modificar el estado observable mediante ese acceso. Los miembros static pertenecen a la clase y friend concede acceso controlado, por lo que debe utilizarse con una razón concreta.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-4-2-conceptos-fundamentales"></a>

### 6.4.2. Conceptos fundamentales

- **this.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **const member function.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **mutable con cautela.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **static members.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **friend.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-4-4-ejemplo-minimo"></a>

### 6.4.4. Ejemplo mínimo

```cpp
double velocidad() const noexcept {
    return velocidad_;
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="6-4-5-codigo-ejemplo-previsto"></a>

### 6.4.5. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/04_this_metodos_const_static_y_friend.cpp`

El código completo deberá aislar **this, métodos const, static y friend** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-4-6-buenas-practicas"></a>

### 6.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="6-4-7-errores-frecuentes"></a>

### 6.4.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="6-4-8-mini-resumen"></a>

### 6.4.8. Mini resumen

- **Qué es:** this, métodos const, static y friend.
- **Idea central:** this designa el objeto actual.
- **Recordatorio:** this.
- **Recordatorio:** const member function.
- **Recordatorio:** mutable con cautela.
- **Recordatorio:** static members.

<a id="6-4-9-conexiones-con-otros-apartados"></a>

### 6.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.3. Destructores y RAII dentro de una clase](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-destructores-y-raii-dentro-de-una-clase) | Es el concepto anterior y aporta el contexto inmediato para **this, métodos const, static y friend**. |
| [6.5. Sobrecarga de operadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-5-sobrecarga-de-operadores) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 6.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-4-11-siguiente-lectura-recomendada"></a>

### 6.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.5. Sobrecarga de operadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-5-sobrecarga-de-operadores)

---

<a id="6-5-sobrecarga-de-operadores"></a>

## 6.5. Sobrecarga de operadores

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

La sobrecarga debe respetar el significado intuitivo del operador. Es especialmente útil para tipos de valor como vectores, complejos o unidades, pero una sobrecarga sorprendente empeora la API.

<a id="6-5-1-idea-intuitiva-y-objetivo"></a>

### 6.5.1. Idea intuitiva y objetivo

La sobrecarga debe respetar el significado intuitivo del operador. Es especialmente útil para tipos de valor como vectores, complejos o unidades, pero una sobrecarga sorprendente empeora la API.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-5-2-conceptos-fundamentales"></a>

### 6.5.2. Conceptos fundamentales

- **operator+.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **operator==.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **operator<<.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **miembro frente a función libre.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **simetría.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-5-4-ejemplo-minimo"></a>

### 6.5.4. Ejemplo mínimo

```cpp
struct Vector2 { double x{}, y{}; };

Vector2 operator+(Vector2 a, Vector2 b) {
    return {a.x + b.x, a.y + b.y};
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="6-5-5-codigo-ejemplo-previsto"></a>

### 6.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/05_sobrecarga_de_operadores.cpp`

El código completo deberá aislar **Sobrecarga de operadores** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-5-6-buenas-practicas"></a>

### 6.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="6-5-7-errores-frecuentes"></a>

### 6.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="6-5-8-mini-resumen"></a>

### 6.5.8. Mini resumen

- **Qué es:** Sobrecarga de operadores.
- **Idea central:** La sobrecarga debe respetar el significado intuitivo del operador.
- **Recordatorio:** operator+.
- **Recordatorio:** operator==.
- **Recordatorio:** operator<<.
- **Recordatorio:** miembro frente a función libre.

<a id="6-5-9-conexiones-con-otros-apartados"></a>

### 6.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.4. this, métodos const, static y friend](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-4-this-metodos-const-static-y-friend) | Es el concepto anterior y aporta el contexto inmediato para **Sobrecarga de operadores**. |
| [6.6. Herencia y relación is-a](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-herencia-y-relacion-is-a) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 6.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-5-11-siguiente-lectura-recomendada"></a>

### 6.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.6. Herencia y relación is-a](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-herencia-y-relacion-is-a)

---

<a id="6-6-herencia-y-relacion-is-a"></a>

## 6.6. Herencia y relación is-a

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

La herencia pública modela una sustitución: un objeto derivado debe poder utilizarse donde se espera la interfaz base. Si la relación real es 'tiene un', composición suele ser más natural.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N6_6["6.6. Herencia y relación is-a"]
    N6_6 --> N6_6_1["6.6.1. Idea intuitiva y objetivo"]
    N6_6_1 --> N6_6_2["6.6.2. Conceptos fundamentales"]
    N6_6_2 --> N6_6_3["6.6.3. Cómo interpretar este concepto en C++"]
    N6_6_3 --> N6_6_4["6.6.4. Ejemplo mínimo"]
    N6_6_4 --> N6_6_5["6.6.5. Código ejemplo previsto"]
    N6_6_5 --> N6_6_6["6.6.6. Imágenes y resultado visual previstos"]
    N6_6_6 --> N6_6_7["6.6.7. Buenas prácticas"]
    N6_6_7 --> N6_6_8["6.6.8. Errores frecuentes"]
    N6_6_8 --> N6_6_9["6.6.9. Mini resumen"]
    N6_6_9 --> N6_6_10["6.6.10. Conexiones con otros apartados"]
    N6_6_10 --> N6_6_11["6.6.11. Posibles relaciones con otras disciplinas"]
    N6_6_11 --> N6_6_12["6.6.12. Siguiente lectura recomendada"]
    click N6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-herencia-y-relacion-is-a"
    click N6_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-1-idea-intuitiva-y-objetivo"
    click N6_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-2-conceptos-fundamentales"
    click N6_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-3-como-interpretar-este-concepto-en-cpp"
    click N6_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-4-ejemplo-minimo"
    click N6_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-5-codigo-ejemplo-previsto"
    click N6_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-6-imagenes-y-resultado-visual-previstos"
    click N6_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-7-buenas-practicas"
    click N6_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-8-errores-frecuentes"
    click N6_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-9-mini-resumen"
    click N6_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-10-conexiones-con-otros-apartados"
    click N6_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-11-posibles-relaciones-con-otras-disciplinas"
    click N6_6_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-12-siguiente-lectura-recomendada"
```

<a id="6-6-1-idea-intuitiva-y-objetivo"></a>

### 6.6.1. Idea intuitiva y objetivo

La herencia pública modela una sustitución: un objeto derivado debe poder utilizarse donde se espera la interfaz base. Si la relación real es 'tiene un', composición suele ser más natural.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-6-2-conceptos-fundamentales"></a>

### 6.6.2. Conceptos fundamentales

- **base/derived.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **public inheritance.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **protected.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Liskov como intuición.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **composición.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-6-4-ejemplo-minimo"></a>

### 6.6.4. Ejemplo mínimo

```cpp
class Sensor { public: virtual ~Sensor() = default; };
class Lidar final : public Sensor {};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="6-6-5-codigo-ejemplo-previsto"></a>

### 6.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/06_herencia_y_relacion_is_a.cpp`

El código completo deberá aislar **Herencia y relación is-a** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-6-6-imagenes-y-resultado-visual-previstos"></a>

### 6.6.6. Imágenes y resultado visual previstos

Mermaid comparando Robot TIENE Sensor frente a Lidar ES Sensor.

**Ruta prevista:** `C++/assets/06_clases_objetos_y_diseno_orientado_a_objetos/06_herencia_y_relacion_is_a.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="6-6-7-buenas-practicas"></a>

### 6.6.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="6-6-8-errores-frecuentes"></a>

### 6.6.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="6-6-9-mini-resumen"></a>

### 6.6.9. Mini resumen

- **Qué es:** Herencia y relación is-a.
- **Idea central:** La herencia pública modela una sustitución: un objeto derivado debe poder utilizarse donde se espera la interfaz base.
- **Recordatorio:** base/derived.
- **Recordatorio:** public inheritance.
- **Recordatorio:** protected.
- **Recordatorio:** Liskov como intuición.

<a id="6-6-10-conexiones-con-otros-apartados"></a>

### 6.6.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.5. Sobrecarga de operadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-5-sobrecarga-de-operadores) | Es el concepto anterior y aporta el contexto inmediato para **Herencia y relación is-a**. |
| [6.7. Polimorfismo dinámico y funciones virtuales](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-polimorfismo-dinamico-y-funciones-virtuales) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-6-11-posibles-relaciones-con-otras-disciplinas"></a>

### 6.6.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-6-12-siguiente-lectura-recomendada"></a>

### 6.6.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.7. Polimorfismo dinámico y funciones virtuales](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-polimorfismo-dinamico-y-funciones-virtuales)

---

<a id="6-7-polimorfismo-dinamico-y-funciones-virtuales"></a>

## 6.7. Polimorfismo dinámico y funciones virtuales

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Una función virtual permite despacho dinámico a través de una referencia o puntero a la base. Una interfaz polimórfica debe tener destructor virtual cuando vaya a destruirse mediante la base.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N6_7["6.7. Polimorfismo dinámico y funciones virtuales"]
    N6_7 --> N6_7_1["6.7.1. Idea intuitiva y objetivo"]
    N6_7_1 --> N6_7_2["6.7.2. Conceptos fundamentales"]
    N6_7_2 --> N6_7_3["6.7.3. Cómo interpretar este concepto en C++"]
    N6_7_3 --> N6_7_4["6.7.4. Ejemplo mínimo"]
    N6_7_4 --> N6_7_5["6.7.5. Código ejemplo previsto"]
    N6_7_5 --> N6_7_6["6.7.6. Buenas prácticas"]
    N6_7_6 --> N6_7_7["6.7.7. Errores frecuentes"]
    N6_7_7 --> N6_7_8["6.7.8. Mini resumen"]
    N6_7_8 --> N6_7_9["6.7.9. Conexiones con otros apartados"]
    N6_7_9 --> N6_7_10["6.7.10. Posibles relaciones con otras disciplinas"]
    N6_7_10 --> N6_7_11["6.7.11. Siguiente lectura recomendada"]
    click N6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-polimorfismo-dinamico-y-funciones-virtuales"
    click N6_7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-1-idea-intuitiva-y-objetivo"
    click N6_7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-2-conceptos-fundamentales"
    click N6_7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-3-como-interpretar-este-concepto-en-cpp"
    click N6_7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-4-ejemplo-minimo"
    click N6_7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-5-codigo-ejemplo-previsto"
    click N6_7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-6-buenas-practicas"
    click N6_7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-7-errores-frecuentes"
    click N6_7_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-8-mini-resumen"
    click N6_7_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-9-conexiones-con-otros-apartados"
    click N6_7_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-10-posibles-relaciones-con-otras-disciplinas"
    click N6_7_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-11-siguiente-lectura-recomendada"
```

<a id="6-7-1-idea-intuitiva-y-objetivo"></a>

### 6.7.1. Idea intuitiva y objetivo

Una función virtual permite despacho dinámico a través de una referencia o puntero a la base. Una interfaz polimórfica debe tener destructor virtual cuando vaya a destruirse mediante la base.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-7-2-conceptos-fundamentales"></a>

### 6.7.2. Conceptos fundamentales

- **virtual.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **pure virtual.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **override.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **final.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **virtual destructor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **vtable como modelo de implementación no normativo.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-7-4-ejemplo-minimo"></a>

### 6.7.4. Ejemplo mínimo

```cpp
class Sensor {
public:
    virtual ~Sensor() = default;
    virtual double leer() const = 0;
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="6-7-5-codigo-ejemplo-previsto"></a>

### 6.7.5. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/07_polimorfismo_dinamico_y_funciones_virtuales.cpp`

El código completo deberá aislar **Polimorfismo dinámico y funciones virtuales** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-7-6-buenas-practicas"></a>

### 6.7.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="6-7-7-errores-frecuentes"></a>

### 6.7.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="6-7-8-mini-resumen"></a>

### 6.7.8. Mini resumen

- **Qué es:** Polimorfismo dinámico y funciones virtuales.
- **Idea central:** Una función virtual permite despacho dinámico a través de una referencia o puntero a la base.
- **Recordatorio:** virtual.
- **Recordatorio:** pure virtual.
- **Recordatorio:** override.
- **Recordatorio:** final.

<a id="6-7-9-conexiones-con-otros-apartados"></a>

### 6.7.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.6. Herencia y relación is-a](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-herencia-y-relacion-is-a) | Es el concepto anterior y aporta el contexto inmediato para **Polimorfismo dinámico y funciones virtuales**. |
| [6.8. Object slicing y copias a través de la base](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-8-object-slicing-y-copias-a-traves-de-la-base) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-7-10-posibles-relaciones-con-otras-disciplinas"></a>

### 6.7.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-7-11-siguiente-lectura-recomendada"></a>

### 6.7.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.8. Object slicing y copias a través de la base](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-8-object-slicing-y-copias-a-traves-de-la-base)

---

<a id="6-8-object-slicing-y-copias-a-traves-de-la-base"></a>

## 6.8. Object slicing y copias a través de la base

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Copiar un derivado dentro de un objeto base por valor elimina la parte derivada. Este fenómeno explica por qué las jerarquías polimórficas suelen manipularse mediante referencias o smart pointers.

<a id="6-8-1-idea-intuitiva-y-objetivo"></a>

### 6.8.1. Idea intuitiva y objetivo

Copiar un derivado dentro de un objeto base por valor elimina la parte derivada. Este fenómeno explica por qué las jerarquías polimórficas suelen manipularse mediante referencias o smart pointers.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-8-2-conceptos-fundamentales"></a>

### 6.8.2. Conceptos fundamentales

- **slicing.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **base por valor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **referencia/puntero polimórfico.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-8-4-codigo-ejemplo-previsto"></a>

### 6.8.4. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/08_object_slicing_y_copias_a_traves_de_la_base.cpp`

El código completo deberá aislar **Object slicing y copias a través de la base** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-8-5-buenas-practicas"></a>

### 6.8.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="6-8-6-errores-frecuentes"></a>

### 6.8.6. Errores frecuentes

Guardar objetos derivados por valor en std::vector<Base> esperando preservar polimorfismo.

---

<a id="6-8-7-mini-resumen"></a>

### 6.8.7. Mini resumen

- **Qué es:** Object slicing y copias a través de la base.
- **Idea central:** Copiar un derivado dentro de un objeto base por valor elimina la parte derivada.
- **Recordatorio:** slicing.
- **Recordatorio:** base por valor.
- **Recordatorio:** referencia/puntero polimórfico.

<a id="6-8-8-conexiones-con-otros-apartados"></a>

### 6.8.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.7. Polimorfismo dinámico y funciones virtuales](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-polimorfismo-dinamico-y-funciones-virtuales) | Es el concepto anterior y aporta el contexto inmediato para **Object slicing y copias a través de la base**. |
| [6.9. Herencia múltiple, interfaces y virtual inheritance](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-herencia-multiple-interfaces-y-virtual-inheritance) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-8-9-posibles-relaciones-con-otras-disciplinas"></a>

### 6.8.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-8-10-siguiente-lectura-recomendada"></a>

### 6.8.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.9. Herencia múltiple, interfaces y virtual inheritance](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-herencia-multiple-interfaces-y-virtual-inheritance)

---

<a id="6-9-herencia-multiple-interfaces-y-virtual-inheritance"></a>

## 6.9. Herencia múltiple, interfaces y virtual inheritance

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

C++ admite herencia múltiple. Puede ser razonable para combinar interfaces puras, pero jerarquías de estado complejas exigen comprender ambigüedades, diamantes y virtual inheritance.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N6_9["6.9. Herencia múltiple, interfaces y virtual inheritance"]
    N6_9 --> N6_9_1["6.9.1. Idea intuitiva y objetivo"]
    N6_9_1 --> N6_9_2["6.9.2. Conceptos fundamentales"]
    N6_9_2 --> N6_9_3["6.9.3. Cómo interpretar este concepto en C++"]
    N6_9_3 --> N6_9_4["6.9.4. Código ejemplo previsto"]
    N6_9_4 --> N6_9_5["6.9.5. Imágenes y resultado visual previstos"]
    N6_9_5 --> N6_9_6["6.9.6. Buenas prácticas"]
    N6_9_6 --> N6_9_7["6.9.7. Errores frecuentes"]
    N6_9_7 --> N6_9_8["6.9.8. Mini resumen"]
    N6_9_8 --> N6_9_9["6.9.9. Conexiones con otros apartados"]
    N6_9_9 --> N6_9_10["6.9.10. Posibles relaciones con otras disciplinas"]
    N6_9_10 --> N6_9_11["6.9.11. Siguiente lectura recomendada"]
    click N6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-herencia-multiple-interfaces-y-virtual-inheritance"
    click N6_9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-1-idea-intuitiva-y-objetivo"
    click N6_9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-2-conceptos-fundamentales"
    click N6_9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-3-como-interpretar-este-concepto-en-cpp"
    click N6_9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-4-codigo-ejemplo-previsto"
    click N6_9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-5-imagenes-y-resultado-visual-previstos"
    click N6_9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-6-buenas-practicas"
    click N6_9_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-7-errores-frecuentes"
    click N6_9_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-8-mini-resumen"
    click N6_9_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-9-conexiones-con-otros-apartados"
    click N6_9_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-10-posibles-relaciones-con-otras-disciplinas"
    click N6_9_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-11-siguiente-lectura-recomendada"
```

<a id="6-9-1-idea-intuitiva-y-objetivo"></a>

### 6.9.1. Idea intuitiva y objetivo

C++ admite herencia múltiple. Puede ser razonable para combinar interfaces puras, pero jerarquías de estado complejas exigen comprender ambigüedades, diamantes y virtual inheritance.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-9-2-conceptos-fundamentales"></a>

### 6.9.2. Conceptos fundamentales

- **multiple inheritance.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **diamond.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **virtual base.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **interfaces sin estado.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-9-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.9.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-9-4-codigo-ejemplo-previsto"></a>

### 6.9.4. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/09_herencia_multiple_interfaces_y_virtual_inheritance.cpp`

El código completo deberá aislar **Herencia múltiple, interfaces y virtual inheritance** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-9-5-imagenes-y-resultado-visual-previstos"></a>

### 6.9.5. Imágenes y resultado visual previstos

Diagrama de diamante con y sin base virtual.

**Ruta prevista:** `C++/assets/06_clases_objetos_y_diseno_orientado_a_objetos/09_herencia_multiple_interfaces_y_virtual_inheritance.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="6-9-6-buenas-practicas"></a>

### 6.9.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="6-9-7-errores-frecuentes"></a>

### 6.9.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="6-9-8-mini-resumen"></a>

### 6.9.8. Mini resumen

- **Qué es:** Herencia múltiple, interfaces y virtual inheritance.
- **Idea central:** C++ admite herencia múltiple.
- **Recordatorio:** multiple inheritance.
- **Recordatorio:** diamond.
- **Recordatorio:** virtual base.
- **Recordatorio:** interfaces sin estado.

<a id="6-9-9-conexiones-con-otros-apartados"></a>

### 6.9.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.8. Object slicing y copias a través de la base](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-8-object-slicing-y-copias-a-traves-de-la-base) | Es el concepto anterior y aporta el contexto inmediato para **Herencia múltiple, interfaces y virtual inheritance**. |
| [6.10. Composición, dependencia y diseño de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-10-composicion-dependencia-y-diseno-de-tipos) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-9-10-posibles-relaciones-con-otras-disciplinas"></a>

### 6.9.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-9-11-siguiente-lectura-recomendada"></a>

### 6.9.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.10. Composición, dependencia y diseño de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-10-composicion-dependencia-y-diseno-de-tipos)

---

<a id="6-10-composicion-dependencia-y-diseno-de-tipos"></a>

## 6.10. Composición, dependencia y diseño de tipos

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

La composición hace explícito que un objeto contiene o posee otros. Reduce acoplamiento jerárquico y suele producir tipos más fáciles de probar.

<a id="6-10-1-idea-intuitiva-y-objetivo"></a>

### 6.10.1. Idea intuitiva y objetivo

La composición hace explícito que un objeto contiene o posee otros. Reduce acoplamiento jerárquico y suele producir tipos más fáciles de probar.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-10-2-conceptos-fundamentales"></a>

### 6.10.2. Conceptos fundamentales

- **has-a.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **dependency injection.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **member objects.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **interfaces pequeñas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-10-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.10.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-10-4-ejemplo-minimo"></a>

### 6.10.4. Ejemplo mínimo

```cpp
class Robot {
    Motor izquierdo_;
    Motor derecho_;
    std::unique_ptr<Sensor> sensor_;
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="6-10-5-codigo-ejemplo-previsto"></a>

### 6.10.5. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/10_composicion_dependencia_y_diseno_de_tipos.cpp`

El código completo deberá aislar **Composición, dependencia y diseño de tipos** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-10-6-buenas-practicas"></a>

### 6.10.6. Buenas prácticas

Preferir composición cuando no existe una relación de sustitución real.

<a id="6-10-7-errores-frecuentes"></a>

### 6.10.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="6-10-8-mini-resumen"></a>

### 6.10.8. Mini resumen

- **Qué es:** Composición, dependencia y diseño de tipos.
- **Idea central:** La composición hace explícito que un objeto contiene o posee otros.
- **Recordatorio:** has-a.
- **Recordatorio:** dependency injection.
- **Recordatorio:** member objects.
- **Recordatorio:** interfaces pequeñas.

<a id="6-10-9-conexiones-con-otros-apartados"></a>

### 6.10.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.9. Herencia múltiple, interfaces y virtual inheritance](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-herencia-multiple-interfaces-y-virtual-inheritance) | Es el concepto anterior y aporta el contexto inmediato para **Composición, dependencia y diseño de tipos**. |
| [6.11. PImpl, ocultación de implementación y estabilidad de interfaces](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-11-pimpl-ocultacion-de-implementacion-y-estabilidad-de-interfaces) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-10-10-posibles-relaciones-con-otras-disciplinas"></a>

### 6.10.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-10-11-siguiente-lectura-recomendada"></a>

### 6.10.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [6.11. PImpl, ocultación de implementación y estabilidad de interfaces](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-11-pimpl-ocultacion-de-implementacion-y-estabilidad-de-interfaces)

---

<a id="6-11-pimpl-ocultacion-de-implementacion-y-estabilidad-de-interfaces"></a>

## 6.11. PImpl, ocultación de implementación y estabilidad de interfaces

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

El patrón PImpl mueve detalles privados a un objeto de implementación conocido solo por el .cpp. Puede reducir dependencias físicas y ayudar a estabilizar una interfaz binaria, a cambio de indirección y mayor complejidad.

<a id="6-11-1-idea-intuitiva-y-objetivo"></a>

### 6.11.1. Idea intuitiva y objetivo

El patrón PImpl mueve detalles privados a un objeto de implementación conocido solo por el .cpp. Puede reducir dependencias físicas y ayudar a estabilizar una interfaz binaria, a cambio de indirección y mayor complejidad.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="6-11-2-conceptos-fundamentales"></a>

### 6.11.2. Conceptos fundamentales

- **forward declaration.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::unique_ptr<Impl>.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **destructor fuera de línea.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **compile-time dependencies.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **ABI.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="6-11-3-como-interpretar-este-concepto-en-cpp"></a>

### 6.11.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="6-11-4-ejemplo-minimo"></a>

### 6.11.4. Ejemplo mínimo

```cpp
class Controlador {
public:
    Controlador();
    ~Controlador();
private:
    class Impl;
    std::unique_ptr<Impl> impl_;
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="6-11-5-codigo-ejemplo-previsto"></a>

### 6.11.5. Código ejemplo previsto

**Ruta prevista:** `C++/06_clases_objetos_y_diseno_orientado_a_objetos/11_pimpl_ocultacion_de_implementacion_y_estabilidad_de_interfaces.cpp`

El código completo deberá aislar **PImpl, ocultación de implementación y estabilidad de interfaces** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="6-11-6-buenas-practicas"></a>

### 6.11.6. Buenas prácticas

Usar PImpl cuando exista una necesidad concreta de aislamiento físico/ABI, no como ritual para todas las clases.

<a id="6-11-7-errores-frecuentes"></a>

### 6.11.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="6-11-8-mini-resumen"></a>

### 6.11.8. Mini resumen

- **Qué es:** PImpl, ocultación de implementación y estabilidad de interfaces.
- **Idea central:** El patrón PImpl mueve detalles privados a un objeto de implementación conocido solo por el.
- **Recordatorio:** forward declaration.
- **Recordatorio:** std::unique_ptr<Impl>.
- **Recordatorio:** destructor fuera de línea.
- **Recordatorio:** compile-time dependencies.

<a id="6-11-9-conexiones-con-otros-apartados"></a>

### 6.11.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [6.10. Composición, dependencia y diseño de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-10-composicion-dependencia-y-diseno-de-tipos) | Es el concepto anterior y aporta el contexto inmediato para **PImpl, ocultación de implementación y estabilidad de interfaces**. |
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Conecta este concepto con **Copy/move, RAII y gestión moderna de recursos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="6-11-10-posibles-relaciones-con-otras-disciplinas"></a>

### 6.11.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="6-11-11-siguiente-lectura-recomendada"></a>

### 6.11.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [7. Copy/move, RAII y gestión moderna de recursos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-copy-move-raii-y-gestion-moderna-de-recursos)

---

## 🧠 Qué deberías saber después del apartado 6

- [ ] Puedo explicar **6.1. class, struct, miembros y encapsulación** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.2. Constructores y listas de inicialización** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.3. Destructores y RAII dentro de una clase** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.4. this, métodos const, static y friend** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.5. Sobrecarga de operadores** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.6. Herencia y relación is-a** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.7. Polimorfismo dinámico y funciones virtuales** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.8. Object slicing y copias a través de la base** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.9. Herencia múltiple, interfaces y virtual inheritance** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.10. Composición, dependencia y diseño de tipos** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **6.11. PImpl, ocultación de implementación y estabilidad de interfaces** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#6-clases-objetos-y-diseno-orientado-a-objetos)

---

<a id="7-copy-move-raii-y-gestion-moderna-de-recursos"></a>

# 7. Copy/move, RAII y gestión moderna de recursos

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Copy/move, RAII y gestión moderna de recursos**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Copy constructor](https://en.cppreference.com/w/cpp/language/copy_constructor) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Copy/move, RAII y gestión moderna de recursos**.
- [cppreference — Move constructor](https://en.cppreference.com/w/cpp/language/move_constructor) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Copy/move, RAII y gestión moderna de recursos**.
- [cppreference — Memory management library](https://en.cppreference.com/w/cpp/memory) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Copy/move, RAII y gestión moderna de recursos**.

C++ moderno basa gran parte de su seguridad práctica en ligar recursos a objetos y definir correctamente qué significa copiar, mover o compartir esos objetos.

Este bloque agrupa los conceptos **7.1–7.7**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["7. Copy/move, RAII y gestión moderna de recursos"]
    MAIN --> T1["7.1. Special member functions y Rule of Zero/Three/Five"]
    MAIN --> T2["7.2. Semántica de copia"]
    MAIN --> T3["7.3. Semántica de movimiento"]
    MAIN --> T4["7.4. RAII más allá de memoria"]
    MAIN --> T5["7.5. std::unique_ptr"]
    MAIN --> T6["7.6. std::shared_ptr y std::weak_ptr"]
    MAIN --> T7["7.7. Exception safety y recursos"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-copy-move-raii-y-gestion-moderna-de-recursos" "Ir al apartado 7"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five" "Ir a 7.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-semantica-de-copia" "Ir a 7.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-semantica-de-movimiento" "Ir a 7.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-raii-mas-alla-de-memoria" "Ir a 7.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-5-std-unique-ptr" "Ir a 7.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-6-std-shared-ptr-y-std-weak-ptr" "Ir a 7.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-exception-safety-y-recursos" "Ir a 7.7"
```

<a id="7-1-special-member-functions-y-rule-of-zero-three-five"></a>

## 7.1. Special member functions y Rule of Zero/Three/Five

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Constructor por defecto, destructor, copia y movimiento forman un conjunto relacionado. Si los miembros gestionan correctamente sus propios recursos, la Rule of Zero permite no escribir ninguno manualmente.

<a id="7-1-1-idea-intuitiva-y-objetivo"></a>

### 7.1.1. Idea intuitiva y objetivo

Constructor por defecto, destructor, copia y movimiento forman un conjunto relacionado. Si los miembros gestionan correctamente sus propios recursos, la Rule of Zero permite no escribir ninguno manualmente.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="7-1-2-conceptos-fundamentales"></a>

### 7.1.2. Conceptos fundamentales

- **copy ctor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **copy assignment.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **move ctor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **move assignment.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **destructor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **=default y =delete.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="7-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 7.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="7-1-4-ejemplo-minimo"></a>

### 7.1.4. Ejemplo mínimo

```cpp
class Robot {
public:
    Robot() = default;
    Robot(const Robot&) = default;
    Robot& operator=(const Robot&) = default;
};
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="7-1-5-codigo-ejemplo-previsto"></a>

### 7.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/07_copy_move_raii_y_gestion_moderna_de_recursos/01_special_member_functions_y_rule_of_zero_three_five.cpp`

El código completo deberá aislar **Special member functions y Rule of Zero/Three/Five** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="7-1-6-buenas-practicas"></a>

### 7.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="7-1-7-errores-frecuentes"></a>

### 7.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="7-1-8-mini-resumen"></a>

### 7.1.8. Mini resumen

- **Qué es:** Special member functions y Rule of Zero/Three/Five.
- **Idea central:** Constructor por defecto, destructor, copia y movimiento forman un conjunto relacionado.
- **Recordatorio:** copy ctor.
- **Recordatorio:** copy assignment.
- **Recordatorio:** move ctor.
- **Recordatorio:** move assignment.

<a id="7-1-9-conexiones-con-otros-apartados"></a>

### 7.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [7.2. Semántica de copia](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-semantica-de-copia) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="7-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 7.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="7-1-11-siguiente-lectura-recomendada"></a>

### 7.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [7.2. Semántica de copia](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-semantica-de-copia)

---

<a id="7-2-semantica-de-copia"></a>

## 7.2. Semántica de copia

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Copiar un tipo debe crear otro valor independiente según el contrato del tipo. En tipos propietarios, una copia superficial de un puntero puede provocar ownership duplicado y dobles liberaciones.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N7_2["7.2. Semántica de copia"]
    N7_2 --> N7_2_1["7.2.1. Idea intuitiva y objetivo"]
    N7_2_1 --> N7_2_2["7.2.2. Conceptos fundamentales"]
    N7_2_2 --> N7_2_3["7.2.3. Cómo interpretar este concepto en C++"]
    N7_2_3 --> N7_2_4["7.2.4. Código ejemplo previsto"]
    N7_2_4 --> N7_2_5["7.2.5. Imágenes y resultado visual previstos"]
    N7_2_5 --> N7_2_6["7.2.6. Buenas prácticas"]
    N7_2_6 --> N7_2_7["7.2.7. Errores frecuentes"]
    N7_2_7 --> N7_2_8["7.2.8. Mini resumen"]
    N7_2_8 --> N7_2_9["7.2.9. Conexiones con otros apartados"]
    N7_2_9 --> N7_2_10["7.2.10. Posibles relaciones con otras disciplinas"]
    N7_2_10 --> N7_2_11["7.2.11. Siguiente lectura recomendada"]
    click N7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-semantica-de-copia"
    click N7_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-1-idea-intuitiva-y-objetivo"
    click N7_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-2-conceptos-fundamentales"
    click N7_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-3-como-interpretar-este-concepto-en-cpp"
    click N7_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-4-codigo-ejemplo-previsto"
    click N7_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-5-imagenes-y-resultado-visual-previstos"
    click N7_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-6-buenas-practicas"
    click N7_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-7-errores-frecuentes"
    click N7_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-8-mini-resumen"
    click N7_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-9-conexiones-con-otros-apartados"
    click N7_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-10-posibles-relaciones-con-otras-disciplinas"
    click N7_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-11-siguiente-lectura-recomendada"
```

<a id="7-2-1-idea-intuitiva-y-objetivo"></a>

### 7.2.1. Idea intuitiva y objetivo

Copiar un tipo debe crear otro valor independiente según el contrato del tipo. En tipos propietarios, una copia superficial de un puntero puede provocar ownership duplicado y dobles liberaciones.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="7-2-2-conceptos-fundamentales"></a>

### 7.2.2. Conceptos fundamentales

- **deep vs shallow copy.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **value semantics.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **copy constructor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **copy assignment.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="7-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 7.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="7-2-4-codigo-ejemplo-previsto"></a>

### 7.2.4. Código ejemplo previsto

**Ruta prevista:** `C++/07_copy_move_raii_y_gestion_moderna_de_recursos/02_semantica_de_copia.cpp`

El código completo deberá aislar **Semántica de copia** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="7-2-5-imagenes-y-resultado-visual-previstos"></a>

### 7.2.5. Imágenes y resultado visual previstos

Dos diagramas: copia de valor correcta y dos propietarios accidentales del mismo recurso.

**Ruta prevista:** `C++/assets/07_copy_move_raii_y_gestion_moderna_de_recursos/02_semantica_de_copia.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="7-2-6-buenas-practicas"></a>

### 7.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="7-2-7-errores-frecuentes"></a>

### 7.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="7-2-8-mini-resumen"></a>

### 7.2.8. Mini resumen

- **Qué es:** Semántica de copia.
- **Idea central:** Copiar un tipo debe crear otro valor independiente según el contrato del tipo.
- **Recordatorio:** deep vs shallow copy.
- **Recordatorio:** value semantics.
- **Recordatorio:** copy constructor.
- **Recordatorio:** copy assignment.

<a id="7-2-9-conexiones-con-otros-apartados"></a>

### 7.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five) | Es el concepto anterior y aporta el contexto inmediato para **Semántica de copia**. |
| [7.3. Semántica de movimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-semantica-de-movimiento) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="7-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 7.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="7-2-11-siguiente-lectura-recomendada"></a>

### 7.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [7.3. Semántica de movimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-semantica-de-movimiento)

---

<a id="7-3-semantica-de-movimiento"></a>

## 7.3. Semántica de movimiento

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Mover permite transferir recursos desde un objeto cuyo valor ya no necesitamos conservar. El objeto movido debe seguir siendo válido, aunque su estado concreto suele quedar sin especificar salvo contrato más fuerte.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N7_3["7.3. Semántica de movimiento"]
    N7_3 --> N7_3_1["7.3.1. Idea intuitiva y objetivo"]
    N7_3_1 --> N7_3_2["7.3.2. Conceptos fundamentales"]
    N7_3_2 --> N7_3_3["7.3.3. Cómo interpretar este concepto en C++"]
    N7_3_3 --> N7_3_4["7.3.4. Ejemplo mínimo"]
    N7_3_4 --> N7_3_5["7.3.5. Código ejemplo previsto"]
    N7_3_5 --> N7_3_6["7.3.6. Vídeo previsto"]
    N7_3_6 --> N7_3_7["7.3.7. Buenas prácticas"]
    N7_3_7 --> N7_3_8["7.3.8. Errores frecuentes"]
    N7_3_8 --> N7_3_9["7.3.9. Mini resumen"]
    N7_3_9 --> N7_3_10["7.3.10. Conexiones con otros apartados"]
    N7_3_10 --> N7_3_11["7.3.11. Posibles relaciones con otras disciplinas"]
    N7_3_11 --> N7_3_12["7.3.12. Siguiente lectura recomendada"]
    click N7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-semantica-de-movimiento"
    click N7_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-1-idea-intuitiva-y-objetivo"
    click N7_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-2-conceptos-fundamentales"
    click N7_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-3-como-interpretar-este-concepto-en-cpp"
    click N7_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-4-ejemplo-minimo"
    click N7_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-5-codigo-ejemplo-previsto"
    click N7_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-6-video-previsto"
    click N7_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-7-buenas-practicas"
    click N7_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-8-errores-frecuentes"
    click N7_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-9-mini-resumen"
    click N7_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-10-conexiones-con-otros-apartados"
    click N7_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-11-posibles-relaciones-con-otras-disciplinas"
    click N7_3_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-12-siguiente-lectura-recomendada"
```

<a id="7-3-1-idea-intuitiva-y-objetivo"></a>

### 7.3.1. Idea intuitiva y objetivo

Mover permite transferir recursos desde un objeto cuyo valor ya no necesitamos conservar. El objeto movido debe seguir siendo válido, aunque su estado concreto suele quedar sin especificar salvo contrato más fuerte.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="7-3-2-conceptos-fundamentales"></a>

### 7.3.2. Conceptos fundamentales

- **rvalue.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **move constructor.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::move como cast.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **estado moved-from válido.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="7-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 7.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="7-3-4-ejemplo-minimo"></a>

### 7.3.4. Ejemplo mínimo

```cpp
std::vector<int> a{1,2,3};
auto b = std::move(a);
// b recibe los recursos; a sigue siendo válido, pero no asumir su contenido.
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="7-3-5-codigo-ejemplo-previsto"></a>

### 7.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/07_copy_move_raii_y_gestion_moderna_de_recursos/03_semantica_de_movimiento.cpp`

El código completo deberá aislar **Semántica de movimiento** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="7-3-6-video-previsto"></a>

### 7.3.6. Vídeo previsto

Animación propia mostrando buffer poseído por A y transferencia a B.

**Ruta prevista:** `C++/assets/07_copy_move_raii_y_gestion_moderna_de_recursos/03_semantica_de_movimiento.mp4`

El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="7-3-7-buenas-practicas"></a>

### 7.3.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="7-3-8-errores-frecuentes"></a>

### 7.3.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="7-3-9-mini-resumen"></a>

### 7.3.9. Mini resumen

- **Qué es:** Semántica de movimiento.
- **Idea central:** Mover permite transferir recursos desde un objeto cuyo valor ya no necesitamos conservar.
- **Recordatorio:** rvalue.
- **Recordatorio:** move constructor.
- **Recordatorio:** std::move como cast.
- **Recordatorio:** estado moved-from válido.

<a id="7-3-10-conexiones-con-otros-apartados"></a>

### 7.3.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [7.2. Semántica de copia](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-semantica-de-copia) | Es el concepto anterior y aporta el contexto inmediato para **Semántica de movimiento**. |
| [7.4. RAII más allá de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-raii-mas-alla-de-memoria) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="7-3-11-posibles-relaciones-con-otras-disciplinas"></a>

### 7.3.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="7-3-12-siguiente-lectura-recomendada"></a>

### 7.3.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [7.4. RAII más allá de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-raii-mas-alla-de-memoria)

---

<a id="7-4-raii-mas-alla-de-memoria"></a>

## 7.4. RAII más allá de memoria

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

RAII gestiona cualquier recurso con adquisición y liberación: archivos, sockets, locks, handles o estados temporales. La destrucción automática hace que todas las rutas de salida compartan una política de limpieza.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N7_4["7.4. RAII más allá de memoria"]
    N7_4 --> N7_4_1["7.4.1. Idea intuitiva y objetivo"]
    N7_4_1 --> N7_4_2["7.4.2. Conceptos fundamentales"]
    N7_4_2 --> N7_4_3["7.4.3. Cómo interpretar este concepto en C++"]
    N7_4_3 --> N7_4_4["7.4.4. Código ejemplo previsto"]
    N7_4_4 --> N7_4_5["7.4.5. Imágenes y resultado visual previstos"]
    N7_4_5 --> N7_4_6["7.4.6. Buenas prácticas"]
    N7_4_6 --> N7_4_7["7.4.7. Errores frecuentes"]
    N7_4_7 --> N7_4_8["7.4.8. Mini resumen"]
    N7_4_8 --> N7_4_9["7.4.9. Conexiones con otros apartados"]
    N7_4_9 --> N7_4_10["7.4.10. Posibles relaciones con otras disciplinas"]
    N7_4_10 --> N7_4_11["7.4.11. Siguiente lectura recomendada"]
    click N7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-raii-mas-alla-de-memoria"
    click N7_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-1-idea-intuitiva-y-objetivo"
    click N7_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-2-conceptos-fundamentales"
    click N7_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-3-como-interpretar-este-concepto-en-cpp"
    click N7_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-4-codigo-ejemplo-previsto"
    click N7_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-5-imagenes-y-resultado-visual-previstos"
    click N7_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-6-buenas-practicas"
    click N7_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-7-errores-frecuentes"
    click N7_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-8-mini-resumen"
    click N7_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-9-conexiones-con-otros-apartados"
    click N7_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-10-posibles-relaciones-con-otras-disciplinas"
    click N7_4_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-11-siguiente-lectura-recomendada"
```

<a id="7-4-1-idea-intuitiva-y-objetivo"></a>

### 7.4.1. Idea intuitiva y objetivo

RAII gestiona cualquier recurso con adquisición y liberación: archivos, sockets, locks, handles o estados temporales. La destrucción automática hace que todas las rutas de salida compartan una política de limpieza.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="7-4-2-conceptos-fundamentales"></a>

### 7.4.2. Conceptos fundamentales

- **constructor/adquisición.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **destructor/liberación.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **scope.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **exception safety.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="7-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 7.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="7-4-4-codigo-ejemplo-previsto"></a>

### 7.4.4. Código ejemplo previsto

**Ruta prevista:** `C++/07_copy_move_raii_y_gestion_moderna_de_recursos/04_raii_mas_alla_de_memoria.cpp`

El código completo deberá aislar **RAII más allá de memoria** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="7-4-5-imagenes-y-resultado-visual-previstos"></a>

### 7.4.5. Imágenes y resultado visual previstos

Flujo constructor → recurso activo → múltiples retornos/excepción → destructor.

**Ruta prevista:** `C++/assets/07_copy_move_raii_y_gestion_moderna_de_recursos/04_raii_mas_alla_de_memoria.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="7-4-6-buenas-practicas"></a>

### 7.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="7-4-7-errores-frecuentes"></a>

### 7.4.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="7-4-8-mini-resumen"></a>

### 7.4.8. Mini resumen

- **Qué es:** RAII más allá de memoria.
- **Idea central:** RAII gestiona cualquier recurso con adquisición y liberación: archivos, sockets, locks, handles o estados temporales.
- **Recordatorio:** constructor/adquisición.
- **Recordatorio:** destructor/liberación.
- **Recordatorio:** scope.
- **Recordatorio:** exception safety.

<a id="7-4-9-conexiones-con-otros-apartados"></a>

### 7.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [7.3. Semántica de movimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-semantica-de-movimiento) | Es el concepto anterior y aporta el contexto inmediato para **RAII más allá de memoria**. |
| [7.5. std::unique_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-5-std-unique-ptr) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="7-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 7.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="7-4-11-siguiente-lectura-recomendada"></a>

### 7.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [7.5. std::unique_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-5-std-unique-ptr)

---

<a id="7-5-std-unique-ptr"></a>

## 7.5. std::unique_ptr

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

unique_ptr expresa ownership exclusivo y es movible pero no copiable. Es la opción natural cuando un objeto debe tener un único propietario dinámico.

<a id="7-5-1-idea-intuitiva-y-objetivo"></a>

### 7.5.1. Idea intuitiva y objetivo

unique_ptr expresa ownership exclusivo y es movible pero no copiable. Es la opción natural cuando un objeto debe tener un único propietario dinámico.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="7-5-2-conceptos-fundamentales"></a>

### 7.5.2. Conceptos fundamentales

- **make_unique.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **transferencia por move.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **custom deleter.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **polimorfismo.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="7-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 7.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="7-5-4-ejemplo-minimo"></a>

### 7.5.4. Ejemplo mínimo

```cpp
auto sensor = std::make_unique<Lidar>();
auto otro = std::move(sensor);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="7-5-5-codigo-ejemplo-previsto"></a>

### 7.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/07_copy_move_raii_y_gestion_moderna_de_recursos/05_std_unique_ptr.cpp`

El código completo deberá aislar **std::unique_ptr** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="7-5-6-buenas-practicas"></a>

### 7.5.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="7-5-7-errores-frecuentes"></a>

### 7.5.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="7-5-8-mini-resumen"></a>

### 7.5.8. Mini resumen

- **Qué es:** std::unique_ptr.
- **Idea central:** unique_ptr expresa ownership exclusivo y es movible pero no copiable.
- **Recordatorio:** make_unique.
- **Recordatorio:** transferencia por move.
- **Recordatorio:** custom deleter.
- **Recordatorio:** polimorfismo.

<a id="7-5-9-conexiones-con-otros-apartados"></a>

### 7.5.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [7.4. RAII más allá de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-raii-mas-alla-de-memoria) | Es el concepto anterior y aporta el contexto inmediato para **std::unique_ptr**. |
| [7.6. std::shared_ptr y std::weak_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-6-std-shared-ptr-y-std-weak-ptr) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="7-5-10-posibles-relaciones-con-otras-disciplinas"></a>

### 7.5.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="7-5-11-siguiente-lectura-recomendada"></a>

### 7.5.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [7.6. std::shared_ptr y std::weak_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-6-std-shared-ptr-y-std-weak-ptr)

---

<a id="7-6-std-shared-ptr-y-std-weak-ptr"></a>

## 7.6. std::shared_ptr y std::weak_ptr

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

shared_ptr representa ownership compartido real mediante conteo de referencias. weak_ptr observa sin participar en el conteo y permite romper ciclos.

<a id="7-6-1-idea-intuitiva-y-objetivo"></a>

### 7.6.1. Idea intuitiva y objetivo

shared_ptr representa ownership compartido real mediante conteo de referencias. weak_ptr observa sin participar en el conteo y permite romper ciclos.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="7-6-2-conceptos-fundamentales"></a>

### 7.6.2. Conceptos fundamentales

- **control block.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **make_shared.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **reference count.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **weak_ptr::lock.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **ciclos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="7-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 7.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="7-6-4-codigo-ejemplo-previsto"></a>

### 7.6.4. Código ejemplo previsto

**Ruta prevista:** `C++/07_copy_move_raii_y_gestion_moderna_de_recursos/06_std_shared_ptr_y_std_weak_ptr.cpp`

El código completo deberá aislar **std::shared_ptr y std::weak_ptr** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="7-6-5-buenas-practicas"></a>

### 7.6.5. Buenas prácticas

Usar shared_ptr solo cuando varios propietarios independientes sean parte del modelo.

<a id="7-6-6-errores-frecuentes"></a>

### 7.6.6. Errores frecuentes

Usarlo como sustituto universal de pensar quién posee un objeto.

---

<a id="7-6-7-mini-resumen"></a>

### 7.6.7. Mini resumen

- **Qué es:** std::shared_ptr y std::weak_ptr.
- **Idea central:** shared_ptr representa ownership compartido real mediante conteo de referencias.
- **Recordatorio:** control block.
- **Recordatorio:** make_shared.
- **Recordatorio:** reference count.
- **Recordatorio:** weak_ptr::lock.

<a id="7-6-8-conexiones-con-otros-apartados"></a>

### 7.6.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [7.5. std::unique_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-5-std-unique-ptr) | Es el concepto anterior y aporta el contexto inmediato para **std::shared_ptr y std::weak_ptr**. |
| [7.7. Exception safety y recursos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-exception-safety-y-recursos) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="7-6-9-posibles-relaciones-con-otras-disciplinas"></a>

### 7.6.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="7-6-10-siguiente-lectura-recomendada"></a>

### 7.6.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [7.7. Exception safety y recursos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-exception-safety-y-recursos)

---

<a id="7-7-exception-safety-y-recursos"></a>

## 7.7. Exception safety y recursos

> **Nivel orientativo:** 🟡 Intermedio → 🔴 Avanzado

Una función debe mantener invariantes incluso cuando una operación falla. RAII permite formular garantías básicas, fuertes o de no fallo sin escribir limpieza manual en cada rama.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N7_7["7.7. Exception safety y recursos"]
    N7_7 --> N7_7_1["7.7.1. Idea intuitiva y objetivo"]
    N7_7_1 --> N7_7_2["7.7.2. Conceptos fundamentales"]
    N7_7_2 --> N7_7_3["7.7.3. Cómo interpretar este concepto en C++"]
    N7_7_3 --> N7_7_4["7.7.4. Código ejemplo previsto"]
    N7_7_4 --> N7_7_5["7.7.5. Buenas prácticas"]
    N7_7_5 --> N7_7_6["7.7.6. Errores frecuentes"]
    N7_7_6 --> N7_7_7["7.7.7. Mini resumen"]
    N7_7_7 --> N7_7_8["7.7.8. Conexiones con otros apartados"]
    N7_7_8 --> N7_7_9["7.7.9. Posibles relaciones con otras disciplinas"]
    N7_7_9 --> N7_7_10["7.7.10. Siguiente lectura recomendada"]
    click N7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-exception-safety-y-recursos"
    click N7_7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-1-idea-intuitiva-y-objetivo"
    click N7_7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-2-conceptos-fundamentales"
    click N7_7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-3-como-interpretar-este-concepto-en-cpp"
    click N7_7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-4-codigo-ejemplo-previsto"
    click N7_7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-5-buenas-practicas"
    click N7_7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-6-errores-frecuentes"
    click N7_7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-7-mini-resumen"
    click N7_7_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-8-conexiones-con-otros-apartados"
    click N7_7_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-9-posibles-relaciones-con-otras-disciplinas"
    click N7_7_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-10-siguiente-lectura-recomendada"
```

<a id="7-7-1-idea-intuitiva-y-objetivo"></a>

### 7.7.1. Idea intuitiva y objetivo

Una función debe mantener invariantes incluso cuando una operación falla. RAII permite formular garantías básicas, fuertes o de no fallo sin escribir limpieza manual en cada rama.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="7-7-2-conceptos-fundamentales"></a>

### 7.7.2. Conceptos fundamentales

- **basic guarantee.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **strong guarantee.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **no-throw guarantee.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **commit/rollback.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="7-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 7.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="7-7-4-codigo-ejemplo-previsto"></a>

### 7.7.4. Código ejemplo previsto

**Ruta prevista:** `C++/07_copy_move_raii_y_gestion_moderna_de_recursos/07_exception_safety_y_recursos.cpp`

El código completo deberá aislar **Exception safety y recursos** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="7-7-5-buenas-practicas"></a>

### 7.7.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="7-7-6-errores-frecuentes"></a>

### 7.7.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="7-7-7-mini-resumen"></a>

### 7.7.7. Mini resumen

- **Qué es:** Exception safety y recursos.
- **Idea central:** Una función debe mantener invariantes incluso cuando una operación falla.
- **Recordatorio:** basic guarantee.
- **Recordatorio:** strong guarantee.
- **Recordatorio:** no-throw guarantee.
- **Recordatorio:** commit/rollback.

<a id="7-7-8-conexiones-con-otros-apartados"></a>

### 7.7.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [7.6. std::shared_ptr y std::weak_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-6-std-shared-ptr-y-std-weak-ptr) | Es el concepto anterior y aporta el contexto inmediato para **Exception safety y recursos**. |
| [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias) | Conecta este concepto con **Referencias, punteros, arrays y tiempo de vida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="7-7-9-posibles-relaciones-con-otras-disciplinas"></a>

### 7.7.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="7-7-10-siguiente-lectura-recomendada"></a>

### 7.7.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [8. Biblioteca estándar: contenedores, utilidades y vocabulario](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-biblioteca-estandar-contenedores-utilidades-y-vocabulario)

---

## 🧠 Qué deberías saber después del apartado 7

- [ ] Puedo explicar **7.1. Special member functions y Rule of Zero/Three/Five** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **7.2. Semántica de copia** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **7.3. Semántica de movimiento** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **7.4. RAII más allá de memoria** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **7.5. std::unique_ptr** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **7.6. std::shared_ptr y std::weak_ptr** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **7.7. Exception safety y recursos** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#7-copy-move-raii-y-gestion-moderna-de-recursos)
---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [C++ (4) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4))

La siguiente página continúa con:

- **8. Biblioteca estándar: contenedores, utilidades y vocabulario**
- **8.1. std::string y std::string_view**

> **Siguiente lectura recomendada:**  
> [8.1. std::string y std::string_view](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-1-std-string-y-std-string-view)

---

[⬆️ Volver al índice de esta página](#indice-pagina-3)  
[⬅️ Volver a la página anterior](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2))  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
