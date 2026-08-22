<a id="inicio-python-5"></a>

# Python (5)

> Continuación de la hoja **Python**. Esta página reúne los apartados **9** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- [Volver a Python (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2))
- [Volver a Python (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3))
- [Volver a Python (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))

## ➡️ Páginas siguientes

- [Ir a Python (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6))
- [Ir a Python (7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))
- [Ir a Python (8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8))
- [Ir a Python (9)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9))

---

<a id="indice-python-5"></a>

## 📑 Índice de esta página

9. [Iteración, generadores, decoradores y patrones Pythonic](#9-iteracion-generadores-decoradores-y-patrones-pythonic)
   - [9.1. Iterables, iteradores, iter() y next()](#9-1-iterables-iteradores-iter-y-next)
   - [9.2. Generadores y yield](#9-2-generadores-y-yield)
   - [9.3. yield from y composición de generadores](#9-3-yield-from-y-composicion-de-generadores)
   - [9.4. Expresiones generadoras y evaluación perezosa](#9-4-expresiones-generadoras-y-evaluacion-perezosa)
   - [9.5. Decoradores de funciones](#9-5-decoradores-de-funciones)
   - [9.6. Decoradores parametrizados](#9-6-decoradores-parametrizados)
   - [9.7. Context managers propios y contextlib](#9-7-context-managers-propios-y-contextlib)
   - [9.8. EAFP, LBYL y tratamiento Pythonic de errores](#9-8-eafp-lbyl-y-tratamiento-pythonic-de-errores)
   - [9.9. Introspección: dir, getattr, hasattr y callable](#9-9-introspeccion-dir-getattr-hasattr-y-callable)
   - [9.10. Descriptores: introducción conceptual](#9-10-descriptores-introduccion-conceptual)
   - [9.11. Metaclases: qué son y cuándo aparecen](#9-11-metaclases-que-son-y-cuando-aparecen)

---

<a id="9-iteracion-generadores-decoradores-y-patrones-pythonic"></a>

# 9. Iteración, generadores, decoradores y patrones Pythonic

Python tiene protocolos que permiten construir código expresivo sin depender de jerarquías rígidas. Aquí se estudian iterables, iteradores, generadores, expresiones generadoras, decoradores y context managers propios. También se introducen EAFP/LBYL, introspección, descriptores y metaclases únicamente hasta el nivel necesario para reconocer cómo funciona el lenguaje y leer código avanzado.

## 📚 Bibliografía y enlaces de interés

- [Iterator Types](https://docs.python.org/3.14/library/stdtypes.html#iterator-types)
- [Functional Programming HOWTO](https://docs.python.org/3.14/howto/functional.html)
- [Data model](https://docs.python.org/3.14/reference/datamodel.html)
- [contextlib](https://docs.python.org/3.14/library/contextlib.html)
- [functools](https://docs.python.org/3.14/library/functools.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    SEC["9. Iteración, generadores, decoradores y patrones Pythonic"]
    SEC --> A9_1["9.1. Iterables, iteradores, iter() y next()"]
    click A9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-1-iterables-iteradores-iter-y-next" "Ir a 9.1"
    SEC --> A9_2["9.2. Generadores y yield"]
    click A9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-2-generadores-y-yield" "Ir a 9.2"
    SEC --> A9_3["9.3. yield from y composición de generadores"]
    click A9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-3-yield-from-y-composicion-de-generadores" "Ir a 9.3"
    SEC --> A9_4["9.4. Expresiones generadoras y evaluación perezosa"]
    click A9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-4-expresiones-generadoras-y-evaluacion-perezosa" "Ir a 9.4"
    SEC --> A9_5["9.5. Decoradores de funciones"]
    click A9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-5-decoradores-de-funciones" "Ir a 9.5"
    SEC --> A9_6["9.6. Decoradores parametrizados"]
    click A9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-6-decoradores-parametrizados" "Ir a 9.6"
    SEC --> A9_7["9.7. Context managers propios y contextlib"]
    click A9_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-7-context-managers-propios-y-contextlib" "Ir a 9.7"
    SEC --> A9_8["9.8. EAFP, LBYL y tratamiento Pythonic de errores"]
    click A9_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-8-eafp-lbyl-y-tratamiento-pythonic-de-errores" "Ir a 9.8"
    SEC --> A9_9["9.9. Introspección: dir, getattr, hasattr y callable"]
    click A9_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-9-introspeccion-dir-getattr-hasattr-y-callable" "Ir a 9.9"
    SEC --> A9_10["9.10. Descriptores: introducción conceptual"]
    click A9_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-10-descriptores-introduccion-conceptual" "Ir a 9.10"
    SEC --> A9_11["9.11. Metaclases: qué son y cuándo aparecen"]
    click A9_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-11-metaclases-que-son-y-cuando-aparecen" "Ir a 9.11"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir al apartado 9"
```

---

<a id="9-1-iterables-iteradores-iter-y-next"></a>

## 9.1. Iterables, iteradores, iter() y next()

> Un iterable puede producir un iterador; un iterador mantiene estado de recorrido y produce elementos hasta StopIteration.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.1. Iterables, iteradores, iter() y next()"]
    A --> C1["iterable"]
    A --> C2["iterator"]
    A --> C3["iter"]
    A --> C4["next"]
    A --> C5["StopIteration"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-1-iterables-iteradores-iter-y-next" "Ir a 9.1"
```

---

### 9.1.1. Objetivo e idea principal

Una lista es iterable pero no es su propio iterador. `iter(lista)` crea un iterador y `next` lo avanza. Un iterador normalmente devuelve `self` desde `__iter__` y no puede “reiniciarse” sin obtener uno nuevo. El bucle `for` automatiza este protocolo.

Comprender la diferencia permite entender por qué un generador puede consumirse una sola vez y por qué ciertas APIs aceptan cualquier iterable en lugar de exigir listas.

### 9.1.2. Ejemplo mínimo

```python
datos = [10, 20, 30]
it = iter(datos)
print(next(it))
print(next(it))
print(next(it))

# next(it)  # StopIteration
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.1.3. Código explicativo previsto

`09_01_iterables_iteradores_iter_y_next.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Iterables, iteradores, iter() y next()** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.1.4. Ideas importantes

- **iterable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **iterator** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **iter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **next** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **StopIteration** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un iterable puede producir un iterador; un iterador mantiene estado de recorrido y produce elementos hasta StopIteration.

### 9.1.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Confundir iterable con iterador. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Intentar reutilizar un iterador ya consumido. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Convertir todo iterable a lista solo para poder inspeccionarlo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.1.6. Ejercicio propuesto

Crea un iterador de una lista, consúmelo parcialmente con `next` y continúa con un `for`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.1.7. Mini resumen

Un iterable puede producir un iterador; un iterador mantiene estado de recorrido y produce elementos hasta StopIteration. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.1.8. Conexiones con otros apartados

- [9.2. Generadores y yield](#9-2-generadores-y-yield): siguiente paso dentro del mismo bloque.

---
<a id="9-2-generadores-y-yield"></a>

## 9.2. Generadores y yield

> Una función que contiene `yield` produce un generador que conserva su estado entre reanudaciones.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.2. Generadores y yield"]
    A --> C1["generator"]
    A --> C2["yield"]
    A --> C3["lazy"]
    A --> C4["state"]
    A --> C5["resume"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-2-generadores-y-yield" "Ir a 9.2"
```

---

### 9.2.1. Objetivo e idea principal

Los generadores permiten procesar secuencias potencialmente grandes sin materializarlas enteras. Cada `yield` entrega un valor y suspende la función; la siguiente iteración continúa desde ese punto. Esto simplifica máquinas de estado y pipelines.

La pereza cambia el momento en que ocurren errores y efectos laterales: crear un generador no ejecuta necesariamente su cuerpo; consumirlo sí.

### 9.2.2. Ejemplo mínimo

```python
def cuadrados(limite):
    for n in range(limite):
        yield n * n

for valor in cuadrados(5):
    print(valor)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.2.3. Código explicativo previsto

`09_02_generadores_y_yield.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Generadores y yield** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.2.4. Ideas importantes

- **generator** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **yield** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **lazy** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **state** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **resume** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una función que contiene `yield` produce un generador que conserva su estado entre reanudaciones.

### 9.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Esperar que el cuerpo se ejecute al crear el generador. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Intentar consumir el mismo generador dos veces. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Materializar con `list()` perdiendo la ventaja de memoria sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.2.6. Ejercicio propuesto

Genera muestras simuladas una a una y filtra solo las válidas sin crear listas intermedias.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.2.7. Mini resumen

Una función que contiene `yield` produce un generador que conserva su estado entre reanudaciones. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.2.8. Conexiones con otros apartados

- [9.1. Iterables, iteradores, iter() y next()](#9-1-iterables-iteradores-iter-y-next): concepto anterior dentro del mismo bloque.
- [9.3. yield from y composición de generadores](#9-3-yield-from-y-composicion-de-generadores): siguiente paso dentro del mismo bloque.

---
<a id="9-3-yield-from-y-composicion-de-generadores"></a>

## 9.3. yield from y composición de generadores

> `yield from` delega parte de un generador en otro iterable o generador.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.3. yield from y composición de generadores"]
    A --> C1["yield from"]
    A --> C2["delegation"]
    A --> C3["generator"]
    A --> C4["composition"]
    A --> C5["pipeline"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-3-yield-from-y-composicion-de-generadores" "Ir a 9.3"
```

---

### 9.3.1. Objetivo e idea principal

En el caso simple, `yield from iterable` equivale conceptualmente a producir cada elemento del iterable, pero el protocolo completo también permite delegar `send`, `throw` y valores de retorno de generadores. Para la mayoría de programas basta entenderlo como una forma clara de componer productores.

La composición perezosa permite construir pipelines donde cada etapa recibe y entrega elementos sin almacenar todo el conjunto.

### 9.3.2. Ejemplo mínimo

```python
def bloques():
    yield from range(3)
    yield from range(10, 13)

print(list(bloques()))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.3.3. Código explicativo previsto

`09_03_yield_from_y_composicion_de_generadores.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **yield from y composición de generadores** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.3.4. Ideas importantes

- **yield from** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **delegation** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **generator** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **composition** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **pipeline** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `yield from` delega parte de un generador en otro iterable o generador.

### 9.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `yield from` sin entender qué iterable se está delegando. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Construir pipelines con efectos laterales ocultos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Consumir dos veces una fuente de una sola pasada. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.3.6. Ejercicio propuesto

Crea tres generadores pequeños y un cuarto que los concatene con `yield from`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.3.7. Mini resumen

`yield from` delega parte de un generador en otro iterable o generador. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.3.8. Conexiones con otros apartados

- [9.2. Generadores y yield](#9-2-generadores-y-yield): concepto anterior dentro del mismo bloque.
- [9.4. Expresiones generadoras y evaluación perezosa](#9-4-expresiones-generadoras-y-evaluacion-perezosa): siguiente paso dentro del mismo bloque.

---
<a id="9-4-expresiones-generadoras-y-evaluacion-perezosa"></a>

## 9.4. Expresiones generadoras y evaluación perezosa

> Una expresión generadora se parece a una list comprehension, pero produce elementos bajo demanda.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.4. Expresiones generadoras y evaluación perezosa"]
    A --> C1["generator expression"]
    A --> C2["lazy"]
    A --> C3["memory"]
    A --> C4["sum"]
    A --> C5["any"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-4-expresiones-generadoras-y-evaluacion-perezosa" "Ir a 9.4"
```

---

### 9.4.1. Objetivo e idea principal

`(f(x) for x in datos)` no construye una lista de resultados. Funciones como `sum`, `min`, `max`, `any` y `all` consumen iterables y pueden trabajar directamente con esta forma. Esto reduce temporales y permite cortocircuito.

Si el resultado se reutilizará muchas veces o necesita indexación, una lista puede ser más apropiada. “Lazy” no es automáticamente mejor.

### 9.4.2. Ejemplo mínimo

```python
datos = range(1_000_000)
suma = sum(x * x for x in datos if x % 2 == 0)
print(suma)

hay_grande = any(x > 900_000 for x in range(1_000_000))
print(hay_grande)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.4.3. Código explicativo previsto

`09_04_expresiones_generadoras_y_evaluacion_perezosa.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Expresiones generadoras y evaluación perezosa** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.4.4. Ideas importantes

- **generator expression** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **lazy** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **memory** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **sum** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **any** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una expresión generadora se parece a una list comprehension, pero produce elementos bajo demanda.

### 9.4.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Guardar un generador y esperar recorrerlo repetidamente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar generadores cuando se necesita acceso aleatorio. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Olvidar que errores pueden aparecer al consumir, no al construir. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.4.6. Ejercicio propuesto

Reescribe una cadena de lista temporal + `sum` como expresión generadora y explica cuándo preferirías conservar la lista.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.4.7. Mini resumen

Una expresión generadora se parece a una list comprehension, pero produce elementos bajo demanda. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.4.8. Conexiones con otros apartados

- [9.3. yield from y composición de generadores](#9-3-yield-from-y-composicion-de-generadores): concepto anterior dentro del mismo bloque.
- [9.5. Decoradores de funciones](#9-5-decoradores-de-funciones): siguiente paso dentro del mismo bloque.

---
<a id="9-5-decoradores-de-funciones"></a>

## 9.5. Decoradores de funciones

> Un decorador transforma una función en el momento de definirla y permite añadir comportamiento transversal.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.5. Decoradores de funciones"]
    A --> C1["decorator"]
    A --> C2["@"]
    A --> C3["wrapper"]
    A --> C4["functools.wraps"]
    A --> C5["callable"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-5-decoradores-de-funciones" "Ir a 9.5"
```

---

### 9.5.1. Objetivo e idea principal

La sintaxis `@decorador` equivale aproximadamente a `funcion = decorador(funcion)`. Un wrapper puede medir, registrar, validar o cachear, pero debe preservar metadatos con `functools.wraps`. Los decoradores se ejecutan en definición/importación, mientras que el wrapper se ejecuta al llamar.

Un decorador debe aportar una abstracción clara; demasiadas capas pueden esconder el flujo y dificultar depuración.

### 9.5.2. Ejemplo mínimo

```python
from functools import wraps


def anunciar(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Llamando a {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@anunciar
def sumar(a, b):
    return a + b

print(sumar(2, 3))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.5.3. Código explicativo previsto

`09_05_decoradores_de_funciones.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Decoradores de funciones** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.5.4. Ideas importantes

- **decorator** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **@** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **wrapper** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **functools.wraps** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **callable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un decorador transforma una función en el momento de definirla y permite añadir comportamiento transversal.

### 9.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Olvidar `wraps` y perder nombre/docstring. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Capturar argumentos de forma incorrecta. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar decoradores para lógica de negocio que debería ser explícita. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.5.6. Ejercicio propuesto

Crea un decorador que cuente cuántas veces se llama una función.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.5.7. Mini resumen

Un decorador transforma una función en el momento de definirla y permite añadir comportamiento transversal. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.5.8. Conexiones con otros apartados

- [9.4. Expresiones generadoras y evaluación perezosa](#9-4-expresiones-generadoras-y-evaluacion-perezosa): concepto anterior dentro del mismo bloque.
- [9.6. Decoradores parametrizados](#9-6-decoradores-parametrizados): siguiente paso dentro del mismo bloque.

---
<a id="9-6-decoradores-parametrizados"></a>

## 9.6. Decoradores parametrizados

> Un decorador con parámetros añade una capa: una factoría recibe configuración y devuelve el decorador real.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.6. Decoradores parametrizados"]
    A --> C1["decorator factory"]
    A --> C2["closure"]
    A --> C3["parameter"]
    A --> C4["wrapper"]
    A --> C5["configuration"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-6-decoradores-parametrizados" "Ir a 9.6"
```

---

### 9.6.1. Objetivo e idea principal

La estructura habitual tiene tres niveles: factoría → decorador → wrapper. Comprender closures hace que deje de parecer “magia”. Este patrón puede implementar reintentos, validación o configuración, pero conviene mantener la interfaz simple.

Los reintentos reales requieren pensar qué excepciones son reintentables, backoff e idempotencia; aquí solo interesa la mecánica del lenguaje.

### 9.6.2. Ejemplo mínimo

```python
from functools import wraps


def repetir(veces):
    def decorador(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            resultado = None
            for _ in range(veces):
                resultado = func(*args, **kwargs)
            return resultado
        return wrapper
    return decorador

@repetir(2)
def saludo():
    print("hola")

saludo()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.6.3. Código explicativo previsto

`09_06_decoradores_parametrizados.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Decoradores parametrizados** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.6.4. Ideas importantes

- **decorator factory** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **closure** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **parameter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **wrapper** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **configuration** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un decorador con parámetros añade una capa: una factoría recibe configuración y devuelve el decorador real.

### 9.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Perderse entre niveles de funciones. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Evaluar parámetros en el momento equivocado. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Construir decoradores que cambian inesperadamente el tipo de retorno. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.6.6. Ejercicio propuesto

Implementa un decorador parametrizado que limite conceptualmente un valor de retorno a un rango.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.6.7. Mini resumen

Un decorador con parámetros añade una capa: una factoría recibe configuración y devuelve el decorador real. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.6.8. Conexiones con otros apartados

- [9.5. Decoradores de funciones](#9-5-decoradores-de-funciones): concepto anterior dentro del mismo bloque.
- [9.7. Context managers propios y contextlib](#9-7-context-managers-propios-y-contextlib): siguiente paso dentro del mismo bloque.

---
<a id="9-7-context-managers-propios-y-contextlib"></a>

## 9.7. Context managers propios y contextlib

> Un context manager propio puede implementarse mediante métodos especiales o con `contextlib.contextmanager`.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.7. Context managers propios y contextlib"]
    A --> C1["__enter__"]
    A --> C2["__exit__"]
    A --> C3["contextmanager"]
    A --> C4["yield"]
    A --> C5["cleanup"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-7-context-managers-propios-y-contextlib" "Ir a 9.7"
```

---

### 9.7.1. Objetivo e idea principal

`__enter__` prepara el recurso y devuelve lo que recibe la parte `as`; `__exit__` realiza limpieza y puede decidir si suprime una excepción. `contextlib.contextmanager` permite expresar el patrón con un generador: lo anterior al `yield` es adquisición y el bloque `finally` suele garantizar limpieza.

Suprimir excepciones desde `__exit__` debe ser una decisión deliberada; devolver verdadero sin entenderlo puede esconder fallos.

### 9.7.2. Ejemplo mínimo

```python
from contextlib import contextmanager

@contextmanager
def modo_temporal(nombre):
    print("entrar", nombre)
    try:
        yield
    finally:
        print("salir", nombre)

with modo_temporal("calibracion"):
    print("trabajando")
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.7.3. Código explicativo previsto

`09_07_context_managers_propios_y_contextlib.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Context managers propios y contextlib** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.7.4. Ideas importantes

- **__enter__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__exit__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **contextmanager** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **yield** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cleanup** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un context manager propio puede implementarse mediante métodos especiales o con `contextlib.contextmanager`.

### 9.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Olvidar la limpieza en `finally`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Suprimir excepciones accidentalmente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear context managers para tareas que no tienen una vida de recurso delimitada. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.7.6. Ejercicio propuesto

Crea un context manager que mida el tiempo de un bloque y garantice imprimir la duración incluso si el bloque falla.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.7.7. Mini resumen

Un context manager propio puede implementarse mediante métodos especiales o con `contextlib.contextmanager`. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.7.8. Conexiones con otros apartados

- [9.6. Decoradores parametrizados](#9-6-decoradores-parametrizados): concepto anterior dentro del mismo bloque.
- [9.8. EAFP, LBYL y tratamiento Pythonic de errores](#9-8-eafp-lbyl-y-tratamiento-pythonic-de-errores): siguiente paso dentro del mismo bloque.

---
<a id="9-8-eafp-lbyl-y-tratamiento-pythonic-de-errores"></a>

## 9.8. EAFP, LBYL y tratamiento Pythonic de errores

> Python usa con frecuencia EAFP: intentar la operación y manejar la excepción esperada, en lugar de comprobar todo antes.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.8. EAFP, LBYL y tratamiento Pythonic de errores"]
    A --> C1["EAFP"]
    A --> C2["LBYL"]
    A --> C3["race condition"]
    A --> C4["exception"]
    A --> C5["idiom"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-8-eafp-lbyl-y-tratamiento-pythonic-de-errores" "Ir a 9.8"
```

---

### 9.8.1. Objetivo e idea principal

**EAFP** (“easier to ask forgiveness than permission”) es útil cuando la comprobación previa duplica trabajo o crea una ventana de carrera: por ejemplo, comprobar que un archivo existe no garantiza que siga existiendo al abrirlo. **LBYL** (“look before you leap”) sigue siendo correcto cuando la condición es parte explícita del dominio.

La elección debe basarse en claridad y semántica, no en una regla absoluta. Capturar solo la excepción concreta es esencial para que EAFP no oculte bugs.

### 9.8.2. Ejemplo mínimo

```python
config = {"umbral": 0.5}

try:
    umbral = config["umbral"]
except KeyError:
    umbral = 1.0

print(umbral)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.8.3. Código explicativo previsto

`09_08_eafp_lbyl_y_tratamiento_pythonic_de_errores.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **EAFP, LBYL y tratamiento Pythonic de errores** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.8.4. Ideas importantes

- **EAFP** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **LBYL** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **race condition** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **exception** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **idiom** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python usa con frecuencia EAFP: intentar la operación y manejar la excepción esperada, en lugar de comprobar todo antes.

### 9.8.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar EAFP con `except Exception` indiscriminado. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Hacer comprobaciones previas que no evitan carreras. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Convertir excepciones realmente excepcionales en lógica críptica. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.8.6. Ejercicio propuesto

Compara `if clave in diccionario` con `try/except KeyError` y explica cuándo elegirías cada uno.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.8.7. Mini resumen

Python usa con frecuencia EAFP: intentar la operación y manejar la excepción esperada, en lugar de comprobar todo antes. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.8.8. Conexiones con otros apartados

- [9.7. Context managers propios y contextlib](#9-7-context-managers-propios-y-contextlib): concepto anterior dentro del mismo bloque.
- [9.9. Introspección: dir, getattr, hasattr y callable](#9-9-introspeccion-dir-getattr-hasattr-y-callable): siguiente paso dentro del mismo bloque.

---
<a id="9-9-introspeccion-dir-getattr-hasattr-y-callable"></a>

## 9.9. Introspección: dir, getattr, hasattr y callable

> Python permite inspeccionar atributos y comportamiento en runtime, pero la introspección debe usarse con un objetivo claro.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.9. Introspección: dir, getattr, hasattr y callable"]
    A --> C1["dir"]
    A --> C2["getattr"]
    A --> C3["hasattr"]
    A --> C4["callable"]
    A --> C5["reflection"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-9-introspeccion-dir-getattr-hasattr-y-callable" "Ir a 9.9"
```

---

### 9.9.1. Objetivo e idea principal

`getattr(obj, nombre)` permite acceso dinámico a atributos y admite un valor por defecto. `callable` indica si un objeto se puede invocar. `dir` ayuda a explorar, aunque no es una descripción formal completa de la API pública.

La introspección es útil en plugins, serializadores o herramientas, pero un diseño normal suele beneficiarse de interfaces explícitas en vez de construir nombres dinámicamente por todas partes.

### 9.9.2. Ejemplo mínimo

```python
class Control:
    def iniciar(self):
        return "ok"

obj = Control()
nombre = "iniciar"
metodo = getattr(obj, nombre, None)
if callable(metodo):
    print(metodo())
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.9.3. Código explicativo previsto

`09_09_introspeccion_dir_getattr_hasattr_y_callable.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Introspección: dir, getattr, hasattr y callable** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.9.4. Ideas importantes

- **dir** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **getattr** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **hasattr** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **callable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **reflection** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python permite inspeccionar atributos y comportamiento en runtime, pero la introspección debe usarse con un objetivo claro.

### 9.9.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `getattr` donde un acceso normal es más claro. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Depender de atributos privados de terceros. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir `hasattr` con validación completa de una interfaz. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.9.6. Ejercicio propuesto

Diseña un pequeño dispatcher que acepte solo una lista blanca de nombres antes de usar `getattr`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.9.7. Mini resumen

Python permite inspeccionar atributos y comportamiento en runtime, pero la introspección debe usarse con un objetivo claro. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.9.8. Conexiones con otros apartados

- [9.8. EAFP, LBYL y tratamiento Pythonic de errores](#9-8-eafp-lbyl-y-tratamiento-pythonic-de-errores): concepto anterior dentro del mismo bloque.
- [9.10. Descriptores: introducción conceptual](#9-10-descriptores-introduccion-conceptual): siguiente paso dentro del mismo bloque.

---
<a id="9-10-descriptores-introduccion-conceptual"></a>

## 9.10. Descriptores: introducción conceptual

> Los descriptores explican internamente propiedades, métodos y varios mecanismos avanzados del acceso a atributos.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.10. Descriptores: introducción conceptual"]
    A --> C1["descriptor"]
    A --> C2["__get__"]
    A --> C3["__set__"]
    A --> C4["property"]
    A --> C5["attribute access"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-10-descriptores-introduccion-conceptual" "Ir a 9.10"
```

---

### 9.10.1. Objetivo e idea principal

Un objeto que define métodos como `__get__`, `__set__` o `__delete__` participa en el protocolo descriptor cuando vive como atributo de una clase. `property` es una abstracción basada en este mecanismo; las funciones también actúan como descriptores para convertirse en métodos enlazados.

No es necesario implementar descriptores para programar bien en Python. Se incluyen para poder leer frameworks y comprender por qué `obj.metodo` recibe `self` automáticamente.

### 9.10.2. Ejemplo mínimo

```python
class Positivo:
    def __set_name__(self, owner, name):
        self.name = name

    def __get__(self, obj, owner=None):
        if obj is None:
            return self
        return obj.__dict__[self.name]

    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError("debe ser positivo")
        obj.__dict__[self.name] = value
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.10.3. Código explicativo previsto

`09_10_descriptores_introduccion_conceptual.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Descriptores: introducción conceptual** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.10.4. Ideas importantes

- **descriptor** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__get__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__set__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **property** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **attribute access** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Los descriptores explican internamente propiedades, métodos y varios mecanismos avanzados del acceso a atributos.

### 9.10.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar descriptores para problemas sencillos que resuelve property. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No distinguir descriptor de instancia y atributo normal. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Modificar internals sin comprender precedencia de acceso. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.10.6. Ejercicio propuesto

Lee el ejemplo y explica qué problema resuelve. No hace falta ampliarlo; intenta reproducir la misma validación con `property`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.10.7. Mini resumen

Los descriptores explican internamente propiedades, métodos y varios mecanismos avanzados del acceso a atributos. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.10.8. Conexiones con otros apartados

- [9.9. Introspección: dir, getattr, hasattr y callable](#9-9-introspeccion-dir-getattr-hasattr-y-callable): concepto anterior dentro del mismo bloque.
- [9.11. Metaclases: qué son y cuándo aparecen](#9-11-metaclases-que-son-y-cuando-aparecen): siguiente paso dentro del mismo bloque.

---
<a id="9-11-metaclases-que-son-y-cuando-aparecen"></a>

## 9.11. Metaclases: qué son y cuándo aparecen

> Una metaclase es la clase de una clase. La metaclase por defecto habitual es `type`.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["9. Iteración, generadores, decoradores y patrones Pythonic"] --> A["9.11. Metaclases: qué son y cuándo aparecen"]
    A --> C1["metaclass"]
    A --> C2["type"]
    A --> C3["class creation"]
    A --> C4["__new__"]
    A --> C5["framework"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-11-metaclases-que-son-y-cuando-aparecen" "Ir a 9.11"
```

---

### 9.11.1. Objetivo e idea principal

Cuando se ejecuta una sentencia `class`, Python crea un objeto clase. `type` realiza normalmente ese trabajo. Las metaclases permiten intervenir en la creación de clases y aparecen en frameworks, ORMs o sistemas declarativos avanzados.

Este temario **no profundiza** en diseño de metaclases: para la mayoría de necesidades, decoradores de clase, `__init_subclass__` o composición son más sencillos. El objetivo es reconocer el concepto y no tratarlo como magia.

### 9.11.2. Ejemplo mínimo

```python
class Sensor:
    pass

print(type(Sensor))      # normalmente <class 'type'>
print(type(Sensor()))    # <class '__main__.Sensor'>
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 9.11.3. Alcance avanzado

Se nombran metaclases porque forman parte del modelo de objetos, pero su implementación avanzada queda fuera del nivel principal de esta hoja.

### 9.11.4. Código explicativo previsto

`09_11_metaclases_que_son_y_cuando_aparecen.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Metaclases: qué son y cuándo aparecen** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 9.11.5. Ideas importantes

- **metaclass** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **type** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **class creation** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__new__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **framework** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una metaclase es la clase de una clase. La metaclase por defecto habitual es `type`.

### 9.11.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear una metaclase para cualquier automatización. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir clase con instancia. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Aprender metaclases antes de dominar el modelo de objetos normal. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 9.11.7. Ejercicio propuesto

Explica la cadena “instancia → clase → metaclase” usando una clase propia y `type()`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 9.11.8. Mini resumen

Una metaclase es la clase de una clase. La metaclase por defecto habitual es `type`. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 9.11.9. Conexiones con otros apartados

- [9.10. Descriptores: introducción conceptual](#9-10-descriptores-introduccion-conceptual): concepto anterior dentro del mismo bloque.

---

<a id="continuacion"></a>

---

## ➡️ Continuación de la hoja

### [Python (6) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6))

- **10–11. Typing, testing, calidad y herramientas de proyecto → Programación asíncrona con async, await y asyncio**

### [Python (7) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))

- **12. NumPy: cálculo numérico y arrays multidimensionales**

### [Python (8) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8))

- **13. Matplotlib: visualización y representación de resultados**

### [Python (9) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9))

- **14–15. Modelo de ejecución avanzado, memoria y rendimiento → Resumen, códigos y conexiones**

[⬆️ Volver al índice de esta página](#indice-python-5)  
[🏠 Volver al índice principal de Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#indice)
