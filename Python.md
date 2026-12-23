# 🐍 Python — Fundamentos, valores y control

> Primera versión teórica del tema. Los ejemplos completos, ejercicios y recursos multimedia identificados como TODO se desarrollarán tras la revisión y aceptación del texto.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Inicial; parte sin experiencia de programación |
| Apartados | 1–4 de 16 |
| Resultado | Escribir programas básicos y explicar cómo fluyen los valores y las instrucciones |
| Entorno | Intérprete Python compatible; Linux de este repositorio puede servir como entorno de terminal |

## 🧭 Antes de leer

No necesitas experiencia programando. Sí ayuda saber abrir y guardar archivos. Cuando se expliquen terminal, rutas, procesos o variables de entorno, se enlazará a las partes pertinentes de [Linux](Linux). Este tema se centra en el lenguaje Python, no en sus campos de aplicación.

## 📑 Índice maestro del tema

- [1. Primer contacto con Python](#py-1)

  - [1.1. Programa, intérprete y ejecución](#py-1-1)

  - [1.2. Sintaxis, sangría y errores iniciales](#py-1-2)

  - [1.3. Expresiones, comentarios y salida](#py-1-3)

- [2. Valores, nombres y tipos](#py-2)

  - [2.1. Nombres, asignación e identidad](#py-2-1)

  - [2.2. Tipos básicos y conversiones](#py-2-2)

  - [2.3. Operadores y evaluación](#py-2-3)

- [3. Cadenas y colecciones](#py-3)

  - [3.1. Cadenas y formato de texto](#py-3-1)

  - [3.2. Listas y tuplas](#py-3-2)

  - [3.3. Diccionarios y conjuntos](#py-3-3)

- [4. Decisiones, bucles y comprensión de colecciones](#py-4)

  - [4.1. Condiciones y coincidencia de patrones](#py-4-1)

  - [4.2. Bucles y control de iteración](#py-4-2)

  - [4.3. Comprensiones y evaluación](#py-4-3)

- [5. Funciones y organización del código](Python-Funciones#py-5)

  - [5.1. Definición, llamada y retorno](Python-Funciones#py-5-1)

  - [5.2. Parámetros, argumentos y desempaquetado](Python-Funciones#py-5-2)

  - [5.3. Ámbito, cierres y recursión](Python-Funciones#py-5-3)

- [6. Módulos, paquetes y espacios de nombres](Python-Funciones#py-6)

  - [6.1. Importaciones y búsqueda de módulos](Python-Funciones#py-6-1)

  - [6.2. Paquetes y estructura](Python-Funciones#py-6-2)

  - [6.3. Ejecución e importación](Python-Funciones#py-6-3)

- [7. Entornos y herramientas de desarrollo](Python-Funciones#py-7)

  - [7.1. Intérpretes y versiones](Python-Funciones#py-7-1)

  - [7.2. Entornos virtuales y dependencias](Python-Funciones#py-7-2)

  - [7.3. Configuración, pruebas y distribución](Python-Funciones#py-7-3)

- [8. Objetos, mutabilidad y modelo de datos](Python-Objetos#py-8)

  - [8.1. Referencias, mutabilidad e identidad](Python-Objetos#py-8-1)

  - [8.2. Métodos especiales y protocolos](Python-Objetos#py-8-2)

  - [8.3. Copia, igualdad, hash y representación](Python-Objetos#py-8-3)

- [9. Clases y programación orientada a objetos](Python-Objetos#py-9)

  - [9.1. Clases, instancias y atributos](Python-Objetos#py-9-1)

  - [9.2. Métodos, propiedades y convenciones de acceso](Python-Objetos#py-9-2)

  - [9.3. Herencia, composición y MRO](Python-Objetos#py-9-3)

- [10. Iteración, iteradores y generadores](Python-Objetos#py-10)

  - [10.1. Protocolo de iteración](Python-Objetos#py-10-1)

  - [10.2. Iteradores propios](Python-Objetos#py-10-2)

  - [10.3. Generadores y evaluación perezosa](Python-Objetos#py-10-3)

- [11. Funciones avanzadas y sistema de tipos](Python-Avanzado#py-11)

  - [11.1. Funciones como objetos y decoradores](Python-Avanzado#py-11-1)

  - [11.2. Anotaciones y evaluación de tipos](Python-Avanzado#py-11-2)

  - [11.3. Genéricos, protocolos y tipado estructural](Python-Avanzado#py-11-3)

- [12. Gestores de contexto y protocolos avanzados](Python-Avanzado#py-12)

  - [12.1. Gestores síncronos y `with`](Python-Avanzado#py-12-1)

  - [12.2. Gestores asíncronos y `async with`](Python-Avanzado#py-12-2)

  - [12.3. Descriptores y control de atributos](Python-Avanzado#py-12-3)

- [13. Metaprogramación y construcción de clases](Python-Avanzado#py-13)

  - [13.1. Decoradores de clases y fábricas](Python-Avanzado#py-13-1)

  - [13.2. Metaclases y creación de tipos](Python-Avanzado#py-13-2)

  - [13.3. Reflexión e introspección](Python-Avanzado#py-13-3)

- [14. Concurrencia y asincronía](Python-Ejecucion#py-14)

  - [14.1. Corrutinas y `async`/`await`](Python-Ejecucion#py-14-1)

  - [14.2. Tareas, cancelación y sincronización](Python-Ejecucion#py-14-2)

  - [14.3. Threads, procesos e intérpretes](Python-Ejecucion#py-14-3)

- [15. Intérprete, rendimiento y evolución del lenguaje](Python-Ejecucion#py-15)

  - [15.1. Bytecode y ejecución](Python-Ejecucion#py-15-1)

  - [15.2. Memoria y recolección](Python-Ejecucion#py-15-2)

  - [15.3. Versiones y compatibilidad](Python-Ejecucion#py-15-3)

- [16. Trabajo Final](Python-Ejecucion#py-16)

  - [16.1. Diseño y responsabilidades](Python-Ejecucion#py-16-1)

  - [16.2. Abstracciones, errores y asincronía](Python-Ejecucion#py-16-2)

  - [16.3. Entorno, pruebas y revisión](Python-Ejecucion#py-16-3)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    A["1–4 Fundamentos"] --> B["5–7 Funciones y proyecto"]
    B --> C["8–10 Objetos y protocolos"]
    C --> D["11–13 Abstracciones avanzadas"]
    D --> E["14–15 Concurrencia e intérprete"]
    E --> F["16 Trabajo Final"]
    L["Linux: entorno"] -. "ejecución y herramientas" .-> A
    click A "#py-1" "Ir a fundamentos"
    click B "Python-Funciones#py-5" "Ir a funciones"
    click C "Python-Objetos#py-8" "Ir a objetos"
    click D "Python-Avanzado#py-11" "Ir a abstracciones"
    click E "Python-Ejecucion#py-14" "Ir a ejecución"
    click F "Python-Ejecucion#py-16" "Ir al Trabajo Final"
```

<a name="py-1"></a>
## 1. Primer contacto con Python

Este apartado responde a cómo pasar de instrucciones escritas a un programa ejecutado. Primero se aclara el papel del intérprete; luego, cómo la sintaxis organiza el texto; finalmente, se construyen expresiones y se observa su salida.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["1.1 Programa e intérprete"] --> B["1.2 Sintaxis y errores"] --> C["1.3 Expresiones y salida"]
    click A "#py-1-1" "Abrir 1.1"
    click B "#py-1-2" "Abrir 1.2"
    click C "#py-1-3" "Abrir 1.3"
```

<a name="py-1-1"></a>
### 1.1. Programa, intérprete y ejecución

Un programa es una descripción de operaciones que el entorno ejecuta. Python suele usarse mediante un intérprete: recibe código fuente, lo analiza y ejecuta sus instrucciones. En CPython, la implementación de referencia, el proceso incluye compilar el fuente a bytecode y ejecutar ese bytecode en la máquina virtual de Python; «interpretado» no significa que cada línea se traduzca directamente a instrucciones de CPU de una manera idéntica en todas las implementaciones.

El modo interactivo ejecuta expresiones y muestra resultados en una sesión; un archivo `.py` permite guardar una secuencia reutilizable. El comando que abre Python depende del sistema. En Linux se puede consultar el intérprete instalado y su versión; la ruta exacta se enlaza con [la sección de intérpretes y versiones](Python-Funciones#py-7-1).

**TODO — Ejemplo integrado:** comparar una expresión escrita en el REPL con la misma operación guardada en un archivo `.py`; se anotará qué componente produce cada salida y qué versión ejecuta el archivo.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Decir que Python siempre ejecuta el fuente de la misma forma en cualquier implementación. | Distinguir las reglas del lenguaje de cómo cada intérprete las implementa. |

#### 💡 Resumen

El código fuente describe operaciones; un intérprete compatible con Python analiza y ejecuta esas instrucciones.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.1. Intérpretes y versiones](Python-Funciones#py-7-1) | Explica cómo identificar el ejecutable y la versión utilizados. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia del lenguaje Python](https://docs.python.org/3.15/reference/index.html) | Sintaxis y semántica que debe respetar una implementación. |
| [Tutorial oficial de Python](https://docs.python.org/3.15/tutorial/interpreter.html) | Uso interactivo y ejecución de archivos. |

<a name="py-1-2"></a>
### 1.2. Sintaxis, sangría y errores iniciales

La sintaxis define qué secuencias de tokens forman instrucciones válidas. Python usa dos puntos y sangría para delimitar bloques; la sangría no es decoración visual, sino parte de la estructura. Los espacios de una misma suite deben ser coherentes. Mezclar tabuladores y espacios puede causar errores o hacer el código difícil de interpretar.

Al leer un error conviene empezar por la última línea del traceback, que normalmente nombra la excepción, y después localizar el archivo, la línea y la cadena de llamadas. `SyntaxError` indica que el analizador no pudo reconocer una construcción; una excepción como `NameError` aparece durante la ejecución, cuando se intenta usar un nombre no disponible.

**TODO — Ejemplo integrado:** presentar un bloque bien sangrado y dos fallos controlados (dos puntos omitidos y nombre inexistente); señalar qué diagnóstico ocurre al analizar y cuál al ejecutar.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Corregir la línea final del traceback sin revisar el contexto señalado. | Leer el tipo de error, el archivo, la línea y las llamadas previas antes de editar. |

#### 💡 Resumen

La sangría delimita bloques y los errores de sintaxis se distinguen de las excepciones producidas durante la ejecución.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.2. Excepciones y propagación](Python-Funciones#py-6-2) | Profundiza en errores que se producen durante la ejecución. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: estructura de líneas](https://docs.python.org/3.15/reference/lexical_analysis.html) | Estructura lógica, sangría y tokens. |
| [Tutorial: errores y excepciones](https://docs.python.org/3.15/tutorial/errors.html) | Diferencia entre errores de sintaxis y excepciones. |

<a name="py-1-3"></a>
### 1.3. Expresiones, comentarios y salida

Una expresión produce un valor. Las expresiones pueden combinar literales, nombres y operadores; su resultado se puede asignar, pasar como argumento o mostrar. Una instrucción realiza una acción, como asignar un nombre o definir una condición. El comentario empieza con `#` fuera de una cadena y sirve para aportar contexto al lector; no cambia el comportamiento del programa.

`print` es una función incorporada que escribe texto en la salida estándar y convierte sus argumentos para mostrarlos. Esa salida es una interfaz observable, pero no es el valor de retorno de la función llamada: `print(...)` devuelve `None`. Distinguir resultado y presentación evita construir programas donde la única forma de obtener datos sea inspeccionar texto impreso.

**TODO — Ejemplo integrado:** evaluar expresiones, asignar un resultado y mostrarlo con `print`; comparar la salida visible con el valor `None` que devuelve la llamada a `print`.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir imprimir un valor con devolverlo desde una función. | Tratar la salida y el valor de retorno como resultados distintos. |

#### 💡 Resumen

Las expresiones calculan valores; `print` los presenta, pero no los devuelve como resultado.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.1. Definición, llamada y retorno](Python-Funciones#py-5-1) | Explica cómo una función produce un valor de retorno. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: expresiones](https://docs.python.org/3.15/reference/expressions.html) | Formación y evaluación de expresiones. |
| [Funciones incorporadas: print](https://docs.python.org/3.15/library/functions.html#print) | Argumentos, salida y retorno de `print`. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** recorrido fuente → análisis → ejecución y salida; aclarará qué hace el intérprete. **TODO — Vídeo:** abrir REPL, guardar y ejecutar un primer archivo, y localizar un error inicial; mostrará la diferencia entre ambos modos.

<a name="py-2"></a>
## 2. Valores, nombres y tipos

Python es un lenguaje de objetos: los nombres se vinculan a objetos, y los objetos tienen identidad, tipo y valor. Este apartado presenta esos conceptos antes de estudiar operadores y conversiones.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["2.1 Nombres e identidad"] --> B["2.2 Tipos y conversión"] --> C["2.3 Operadores y evaluación"]
    A --> C
    click A "#py-2-1" "Abrir 2.1"
    click B "#py-2-2" "Abrir 2.2"
    click C "#py-2-3" "Abrir 2.3"
```

<a name="py-2-1"></a>
### 2.1. Nombres, asignación e identidad

Una variable de Python es un nombre enlazado a un objeto; la asignación enlaza o vuelve a enlazar el nombre, no copia necesariamente el objeto. Dos nombres pueden referirse al mismo objeto. La identidad responde si se trata del mismo objeto (`is`); la igualdad responde si sus valores se consideran iguales (`==`). En general, se usa `is` para comparar con `None` o cuando la identidad misma es relevante, no como sustituto habitual de `==`.

Los nombres se resuelven según reglas de ámbito. Un nombre local no tiene que existir fuera de la función que lo define. Los nombres distinguen mayúsculas de minúsculas y conviene usar nombres descriptivos. La asignación encadenada como `a = b = []` crea un objeto mutable compartido por ambos nombres, lo cual importa al modificarlo.

**TODO — Ejemplo integrado:** enlazar dos nombres a una lista, mutarla y luego reasignar uno de ellos; comparar `is` y `==` para que se vea el aliasing.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que asignar una variable siempre copia sus datos. | Seguir qué objeto referencia cada nombre y distinguir mutación de reasignación. |

#### 💡 Resumen

Los nombres se vinculan a objetos; asignar un nombre no implica copiar el objeto referido.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.1. Referencias, mutabilidad e identidad](Python-Objetos#py-8-1) | Retoma aliasing e identidad con el modelo completo de objetos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Modelo de datos de Python](https://docs.python.org/3.15/reference/datamodel.html) | Objetos, identidad, tipo y valor. |
| [Tutorial: introducción informal](https://docs.python.org/3.15/tutorial/introduction.html) | Asignación, nombres y objetos básicos. |

<a name="py-2-2"></a>
### 2.2. Tipos básicos y conversiones

Los tipos determinan qué operaciones tienen sentido para un objeto. Entre los tipos incorporados se encuentran `int`, `float`, `complex`, `bool`, `str` y el objeto único `None`. Python usa tipado dinámico: los nombres no quedan fijados a un tipo, pero los objetos sí tienen tipo. La operación se valida cuando se ejecuta y una operación incompatible puede elevar `TypeError`.

Funciones como `int()` o `float()` construyen un valor del tipo solicitado cuando la entrada puede convertirse; no son declaraciones de tipo. La conversión puede perder información, como al truncar una parte fraccionaria al construir un entero desde un flotante. `bool(x)` aplica las reglas de veracidad del objeto; no equivale a preguntar si `x` es exactamente `True`.

**TODO — Ejemplo integrado:** convertir valores de texto a número y mostrar un caso inválido; comparar conversión, tipo dinámico y error de tipo.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que `int(3.9)` redondea al entero más próximo. | Comprobar la regla de conversión; en este caso se descarta la parte fraccionaria hacia cero. |

#### 💡 Resumen

Los objetos tienen tipo; las conversiones construyen valores y pueden perder información o fallar.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.2. Anotaciones y evaluación de tipos](Python-Avanzado#py-11-2) | Las anotaciones pueden describir tipos sin cambiar el tipado dinámico de Python. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tipos incorporados](https://docs.python.org/3.15/library/stdtypes.html) | Tipos numéricos, booleanos, cadenas y reglas de veracidad. |
| [Funciones incorporadas](https://docs.python.org/3.15/library/functions.html) | Conversores como `int`, `float` y `bool`. |

<a name="py-2-3"></a>
### 2.3. Operadores y evaluación

Los operadores combinan valores para producir otros valores. La precedencia determina cómo se agrupan operadores cuando no hay paréntesis; los paréntesis hacen explícita la intención. `and` y `or` cortocircuitan y devuelven uno de sus operandos, no necesariamente un booleano. `is` compara identidad, `in` consulta pertenencia según el tipo, y `==` delega en la igualdad definida por los objetos.

La división `/` produce división real, mientras que `//` aplica división de piso; en números negativos, piso significa redondear hacia menos infinito. La precedencia no convierte automáticamente tipos de forma simétrica: mezclar números puede elevar o convertir el tipo resultante según las reglas de cada operación. Evita depender de una precedencia poco conocida; agrupa la expresión o usa nombres intermedios.

**TODO — Ejemplo integrado:** construir expresiones con cortocircuito y división negativa; registrar qué operandos se evalúan y por qué `//` no trunca hacia cero.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar `and` como operador que siempre devuelve `True` o `False`. | Recordar que devuelve uno de sus operandos según la evaluación cortocircuitada. |

#### 💡 Resumen

Los operadores tienen reglas de precedencia, tipos y evaluación; `and` y `or` cortocircuitan.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.1. Condiciones y coincidencia de patrones](#py-4-1) | Las condiciones usan la veracidad y el resultado de expresiones. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: expresiones](https://docs.python.org/3.15/reference/expressions.html) | Precedencia, evaluación, identidad y operadores booleanos. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** nombres que apuntan a objetos y cambian tras asignación o mutación; distinguirá alias de copia. **TODO — Código:** tabla de expresiones y conversiones con resultados comprobables; reforzará tipos y operadores.

<a name="py-3"></a>
## 3. Cadenas y colecciones

Las colecciones agrupan valores y ofrecen distintas reglas de acceso, orden y modificación. Elegir una estructura según esas propiedades evita trabajo extra y errores de representación.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["3.1 Cadenas"] --> B["3.2 Listas y tuplas"]
    B --> C["3.3 Diccionarios y conjuntos"]
    A --> C
    click A "#py-3-1" "Abrir 3.1"
    click B "#py-3-2" "Abrir 3.2"
    click C "#py-3-3" "Abrir 3.3"
```

<a name="py-3-1"></a>
### 3.1. Cadenas y formato de texto

`str` representa texto Unicode y es inmutable: una operación que parece modificar una cadena produce otra cadena. Los índices empiezan en cero; los slices permiten tomar intervalos y excluyen el extremo final. Un índice fuera del rango provoca `IndexError`, mientras que un slice se limita al intervalo disponible. La longitud cuenta puntos de código de Python, lo cual no siempre coincide con caracteres visuales percibidos, pues un glifo puede combinar varios puntos.

Para formar mensajes, las f-strings insertan expresiones entre llaves y permiten especificadores de formato; las expresiones se evalúan en el contexto de la cadena. No se debe interpolar texto sin tratar en una consulta a un sistema externo, pero la construcción de consultas para dominios concretos queda fuera de este tema. El contenido aquí se limita a las reglas de cadenas y formato.

**TODO — Ejemplo integrado:** recorrer una cadena Unicode, aplicar slicing y presentar números con formato; comparar longitud de puntos de código con secuencias visuales combinadas.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Intentar cambiar un carácter de una cadena por índice. | Crear una nueva cadena a partir de las partes necesarias; `str` es inmutable. |

#### 💡 Resumen

Las cadenas son secuencias Unicode inmutables y las f-strings permiten formatear expresiones.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.2. Listas y tuplas](#py-3-2) | Comparte indexación y slicing, pero sus reglas de mutabilidad difieren. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tipos de secuencia de texto](https://docs.python.org/3.15/library/stdtypes.html#text-sequence-type-str) | Inmutabilidad, operaciones y comportamiento de `str`. |
| [Referencia: f-strings](https://docs.python.org/3.15/reference/lexical_analysis.html#f-strings) | Sintaxis de literales de cadena formateados. |

<a name="py-3-2"></a>
### 3.2. Listas y tuplas

Una lista es una secuencia mutable: puede crecer, reducirse y reemplazar elementos. Una tupla es una secuencia inmutable, útil para agrupar valores cuya estructura no cambia; que la tupla sea inmutable no vuelve inmutables los objetos mutables que contiene. Ambas permiten indexación, slicing e iteración, y preservan el orden. Los slices crean una nueva secuencia superficial; si sus elementos son mutables, siguen siendo referencias a esos mismos elementos.

La mutabilidad influye en la forma de compartir y pasar datos. Un alias de lista observa las modificaciones hechas por otro nombre. Una tupla con elementos hashables puede ser clave de diccionario; una lista no puede porque su contenido puede cambiar y romper la estabilidad requerida para hashing. El desempaquetado permite distribuir los elementos en varios nombres si la cantidad coincide o se captura el resto con `*`.

**TODO — Ejemplo integrado:** modificar una lista compartida y comparar con una tupla; mostrar slicing superficial y desempaquetado con `*resto`.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Creer que una tupla que contiene una lista es profundamente inmutable. | Distinguir la estructura tupla del estado de los objetos que contiene. |

#### 💡 Resumen

Listas y tuplas son secuencias ordenadas; las listas son mutables y las tuplas no.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.1. Referencias, mutabilidad e identidad](Python-Objetos#py-8-1) | Explica cómo se observan las mutaciones cuando varias referencias comparten un elemento. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tipos de secuencia](https://docs.python.org/3.15/library/stdtypes.html#sequence-types-list-tuple-range) | Operaciones y propiedades de listas y tuplas. |
| [Modelo de datos](https://docs.python.org/3.15/reference/datamodel.html) | Hashabilidad e identidad de objetos. |

<a name="py-3-3"></a>
### 3.3. Diccionarios y conjuntos

Un diccionario asocia claves hashables con valores y conserva el orden de inserción como parte de su comportamiento documentado. Asignar a una clave existente reemplaza su valor; consultar una clave ausente con `d[k]` eleva `KeyError`, mientras que `get` permite indicar un valor alternativo. Los conjuntos representan elementos únicos y permiten operaciones como unión e intersección. No se debe depender de un orden de presentación de conjunto.

La clave debe mantener estable su igualdad y hash mientras pertenezca al diccionario o conjunto. Los tipos inmutables incorporados suelen servir como claves; objetos mutables no hashables como listas no. El orden de inserción de un diccionario no significa que el conjunto tenga el mismo contrato. Elegir entre lista, diccionario o conjunto depende de si se necesita secuencia, asociación por clave o pertenencia única.

**TODO — Ejemplo integrado:** contar claves en un diccionario y calcular unión/intersección de conjuntos; mostrar `KeyError`, `get` y la exigencia de hashabilidad.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar un objeto mutable como clave o asumir que un set está ordenado. | Usar claves hashables estables y tratar el set como colección de pertenencia sin orden garantizado. |

#### 💡 Resumen

Diccionarios asocian claves hashables con valores; conjuntos mantienen elementos únicos y permiten operaciones de conjuntos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.3. Copia, igualdad, hash y representación](Python-Objetos#py-8-3) | Desarrolla cómo igualdad y hash condicionan el uso como clave. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tipos de mapeo: dict](https://docs.python.org/3.15/library/stdtypes.html#mapping-types-dict) | Búsqueda, orden y comportamiento de diccionarios. |
| [Tipos de conjunto](https://docs.python.org/3.15/library/stdtypes.html#set-types-set-frozenset) | Unicidad, hashabilidad y operaciones de conjuntos. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** comparar secuencia, tupla, mapa y conjunto por orden, mutabilidad y acceso; ayudará a escoger la colección. **TODO — Código:** transformar datos con las cuatro estructuras y comprobar su comportamiento.

<a name="py-4"></a>
## 4. Decisiones, bucles y comprensión de colecciones

Las decisiones y repeticiones construyen el flujo de un programa. Python ofrece sentencias explícitas para ese flujo y expresiones compactas para transformar iterables; la legibilidad determina cuándo conviene cada forma.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["4.1 Selección"] --> B["4.2 Repetición"] --> C["4.3 Comprensiones"]
    A --> C
    click A "#py-4-1" "Abrir 4.1"
    click B "#py-4-2" "Abrir 4.2"
    click C "#py-4-3" "Abrir 4.3"
```

<a name="py-4-1"></a>
### 4.1. Condiciones y coincidencia de patrones

`if`, `elif` y `else` seleccionan una suite según la veracidad de una expresión. Los objetos pueden definir su veracidad; entre los valores falsos incorporados están `False`, `None`, cero y colecciones vacías. La evaluación cortocircuitada de `and` y `or` evita evaluar la parte que ya no cambia el resultado. Una cadena de condiciones explícitas sigue siendo apropiada cuando las reglas no son simples casos de forma.

`match` compara un sujeto con patrones estructurales. Un `case` puede capturar valores; el guard `if` añade una condición. La coincidencia no es simplemente un `switch` basado en igualdad: los patrones de secuencia, mapeo y clase pueden descomponer estructura. Una variable capturada queda vinculada en el ámbito circundante cuando ese caso coincide.

**TODO — Ejemplo integrado:** validar un estado con `if` y expresar una descomposición de tupla con `match`; contrastar coincidencia estructural con igualdad simple.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar un patrón de captura como si comparase con una variable del mismo nombre. | Usar un patrón literal o un patrón de valor cualificado cuando se quiera comparar. |

#### 💡 Resumen

Las condiciones usan veracidad; `match` permite descomponer estructuras mediante patrones.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.3. Operadores y evaluación](#py-2-3) | La veracidad y el cortocircuito participan en las condiciones. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: sentencias compuestas](https://docs.python.org/3.15/reference/compound_stmts.html) | Reglas de `if` y `match`. |
| [Referencia: patrones](https://docs.python.org/3.15/reference/compound_stmts.html#patterns) | Patrones de captura y coincidencia estructural. |

<a name="py-4-2"></a>
### 4.2. Bucles y control de iteración

`for` obtiene elementos de un iterable, uno por uno, hasta que el iterador se agota; no es necesario conocer de antemano el número de elementos. `while` repite mientras una condición sea verdadera y necesita que el cuerpo pueda cambiar esa condición para terminar cuando corresponda. `break` sale del bucle más interno; `continue` pasa a la siguiente iteración. Una cláusula `else` en un bucle se ejecuta si este termina normalmente, no si se interrumpe con `break`.

`range` representa una secuencia aritmética de enteros con extremo final excluido. Para recorrer índices y valores, `enumerate` suele hacer la intención más clara; `zip` coordina iterables y deja de producir cuando el más corto termina por defecto. Iterar directamente sobre elementos evita índices innecesarios y reduce errores de límite.

**TODO — Ejemplo integrado:** procesar una secuencia con `for`, una búsqueda con `break` y un `while` con condición de salida; incluir el caso donde el `else` del bucle sí se ejecuta.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que el `else` del bucle significa «si el bucle nunca se ejecutó». | Recordar que significa que el bucle terminó sin `break`. |

#### 💡 Resumen

`for` recorre iterables; `while` repite por condición y `break`/`continue` cambian el flujo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [10.1. Protocolo de iteración](Python-Objetos#py-10-1) | Explica el mecanismo que permite a `for` obtener elementos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: estructuras de control](https://docs.python.org/3.15/tutorial/controlflow.html) | Bucles, `range`, `enumerate`, `zip` y `else` de bucle. |

<a name="py-4-3"></a>
### 4.3. Comprensiones y evaluación

Una comprensión crea una colección a partir de una o varias cláusulas `for` y filtros opcionales. Las comprensiones de lista, conjunto y diccionario materializan el resultado; una expresión generadora produce valores bajo demanda. Las cláusulas se leen de izquierda a derecha como bucles anidados y las condiciones filtran los elementos. Pueden expresar transformaciones directas de forma concisa, pero conviene usar un bucle normal si el cálculo contiene varios pasos, efectos laterales o una lógica difícil de leer.

Desde Python 3.15, las comprensiones admiten desempaquetado con `*` y `**` en sus expresiones de elemento para aplanar o combinar iterables y mappings. Es una novedad versionada, no sintaxis que se pueda asumir en intérpretes anteriores. La compatibilidad se debe declarar al usarla.

**TODO — Ejemplo integrado:** expresar el mismo filtro y transformación como bucle y comprensión; añadir el desempaquetado de comprensión solo en una variante Python 3.15+.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Anidar comprensiones densas hasta ocultar el orden de recorrido. | Separar los pasos con bucles o funciones cuando mejore la lectura. |

#### 💡 Resumen

Las comprensiones describen de forma compacta recorridos y filtros; las expresiones generadoras difieren porque producen bajo demanda.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [10.3. Generadores y evaluación perezosa](Python-Objetos#py-10-3) | Desarrolla la producción de valores bajo demanda. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: comprensiones de listas](https://docs.python.org/3.15/tutorial/datastructures.html#list-comprehensions) | Sintaxis y orden de evaluación de comprensiones. |
| [Novedades de Python 3.15](https://docs.python.org/3.15/whatsnew/3.15.html) | Desempaquetado en comprensiones incorporado en Python 3.15. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** rutas de selección, repetición y transformación; conectará `if`, `for`, `while` y comprensiones. **TODO — Código:** procesador de entradas con forma explícita y forma compacta para comparar legibilidad y resultado.

---

## ➡️ Continuar

- [Funciones, módulos y herramientas](Python-Funciones) — descomponer programas y preparar un entorno reproducible.
- [Volver a Home](Home)
