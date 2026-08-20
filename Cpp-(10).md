<a id="inicio-pagina-10"></a>

# C++ (10)

> Continuación de la hoja **C++**. Esta página contiene los apartados **18 a 18**.

## ⬅️ Páginas anteriores

- [Volver a la página 1 de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Volver a C++ (9)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9))

---

<a id="indice-pagina-10"></a>

## 📑 Índice de esta página

18. **[Proyecto integrador, mapa de códigos y conexiones](#18-proyecto-integrador-mapa-de-codigos-y-conexiones)**
   - [18.1. Proyecto final: simulador de robot 2D en C++ puro](#18-1-proyecto-final-simulador-de-robot-2d-en-cpp-puro)
   - [18.2. Arquitectura del proyecto final](#18-2-arquitectura-del-proyecto-final)
   - [18.3. Modelo cinemático mínimo como caso de uso](#18-3-modelo-cinematico-minimo-como-caso-de-uso)
   - [18.4. Mapa de códigos previstos](#18-4-mapa-de-codigos-previstos)
   - [18.5. Mapa de imágenes y vídeos](#18-5-mapa-de-imagenes-y-videos)
   - [18.6. Conexiones con otras wikis y siguientes lecturas](#18-6-conexiones-con-otras-wikis-y-siguientes-lecturas)

---

<a id="18-proyecto-integrador-mapa-de-codigos-y-conexiones"></a>

# 18. Proyecto integrador, mapa de códigos y conexiones

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Proyecto integrador, mapa de códigos y conexiones**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [Repositorio Programacion](https://github.com/IvanCS-Chenfu/Programacion) — Fuente complementaria para ampliar y contrastar los conceptos del apartado **Proyecto integrador, mapa de códigos y conexiones**.
- [Wiki de Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) — Hoja relacionada que sirve además como referencia de estructura documental y conecta C++ con implementaciones algorítmicas.
- [Repositorio ROS2](https://github.com/IvanCS-Chenfu/ROS2) — Fuente complementaria para ampliar y contrastar los conceptos del apartado **Proyecto integrador, mapa de códigos y conexiones**.
- [Repositorio OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) — Fuente complementaria para ampliar y contrastar los conceptos del apartado **Proyecto integrador, mapa de códigos y conexiones**.

La hoja termina reuniendo los conceptos en un proyecto exclusivamente C++ y dejando un mapa claro de recursos. No utiliza ROS 2 ni OpenCV; esas wikis consumirán esta base cuando necesiten programación C++.

Este bloque agrupa los conceptos **18.1–18.6**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["18. Proyecto integrador, mapa de códigos y conexiones"]
    MAIN --> T1["18.1. Proyecto final: simulador de robot 2D en C++ puro"]
    MAIN --> T2["18.2. Arquitectura del proyecto final"]
    MAIN --> T3["18.3. Modelo cinemático mínimo como caso de uso"]
    MAIN --> T4["18.4. Mapa de códigos previstos"]
    MAIN --> T5["18.5. Mapa de imágenes y vídeos"]
    MAIN --> T6["18.6. Conexiones con otras wikis y siguientes lecturas"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-proyecto-integrador-mapa-de-codigos-y-conexiones" "Ir al apartado 18"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-proyecto-final-simulador-de-robot-2d-en-cpp-puro" "Ir a 18.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-arquitectura-del-proyecto-final" "Ir a 18.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-3-modelo-cinematico-minimo-como-caso-de-uso" "Ir a 18.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-mapa-de-codigos-previstos" "Ir a 18.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-mapa-de-imagenes-y-videos" "Ir a 18.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-conexiones-con-otras-wikis-y-siguientes-lecturas" "Ir a 18.6"
```

<a id="18-1-proyecto-final-simulador-de-robot-2d-en-cpp-puro"></a>

## 18.1. Proyecto final: simulador de robot 2D en C++ puro

> **Nivel orientativo:** 🟢 → 🔴 Integrador

El proyecto integra tipos, clases, STL, RAII, CMake y testing sin depender de ROS 2. El robot mantiene pose (x,y,theta), recibe comandos (v,omega) y actualiza su estado por pasos de tiempo.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N18_1["18.1. Proyecto final: simulador de robot 2D en C++ puro"]
    N18_1 --> N18_1_1["18.1.1. Idea intuitiva y objetivo"]
    N18_1_1 --> N18_1_2["18.1.2. Conceptos fundamentales"]
    N18_1_2 --> N18_1_3["18.1.3. Cómo interpretar este concepto en C++"]
    N18_1_3 --> N18_1_4["18.1.4. Ejemplo mínimo"]
    N18_1_4 --> N18_1_5["18.1.5. Código ejemplo previsto"]
    N18_1_5 --> N18_1_6["18.1.6. Imágenes y resultado visual previstos"]
    N18_1_6 --> N18_1_7["18.1.7. Vídeo previsto"]
    N18_1_7 --> N18_1_8["18.1.8. Buenas prácticas"]
    N18_1_8 --> N18_1_9["18.1.9. Errores frecuentes"]
    N18_1_9 --> N18_1_10["18.1.10. Mini resumen"]
    N18_1_10 --> N18_1_11["18.1.11. Conexiones con otros apartados"]
    N18_1_11 --> N18_1_12["18.1.12. Posibles relaciones con otras disciplinas"]
    N18_1_12 --> N18_1_13["18.1.13. Siguiente lectura recomendada"]
    click N18_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-proyecto-final-simulador-de-robot-2d-en-cpp-puro"
    click N18_1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-1-idea-intuitiva-y-objetivo"
    click N18_1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-2-conceptos-fundamentales"
    click N18_1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-3-como-interpretar-este-concepto-en-cpp"
    click N18_1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-4-ejemplo-minimo"
    click N18_1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-5-codigo-ejemplo-previsto"
    click N18_1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-6-imagenes-y-resultado-visual-previstos"
    click N18_1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-7-video-previsto"
    click N18_1_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-8-buenas-practicas"
    click N18_1_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-9-errores-frecuentes"
    click N18_1_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-10-mini-resumen"
    click N18_1_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-11-conexiones-con-otros-apartados"
    click N18_1_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-12-posibles-relaciones-con-otras-disciplinas"
    click N18_1_13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-13-siguiente-lectura-recomendada"
```

<a id="18-1-1-idea-intuitiva-y-objetivo"></a>

### 18.1.1. Idea intuitiva y objetivo

El proyecto integra tipos, clases, STL, RAII, CMake y testing sin depender de ROS 2. El robot mantiene pose (x,y,theta), recibe comandos (v,omega) y actualiza su estado por pasos de tiempo.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="18-1-2-conceptos-fundamentales"></a>

### 18.1.2. Conceptos fundamentales

- **Pose2D.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Command.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **RobotModel.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Simulator.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Trajectory.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **configuración y salida.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="18-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 18.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="18-1-4-ejemplo-minimo"></a>

### 18.1.4. Ejemplo mínimo

```cpp
struct Pose2D { double x{}, y{}, theta{}; };
struct Command { double v{}, omega{}; };
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="18-1-5-codigo-ejemplo-previsto"></a>

### 18.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/18_proyecto_integrador_mapa_de_codigos_y_conexiones/01_proyecto_final_simulador_de_robot_2d_en_cpp_puro.cpp`

El código completo deberá aislar **Proyecto final: simulador de robot 2D en C++ puro** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="18-1-6-imagenes-y-resultado-visual-previstos"></a>

### 18.1.6. Imágenes y resultado visual previstos

Animación futura de trayectoria 2D generada por el programa o por una utilidad separada.

**Ruta prevista:** `C++/assets/18_proyecto_integrador_mapa_de_codigos_y_conexiones/01_proyecto_final_simulador_de_robot_2d_en_cpp_puro.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="18-1-7-video-previsto"></a>

### 18.1.7. Vídeo previsto

Vídeo principal de cierre: compilar, ejecutar distintos comandos y visualizar trayectoria.

**Ruta prevista:** `C++/assets/18_proyecto_integrador_mapa_de_codigos_y_conexiones/01_proyecto_final_simulador_de_robot_2d_en_cpp_puro.mp4`

El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="18-1-8-buenas-practicas"></a>

### 18.1.8. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="18-1-9-errores-frecuentes"></a>

### 18.1.9. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="18-1-10-mini-resumen"></a>

### 18.1.10. Mini resumen

- **Qué es:** Proyecto final: simulador de robot 2D en C++ puro.
- **Idea central:** El proyecto integra tipos, clases, STL, RAII, CMake y testing sin depender de ROS 2.
- **Recordatorio:** Pose2D.
- **Recordatorio:** Command.
- **Recordatorio:** RobotModel.
- **Recordatorio:** Simulator.

<a id="18-1-11-conexiones-con-otros-apartados"></a>

### 18.1.11. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [18.2. Arquitectura del proyecto final](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-arquitectura-del-proyecto-final) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="18-1-12-posibles-relaciones-con-otras-disciplinas"></a>

### 18.1.12. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="18-1-13-siguiente-lectura-recomendada"></a>

### 18.1.13. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [18.2. Arquitectura del proyecto final](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-arquitectura-del-proyecto-final)

---

<a id="18-2-arquitectura-del-proyecto-final"></a>

## 18.2. Arquitectura del proyecto final

> **Nivel orientativo:** 🟢 → 🔴 Integrador

El ejecutable se divide en biblioteca de dominio, aplicación y tests. La física simplificada permanece aislada de entrada/salida para poder verificarla de forma determinista.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N18_2["18.2. Arquitectura del proyecto final"]
    N18_2 --> N18_2_1["18.2.1. Idea intuitiva y objetivo"]
    N18_2_1 --> N18_2_2["18.2.2. Conceptos fundamentales"]
    N18_2_2 --> N18_2_3["18.2.3. Cómo interpretar este concepto en C++"]
    N18_2_3 --> N18_2_4["18.2.4. Código ejemplo previsto"]
    N18_2_4 --> N18_2_5["18.2.5. Imágenes y resultado visual previstos"]
    N18_2_5 --> N18_2_6["18.2.6. Buenas prácticas"]
    N18_2_6 --> N18_2_7["18.2.7. Errores frecuentes"]
    N18_2_7 --> N18_2_8["18.2.8. Mini resumen"]
    N18_2_8 --> N18_2_9["18.2.9. Conexiones con otros apartados"]
    N18_2_9 --> N18_2_10["18.2.10. Posibles relaciones con otras disciplinas"]
    N18_2_10 --> N18_2_11["18.2.11. Siguiente lectura recomendada"]
    click N18_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-arquitectura-del-proyecto-final"
    click N18_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-1-idea-intuitiva-y-objetivo"
    click N18_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-2-conceptos-fundamentales"
    click N18_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-3-como-interpretar-este-concepto-en-cpp"
    click N18_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-4-codigo-ejemplo-previsto"
    click N18_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-5-imagenes-y-resultado-visual-previstos"
    click N18_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-6-buenas-practicas"
    click N18_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-7-errores-frecuentes"
    click N18_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-8-mini-resumen"
    click N18_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-9-conexiones-con-otros-apartados"
    click N18_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-10-posibles-relaciones-con-otras-disciplinas"
    click N18_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-11-siguiente-lectura-recomendada"
```

<a id="18-2-1-idea-intuitiva-y-objetivo"></a>

### 18.2.1. Idea intuitiva y objetivo

El ejecutable se divide en biblioteca de dominio, aplicación y tests. La física simplificada permanece aislada de entrada/salida para poder verificarla de forma determinista.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="18-2-2-conceptos-fundamentales"></a>

### 18.2.2. Conceptos fundamentales

- **robot_core library.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **app executable.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tests.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **CMake targets.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **separación lógica/I-O.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="18-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 18.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="18-2-4-codigo-ejemplo-previsto"></a>

### 18.2.4. Código ejemplo previsto

**Ruta prevista:** `C++/18_proyecto_integrador_mapa_de_codigos_y_conexiones/02_arquitectura_del_proyecto_final.cpp`

El código completo deberá aislar **Arquitectura del proyecto final** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="18-2-5-imagenes-y-resultado-visual-previstos"></a>

### 18.2.5. Imágenes y resultado visual previstos

Mermaid de targets y clases del proyecto.

**Ruta prevista:** `C++/assets/18_proyecto_integrador_mapa_de_codigos_y_conexiones/02_arquitectura_del_proyecto_final.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="18-2-6-buenas-practicas"></a>

### 18.2.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="18-2-7-errores-frecuentes"></a>

### 18.2.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="18-2-8-mini-resumen"></a>

### 18.2.8. Mini resumen

- **Qué es:** Arquitectura del proyecto final.
- **Idea central:** El ejecutable se divide en biblioteca de dominio, aplicación y tests.
- **Recordatorio:** robot_core library.
- **Recordatorio:** app executable.
- **Recordatorio:** tests.
- **Recordatorio:** CMake targets.

<a id="18-2-9-conexiones-con-otros-apartados"></a>

### 18.2.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [18.1. Proyecto final: simulador de robot 2D en C++ puro](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-proyecto-final-simulador-de-robot-2d-en-cpp-puro) | Es el concepto anterior y aporta el contexto inmediato para **Arquitectura del proyecto final**. |
| [18.3. Modelo cinemático mínimo como caso de uso](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-3-modelo-cinematico-minimo-como-caso-de-uso) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="18-2-10-posibles-relaciones-con-otras-disciplinas"></a>

### 18.2.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="18-2-11-siguiente-lectura-recomendada"></a>

### 18.2.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [18.3. Modelo cinemático mínimo como caso de uso](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-3-modelo-cinematico-minimo-como-caso-de-uso)

---

<a id="18-3-modelo-cinematico-minimo-como-caso-de-uso"></a>

## 18.3. Modelo cinemático mínimo como caso de uso

> **Nivel orientativo:** 🟢 → 🔴 Integrador

El objetivo no es enseñar robótica, sino disponer de un problema con estado observable. La actualización usa ecuaciones sencillas y permite ver cómo una interfaz C++ representa datos y comportamiento.

<a id="18-3-1-idea-intuitiva-y-objetivo"></a>

### 18.3.1. Idea intuitiva y objetivo

El objetivo no es enseñar robótica, sino disponer de un problema con estado observable. La actualización usa ecuaciones sencillas y permite ver cómo una interfaz C++ representa datos y comportamiento.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="18-3-2-conceptos-fundamentales"></a>

### 18.3.2. Conceptos fundamentales

- **estado.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **comando.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **delta_t.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **integración discreta.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="18-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 18.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="18-3-4-representacion-matematica"></a>

### 18.3.4. Representación matemática

La notación se incluye únicamente para describir el estado utilizado por el ejemplo; la teoría matemática se desarrolla en las wikis correspondientes.

```math
\mathbf{x} =
\begin{bmatrix}
x \\
y \\
\theta
\end{bmatrix},
\qquad
\mathbf{u} =
\begin{bmatrix}
v \\
\omega
\end{bmatrix}
```

La actualización discreta empleada por la demo será:

```math
x_{k+1}=x_k+v\cos(\theta_k)\Delta t

y_{k+1}=y_k+v\sin(\theta_k)\Delta t

\theta_{k+1}=\theta_k+\omega\Delta t
```

<a id="18-3-5-ejemplo-minimo"></a>

### 18.3.5. Ejemplo mínimo

```cpp
pose.x += cmd.v * std::cos(pose.theta) * dt;
pose.y += cmd.v * std::sin(pose.theta) * dt;
pose.theta += cmd.omega * dt;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="18-3-6-codigo-ejemplo-previsto"></a>

### 18.3.6. Código ejemplo previsto

**Ruta prevista:** `C++/18_proyecto_integrador_mapa_de_codigos_y_conexiones/03_modelo_cinematico_minimo_como_caso_de_uso.cpp`

El código completo deberá aislar **Modelo cinemático mínimo como caso de uso** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="18-3-7-buenas-practicas"></a>

### 18.3.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="18-3-8-errores-frecuentes"></a>

### 18.3.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="18-3-9-mini-resumen"></a>

### 18.3.9. Mini resumen

- **Qué es:** Modelo cinemático mínimo como caso de uso.
- **Idea central:** El objetivo no es enseñar robótica, sino disponer de un problema con estado observable.
- **Recordatorio:** estado.
- **Recordatorio:** comando.
- **Recordatorio:** delta_t.
- **Recordatorio:** integración discreta.

<a id="18-3-10-conexiones-con-otros-apartados"></a>

### 18.3.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [18.2. Arquitectura del proyecto final](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-arquitectura-del-proyecto-final) | Es el concepto anterior y aporta el contexto inmediato para **Modelo cinemático mínimo como caso de uso**. |
| [18.4. Mapa de códigos previstos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-mapa-de-codigos-previstos) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="18-3-11-posibles-relaciones-con-otras-disciplinas"></a>

### 18.3.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="18-3-12-siguiente-lectura-recomendada"></a>

### 18.3.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [18.4. Mapa de códigos previstos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-mapa-de-codigos-previstos)

---

<a id="18-4-mapa-de-codigos-previstos"></a>

## 18.4. Mapa de códigos previstos

> **Nivel orientativo:** 🟢 → 🔴 Integrador

Cada subapartado importante de esta wiki tiene una ruta de código prevista bajo C++/NN_nombre/. Cuando se creen los códigos, esta sección se convertirá en una tabla de enlaces reales y verificables.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N18_4["18.4. Mapa de códigos previstos"]
    N18_4 --> N18_4_1["18.4.1. Idea intuitiva y objetivo"]
    N18_4_1 --> N18_4_2["18.4.2. Conceptos fundamentales"]
    N18_4_2 --> N18_4_3["18.4.3. Cómo interpretar este concepto en C++"]
    N18_4_3 --> N18_4_4["18.4.4. Código ejemplo previsto"]
    N18_4_4 --> N18_4_5["18.4.5. Buenas prácticas"]
    N18_4_5 --> N18_4_6["18.4.6. Errores frecuentes"]
    N18_4_6 --> N18_4_7["18.4.7. Mini resumen"]
    N18_4_7 --> N18_4_8["18.4.8. Conexiones con otros apartados"]
    N18_4_8 --> N18_4_9["18.4.9. Posibles relaciones con otras disciplinas"]
    N18_4_9 --> N18_4_10["18.4.10. Siguiente lectura recomendada"]
    click N18_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-mapa-de-codigos-previstos"
    click N18_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-1-idea-intuitiva-y-objetivo"
    click N18_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-2-conceptos-fundamentales"
    click N18_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-3-como-interpretar-este-concepto-en-cpp"
    click N18_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-4-codigo-ejemplo-previsto"
    click N18_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-5-buenas-practicas"
    click N18_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-6-errores-frecuentes"
    click N18_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-7-mini-resumen"
    click N18_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-8-conexiones-con-otros-apartados"
    click N18_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-9-posibles-relaciones-con-otras-disciplinas"
    click N18_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-10-siguiente-lectura-recomendada"
```

<a id="18-4-1-idea-intuitiva-y-objetivo"></a>

### 18.4.1. Idea intuitiva y objetivo

Cada subapartado importante de esta wiki tiene una ruta de código prevista bajo C++/NN_nombre/. Cuando se creen los códigos, esta sección se convertirá en una tabla de enlaces reales y verificables.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="18-4-2-conceptos-fundamentales"></a>

### 18.4.2. Conceptos fundamentales

- **numeración por apartado.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **cpp/hpp/CMakeLists según necesidad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **assets con numeración equivalente.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **utils solo si aportan soporte.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="18-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 18.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="18-4-4-codigo-ejemplo-previsto"></a>

### 18.4.4. Código ejemplo previsto

**Ruta prevista:** `C++/18_proyecto_integrador_mapa_de_codigos_y_conexiones/04_mapa_de_codigos_previstos.cpp`

El código completo deberá aislar **Mapa de códigos previstos** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="18-4-5-buenas-practicas"></a>

### 18.4.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="18-4-6-errores-frecuentes"></a>

### 18.4.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="18-4-7-mini-resumen"></a>

### 18.4.7. Mini resumen

- **Qué es:** Mapa de códigos previstos.
- **Idea central:** Cada subapartado importante de esta wiki tiene una ruta de código prevista bajo C++/NN_nombre/.
- **Recordatorio:** numeración por apartado.
- **Recordatorio:** cpp/hpp/CMakeLists según necesidad.
- **Recordatorio:** assets con numeración equivalente.
- **Recordatorio:** utils solo si aportan soporte.

<a id="18-4-8-conexiones-con-otros-apartados"></a>

### 18.4.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [18.3. Modelo cinemático mínimo como caso de uso](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-3-modelo-cinematico-minimo-como-caso-de-uso) | Es el concepto anterior y aporta el contexto inmediato para **Mapa de códigos previstos**. |
| [18.5. Mapa de imágenes y vídeos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-mapa-de-imagenes-y-videos) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="18-4-9-posibles-relaciones-con-otras-disciplinas"></a>

### 18.4.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="18-4-10-siguiente-lectura-recomendada"></a>

### 18.4.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [18.5. Mapa de imágenes y vídeos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-mapa-de-imagenes-y-videos)

---

<a id="18-5-mapa-de-imagenes-y-videos"></a>

## 18.5. Mapa de imágenes y vídeos

> **Nivel orientativo:** 🟢 → 🔴 Integrador

Los recursos multimedia se producirán cuando exista el código que deben demostrar. No se fuerza un vídeo en conceptos estáticos; se priorizan punteros/memoria, compilación, move, ranges, sanitizers, CMake y proyecto final.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N18_5["18.5. Mapa de imágenes y vídeos"]
    N18_5 --> N18_5_1["18.5.1. Idea intuitiva y objetivo"]
    N18_5_1 --> N18_5_2["18.5.2. Conceptos fundamentales"]
    N18_5_2 --> N18_5_3["18.5.3. Cómo interpretar este concepto en C++"]
    N18_5_3 --> N18_5_4["18.5.4. Código ejemplo previsto"]
    N18_5_4 --> N18_5_5["18.5.5. Buenas prácticas"]
    N18_5_5 --> N18_5_6["18.5.6. Errores frecuentes"]
    N18_5_6 --> N18_5_7["18.5.7. Mini resumen"]
    N18_5_7 --> N18_5_8["18.5.8. Conexiones con otros apartados"]
    N18_5_8 --> N18_5_9["18.5.9. Posibles relaciones con otras disciplinas"]
    N18_5_9 --> N18_5_10["18.5.10. Siguiente lectura recomendada"]
    click N18_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-mapa-de-imagenes-y-videos"
    click N18_5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-1-idea-intuitiva-y-objetivo"
    click N18_5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-2-conceptos-fundamentales"
    click N18_5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-3-como-interpretar-este-concepto-en-cpp"
    click N18_5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-4-codigo-ejemplo-previsto"
    click N18_5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-5-buenas-practicas"
    click N18_5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-6-errores-frecuentes"
    click N18_5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-7-mini-resumen"
    click N18_5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-8-conexiones-con-otros-apartados"
    click N18_5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-9-posibles-relaciones-con-otras-disciplinas"
    click N18_5_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-10-siguiente-lectura-recomendada"
```

<a id="18-5-1-idea-intuitiva-y-objetivo"></a>

### 18.5.1. Idea intuitiva y objetivo

Los recursos multimedia se producirán cuando exista el código que deben demostrar. No se fuerza un vídeo en conceptos estáticos; se priorizan punteros/memoria, compilación, move, ranges, sanitizers, CMake y proyecto final.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="18-5-2-conceptos-fundamentales"></a>

### 18.5.2. Conceptos fundamentales

- **capturas de terminal.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **diagramas propios.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **animaciones.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **vídeos de ejecución.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="18-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 18.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="18-5-4-codigo-ejemplo-previsto"></a>

### 18.5.4. Código ejemplo previsto

**Ruta prevista:** `C++/18_proyecto_integrador_mapa_de_codigos_y_conexiones/05_mapa_de_imagenes_y_videos.cpp`

El código completo deberá aislar **Mapa de imágenes y vídeos** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="18-5-5-buenas-practicas"></a>

### 18.5.5. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="18-5-6-errores-frecuentes"></a>

### 18.5.6. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="18-5-7-mini-resumen"></a>

### 18.5.7. Mini resumen

- **Qué es:** Mapa de imágenes y vídeos.
- **Idea central:** Los recursos multimedia se producirán cuando exista el código que deben demostrar.
- **Recordatorio:** capturas de terminal.
- **Recordatorio:** diagramas propios.
- **Recordatorio:** animaciones.
- **Recordatorio:** vídeos de ejecución.

<a id="18-5-8-conexiones-con-otros-apartados"></a>

### 18.5.8. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [18.4. Mapa de códigos previstos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-mapa-de-codigos-previstos) | Es el concepto anterior y aporta el contexto inmediato para **Mapa de imágenes y vídeos**. |
| [18.6. Conexiones con otras wikis y siguientes lecturas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-conexiones-con-otras-wikis-y-siguientes-lecturas) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="18-5-9-posibles-relaciones-con-otras-disciplinas"></a>

### 18.5.9. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="18-5-10-siguiente-lectura-recomendada"></a>

### 18.5.10. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [18.6. Conexiones con otras wikis y siguientes lecturas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-conexiones-con-otras-wikis-y-siguientes-lecturas)

---

<a id="18-6-conexiones-con-otras-wikis-y-siguientes-lecturas"></a>

## 18.6. Conexiones con otras wikis y siguientes lecturas

> **Nivel orientativo:** 🟢 → 🔴 Integrador

C++ actúa como base transversal. ROS 2 puede enlazar a clases, lambdas, smart pointers y CMake; OpenCV a objetos, contenedores y CMake; Métodos Matemáticos a Eigen y tipos numéricos; concurrencia tendrá su propio repositorio.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N18_6["18.6. Conexiones con otras wikis y siguientes lecturas"]
    N18_6 --> N18_6_1["18.6.1. Idea intuitiva y objetivo"]
    N18_6_1 --> N18_6_2["18.6.2. Conceptos fundamentales"]
    N18_6_2 --> N18_6_3["18.6.3. Cómo interpretar este concepto en C++"]
    N18_6_3 --> N18_6_4["18.6.4. Código ejemplo previsto"]
    N18_6_4 --> N18_6_5["18.6.5. Imágenes y resultado visual previstos"]
    N18_6_5 --> N18_6_6["18.6.6. Buenas prácticas"]
    N18_6_6 --> N18_6_7["18.6.7. Errores frecuentes"]
    N18_6_7 --> N18_6_8["18.6.8. Mini resumen"]
    N18_6_8 --> N18_6_9["18.6.9. Conexiones con otros apartados"]
    N18_6_9 --> N18_6_10["18.6.10. Posibles relaciones con otras disciplinas"]
    N18_6_10 --> N18_6_11["18.6.11. Siguiente lectura recomendada"]
    click N18_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-conexiones-con-otras-wikis-y-siguientes-lecturas"
    click N18_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-1-idea-intuitiva-y-objetivo"
    click N18_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-2-conceptos-fundamentales"
    click N18_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-3-como-interpretar-este-concepto-en-cpp"
    click N18_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-4-codigo-ejemplo-previsto"
    click N18_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-5-imagenes-y-resultado-visual-previstos"
    click N18_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-6-buenas-practicas"
    click N18_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-7-errores-frecuentes"
    click N18_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-8-mini-resumen"
    click N18_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-9-conexiones-con-otros-apartados"
    click N18_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-10-posibles-relaciones-con-otras-disciplinas"
    click N18_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-11-siguiente-lectura-recomendada"
```

<a id="18-6-1-idea-intuitiva-y-objetivo"></a>

### 18.6.1. Idea intuitiva y objetivo

C++ actúa como base transversal. ROS 2 puede enlazar a clases, lambdas, smart pointers y CMake; OpenCV a objetos, contenedores y CMake; Métodos Matemáticos a Eigen y tipos numéricos; concurrencia tendrá su propio repositorio.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="18-6-2-conceptos-fundamentales"></a>

### 18.6.2. Conceptos fundamentales

- **ROS2.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **OpenCV.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Métodos Matemáticos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Grafos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **Matrices de Transformación.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **futura wiki de concurrencia.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="18-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 18.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="18-6-4-codigo-ejemplo-previsto"></a>

### 18.6.4. Código ejemplo previsto

**Ruta prevista:** `C++/18_proyecto_integrador_mapa_de_codigos_y_conexiones/06_conexiones_con_otras_wikis_y_siguientes_lecturas.cpp`

El código completo deberá aislar **Conexiones con otras wikis y siguientes lecturas** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="18-6-5-imagenes-y-resultado-visual-previstos"></a>

### 18.6.5. Imágenes y resultado visual previstos

Grafo final de wikis con C++ como nodo de programación base.

**Ruta prevista:** `C++/assets/18_proyecto_integrador_mapa_de_codigos_y_conexiones/06_conexiones_con_otras_wikis_y_siguientes_lecturas.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="18-6-6-buenas-practicas"></a>

### 18.6.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="18-6-7-errores-frecuentes"></a>

### 18.6.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="18-6-8-mini-resumen"></a>

### 18.6.8. Mini resumen

- **Qué es:** Conexiones con otras wikis y siguientes lecturas.
- **Idea central:** C++ actúa como base transversal.
- **Recordatorio:** ROS2.
- **Recordatorio:** OpenCV.
- **Recordatorio:** Métodos Matemáticos.
- **Recordatorio:** Grafos.

<a id="18-6-9-conexiones-con-otros-apartados"></a>

### 18.6.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [18.5. Mapa de imágenes y vídeos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-mapa-de-imagenes-y-videos) | Es el concepto anterior y aporta el contexto inmediato para **Conexiones con otras wikis y siguientes lecturas**. |
| [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles) | Conecta este concepto con **Compiladores, CMake y estructura de proyectos**, donde la misma base se utiliza desde otra perspectiva. |

<a id="18-6-10-posibles-relaciones-con-otras-disciplinas"></a>

### 18.6.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) | Los algoritmos de grafos se implementan usando contenedores, funciones, clases y herramientas de C++. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="18-6-11-siguiente-lectura-recomendada"></a>

### 18.6.11. Siguiente lectura recomendada

Este subapartado cierra el temario principal de la hoja.

---

## 🧠 Qué deberías saber después del apartado 18

- [ ] Puedo explicar **18.1. Proyecto final: simulador de robot 2D en C++ puro** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **18.2. Arquitectura del proyecto final** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **18.3. Modelo cinemático mínimo como caso de uso** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **18.4. Mapa de códigos previstos** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **18.5. Mapa de imágenes y vídeos** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **18.6. Conexiones con otras wikis y siguientes lecturas** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#18-proyecto-integrador-mapa-de-codigos-y-conexiones)
---

## ⬅️ Volver a las páginas anteriores

- [Volver a C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- [Volver a C++ (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2))
- [Volver a C++ (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3))
- [Volver a C++ (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4))
- [Volver a C++ (5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5))
- [Volver a C++ (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6))
- [Volver a C++ (7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7))
- [Volver a C++ (8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8))
- [Volver a C++ (9)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9))

[⬆️ Volver al índice de esta página](#indice-pagina-10)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
