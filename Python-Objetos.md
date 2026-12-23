# 🐍 Python — Objetos, clases e iteración

⬅️ [Funciones, módulos y entorno](Python-Funciones) · ➡️ [Abstracciones avanzadas](Python-Avanzado)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Apartados | 8–10 de 16 |
| Resultado | Modelar tipos propios y comprender los protocolos de objetos e iteración |

## 🧭 Antes de leer

Continúa desde [Python — Funciones, módulos y entorno](Python-Funciones). Aquí se retoman nombres, funciones, tipos, mutabilidad, módulos y clases.

## 📑 Índice de esta hoja

- [8. Objetos, mutabilidad y modelo de datos](#py-8)

  - [8.1. Referencias, mutabilidad e identidad](#py-8-1)

  - [8.2. Métodos especiales y protocolos](#py-8-2)

  - [8.3. Copia, igualdad, hash y representación](#py-8-3)

- [9. Clases y programación orientada a objetos](#py-9)

  - [9.1. Clases, instancias y atributos](#py-9-1)

  - [9.2. Métodos, propiedades y convenciones de acceso](#py-9-2)

  - [9.3. Herencia, composición y MRO](#py-9-3)

- [10. Iteración, iteradores y generadores](#py-10)

  - [10.1. Protocolo de iteración](#py-10-1)

  - [10.2. Iteradores propios](#py-10-2)

  - [10.3. Generadores y evaluación perezosa](#py-10-3)

<a name="py-8"></a>
## 8. Objetos, mutabilidad y modelo de datos

El modelo de datos describe cómo los objetos se comportan y cómo se relacionan con las operaciones del lenguaje. Comprenderlo explica aliasing, protocolos y métodos especiales.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["8.1 Referencias e identidad"] --> B["8.2 Protocolos"] --> C["8.3 Copia e igualdad"]
    A --> C
    click A "#py-8-1" "Abrir 8.1"
    click B "#py-8-2" "Abrir 8.2"
    click C "#py-8-3" "Abrir 8.3"
```

<a name="py-8-1"></a>
### 8.1. Referencias, mutabilidad e identidad

Todo valor en Python es un objeto con identidad, tipo y valor. Un nombre referencia un objeto, y pasar un argumento a una función crea una nueva vinculación local al mismo objeto. Si el objeto es mutable, la función puede mutarlo y el llamador observará el cambio; reasignar el nombre local no vuelve a enlazar el nombre del llamador. La mutabilidad pertenece al objeto, no al nombre.

Las secuencias inmutables no permiten reemplazar sus posiciones, pero pueden contener objetos mutables que sí cambien. Un `tuple` que contiene una lista mantiene fija la referencia a esa lista, no el estado de la lista. Para evitar efectos laterales involuntarios, se documenta la propiedad de las estructuras compartidas, se crean copias cuando se necesita independencia y se prefiere inmutabilidad cuando el diseño lo permite.

**TODO — Ejemplo integrado:** pasar una lista a una función, mutarla y luego reasignar el parámetro; comparar qué cambios se observan fuera.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Describir los argumentos como siempre pasados «por referencia» o «por valor» en el sentido de otros lenguajes. | Explicar la vinculación de nombres a objetos y distinguir mutación del objeto de reasignación local. |

#### 💡 Resumen

Los nombres se vinculan a objetos; compartir una referencia permite observar la mutación de objetos mutables.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.1. Nombres, asignación e identidad](Python#py-2-1) | Introduce nombres y asignación antes del modelo de objetos completo. |
| [3.2. Listas y tuplas](Python#py-3-2) | Compara secuencias mutables e inmutables. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Modelo de datos](https://docs.python.org/3.15/reference/datamodel.html) | Identidad, tipo, valor y mutabilidad. |
| [Tutorial: modelo de datos](https://docs.python.org/3.15/tutorial/classes.html#python-scopes-and-namespaces) | Nombres, referencias y ámbitos. |

<a name="py-8-2"></a>
### 8.2. Métodos especiales y protocolos

Los métodos especiales, también llamados dunder methods por su forma `__nombre__`, permiten que objetos participen en operaciones del lenguaje. `__len__` sustenta `len(x)`, `__iter__` sustenta la iteración, `__getitem__` define acceso indexado, y `__eq__` puede definir igualdad. Las operaciones incorporadas suelen invocar protocolos a través de reglas del intérprete; llamar directamente a métodos especiales no siempre equivale a usar la operación sintáctica, porque el lookup especial puede omitir atributos de instancia.

Un protocolo es un conjunto de comportamientos esperados, no necesariamente una clase base que haya que heredar. Un objeto puede ser iterable al ofrecer `__iter__`, pero no necesariamente ser una secuencia indexable. Implementar solo operaciones con significado coherente evita que `len`, `in` o el orden de comparación parezcan funcionar sin contrato real.

**TODO — Ejemplo integrado:** crear un tipo de medida con `__repr__`, `__eq__` y `__len__` apropiados; comprobar las funciones incorporadas frente a llamadas directas.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Añadir métodos dunder porque «parecen útiles» sin seguir el protocolo correspondiente. | Consultar la semántica exacta, valores de retorno y excepciones esperadas de cada protocolo. |

#### 💡 Resumen

Los métodos especiales conectan tipos propios con operaciones y protocolos del lenguaje.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [10.1. Protocolo de iteración](#py-10-1) | Desarrolla el protocolo que usa `for`. |
| [12.3. Descriptores y control de atributos](Python-Avanzado#py-12-3) | Un protocolo avanzado gobierna la lectura y escritura de atributos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Modelo de datos](https://docs.python.org/3.15/reference/datamodel.html) | Métodos especiales y semántica de objetos. |
| [Funciones incorporadas](https://docs.python.org/3.15/library/functions.html) | Operaciones que utilizan protocolos de objetos. |

<a name="py-8-3"></a>
### 8.3. Copia, igualdad, hash y representación

La asignación no copia objetos. Una copia superficial duplica el contenedor exterior pero conserva referencias a los elementos interiores; una copia profunda recorre estructuras anidadas según reglas de `copy` y puede necesitar tratamiento especial ante ciclos o recursos. Copiar no siempre es la respuesta: una estructura inmutable o una propiedad explícita puede resultar más sencilla.

La igualdad `==` compara valores según `__eq__`; `is` comprueba identidad. Un objeto hashable debe mantener estable el hash y la igualdad durante su uso como clave. Si una clase redefine igualdad sin definir hash compatible, Python normalmente la vuelve no hashable. `repr` debe ayudar a depurar y, para tipos sencillos, puede apuntar a una representación inequívoca; `str` se orienta a una presentación legible. Ninguna representación debería filtrar secretos por accidente.

**TODO — Ejemplo integrado:** copiar superficial y profundamente una estructura anidada, mutar un elemento y observar qué alias cambia; implementar igualdad/hash coherentes en un valor inmutable.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Hacer hash de un objeto mutable cuyo estado de igualdad puede cambiar. | Mantener igualdad/hash estables o no ofrecer hashing para ese tipo. |
| Creer que `copy.copy` copia recursivamente todo. | Distinguir copia superficial de profunda y documentar referencias compartidas. |

#### 💡 Resumen

Copia, identidad, igualdad y hash son propiedades distintas y deben concordar en tipos usados como claves.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.3. Diccionarios y conjuntos](Python#py-3-3) | Diccionarios y conjuntos requieren claves y elementos hashables. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Modelo de datos: personalización](https://docs.python.org/3.15/reference/datamodel.html#basic-customization) | `__repr__`, `__eq__` y `__hash__`. |
| [Módulo copy](https://docs.python.org/3.15/library/copy.html) | Copias superficiales y profundas. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** grafo de nombres, objetos y alias tras mutación, copia y reasignación. **TODO — Código:** clase de valor inmutable con igualdad y hash coherentes, más estructura mutable anidada para comparar tipos de copia.

<a name="py-9"></a>
## 9. Clases y programación orientada a objetos

Las clases definen tipos y operaciones; las instancias mantienen estado. Python permite componer objetos y usar herencia, pero la forma de acceso se apoya en convenciones y mecanismos del lenguaje, no en privacidad estricta.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["9.1 Clases e instancias"] --> B["9.2 Interfaz y atributos"] --> C["9.3 Herencia y composición"]
    A --> C
    click A "#py-9-1" "Abrir 9.1"
    click B "#py-9-2" "Abrir 9.2"
    click C "#py-9-3" "Abrir 9.3"
```

<a name="py-9-1"></a>
### 9.1. Clases, instancias y atributos

Una sentencia `class` crea un objeto clase y establece un espacio de nombres para métodos y atributos definidos en el cuerpo. Llamar a la clase crea una instancia y normalmente inicializa estado mediante `__init__`. Un método de instancia recibe convencionalmente `self`, que es el objeto sobre el cual se hizo la llamada; ese nombre es una convención, aunque se recomienda respetarla. Un atributo de clase se comparte a través del objeto clase, mientras que los atributos de instancia describen el estado individual.

Una asignación accidental a un atributo mutable de clase puede hacer que instancias compartan estado. Por eso el estado que pertenece a cada instancia suele crearse dentro de `__init__`. Las clases deben modelar invariantes y operaciones con cohesión; no es necesario crear una clase para cada colección de funciones.

**TODO — Ejemplo integrado:** crear dos instancias y contrastar un atributo de clase con listas de instancia; mostrar cómo un mutable de clase comparte estado y corregirlo.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Colocar una lista de instancia en el cuerpo de la clase. | Crear una lista nueva para cada instancia si el estado no debe compartirse. |

#### 💡 Resumen

La clase define comportamiento y estructura; cada instancia puede mantener estado propio.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.2. Métodos especiales y protocolos](#py-8-2) | Las clases participan en operaciones implementando protocolos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: clases](https://docs.python.org/3.15/tutorial/classes.html) | Definición, instancias, métodos y atributos. |

<a name="py-9-2"></a>
### 9.2. Métodos, propiedades y convenciones de acceso

Los métodos de instancia trabajan con `self`; los métodos de clase reciben convencionalmente `cls` mediante `@classmethod`; los métodos estáticos no reciben implícitamente la clase ni la instancia. Una `property` presenta una operación de acceso como atributo y permite validar o calcular el valor mediante getters y setters. Es útil cuando conserva una interfaz simple, no para esconder una función compleja tras una apariencia de campo.

Python no tiene un modificador que vuelva un atributo completamente privado como `private` en C++. Un nombre iniciado por un guion bajo, `_dato`, comunica que es interno por convención. Un nombre con doble guion bajo al comienzo y sin doble guion bajo al final se transforma mediante name mangling, principalmente para evitar colisiones accidentales en subclases; no es un mecanismo de seguridad ni bloquea acceso deliberado.

**TODO — Ejemplo integrado:** exponer una propiedad validada sobre estado interno `_valor`, usar un nombre doblemente prefijado en una subclase y demostrar la convención sin presentarla como privacidad fuerte.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Afirmar que `_atributo` o `__atributo` impiden el acceso externo. | Explicar que `_` es convención y el doble guion bajo aplica name mangling, no seguridad. |

#### 💡 Resumen

Métodos y propiedades conforman interfaces; los prefijos de nombre expresan convenciones, no privacidad estricta.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [12.3. Descriptores y control de atributos](Python-Avanzado#py-12-3) | `property` se implementa mediante el protocolo descriptor. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: métodos de clase y estáticos](https://docs.python.org/3.15/tutorial/classes.html#method-objects) | Vinculación de métodos y métodos de clase. |
| [Referencia: clases](https://docs.python.org/3.15/reference/compound_stmts.html#class-definitions) | Creación de clases y name mangling. |
| [property — funciones incorporadas](https://docs.python.org/3.15/library/functions.html#property) | Descriptor property y acceso calculado. |

<a name="py-9-3"></a>
### 9.3. Herencia, composición y MRO

La herencia permite que una clase derive de otra y reutilice o especialice comportamiento. Una subclase debe poder cumplir el contrato esperado de su base; si rompe esas expectativas, la relación no es útil aunque el código permita expresarla. La composición conecta objetos mediante atributos y suele ser más explícita cuando una clase delega trabajo a colaboradores. `super()` permite continuar la búsqueda del método siguiente según el orden de resolución, no simplemente llamar a un padre nombrado.

El MRO (method resolution order) ordena la búsqueda de atributos y métodos, incluidos casos de herencia múltiple. Python usa un orden coherente basado en C3 linearization. `Class.__mro__` y `Class.mro()` permiten inspeccionarlo. La herencia múltiple puede ser útil para mixins diseñados cooperativamente, pero exige que todos usen `super()` y mantengan contratos de argumentos compatibles.

**TODO — Ejemplo integrado:** comparar composición de un componente con una subclase y mostrar el MRO de una jerarquía pequeña; demostrar el recorrido cooperativo de `super()`.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que `super()` significa «llamar al padre directo». | Entenderlo como el siguiente punto de búsqueda en el MRO de la instancia. |
| Usar herencia solo para reutilizar unas líneas. | Preferir composición si no hay una relación contractual de sustitución. |

#### 💡 Resumen

La herencia comparte y especializa contratos; la composición delega; el MRO define el orden de búsqueda.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [13.2. Metaclases y creación de tipos](Python-Avanzado#py-13-2) | Las metaclases participan en la creación de clases, sobre las que luego se aplica el MRO. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: herencia](https://docs.python.org/3.15/tutorial/classes.html#inheritance) | Herencia y `super()`. |
| [Modelo de datos: orden de resolución](https://docs.python.org/3.15/reference/datamodel.html#custom-classes) | MRO y búsqueda de atributos. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** clase e instancias, atributos de clase/instancia y MRO; aclarará dónde se encuentra un atributo. **TODO — Código:** modelo repartido entre módulos con composición y propiedad validada; permitirá inspeccionar la interfaz sin confundir convención con privacidad.

<a name="py-10"></a>
## 10. Iteración, iteradores y generadores

La iteración es un protocolo central del lenguaje. Permite procesar colecciones y flujos sin exigir que el consumidor conozca cómo se generan los elementos.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["10.1 Iterable e iteración"] --> B["10.2 Iterador"] --> C["10.3 Generador"]
    click A "#py-10-1" "Abrir 10.1"
    click B "#py-10-2" "Abrir 10.2"
    click C "#py-10-3" "Abrir 10.3"
```

<a name="py-10-1"></a>
### 10.1. Protocolo de iteración

Un iterable puede producir un iterador; un iterador entrega el siguiente elemento y recuerda su estado. `iter(obj)` solicita un iterador y `next(it)` obtiene el próximo elemento. El final se comunica mediante `StopIteration`. `for` realiza este protocolo automáticamente y ejecuta su bloque por cada elemento; el consumidor no necesita saber si la fuente es una lista, un archivo o un generador.

Una secuencia puede crear iteradores nuevos y recorrerse varias veces. Un iterador suele ser de una sola pasada: una vez agotado, no vuelve al inicio. `enumerate`, `zip` y las comprensiones operan sobre iterables. Una función que solo necesita recorrer puede aceptar un iterable en vez de exigir una lista, lo que permite fuentes perezosas.

**TODO — Ejemplo integrado:** usar `iter`/`next` a mano y luego `for` sobre el mismo tipo; comparar un iterable reiterable con un iterador agotable.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Intentar recorrer un iterador desde el principio por segunda vez. | Crear un iterable nuevo o materializar elementos si realmente se necesita repetir el recorrido. |

#### 💡 Resumen

`for` consume iteradores; los iterables pueden producirlos y un iterador conserva el avance.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.2. Bucles y control de iteración](Python#py-4-2) | `for` se apoya en el protocolo aquí descrito. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Glosario: iterable e iterador](https://docs.python.org/3.15/glossary.html) | Definiciones de iterable e iterador. |
| [Funciones incorporadas: iter y next](https://docs.python.org/3.15/library/functions.html#iter) | Inicio y consumo del protocolo. |

<a name="py-10-2"></a>
### 10.2. Iteradores propios

Un iterador implementa `__iter__` devolviéndose a sí mismo y `__next__` produciendo el siguiente elemento o elevando `StopIteration` al agotarse. Mantiene su cursor y cualquier estado requerido. Es común que el objeto sea a la vez iterable e iterador, pero eso lo hace de una sola pasada; si se necesita comenzar de nuevo, una clase contenedora puede crear un iterador independiente cada vez.

La excepción `StopIteration` es parte del protocolo; no es un error que el bucle deba mostrar. Los iteradores deben tener invariantes sencillas para el estado y evitar compartir un mismo cursor entre consumidores que esperan recorridos independientes. Se puede implementar el protocolo para convertir una estructura propia en una fuente de valores, aunque un generador suele ser más claro para la mayoría de los recorridos.

**TODO — Ejemplo integrado:** construir un iterador de cuenta descendente, observar su estado antes y después de `next`, y crear dos iteradores desde una misma fuente.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Devolver otro objeto desde `__iter__` pero no implementarle `__next__`. | Asegurar que `iter(obj)` devuelve un iterador válido. |

#### 💡 Resumen

Un iterador define estado de avance con `__iter__` y `__next__`, terminando con `StopIteration`.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.2. Métodos especiales y protocolos](#py-8-2) | La iteración es un protocolo soportado por métodos especiales. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: tipos de iterador](https://docs.python.org/3.15/library/stdtypes.html#iterator-types) | Requisitos del iterador y agotamiento. |
| [Referencia: `for`](https://docs.python.org/3.15/reference/compound_stmts.html#the-for-statement) | Cómo la sentencia recorre un iterable. |

<a name="py-10-3"></a>
### 10.3. Generadores y evaluación perezosa

Una función que contiene `yield` es una función generadora. Llamarla devuelve un objeto generador sin ejecutar el cuerpo completo; cada `next` reanuda el estado suspendido hasta el siguiente `yield` o el final. Una expresión generadora ofrece una forma compacta de construir un flujo. La evaluación perezosa puede ahorrar memoria y permitir secuencias largas o infinitas, pero los valores solo se calculan cuando se consumen y el generador puede terminarse una sola vez.

`yield from` delega la producción a otro iterable y puede propagar valores de retorno del generador delegado en contextos avanzados. Las excepciones y cierres forman parte del ciclo de vida: abandonar un generador puede dejar trabajo de limpieza pendiente si no se usa el protocolo de cierre apropiado. Los generadores no son una forma automática de hacer el código más rápido; su beneficio depende del consumo y el coste de cada elemento.

**TODO — Ejemplo integrado:** generar valores bajo demanda y contar cuándo se ejecuta cada línea; contrastar memoria y repetibilidad con una lista materializada.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Creer que llamar una función generadora ejecuta inmediatamente su cuerpo. | Consumir el generador y observar que la ejecución avanza por cada solicitud. |

#### 💡 Resumen

Los generadores suspenden y reanudan la ejecución, produciendo valores según se solicitan.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.3. Comprensiones y evaluación](Python#py-4-3) | Una expresión generadora comparte la forma de comprensión, pero no materializa la secuencia completa. |
| [14.1. Corrutinas y async/await](Python-Ejecucion#py-14-1) | Las corrutinas usan suspensión cooperativa con una sintaxis distinta. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: sentencias `yield`](https://docs.python.org/3.15/reference/simple_stmts.html#the-yield-statement) | Suspensión, reanudación y delegación. |
| [Tutorial: generadores](https://docs.python.org/3.15/tutorial/classes.html#generators) | Generadores y evaluación perezosa. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** ciclo iterable → iterador → `next` → agotamiento; mostrará las diferencias de estado. **TODO — Código:** lector generador frente a lista materializada con trazas y consumo parcial.

---

## 🧭 Navegación

- ⬅️ [Funciones, módulos y entorno](Python-Funciones)
- ➡️ [Abstracciones avanzadas](Python-Avanzado)
- 🏠 [Home](Home)
