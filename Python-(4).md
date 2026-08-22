<a id="inicio-python-4"></a>

# Python (4)

> Continuación de la hoja **Python**. Esta página reúne los apartados **8** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- [Volver a Python (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2))
- [Volver a Python (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3))

## ➡️ Páginas siguientes

- [Ir a Python (5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5))
- [Ir a Python (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6))
- [Ir a Python (7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))
- [Ir a Python (8)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8))
- [Ir a Python (9)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9))

---

<a id="indice-python-4"></a>

## 📑 Índice de esta página

8. [Programación orientada a objetos en Python](#8-programacion-orientada-a-objetos-en-python)
   - [8.1. Clases, instancias, self y __init__](#8-1-clases-instancias-self-y-init)
   - [8.2. Atributos de instancia y atributos de clase](#8-2-atributos-de-instancia-y-atributos-de-clase)
   - [8.3. Métodos de instancia, classmethod y staticmethod](#8-3-metodos-de-instancia-classmethod-y-staticmethod)
   - [8.4. Encapsulación, convenciones de nombres y property](#8-4-encapsulacion-convenciones-de-nombres-y-property)
   - [8.5. Herencia, super() y Method Resolution Order](#8-5-herencia-super-y-method-resolution-order)
   - [8.6. Composición y delegación](#8-6-composicion-y-delegacion)
   - [8.7. Polimorfismo y duck typing](#8-7-polimorfismo-y-duck-typing)
   - [8.8. Clases abstractas con abc](#8-8-clases-abstractas-con-abc)
   - [8.9. dataclasses para modelos de datos](#8-9-dataclasses-para-modelos-de-datos)
   - [8.10. Enum, IntEnum y estados explícitos](#8-10-enum-intenum-y-estados-explicitos)
   - [8.11. Métodos especiales y sobrecarga de operadores](#8-11-metodos-especiales-y-sobrecarga-de-operadores)
   - [8.12. __slots__ como optimización y restricción opcional](#8-12-slots-como-optimizacion-y-restriccion-opcional)

---

<a id="8-programacion-orientada-a-objetos-en-python"></a>

# 8. Programación orientada a objetos en Python

La orientación a objetos en Python se apoya en su modelo dinámico: las clases también son objetos, los métodos son atributos y el polimorfismo suele basarse en comportamiento antes que en jerarquías rígidas. El bloque recorre clases desde cero hasta herencia, composición, propiedades, ABC, `dataclass`, `Enum`, métodos especiales y una introducción a `__slots__`.

## 📚 Bibliografía y enlaces de interés

- [Classes](https://docs.python.org/3.14/tutorial/classes.html)
- [Data model](https://docs.python.org/3.14/reference/datamodel.html)
- [dataclasses](https://docs.python.org/3.14/library/dataclasses.html)
- [abc](https://docs.python.org/3.14/library/abc.html)
- [enum](https://docs.python.org/3.14/library/enum.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    SEC["8. Programación orientada a objetos en Python"]
    SEC --> A8_1["8.1. Clases, instancias, self y __init__"]
    click A8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-1-clases-instancias-self-y-init" "Ir a 8.1"
    SEC --> A8_2["8.2. Atributos de instancia y atributos de clase"]
    click A8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-2-atributos-de-instancia-y-atributos-de-clase" "Ir a 8.2"
    SEC --> A8_3["8.3. Métodos de instancia, classmethod y staticmethod"]
    click A8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-3-metodos-de-instancia-classmethod-y-staticmethod" "Ir a 8.3"
    SEC --> A8_4["8.4. Encapsulación, convenciones de nombres y property"]
    click A8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-4-encapsulacion-convenciones-de-nombres-y-property" "Ir a 8.4"
    SEC --> A8_5["8.5. Herencia, super() y Method Resolution Order"]
    click A8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-5-herencia-super-y-method-resolution-order" "Ir a 8.5"
    SEC --> A8_6["8.6. Composición y delegación"]
    click A8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-6-composicion-y-delegacion" "Ir a 8.6"
    SEC --> A8_7["8.7. Polimorfismo y duck typing"]
    click A8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-7-polimorfismo-y-duck-typing" "Ir a 8.7"
    SEC --> A8_8["8.8. Clases abstractas con abc"]
    click A8_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-8-clases-abstractas-con-abc" "Ir a 8.8"
    SEC --> A8_9["8.9. dataclasses para modelos de datos"]
    click A8_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-9-dataclasses-para-modelos-de-datos" "Ir a 8.9"
    SEC --> A8_10["8.10. Enum, IntEnum y estados explícitos"]
    click A8_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-10-enum-intenum-y-estados-explicitos" "Ir a 8.10"
    SEC --> A8_11["8.11. Métodos especiales y sobrecarga de operadores"]
    click A8_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-11-metodos-especiales-y-sobrecarga-de-operadores" "Ir a 8.11"
    SEC --> A8_12["8.12. __slots__ como optimización y restricción opcional"]
    click A8_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-12-slots-como-optimizacion-y-restriccion-opcional" "Ir a 8.12"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir al apartado 8"
```

---

<a id="8-1-clases-instancias-self-y-init"></a>

## 8.1. Clases, instancias, self y __init__

> Una clase define comportamiento y estructura; una instancia es un objeto creado a partir de esa clase.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.1. Clases, instancias, self y __init__"]
    A --> C1["class"]
    A --> C2["instance"]
    A --> C3["self"]
    A --> C4["__init__"]
    A --> C5["attribute"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-1-clases-instancias-self-y-init" "Ir a 8.1"
```

---

### 8.1.1. Objetivo e idea principal

`self` no es una palabra reservada, sino la convención para el primer parámetro de un método de instancia. `__init__` inicializa una instancia ya creada; técnicamente no es el constructor que crea el objeto —ese papel se relaciona con `__new__`, un tema avanzado que normalmente no se necesita modificar.

Los atributos pueden crearse durante `__init__` y los métodos operan sobre el estado. Una clase es útil cuando datos y operaciones forman una unidad conceptual con invariantes claros.

### 8.1.2. Ejemplo mínimo

```python
class Sensor:
    def __init__(self, nombre: str, frecuencia_hz: float):
        self.nombre = nombre
        self.frecuencia_hz = frecuencia_hz

    def periodo(self) -> float:
        return 1.0 / self.frecuencia_hz

imu = Sensor("imu", 100.0)
print(imu.nombre, imu.periodo())
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.1.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Clases y objetos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 8.1.4. Código explicativo previsto

`08_01_clases_instancias_self_y_init.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Clases, instancias, self y __init__** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.1.5. Ideas importantes

- **class** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **instance** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **self** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__init__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **attribute** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una clase define comportamiento y estructura; una instancia es un objeto creado a partir de esa clase.

### 8.1.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Olvidar `self` en la definición de métodos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar clases como simples bolsas de funciones sin estado. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Introducir demasiada lógica en `__init__`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.1.7. Ejercicio propuesto

Implementa una clase `Rectangulo` con ancho, alto, `area()` y `perimetro()`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.1.8. Mini resumen

Una clase define comportamiento y estructura; una instancia es un objeto creado a partir de esa clase. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.1.9. Conexiones con otros apartados

- [8.2. Atributos de instancia y atributos de clase](#8-2-atributos-de-instancia-y-atributos-de-clase): siguiente paso dentro del mismo bloque.
- [Clases y objetos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="8-2-atributos-de-instancia-y-atributos-de-clase"></a>

## 8.2. Atributos de instancia y atributos de clase

> Los atributos de instancia pertenecen a cada objeto; los de clase se comparten como parte del objeto clase.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.2. Atributos de instancia y atributos de clase"]
    A --> C1["instance attribute"]
    A --> C2["class attribute"]
    A --> C3["lookup"]
    A --> C4["__dict__"]
    A --> C5["shared state"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-2-atributos-de-instancia-y-atributos-de-clase" "Ir a 8.2"
```

---

### 8.2.1. Objetivo e idea principal

La búsqueda `obj.attr` consulta primero la instancia y después su clase y bases según las reglas del modelo de atributos. Un atributo mutable definido en la clase puede convertirse accidentalmente en estado compartido entre todas las instancias.

Los atributos de clase son apropiados para constantes conceptuales, metadatos o contadores deliberadamente compartidos, pero no sustituyen a los atributos de instancia.

### 8.2.2. Ejemplo mínimo

```python
class Sensor:
    unidades = "SI"
    creados = 0

    def __init__(self, nombre):
        self.nombre = nombre
        Sensor.creados += 1

s1 = Sensor("imu")
s2 = Sensor("gps")
print(s1.unidades, Sensor.creados)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.2.3. Código explicativo previsto

`08_02_atributos_de_instancia_y_atributos_de_clase.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Atributos de instancia y atributos de clase** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.2.4. Ideas importantes

- **instance attribute** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **class attribute** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **lookup** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__dict__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **shared state** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Los atributos de instancia pertenecen a cada objeto; los de clase se comparten como parte del objeto clase.

### 8.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Definir `datos = []` en la clase esperando una lista independiente por instancia. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Modificar un atributo de clase a través de una instancia sin entender shadowing. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar globals cuando un atributo de clase expresa mejor el estado compartido. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.2.6. Ejercicio propuesto

Demuestra la diferencia entre un atributo mutable de clase incorrecto y uno inicializado dentro de `__init__`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.2.7. Mini resumen

Los atributos de instancia pertenecen a cada objeto; los de clase se comparten como parte del objeto clase. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.2.8. Conexiones con otros apartados

- [8.1. Clases, instancias, self y __init__](#8-1-clases-instancias-self-y-init): concepto anterior dentro del mismo bloque.
- [8.3. Métodos de instancia, classmethod y staticmethod](#8-3-metodos-de-instancia-classmethod-y-staticmethod): siguiente paso dentro del mismo bloque.

---
<a id="8-3-metodos-de-instancia-classmethod-y-staticmethod"></a>

## 8.3. Métodos de instancia, classmethod y staticmethod

> Los tres tipos de método expresan relaciones distintas con instancia y clase.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.3. Métodos de instancia, classmethod y staticmethod"]
    A --> C1["instance method"]
    A --> C2["classmethod"]
    A --> C3["staticmethod"]
    A --> C4["cls"]
    A --> C5["factory"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-3-metodos-de-instancia-classmethod-y-staticmethod" "Ir a 8.3"
```

---

### 8.3.1. Objetivo e idea principal

Un método de instancia recibe `self`. Un `classmethod` recibe `cls` y es útil para factorías alternativas que respetan herencia. Un `staticmethod` no recibe automáticamente ni instancia ni clase; conceptualmente es una función colocada en el namespace de la clase porque pertenece a su dominio.

No hay que convertir todas las utilidades en staticmethods. Si no existe una relación semántica fuerte, una función de módulo puede ser más simple.

### 8.3.2. Ejemplo mínimo

```python
class Punto:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    @classmethod
    def origen(cls):
        return cls(0.0, 0.0)

    @staticmethod
    def distancia_cuadrada(a, b):
        return (a.x - b.x)**2 + (a.y - b.y)**2

print(Punto.origen().x)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.3.3. Código explicativo previsto

`08_03_metodos_de_instancia_classmethod_y_staticmethod.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Métodos de instancia, classmethod y staticmethod** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.3.4. Ideas importantes

- **instance method** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **classmethod** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **staticmethod** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cls** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **factory** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Los tres tipos de método expresan relaciones distintas con instancia y clase.

### 8.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `staticmethod` solo para imitar el estilo de C++. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Construir factorías alternativas que codifican el nombre de la clase en vez de `cls`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir classmethod con método de instancia. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.3.6. Ejercicio propuesto

Crea una clase de coordenadas con un constructor alternativo desde una tupla.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.3.7. Mini resumen

Los tres tipos de método expresan relaciones distintas con instancia y clase. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.3.8. Conexiones con otros apartados

- [8.2. Atributos de instancia y atributos de clase](#8-2-atributos-de-instancia-y-atributos-de-clase): concepto anterior dentro del mismo bloque.
- [8.4. Encapsulación, convenciones de nombres y property](#8-4-encapsulacion-convenciones-de-nombres-y-property): siguiente paso dentro del mismo bloque.

---
<a id="8-4-encapsulacion-convenciones-de-nombres-y-property"></a>

## 8.4. Encapsulación, convenciones de nombres y property

> Python prioriza interfaces claras y convenciones; no tiene private al estilo de C++ como barrera absoluta.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.4. Encapsulación, convenciones de nombres y property"]
    A --> C1["_"]
    A --> C2["__name mangling"]
    A --> C3["property"]
    A --> C4["getter"]
    A --> C5["setter"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-4-encapsulacion-convenciones-de-nombres-y-property" "Ir a 8.4"
```

---

### 8.4.1. Objetivo e idea principal

Un nombre `_interno` comunica “detalle de implementación”. El doble guion bajo activa **name mangling**, pensado principalmente para evitar colisiones accidentales en herencia, no para crear seguridad. `property` permite exponer una interfaz de atributo con lógica de validación o cálculo detrás.

No se deben escribir getters/setters triviales por reflejo. Si acceder directamente a un atributo es suficiente, Python permite empezar simple y convertirlo en property más adelante sin cambiar la sintaxis de uso.

### 8.4.2. Ejemplo mínimo

```python
class Bateria:
    def __init__(self, porcentaje: float):
        self.porcentaje = porcentaje

    @property
    def porcentaje(self):
        return self._porcentaje

    @porcentaje.setter
    def porcentaje(self, valor):
        if not 0 <= valor <= 100:
            raise ValueError("porcentaje fuera de rango")
        self._porcentaje = float(valor)

b = Bateria(80)
print(b.porcentaje)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.4.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Encapsulación public/private/protected en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 8.4.4. Código explicativo previsto

`08_04_encapsulacion_convenciones_de_nombres_y_property.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Encapsulación, convenciones de nombres y property** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.4.5. Ideas importantes

- **_** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__name mangling** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **property** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **getter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **setter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python prioriza interfaces claras y convenciones; no tiene private al estilo de C++ como barrera absoluta.

### 8.4.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear getters/setters para cada atributo sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Creer que `__atributo` es inaccesible. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Añadir efectos laterales sorprendentes a una property aparentemente barata. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.4.7. Ejercicio propuesto

Implementa una property de temperatura que valide un rango físico razonable.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.4.8. Mini resumen

Python prioriza interfaces claras y convenciones; no tiene private al estilo de C++ como barrera absoluta. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.4.9. Conexiones con otros apartados

- [8.3. Métodos de instancia, classmethod y staticmethod](#8-3-metodos-de-instancia-classmethod-y-staticmethod): concepto anterior dentro del mismo bloque.
- [8.5. Herencia, super() y Method Resolution Order](#8-5-herencia-super-y-method-resolution-order): siguiente paso dentro del mismo bloque.
- [Encapsulación public/private/protected en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="8-5-herencia-super-y-method-resolution-order"></a>

## 8.5. Herencia, super() y Method Resolution Order

> La herencia reutiliza y especializa comportamiento; `super()` sigue el MRO, no significa simplemente “mi padre directo”.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.5. Herencia, super() y Method Resolution Order"]
    A --> C1["inheritance"]
    A --> C2["super"]
    A --> C3["MRO"]
    A --> C4["override"]
    A --> C5["base class"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-5-herencia-super-y-method-resolution-order" "Ir a 8.5"
```

---

### 8.5.1. Objetivo e idea principal

Python soporta herencia múltiple y utiliza una resolución de métodos consistente (C3 MRO). En jerarquías cooperativas, `super()` permite que cada clase participe en la cadena de inicialización. Para la mayoría de diseños de aplicación, jerarquías poco profundas son más fáciles de mantener.

Antes de heredar conviene preguntarse si existe una relación **es-un** real. Si el objetivo solo es reutilizar una dependencia, la composición suele ser preferible.

### 8.5.2. Ejemplo mínimo

```python
class Dispositivo:
    def __init__(self, nombre):
        self.nombre = nombre

    def descripcion(self):
        return self.nombre

class Sensor(Dispositivo):
    def __init__(self, nombre, unidad):
        super().__init__(nombre)
        self.unidad = unidad

    def descripcion(self):
        return f"{super().descripcion()} [{self.unidad}]"

print(Sensor("temperatura", "°C").descripcion())
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.5.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Herencia y virtuales en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 8.5.4. Código explicativo previsto

`08_05_herencia_super_y_method_resolution_order.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Herencia, super() y Method Resolution Order** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.5.5. Ideas importantes

- **inheritance** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **super** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **MRO** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **override** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **base class** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: La herencia reutiliza y especializa comportamiento; `super()` sigue el MRO, no significa simplemente “mi padre directo”.

### 8.5.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Herencia usada únicamente para compartir código. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Llamar manualmente a una clase base cuando una jerarquía cooperativa requiere `super()`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear jerarquías múltiples difíciles de razonar. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.5.7. Ejercicio propuesto

Crea una clase base `Figura` y dos especializaciones; después justifica qué comportamiento pertenece realmente a la base.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.5.8. Mini resumen

La herencia reutiliza y especializa comportamiento; `super()` sigue el MRO, no significa simplemente “mi padre directo”. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.5.9. Conexiones con otros apartados

- [8.4. Encapsulación, convenciones de nombres y property](#8-4-encapsulacion-convenciones-de-nombres-y-property): concepto anterior dentro del mismo bloque.
- [8.6. Composición y delegación](#8-6-composicion-y-delegacion): siguiente paso dentro del mismo bloque.
- [Herencia y virtuales en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="8-6-composicion-y-delegacion"></a>

## 8.6. Composición y delegación

> Componer significa construir un objeto a partir de otros objetos con responsabilidades más pequeñas.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.6. Composición y delegación"]
    A --> C1["composition"]
    A --> C2["delegation"]
    A --> C3["has-a"]
    A --> C4["dependency"]
    A --> C5["cohesion"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-6-composicion-y-delegacion" "Ir a 8.6"
```

---

### 8.6.1. Objetivo e idea principal

En muchos sistemas, “un objeto **tiene** otro” es una relación más flexible que “es un subtipo de”. La composición reduce acoplamiento a una jerarquía y facilita reemplazar componentes, especialmente si se programa contra una interfaz pequeña.

Delegar no significa crear capas innecesarias: debe existir una separación real de responsabilidades.

### 8.6.2. Ejemplo mínimo

```python
class Filtro:
    def aplicar(self, x):
        return max(0.0, min(1.0, x))

class Procesador:
    def __init__(self, filtro):
        self.filtro = filtro

    def procesar(self, x):
        return self.filtro.aplicar(x)

print(Procesador(Filtro()).procesar(1.5))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.6.3. Código explicativo previsto

`08_06_composicion_y_delegacion.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Composición y delegación** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.6.4. Ideas importantes

- **composition** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **delegation** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **has-a** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **dependency** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cohesion** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Componer significa construir un objeto a partir de otros objetos con responsabilidades más pequeñas.

### 8.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Heredar para modelar una relación “tiene-un”. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear wrappers que no añaden responsabilidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Acoplar una clase a una implementación concreta cuando bastaría una interfaz. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.6.6. Ejercicio propuesto

Rediseña un ejemplo de herencia artificial como composición y compara dependencias.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.6.7. Mini resumen

Componer significa construir un objeto a partir de otros objetos con responsabilidades más pequeñas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.6.8. Conexiones con otros apartados

- [8.5. Herencia, super() y Method Resolution Order](#8-5-herencia-super-y-method-resolution-order): concepto anterior dentro del mismo bloque.
- [8.7. Polimorfismo y duck typing](#8-7-polimorfismo-y-duck-typing): siguiente paso dentro del mismo bloque.

---
<a id="8-7-polimorfismo-y-duck-typing"></a>

## 8.7. Polimorfismo y duck typing

> En Python suele importar que un objeto ofrezca el comportamiento esperado, no su clase nominal exacta.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.7. Polimorfismo y duck typing"]
    A --> C1["polymorphism"]
    A --> C2["duck typing"]
    A --> C3["protocol"]
    A --> C4["callable"]
    A --> C5["interface"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-7-polimorfismo-y-duck-typing" "Ir a 8.7"
```

---

### 8.7.1. Objetivo e idea principal

Si varios objetos implementan `leer()`, una función puede utilizarlos sin exigir que compartan una clase base. Esta es la idea de duck typing. Aun así, contratos explícitos pueden mejorar proyectos grandes: ABCs y `typing.Protocol` documentan interfaces con enfoques diferentes.

Comprobar tipos con largas cadenas de `isinstance` puede ser una señal de que falta polimorfismo, aunque existen casos legítimos de inspección de tipos.

### 8.7.2. Ejemplo mínimo

```python
class Constante:
    def __init__(self, valor):
        self.valor = valor
    def leer(self):
        return self.valor

class Secuencia:
    def leer(self):
        return 123


def obtener(origen):
    return origen.leer()

print(obtener(Constante(5)), obtener(Secuencia()))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.7.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Polimorfismo dinámico y templates/concepts en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 8.7.4. Código explicativo previsto

`08_07_polimorfismo_y_duck_typing.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Polimorfismo y duck typing** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.7.5. Ideas importantes

- **polymorphism** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **duck typing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **protocol** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **callable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **interface** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: En Python suele importar que un objeto ofrezca el comportamiento esperado, no su clase nominal exacta.

### 8.7.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `type(x) is ...` para toda variación de comportamiento. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Asumir que duck typing elimina la necesidad de documentar interfaces. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Capturar `AttributeError` demasiado ampliamente y ocultar bugs internos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.7.7. Ejercicio propuesto

Implementa dos clases no relacionadas que expongan `area()` y una función que pueda operar con ambas.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.7.8. Mini resumen

En Python suele importar que un objeto ofrezca el comportamiento esperado, no su clase nominal exacta. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.7.9. Conexiones con otros apartados

- [8.6. Composición y delegación](#8-6-composicion-y-delegacion): concepto anterior dentro del mismo bloque.
- [8.8. Clases abstractas con abc](#8-8-clases-abstractas-con-abc): siguiente paso dentro del mismo bloque.
- [Polimorfismo dinámico y templates/concepts en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="8-8-clases-abstractas-con-abc"></a>

## 8.8. Clases abstractas con abc

> Las ABCs permiten exigir operaciones concretas en una jerarquía nominal.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.8. Clases abstractas con abc"]
    A --> C1["ABC"]
    A --> C2["abstractmethod"]
    A --> C3["interface"]
    A --> C4["nominal typing"]
    A --> C5["template method"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-8-clases-abstractas-con-abc" "Ir a 8.8"
```

---

### 8.8.1. Objetivo e idea principal

`ABC` y `@abstractmethod` impiden instanciar una clase que no implemente operaciones abstractas. Son útiles cuando se quiere una jerarquía explícita y quizá comportamiento compartido. No todo duck typing necesita una ABC; `Protocol` ofrecerá una alternativa estructural en typing.

Un método abstracto puede incluso proporcionar implementación cooperativa, aunque conviene mantener contratos simples.

### 8.8.2. Ejemplo mínimo

```python
from abc import ABC, abstractmethod

class Fuente(ABC):
    @abstractmethod
    def leer(self) -> float:
        raise NotImplementedError

class FuenteConstante(Fuente):
    def __init__(self, valor):
        self.valor = valor
    def leer(self) -> float:
        return self.valor
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.8.3. Código explicativo previsto

`08_08_clases_abstractas_con_abc.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Clases abstractas con abc** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.8.4. Ideas importantes

- **ABC** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **abstractmethod** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **interface** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **nominal typing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **template method** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las ABCs permiten exigir operaciones concretas en una jerarquía nominal.

### 8.8.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear una ABC para cada clase con un solo uso. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir ABC con seguridad de runtime completa. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Jerarquías profundas por imitar lenguajes más nominales. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.8.6. Ejercicio propuesto

Define una interfaz abstracta para una fuente de datos y dos implementaciones sencillas.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.8.7. Mini resumen

Las ABCs permiten exigir operaciones concretas en una jerarquía nominal. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.8.8. Conexiones con otros apartados

- [8.7. Polimorfismo y duck typing](#8-7-polimorfismo-y-duck-typing): concepto anterior dentro del mismo bloque.
- [8.9. dataclasses para modelos de datos](#8-9-dataclasses-para-modelos-de-datos): siguiente paso dentro del mismo bloque.

---
<a id="8-9-dataclasses-para-modelos-de-datos"></a>

## 8.9. dataclasses para modelos de datos

> `@dataclass` genera métodos repetitivos para clases centradas en datos sin ocultar que siguen siendo clases normales.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.9. dataclasses para modelos de datos"]
    A --> C1["dataclass"]
    A --> C2["field"]
    A --> C3["frozen"]
    A --> C4["default_factory"]
    A --> C5["__post_init__"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-9-dataclasses-para-modelos-de-datos" "Ir a 8.9"
```

---

### 8.9.1. Objetivo e idea principal

Una dataclass puede generar `__init__`, `__repr__` y comparación. `default_factory` evita defaults mutables compartidos. `frozen=True` aproxima una interfaz inmutable, aunque no convierte recursivamente sus campos en objetos inmutables.

`__post_init__` permite validación posterior a la inicialización generada. Para modelos complejos con mucha lógica, una clase escrita manualmente puede seguir siendo la mejor opción.

### 8.9.2. Ejemplo mínimo

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)
class Muestra:
    tiempo_s: float
    valor: float
    etiquetas: tuple[str, ...] = field(default_factory=tuple)

m = Muestra(0.1, 3.5, ("ok",))
print(m)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.9.3. Código explicativo previsto

`08_09_dataclasses_para_modelos_de_datos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **dataclasses para modelos de datos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.9.4. Ideas importantes

- **dataclass** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **field** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **frozen** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **default_factory** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__post_init__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `@dataclass` genera métodos repetitivos para clases centradas en datos sin ocultar que siguen siendo clases normales.

### 8.9.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `[]` directamente como default. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Creer que `frozen=True` congela objetos mutables internos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Convertir toda clase de negocio en dataclass aunque la identidad y comportamiento dominen. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.9.6. Ejercicio propuesto

Modela una medición con timestamp, valor, unidad y etiquetas; decide qué campos deberían participar en igualdad.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.9.7. Mini resumen

`@dataclass` genera métodos repetitivos para clases centradas en datos sin ocultar que siguen siendo clases normales. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.9.8. Conexiones con otros apartados

- [8.8. Clases abstractas con abc](#8-8-clases-abstractas-con-abc): concepto anterior dentro del mismo bloque.
- [8.10. Enum, IntEnum y estados explícitos](#8-10-enum-intenum-y-estados-explicitos): siguiente paso dentro del mismo bloque.

---
<a id="8-10-enum-intenum-y-estados-explicitos"></a>

## 8.10. Enum, IntEnum y estados explícitos

> Los enums representan un conjunto cerrado de estados o categorías con nombres significativos.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.10. Enum, IntEnum y estados explícitos"]
    A --> C1["Enum"]
    A --> C2["IntEnum"]
    A --> C3["auto"]
    A --> C4["state"]
    A --> C5["constant"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-10-enum-intenum-y-estados-explicitos" "Ir a 8.10"
```

---

### 8.10.1. Objetivo e idea principal

`Enum` evita dispersar strings o enteros mágicos. Los miembros tienen identidad estable dentro del enum y pueden usarse en `match`. `IntEnum` interactúa más directamente con enteros, pero esa compatibilidad también puede ocultar errores; `Enum` normal suele expresar mejor un dominio cerrado.

Los enums son apropiados para estados finitos, modos o códigos internos, no para datos abiertos que cambian frecuentemente.

### 8.10.2. Ejemplo mínimo

```python
from enum import Enum, auto

class Estado(Enum):
    INACTIVO = auto()
    ACTIVO = auto()
    ERROR = auto()

estado = Estado.ACTIVO
if estado is Estado.ACTIVO:
    print("Funcionando")
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.10.3. Código explicativo previsto

`08_10_enum_intenum_y_estados_explicitos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Enum, IntEnum y estados explícitos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.10.4. Ideas importantes

- **Enum** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **IntEnum** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **auto** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **state** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **constant** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Los enums representan un conjunto cerrado de estados o categorías con nombres significativos.

### 8.10.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar strings repetidos como estados cuando un Enum mejora seguridad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Comparar `.value` en todas partes en lugar del miembro. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Extender un Enum como si fuese una jerarquía de clases. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.10.6. Ejercicio propuesto

Reemplaza tres strings de estado por un Enum y utiliza `match` para producir un mensaje.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.10.7. Mini resumen

Los enums representan un conjunto cerrado de estados o categorías con nombres significativos. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.10.8. Conexiones con otros apartados

- [8.9. dataclasses para modelos de datos](#8-9-dataclasses-para-modelos-de-datos): concepto anterior dentro del mismo bloque.
- [8.11. Métodos especiales y sobrecarga de operadores](#8-11-metodos-especiales-y-sobrecarga-de-operadores): siguiente paso dentro del mismo bloque.

---
<a id="8-11-metodos-especiales-y-sobrecarga-de-operadores"></a>

## 8.11. Métodos especiales y sobrecarga de operadores

> El modelo de datos permite que objetos propios participen en `len`, iteración, operadores, representación y muchas operaciones del lenguaje.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.11. Métodos especiales y sobrecarga de operadores"]
    A --> C1["dunder"]
    A --> C2["__repr__"]
    A --> C3["__str__"]
    A --> C4["__len__"]
    A --> C5["__eq__"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-11-metodos-especiales-y-sobrecarga-de-operadores" "Ir a 8.11"
```

---

### 8.11.1. Objetivo e idea principal

Métodos como `__repr__`, `__str__`, `__eq__`, `__lt__`, `__add__`, `__iter__` o `__len__` implementan protocolos del lenguaje. La sobrecarga debe respetar la intuición del operador: `+` debería comportarse como una combinación o suma razonable, no ejecutar una acción arbitraria.

`__repr__` se orienta a una representación útil para desarrolladores; `__str__` a una presentación legible para usuarios.

### 8.11.2. Ejemplo mínimo

```python
class Vector2:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Vector2(x={self.x!r}, y={self.y!r})"

    def __add__(self, other):
        if not isinstance(other, Vector2):
            return NotImplemented
        return Vector2(self.x + other.x, self.y + other.y)

print(Vector2(1, 2) + Vector2(3, 4))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.11.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Sobrecarga de operadores en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 8.11.4. Código explicativo previsto

`08_11_metodos_especiales_y_sobrecarga_de_operadores.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Métodos especiales y sobrecarga de operadores** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.11.5. Ideas importantes

- **dunder** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__repr__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__str__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__len__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__eq__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: El modelo de datos permite que objetos propios participen en `len`, iteración, operadores, representación y muchas operaciones del lenguaje.

### 8.11.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Lanzar `TypeError` directamente donde devolver `NotImplemented` permite al otro operando participar. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Sobrecargar operadores con semántica sorprendente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Implementar `__eq__` sin pensar hashing si los objetos serán claves. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.11.7. Ejercicio propuesto

Implementa `Vector2` con `__repr__`, `__eq__` y multiplicación por escalar.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.11.8. Mini resumen

El modelo de datos permite que objetos propios participen en `len`, iteración, operadores, representación y muchas operaciones del lenguaje. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.11.9. Conexiones con otros apartados

- [8.10. Enum, IntEnum y estados explícitos](#8-10-enum-intenum-y-estados-explicitos): concepto anterior dentro del mismo bloque.
- [8.12. __slots__ como optimización y restricción opcional](#8-12-slots-como-optimizacion-y-restriccion-opcional): siguiente paso dentro del mismo bloque.
- [Sobrecarga de operadores en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="8-12-slots-como-optimizacion-y-restriccion-opcional"></a>

## 8.12. __slots__ como optimización y restricción opcional

> `__slots__` puede reducir memoria de muchas instancias y restringir atributos dinámicos, pero introduce trade-offs.

---

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    S["8. Programación orientada a objetos en Python"] --> A["8.12. __slots__ como optimización y restricción opcional"]
    A --> C1["__slots__"]
    A --> C2["__dict__"]
    A --> C3["memory"]
    A --> C4["inheritance"]
    A --> C5["optimization"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-12-slots-como-optimizacion-y-restriccion-opcional" "Ir a 8.12"
```

---

### 8.12.1. Objetivo e idea principal

Al declarar `__slots__`, muchas instancias dejan de tener `__dict__` ordinario para esos atributos. Puede ahorrar memoria en clases con enormes cantidades de objetos y detectar typos de atributos, pero complica ciertos patrones de herencia e introspección.

No debe utilizarse por defecto como “buena práctica”. Primero se diseña una clase clara y, si la memoria de sus instancias es un cuello de botella medido, se considera esta herramienta.

### 8.12.2. Ejemplo mínimo

```python
class Punto:
    __slots__ = ("x", "y")

    def __init__(self, x, y):
        self.x = x
        self.y = y

p = Punto(1.0, 2.0)
print(p.x, p.y)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 8.12.3. Código explicativo previsto

`08_12_slots_como_optimizacion_y_restriccion_opcional.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **__slots__ como optimización y restricción opcional** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 8.12.4. Ideas importantes

- **__slots__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__dict__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **memory** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **inheritance** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **optimization** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `__slots__` puede reducir memoria de muchas instancias y restringir atributos dinámicos, pero introduce trade-offs.

### 8.12.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Añadir slots sin necesidad medida. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Esperar que sea un mecanismo de privacidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ignorar implicaciones en herencia. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 8.12.6. Ejercicio propuesto

Compara conceptualmente una clase normal y otra con slots; mide memoria solo como experimento, sin sacar conclusiones universales.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 8.12.7. Mini resumen

`__slots__` puede reducir memoria de muchas instancias y restringir atributos dinámicos, pero introduce trade-offs. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 8.12.8. Conexiones con otros apartados

- [8.11. Métodos especiales y sobrecarga de operadores](#8-11-metodos-especiales-y-sobrecarga-de-operadores): concepto anterior dentro del mismo bloque.

---

<a id="continuacion"></a>

---

## ➡️ Continuación de la hoja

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

[⬆️ Volver al índice de esta página](#indice-python-4)  
[🏠 Volver al índice principal de Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#indice)
