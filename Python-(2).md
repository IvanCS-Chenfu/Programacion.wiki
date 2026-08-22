<a id="inicio-python-2"></a>

# Python (2)

> Continuación de la hoja **Python**. Esta página reúne los apartados **4–5** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)

## ➡️ Páginas siguientes

- [Ir a Python (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3))
- [Ir a Python (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))
- [Ir a Python (5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5))
- [Ir a Python (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6))
- [Ir a Python (7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))
- [Ir a Python (8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8))
- [Ir a Python (9)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9))

---

<a id="indice-python-2"></a>

## 📑 Índice de esta página

4. [Colecciones y estructuras de datos fundamentales](#4-colecciones-y-estructuras-de-datos-fundamentales)
   - [4.1. Listas: creación, acceso y métodos](#4-1-listas-creacion-acceso-y-metodos)
   - [4.2. Tuplas y registros inmutables simples](#4-2-tuplas-y-registros-inmutables-simples)
   - [4.3. Diccionarios: claves, valores y acceso seguro](#4-3-diccionarios-claves-valores-y-acceso-seguro)
   - [4.4. Conjuntos y frozenset](#4-4-conjuntos-y-frozenset)
   - [4.5. Indexación y slicing](#4-5-indexacion-y-slicing)
   - [4.6. Packing, unpacking y operador estrella](#4-6-packing-unpacking-y-operador-estrella)
   - [4.7. Comprehensions de listas, conjuntos y diccionarios](#4-7-comprehensions-de-listas-conjuntos-y-diccionarios)
   - [4.8. collections: deque, Counter, defaultdict y namedtuple](#4-8-collections-deque-counter-defaultdict-y-namedtuple)
   - [4.9. Elegir estructura y razonar sobre complejidad](#4-9-elegir-estructura-y-razonar-sobre-complejidad)
5. [Funciones, ámbito y programación funcional](#5-funciones-ambito-y-programacion-funcional)
   - [5.1. Definir funciones, parámetros y return](#5-1-definir-funciones-parametros-y-return)
   - [5.2. Parámetros posicionales, nombrados, posicional-only y keyword-only](#5-2-parametros-posicionales-nombrados-posicional-only-y-keyword-only)
   - [5.3. Valores por defecto y trampa de los mutables](#5-3-valores-por-defecto-y-trampa-de-los-mutables)
   - [5.4. *args, **kwargs y desempaquetado en llamadas](#5-4-starargs-starstarkwargs-y-desempaquetado-en-llamadas)
   - [5.5. Ámbito LEGB, global y nonlocal](#5-5-ambito-legb-global-y-nonlocal)
   - [5.6. Funciones como objetos, lambda y orden superior](#5-6-funciones-como-objetos-lambda-y-orden-superior)
   - [5.7. Closures y factorías de funciones](#5-7-closures-y-factorias-de-funciones)
   - [5.8. Recursividad y sus límites prácticos](#5-8-recursividad-y-sus-limites-practicos)
   - [5.9. Docstrings y anotaciones como contrato legible](#5-9-docstrings-y-anotaciones-como-contrato-legible)

---

<a id="4-colecciones-y-estructuras-de-datos-fundamentales"></a>

# 4. Colecciones y estructuras de datos fundamentales

Las colecciones de Python forman el núcleo práctico del lenguaje. Este bloque estudia listas, tuplas, diccionarios y conjuntos no solo desde su sintaxis, sino desde su **semántica**, complejidad aproximada, mutabilidad y elección según el problema. También se desarrollan slicing, unpacking y comprehensions.

## 📚 Bibliografía y enlaces de interés

- [Data Structures](https://docs.python.org/3.14/tutorial/datastructures.html)
- [Built-in types](https://docs.python.org/3.14/library/stdtypes.html)
- [collections](https://docs.python.org/3.14/library/collections.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    SEC["4. Colecciones y estructuras de datos fundamentales"]
    SEC --> A4_1["4.1. Listas: creación, acceso y métodos"]
    click A4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-1-listas-creacion-acceso-y-metodos" "Ir a 4.1"
    SEC --> A4_2["4.2. Tuplas y registros inmutables simples"]
    click A4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-2-tuplas-y-registros-inmutables-simples" "Ir a 4.2"
    SEC --> A4_3["4.3. Diccionarios: claves, valores y acceso seguro"]
    click A4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-3-diccionarios-claves-valores-y-acceso-seguro" "Ir a 4.3"
    SEC --> A4_4["4.4. Conjuntos y frozenset"]
    click A4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-4-conjuntos-y-frozenset" "Ir a 4.4"
    SEC --> A4_5["4.5. Indexación y slicing"]
    click A4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-5-indexacion-y-slicing" "Ir a 4.5"
    SEC --> A4_6["4.6. Packing, unpacking y operador estrella"]
    click A4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-6-packing-unpacking-y-operador-estrella" "Ir a 4.6"
    SEC --> A4_7["4.7. Comprehensions de listas, conjuntos y diccionarios"]
    click A4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-7-comprehensions-de-listas-conjuntos-y-diccionarios" "Ir a 4.7"
    SEC --> A4_8["4.8. collections: deque, Counter, defaultdict y namedtuple"]
    click A4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-8-collections-deque-counter-defaultdict-y-namedtuple" "Ir a 4.8"
    SEC --> A4_9["4.9. Elegir estructura y razonar sobre complejidad"]
    click A4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-9-elegir-estructura-y-razonar-sobre-complejidad" "Ir a 4.9"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir al apartado 4"
```

---

<a id="4-1-listas-creacion-acceso-y-metodos"></a>

## 4.1. Listas: creación, acceso y métodos

> Una lista es una secuencia mutable y ordenada, adecuada cuando la colección cambia durante el programa.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["4. Colecciones y estructuras de datos fundamentales"] --> A["4.1. Listas: creación, acceso y métodos"]
    A --> C1["list"]
    A --> C2["append"]
    A --> C3["extend"]
    A --> C4["insert"]
    A --> C5["pop"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-1-listas-creacion-acceso-y-metodos" "Ir a 4.1"
```

---

### 4.1.1. Objetivo e idea principal

Las listas almacenan referencias a objetos y pueden mezclar tipos, aunque en programas bien diseñados suele ser más claro mantener colecciones conceptualmente homogéneas. `append` añade un objeto; `extend` incorpora los elementos de otro iterable. `pop` elimina y devuelve un elemento.

Insertar o borrar al principio implica desplazar elementos y puede ser costoso. Si el problema exige una cola con operaciones frecuentes en ambos extremos, `collections.deque` suele ser una estructura más adecuada.

### 4.1.2. Ejemplo mínimo

```python
medidas = [0.4, 0.6, 0.8]
medidas.append(1.0)
medidas.extend([1.2, 1.4])
ultimo = medidas.pop()

print(medidas)
print(ultimo)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 4.1.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [std::vector y contenedores secuenciales en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 4.1.4. Código explicativo previsto

`04_01_listas_creacion_acceso_y_metodos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Listas: creación, acceso y métodos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 4.1.5. Ideas importantes

- **list** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **append** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **extend** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **insert** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **pop** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una lista es una secuencia mutable y ordenada, adecuada cuando la colección cambia durante el programa.

### 4.1.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Confundir `append(lista)` con `extend(lista)`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Eliminar elementos mientras se recorre la misma lista sin plan. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar una lista como cola intensiva por el extremo izquierdo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 4.1.7. Ejercicio propuesto

Dado un flujo de valores, conserva los cinco últimos utilizando primero una lista; después compara la idea con `deque(maxlen=5)`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 4.1.8. Mini resumen

Una lista es una secuencia mutable y ordenada, adecuada cuando la colección cambia durante el programa. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 4.1.9. Conexiones con otros apartados

- [4.2. Tuplas y registros inmutables simples](#4-2-tuplas-y-registros-inmutables-simples): siguiente paso dentro del mismo bloque.
- [std::vector y contenedores secuenciales en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="4-2-tuplas-y-registros-inmutables-simples"></a>

## 4.2. Tuplas y registros inmutables simples

> Una tupla es una secuencia inmutable que expresa una agrupación fija de valores.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["4. Colecciones y estructuras de datos fundamentales"] --> A["4.2. Tuplas y registros inmutables simples"]
    A --> C1["tuple"]
    A --> C2["inmutabilidad"]
    A --> C3["packing"]
    A --> C4["unpacking"]
    A --> C5["retorno múltiple"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-2-tuplas-y-registros-inmutables-simples" "Ir a 4.2"
```

---

### 4.2.1. Objetivo e idea principal

Las tuplas son útiles para coordenadas, resultados múltiples y claves compuestas cuando sus elementos son hashables. La sintaxis de una tupla depende de la **coma**, no de los paréntesis: `(5,)` es una tupla de un elemento.

Retornar `a, b` desde una función crea conceptualmente una tupla que luego puede desempaquetarse. Para registros con muchos campos y significado estable puede ser más claro utilizar `NamedTuple` o `dataclass`.

### 4.2.2. Ejemplo mínimo

```python
pose_2d = (1.2, 0.8, 1.57)
x, y, theta = pose_2d
print(x, y, theta)

un_elemento = (5,)
print(type(un_elemento))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 4.2.3. Código explicativo previsto

`04_02_tuplas_y_registros_inmutables_simples.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Tuplas y registros inmutables simples** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 4.2.4. Ideas importantes

- **tuple** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **inmutabilidad** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **packing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **unpacking** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **retorno múltiple** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una tupla es una secuencia inmutable que expresa una agrupación fija de valores.

### 4.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Olvidar la coma en una tupla de un elemento. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar índices crípticos para registros con muchos campos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Creer que la tupla vuelve inmutables a sus objetos internos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 4.2.6. Ejercicio propuesto

Representa una coordenada RGB como tupla y escribe una función que devuelva mínimo y máximo como dos valores.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 4.2.7. Mini resumen

Una tupla es una secuencia inmutable que expresa una agrupación fija de valores. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 4.2.8. Conexiones con otros apartados

- [4.1. Listas: creación, acceso y métodos](#4-1-listas-creacion-acceso-y-metodos): concepto anterior dentro del mismo bloque.
- [4.3. Diccionarios: claves, valores y acceso seguro](#4-3-diccionarios-claves-valores-y-acceso-seguro): siguiente paso dentro del mismo bloque.

---
<a id="4-3-diccionarios-claves-valores-y-acceso-seguro"></a>

## 4.3. Diccionarios: claves, valores y acceso seguro

> Un diccionario asocia claves hashables con valores y preserva el orden de inserción.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["4. Colecciones y estructuras de datos fundamentales"] --> A["4.3. Diccionarios: claves, valores y acceso seguro"]
    A --> C1["dict"]
    A --> C2["clave"]
    A --> C3["valor"]
    A --> C4["get"]
    A --> C5["items"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-3-diccionarios-claves-valores-y-acceso-seguro" "Ir a 4.3"
```

---

### 4.3.1. Objetivo e idea principal

Los diccionarios permiten acceso promedio muy rápido por clave. Iterar un diccionario recorre las claves; `items()` produce pares clave-valor. `get` es útil cuando la ausencia de una clave es un caso esperado y existe un valor por defecto razonable.

No todas las ausencias deben ocultarse con `get`: si una clave es obligatoria, dejar que aparezca `KeyError` o validar explícitamente puede revelar antes un error de configuración.

### 4.3.2. Ejemplo mínimo

```python
config = {
    "frecuencia_hz": 100,
    "frame": "base_link",
    "activo": True,
}

for clave, valor in config.items():
    print(clave, valor)

modo = config.get("modo", "normal")
print(modo)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 4.3.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [std::map/std::unordered_map en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 4.3.4. Código explicativo previsto

`04_03_diccionarios_claves_valores_y_acceso_seguro.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Diccionarios: claves, valores y acceso seguro** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 4.3.5. Ideas importantes

- **dict** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **clave** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **valor** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **get** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **items** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un diccionario asocia claves hashables con valores y preserva el orden de inserción.

### 4.3.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `get` para ocultar accidentalmente una clave obligatoria. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Elegir claves mutables. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir orden de inserción con orden alfabético. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 4.3.7. Ejercicio propuesto

Crea un diccionario de configuración, valida dos claves obligatorias y proporciona un valor por defecto para una opcional.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 4.3.8. Mini resumen

Un diccionario asocia claves hashables con valores y preserva el orden de inserción. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 4.3.9. Conexiones con otros apartados

- [4.2. Tuplas y registros inmutables simples](#4-2-tuplas-y-registros-inmutables-simples): concepto anterior dentro del mismo bloque.
- [4.4. Conjuntos y frozenset](#4-4-conjuntos-y-frozenset): siguiente paso dentro del mismo bloque.
- [std::map/std::unordered_map en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="4-4-conjuntos-y-frozenset"></a>

## 4.4. Conjuntos y frozenset

> Un conjunto representa elementos únicos y facilita pertenencia, unión, intersección y diferencia.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["4. Colecciones y estructuras de datos fundamentales"] --> A["4.4. Conjuntos y frozenset"]
    A --> C1["set"]
    A --> C2["frozenset"]
    A --> C3["unión"]
    A --> C4["intersección"]
    A --> C5["pertenencia"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-4-conjuntos-y-frozenset" "Ir a 4.4"
```

---

### 4.4.1. Objetivo e idea principal

Los conjuntos son apropiados cuando importa **qué elementos están presentes**, no cuántas veces aparecen ni su posición. `frozenset` es la variante inmutable y hashable. Las operaciones de conjuntos pueden expresar relaciones de forma mucho más directa que bucles manuales.

No debe dependerse del orden visual de un `set`; si el resultado requiere orden, habrá que ordenarlo explícitamente o elegir otra estructura.

### 4.4.2. Ejemplo mínimo

```python
detectados = {"imu", "lidar", "gps"}
requeridos = {"imu", "gps"}

print(requeridos <= detectados)
print(detectados - requeridos)
print("lidar" in detectados)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 4.4.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [std::set/std::unordered_set en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 4.4.4. Código explicativo previsto

`04_04_conjuntos_y_frozenset.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Conjuntos y frozenset** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 4.4.5. Ideas importantes

- **set** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **frozenset** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **unión** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **intersección** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **pertenencia** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un conjunto representa elementos únicos y facilita pertenencia, unión, intersección y diferencia.

### 4.4.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Esperar un orden estable de presentación como parte de la API. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar un set cuando los duplicados tienen significado. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Intentar introducir objetos no hashables como listas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 4.4.7. Ejercicio propuesto

Compara dos conjuntos de sensores y calcula comunes, faltantes y adicionales.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 4.4.8. Mini resumen

Un conjunto representa elementos únicos y facilita pertenencia, unión, intersección y diferencia. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 4.4.9. Conexiones con otros apartados

- [4.3. Diccionarios: claves, valores y acceso seguro](#4-3-diccionarios-claves-valores-y-acceso-seguro): concepto anterior dentro del mismo bloque.
- [4.5. Indexación y slicing](#4-5-indexacion-y-slicing): siguiente paso dentro del mismo bloque.
- [std::set/std::unordered_set en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="4-5-indexacion-y-slicing"></a>

## 4.5. Indexación y slicing

> El slicing permite seleccionar subsecuencias mediante `inicio:fin:paso` y funciona en muchas secuencias.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["4. Colecciones y estructuras de datos fundamentales"] --> A["4.5. Indexación y slicing"]
    A --> C1["índice"]
    A --> C2["slice"]
    A --> C3["paso"]
    A --> C4["índices negativos"]
    A --> C5["copia"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-5-indexacion-y-slicing" "Ir a 4.5"
```

---

### 4.5.1. Objetivo e idea principal

El extremo final de un slice no se incluye. Los índices negativos cuentan desde el final y un paso negativo permite invertir. En listas, un slice normal produce una nueva lista superficial; en NumPy la misma sintaxis puede producir **vistas**, por lo que más adelante se remarcará la diferencia.

La notación compacta debe utilizarse cuando realmente mejora la lectura. Un slice con muchos números mágicos puede requerir nombres intermedios o constantes.

### 4.5.2. Ejemplo mínimo

```python
datos = [10, 20, 30, 40, 50, 60]

print(datos[1:4])
print(datos[-2:])
print(datos[::2])
print(datos[::-1])
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 4.5.3. Código explicativo previsto

`04_05_indexacion_y_slicing.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Indexación y slicing** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 4.5.4. Ideas importantes

- **índice** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **slice** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **paso** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **índices negativos** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **copia** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: El slicing permite seleccionar subsecuencias mediante `inicio:fin:paso` y funciona en muchas secuencias.

### 4.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Olvidar que el límite derecho es exclusivo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir slice de lista con vista de NumPy. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Escribir índices numéricos difíciles de interpretar. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 4.5.6. Ejercicio propuesto

Extrae de una lista los elementos pares de posición, los tres últimos y una versión invertida sin modificar la original.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 4.5.7. Mini resumen

El slicing permite seleccionar subsecuencias mediante `inicio:fin:paso` y funciona en muchas secuencias. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 4.5.8. Conexiones con otros apartados

- [4.4. Conjuntos y frozenset](#4-4-conjuntos-y-frozenset): concepto anterior dentro del mismo bloque.
- [4.6. Packing, unpacking y operador estrella](#4-6-packing-unpacking-y-operador-estrella): siguiente paso dentro del mismo bloque.

---
<a id="4-6-packing-unpacking-y-operador-estrella"></a>

## 4.6. Packing, unpacking y operador estrella

> El desempaquetado asigna estructuras completas de forma declarativa y el operador `*` recoge o expande elementos.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["4. Colecciones y estructuras de datos fundamentales"] --> A["4.6. Packing, unpacking y operador estrella"]
    A --> C1["packing"]
    A --> C2["unpacking"]
    A --> C3["*"]
    A --> C4["resto"]
    A --> C5["intercambio"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-6-packing-unpacking-y-operador-estrella" "Ir a 4.6"
```

---

### 4.6.1. Objetivo e idea principal

Python permite desempaquetar cualquier iterable con el número adecuado de elementos. La forma `primero, *centro, ultimo = datos` captura una parte variable. También se puede expandir una secuencia dentro de otra o en una llamada a función.

El intercambio `a, b = b, a` evita una variable temporal explícita y expresa directamente la intención.

### 4.6.2. Ejemplo mínimo

```python
datos = [1, 2, 3, 4, 5]
primero, *centro, ultimo = datos
print(primero, centro, ultimo)

a, b = 10, 20
a, b = b, a
print(a, b)

combinada = [0, *datos, 6]
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 4.6.3. Código explicativo previsto

`04_06_packing_unpacking_y_operador_estrella.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Packing, unpacking y operador estrella** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 4.6.4. Ideas importantes

- **packing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **unpacking** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- ***** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **resto** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **intercambio** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: El desempaquetado asigna estructuras completas de forma declarativa y el operador `*` recoge o expande elementos.

### 4.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Desempaquetar sin conocer la forma de los datos externos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Abusar de estrellas anidadas hasta perder legibilidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir `*args` de funciones con multiplicación. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 4.6.6. Ejercicio propuesto

Desempaqueta una secuencia de al menos cuatro elementos en primero, intermedios y último.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 4.6.7. Mini resumen

El desempaquetado asigna estructuras completas de forma declarativa y el operador `*` recoge o expande elementos. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 4.6.8. Conexiones con otros apartados

- [4.5. Indexación y slicing](#4-5-indexacion-y-slicing): concepto anterior dentro del mismo bloque.
- [4.7. Comprehensions de listas, conjuntos y diccionarios](#4-7-comprehensions-de-listas-conjuntos-y-diccionarios): siguiente paso dentro del mismo bloque.

---
<a id="4-7-comprehensions-de-listas-conjuntos-y-diccionarios"></a>

## 4.7. Comprehensions de listas, conjuntos y diccionarios

> Las comprehensions combinan transformación y filtrado en una construcción compacta y Pythonic.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["4. Colecciones y estructuras de datos fundamentales"] --> A["4.7. Comprehensions de listas, conjuntos y diccionarios"]
    A --> C1["list comprehension"]
    A --> C2["dict comprehension"]
    A --> C3["set comprehension"]
    A --> C4["filtro"]
    A --> C5["transformación"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-7-comprehensions-de-listas-conjuntos-y-diccionarios" "Ir a 4.7"
```

---

### 4.7.1. Objetivo e idea principal

Una comprehension es excelente para una transformación simple. Puede incluir condiciones y bucles anidados, pero a partir de cierto nivel de complejidad un bucle explícito comunica mejor el algoritmo. Las comprehensions crean la colección completa; una expresión generadora, que se verá después, produce elementos de forma perezosa.

El objetivo no es minimizar líneas, sino expresar claramente una relación entre entrada y salida.

### 4.7.2. Ejemplo mínimo

```python
valores = [-2, -1, 0, 1, 2, 3]
cuadrados_positivos = [x**2 for x in valores if x > 0]
mapa = {x: x**2 for x in valores}
unicos_abs = {abs(x) for x in valores}

print(cuadrados_positivos)
print(mapa)
print(unicos_abs)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 4.7.3. Código explicativo previsto

`04_07_comprehensions_de_listas_conjuntos_y_diccionarios.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Comprehensions de listas, conjuntos y diccionarios** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 4.7.4. Ideas importantes

- **list comprehension** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **dict comprehension** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **set comprehension** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **filtro** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **transformación** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las comprehensions combinan transformación y filtrado en una construcción compacta y Pythonic.

### 4.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear comprehensions con múltiples condiciones difíciles de leer. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usarlas solo por ahorrar líneas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir una comprehension con un generador por los delimitadores. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 4.7.6. Ejercicio propuesto

Reescribe un bucle que filtra temperaturas válidas y las convierte de Celsius a Kelvin usando una comprehension.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 4.7.7. Mini resumen

Las comprehensions combinan transformación y filtrado en una construcción compacta y Pythonic. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 4.7.8. Conexiones con otros apartados

- [4.6. Packing, unpacking y operador estrella](#4-6-packing-unpacking-y-operador-estrella): concepto anterior dentro del mismo bloque.
- [4.8. collections: deque, Counter, defaultdict y namedtuple](#4-8-collections-deque-counter-defaultdict-y-namedtuple): siguiente paso dentro del mismo bloque.

---
<a id="4-8-collections-deque-counter-defaultdict-y-namedtuple"></a>

## 4.8. collections: deque, Counter, defaultdict y namedtuple

> La biblioteca estándar ofrece estructuras especializadas que evitan reinventar patrones comunes.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["4. Colecciones y estructuras de datos fundamentales"] --> A["4.8. collections: deque, Counter, defaultdict y namedtuple"]
    A --> C1["deque"]
    A --> C2["Counter"]
    A --> C3["defaultdict"]
    A --> C4["namedtuple"]
    A --> C5["colecciones<br/>especializadas"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-8-collections-deque-counter-defaultdict-y-namedtuple" "Ir a 4.8"
```

---

### 4.8.1. Objetivo e idea principal

`deque` es eficiente en ambos extremos; `Counter` cuenta ocurrencias; `defaultdict` crea automáticamente valores por defecto mediante una factoría; `namedtuple` añade nombres de campo a una tupla. Elegir una estructura especializada puede reducir código y hacer explícita la intención.

`defaultdict` debe utilizarse sabiendo que acceder a una clave inexistente mediante `[]` puede crearla, lo cual no siempre es deseado.

### 4.8.2. Ejemplo mínimo

```python
from collections import Counter, deque

ventana = deque(maxlen=3)
for x in [1, 2, 3, 4]:
    ventana.append(x)
print(list(ventana))

conteo = Counter(["ok", "ok", "error", "ok"])
print(conteo.most_common())
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 4.8.3. Código explicativo previsto

`04_08_collections_deque_counter_defaultdict_y_namedtuple.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **collections: deque, Counter, defaultdict y namedtuple** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 4.8.4. Ideas importantes

- **deque** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Counter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **defaultdict** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **namedtuple** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **colecciones especializadas** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: La biblioteca estándar ofrece estructuras especializadas que evitan reinventar patrones comunes.

### 4.8.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Reimplementar una cola con `list.pop(0)` repetidamente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Olvidar que `defaultdict` puede crear claves al acceder. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `namedtuple` cuando un `dataclass` complejo sería más expresivo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 4.8.6. Ejercicio propuesto

Cuenta estados de una secuencia con `Counter` y conserva una ventana deslizante con `deque(maxlen=...)`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 4.8.7. Mini resumen

La biblioteca estándar ofrece estructuras especializadas que evitan reinventar patrones comunes. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 4.8.8. Conexiones con otros apartados

- [4.7. Comprehensions de listas, conjuntos y diccionarios](#4-7-comprehensions-de-listas-conjuntos-y-diccionarios): concepto anterior dentro del mismo bloque.
- [4.9. Elegir estructura y razonar sobre complejidad](#4-9-elegir-estructura-y-razonar-sobre-complejidad): siguiente paso dentro del mismo bloque.

---
<a id="4-9-elegir-estructura-y-razonar-sobre-complejidad"></a>

## 4.9. Elegir estructura y razonar sobre complejidad

> La elección entre list, dict y set depende de operaciones dominantes, semántica y tamaño.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["4. Colecciones y estructuras de datos fundamentales"] --> A["4.9. Elegir estructura y razonar sobre complejidad"]
    A --> C1["complejidad"]
    A --> C2["O(1)"]
    A --> C3["O(n)"]
    A --> C4["búsqueda"]
    A --> C5["memoria"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-9-elegir-estructura-y-razonar-sobre-complejidad" "Ir a 4.9"
```

---

### 4.9.1. Objetivo e idea principal

Buscar pertenencia en una lista requiere recorrer elementos en el caso general; en un set o dict la búsqueda promedio por hash suele ser constante. Acceder por índice a una lista es directo; mantener orden y duplicados hace que un set no sea sustituto universal.

La notación Big-O describe crecimiento asintótico, no el tiempo exacto. Para tamaños pequeños la claridad puede dominar; para datos grandes conviene conocer el patrón de acceso y después medir cuando el rendimiento importe.

### 4.9.2. Ejemplo mínimo

```python
lista = list(range(1000))
conjunto = set(lista)

print(999 in lista)
print(999 in conjunto)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 4.9.3. Código explicativo previsto

`04_09_elegir_estructura_y_razonar_sobre_complejidad.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Elegir estructura y razonar sobre complejidad** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 4.9.4. Ideas importantes

- **complejidad** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **O(1)** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **O(n)** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **búsqueda** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **memoria** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: La elección entre list, dict y set depende de operaciones dominantes, semántica y tamaño.

### 4.9.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Elegir estructura únicamente por una tabla de complejidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ignorar memoria y orden. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Optimizar sin medir cuando el tamaño real es pequeño. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 4.9.6. Ejercicio propuesto

Para cada caso —cola, conjunto de IDs únicos, configuración clave-valor y secuencia ordenada— elige una estructura y justifica la decisión.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 4.9.7. Mini resumen

La elección entre list, dict y set depende de operaciones dominantes, semántica y tamaño. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 4.9.8. Conexiones con otros apartados

- [4.8. collections: deque, Counter, defaultdict y namedtuple](#4-8-collections-deque-counter-defaultdict-y-namedtuple): concepto anterior dentro del mismo bloque.

---

<a id="5-funciones-ambito-y-programacion-funcional"></a>

# 5. Funciones, ámbito y programación funcional

Las funciones permiten crear unidades reutilizables con una interfaz clara. Este bloque cubre parámetros modernos, `*args`/`**kwargs`, reglas LEGB, closures, `lambda`, funciones como objetos y recursividad. También se introduce el error clásico de los argumentos mutables por defecto.

## 📚 Bibliografía y enlaces de interés

- [Defining Functions](https://docs.python.org/3.14/tutorial/controlflow.html#defining-functions)
- [More on Defining Functions](https://docs.python.org/3.14/tutorial/controlflow.html#more-on-defining-functions)
- [Execution model](https://docs.python.org/3.14/reference/executionmodel.html)
- [functools](https://docs.python.org/3.14/library/functools.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    SEC["5. Funciones, ámbito y programación funcional"]
    SEC --> A5_1["5.1. Definir funciones, parámetros y return"]
    click A5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-1-definir-funciones-parametros-y-return" "Ir a 5.1"
    SEC --> A5_2["5.2. Parámetros posicionales, nombrados, posicional-only y keyword-only"]
    click A5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-2-parametros-posicionales-nombrados-posicional-only-y-keyword-only" "Ir a 5.2"
    SEC --> A5_3["5.3. Valores por defecto y trampa de los mutables"]
    click A5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-3-valores-por-defecto-y-trampa-de-los-mutables" "Ir a 5.3"
    SEC --> A5_4["5.4. *args, **kwargs y desempaquetado en llamadas"]
    click A5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-4-starargs-starstarkwargs-y-desempaquetado-en-llamadas" "Ir a 5.4"
    SEC --> A5_5["5.5. Ámbito LEGB, global y nonlocal"]
    click A5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-5-ambito-legb-global-y-nonlocal" "Ir a 5.5"
    SEC --> A5_6["5.6. Funciones como objetos, lambda y orden superior"]
    click A5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-6-funciones-como-objetos-lambda-y-orden-superior" "Ir a 5.6"
    SEC --> A5_7["5.7. Closures y factorías de funciones"]
    click A5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-7-closures-y-factorias-de-funciones" "Ir a 5.7"
    SEC --> A5_8["5.8. Recursividad y sus límites prácticos"]
    click A5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-8-recursividad-y-sus-limites-practicos" "Ir a 5.8"
    SEC --> A5_9["5.9. Docstrings y anotaciones como contrato legible"]
    click A5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-9-docstrings-y-anotaciones-como-contrato-legible" "Ir a 5.9"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir al apartado 5"
```

---

<a id="5-1-definir-funciones-parametros-y-return"></a>

## 5.1. Definir funciones, parámetros y return

> Una función encapsula una operación y define un contrato entre entradas, comportamiento y salida.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["5. Funciones, ámbito y programación funcional"] --> A["5.1. Definir funciones, parámetros y return"]
    A --> C1["def"]
    A --> C2["parámetro"]
    A --> C3["argumento"]
    A --> C4["return"]
    A --> C5["contrato"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-1-definir-funciones-parametros-y-return" "Ir a 5.1"
```

---

### 5.1.1. Objetivo e idea principal

`def` crea un objeto función y enlaza su nombre. Si no se ejecuta un `return` explícito, la función devuelve `None`. Las funciones deberían tener responsabilidades coherentes y nombres que describan su propósito.

Separar cálculo de entrada/salida suele facilitar pruebas. Una función que recibe datos y devuelve un resultado es más reusable que otra que lee teclado, calcula y además imprime todo internamente.

### 5.1.2. Ejemplo mínimo

```python
def media(valores):
    if not valores:
        raise ValueError("Se necesita al menos un valor")
    return sum(valores) / len(valores)

resultado = media([2.0, 3.0, 7.0])
print(resultado)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 5.1.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Funciones en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 5.1.4. Código explicativo previsto

`05_01_definir_funciones_parametros_y_return.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Definir funciones, parámetros y return** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 5.1.5. Ideas importantes

- **def** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **parámetro** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **argumento** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **return** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **contrato** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una función encapsula una operación y define un contrato entre entradas, comportamiento y salida.

### 5.1.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Olvidar el caso vacío. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Imprimir dentro de una función cuando debería devolver el resultado. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear funciones enormes con varias responsabilidades. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 5.1.7. Ejercicio propuesto

Escribe una función pura que convierta una lista de grados a radianes y otra función separada que formatee el resultado.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 5.1.8. Mini resumen

Una función encapsula una operación y define un contrato entre entradas, comportamiento y salida. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 5.1.9. Conexiones con otros apartados

- [5.2. Parámetros posicionales, nombrados, posicional-only y keyword-only](#5-2-parametros-posicionales-nombrados-posicional-only-y-keyword-only): siguiente paso dentro del mismo bloque.
- [Funciones en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="5-2-parametros-posicionales-nombrados-posicional-only-y-keyword-only"></a>

## 5.2. Parámetros posicionales, nombrados, posicional-only y keyword-only

> Python permite diseñar con precisión cómo debe llamarse una función.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["5. Funciones, ámbito y programación funcional"] --> A["5.2. Parámetros posicionales, nombrados, posicional-only y keyword-only"]
    A --> C1["positional"]
    A --> C2["keyword"]
    A --> C3["/"]
    A --> C4["*"]
    A --> C5["API"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-2-parametros-posicionales-nombrados-posicional-only-y-keyword-only" "Ir a 5.2"
```

---

### 5.2.1. Objetivo e idea principal

Los parámetros antes de `/` son solo posicionales; los situados después de `*` son solo nombrados. Estas herramientas son especialmente útiles al diseñar APIs, porque permiten hacer explícitos argumentos cuyo significado sería ambiguo por posición.

No hace falta utilizarlas en cada función. Su valor aparece cuando la firma pública gana estabilidad o claridad.

### 5.2.2. Ejemplo mínimo

```python
def limitar(valor, minimo=0.0, maximo=1.0, /):
    return max(minimo, min(valor, maximo))


def configurar(nombre, *, frecuencia_hz=100, activo=True):
    return {"nombre": nombre, "frecuencia_hz": frecuencia_hz, "activo": activo}

print(configurar("imu", frecuencia_hz=200))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 5.2.3. Código explicativo previsto

`05_02_parametros_posicionales_nombrados_posicional_only_y_.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Parámetros posicionales, nombrados, posicional-only y keyword-only** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 5.2.4. Ideas importantes

- **positional** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **keyword** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **/** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- ***** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **API** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python permite diseñar con precisión cómo debe llamarse una función.

### 5.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear firmas excesivamente sofisticadas para funciones locales pequeñas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar muchos booleanos posicionales ilegibles. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Cambiar una API pública sin considerar llamadas existentes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 5.2.6. Ejercicio propuesto

Diseña una función de configuración con dos argumentos keyword-only y demuestra una llamada correcta y una incorrecta.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 5.2.7. Mini resumen

Python permite diseñar con precisión cómo debe llamarse una función. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 5.2.8. Conexiones con otros apartados

- [5.1. Definir funciones, parámetros y return](#5-1-definir-funciones-parametros-y-return): concepto anterior dentro del mismo bloque.
- [5.3. Valores por defecto y trampa de los mutables](#5-3-valores-por-defecto-y-trampa-de-los-mutables): siguiente paso dentro del mismo bloque.

---
<a id="5-3-valores-por-defecto-y-trampa-de-los-mutables"></a>

## 5.3. Valores por defecto y trampa de los mutables

> Los valores por defecto se evalúan cuando se define la función, no en cada llamada.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["5. Funciones, ámbito y programación funcional"] --> A["5.3. Valores por defecto y trampa de los mutables"]
    A --> C1["default"]
    A --> C2["mutable"]
    A --> C3["None"]
    A --> C4["estado compartido"]
    A --> C5["sentinel"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-3-valores-por-defecto-y-trampa-de-los-mutables" "Ir a 5.3"
```

---

### 5.3.1. Objetivo e idea principal

El clásico `def f(datos=[]):` crea una única lista compartida por todas las llamadas que usan el valor por defecto. A veces ese estado persistente sería intencionado, pero normalmente es un bug. El patrón habitual utiliza `None` como centinela y crea el objeto dentro de la función.

Para casos donde `None` es un valor válido puede usarse un objeto centinela privado.

### 5.3.2. Ejemplo mínimo

```python
def agregar(valor, datos=None):
    if datos is None:
        datos = []
    datos.append(valor)
    return datos

print(agregar(1))
print(agregar(2))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 5.3.3. Código explicativo previsto

`05_03_valores_por_defecto_y_trampa_de_los_mutables.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Valores por defecto y trampa de los mutables** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 5.3.4. Ideas importantes

- **default** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **mutable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **None** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **estado compartido** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **sentinel** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Los valores por defecto se evalúan cuando se define la función, no en cada llamada.

### 5.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar listas o diccionarios mutables como defaults sin intención. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Cambiar un default esperando que se reevalúe en cada llamada. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `None` como centinela cuando también es un dato significativo sin distinguir casos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 5.3.6. Ejercicio propuesto

Implementa primero la versión incorrecta con `[]`, observa el estado compartido y corrígela usando un centinela.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 5.3.7. Mini resumen

Los valores por defecto se evalúan cuando se define la función, no en cada llamada. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 5.3.8. Conexiones con otros apartados

- [5.2. Parámetros posicionales, nombrados, posicional-only y keyword-only](#5-2-parametros-posicionales-nombrados-posicional-only-y-keyword-only): concepto anterior dentro del mismo bloque.
- [5.4. *args, **kwargs y desempaquetado en llamadas](#5-4-starargs-starstarkwargs-y-desempaquetado-en-llamadas): siguiente paso dentro del mismo bloque.

---
<a id="5-4-starargs-starstarkwargs-y-desempaquetado-en-llamadas"></a>

## 5.4. *args, **kwargs y desempaquetado en llamadas

> `*args` agrupa argumentos posicionales extra y `**kwargs` agrupa argumentos nombrados extra.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["5. Funciones, ámbito y programación funcional"] --> A["5.4. *args, **kwargs y desempaquetado en llamadas"]
    A --> C1["*args"]
    A --> C2["**kwargs"]
    A --> C3["unpacking"]
    A --> C4["firma"]
    A --> C5["delegación"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-4-starargs-starstarkwargs-y-desempaquetado-en-llamadas" "Ir a 5.4"
```

---

### 5.4.1. Objetivo e idea principal

Estas construcciones resultan útiles en wrappers, decoradores y funciones que delegan llamadas. No deben utilizarse para esconder una API mal definida. El desempaquetado también funciona en sentido contrario: una secuencia puede expandirse con `*` y un diccionario con `**` al invocar otra función.

Dentro de la función, `args` es una tupla y `kwargs` es un diccionario.

### 5.4.2. Ejemplo mínimo

```python
def registrar(evento, *valores, nivel="INFO", **metadatos):
    print(evento, valores, nivel, metadatos)

opciones = {"nivel": "DEBUG", "sensor": "imu"}
registrar("muestra", 1, 2, 3, **opciones)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 5.4.3. Código explicativo previsto

`05_04_starargs_starstarkwargs_y_desempaquetado_en_llamadas.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de ***args, **kwargs y desempaquetado en llamadas** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 5.4.4. Ideas importantes

- ***args** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- ****kwargs** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **unpacking** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **firma** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **delegación** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `*args` agrupa argumentos posicionales extra y `**kwargs` agrupa argumentos nombrados extra.

### 5.4.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `*args/**kwargs` para no pensar una firma. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Pasar claves duplicadas al combinar argumentos explícitos y `**dict`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Perder documentación de parámetros importantes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 5.4.6. Ejercicio propuesto

Crea un wrapper que registre el nombre de una función y reenvíe todos sus argumentos.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 5.4.7. Mini resumen

`*args` agrupa argumentos posicionales extra y `**kwargs` agrupa argumentos nombrados extra. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 5.4.8. Conexiones con otros apartados

- [5.3. Valores por defecto y trampa de los mutables](#5-3-valores-por-defecto-y-trampa-de-los-mutables): concepto anterior dentro del mismo bloque.
- [5.5. Ámbito LEGB, global y nonlocal](#5-5-ambito-legb-global-y-nonlocal): siguiente paso dentro del mismo bloque.

---
<a id="5-5-ambito-legb-global-y-nonlocal"></a>

## 5.5. Ámbito LEGB, global y nonlocal

> La resolución de nombres sigue aproximadamente Local → Enclosing → Global → Builtins.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["5. Funciones, ámbito y programación funcional"] --> A["5.5. Ámbito LEGB, global y nonlocal"]
    A --> C1["LEGB"]
    A --> C2["scope"]
    A --> C3["global"]
    A --> C4["nonlocal"]
    A --> C5["namespace"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-5-ambito-legb-global-y-nonlocal" "Ir a 5.5"
```

---

### 5.5.1. Objetivo e idea principal

Una asignación dentro de una función hace local ese nombre salvo declaración `global` o `nonlocal`. `nonlocal` actúa sobre un ámbito envolvente de una función anidada; `global` apunta al namespace del módulo. Ambas palabras son herramientas válidas, pero un diseño con mucho estado global suele ser más difícil de probar y razonar.

Los namespaces son mappings conceptuales de nombres a objetos. Entenderlos ayuda a interpretar imports, closures y clases.

### 5.5.2. Ejemplo mínimo

```python
contador_global = 0

def crear_contador():
    valor = 0

    def incrementar():
        nonlocal valor
        valor += 1
        return valor

    return incrementar

contador = crear_contador()
print(contador(), contador())
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 5.5.3. Código explicativo previsto

`05_05_ambito_legb_global_y_nonlocal.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Ámbito LEGB, global y nonlocal** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 5.5.4. Ideas importantes

- **LEGB** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **scope** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **global** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **nonlocal** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **namespace** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: La resolución de nombres sigue aproximadamente Local → Enclosing → Global → Builtins.

### 5.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Modificar globales desde muchas funciones. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir `nonlocal` con `global`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No entender por qué una asignación convierte un nombre en local. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 5.5.6. Ejercicio propuesto

Escribe una closure que mantenga un acumulador con `nonlocal` y después plantea cómo se modelaría con una clase.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 5.5.7. Mini resumen

La resolución de nombres sigue aproximadamente Local → Enclosing → Global → Builtins. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 5.5.8. Conexiones con otros apartados

- [5.4. *args, **kwargs y desempaquetado en llamadas](#5-4-starargs-starstarkwargs-y-desempaquetado-en-llamadas): concepto anterior dentro del mismo bloque.
- [5.6. Funciones como objetos, lambda y orden superior](#5-6-funciones-como-objetos-lambda-y-orden-superior): siguiente paso dentro del mismo bloque.

---
<a id="5-6-funciones-como-objetos-lambda-y-orden-superior"></a>

## 5.6. Funciones como objetos, lambda y orden superior

> Las funciones pueden almacenarse, pasarse como argumentos y devolverse.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["5. Funciones, ámbito y programación funcional"] --> A["5.6. Funciones como objetos, lambda y orden superior"]
    A --> C1["first-class"]
    A --> C2["lambda"]
    A --> C3["callable"]
    A --> C4["higher-order"]
    A --> C5["key function"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-6-funciones-como-objetos-lambda-y-orden-superior" "Ir a 5.6"
```

---

### 5.6.1. Objetivo e idea principal

Esta propiedad permite callbacks, estrategias y funciones de orden superior. `lambda` crea una función anónima limitada a una expresión; es apropiada para transformaciones pequeñas, especialmente como argumento `key`. Para lógica con varias decisiones, `def` y un nombre suelen ser preferibles.

Muchas tareas que en otros lenguajes requieren clases específicas pueden resolverse con una simple función callable.

### 5.6.2. Ejemplo mínimo

```python
medidas = [
    {"sensor": "B", "valor": 2.0},
    {"sensor": "A", "valor": 5.0},
]

ordenadas = sorted(medidas, key=lambda m: m["sensor"])
print(ordenadas)


def aplicar(f, x):
    return f(x)

print(aplicar(abs, -4))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 5.6.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Lambdas y funciones objeto en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 5.6.4. Código explicativo previsto

`05_06_funciones_como_objetos_lambda_y_orden_superior.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Funciones como objetos, lambda y orden superior** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 5.6.5. Ideas importantes

- **first-class** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **lambda** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **callable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **higher-order** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **key function** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las funciones pueden almacenarse, pasarse como argumentos y devolverse.

### 5.6.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear lambdas largas o anidadas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `map/filter` por costumbre cuando una comprehension es más legible. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ocultar efectos laterales dentro de funciones pasadas como callbacks. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 5.6.7. Ejercicio propuesto

Ordena una lista de tuplas por el segundo campo usando `key` y después repítelo con una función nombrada.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 5.6.8. Mini resumen

Las funciones pueden almacenarse, pasarse como argumentos y devolverse. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 5.6.9. Conexiones con otros apartados

- [5.5. Ámbito LEGB, global y nonlocal](#5-5-ambito-legb-global-y-nonlocal): concepto anterior dentro del mismo bloque.
- [5.7. Closures y factorías de funciones](#5-7-closures-y-factorias-de-funciones): siguiente paso dentro del mismo bloque.
- [Lambdas y funciones objeto en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="5-7-closures-y-factorias-de-funciones"></a>

## 5.7. Closures y factorías de funciones

> Una closure conserva acceso a variables del entorno léxico donde fue creada.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["5. Funciones, ámbito y programación funcional"] --> A["5.7. Closures y factorías de funciones"]
    A --> C1["closure"]
    A --> C2["enclosing scope"]
    A --> C3["factoría"]
    A --> C4["estado"]
    A --> C5["nonlocal"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-7-closures-y-factorias-de-funciones" "Ir a 5.7"
```

---

### 5.7.1. Objetivo e idea principal

Las closures permiten parametrizar comportamiento sin crear necesariamente una clase. Una función interior “recuerda” los objetos que necesita aunque la función exterior haya terminado. Es una herramienta poderosa para decoradores y callbacks.

Cuando el estado crece, tiene múltiples operaciones o necesita una representación clara, una clase puede resultar más mantenible que una closure.

### 5.7.2. Ejemplo mínimo

```python
def crear_escalador(factor):
    def escalar(valor):
        return valor * factor
    return escalar

por_mil = crear_escalador(1000)
print(por_mil(1.25))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 5.7.3. Código explicativo previsto

`05_07_closures_y_factorias_de_funciones.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Closures y factorías de funciones** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 5.7.4. Ideas importantes

- **closure** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **enclosing scope** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **factoría** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **estado** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **nonlocal** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una closure conserva acceso a variables del entorno léxico donde fue creada.

### 5.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Capturar variables mutables sin advertir sus cambios. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear closures complejas difíciles de inspeccionar. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `nonlocal` para mantener un estado demasiado grande. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 5.7.6. Ejercicio propuesto

Construye una factoría que devuelva validadores de rango parametrizados por mínimo y máximo.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 5.7.7. Mini resumen

Una closure conserva acceso a variables del entorno léxico donde fue creada. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 5.7.8. Conexiones con otros apartados

- [5.6. Funciones como objetos, lambda y orden superior](#5-6-funciones-como-objetos-lambda-y-orden-superior): concepto anterior dentro del mismo bloque.
- [5.8. Recursividad y sus límites prácticos](#5-8-recursividad-y-sus-limites-practicos): siguiente paso dentro del mismo bloque.

---
<a id="5-8-recursividad-y-sus-limites-practicos"></a>

## 5.8. Recursividad y sus límites prácticos

> Una función recursiva se llama a sí misma; en Python no siempre es la estrategia más apropiada para iteraciones profundas.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["5. Funciones, ámbito y programación funcional"] --> A["5.8. Recursividad y sus límites prácticos"]
    A --> C1["recursión"]
    A --> C2["caso base"]
    A --> C3["stack"]
    A --> C4["RecursionError"]
    A --> C5["iteración"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-8-recursividad-y-sus-limites-practicos" "Ir a 5.8"
```

---

### 5.8.1. Objetivo e idea principal

Toda recursión necesita un caso base y un progreso hacia él. Python mantiene un límite de recursión para proteger la pila, por lo que algoritmos que alcanzan miles de niveles suelen implementarse iterativamente o con una pila explícita.

La recursión es natural para árboles y definiciones inductivas pequeñas. No existe optimización general de tail calls en CPython que permita asumir recursión ilimitada.

### 5.8.2. Ejemplo mínimo

```python
def factorial(n):
    if n < 0:
        raise ValueError("n debe ser no negativo")
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 5.8.3. Código explicativo previsto

`05_08_recursividad_y_sus_limites_practicos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Recursividad y sus límites prácticos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 5.8.4. Ideas importantes

- **recursión** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **caso base** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **stack** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **RecursionError** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **iteración** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una función recursiva se llama a sí misma; en Python no siempre es la estrategia más apropiada para iteraciones profundas.

### 5.8.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Olvidar el caso base. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar recursión profunda para un simple bucle lineal. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Suponer tail-call optimization. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 5.8.6. Ejercicio propuesto

Implementa factorial iterativo y recursivo; compara cuál es más adecuada para `n` grande.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 5.8.7. Mini resumen

Una función recursiva se llama a sí misma; en Python no siempre es la estrategia más apropiada para iteraciones profundas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 5.8.8. Conexiones con otros apartados

- [5.7. Closures y factorías de funciones](#5-7-closures-y-factorias-de-funciones): concepto anterior dentro del mismo bloque.
- [5.9. Docstrings y anotaciones como contrato legible](#5-9-docstrings-y-anotaciones-como-contrato-legible): siguiente paso dentro del mismo bloque.

---
<a id="5-9-docstrings-y-anotaciones-como-contrato-legible"></a>

## 5.9. Docstrings y anotaciones como contrato legible

> Una buena función explica qué recibe, qué devuelve y qué errores puede producir.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["5. Funciones, ámbito y programación funcional"] --> A["5.9. Docstrings y anotaciones como contrato legible"]
    A --> C1["docstring"]
    A --> C2["annotations"]
    A --> C3["help"]
    A --> C4["__doc__"]
    A --> C5["contrato"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-9-docstrings-y-anotaciones-como-contrato-legible" "Ir a 5.9"
```

---

### 5.9.1. Objetivo e idea principal

Las docstrings son cadenas colocadas al inicio de módulos, clases y funciones. Herramientas como `help()` y generadores de documentación pueden utilizarlas. Las anotaciones de tipo no cambian por sí solas la ejecución, pero añaden información para lectores, IDEs y analizadores estáticos.

En esta fase se usan anotaciones sencillas; el sistema de typing se desarrollará en un bloque propio.

### 5.9.2. Ejemplo mínimo

```python
def distancia_1d(a: float, b: float) -> float:
    """Devuelve la distancia absoluta entre dos posiciones 1D."""
    return abs(a - b)

print(distancia_1d(2.0, 5.5))
print(distancia_1d.__annotations__)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 5.9.3. Código explicativo previsto

`05_09_docstrings_y_anotaciones_como_contrato_legible.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Docstrings y anotaciones como contrato legible** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 5.9.4. Ideas importantes

- **docstring** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **annotations** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **help** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__doc__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **contrato** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una buena función explica qué recibe, qué devuelve y qué errores puede producir.

### 5.9.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Escribir docstrings que repiten literalmente el nombre. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar anotaciones como si validaran en runtime automáticamente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No documentar unidades o excepciones relevantes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 5.9.6. Ejercicio propuesto

Documenta una función que convierta unidades indicando entrada, salida, unidades y error esperado para valores inválidos.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 5.9.7. Mini resumen

Una buena función explica qué recibe, qué devuelve y qué errores puede producir. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 5.9.8. Conexiones con otros apartados

- [5.8. Recursividad y sus límites prácticos](#5-8-recursividad-y-sus-limites-practicos): concepto anterior dentro del mismo bloque.

---

<a id="continuacion"></a>

---

## ➡️ Continuación de la hoja

### [Python (3) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3))

- **6–7. Módulos, paquetes y biblioteca estándar → Errores, excepciones, archivos y diagnóstico**

### [Python (4) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))

- **8. Programación orientada a objetos en Python**

### [Python (5) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5))

- **9. Iteración, generadores, decoradores y patrones Pythonic**

### [Python (6) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6))

- **10–11. Typing, testing, calidad y herramientas de proyecto → Programación asíncrona con async, await y asyncio**

### [Python (7) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))

- **12. NumPy: cálculo numérico y arrays multidimensionales**

### [Python (8) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8))

- **13. Matplotlib: visualización y representación de resultados**

### [Python (9) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9))

- **14–15. Modelo de ejecución avanzado, memoria y rendimiento → Resumen, códigos y conexiones**

[⬆️ Volver al índice de esta página](#indice-python-2)  
[🏠 Volver al índice principal de Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#indice)
