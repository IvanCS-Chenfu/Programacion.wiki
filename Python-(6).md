<a id="inicio-python-6"></a>

# Python (6)

> Continuación de la hoja **Python**. Esta página contiene los apartados **10 a 11** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- [Volver a Python-(2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2))
- [Volver a Python-(3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3))
- [Volver a Python-(4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))
- [Volver a Python-(5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5))

## ➡️ Página siguiente

- [Ir a Python-(7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))

---

<a id="indice-python-6"></a>

## 📑 Índice de esta página

10. **Typing, testing, calidad y herramientas de proyecto**
   - [10.1. Type hints y tipado estático gradual](#10-1-type-hints-y-tipado-estatico-gradual)
   - [10.2. Alias, Literal, Final y tipos de dominio](#10-2-alias-literal-final-y-tipos-de-dominio)
   - [10.3. Generics, TypeVar y funciones genéricas](#10-3-generics-typevar-y-funciones-genericas)
   - [10.4. Protocol y tipado estructural](#10-4-protocol-y-tipado-estructural)
   - [10.5. unittest y estructura básica de pruebas](#10-5-unittest-y-estructura-basica-de-pruebas)
   - [10.6. pytest: asserts, fixtures y parametrización](#10-6-pytest-asserts-fixtures-y-parametrizacion)
   - [10.7. Mocks, monkeypatch y límites de una prueba](#10-7-mocks-monkeypatch-y-limites-de-una-prueba)
   - [10.8. PEP 8, nombres, docstrings y legibilidad](#10-8-pep-8-nombres-docstrings-y-legibilidad)
   - [10.9. Formatters, linters y analizadores de tipos](#10-9-formatters-linters-y-analizadores-de-tipos)
   - [10.10. pyproject.toml y configuración moderna de proyecto](#10-10-pyproject-toml-y-configuracion-moderna-de-proyecto)
   - [10.11. requirements, dependencias directas y herramientas de entorno](#10-11-requirements-dependencias-directas-y-herramientas-de-entorno)
   - [10.12. Construcción, instalación editable y publicación: visión general](#10-12-construccion-instalacion-editable-y-publicacion-vision-general)
11. **Programación asíncrona con async, await y asyncio**
   - [11.1. Qué es una corutina y sintaxis async/await](#11-1-que-es-una-corutina-y-sintaxis-async-await)
   - [11.2. Event loop y asyncio.run()](#11-2-event-loop-y-asyncio-run)
   - [11.3. Tasks y create_task()](#11-3-tasks-y-create-task)
   - [11.4. gather y TaskGroup](#11-4-gather-y-taskgroup)
   - [11.5. Timeouts, cancelación y cleanup](#11-5-timeouts-cancelacion-y-cleanup)
   - [11.6. async for e iteradores asíncronos](#11-6-async-for-e-iteradores-asincronos)
   - [11.7. async with y context managers asíncronos](#11-7-async-with-y-context-managers-asincronos)
   - [11.8. Cuándo usar asyncio y dónde termina este temario](#11-8-cuando-usar-asyncio-y-donde-termina-este-temario)

---

<a id="10-typing-testing-calidad-y-herramientas-de-proyecto"></a>

# 10. Typing, testing, calidad y herramientas de proyecto

Un proyecto Python avanzado no se sostiene solo con sintaxis. Este bloque introduce **tipado estático gradual**, pruebas con `unittest` y `pytest`, mocks, PEP 8, linters/formatters, analizadores de tipos y packaging moderno basado en `pyproject.toml`. Las herramientas concretas pueden evolucionar; los principios —interfaces claras, pruebas reproducibles y configuración explícita— son más duraderos.

## Bibliografía y enlaces de interés

- [typing](https://docs.python.org/3.14/library/typing.html)
- [typing specification](https://typing.python.org/en/latest/spec/)
- [unittest](https://docs.python.org/3.14/library/unittest.html)
- [pytest documentation](https://docs.pytest.org/)
- [PEP 8](https://peps.python.org/pep-0008/)
- [Python Packaging User Guide](https://packaging.python.org/en/latest/)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["10. Typing, testing, calidad y<br/>herramientas de proyecto"]
    P --> S
    S --> A1["10.1. Type hints y tipado estático<br/>gradual"]
    S --> A2["10.2. Alias, Literal, Final y tipos de<br/>dominio"]
    S --> A3["10.3. Generics, TypeVar y funciones<br/>genéricas"]
    S --> A4["10.4. Protocol y tipado estructural"]
    S --> A5["10.5. unittest y estructura básica de<br/>pruebas"]
    S --> A6["10.6. pytest: asserts, fixtures y<br/>parametrización"]
    S --> A7["10.7. Mocks, monkeypatch y límites de<br/>una prueba"]
    S --> A8["10.8. PEP 8, nombres, docstrings y<br/>legibilidad"]
    S --> A9["10.9. Formatters, linters y<br/>analizadores de tipos"]
    S --> A10["10.10. pyproject.toml y configuración<br/>moderna de proyecto"]
    S --> A11["10.11. requirements, dependencias<br/>directas y herramientas de entorno"]
    S --> A12["10.12. Construcción, instalación<br/>editable y publicación: visión general"]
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
    class A12 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir al apartado 10"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-1-type-hints-y-tipado-estatico-gradual" "Ir a 10.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-2-alias-literal-final-y-tipos-de-dominio" "Ir a 10.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-3-generics-typevar-y-funciones-genericas" "Ir a 10.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-4-protocol-y-tipado-estructural" "Ir a 10.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-5-unittest-y-estructura-basica-de-pruebas" "Ir a 10.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-6-pytest-asserts-fixtures-y-parametrizacion" "Ir a 10.6"
    click A7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-7-mocks-monkeypatch-y-limites-de-una-prueba" "Ir a 10.7"
    click A8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-8-pep-8-nombres-docstrings-y-legibilidad" "Ir a 10.8"
    click A9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-9-formatters-linters-y-analizadores-de-tipos" "Ir a 10.9"
    click A10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-10-pyproject-toml-y-configuracion-moderna-de-proyecto" "Ir a 10.10"
    click A11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-11-requirements-dependencias-directas-y-herramientas-de-entorno" "Ir a 10.11"
    click A12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-12-construccion-instalacion-editable-y-publicacion-vision-general" "Ir a 10.12"
```

---

<a id="10-1-type-hints-y-tipado-estatico-gradual"></a>

## 10.1. Type hints y tipado estático gradual

> Las anotaciones describen tipos para lectores y herramientas sin convertir Python en un lenguaje estáticamente tipado en runtime.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.1. Type hints y tipado estático gradual"]
    A --> C1["typing"]
    A --> C2["annotation"]
    A --> C3["list[int]"]
    A --> C4["| None"]
    A --> C5["static analysis"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-1-type-hints-y-tipado-estatico-gradual" "Ir a 10.1"
```

---

### 10.1.1. Objetivo e idea principal

Desde Python moderno se pueden usar contenedores incorporados (`list[int]`, `dict[str, float]`) y uniones con `|`. Una función puede estar anotada y seguir recibiendo otros objetos en runtime; un type checker es quien detecta incompatibilidades antes de ejecutar.

Las anotaciones deben mejorar comprensión. Anotar cada variable local obvia puede aportar ruido, mientras que firmas públicas, estructuras de datos y retornos complejos suelen beneficiarse mucho.

### 10.1.2. Ejemplo mínimo

```python
def media(valores: list[float]) -> float:
    if not valores:
        raise ValueError("lista vacía")
    return sum(valores) / len(valores)


def buscar(nombre: str) -> float | None:
    return 1.0 if nombre == "A" else None
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.1.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Tipado estático y plantillas en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 10.1.4. Código explicativo previsto

`10_01_type_hints_y_tipado_estatico_gradual.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Type hints y tipado estático gradual** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.1.5. Ideas importantes

- **typing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **annotation** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **list[int]** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **| None** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **static analysis** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las anotaciones describen tipos para lectores y herramientas sin convertir Python en un lenguaje estáticamente tipado en runtime.

### 10.1.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Creer que las anotaciones validan automáticamente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `Any` para silenciar todos los problemas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Escribir tipos más complejos que la lógica que describen. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.1.7. Ejercicio propuesto

Anota una función que recibe un diccionario `str -> list[float]` y devuelve el máximo global o `None` si no hay datos.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.1.8. Mini resumen

Las anotaciones describen tipos para lectores y herramientas sin convertir Python en un lenguaje estáticamente tipado en runtime. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.1.9. Conexiones con otros apartados

- [10.2. Alias, Literal, Final y tipos de dominio](#10-2-alias-literal-final-y-tipos-de-dominio): siguiente paso dentro del mismo bloque.
- [Tipado estático y plantillas en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="10-2-alias-literal-final-y-tipos-de-dominio"></a>

## 10.2. Alias, Literal, Final y tipos de dominio

> El sistema de typing puede dar nombres a estructuras y restringir valores conocidos sin crear nuevas clases en runtime.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.2. Alias, Literal, Final y tipos de dominio"]
    A --> C1["TypeAlias"]
    A --> C2["Literal"]
    A --> C3["Final"]
    A --> C4["NewType"]
    A --> C5["domain types"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-2-alias-literal-final-y-tipos-de-dominio" "Ir a 10.2"
```

---

### 10.2.1. Objetivo e idea principal

Un alias reduce repetición en firmas complejas. `Literal` expresa un conjunto concreto de valores admitidos para análisis estático. `Final` indica intención de no reasignar. `NewType` crea una distinción de tipo para el checker con coste mínimo en runtime.

Cuando el dominio necesita validación, comportamiento o unidades fuertes, puede ser mejor una dataclass o clase real. Typing no reemplaza al modelado.

### 10.2.2. Ejemplo mínimo

```python
from typing import Final, Literal, NewType

SensorId = NewType("SensorId", int)
Modo = Literal["normal", "seguro", "diagnostico"]
GRAVEDAD: Final = 9.80665


def iniciar(sensor: SensorId, modo: Modo) -> None:
    print(sensor, modo)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.2.3. Código explicativo previsto

`10_02_alias_literal_final_y_tipos_de_dominio.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Alias, Literal, Final y tipos de dominio** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.2.4. Ideas importantes

- **TypeAlias** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Literal** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Final** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **NewType** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **domain types** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: El sistema de typing puede dar nombres a estructuras y restringir valores conocidos sin crear nuevas clases en runtime.

### 10.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar Literal para listas enormes o dinámicas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir Final con una constante inmutable en runtime. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear alias sin valor semántico. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.2.6. Ejercicio propuesto

Define tipos para identificador de sensor, modo y una constante física; decide cuál necesita validación runtime.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.2.7. Mini resumen

El sistema de typing puede dar nombres a estructuras y restringir valores conocidos sin crear nuevas clases en runtime. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.2.8. Conexiones con otros apartados

- [10.1. Type hints y tipado estático gradual](#10-1-type-hints-y-tipado-estatico-gradual): concepto anterior dentro del mismo bloque.
- [10.3. Generics, TypeVar y funciones genéricas](#10-3-generics-typevar-y-funciones-genericas): siguiente paso dentro del mismo bloque.

---
<a id="10-3-generics-typevar-y-funciones-genericas"></a>

## 10.3. Generics, TypeVar y funciones genéricas

> Los genéricos expresan relaciones entre tipos de entrada y salida sin duplicar implementación.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.3. Generics, TypeVar y funciones genéricas"]
    A --> C1["TypeVar"]
    A --> C2["generic"]
    A --> C3["type parameter"]
    A --> C4["container"]
    A --> C5["inference"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-3-generics-typevar-y-funciones-genericas" "Ir a 10.3"
```

---

### 10.3.1. Objetivo e idea principal

Si una función devuelve el mismo tipo que recibe, un parámetro de tipo conserva esa relación mejor que `Any`. Python moderno ha simplificado la sintaxis de genéricos, aunque aún se encuentra ampliamente `TypeVar` en código y librerías.

Un tipo genérico no implica generación de una copia compilada por cada tipo como en los templates de C++; describe principalmente restricciones para herramientas de tipado.

### 10.3.2. Ejemplo mínimo

```python
from typing import TypeVar

T = TypeVar("T")

def primero(valores: list[T]) -> T:
    if not valores:
        raise ValueError("lista vacía")
    return valores[0]

print(primero([1, 2, 3]))
print(primero(["a", "b"]))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.3.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Templates y programación genérica en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 10.3.4. Código explicativo previsto

`10_03_generics_typevar_y_funciones_genericas.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Generics, TypeVar y funciones genéricas** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.3.5. Ideas importantes

- **TypeVar** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **generic** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **type parameter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **container** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **inference** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Los genéricos expresan relaciones entre tipos de entrada y salida sin duplicar implementación.

### 10.3.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `Any` cuando existe una relación de tipos importante. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Trasladar literalmente el modelo de templates de C++. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Introducir genéricos donde una interfaz concreta es suficiente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.3.7. Ejercicio propuesto

Diseña una función genérica `ultimo` que conserve el tipo del elemento.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.3.8. Mini resumen

Los genéricos expresan relaciones entre tipos de entrada y salida sin duplicar implementación. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.3.9. Conexiones con otros apartados

- [10.2. Alias, Literal, Final y tipos de dominio](#10-2-alias-literal-final-y-tipos-de-dominio): concepto anterior dentro del mismo bloque.
- [10.4. Protocol y tipado estructural](#10-4-protocol-y-tipado-estructural): siguiente paso dentro del mismo bloque.
- [Templates y programación genérica en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="10-4-protocol-y-tipado-estructural"></a>

## 10.4. Protocol y tipado estructural

> `Protocol` permite describir una interfaz por comportamiento sin exigir herencia explícita.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.4. Protocol y tipado estructural"]
    A --> C1["Protocol"]
    A --> C2["structural typing"]
    A --> C3["duck typing"]
    A --> C4["interface"]
    A --> C5["runtime_checkable"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-4-protocol-y-tipado-estructural" "Ir a 10.4"
```

---

### 10.4.1. Objetivo e idea principal

Un `Protocol` formaliza para el type checker la intuición del duck typing. Una clase que tenga los miembros requeridos satisface el protocolo aunque no lo herede. Esto reduce acoplamiento nominal y resulta útil para dependencias intercambiables.

`@runtime_checkable` permite ciertas comprobaciones `isinstance`, pero son superficiales; la principal utilidad de Protocol es estática.

### 10.4.2. Ejemplo mínimo

```python
from typing import Protocol

class Legible(Protocol):
    def leer(self) -> float: ...


def promedio(origenes: list[Legible]) -> float:
    return sum(o.leer() for o in origenes) / len(origenes)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.4.3. Código explicativo previsto

`10_04_protocol_y_tipado_estructural.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Protocol y tipado estructural** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.4.4. Ideas importantes

- **Protocol** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **structural typing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **duck typing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **interface** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **runtime_checkable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `Protocol` permite describir una interfaz por comportamiento sin exigir herencia explícita.

### 10.4.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Confundir Protocol con ABC. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Creer que runtime_checkable valida firmas completas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear protocolos gigantes que obligan a depender de demasiado comportamiento. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.4.6. Ejercicio propuesto

Define un protocolo con `guardar(texto: str) -> None` y dos implementaciones conceptuales no relacionadas.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.4.7. Mini resumen

`Protocol` permite describir una interfaz por comportamiento sin exigir herencia explícita. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.4.8. Conexiones con otros apartados

- [10.3. Generics, TypeVar y funciones genéricas](#10-3-generics-typevar-y-funciones-genericas): concepto anterior dentro del mismo bloque.
- [10.5. unittest y estructura básica de pruebas](#10-5-unittest-y-estructura-basica-de-pruebas): siguiente paso dentro del mismo bloque.

---
<a id="10-5-unittest-y-estructura-basica-de-pruebas"></a>

## 10.5. unittest y estructura básica de pruebas

> La biblioteca estándar incluye un framework completo de pruebas unitarias.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.5. unittest y estructura básica de pruebas"]
    A --> C1["unittest"]
    A --> C2["TestCase"]
    A --> C3["assertEqual"]
    A --> C4["setUp"]
    A --> C5["test discovery"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-5-unittest-y-estructura-basica-de-pruebas" "Ir a 10.5"
```

---

### 10.5.1. Objetivo e idea principal

Una prueba debe ser reproducible, aislar el comportamiento relevante y fallar por una razón clara. `unittest.TestCase` ofrece métodos de aserción y hooks de preparación/limpieza. El nombre `test_...` permite descubrimiento convencional.

No es obligatorio que cada prueba sea “unitaria” en sentido estricto; conviene distinguir pruebas unitarias, integración y sistema según las dependencias reales.

### 10.5.2. Ejemplo mínimo

```python
import unittest


def saturar(x, minimo=0.0, maximo=1.0):
    return max(minimo, min(x, maximo))

class TestSaturar(unittest.TestCase):
    def test_limite_superior(self):
        self.assertEqual(saturar(2.0), 1.0)

    def test_intervalo(self):
        self.assertEqual(saturar(0.4), 0.4)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.5.3. Código explicativo previsto

`10_05_unittest_y_estructura_basica_de_pruebas.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **unittest y estructura básica de pruebas** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.5.4. Ideas importantes

- **unittest** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **TestCase** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **assertEqual** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **setUp** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **test discovery** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: La biblioteca estándar incluye un framework completo de pruebas unitarias.

### 10.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Probar solo el caso feliz. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Una prueba que depende del orden de ejecución de otras. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Assertions genéricas con mensajes poco informativos cuando existe una aserción específica. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.5.6. Ejercicio propuesto

Escribe casos para valores inferior, interior, límites exactos y superior de una función de saturación.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.5.7. Mini resumen

La biblioteca estándar incluye un framework completo de pruebas unitarias. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.5.8. Conexiones con otros apartados

- [10.4. Protocol y tipado estructural](#10-4-protocol-y-tipado-estructural): concepto anterior dentro del mismo bloque.
- [10.6. pytest: asserts, fixtures y parametrización](#10-6-pytest-asserts-fixtures-y-parametrizacion): siguiente paso dentro del mismo bloque.

---
<a id="10-6-pytest-asserts-fixtures-y-parametrizacion"></a>

## 10.6. pytest: asserts, fixtures y parametrización

> `pytest` reduce boilerplate y añade fixtures y parametrización muy expresivas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.6. pytest: asserts, fixtures y parametrización"]
    A --> C1["pytest"]
    A --> C2["fixture"]
    A --> C3["parametrize"]
    A --> C4["assert"]
    A --> C5["discovery"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-6-pytest-asserts-fixtures-y-parametrizacion" "Ir a 10.6"
```

---

### 10.6.1. Objetivo e idea principal

Pytest no forma parte de la biblioteca estándar, pero es una herramienta muy extendida. Utiliza `assert` normal y reescritura de asserts para mensajes ricos. Las fixtures modelan dependencias de pruebas y `@pytest.mark.parametrize` permite expresar tablas de casos sin duplicar funciones.

Una fixture debe representar una dependencia reutilizable, no convertirse en un sistema oculto de inicialización global difícil de seguir.

### 10.6.2. Ejemplo mínimo

```python
# test_conversion.py
import pytest


def c_a_k(c):
    return c + 273.15

@pytest.mark.parametrize("c, esperado", [
    (0.0, 273.15),
    (100.0, 373.15),
    (-273.15, 0.0),
])
def test_c_a_k(c, esperado):
    assert c_a_k(c) == pytest.approx(esperado)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.6.3. Código explicativo previsto

`10_06_pytest_asserts_fixtures_y_parametrizacion.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **pytest: asserts, fixtures y parametrización** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.6.4. Ideas importantes

- **pytest** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **fixture** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **parametrize** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **assert** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **discovery** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `pytest` reduce boilerplate y añade fixtures y parametrización muy expresivas.

### 10.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear fixtures enormes y con demasiados efectos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Parametrizar casos sin nombres cuando son difíciles de interpretar. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Comparar floats con igualdad exacta. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.6.6. Ejercicio propuesto

Parametriza una función de conversión con al menos cinco casos y usa `pytest.approx` para floats.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.6.7. Mini resumen

`pytest` reduce boilerplate y añade fixtures y parametrización muy expresivas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.6.8. Conexiones con otros apartados

- [10.5. unittest y estructura básica de pruebas](#10-5-unittest-y-estructura-basica-de-pruebas): concepto anterior dentro del mismo bloque.
- [10.7. Mocks, monkeypatch y límites de una prueba](#10-7-mocks-monkeypatch-y-limites-de-una-prueba): siguiente paso dentro del mismo bloque.

---
<a id="10-7-mocks-monkeypatch-y-limites-de-una-prueba"></a>

## 10.7. Mocks, monkeypatch y límites de una prueba

> Un mock sustituye una colaboración para observar o controlar interacciones; no debe reemplazar cada objeto real.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.7. Mocks, monkeypatch y límites de una prueba"]
    A --> C1["mock"]
    A --> C2["unittest.mock"]
    A --> C3["patch"]
    A --> C4["dependency"]
    A --> C5["test double"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-7-mocks-monkeypatch-y-limites-de-una-prueba" "Ir a 10.7"
```

---

### 10.7.1. Objetivo e idea principal

`unittest.mock` permite crear objetos simulados y parchear nombres. El punto correcto de `patch` es **donde el código bajo prueba busca el nombre**, no necesariamente donde se definió originalmente. Mocks son útiles para tiempo, red, filesystem o servicios externos.

Abusar de mocks acopla la prueba a detalles de implementación: una refactorización puede romper tests aunque el comportamiento público siga siendo correcto.

### 10.7.2. Ejemplo mínimo

```python
from unittest.mock import Mock

fuente = Mock()
fuente.leer.return_value = 12.5

valor = fuente.leer()
fuente.leer.assert_called_once_with()
print(valor)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.7.3. Código explicativo previsto

`10_07_mocks_monkeypatch_y_limites_de_una_prueba.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Mocks, monkeypatch y límites de una prueba** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.7.4. Ideas importantes

- **mock** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **unittest.mock** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **patch** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **dependency** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **test double** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un mock sustituye una colaboración para observar o controlar interacciones; no debe reemplazar cada objeto real.

### 10.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Mockear toda la lógica interna. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Parchar el módulo equivocado. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Afirmar cada llamada interna en lugar del resultado observable. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.7.6. Ejercicio propuesto

Diseña una función que dependa de un reloj inyectado y prueba su lógica con un mock sin esperar tiempo real.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.7.7. Mini resumen

Un mock sustituye una colaboración para observar o controlar interacciones; no debe reemplazar cada objeto real. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.7.8. Conexiones con otros apartados

- [10.6. pytest: asserts, fixtures y parametrización](#10-6-pytest-asserts-fixtures-y-parametrizacion): concepto anterior dentro del mismo bloque.
- [10.8. PEP 8, nombres, docstrings y legibilidad](#10-8-pep-8-nombres-docstrings-y-legibilidad): siguiente paso dentro del mismo bloque.

---
<a id="10-8-pep-8-nombres-docstrings-y-legibilidad"></a>

## 10.8. PEP 8, nombres, docstrings y legibilidad

> El estilo busca consistencia y lectura; no es un sustituto de un buen diseño.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.8. PEP 8, nombres, docstrings y legibilidad"]
    A --> C1["PEP 8"]
    A --> C2["naming"]
    A --> C3["line length"]
    A --> C4["docstring"]
    A --> C5["readability"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-8-pep-8-nombres-docstrings-y-legibilidad" "Ir a 10.8"
```

---

### 10.8.1. Objetivo e idea principal

PEP 8 define convenciones ampliamente adoptadas: `snake_case` para funciones/variables, `CapWords` para clases y constantes en mayúsculas. Un formateador puede decidir detalles mecánicos, pero nombres, módulos y abstracciones siguen requiriendo criterio.

El código Pythonic no es el código con más trucos del lenguaje; es aquel que un lector familiarizado con Python puede entender con pocas sorpresas.

### 10.8.2. Ejemplo mínimo

```python
MAX_INTENTOS = 3

class FiltroMedia:
    pass


def calcular_media(valores):
    """Calcula la media aritmética de una secuencia no vacía."""
    return sum(valores) / len(valores)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.8.3. Código explicativo previsto

`10_08_pep_8_nombres_docstrings_y_legibilidad.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **PEP 8, nombres, docstrings y legibilidad** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.8.4. Ideas importantes

- **PEP 8** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **naming** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **line length** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **docstring** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **readability** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: El estilo busca consistencia y lectura; no es un sustituto de un buen diseño.

### 10.8.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Tratar PEP 8 como sustituto de arquitectura. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Nombres demasiado cortos fuera de contextos matemáticos claros. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Comentarios que describen literalmente cada línea. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.8.6. Ejercicio propuesto

Revisa un fragmento propio y cambia únicamente nombres/estructura para hacerlo más legible sin alterar su comportamiento.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.8.7. Mini resumen

El estilo busca consistencia y lectura; no es un sustituto de un buen diseño. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.8.8. Conexiones con otros apartados

- [10.7. Mocks, monkeypatch y límites de una prueba](#10-7-mocks-monkeypatch-y-limites-de-una-prueba): concepto anterior dentro del mismo bloque.
- [10.9. Formatters, linters y analizadores de tipos](#10-9-formatters-linters-y-analizadores-de-tipos): siguiente paso dentro del mismo bloque.

---
<a id="10-9-formatters-linters-y-analizadores-de-tipos"></a>

## 10.9. Formatters, linters y analizadores de tipos

> Automatizar comprobaciones mecánicas reduce discusiones y detecta errores antes de ejecutar.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.9. Formatters, linters y analizadores de tipos"]
    A --> C1["formatter"]
    A --> C2["linter"]
    A --> C3["type checker"]
    A --> C4["ruff"]
    A --> C5["mypy/pyright"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-9-formatters-linters-y-analizadores-de-tipos" "Ir a 10.9"
```

---

### 10.9.1. Objetivo e idea principal

Un formatter aplica formato estable; un linter detecta errores y convenciones; un type checker analiza anotaciones. Herramientas concretas como Ruff, Black, mypy o Pyright pueden combinarse según el proyecto. La configuración debe versionarse y ejecutarse de forma reproducible.

No conviene activar cientos de reglas sin comprenderlas. Se empieza con un conjunto útil y se endurece cuando el equipo puede mantenerlo.

### 10.9.2. Ejemplo mínimo

```python
# Ejemplo conceptual de comandos
# python -m pytest
# ruff check .
# ruff format --check .
# mypy src/
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.9.3. Código explicativo previsto

`10_09_formatters_linters_y_analizadores_de_tipos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Formatters, linters y analizadores de tipos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.9.4. Ideas importantes

- **formatter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **linter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **type checker** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **ruff** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **mypy/pyright** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Automatizar comprobaciones mecánicas reduce discusiones y detecta errores antes de ejecutar.

### 10.9.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Instalar herramientas globalmente y obtener resultados distintos entre máquinas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Silenciar todos los warnings en vez de decidir cuáles importan. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir formato con calidad de diseño. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.9.6. Ejercicio propuesto

Define un flujo local de tres pasos: formato/comprobación, type checking y tests; escribe qué debe ocurrir si uno falla.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.9.7. Mini resumen

Automatizar comprobaciones mecánicas reduce discusiones y detecta errores antes de ejecutar. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.9.8. Conexiones con otros apartados

- [10.8. PEP 8, nombres, docstrings y legibilidad](#10-8-pep-8-nombres-docstrings-y-legibilidad): concepto anterior dentro del mismo bloque.
- [10.10. pyproject.toml y configuración moderna de proyecto](#10-10-pyproject-toml-y-configuracion-moderna-de-proyecto): siguiente paso dentro del mismo bloque.

---
<a id="10-10-pyproject-toml-y-configuracion-moderna-de-proyecto"></a>

## 10.10. pyproject.toml y configuración moderna de proyecto

> `pyproject.toml` centraliza metadatos de build y configuración de muchas herramientas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.10. pyproject.toml y configuración moderna de proyecto"]
    A --> C1["pyproject.toml"]
    A --> C2["build-system"]
    A --> C3["project metadata"]
    A --> C4["dependencies"]
    A --> C5["tool"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-10-pyproject-toml-y-configuracion-moderna-de-proyecto" "Ir a 10.10"
```

---

### 10.10.1. Objetivo e idea principal

El estándar `pyproject.toml` permite declarar el sistema de build y metadatos del proyecto, y muchas herramientas usan secciones `[tool.*]` para su configuración. El detalle del backend (Hatchling, setuptools, Flit, etc.) puede cambiar; el concepto importante es separar metadatos declarativos del código de instalación.

Las invocaciones directas antiguas de `setup.py` no son el camino moderno recomendado para construir/publicar paquetes; PyPA documenta las herramientas actuales.

### 10.10.2. Fuentes específicas

- [Writing your pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)

### 10.10.3. Ejemplo mínimo

```toml
# pyproject.toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "ejemplo-python"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = []
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.10.4. Código explicativo previsto

`10_10_pyproject_toml_y_configuracion_moderna_de_proyecto.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **pyproject.toml y configuración moderna de proyecto** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.10.5. Ideas importantes

- **pyproject.toml** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **build-system** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **project metadata** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **dependencies** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **tool** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `pyproject.toml` centraliza metadatos de build y configuración de muchas herramientas.

### 10.10.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Copiar un pyproject enorme sin entenderlo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Mezclar configuración de aplicación con metadatos de packaging sin criterio. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ejecutar `setup.py` directamente siguiendo tutoriales antiguos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.10.7. Ejercicio propuesto

Escribe un `pyproject.toml` mínimo conceptual para un paquete sin dependencias y explica cada sección.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.10.8. Mini resumen

`pyproject.toml` centraliza metadatos de build y configuración de muchas herramientas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.10.9. Conexiones con otros apartados

- [10.9. Formatters, linters y analizadores de tipos](#10-9-formatters-linters-y-analizadores-de-tipos): concepto anterior dentro del mismo bloque.
- [10.11. requirements, dependencias directas y herramientas de entorno](#10-11-requirements-dependencias-directas-y-herramientas-de-entorno): siguiente paso dentro del mismo bloque.

---
<a id="10-11-requirements-dependencias-directas-y-herramientas-de-entorno"></a>

## 10.11. requirements, dependencias directas y herramientas de entorno

> Las dependencias deben poder reproducirse; requirements y metadatos de proyecto resuelven necesidades relacionadas pero no idénticas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.11. requirements, dependencias directas y herramientas de entorno"]
    A --> C1["requirements.txt"]
    A --> C2["dependency"]
    A --> C3["lock"]
    A --> C4["uv"]
    A --> C5["Poetry/Conda"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-11-requirements-dependencias-directas-y-herramientas-de-entorno" "Ir a 10.11"
```

---

### 10.11.1. Objetivo e idea principal

Un paquete declara normalmente **dependencias directas** en sus metadatos; una aplicación puede además congelar o bloquear versiones para reproducir un despliegue concreto. `pip`, `venv` y `pyproject.toml` serán la base explicada. Herramientas como uv, Poetry, PDM o Conda se nombran como alternativas/ecosistemas, no como requisito del lenguaje.

Un `pip freeze` captura el estado completo de un entorno, incluyendo dependencias transitivas; no equivale necesariamente a una lista curada de dependencias directas.

### 10.11.2. Ejemplo mínimo

```bash
# Terminal conceptual
python -m pip install -r requirements.txt
python -m pip freeze

# requirements.txt podría contener, por ejemplo:
# numpy>=2
# matplotlib>=3
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.11.3. Código explicativo previsto

`10_11_requirements_dependencias_directas_y_herramientas_de.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **requirements, dependencias directas y herramientas de entorno** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.11.4. Ideas importantes

- **requirements.txt** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **dependency** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **lock** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **uv** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Poetry/Conda** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las dependencias deben poder reproducirse; requirements y metadatos de proyecto resuelven necesidades relacionadas pero no idénticas.

### 10.11.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Tratar `pip freeze` como diseño automático de dependencias de una librería. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No distinguir dependencia directa y transitiva. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Mezclar varios gestores sin una política clara. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.11.6. Ejercicio propuesto

Compara una lista de dependencias directas de un proyecto con la salida completa de `pip freeze`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.11.7. Mini resumen

Las dependencias deben poder reproducirse; requirements y metadatos de proyecto resuelven necesidades relacionadas pero no idénticas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.11.8. Conexiones con otros apartados

- [10.10. pyproject.toml y configuración moderna de proyecto](#10-10-pyproject-toml-y-configuracion-moderna-de-proyecto): concepto anterior dentro del mismo bloque.
- [10.12. Construcción, instalación editable y publicación: visión general](#10-12-construccion-instalacion-editable-y-publicacion-vision-general): siguiente paso dentro del mismo bloque.

---
<a id="10-12-construccion-instalacion-editable-y-publicacion-vision-general"></a>

## 10.12. Construcción, instalación editable y publicación: visión general

> Packaging permite instalar el propio proyecto, distribuir wheels/sdists y definir comandos de consola.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["10. Typing, testing, calidad y herramientas de proyecto"] --> A["10.12. Construcción, instalación editable y publicación: visión general"]
    A --> C1["wheel"]
    A --> C2["sdist"]
    A --> C3["editable install"]
    A --> C4["build"]
    A --> C5["entry point"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-12-construccion-instalacion-editable-y-publicacion-vision-general" "Ir a 10.12"
```

---

### 10.12.1. Objetivo e idea principal

Durante desarrollo, una instalación editable (`pip install -e .`) permite importar el paquete desde su código fuente sin reconstruirlo en cada cambio. Para distribuir, herramientas de build generan artefactos como wheel y sdist. La publicación a PyPI es un proceso separado y no se necesita para proyectos privados.

El objetivo aquí es comprender el flujo, no convertir esta wiki en una guía de DevOps. Las credenciales y trusted publishing se tratarían solo si se necesitara publicar un paquete real.

### 10.12.2. Ejemplo mínimo

```text
# Flujo conceptual
# python -m pip install -e .
# python -m build
# dist/
#   paquete-0.1.0-py3-none-any.whl
#   paquete-0.1.0.tar.gz
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 10.12.3. Código explicativo previsto

`10_12_construccion_instalacion_editable_y_publicacion_visi.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Construcción, instalación editable y publicación: visión general** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 10.12.4. Ideas importantes

- **wheel** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **sdist** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **editable install** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **build** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **entry point** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Packaging permite instalar el propio proyecto, distribuir wheels/sdists y definir comandos de consola.

### 10.12.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Publicar sin probar el artefacto construido. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir import package y distribution package. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Versionar carpetas generadas sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 10.12.6. Ejercicio propuesto

Explica la diferencia conceptual entre “mi paquete importable”, “la distribución instalada” y “un wheel”.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 10.12.7. Mini resumen

Packaging permite instalar el propio proyecto, distribuir wheels/sdists y definir comandos de consola. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 10.12.8. Conexiones con otros apartados

- [10.11. requirements, dependencias directas y herramientas de entorno](#10-11-requirements-dependencias-directas-y-herramientas-de-entorno): concepto anterior dentro del mismo bloque.

---

<a id="11-programacion-asincrona-con-async-await-y-asyncio"></a>

# 11. Programación asíncrona con async, await y asyncio

Python incorpora sintaxis nativa para programación asíncrona. Aquí se explica lo suficiente para **leer y escribir código async moderno**: corutinas, event loop, tareas, grupos de tareas, timeouts, cancelación, iteradores y context managers asíncronos. No se desarrolla `threading` ni `multiprocessing`, que pertenecen a otro repositorio; tampoco se convierte este apartado en un tratado general de concurrencia.

## Bibliografía y enlaces de interés

- [asyncio](https://docs.python.org/3.14/library/asyncio.html)
- [Coroutines and Tasks](https://docs.python.org/3.14/library/asyncio-task.html)
- [Async with statement](https://docs.python.org/3.14/reference/compound_stmts.html#the-async-with-statement)
- [Async for statement](https://docs.python.org/3.14/reference/compound_stmts.html#the-async-for-statement)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["11. Programación asíncrona con async,<br/>await y asyncio"]
    P --> S
    S --> A1["11.1. Qué es una corutina y sintaxis<br/>async/await"]
    S --> A2["11.2. Event loop y asyncio.run()"]
    S --> A3["11.3. Tasks y create_task()"]
    S --> A4["11.4. gather y TaskGroup"]
    S --> A5["11.5. Timeouts, cancelación y cleanup"]
    S --> A6["11.6. async for e iteradores<br/>asíncronos"]
    S --> A7["11.7. async with y context managers<br/>asíncronos"]
    S --> A8["11.8. Cuándo usar asyncio y dónde<br/>termina este temario"]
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
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir al apartado 11"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-1-que-es-una-corutina-y-sintaxis-async-await" "Ir a 11.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-2-event-loop-y-asyncio-run" "Ir a 11.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-3-tasks-y-create-task" "Ir a 11.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-4-gather-y-taskgroup" "Ir a 11.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-5-timeouts-cancelacion-y-cleanup" "Ir a 11.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-6-async-for-e-iteradores-asincronos" "Ir a 11.6"
    click A7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-7-async-with-y-context-managers-asincronos" "Ir a 11.7"
    click A8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-8-cuando-usar-asyncio-y-donde-termina-este-temario" "Ir a 11.8"
```

---

<a id="11-1-que-es-una-corutina-y-sintaxis-async-await"></a>

## 11.1. Qué es una corutina y sintaxis async/await

> `async def` define una función de corutina; llamarla crea un objeto corutina que debe ser esperado o programado.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["11. Programación asíncrona con async, await y asyncio"] --> A["11.1. Qué es una corutina y sintaxis async/await"]
    A --> C1["async def"]
    A --> C2["coroutine"]
    A --> C3["await"]
    A --> C4["cooperative"]
    A --> C5["I/O"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir a 11. Programación asíncrona con async, await y asyncio"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-1-que-es-una-corutina-y-sintaxis-async-await" "Ir a 11.1"
```

---

### 11.1.1. Objetivo e idea principal

Una corutina puede suspenderse en un `await` para permitir que el event loop progrese con otras tareas. Esta suspensión es **cooperativa**: el código debe alcanzar puntos de espera. La principal utilidad aparece en trabajo con muchas operaciones de E/S concurrentes, como sockets o servicios.

Llamar a una función `async def` no ejecuta hasta el final su cuerpo como una función normal; devuelve un objeto de corutina. Ejecutarlo requiere un contexto asíncrono o un punto de entrada como `asyncio.run`.

### 11.1.2. Ejemplo mínimo

```python
import asyncio

async def saludar():
    await asyncio.sleep(0.01)
    return "hola"

async def main():
    mensaje = await saludar()
    print(mensaje)

# asyncio.run(main())
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 11.1.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Concurrencia/asíncronía: consultar repositorio específico, no la hoja de C++ básica](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 11.1.4. Código explicativo previsto

`11_01_que_es_una_corutina_y_sintaxis_async_await.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Qué es una corutina y sintaxis async/await** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 11.1.5. Ideas importantes

- **async def** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **coroutine** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **await** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cooperative** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **I/O** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `async def` define una función de corutina; llamarla crea un objeto corutina que debe ser esperado o programado.

### 11.1.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Olvidar `await` y quedarse con un objeto coroutine. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `time.sleep` dentro de una corutina y bloquear el event loop. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Asumir que `async` hace automáticamente más rápido cualquier cálculo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 11.1.7. Ejercicio propuesto

Escribe dos corutinas sencillas que esperen tiempos distintos con `asyncio.sleep` y devuelve un valor.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 11.1.8. Mini resumen

`async def` define una función de corutina; llamarla crea un objeto corutina que debe ser esperado o programado. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 11.1.9. Conexiones con otros apartados

- [11.2. Event loop y asyncio.run()](#11-2-event-loop-y-asyncio-run): siguiente paso dentro del mismo bloque.
- [Concurrencia/asíncronía: consultar repositorio específico, no la hoja de C++ básica](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="11-2-event-loop-y-asyncio-run"></a>

## 11.2. Event loop y asyncio.run()

> El event loop coordina cuándo reanudar corutinas y callbacks preparados.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["11. Programación asíncrona con async, await y asyncio"] --> A["11.2. Event loop y asyncio.run()"]
    A --> C1["event loop"]
    A --> C2["asyncio.run"]
    A --> C3["scheduler"]
    A --> C4["ready"]
    A --> C5["awaitable"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir a 11. Programación asíncrona con async, await y asyncio"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-2-event-loop-y-asyncio-run" "Ir a 11.2"
```

---

### 11.2.1. Objetivo e idea principal

`asyncio.run(main())` crea un event loop, ejecuta la corutina principal y realiza limpieza al terminar. En una aplicación normal debe utilizarse como frontera de alto nivel, no invocarse repetidamente dentro de código ya asíncrono.

Entornos como Jupyter pueden tener su propio event loop activo, por lo que el patrón de ejecución interactiva puede diferir de un script. Esa diferencia es del entorno, no de la sintaxis de las corutinas.

### 11.2.2. Ejemplo mínimo

```python
import asyncio

async def main():
    print("inicio")
    await asyncio.sleep(0)
    print("fin")

if __name__ == "__main__":
    asyncio.run(main())
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 11.2.3. Código explicativo previsto

`11_02_event_loop_y_asyncio_run.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Event loop y asyncio.run()** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 11.2.4. Ideas importantes

- **event loop** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **asyncio.run** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **scheduler** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **ready** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **awaitable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: El event loop coordina cuándo reanudar corutinas y callbacks preparados.

### 11.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Llamar `asyncio.run` desde una corutina en un loop ya activo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear loops manuales sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir el loop con un hilo adicional. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 11.2.6. Ejercicio propuesto

Crea un script con un único `asyncio.run(main())` y explica qué parte actúa como frontera sync→async.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 11.2.7. Mini resumen

El event loop coordina cuándo reanudar corutinas y callbacks preparados. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 11.2.8. Conexiones con otros apartados

- [11.1. Qué es una corutina y sintaxis async/await](#11-1-que-es-una-corutina-y-sintaxis-async-await): concepto anterior dentro del mismo bloque.
- [11.3. Tasks y create_task()](#11-3-tasks-y-create-task): siguiente paso dentro del mismo bloque.

---
<a id="11-3-tasks-y-create-task"></a>

## 11.3. Tasks y create_task()

> Una Task programa una corutina para que avance concurrentemente dentro del mismo event loop.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["11. Programación asíncrona con async, await y asyncio"] --> A["11.3. Tasks y create_task()"]
    A --> C1["Task"]
    A --> C2["create_task"]
    A --> C3["concurrent"]
    A --> C4["await"]
    A --> C5["lifecycle"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir a 11. Programación asíncrona con async, await y asyncio"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-3-tasks-y-create-task" "Ir a 11.3"
```

---

### 11.3.1. Objetivo e idea principal

`asyncio.create_task(coro())` envuelve una corutina y la programa. Mantener una referencia a la task permite esperarla, cancelarla o consultar su resultado. Crear tareas y olvidarlas (“fire and forget”) puede hacer que errores queden sin observar o que el programa termine antes.

La concurrencia de tasks no implica ejecución paralela de bytecode Python. El objetivo aquí es coordinar esperas, no explicar paralelismo de CPU.

### 11.3.2. Ejemplo mínimo

```python
import asyncio

async def trabajo(nombre, retraso):
    await asyncio.sleep(retraso)
    return nombre

async def main():
    a = asyncio.create_task(trabajo("A", 0.02))
    b = asyncio.create_task(trabajo("B", 0.01))
    print(await a, await b)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 11.3.3. Código explicativo previsto

`11_03_tasks_y_create_task.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Tasks y create_task()** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 11.3.4. Ideas importantes

- **Task** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **create_task** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **concurrent** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **await** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **lifecycle** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una Task programa una corutina para que avance concurrentemente dentro del mismo event loop.

### 11.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear tasks sin conservar/esperar resultados. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Pensar que task equivale a proceso o hilo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No manejar excepciones producidas por tareas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 11.3.6. Ejercicio propuesto

Lanza tres tareas que devuelvan su identificador y espera todas de forma explícita.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 11.3.7. Mini resumen

Una Task programa una corutina para que avance concurrentemente dentro del mismo event loop. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 11.3.8. Conexiones con otros apartados

- [11.2. Event loop y asyncio.run()](#11-2-event-loop-y-asyncio-run): concepto anterior dentro del mismo bloque.
- [11.4. gather y TaskGroup](#11-4-gather-y-taskgroup): siguiente paso dentro del mismo bloque.

---
<a id="11-4-gather-y-taskgroup"></a>

## 11.4. gather y TaskGroup

> Varias operaciones asíncronas pueden coordinarse; TaskGroup aporta concurrencia estructurada.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["11. Programación asíncrona con async, await y asyncio"] --> A["11.4. gather y TaskGroup"]
    A --> C1["gather"]
    A --> C2["TaskGroup"]
    A --> C3["structured concurrency"]
    A --> C4["exception"]
    A --> C5["group"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir a 11. Programación asíncrona con async, await y asyncio"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-4-gather-y-taskgroup" "Ir a 11.4"
```

---

### 11.4.1. Objetivo e idea principal

`asyncio.gather` espera múltiples awaitables y devuelve resultados en el orden de entrada. `asyncio.TaskGroup` delimita un grupo de tareas dentro de un context manager asíncrono y facilita tratar fallos del conjunto de forma estructurada.

Para código nuevo complejo, la concurrencia estructurada ayuda a garantizar que las tareas creadas dentro de un ámbito terminen antes de salir. Conviene estudiar con cuidado cómo se propagan excepciones y cancelaciones.

### 11.4.2. Ejemplo mínimo

```python
import asyncio

async def cuadrado(x):
    await asyncio.sleep(0)
    return x * x

async def main():
    resultados = await asyncio.gather(*(cuadrado(x) for x in range(4)))
    print(resultados)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 11.4.3. Código explicativo previsto

`11_04_gather_y_taskgroup.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **gather y TaskGroup** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 11.4.4. Ideas importantes

- **gather** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **TaskGroup** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **structured concurrency** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **exception** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **group** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Varias operaciones asíncronas pueden coordinarse; TaskGroup aporta concurrencia estructurada.

### 11.4.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Suponer que gather maneja todos los fallos como se desea sin leer su semántica. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear tareas con vida mayor que el ámbito que las necesita. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ignorar ExceptionGroup en escenarios de TaskGroup. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 11.4.6. Ejercicio propuesto

Resuelve cuatro operaciones independientes con `gather` y después dibuja cómo las agruparías conceptualmente en un TaskGroup.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 11.4.7. Mini resumen

Varias operaciones asíncronas pueden coordinarse; TaskGroup aporta concurrencia estructurada. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 11.4.8. Conexiones con otros apartados

- [11.3. Tasks y create_task()](#11-3-tasks-y-create-task): concepto anterior dentro del mismo bloque.
- [11.5. Timeouts, cancelación y cleanup](#11-5-timeouts-cancelacion-y-cleanup): siguiente paso dentro del mismo bloque.

---
<a id="11-5-timeouts-cancelacion-y-cleanup"></a>

## 11.5. Timeouts, cancelación y cleanup

> Las operaciones async deben diseñarse pensando en que pueden ser canceladas mientras esperan.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["11. Programación asíncrona con async, await y asyncio"] --> A["11.5. Timeouts, cancelación y cleanup"]
    A --> C1["timeout"]
    A --> C2["cancel"]
    A --> C3["CancelledError"]
    A --> C4["cleanup"]
    A --> C5["finally"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir a 11. Programación asíncrona con async, await y asyncio"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-5-timeouts-cancelacion-y-cleanup" "Ir a 11.5"
```

---

### 11.5.1. Objetivo e idea principal

Una tarea puede recibir cancelación en un punto de suspensión. El código que posee recursos debe liberar estado mediante `try/finally` o context managers. Los timeouts convierten una espera potencialmente indefinida en una política explícita de la aplicación.

Cancelar no debe confundirse con matar de forma abrupta un proceso: es un mecanismo cooperativo y el código tiene oportunidad de limpiar. Suprimir cancelación sin una razón muy concreta puede romper la estructura de la aplicación.

### 11.5.2. Ejemplo mínimo

```python
import asyncio

async def operacion():
    try:
        await asyncio.sleep(10)
    finally:
        print("limpieza")

async def main():
    try:
        await asyncio.wait_for(operacion(), timeout=0.01)
    except TimeoutError:
        print("timeout")
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 11.5.3. Código explicativo previsto

`11_05_timeouts_cancelacion_y_cleanup.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Timeouts, cancelación y cleanup** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 11.5.4. Ideas importantes

- **timeout** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cancel** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **CancelledError** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cleanup** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **finally** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las operaciones async deben diseñarse pensando en que pueden ser canceladas mientras esperan.

### 11.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Ignorar cancelación y dejar recursos inconsistentes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar timeouts mágicos sin contexto. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Capturar excepciones demasiado amplias y tragarse la cancelación. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 11.5.6. Ejercicio propuesto

Crea una corutina con `try/finally` y comprueba conceptualmente qué limpieza debe ejecutarse al expirar un timeout.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 11.5.7. Mini resumen

Las operaciones async deben diseñarse pensando en que pueden ser canceladas mientras esperan. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 11.5.8. Conexiones con otros apartados

- [11.4. gather y TaskGroup](#11-4-gather-y-taskgroup): concepto anterior dentro del mismo bloque.
- [11.6. async for e iteradores asíncronos](#11-6-async-for-e-iteradores-asincronos): siguiente paso dentro del mismo bloque.

---
<a id="11-6-async-for-e-iteradores-asincronos"></a>

## 11.6. async for e iteradores asíncronos

> Un iterador asíncrono produce elementos cuyo siguiente valor puede requerir espera.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["11. Programación asíncrona con async, await y asyncio"] --> A["11.6. async for e iteradores asíncronos"]
    A --> C1["async for"]
    A --> C2["__aiter__"]
    A --> C3["__anext__"]
    A --> C4["stream"]
    A --> C5["asynchronous iterator"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir a 11. Programación asíncrona con async, await y asyncio"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-6-async-for-e-iteradores-asincronos" "Ir a 11.6"
```

---

### 11.6.1. Objetivo e idea principal

`async for` es útil para streams donde obtener el siguiente elemento implica E/S: mensajes de red, páginas de una API o eventos. El protocolo usa `__aiter__` y `__anext__`, que devuelve un awaitable y termina mediante `StopAsyncIteration`.

No hay razón para convertir una lista local normal en un iterador asíncrono. La asincronía debe corresponder a una espera real o a una API que la exija.

### 11.6.2. Ejemplo mínimo

```python
import asyncio

async def muestras():
    for x in range(3):
        await asyncio.sleep(0)
        yield x

async def main():
    async for x in muestras():
        print(x)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 11.6.3. Código explicativo previsto

`11_06_async_for_e_iteradores_asincronos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **async for e iteradores asíncronos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 11.6.4. Ideas importantes

- **async for** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__aiter__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__anext__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **stream** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **asynchronous iterator** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un iterador asíncrono produce elementos cuyo siguiente valor puede requerir espera.

### 11.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar async generators para datos puramente locales sin beneficio. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Intentar recorrer un async iterator con `for` normal. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Materializar streams infinitos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 11.6.6. Ejercicio propuesto

Escribe un async generator que emita cinco valores simulando espera y consúmelo con `async for`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 11.6.7. Mini resumen

Un iterador asíncrono produce elementos cuyo siguiente valor puede requerir espera. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 11.6.8. Conexiones con otros apartados

- [11.5. Timeouts, cancelación y cleanup](#11-5-timeouts-cancelacion-y-cleanup): concepto anterior dentro del mismo bloque.
- [11.7. async with y context managers asíncronos](#11-7-async-with-y-context-managers-asincronos): siguiente paso dentro del mismo bloque.

---
<a id="11-7-async-with-y-context-managers-asincronos"></a>

## 11.7. async with y context managers asíncronos

> `async with` permite que la adquisición o liberación de un recurso requiera await.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["11. Programación asíncrona con async, await y asyncio"] --> A["11.7. async with y context managers asíncronos"]
    A --> C1["async with"]
    A --> C2["__aenter__"]
    A --> C3["__aexit__"]
    A --> C4["asynccontextmanager"]
    A --> C5["resource"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir a 11. Programación asíncrona con async, await y asyncio"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-7-async-with-y-context-managers-asincronos" "Ir a 11.7"
```

---

### 11.7.1. Objetivo e idea principal

Una conexión de red puede necesitar una operación asíncrona para abrirse o cerrarse. El protocolo asíncrono replica la idea de `with` con `__aenter__`/`__aexit__`. `contextlib.asynccontextmanager` permite construirlo con un async generator.

El objetivo es mantener la misma propiedad que en el código síncrono: la vida del recurso queda delimitada explícitamente por un bloque.

### 11.7.2. Ejemplo mínimo

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def recurso():
    print("abrir")
    try:
        yield "conexion"
    finally:
        print("cerrar")

# async with recurso() as r:
#     ...
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 11.7.3. Código explicativo previsto

`11_07_async_with_y_context_managers_asincronos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **async with y context managers asíncronos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 11.7.4. Ideas importantes

- **async with** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__aenter__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__aexit__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **asynccontextmanager** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **resource** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `async with` permite que la adquisición o liberación de un recurso requiera await.

### 11.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Confundir `with` y `async with`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No liberar recursos cuando una operación falla. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear una API async si toda la gestión real es síncrona y trivial. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 11.7.6. Ejercicio propuesto

Implementa conceptualmente un context manager asíncrono para un recurso simulado y fuerza una excepción dentro del bloque.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 11.7.7. Mini resumen

`async with` permite que la adquisición o liberación de un recurso requiera await. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 11.7.8. Conexiones con otros apartados

- [11.6. async for e iteradores asíncronos](#11-6-async-for-e-iteradores-asincronos): concepto anterior dentro del mismo bloque.
- [11.8. Cuándo usar asyncio y dónde termina este temario](#11-8-cuando-usar-asyncio-y-donde-termina-este-temario): siguiente paso dentro del mismo bloque.

---
<a id="11-8-cuando-usar-asyncio-y-donde-termina-este-temario"></a>

## 11.8. Cuándo usar asyncio y dónde termina este temario

> Asyncio es especialmente adecuado para muchas esperas de E/S; no sustituye a un modelo de paralelismo de CPU.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["11. Programación asíncrona con async, await y asyncio"] --> A["11.8. Cuándo usar asyncio y dónde termina este temario"]
    A --> C1["I/O-bound"]
    A --> C2["CPU-bound"]
    A --> C3["boundary"]
    A --> C4["blocking call"]
    A --> C5["design"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir a 11. Programación asíncrona con async, await y asyncio"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-8-cuando-usar-asyncio-y-donde-termina-este-temario" "Ir a 11.8"
```

---

### 11.8.1. Objetivo e idea principal

Una función que realiza un cálculo largo sin `await` bloquea el event loop y retrasa todas las tareas. Del mismo modo, una librería síncrona que bloquea puede impedir la concurrencia asíncrona. Resolver esas fronteras puede requerir otras técnicas de concurrencia, que **no se desarrollan aquí**.

Esta wiki debe dejar claro el modelo de `asyncio`, pero `threading`, `multiprocessing`, sincronización y paralelismo tendrán un repositorio independiente, igual que en el caso de C++.

### 11.8.2. Ejemplo mínimo

```text
# Regla mental aproximada:
# - muchas esperas cooperativas -> asyncio puede encajar
# - cálculo largo en Python -> no se arregla añadiendo async
# - llamadas bloqueantes -> necesitan una estrategia de integración
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 11.8.3. Alcance avanzado

Los modelos basados en hilos y procesos quedan deliberadamente fuera y se enlazarán al repositorio de concurrencia cuando exista.

### 11.8.4. Código explicativo previsto

`11_08_cuando_usar_asyncio_y_donde_termina_este_temario.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Cuándo usar asyncio y dónde termina este temario** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 11.8.5. Ideas importantes

- **I/O-bound** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **CPU-bound** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **boundary** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **blocking call** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **design** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Asyncio es especialmente adecuado para muchas esperas de E/S; no sustituye a un modelo de paralelismo de CPU.

### 11.8.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Añadir async a funciones CPU-bound esperando paralelismo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Mezclar APIs síncronas bloqueantes dentro del loop sin analizarlo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Convertir toda aplicación en async si no existe necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 11.8.7. Ejercicio propuesto

Clasifica diez tareas (leer archivo, esperar HTTP, multiplicar matrices, dormir, parsear JSON, etc.) según si `asyncio` aporta algo o no.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 11.8.8. Mini resumen

Asyncio es especialmente adecuado para muchas esperas de E/S; no sustituye a un modelo de paralelismo de CPU. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 11.8.9. Conexiones con otros apartados

- [11.7. async with y context managers asíncronos](#11-7-async-with-y-context-managers-asincronos): concepto anterior dentro del mismo bloque.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Python-(7) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))

La siguiente página continúa con **12. NumPy: cálculo numérico y arrays multidimensionales**.

> **Siguiente lectura recomendada:** [12.1. ndarray frente a listas de Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-1-ndarray-frente-a-listas-de-python)

---

[⬆️ Volver al índice de esta página](#indice-python-6)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
