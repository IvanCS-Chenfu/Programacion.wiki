<a id="inicio-python-9"></a>

# Python (9)

> Continuación de la hoja **Python**. Esta página contiene los apartados **14 a 15** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- [Volver a Python-(2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2))
- [Volver a Python-(3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3))
- [Volver a Python-(4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))
- [Volver a Python-(5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5))
- [Volver a Python-(6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6))
- [Volver a Python-(7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))
- [Volver a Python-(8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8))

---

<a id="indice-python-9"></a>

## 📑 Índice de esta página

14. **Modelo de ejecución avanzado, memoria y rendimiento**
   - [14.1. Vida de objetos, referencias y recolección en CPython](#14-1-vida-de-objetos-referencias-y-recoleccion-en-cpython)
   - [14.2. __del__ y finalización: por qué usarla con cautela](#14-2-del-y-finalizacion-por-que-usarla-con-cautela)
   - [14.3. weakref y cachés que no poseen objetos](#14-3-weakref-y-caches-que-no-poseen-objetos)
   - [14.4. Medición de microcódigo con timeit](#14-4-medicion-de-microcodigo-con-timeit)
   - [14.5. Perfilado con cProfile](#14-5-perfilado-con-cprofile)
   - [14.6. Memoria con tracemalloc](#14-6-memoria-con-tracemalloc)
   - [14.7. Complejidad algorítmica antes que microoptimización](#14-7-complejidad-algoritmica-antes-que-microoptimizacion)
   - [14.8. Interoperabilidad con C y C++: visión general](#14-8-interoperabilidad-con-c-y-cpp-vision-general)
   - [14.9. Cuándo no profundizar más: internals, bytecode y metaprogramación](#14-9-cuando-no-profundizar-mas-internals-bytecode-y-metaprogramacion)
15. **Resumen, códigos y conexiones**
   - [15.1. Ruta de aprendizaje y conceptos que deben quedar dominados](#15-1-ruta-de-aprendizaje-y-conceptos-que-deben-quedar-dominados)
   - [15.2. Estrategia para los códigos explicativos futuros](#15-2-estrategia-para-los-codigos-explicativos-futuros)
   - [15.3. Errores recurrentes que conviene reconocer](#15-3-errores-recurrentes-que-conviene-reconocer)
   - [15.4. Conexiones con la hoja de C++](#15-4-conexiones-con-la-hoja-de-cpp)
   - [15.5. Conexiones con futuras wikis especializadas](#15-5-conexiones-con-futuras-wikis-especializadas)
   - [15.6. Qué estudiar después](#15-6-que-estudiar-despues)

---

<a id="14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento"></a>

# 14. Modelo de ejecución avanzado, memoria y rendimiento

Este bloque cierra la parte avanzada del lenguaje con detalles suficientes para diagnosticar comportamiento y rendimiento sin convertir la hoja en documentación interna de CPython. Se revisan gestión de memoria, recolector de ciclos, `weakref`, cachés, profiling, `timeit`, `tracemalloc`, complejidad y extensiones C/C++. Se distingue cuidadosamente qué ideas pertenecen a Python y cuáles son detalles de CPython.

## Bibliografía y enlaces de interés

- [Data model](https://docs.python.org/3.14/reference/datamodel.html)
- [gc](https://docs.python.org/3.14/library/gc.html)
- [weakref](https://docs.python.org/3.14/library/weakref.html)
- [timeit](https://docs.python.org/3.14/library/timeit.html)
- [profile/cProfile](https://docs.python.org/3.14/library/profile.html)
- [tracemalloc](https://docs.python.org/3.14/library/tracemalloc.html)
- [Extending and Embedding](https://docs.python.org/3.14/extending/index.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["14. Modelo de ejecución avanzado, memoria<br/>y rendimiento"]
    P --> S
    S --> A1["14.1. Vida de objetos, referencias y<br/>recolección en CPython"]
    S --> A2["14.2. __del__ y finalización: por qué<br/>usarla con cautela"]
    S --> A3["14.3. weakref y cachés que no poseen<br/>objetos"]
    S --> A4["14.4. Medición de microcódigo con<br/>timeit"]
    S --> A5["14.5. Perfilado con cProfile"]
    S --> A6["14.6. Memoria con tracemalloc"]
    S --> A7["14.7. Complejidad algorítmica antes<br/>que microoptimización"]
    S --> A8["14.8. Interoperabilidad con C y C++:<br/>visión general"]
    S --> A9["14.9. Cuándo no profundizar más:<br/>internals, bytecode y metaprogramación"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class P root;
    class S section;
    class A1 item;
    class A2 item;
    class A3 item;
    class A4 item;
    class A5 item;
    class A6 item;
    class A7 item;
    class A8 item;
    class A9 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir al apartado 14"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-1-vida-de-objetos-referencias-y-recoleccion-en-cpython" "Ir a 14.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-2-del-y-finalizacion-por-que-usarla-con-cautela" "Ir a 14.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-3-weakref-y-caches-que-no-poseen-objetos" "Ir a 14.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-4-medicion-de-microcodigo-con-timeit" "Ir a 14.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-5-perfilado-con-cprofile" "Ir a 14.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-6-memoria-con-tracemalloc" "Ir a 14.6"
    click A7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-7-complejidad-algoritmica-antes-que-microoptimizacion" "Ir a 14.7"
    click A8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-8-interoperabilidad-con-c-y-cpp-vision-general" "Ir a 14.8"
    click A9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-9-cuando-no-profundizar-mas-internals-bytecode-y-metaprogramacion" "Ir a 14.9"
```

---

<a id="14-1-vida-de-objetos-referencias-y-recoleccion-en-cpython"></a>

## 14.1. Vida de objetos, referencias y recolección en CPython

> Python define semántica de objetos; CPython utiliza mecanismos concretos como conteo de referencias y recolector de ciclos.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["14. Modelo de ejecución avanzado, memoria y rendimiento"] --> A["14.1. Vida de objetos, referencias y recolección en CPython"]
    A --> C1["reference count"]
    A --> C2["garbage collection"]
    A --> C3["cycle"]
    A --> C4["CPython"]
    A --> C5["lifetime"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-1-vida-de-objetos-referencias-y-recoleccion-en-cpython" "Ir a 14.1"
```

---

### 14.1.1. Objetivo e idea principal

Cuando un objeto deja de ser alcanzable, su memoria puede recuperarse. En CPython el conteo de referencias suele liberar muchos objetos de forma inmediata y un recolector adicional detecta ciclos. Otras implementaciones pueden gestionar memoria de otra forma.

No se debe escribir lógica portable dependiendo de que un destructor ocurra exactamente al perder la última referencia. Para recursos externos se utiliza `with` y cierre explícito, no el recolector como mecanismo de gestión.

### 14.1.2. Ejemplo mínimo

```python
import gc

print(gc.isenabled())

class Nodo:
    pass

a = Nodo()
b = Nodo()
a.otro = b
b.otro = a

del a, b
# El recolector de ciclos puede recuperar el ciclo no alcanzable.
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 14.1.3. Código explicativo previsto

`14_01_vida_de_objetos_referencias_y_recoleccion_en_cpython.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Vida de objetos, referencias y recolección en CPython** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 14.1.4. Ideas importantes

- **reference count** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **garbage collection** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cycle** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **CPython** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **lifetime** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python define semántica de objetos; CPython utiliza mecanismos concretos como conteo de referencias y recolector de ciclos.

### 14.1.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Confundir garbage collection con gestión de archivos/sockets. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Depender de destrucción inmediata como regla del lenguaje. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Forzar `gc.collect()` como solución habitual de rendimiento. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 14.1.6. Ejercicio propuesto

Construye un ciclo simple de dos objetos, elimina referencias externas y explica por qué el conteo simple no basta.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 14.1.7. Mini resumen

Python define semántica de objetos; CPython utiliza mecanismos concretos como conteo de referencias y recolector de ciclos. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 14.1.8. Conexiones con otros apartados

- [14.2. __del__ y finalización: por qué usarla con cautela](#14-2-del-y-finalizacion-por-que-usarla-con-cautela): siguiente paso dentro del mismo bloque.

---
<a id="14-2-del-y-finalizacion-por-que-usarla-con-cautela"></a>

## 14.2. __del__ y finalización: por qué usarla con cautela

> `__del__` participa en finalización de objetos, pero no es la herramienta principal para liberar recursos deterministas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["14. Modelo de ejecución avanzado, memoria y rendimiento"] --> A["14.2. __del__ y finalización: por qué usarla con cautela"]
    A --> C1["__del__"]
    A --> C2["finalizer"]
    A --> C3["resource"]
    A --> C4["cycle"]
    A --> C5["shutdown"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-2-del-y-finalizacion-por-que-usarla-con-cautela" "Ir a 14.2"
```

---

### 14.2.1. Objetivo e idea principal

Los finalizadores complican el razonamiento sobre orden de destrucción, errores durante shutdown y ciclos. Para recursos que deben cerrarse a tiempo, un context manager es más explícito. `weakref.finalize` puede ofrecer un mecanismo más manejable en ciertos casos.

El objetivo de conocer `__del__` es poder leer código y entender sus riesgos, no incorporarlo por defecto a cada clase que abre algo.

### 14.2.2. Ejemplo mínimo

```python
class Ejemplo:
    def __del__(self):
        # Evitar depender de este método para lógica crítica.
        pass
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 14.2.3. Código explicativo previsto

`14_02_del_y_finalizacion_por_que_usarla_con_cautela.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **__del__ y finalización: por qué usarla con cautela** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 14.2.4. Ideas importantes

- **__del__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **finalizer** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **resource** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cycle** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **shutdown** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `__del__` participa en finalización de objetos, pero no es la herramienta principal para liberar recursos deterministas.

### 14.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Cerrar archivos únicamente en `__del__`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Depender del orden de finalización global. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Realizar lógica compleja que puede fallar dentro de un finalizador. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 14.2.6. Ejercicio propuesto

Reescribe conceptualmente una clase que usa `__del__` para cerrar un archivo como context manager.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 14.2.7. Mini resumen

`__del__` participa en finalización de objetos, pero no es la herramienta principal para liberar recursos deterministas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 14.2.8. Conexiones con otros apartados

- [14.1. Vida de objetos, referencias y recolección en CPython](#14-1-vida-de-objetos-referencias-y-recoleccion-en-cpython): concepto anterior dentro del mismo bloque.
- [14.3. weakref y cachés que no poseen objetos](#14-3-weakref-y-caches-que-no-poseen-objetos): siguiente paso dentro del mismo bloque.

---
<a id="14-3-weakref-y-caches-que-no-poseen-objetos"></a>

## 14.3. weakref y cachés que no poseen objetos

> Una referencia débil observa un objeto sin impedir que sea recolectado.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["14. Modelo de ejecución avanzado, memoria y rendimiento"] --> A["14.3. weakref y cachés que no poseen objetos"]
    A --> C1["weakref"]
    A --> C2["WeakValueDictionary"]
    A --> C3["cache"]
    A --> C4["ownership"]
    A --> C5["lifetime"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-3-weakref-y-caches-que-no-poseen-objetos" "Ir a 14.3"
```

---

### 14.3.1. Objetivo e idea principal

Las referencias débiles aparecen en cachés, registros y estructuras donde mantener una referencia no debería prolongar artificialmente la vida del objeto. `WeakValueDictionary` elimina entradas cuando el valor deja de tener referencias fuertes.

No todos los objetos soportan referencias débiles y la semántica añade complejidad. Para la mayoría de código de aplicación no son necesarias.

### 14.3.2. Ejemplo mínimo

```python
import weakref

class Sensor:
    pass

sensor = Sensor()
ref = weakref.ref(sensor)
print(ref() is sensor)
del sensor
print(ref())  # normalmente None en CPython tras liberar el objeto
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 14.3.3. Código explicativo previsto

`14_03_weakref_y_caches_que_no_poseen_objetos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **weakref y cachés que no poseen objetos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 14.3.4. Ideas importantes

- **weakref** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **WeakValueDictionary** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cache** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **ownership** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **lifetime** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una referencia débil observa un objeto sin impedir que sea recolectado.

### 14.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar weakref como sustituto de definir ownership. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Acceder a `ref()` dos veces suponiendo que el objeto seguirá vivo entre ambas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Añadir complejidad sin una necesidad de ciclo/caché real. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 14.3.6. Ejercicio propuesto

Describe un caso donde una caché no debería mantener vivos objetos únicamente por estar cacheados.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 14.3.7. Mini resumen

Una referencia débil observa un objeto sin impedir que sea recolectado. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 14.3.8. Conexiones con otros apartados

- [14.2. __del__ y finalización: por qué usarla con cautela](#14-2-del-y-finalizacion-por-que-usarla-con-cautela): concepto anterior dentro del mismo bloque.
- [14.4. Medición de microcódigo con timeit](#14-4-medicion-de-microcodigo-con-timeit): siguiente paso dentro del mismo bloque.

---
<a id="14-4-medicion-de-microcodigo-con-timeit"></a>

## 14.4. Medición de microcódigo con timeit

> `timeit` repite fragmentos y reduce errores comunes al medir operaciones muy pequeñas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["14. Modelo de ejecución avanzado, memoria y rendimiento"] --> A["14.4. Medición de microcódigo con timeit"]
    A --> C1["timeit"]
    A --> C2["benchmark"]
    A --> C3["repeat"]
    A --> C4["microbenchmark"]
    A --> C5["noise"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-4-medicion-de-microcodigo-con-timeit" "Ir a 14.4"
```

---

### 14.4.1. Objetivo e idea principal

Un microbenchmark responde una pregunta pequeña y controlada. No sustituye a medir la aplicación completa. Los resultados dependen de versión, hardware, carga del sistema y tamaños de datos.

Antes de optimizar una alternativa por ser unos nanosegundos más rápida, hay que comprobar que esa operación domina el tiempo real y que la diferencia sigue existiendo con datos representativos.

### 14.4.2. Ejemplo mínimo

```python
import timeit

t = timeit.timeit("sum(range(100))", number=10000)
print(t)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 14.4.3. Código explicativo previsto

`14_04_medicion_de_microcodigo_con_timeit.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Medición de microcódigo con timeit** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 14.4.4. Ideas importantes

- **timeit** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **benchmark** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **repeat** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **microbenchmark** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **noise** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `timeit` repite fragmentos y reduce errores comunes al medir operaciones muy pequeñas.

### 14.4.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar una sola ejecución con `time.time()` para microcódigo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Generalizar resultados de un tamaño diminuto. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Sacrificar claridad por una diferencia irrelevante. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 14.4.6. Ejercicio propuesto

Compara dos formas de construir una pequeña lista, repite mediciones y explica por qué no basta una sola cifra.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 14.4.7. Mini resumen

`timeit` repite fragmentos y reduce errores comunes al medir operaciones muy pequeñas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 14.4.8. Conexiones con otros apartados

- [14.3. weakref y cachés que no poseen objetos](#14-3-weakref-y-caches-que-no-poseen-objetos): concepto anterior dentro del mismo bloque.
- [14.5. Perfilado con cProfile](#14-5-perfilado-con-cprofile): siguiente paso dentro del mismo bloque.

---
<a id="14-5-perfilado-con-cprofile"></a>

## 14.5. Perfilado con cProfile

> Un profiler identifica dónde se consume tiempo antes de decidir qué optimizar.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["14. Modelo de ejecución avanzado, memoria y rendimiento"] --> A["14.5. Perfilado con cProfile"]
    A --> C1["cProfile"]
    A --> C2["profile"]
    A --> C3["cumulative time"]
    A --> C4["call count"]
    A --> C5["hotspot"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-5-perfilado-con-cprofile" "Ir a 14.5"
```

---

### 14.5.1. Objetivo e idea principal

`cProfile` mide llamadas a funciones y tiempos acumulados. El tiempo **cumulative** ayuda a encontrar funciones cuyo coste incluye sus llamadas internas. Un perfil debe tomarse sobre una carga representativa, no sobre un ejemplo que no reproduce el problema.

El profiling añade overhead y no proporciona automáticamente la causa algorítmica; orienta la investigación.

### 14.5.2. Ejemplo mínimo

```bash
# Terminal conceptual:
# python -m cProfile -s cumulative programa.py

# Desde código también puede usarse cProfile.run(...).
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 14.5.3. Código explicativo previsto

`14_05_perfilado_con_cprofile.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Perfilado con cProfile** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 14.5.4. Ideas importantes

- **cProfile** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **profile** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cumulative time** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **call count** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **hotspot** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un profiler identifica dónde se consume tiempo antes de decidir qué optimizar.

### 14.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Optimizar sin perfilar. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Interpretar la función con más llamadas como la más lenta automáticamente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Perfilar una entrada no representativa. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 14.5.6. Ejercicio propuesto

Diseña una entrada reproducible para perfilar un programa y escribe qué métricas mirarías primero.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 14.5.7. Mini resumen

Un profiler identifica dónde se consume tiempo antes de decidir qué optimizar. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 14.5.8. Conexiones con otros apartados

- [14.4. Medición de microcódigo con timeit](#14-4-medicion-de-microcodigo-con-timeit): concepto anterior dentro del mismo bloque.
- [14.6. Memoria con tracemalloc](#14-6-memoria-con-tracemalloc): siguiente paso dentro del mismo bloque.

---
<a id="14-6-memoria-con-tracemalloc"></a>

## 14.6. Memoria con tracemalloc

> `tracemalloc` rastrea asignaciones Python y ayuda a comparar snapshots para localizar crecimiento.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["14. Modelo de ejecución avanzado, memoria y rendimiento"] --> A["14.6. Memoria con tracemalloc"]
    A --> C1["tracemalloc"]
    A --> C2["snapshot"]
    A --> C3["allocation"]
    A --> C4["memory leak"]
    A --> C5["traceback"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-6-memoria-con-tracemalloc" "Ir a 14.6"
```

---

### 14.6.1. Objetivo e idea principal

`tracemalloc.start()` habilita el rastreo y los snapshots pueden compararse por línea o traceback. Es útil cuando el proceso crece y se sospechan objetos Python retenidos. No toda memoria nativa de librerías externas se refleja de la misma forma.

Un “leak” en Python a menudo significa que el programa conserva referencias a objetos que ya no necesita; el recolector no puede liberar objetos que siguen siendo alcanzables.

### 14.6.2. Ejemplo mínimo

```python
import tracemalloc

tracemalloc.start()
datos = [str(i) for i in range(10000)]
snapshot = tracemalloc.take_snapshot()
for stat in snapshot.statistics("lineno")[:3]:
    print(stat)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 14.6.3. Código explicativo previsto

`14_06_memoria_con_tracemalloc.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Memoria con tracemalloc** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 14.6.4. Ideas importantes

- **tracemalloc** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **snapshot** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **allocation** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **memory leak** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **traceback** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `tracemalloc` rastrea asignaciones Python y ayuda a comparar snapshots para localizar crecimiento.

### 14.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Llamar leak a cualquier consumo alto. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Olvidar memoria nativa de extensiones. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Medir sin establecer una línea base comparable. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 14.6.6. Ejercicio propuesto

Compara snapshots antes y después de construir una estructura grande y localiza la línea principal de asignación.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 14.6.7. Mini resumen

`tracemalloc` rastrea asignaciones Python y ayuda a comparar snapshots para localizar crecimiento. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 14.6.8. Conexiones con otros apartados

- [14.5. Perfilado con cProfile](#14-5-perfilado-con-cprofile): concepto anterior dentro del mismo bloque.
- [14.7. Complejidad algorítmica antes que microoptimización](#14-7-complejidad-algoritmica-antes-que-microoptimizacion): siguiente paso dentro del mismo bloque.

---
<a id="14-7-complejidad-algoritmica-antes-que-microoptimizacion"></a>

## 14.7. Complejidad algorítmica antes que microoptimización

> Cambiar el algoritmo o estructura de datos suele superar cualquier truco de sintaxis.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["14. Modelo de ejecución avanzado, memoria y rendimiento"] --> A["14.7. Complejidad algorítmica antes que microoptimización"]
    A --> C1["Big-O"]
    A --> C2["algorithm"]
    A --> C3["data structure"]
    A --> C4["scaling"]
    A --> C5["profiling"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-7-complejidad-algoritmica-antes-que-microoptimizacion" "Ir a 14.7"
```

---

### 14.7.1. Objetivo e idea principal

Una búsqueda repetida en lista puede convertir un algoritmo en cuadrático; cambiar a set puede reducir drásticamente el crecimiento. Del mismo modo, recalcular trabajo idéntico puede solucionarse con memoización o reestructuración antes de pensar en optimizaciones de bajo nivel.

La optimización debe preservar corrección, medir antes/después y documentar trade-offs. Para cálculos numéricos, NumPy suele ofrecer una vía más clara que bucles Python manualmente afinados.

### 14.7.2. Ejemplo mínimo

```python
def comunes_lento(a, b):
    return [x for x in a if x in b]


def comunes_con_set(a, b):
    b_set = set(b)
    return [x for x in a if x in b_set]
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 14.7.3. Código explicativo previsto

`14_07_complejidad_algoritmica_antes_que_microoptimizacion.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Complejidad algorítmica antes que microoptimización** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 14.7.4. Ideas importantes

- **Big-O** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **algorithm** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **data structure** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **scaling** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **profiling** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Cambiar el algoritmo o estructura de datos suele superar cualquier truco de sintaxis.

### 14.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Optimizar constantes cuando el algoritmo escala mal. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Construir un set si solo se hará una consulta sobre tres elementos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Olvidar el coste de preparar estructuras auxiliares. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 14.7.6. Ejercicio propuesto

Analiza la complejidad de dos implementaciones de pertenencia repetida y determina a partir de qué patrón de uso compensa construir un set.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 14.7.7. Mini resumen

Cambiar el algoritmo o estructura de datos suele superar cualquier truco de sintaxis. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 14.7.8. Conexiones con otros apartados

- [14.6. Memoria con tracemalloc](#14-6-memoria-con-tracemalloc): concepto anterior dentro del mismo bloque.
- [14.8. Interoperabilidad con C y C++: visión general](#14-8-interoperabilidad-con-c-y-cpp-vision-general): siguiente paso dentro del mismo bloque.

---
<a id="14-8-interoperabilidad-con-c-y-cpp-vision-general"></a>

## 14.8. Interoperabilidad con C y C++: visión general

> Python puede llamar código nativo y muchas librerías científicas delegan trabajo pesado a implementaciones compiladas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["14. Modelo de ejecución avanzado, memoria y rendimiento"] --> A["14.8. Interoperabilidad con C y C++: visión general"]
    A --> C1["C API"]
    A --> C2["extension"]
    A --> C3["binding"]
    A --> C4["pybind11"]
    A --> C5["native library"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-8-interoperabilidad-con-c-y-cpp-vision-general" "Ir a 14.8"
```

---

### 14.8.1. Objetivo e idea principal

La documentación oficial describe la C API y la extensión/embedding del intérprete. En proyectos modernos también aparecen herramientas como pybind11, Cython o FFI. Este bloque solo explica la arquitectura: Python puede ofrecer una interfaz de alto nivel y delegar kernels o bibliotecas existentes a código nativo.

La frontera exige pensar en conversión de datos, ownership, errores y coste de cruzar la interfaz. No se debe reescribir en C++ una función solo por intuición: primero se mide.

### 14.8.2. Ejemplo mínimo

```python
# Desde Python, una extensión nativa puede verse como un módulo normal:
# import mi_extension
# resultado = mi_extension.calcular(datos)

# Los detalles de compilación/bindings se estudiarían en un tema específico.
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 14.8.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [C++ como lenguaje compilado y bibliotecas nativas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 14.8.4. Código explicativo previsto

`14_08_interoperabilidad_con_c_y_cpp_vision_general.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Interoperabilidad con C y C++: visión general** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 14.8.5. Ideas importantes

- **C API** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **extension** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **binding** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **pybind11** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **native library** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python puede llamar código nativo y muchas librerías científicas delegan trabajo pesado a implementaciones compiladas.

### 14.8.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Reescribir prematuramente en C++. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Cruzar la frontera Python/C++ elemento a elemento en bucles muy finos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No definir ownership de buffers. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 14.8.7. Ejercicio propuesto

Dibuja una arquitectura con Python como orquestación y una biblioteca C++ como núcleo numérico; identifica datos que cruzan la frontera.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 14.8.8. Mini resumen

Python puede llamar código nativo y muchas librerías científicas delegan trabajo pesado a implementaciones compiladas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 14.8.9. Conexiones con otros apartados

- [14.7. Complejidad algorítmica antes que microoptimización](#14-7-complejidad-algoritmica-antes-que-microoptimizacion): concepto anterior dentro del mismo bloque.
- [14.9. Cuándo no profundizar más: internals, bytecode y metaprogramación](#14-9-cuando-no-profundizar-mas-internals-bytecode-y-metaprogramacion): siguiente paso dentro del mismo bloque.
- [C++ como lenguaje compilado y bibliotecas nativas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="14-9-cuando-no-profundizar-mas-internals-bytecode-y-metaprogramacion"></a>

## 14.9. Cuándo no profundizar más: internals, bytecode y metaprogramación

> Conocer que existen dis, AST, import hooks y metaprogramación ayuda a leer herramientas, pero no son prerequisito para escribir buen Python.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["14. Modelo de ejecución avanzado, memoria y rendimiento"] --> A["14.9. Cuándo no profundizar más: internals, bytecode y metaprogramación"]
    A --> C1["dis"]
    A --> C2["AST"]
    A --> C3["bytecode"]
    A --> C4["import hooks"]
    A --> C5["internals"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-9-cuando-no-profundizar-mas-internals-bytecode-y-metaprogramacion" "Ir a 14.9"
```

---

### 14.9.1. Objetivo e idea principal

El módulo `dis` permite inspeccionar bytecode y `ast` el árbol sintáctico. Son útiles para aprendizaje, linters, transformadores o investigación. Optimizar manualmente a partir de bytecode de una versión concreta suele producir conocimiento frágil porque los detalles cambian.

La hoja nombra estas herramientas como puerta de entrada. Si un proyecto futuro necesita construir analizadores, import hooks o metaprogramación avanzada, merece una hoja especializada.

### 14.9.2. Ejemplo mínimo

```python
import dis

def cuadrado(x):
    return x * x

# dis.dis(cuadrado)  # salida dependiente de versión de CPython
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 14.9.3. Alcance avanzado

Metaclases avanzadas, AST transforms, import hooks e internals profundos se nombran pero quedan fuera del desarrollo principal.

### 14.9.4. Código explicativo previsto

`14_09_cuando_no_profundizar_mas_internals_bytecode_y_metap.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Cuándo no profundizar más: internals, bytecode y metaprogramación** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 14.9.5. Ideas importantes

- **dis** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **AST** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **bytecode** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **import hooks** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **internals** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Conocer que existen dis, AST, import hooks y metaprogramación ayuda a leer herramientas, pero no son prerequisito para escribir buen Python.

### 14.9.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Tratar bytecode como especificación estable del lenguaje. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Optimizar para detalles de una versión sin medir. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Aprender internals antes de dominar diseño y pruebas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 14.9.7. Ejercicio propuesto

Inspecciona una función pequeña con `dis` solo para observar que existe bytecode; no intentes memorizar opcodes.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 14.9.8. Mini resumen

Conocer que existen dis, AST, import hooks y metaprogramación ayuda a leer herramientas, pero no son prerequisito para escribir buen Python. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 14.9.9. Conexiones con otros apartados

- [14.8. Interoperabilidad con C y C++: visión general](#14-8-interoperabilidad-con-c-y-cpp-vision-general): concepto anterior dentro del mismo bloque.

---

<a id="15-resumen-codigos-y-conexiones"></a>

# 15. Resumen, códigos y conexiones

La última sección funciona como mapa de repaso y punto de unión con el resto de la wiki. No introduce un proyecto robótico ni duplica ROS 2/OpenCV/Pandas: señala cuándo esos repositorios podrán aprovechar conocimientos de Python. También deja preparada la estrategia para crear más adelante los **códigos explicativos grandes** de cada apartado sin modificar la estructura conceptual de la hoja.

## Bibliografía y enlaces de interés

- [Python documentation](https://docs.python.org/3.14/)
- [Python Packaging User Guide](https://packaging.python.org/en/latest/)
- [NumPy](https://numpy.org/doc/stable/)
- [Matplotlib](https://matplotlib.org/stable/)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["15. Resumen, códigos y conexiones"]
    P --> S
    S --> A1["15.1. Ruta de aprendizaje y conceptos<br/>que deben quedar dominados"]
    S --> A2["15.2. Estrategia para los códigos<br/>explicativos futuros"]
    S --> A3["15.3. Errores recurrentes que conviene<br/>reconocer"]
    S --> A4["15.4. Conexiones con la hoja de C++"]
    S --> A5["15.5. Conexiones con futuras wikis<br/>especializadas"]
    S --> A6["15.6. Qué estudiar después"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class P root;
    class S section;
    class A1 item;
    class A2 item;
    class A3 item;
    class A4 item;
    class A5 item;
    class A6 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-resumen-codigos-y-conexiones" "Ir al apartado 15"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-1-ruta-de-aprendizaje-y-conceptos-que-deben-quedar-dominados" "Ir a 15.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-2-estrategia-para-los-codigos-explicativos-futuros" "Ir a 15.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-3-errores-recurrentes-que-conviene-reconocer" "Ir a 15.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-4-conexiones-con-la-hoja-de-cpp" "Ir a 15.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-5-conexiones-con-futuras-wikis-especializadas" "Ir a 15.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-6-que-estudiar-despues" "Ir a 15.6"
```

---

<a id="15-1-ruta-de-aprendizaje-y-conceptos-que-deben-quedar-dominados"></a>

## 15.1. Ruta de aprendizaje y conceptos que deben quedar dominados

> El objetivo final no es recordar toda la sintaxis, sino poder diseñar, leer, probar y mantener programas Python.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["15. Resumen, códigos y conexiones"] --> A["15.1. Ruta de aprendizaje y conceptos que deben quedar dominados"]
    A --> C1["fundamentos"]
    A --> C2["objetos"]
    A --> C3["funciones"]
    A --> C4["OOP"]
    A --> C5["tooling"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-resumen-codigos-y-conexiones" "Ir a 15. Resumen, códigos y conexiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-1-ruta-de-aprendizaje-y-conceptos-que-deben-quedar-dominados" "Ir a 15.1"
```

---

### 15.1.1. Objetivo e idea principal

Al terminar deberían estar asentadas varias capas: ejecución/entornos; nombres, objetos y mutabilidad; colecciones y control; funciones y módulos; excepciones; POO; protocolos Pythonic; typing/testing; packaging; asyncio; NumPy y Matplotlib. Los detalles avanzados solo tienen sentido apoyados sobre esas bases.

Una señal de dominio es poder explicar **por qué** se elige una estructura, por qué un alias comparte estado, qué ocurre al importar un módulo, cómo aislar un error con una prueba y cómo separar cálculo de visualización.

### 15.1.2. Ejemplo mínimo

```text
Python
├── entorno y ejecución
├── objetos y tipos
├── control + colecciones
├── funciones + módulos
├── errores + archivos
├── POO + protocolos
├── typing + testing + packaging
├── asyncio
├── NumPy
└── Matplotlib
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 15.1.3. Código explicativo previsto

`15_01_ruta_de_aprendizaje_y_conceptos_que_deben_quedar_dom.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Ruta de aprendizaje y conceptos que deben quedar dominados** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 15.1.4. Ideas importantes

- **fundamentos** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **objetos** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **funciones** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **OOP** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **tooling** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: El objetivo final no es recordar toda la sintaxis, sino poder diseñar, leer, probar y mantener programas Python.

### 15.1.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Medir nivel por cantidad de sintaxis memorizada. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Saltar directamente a frameworks sin dominar objetos/funciones/imports. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ignorar testing y entornos como si no fueran Python práctico. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 15.1.6. Ejercicio propuesto

Elige cinco conceptos que antes parecían independientes y dibuja conexiones entre ellos.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 15.1.7. Mini resumen

El objetivo final no es recordar toda la sintaxis, sino poder diseñar, leer, probar y mantener programas Python. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 15.1.8. Conexiones con otros apartados

- [15.2. Estrategia para los códigos explicativos futuros](#15-2-estrategia-para-los-codigos-explicativos-futuros): siguiente paso dentro del mismo bloque.

---
<a id="15-2-estrategia-para-los-codigos-explicativos-futuros"></a>

## 15.2. Estrategia para los códigos explicativos futuros

> Los ejemplos mínimos permanecen en la wiki; los programas completos se crearán después y se enlazarán desde el concepto concreto.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["15. Resumen, códigos y conexiones"] --> A["15.2. Estrategia para los códigos explicativos futuros"]
    A --> C1["inline example"]
    A --> C2["repo code"]
    A --> C3["image"]
    A --> C4["video"]
    A --> C5["traceability"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-resumen-codigos-y-conexiones" "Ir a 15. Resumen, códigos y conexiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-2-estrategia-para-los-codigos-explicativos-futuros" "Ir a 15.2"
```

---

### 15.2.1. Objetivo e idea principal

Cada código grande deberá tener un objetivo pedagógico concreto y usar solo las ideas necesarias. Cuando un resultado sea visual, podrá producir una imagen con Matplotlib; cuando el comportamiento temporal lo justifique, se podrá añadir vídeo/GIF. No se crearán recursos por rellenar una plantilla.

La secuencia de trabajo recomendada para la siguiente fase será: elegir subapartado → definir qué debe demostrar → escribir código ejecutable → probar → decidir si necesita imagen/vídeo → enlazar desde la wiki. De esta forma el repositorio permanece alineado con la teoría.

### 15.2.2. Ejemplo mínimo

```text
# Ejemplo de futura organización (no creada todavía):
Python/
├── 01_entorno/
├── 02_objetos_tipos/
├── 03_control/
├── 04_colecciones/
└── ...
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 15.2.3. Código explicativo previsto

`15_02_estrategia_para_los_codigos_explicativos_futuros.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Estrategia para los códigos explicativos futuros** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 15.2.4. Ideas importantes

- **inline example** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **repo code** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **image** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **video** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **traceability** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Los ejemplos mínimos permanecen en la wiki; los programas completos se crearán después y se enlazarán desde el concepto concreto.

### 15.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear un script por obligación aunque no aporte nada. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Hacer ejemplos demasiado grandes para una sola idea. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Añadir imágenes que no explican información adicional. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 15.2.6. Ejercicio propuesto

Escoge tres subapartados y describe qué programa futuro demostraría mejor cada uno, sin implementarlo aún.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 15.2.7. Mini resumen

Los ejemplos mínimos permanecen en la wiki; los programas completos se crearán después y se enlazarán desde el concepto concreto. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 15.2.8. Conexiones con otros apartados

- [15.1. Ruta de aprendizaje y conceptos que deben quedar dominados](#15-1-ruta-de-aprendizaje-y-conceptos-que-deben-quedar-dominados): concepto anterior dentro del mismo bloque.
- [15.3. Errores recurrentes que conviene reconocer](#15-3-errores-recurrentes-que-conviene-reconocer): siguiente paso dentro del mismo bloque.

---
<a id="15-3-errores-recurrentes-que-conviene-reconocer"></a>

## 15.3. Errores recurrentes que conviene reconocer

> Los mismos fallos aparecen en temas distintos y forman un buen checklist mental, aunque no se presente como tabla de checklist.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["15. Resumen, códigos y conexiones"] --> A["15.3. Errores recurrentes que conviene reconocer"]
    A --> C1["mutable default"]
    A --> C2["is vs =="]
    A --> C3["imports"]
    A --> C4["exceptions"]
    A --> C5["views"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-resumen-codigos-y-conexiones" "Ir a 15. Resumen, códigos y conexiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-3-errores-recurrentes-que-conviene-reconocer" "Ir a 15.3"
```

---

### 15.3.1. Objetivo e idea principal

Entre los errores transversales destacan: confundir alias con copia; usar mutable defaults; `is` frente a `==`; mezclar entornos; capturar excepciones demasiado amplias; bloquear asyncio; no distinguir view/copy en NumPy; mezclar lógica con I/O; y tratar typing como validación runtime.

Convertir un error recurrente en una prueba o en una abstracción segura es más efectivo que confiar en recordarlo manualmente cada vez.

### 15.3.2. Ejemplo mínimo

```python
# Preguntas de diagnóstico útiles:
# - ¿Estoy modificando un objeto compartido?
# - ¿Qué intérprete está ejecutando este código?
# - ¿La excepción que capturo es realmente la esperada?
# - ¿Este array es vista o copia?
# - ¿He medido antes de optimizar?
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 15.3.3. Código explicativo previsto

`15_03_errores_recurrentes_que_conviene_reconocer.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Errores recurrentes que conviene reconocer** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 15.3.4. Ideas importantes

- **mutable default** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **is vs ==** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **imports** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **exceptions** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **views** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Los mismos fallos aparecen en temas distintos y forman un buen checklist mental, aunque no se presente como tabla de checklist.

### 15.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Ocultar síntomas en vez de entender la causa. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Copiar soluciones de Stack Overflow sin reproducir el problema. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No convertir regresiones importantes en pruebas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 15.3.6. Ejercicio propuesto

Recoge cinco errores que hayas provocado durante el estudio y escribe una prueba mínima que detectaría cada uno.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 15.3.7. Mini resumen

Los mismos fallos aparecen en temas distintos y forman un buen checklist mental, aunque no se presente como tabla de checklist. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 15.3.8. Conexiones con otros apartados

- [15.2. Estrategia para los códigos explicativos futuros](#15-2-estrategia-para-los-codigos-explicativos-futuros): concepto anterior dentro del mismo bloque.
- [15.4. Conexiones con la hoja de C++](#15-4-conexiones-con-la-hoja-de-cpp): siguiente paso dentro del mismo bloque.

---
<a id="15-4-conexiones-con-la-hoja-de-cpp"></a>

## 15.4. Conexiones con la hoja de C++

> Python y C++ comparten conceptos de programación, pero sus modelos de tipos, objetos, memoria, genéricos y ejecución no deben confundirse.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["15. Resumen, códigos y conexiones"] --> A["15.4. Conexiones con la hoja de C++"]
    A --> C1["Python vs C++"]
    A --> C2["typing"]
    A --> C3["RAII"]
    A --> C4["containers"]
    A --> C5["generics"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-resumen-codigos-y-conexiones" "Ir a 15. Resumen, códigos y conexiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-4-conexiones-con-la-hoja-de-cpp" "Ir a 15.4"
```

---

### 15.4.1. Objetivo e idea principal

Las comparaciones más útiles son conceptuales: tipado dinámico frente a estático; nombres/referencias frente a variables con semántica de valor/referencia más explícita; gestión automática y context managers frente a RAII; list/dict/set frente a contenedores STL; typing/duck typing frente a templates/concepts; y ejecución interpretada/bytecode frente al toolchain compilado típico de C++.

A lo largo de la hoja las comparaciones apuntan a la hoja de C++ cuando aportan intuición. El objetivo no es declarar un lenguaje “mejor”, sino saber qué modelo mental aplicar en cada uno.

### 15.4.2. Ejemplo mínimo

```text
Python: x = [1, 2, 3]
         y = x           # alias al mismo objeto

C++:    la semántica depende del tipo y de si se copia,
        mueve, referencia o apunta al objeto.
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 15.4.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Hoja completa de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 15.4.4. Código explicativo previsto

`15_04_conexiones_con_la_hoja_de_cpp.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Conexiones con la hoja de C++** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 15.4.5. Ideas importantes

- **Python vs C++** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **typing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **RAII** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **containers** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **generics** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python y C++ comparten conceptos de programación, pero sus modelos de tipos, objetos, memoria, genéricos y ejecución no deben confundirse.

### 15.4.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Trasladar literalmente punteros de C++ a nombres Python. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Pensar que Python carece de tipos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Esperar que `list` tenga la misma semántica que `std::vector`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 15.4.7. Ejercicio propuesto

Revisa tres programas equivalentes en Python/C++ y describe diferencias de modelo, no solo de sintaxis.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 15.4.8. Mini resumen

Python y C++ comparten conceptos de programación, pero sus modelos de tipos, objetos, memoria, genéricos y ejecución no deben confundirse. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 15.4.9. Conexiones con otros apartados

- [15.3. Errores recurrentes que conviene reconocer](#15-3-errores-recurrentes-que-conviene-reconocer): concepto anterior dentro del mismo bloque.
- [15.5. Conexiones con futuras wikis especializadas](#15-5-conexiones-con-futuras-wikis-especializadas): siguiente paso dentro del mismo bloque.
- [Hoja completa de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="15-5-conexiones-con-futuras-wikis-especializadas"></a>

## 15.5. Conexiones con futuras wikis especializadas

> Python sirve de base para otras áreas, pero esas áreas deben conservar su propio repositorio y profundidad.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["15. Resumen, códigos y conexiones"] --> A["15.5. Conexiones con futuras wikis especializadas"]
    A --> C1["ROS 2"]
    A --> C2["OpenCV"]
    A --> C3["Pandas"]
    A --> C4["concurrency"]
    A --> C5["specialized repos"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-resumen-codigos-y-conexiones" "Ir a 15. Resumen, códigos y conexiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-5-conexiones-con-futuras-wikis-especializadas" "Ir a 15.5"
```

---

### 15.5.1. Objetivo e idea principal

ROS 2, OpenCV/visión por computador, tratamiento de datos con Pandas y concurrencia avanzada tendrán sus propias wikis/repositorios. Esta hoja solo proporciona fundamentos que utilizarán: clases/callbacks, NumPy, módulos, testing, async donde corresponda y visualización.

Esta separación evita que “Python” se convierta en una colección desordenada de frameworks. Cuando existan las otras hojas, los enlaces deberán apuntar al concepto especializado y no duplicar su explicación.

### 15.5.2. Ejemplo mínimo

```text
Python
├── NumPy + Matplotlib        -> incluidos aquí
├── ROS 2 / rclpy             -> repositorio ROS 2
├── OpenCV                    -> repositorio visión por computador
├── Pandas                    -> repositorio tratamiento de datos
└── threading/multiprocessing -> repositorio de concurrencia
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 15.5.3. Código explicativo previsto

`15_05_conexiones_con_futuras_wikis_especializadas.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Conexiones con futuras wikis especializadas** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 15.5.4. Ideas importantes

- **ROS 2** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **OpenCV** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Pandas** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **concurrency** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **specialized repos** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python sirve de base para otras áreas, pero esas áreas deben conservar su propio repositorio y profundidad.

### 15.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Duplicar tutoriales completos de otros repositorios. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Introducir APIs de ROS 2 dentro de ejemplos básicos de Python sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Hacer que el aprendizaje del lenguaje dependa de hardware o frameworks externos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 15.5.6. Ejercicio propuesto

Dibuja tu propio mapa de repositorios y marca qué conocimientos de esta hoja son prerequisitos de cada uno.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 15.5.7. Mini resumen

Python sirve de base para otras áreas, pero esas áreas deben conservar su propio repositorio y profundidad. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 15.5.8. Conexiones con otros apartados

- [15.4. Conexiones con la hoja de C++](#15-4-conexiones-con-la-hoja-de-cpp): concepto anterior dentro del mismo bloque.
- [15.6. Qué estudiar después](#15-6-que-estudiar-despues): siguiente paso dentro del mismo bloque.

---
<a id="15-6-que-estudiar-despues"></a>

## 15.6. Qué estudiar después

> Después de dominar la hoja, el siguiente tema depende del tipo de proyecto, no de una única ruta obligatoria.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["15. Resumen, códigos y conexiones"] --> A["15.6. Qué estudiar después"]
    A --> C1["next steps"]
    A --> C2["specialization"]
    A --> C3["documentation"]
    A --> C4["projects"]
    A --> C5["practice"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-resumen-codigos-y-conexiones" "Ir a 15. Resumen, códigos y conexiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-6-que-estudiar-despues" "Ir a 15.6"
```

---

### 15.6.1. Objetivo e idea principal

Para software general puede tener sentido profundizar en arquitectura, bases de datos, web o herramientas de CLI. Para ciencia/ingeniería: SciPy y bibliotecas de dominio. Para visión: OpenCV. Para robótica: ROS 2. Para rendimiento: profiling, NumPy y después bindings nativos si existe un cuello real. Para colaboración: Git, CI, documentación y packaging.

La práctica debe continuar con proyectos que obliguen a combinar varias ideas sin saltar directamente a frameworks gigantes. Los códigos explicativos que se crearán después para esta misma wiki servirán como puente.

### 15.6.2. Ejemplo mínimo

```text
Fundamentos sólidos
      ↓
proyectos pequeños reproducibles
      ↓
tests + typing + packaging
      ↓
especialización según objetivo
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 15.6.3. Código explicativo previsto

`15_06_que_estudiar_despues.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Qué estudiar después** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 15.6.4. Ideas importantes

- **next steps** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **specialization** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **documentation** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **projects** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **practice** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Después de dominar la hoja, el siguiente tema depende del tipo de proyecto, no de una única ruta obligatoria.

### 15.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Elegir una librería antes de definir el problema. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Aprender APIs sin construir proyectos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Dejar de consultar documentación oficial al pasar a nivel avanzado. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 15.6.6. Ejercicio propuesto

Define una ruta de tres proyectos crecientes y enumera qué bloques de esta hoja usaría cada uno.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 15.6.7. Mini resumen

Después de dominar la hoja, el siguiente tema depende del tipo de proyecto, no de una única ruta obligatoria. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 15.6.8. Conexiones con otros apartados

- [15.5. Conexiones con futuras wikis especializadas](#15-5-conexiones-con-futuras-wikis-especializadas): concepto anterior dentro del mismo bloque.

---

## ⬅️ Volver a las páginas anteriores

- [Volver a Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- [Volver a Python-(2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2))
- [Volver a Python-(3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3))
- [Volver a Python-(4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))
- [Volver a Python-(5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5))
- [Volver a Python-(6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6))
- [Volver a Python-(7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))
- [Volver a Python-(8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8))

[⬆️ Volver al índice de esta página](#indice-python-9)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
