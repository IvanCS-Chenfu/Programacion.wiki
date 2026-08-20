<a id="inicio-python-7"></a>

# Python (7)

> Continuación de la hoja **Python**. Esta página contiene los apartados **12 a 12** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- [Volver a Python-(2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2))
- [Volver a Python-(3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3))
- [Volver a Python-(4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))
- [Volver a Python-(5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5))
- [Volver a Python-(6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6))

## ➡️ Página siguiente

- [Ir a Python-(8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8))

---

<a id="indice-python-7"></a>

## 📑 Índice de esta página

12. **NumPy: cálculo numérico y arrays multidimensionales**
   - [12.1. ndarray frente a listas de Python](#12-1-ndarray-frente-a-listas-de-python)
   - [12.2. Creación de arrays, shape, ndim, size y dtype](#12-2-creacion-de-arrays-shape-ndim-size-y-dtype)
   - [12.3. Indexación, slicing y máscaras booleanas](#12-3-indexacion-slicing-y-mascaras-booleanas)
   - [12.4. Vistas, copias y memoria compartida](#12-4-vistas-copias-y-memoria-compartida)
   - [12.5. Operaciones vectorizadas y ufuncs](#12-5-operaciones-vectorizadas-y-ufuncs)
   - [12.6. Broadcasting](#12-6-broadcasting)
   - [12.7. reshape, transpose, newaxis y concatenación](#12-7-reshape-transpose-newaxis-y-concatenacion)
   - [12.8. Reducciones, ejes y estadísticas](#12-8-reducciones-ejes-y-estadisticas)
   - [12.9. Álgebra lineal: @, dot, solve y normas](#12-9-algebra-lineal-dot-solve-y-normas)
   - [12.10. Generación aleatoria moderna con Generator](#12-10-generacion-aleatoria-moderna-con-generator)
   - [12.11. Entrada/salida de arrays y formatos](#12-11-entrada-salida-de-arrays-y-formatos)

---

<a id="12-numpy-calculo-numerico-y-arrays-multidimensionales"></a>

# 12. NumPy: cálculo numérico y arrays multidimensionales

NumPy se incluye como bloque propio porque es una extensión esencial para Python científico y técnico. El objetivo es dominar `ndarray`, forma, dtype, indexación, vistas/copias, operaciones vectorizadas, broadcasting, reducciones, álgebra lineal y generación aleatoria. No se sustituye la enseñanza de Python puro: primero hay que entender listas y objetos para apreciar qué cambia con un array NumPy.

## Bibliografía y enlaces de interés

- [NumPy User Guide](https://numpy.org/doc/stable/user/)
- [NumPy quickstart](https://numpy.org/doc/stable/user/quickstart.html)
- [Array creation](https://numpy.org/doc/stable/user/basics.creation.html)
- [Indexing on ndarrays](https://numpy.org/doc/stable/user/basics.indexing.html)
- [Broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html)
- [Copies and views](https://numpy.org/doc/stable/user/basics.copies.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["12. NumPy: cálculo numérico y arrays<br/>multidimensionales"]
    P --> S
    S --> A1["12.1. ndarray frente a listas de<br/>Python"]
    S --> A2["12.2. Creación de arrays, shape, ndim,<br/>size y dtype"]
    S --> A3["12.3. Indexación, slicing y máscaras<br/>booleanas"]
    S --> A4["12.4. Vistas, copias y memoria<br/>compartida"]
    S --> A5["12.5. Operaciones vectorizadas y<br/>ufuncs"]
    S --> A6["12.6. Broadcasting"]
    S --> A7["12.7. reshape, transpose, newaxis y<br/>concatenación"]
    S --> A8["12.8. Reducciones, ejes y estadísticas"]
    S --> A9["12.9. Álgebra lineal: @, dot, solve y<br/>normas"]
    S --> A10["12.10. Generación aleatoria moderna<br/>con Generator"]
    S --> A11["12.11. Entrada/salida de arrays y<br/>formatos"]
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
    class A10 item;
    class A11 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir al apartado 12"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-1-ndarray-frente-a-listas-de-python" "Ir a 12.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-2-creacion-de-arrays-shape-ndim-size-y-dtype" "Ir a 12.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-3-indexacion-slicing-y-mascaras-booleanas" "Ir a 12.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-4-vistas-copias-y-memoria-compartida" "Ir a 12.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-5-operaciones-vectorizadas-y-ufuncs" "Ir a 12.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-6-broadcasting" "Ir a 12.6"
    click A7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-7-reshape-transpose-newaxis-y-concatenacion" "Ir a 12.7"
    click A8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-8-reducciones-ejes-y-estadisticas" "Ir a 12.8"
    click A9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-9-algebra-lineal-dot-solve-y-normas" "Ir a 12.9"
    click A10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-10-generacion-aleatoria-moderna-con-generator" "Ir a 12.10"
    click A11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-11-entrada-salida-de-arrays-y-formatos" "Ir a 12.11"
```

---

<a id="12-1-ndarray-frente-a-listas-de-python"></a>

## 12.1. ndarray frente a listas de Python

> Un ndarray es un contenedor multidimensional homogéneo optimizado para cálculo numérico vectorizado.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.1. ndarray frente a listas de Python"]
    A --> C1["ndarray"]
    A --> C2["homogeneous"]
    A --> C3["shape"]
    A --> C4["dtype"]
    A --> C5["vectorization"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-1-ndarray-frente-a-listas-de-python" "Ir a 12.1"
```

---

### 12.1.1. Objetivo e idea principal

Una lista contiene referencias a objetos Python y puede mezclar tipos. Un `ndarray` suele almacenar valores de un **dtype** homogéneo en memoria estructurada. Esa diferencia permite operaciones vectorizadas implementadas eficientemente y una semántica multidimensional consistente.

NumPy no debe utilizarse para cada colección. Una lista de nombres o una estructura heterogénea de objetos puede seguir siendo mejor como Python puro. El valor de NumPy aparece en datos numéricos densos y operaciones de array.

### 12.1.2. Ejemplo mínimo

```python
import numpy as np

lista = [1.0, 2.0, 3.0]
array = np.array(lista)

print(array)
print(array.dtype)
print(array.shape)
print(array * 2)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.1.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [std::vector y arrays numéricos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 12.1.4. Código explicativo previsto

`12_01_ndarray_frente_a_listas_de_python.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **ndarray frente a listas de Python** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.1.5. Resultado visual previsto

Una figura opcional posterior puede comparar visualmente una lista 1D con un ndarray 2D y sus ejes.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 12.1.6. Ideas importantes

- **ndarray** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **homogeneous** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **shape** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **dtype** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **vectorization** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un ndarray es un contenedor multidimensional homogéneo optimizado para cálculo numérico vectorizado.

### 12.1.7. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Esperar que `lista * 2` y `array * 2` signifiquen lo mismo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear arrays con objetos heterogéneos sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Asumir que NumPy siempre es más rápido para datos diminutos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.1.8. Ejercicio propuesto

Compara suma y multiplicación de una lista con las mismas operaciones sobre un array; explica la diferencia semántica.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.1.9. Mini resumen

Un ndarray es un contenedor multidimensional homogéneo optimizado para cálculo numérico vectorizado. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.1.10. Conexiones con otros apartados

- [12.2. Creación de arrays, shape, ndim, size y dtype](#12-2-creacion-de-arrays-shape-ndim-size-y-dtype): siguiente paso dentro del mismo bloque.
- [std::vector y arrays numéricos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="12-2-creacion-de-arrays-shape-ndim-size-y-dtype"></a>

## 12.2. Creación de arrays, shape, ndim, size y dtype

> La forma describe dimensiones; dtype describe cómo se representan los elementos.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.2. Creación de arrays, shape, ndim, size y dtype"]
    A --> C1["array creation"]
    A --> C2["shape"]
    A --> C3["ndim"]
    A --> C4["size"]
    A --> C5["dtype"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-2-creacion-de-arrays-shape-ndim-size-y-dtype" "Ir a 12.2"
```

---

### 12.2.1. Objetivo e idea principal

`np.array`, `zeros`, `ones`, `full`, `arange`, `linspace` y otras funciones cubren distintos patrones de creación. `shape` es una tupla con el tamaño de cada eje; `ndim` indica número de ejes; `size` el total de elementos.

Elegir dtype importa para memoria, rango y precisión. Convertir silenciosamente a un dtype demasiado estrecho puede perder información; utilizar siempre `float64` también puede ser innecesario en algunos dominios.

### 12.2.2. Ejemplo mínimo

```python
import numpy as np

a = np.zeros((2, 3), dtype=np.float64)
b = np.linspace(0.0, 1.0, 5)
c = np.arange(0, 10, 2, dtype=np.int32)

print(a.shape, a.ndim, a.size, a.dtype)
print(b)
print(c)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.2.3. Código explicativo previsto

`12_02_creacion_de_arrays_shape_ndim_size_y_dtype.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Creación de arrays, shape, ndim, size y dtype** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.2.4. Resultado visual previsto

Diagrama posterior de formas `(5,)`, `(5,1)` y `(1,5)`.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 12.2.5. Ideas importantes

- **array creation** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **shape** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **ndim** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **size** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **dtype** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: La forma describe dimensiones; dtype describe cómo se representan los elementos.

### 12.2.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Confundir `(n,)` con `(n, 1)`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `arange` con floats esperando siempre el extremo exacto. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ignorar dtype al interoperar con archivos/hardware. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.2.7. Ejercicio propuesto

Crea arrays de formas `(5,)`, `(5,1)` y `(1,5)` y explica por qué son objetos geométricamente distintos para broadcasting.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.2.8. Mini resumen

La forma describe dimensiones; dtype describe cómo se representan los elementos. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.2.9. Conexiones con otros apartados

- [12.1. ndarray frente a listas de Python](#12-1-ndarray-frente-a-listas-de-python): concepto anterior dentro del mismo bloque.
- [12.3. Indexación, slicing y máscaras booleanas](#12-3-indexacion-slicing-y-mascaras-booleanas): siguiente paso dentro del mismo bloque.

---
<a id="12-3-indexacion-slicing-y-mascaras-booleanas"></a>

## 12.3. Indexación, slicing y máscaras booleanas

> NumPy extiende la indexación de Python a múltiples ejes, arrays de índices y máscaras booleanas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.3. Indexación, slicing y máscaras booleanas"]
    A --> C1["indexing"]
    A --> C2["slice"]
    A --> C3["boolean mask"]
    A --> C4["fancy indexing"]
    A --> C5["axis"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-3-indexacion-slicing-y-mascaras-booleanas" "Ir a 12.3"
```

---

### 12.3.1. Objetivo e idea principal

`a[fila, columna]` accede a varios ejes. Una máscara booleana selecciona elementos que cumplen una condición y permite expresar filtros vectorizados. La advanced indexing con arrays de enteros tiene reglas diferentes del slicing básico y normalmente produce copias.

Las expresiones encadenadas pueden ser difíciles de leer; conviene dar nombre a las máscaras cuando representan una condición del dominio.

### 12.3.2. Ejemplo mínimo

```python
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print(a[1, 2])
print(a[:, 1])

mask = a > 5
print(a[mask])
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.3.3. Código explicativo previsto

`12_03_indexacion_slicing_y_mascaras_booleanas.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Indexación, slicing y máscaras booleanas** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.3.4. Ideas importantes

- **indexing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **slice** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **boolean mask** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **fancy indexing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **axis** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: NumPy extiende la indexación de Python a múltiples ejes, arrays de índices y máscaras booleanas.

### 12.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Confundir orden de ejes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `and/or` con arrays booleanos en vez de `&/\|` con paréntesis. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No distinguir slicing básico y advanced indexing. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.3.6. Ejercicio propuesto

Filtra una matriz para obtener valores dentro de un intervalo usando una máscara booleana con dos condiciones.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.3.7. Mini resumen

NumPy extiende la indexación de Python a múltiples ejes, arrays de índices y máscaras booleanas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.3.8. Conexiones con otros apartados

- [12.2. Creación de arrays, shape, ndim, size y dtype](#12-2-creacion-de-arrays-shape-ndim-size-y-dtype): concepto anterior dentro del mismo bloque.
- [12.4. Vistas, copias y memoria compartida](#12-4-vistas-copias-y-memoria-compartida): siguiente paso dentro del mismo bloque.

---
<a id="12-4-vistas-copias-y-memoria-compartida"></a>

## 12.4. Vistas, copias y memoria compartida

> En NumPy un slice básico suele ser una vista: modificarlo puede modificar el array original.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.4. Vistas, copias y memoria compartida"]
    A --> C1["view"]
    A --> C2["copy"]
    A --> C3["base"]
    A --> C4["shared memory"]
    A --> C5["slice"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-4-vistas-copias-y-memoria-compartida" "Ir a 12.4"
```

---

### 12.4.1. Objetivo e idea principal

Esta es una diferencia crítica respecto al slice de una lista Python. Las vistas evitan copias y son muy eficientes, pero crean alias de memoria. `a.copy()` solicita una copia independiente. Operaciones de reshape pueden devolver vistas o copias según la disposición de memoria.

Cuando el comportamiento es importante, no hay que confiar solo en intuición; puede comprobarse `np.shares_memory` en casos relevantes.

### 12.4.2. Ejemplo mínimo

```python
import numpy as np

a = np.arange(6)
vista = a[1:4]
vista[0] = 99
print(a)

copia = a[1:4].copy()
copia[0] = -1
print(a)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.4.3. Código explicativo previsto

`12_04_vistas_copias_y_memoria_compartida.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Vistas, copias y memoria compartida** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.4.4. Ideas importantes

- **view** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **copy** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **base** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **shared memory** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **slice** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: En NumPy un slice básico suele ser una vista: modificarlo puede modificar el array original.

### 12.4.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Trasladar la semántica de slices de listas a NumPy. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Modificar una vista sin saber que comparte memoria. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Copiar todo preventivamente y perder eficiencia. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.4.6. Ejercicio propuesto

Demuestra con dos slices cuándo se comparte memoria y cuándo `copy()` independiza los datos.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.4.7. Mini resumen

En NumPy un slice básico suele ser una vista: modificarlo puede modificar el array original. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.4.8. Conexiones con otros apartados

- [12.3. Indexación, slicing y máscaras booleanas](#12-3-indexacion-slicing-y-mascaras-booleanas): concepto anterior dentro del mismo bloque.
- [12.5. Operaciones vectorizadas y ufuncs](#12-5-operaciones-vectorizadas-y-ufuncs): siguiente paso dentro del mismo bloque.

---
<a id="12-5-operaciones-vectorizadas-y-ufuncs"></a>

## 12.5. Operaciones vectorizadas y ufuncs

> Las ufuncs aplican operaciones elemento a elemento sobre arrays y soportan broadcasting.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.5. Operaciones vectorizadas y ufuncs"]
    A --> C1["ufunc"]
    A --> C2["vectorization"]
    A --> C3["element-wise"]
    A --> C4["np.sin"]
    A --> C5["np.exp"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-5-operaciones-vectorizadas-y-ufuncs" "Ir a 12.5"
```

---

### 12.5.1. Objetivo e idea principal

Operaciones aritméticas y funciones como `np.sin`, `np.sqrt` o `np.exp` trabajan elemento a elemento. Esto permite expresar cálculos sin bucles Python explícitos y delegar el recorrido a código optimizado.

Vectorizar no significa “escribir cualquier cosa en una sola expresión”. Arrays temporales gigantes pueden consumir memoria; el objetivo es combinar claridad con una estructura numérica adecuada.

### 12.5.2. Ejemplo mínimo

```python
import numpy as np

angulos = np.linspace(0, 2 * np.pi, 5)
seno = np.sin(angulos)
energia = seno**2
print(seno)
print(energia)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.5.3. Código explicativo previsto

`12_05_operaciones_vectorizadas_y_ufuncs.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Operaciones vectorizadas y ufuncs** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.5.4. Resultado visual previsto

Gráfica posterior de la identidad trigonométrica calculada vectorialmente.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 12.5.5. Ideas importantes

- **ufunc** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **vectorization** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **element-wise** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **np.sin** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **np.exp** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las ufuncs aplican operaciones elemento a elemento sobre arrays y soportan broadcasting.

### 12.5.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `math.sin` directamente sobre un ndarray. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear demasiados arrays temporales gigantes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir multiplicación elemento a elemento con producto matricial. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.5.7. Ejercicio propuesto

Calcula una función `y = sin(x)^2 + cos(x)^2` sobre mil puntos sin escribir un for explícito.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.5.8. Mini resumen

Las ufuncs aplican operaciones elemento a elemento sobre arrays y soportan broadcasting. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.5.9. Conexiones con otros apartados

- [12.4. Vistas, copias y memoria compartida](#12-4-vistas-copias-y-memoria-compartida): concepto anterior dentro del mismo bloque.
- [12.6. Broadcasting](#12-6-broadcasting): siguiente paso dentro del mismo bloque.

---
<a id="12-6-broadcasting"></a>

## 12.6. Broadcasting

> Broadcasting alinea dimensiones compatibles para operar arrays de formas distintas sin replicarlos físicamente de forma ingenua.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.6. Broadcasting"]
    A --> C1["broadcasting"]
    A --> C2["trailing dimensions"]
    A --> C3["size 1"]
    A --> C4["shape alignment"]
    A --> C5["vectorization"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-6-broadcasting" "Ir a 12.6"
```

---

### 12.6.1. Objetivo e idea principal

Al comparar formas desde el final, cada dimensión debe ser igual o una de ellas debe valer 1. Las dimensiones faltantes se comportan como si se antepusieran unos. Por ejemplo, `(4, 1)` y `(3,)` producen `(4, 3)`.

Broadcasting es potente para restar un offset a todas las filas, normalizar columnas o combinar rejillas. Un error de shape puede producir tanto una excepción como un resultado válido pero conceptualmente incorrecto, por lo que conviene inspeccionar formas.

### 12.6.2. Ejemplo mínimo

```python
import numpy as np

columna = np.array([[0.0], [10.0], [20.0]])  # (3, 1)
fila = np.array([1.0, 2.0, 3.0, 4.0])       # (4,)
resultado = columna + fila                    # (3, 4)
print(resultado)
print(resultado.shape)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.6.3. Código explicativo previsto

`12_06_broadcasting.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Broadcasting** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.6.4. Resultado visual previsto

Diagrama de expansión conceptual de dos shapes compatibles.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 12.6.5. Ideas importantes

- **broadcasting** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **trailing dimensions** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **size 1** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **shape alignment** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **vectorization** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Broadcasting alinea dimensiones compatibles para operar arrays de formas distintas sin replicarlos físicamente de forma ingenua.

### 12.6.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Memorizar ejemplos sin entender alineación desde el final. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Añadir ejes hasta que “funcione” sin razonar su significado. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear un resultado enorme accidentalmente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.6.7. Ejercicio propuesto

Dadas formas `(8,1,3)` y `(5,3)`, predice la forma resultante antes de probarla. Haz lo mismo con un par incompatible.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.6.8. Mini resumen

Broadcasting alinea dimensiones compatibles para operar arrays de formas distintas sin replicarlos físicamente de forma ingenua. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.6.9. Conexiones con otros apartados

- [12.5. Operaciones vectorizadas y ufuncs](#12-5-operaciones-vectorizadas-y-ufuncs): concepto anterior dentro del mismo bloque.
- [12.7. reshape, transpose, newaxis y concatenación](#12-7-reshape-transpose-newaxis-y-concatenacion): siguiente paso dentro del mismo bloque.

---
<a id="12-7-reshape-transpose-newaxis-y-concatenacion"></a>

## 12.7. reshape, transpose, newaxis y concatenación

> Cambiar la vista geométrica de datos es parte central del trabajo con arrays multidimensionales.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.7. reshape, transpose, newaxis y concatenación"]
    A --> C1["reshape"]
    A --> C2["transpose"]
    A --> C3["newaxis"]
    A --> C4["concatenate"]
    A --> C5["stack"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-7-reshape-transpose-newaxis-y-concatenacion" "Ir a 12.7"
```

---

### 12.7.1. Objetivo e idea principal

`reshape` cambia forma preservando número de elementos. `.T` invierte ejes en casos simples; `transpose` permite especificar orden. `np.newaxis`/`None` inserta un eje. `concatenate` une sobre un eje existente y `stack` crea un eje nuevo.

El reto no es la sintaxis, sino mantener claro qué representa cada eje: muestra, característica, fila, columna, canal, tiempo, etc.

### 12.7.2. Ejemplo mínimo

```python
import numpy as np

a = np.arange(12).reshape(3, 4)
print(a)
print(a.T)

v = np.array([1, 2, 3])
print(v[:, np.newaxis].shape)

b = np.concatenate([a, a], axis=0)
print(b.shape)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.7.3. Código explicativo previsto

`12_07_reshape_transpose_newaxis_y_concatenacion.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **reshape, transpose, newaxis y concatenación** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.7.4. Ideas importantes

- **reshape** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **transpose** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **newaxis** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **concatenate** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **stack** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Cambiar la vista geométrica de datos es parte central del trabajo con arrays multidimensionales.

### 12.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Reshape correcto numéricamente pero incorrecto semánticamente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir `stack` con `concatenate`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `.T` sin analizar arrays de más de 2 dimensiones. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.7.6. Ejercicio propuesto

Reorganiza 24 valores en distintas formas y escribe qué significado podría tener cada eje.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.7.7. Mini resumen

Cambiar la vista geométrica de datos es parte central del trabajo con arrays multidimensionales. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.7.8. Conexiones con otros apartados

- [12.6. Broadcasting](#12-6-broadcasting): concepto anterior dentro del mismo bloque.
- [12.8. Reducciones, ejes y estadísticas](#12-8-reducciones-ejes-y-estadisticas): siguiente paso dentro del mismo bloque.

---
<a id="12-8-reducciones-ejes-y-estadisticas"></a>

## 12.8. Reducciones, ejes y estadísticas

> Operaciones como sum, mean, min y std pueden reducir todo el array o ejes concretos.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.8. Reducciones, ejes y estadísticas"]
    A --> C1["axis"]
    A --> C2["reduction"]
    A --> C3["mean"]
    A --> C4["std"]
    A --> C5["keepdims"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-8-reducciones-ejes-y-estadisticas" "Ir a 12.8"
```

---

### 12.8.1. Objetivo e idea principal

El parámetro `axis` indica qué eje **se elimina/reduce**, una fuente común de confusión. `keepdims=True` conserva ejes de tamaño 1 y puede facilitar broadcasting posterior. En datos con muestras por filas y variables por columnas, `axis=0` suele reducir las muestras y producir una estadística por variable.

Las funciones `nan*` ofrecen políticas específicas para valores NaN, pero usarlas debe ser una decisión consciente sobre datos faltantes.

### 12.8.2. Ejemplo mínimo

```python
import numpy as np

a = np.array([[1.0, 10.0], [3.0, 20.0], [5.0, 30.0]])
print(a.mean())
print(a.mean(axis=0))
print(a.mean(axis=1))
print(a.mean(axis=0, keepdims=True).shape)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.8.3. Código explicativo previsto

`12_08_reducciones_ejes_y_estadisticas.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Reducciones, ejes y estadísticas** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.8.4. Ideas importantes

- **axis** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **reduction** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **mean** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **std** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **keepdims** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Operaciones como sum, mean, min y std pueden reducir todo el array o ejes concretos.

### 12.8.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Memorizar axis como “filas” o “columnas” sin pensar qué se reduce. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ignorar NaN. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Calcular estadísticas sin conocer unidades o significado de ejes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.8.6. Ejercicio propuesto

Con una matriz muestras×sensores, calcula media por sensor y media por instante explicando ambos axes.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.8.7. Mini resumen

Operaciones como sum, mean, min y std pueden reducir todo el array o ejes concretos. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.8.8. Conexiones con otros apartados

- [12.7. reshape, transpose, newaxis y concatenación](#12-7-reshape-transpose-newaxis-y-concatenacion): concepto anterior dentro del mismo bloque.
- [12.9. Álgebra lineal: @, dot, solve y normas](#12-9-algebra-lineal-dot-solve-y-normas): siguiente paso dentro del mismo bloque.

---
<a id="12-9-algebra-lineal-dot-solve-y-normas"></a>

## 12.9. Álgebra lineal: @, dot, solve y normas

> NumPy distingue operaciones elemento a elemento del producto matricial representado por `@`.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.9. Álgebra lineal: @, dot, solve y normas"]
    A --> C1["matmul"]
    A --> C2["@"]
    A --> C3["linalg"]
    A --> C4["solve"]
    A --> C5["norm"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-9-algebra-lineal-dot-solve-y-normas" "Ir a 12.9"
```

---

### 12.9.1. Objetivo e idea principal

Para matrices 2D, `A @ B` expresa producto matricial. `numpy.linalg.solve(A, b)` resuelve sistemas lineales sin calcular explícitamente la inversa, lo que suele ser numéricamente preferible. `norm`, determinantes, descomposiciones y autovalores cubren muchas operaciones básicas.

La interpretación matemática debe guiar la forma de los arrays. En vectores 1D, algunas reglas de `@` eliminan dimensiones y pueden sorprender; para cálculos geométricos conviene definir claramente si se usan vectores fila, columna o arrays 1D.

### 12.9.2. Ejemplo mínimo

```python
import numpy as np

A = np.array([[2.0, 1.0], [1.0, 3.0]])
b = np.array([1.0, 2.0])
x = np.linalg.solve(A, b)
print(x)
print(A @ x)
print(np.linalg.norm(x))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.9.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Matrices y operadores en C++; conectar también con la wiki de Matrices](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 12.9.4. Código explicativo previsto

`12_09_algebra_lineal_dot_solve_y_normas.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Álgebra lineal: @, dot, solve y normas** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.9.5. Ideas importantes

- **matmul** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **@** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **linalg** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **solve** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **norm** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: NumPy distingue operaciones elemento a elemento del producto matricial representado por `@`.

### 12.9.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Calcular `inv(A) @ b` cuando basta `solve`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir `*` con `@`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No revisar shapes de vectores 1D frente a columnas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.9.7. Ejercicio propuesto

Resuelve un sistema 2×2 y verifica el residuo `A @ x - b` mediante una norma.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.9.8. Mini resumen

NumPy distingue operaciones elemento a elemento del producto matricial representado por `@`. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.9.9. Conexiones con otros apartados

- [12.8. Reducciones, ejes y estadísticas](#12-8-reducciones-ejes-y-estadisticas): concepto anterior dentro del mismo bloque.
- [12.10. Generación aleatoria moderna con Generator](#12-10-generacion-aleatoria-moderna-con-generator): siguiente paso dentro del mismo bloque.
- [Matrices y operadores en C++; conectar también con la wiki de Matrices](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="12-10-generacion-aleatoria-moderna-con-generator"></a>

## 12.10. Generación aleatoria moderna con Generator

> NumPy recomienda trabajar con objetos Generator para simulaciones reproducibles y aisladas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.10. Generación aleatoria moderna con Generator"]
    A --> C1["default_rng"]
    A --> C2["Generator"]
    A --> C3["seed"]
    A --> C4["normal"]
    A --> C5["integers"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-10-generacion-aleatoria-moderna-con-generator" "Ir a 12.10"
```

---

### 12.10.1. Objetivo e idea principal

`np.random.default_rng(seed)` crea un generador independiente. Evita depender de un estado global compartido y facilita inyectar la aleatoriedad en funciones. El generador produce arrays directamente y ofrece múltiples distribuciones.

Una semilla fija es útil para ejemplos, tests y experimentos reproducibles. En análisis serio también conviene registrar la configuración del generador y separar reproducibilidad de aleatoriedad criptográfica.

### 12.10.2. Ejemplo mínimo

```python
import numpy as np

rng = np.random.default_rng(12345)
ruido = rng.normal(loc=0.0, scale=0.1, size=5)
indices = rng.integers(0, 10, size=4)
print(ruido)
print(indices)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.10.3. Código explicativo previsto

`12_10_generacion_aleatoria_moderna_con_generator.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Generación aleatoria moderna con Generator** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.10.4. Resultado visual previsto

Gráfica posterior de una señal limpia y su versión con ruido.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 12.10.5. Ideas importantes

- **default_rng** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Generator** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **seed** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **normal** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **integers** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: NumPy recomienda trabajar con objetos Generator para simulaciones reproducibles y aisladas.

### 12.10.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar el estado global sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir seed reproducible con seguridad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Depender de muestras concretas como API estable para siempre. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.10.7. Ejercicio propuesto

Genera ruido gaussiano reproducible para una señal determinista y calcula media/desviación del ruido.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.10.8. Mini resumen

NumPy recomienda trabajar con objetos Generator para simulaciones reproducibles y aisladas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.10.9. Conexiones con otros apartados

- [12.9. Álgebra lineal: @, dot, solve y normas](#12-9-algebra-lineal-dot-solve-y-normas): concepto anterior dentro del mismo bloque.
- [12.11. Entrada/salida de arrays y formatos](#12-11-entrada-salida-de-arrays-y-formatos): siguiente paso dentro del mismo bloque.

---
<a id="12-11-entrada-salida-de-arrays-y-formatos"></a>

## 12.11. Entrada/salida de arrays y formatos

> NumPy puede guardar arrays preservando dtype/shape o intercambiar datos tabulares sencillos.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["12. NumPy: cálculo numérico y arrays multidimensionales"] --> A["12.11. Entrada/salida de arrays y formatos"]
    A --> C1["np.save"]
    A --> C2["np.load"]
    A --> C3["npy"]
    A --> C4["npz"]
    A --> C5["loadtxt"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-11-entrada-salida-de-arrays-y-formatos" "Ir a 12.11"
```

---

### 12.11.1. Objetivo e idea principal

`.npy` conserva un array y `.npz` agrupa varios arrays. Son formatos convenientes para datos NumPy, pero no necesariamente para interoperabilidad con otros lenguajes. `loadtxt`/`savetxt` sirven para texto numérico simple; CSV complejos pueden requerir otras herramientas.

Nunca se debe cargar de una fuente no confiable un formato que pueda implicar deserialización de objetos arbitrarios. Mantener `allow_pickle=False` cuando es posible reduce riesgos.

### 12.11.2. Ejemplo mínimo

```python
import numpy as np

A = np.arange(6).reshape(2, 3)
np.save("matriz.npy", A)
B = np.load("matriz.npy", allow_pickle=False)
print(B, B.dtype, B.shape)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 12.11.3. Código explicativo previsto

`12_11_entrada_salida_de_arrays_y_formatos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Entrada/salida de arrays y formatos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 12.11.4. Ideas importantes

- **np.save** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **np.load** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **npy** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **npz** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **loadtxt** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: NumPy puede guardar arrays preservando dtype/shape o intercambiar datos tabulares sencillos.

### 12.11.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Guardar datos sin metadatos de unidades cuando importan. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar pickle arbitrario para intercambio no confiable. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Elegir un formato NumPy cuando otros sistemas necesitan leerlo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 12.11.6. Ejercicio propuesto

Decide entre `.npy`, `.npz`, CSV y JSON para cuatro escenarios y justifica la interoperabilidad requerida.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 12.11.7. Mini resumen

NumPy puede guardar arrays preservando dtype/shape o intercambiar datos tabulares sencillos. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 12.11.8. Conexiones con otros apartados

- [12.10. Generación aleatoria moderna con Generator](#12-10-generacion-aleatoria-moderna-con-generator): concepto anterior dentro del mismo bloque.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Python-(8) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8))

La siguiente página continúa con **13. Matplotlib: visualización y representación de resultados**.

> **Siguiente lectura recomendada:** [13.1. Figure, Axes y API orientada a objetos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-1-figure-axes-y-api-orientada-a-objetos)

---

[⬆️ Volver al índice de esta página](#indice-python-7)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
