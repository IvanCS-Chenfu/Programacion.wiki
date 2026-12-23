# 💻 C++ — Fundamentos, tipos y funciones

> Primera versión teórica del tema. Los códigos completos, imágenes y vídeos descritos como TODO se producirán tras la revisión del texto.

➡️ [Hoja siguiente: C++ — Objetos, diseño y biblioteca estándar](Cpp-Objetos)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Inicial |
| Apartados | 1–3 de 14 |
| Base editorial | C++20; soporte concreto de compilador y biblioteca por comprobar al crear los ejemplos |
| Entorno previsto | Ubuntu 24.04 o compatible; GPU opcional y condicionada a verificación |

## 🧭 Antes de leer

Se presupone el [recorrido de Linux](Linux), en particular terminal, archivos y ejecución de programas. No se presupone experiencia programando. Esta hoja introduce los primeros conceptos antes de usar herramientas de proyecto.

## 📑 Índice maestro del tema

- [1. Programación, C++ y construcción de un programa](Cpp#cpp-1)

  - [1.1. Problema, algoritmo y lenguaje](Cpp#cpp-1-1)

  - [1.2. Fuente, traducción y enlace](Cpp#cpp-1-2)

  - [1.3. La función main y la primera salida](Cpp#cpp-1-3)

- [2. Tipos, objetos, expresiones y entrada/salida](Cpp#cpp-2)

  - [2.1. Valores, objetos e inicialización](Cpp#cpp-2-1)

  - [2.2. Tipos fundamentales, expresiones y conversiones](Cpp#cpp-2-2)

  - [2.3. Entrada, cadenas y enumeraciones](Cpp#cpp-2-3)

- [3. Control de flujo y funciones](Cpp#cpp-3)

  - [3.1. Condiciones, selección y bucles](Cpp#cpp-3-1)

  - [3.2. Ámbito y duración de variables locales](Cpp#cpp-3-2)

  - [3.3. Funciones, parámetros y retorno](Cpp#cpp-3-3)

- [4. Referencias, punteros, colecciones y tiempo de vida](Cpp-Objetos#cpp-4)

  - [4.1. Referencias, punteros y nullptr](Cpp-Objetos#cpp-4-1)

  - [4.2. Arrays, vector, array y span](Cpp-Objetos#cpp-4-2)

  - [4.3. Tiempo de vida, propiedad e invalidación](Cpp-Objetos#cpp-4-3)

- [5. Clases y diseño con tipos](Cpp-Objetos#cpp-5)

  - [5.1. Clases, invariantes y encapsulación](Cpp-Objetos#cpp-5-1)

  - [5.2. Atributos y métodos públicos y privados](Cpp-Objetos#cpp-5-2)

  - [5.3. Acceso desde otro archivo `.cpp`](Cpp-Objetos#cpp-5-3)

  - [5.4. Composición, interfaces y polimorfismo](Cpp-Objetos#cpp-5-4)

  - [5.5. Responsabilidades y operadores](Cpp-Objetos#cpp-5-5)

- [6. Copia, movimiento y gestión de recursos](Cpp-Objetos#cpp-6)

  - [6.1. Semántica de valor, copia y movimiento](Cpp-Objetos#cpp-6-1)

  - [6.2. RAII y funciones especiales](Cpp-Objetos#cpp-6-2)

  - [6.3. Punteros inteligentes y seguridad ante errores](Cpp-Objetos#cpp-6-3)

- [7. Biblioteca estándar y programación genérica](Cpp-Objetos#cpp-7)

  - [7.1. Contenedores, iteradores y algoritmos](Cpp-Objetos#cpp-7-1)

  - [7.2. Lambdas y ranges](Cpp-Objetos#cpp-7-2)

  - [7.3. Templates, deducción y concepts](Cpp-Objetos#cpp-7-3)

- [8. Organización de programas y modelo del lenguaje](Cpp-Proyectos#cpp-8)

  - [8.1. Declaraciones, definiciones y unidades de traducción](Cpp-Proyectos#cpp-8-1)

  - [8.2. Preprocesador, linkage y módulos](Cpp-Proyectos#cpp-8-2)

  - [8.3. Excepciones, contratos y comportamiento indefinido](Cpp-Proyectos#cpp-8-3)

- [9. Proyectos, construcción, depuración y pruebas](Cpp-Proyectos#cpp-9)

  - [9.1. Estructura del proyecto y opciones de compilación](Cpp-Proyectos#cpp-9-1)

  - [9.2. CMake y dependencias](Cpp-Proyectos#cpp-9-2)

  - [9.3. Warnings, depurador, sanitizers y pruebas](Cpp-Proyectos#cpp-9-3)

- [10. Características avanzadas y aplicaciones](Cpp-Proyectos#cpp-10)

  - [10.1. C++20 con criterio de compatibilidad](Cpp-Proyectos#cpp-10-1)

  - [10.2. Bibliotecas externas y rendimiento](Cpp-Proyectos#cpp-10-2)

- [11. Concurrencia y multithreading en C++](Cpp-Paralelismo#cpp-11)

  - [11.1. Concurrencia, paralelismo y vida de los threads](Cpp-Paralelismo#cpp-11-1)

  - [11.2. Carreras de datos y exclusión mutua](Cpp-Paralelismo#cpp-11-2)

  - [11.3. Variables de condición y semáforos](Cpp-Paralelismo#cpp-11-3)

  - [11.4. Barreras y latches](Cpp-Paralelismo#cpp-11-4)

  - [11.5. Tareas asíncronas, atomics y elección del mecanismo](Cpp-Paralelismo#cpp-11-5)

- [12. Paralelismo con OpenMP y SIMD](Cpp-Paralelismo#cpp-12)

  - [12.1. Regiones paralelas, bucles y reducciones](Cpp-Paralelismo#cpp-12-1)

  - [12.2. SIMD y relación con multithreading](Cpp-Paralelismo#cpp-12-2)

  - [12.3. Coste, corrección y medición](Cpp-Paralelismo#cpp-12-3)

- [13. Fundamentos de programación de GPU](Cpp-Paralelismo#cpp-13)

  - [13.1. Host, dispositivo y movimiento de datos](Cpp-Paralelismo#cpp-13-1)

  - [13.2. OpenMP target y ejecución efectiva](Cpp-Paralelismo#cpp-13-2)

  - [13.3. Portabilidad, límites y comparación con CPU](Cpp-Paralelismo#cpp-13-3)

- [14. Trabajo Final](Cpp-Trabajo-Final#cpp-14)

  - [14.1. Producto, entradas y arquitectura](Cpp-Trabajo-Final#cpp-14-1)

  - [14.2. Corrección, construcción y pruebas](Cpp-Trabajo-Final#cpp-14-2)

  - [14.3. Medición y entrega crítica](Cpp-Trabajo-Final#cpp-14-3)

## 🧠 Mapa del tema

```mermaid
flowchart LR
    L["Linux: entorno"] --> F["1–3 Fundamentos y funciones"]
    F --> O["4–7 Objetos y abstracciones"]
    O --> P["8–10 Proyecto y herramientas"]
    P --> C["11 Concurrencia"]
    C --> M["12 OpenMP y SIMD"]
    M --> G["13 GPU condicionada"]
    P --> T["14 Trabajo Final"]
    C --> T
    M --> T
    G -. "si se valida el dispositivo" .-> T
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux" "Abrir Linux"
    click F "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-1" "Abrir apartado 1"
    click O "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-4" "Abrir apartado 4"
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos#cpp-8" "Abrir apartado 8"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-11" "Abrir apartado 11"
    click M "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-12" "Abrir apartado 12"
    click G "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-13" "Abrir apartado 13"
    click T "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Trabajo-Final#cpp-14" "Abrir apartado 14"
```

El tema empieza con un programa pequeño, añade tipos y propiedad de datos, organiza proyectos y solo después introduce ejecución concurrente o paralela. El Trabajo Final reúne las decisiones y conserva una ruta secuencial de referencia.

<a name="cpp-1"></a>
## 1. Programación, C++ y construcción de un programa

¿Cómo pasa una idea expresada en C++ de archivos de texto a un programa ejecutable?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["1.1. Problema, algoritmo y lenguaje"]
    B["1.2. Fuente, traducción y enlace"]
    C["1.3. La función main y la primera salida"]
    A -->|se escribe como| B
    B -->|produce| C
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-1-1" "Abrir 1.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-1-2" "Abrir 1.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-1-3" "Abrir 1.3"
```

<a name="cpp-1-1"></a>
### 1.1. Problema, algoritmo y lenguaje

Programar consiste en especificar una transformación de entradas en salidas, junto con las condiciones que deben cumplirse. Antes de pensar en sintaxis conviene decidir qué datos acepta el programa, qué resultado promete y cómo se reconocerá un error. Un algoritmo es una secuencia de decisiones y operaciones; el programa concreta ese algoritmo con reglas de un lenguaje y una biblioteca. C++ permite expresar desde transformaciones de datos hasta sistemas con control fino de recursos, pero esa amplitud obliga a cuidar tipos y tiempo de vida.

Una especificación pequeña, como «convertir una longitud a otra unidad», debe aclarar unidades, rango admitido y formato del resultado. Una salida que parece plausible no demuestra que el cálculo sea correcto: se necesitan casos conocidos y casos límite. Esta distinción entre problema, diseño y ejecución orienta todo el tema.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Describir entradas, salidas y dos casos límite de una conversión de unidades antes de programarla. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Escribir instrucciones sin definir qué significa una entrada válida. | Redactar un caso normal, uno límite y el resultado esperado antes de elegir tipos. |

#### 💡 Resumen

Programar consiste en especificar una transformación de entradas en salidas, junto con las condiciones que deben cumplirse.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.1. Valores, objetos e inicialización](Cpp#cpp-2-1) | Los tipos concretan qué entradas y resultados puede representar el programa. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Orientaciones de diseño, propiedad y recursos usadas para problema, algoritmo y lenguaje. |

<a name="cpp-1-2"></a>
### 1.2. Fuente, traducción y enlace

Un archivo fuente C++ contiene declaraciones y definiciones. El preprocesamiento resuelve directivas como `#include`; la compilación analiza cada unidad de traducción y puede generar un archivo objeto; el enlazador combina objetos y bibliotecas para formar el ejecutable. Es un modelo conceptual: una orden del compilador puede ejecutar varias fases de una vez. Un error de sintaxis o de tipos suele aparecer al compilar; una referencia a una función declarada pero sin definición accesible puede aparecer al enlazar.

Distinguir las fases evita buscar un error de enlace dentro de una condición `if`. Un archivo de cabecera no se convierte por sí mismo en un ejecutable: aporta declaraciones al ser incluido. Más adelante, [unidades de traducción](Cpp-Proyectos#cpp-8-1) permitirá entender por qué un proyecto con varios archivos exige una organización deliberada.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Seguir en papel dos fuentes que usan una misma función: identificar qué ve el compilador y qué definición necesita el enlazador. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Tratar todo mensaje de construcción como un error de sintaxis. | Localizar si el fallo ocurrió al traducir una unidad o al resolver símbolos en el enlace. |

#### 💡 Resumen

Un archivo fuente C++ contiene declaraciones y definiciones.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.1. Declaraciones, definiciones y unidades de traducción](Cpp-Proyectos#cpp-8-1) | La separación entre declaraciones y definiciones explica los errores de enlace. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Manual de GCC: opciones de construcción](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html) | Fases de traducción y opciones del controlador de GCC para fuente, traducción y enlace. |

<a name="cpp-1-3"></a>
### 1.3. La función main y la primera salida

La ejecución de un programa alojado comienza en `main`. Una forma inicial es `int main()`, cuyo valor de retorno indica al entorno si terminó correctamente; llegar al final equivale a devolver cero. `std::cout` escribe en la salida estándar mediante la biblioteca `<iostream>`. El nombre `std::` identifica el espacio de nombres de la biblioteca y hace visible de dónde procede el objeto usado.

La salida visible y el estado de terminación son observaciones diferentes. Que se imprima una línea no garantiza que el programa haya terminado con éxito. El primer programa sirve para establecer una secuencia de trabajo: editar, construir, ejecutar, comparar la salida esperada e interpretar el diagnóstico si falla.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Construir una salida de saludo y explicar por separado lo impreso y el estado final del proceso. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Confundir la ausencia de texto con fallo, o un texto correcto con éxito completo. | Comprobar tanto salida como estado y distinguirlos del mensaje del compilador. |

#### 💡 Resumen

La ejecución de un programa alojado comienza en `main`.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [9.1. Estructura del proyecto y opciones de compilación](Cpp-Proyectos#cpp-9-1) | Las opciones de construcción permiten reproducir el primer ejecutable. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan la función main y la primera salida. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: «Hola, mundo» con fallos separados de compilación y enlace para clasificar diagnósticos. Imagen: flujo fuente → objeto → ejecutable para ubicar las fases. Vídeo: construcción y ejecución en Ubuntu 24.04 con corrección de un fallo observable. Estos materiales aún no existen y se acordarán antes de implementarlos.

<a name="cpp-2"></a>
## 2. Tipos, objetos, expresiones y entrada/salida

¿Cómo representar datos y operar con ellos sin confundir valor, tipo y almacenamiento?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["2.1. Valores, objetos e inicialización"]
    B["2.2. Tipos fundamentales, expresiones y conversiones"]
    C["2.3. Entrada, cadenas y enumeraciones"]
    A -->|determina operaciones| B
    A -->|recibe datos| C
    B -->|transforma entrada| C
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-2-1" "Abrir 2.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-2-2" "Abrir 2.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-2-3" "Abrir 2.3"
```

<a name="cpp-2-1"></a>
### 2.1. Valores, objetos e inicialización

Un valor es la información con la que se calcula; un objeto es una región de almacenamiento con tipo y tiempo de vida. Una variable es un nombre que puede designar un objeto. El tipo limita las operaciones admisibles e influye en su representación. Inicializar establece un estado desde la creación; asignar modifica un objeto ya existente. Es útil preferir una inicialización que haga visible la intención, por ejemplo `int cuenta{0};`.

Las llaves detectan determinadas conversiones que pierden información durante la inicialización. `const` expresa que un objeto no debe modificarse por esa vía; no convierte automáticamente una lectura externa en dato válido. El tipo debe responder al significado del dato, no solo a cuánto espacio parece ocupar.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Comparar el estado de una variable inicializada con el de una variable cuya lectura sería prematura. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Leer una variable local antes de darle un valor definido. | Inicializar al declarar y comprobar que el tipo representa el dominio del problema. |

#### 💡 Resumen

Un valor es la información con la que se calcula; un objeto es una región de almacenamiento con tipo y tiempo de vida.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.3. Tiempo de vida, propiedad e invalidación](Cpp-Objetos#cpp-4-3) | El tiempo de vida determina cuándo sigue siendo seguro usar un objeto inicializado. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan valores, objetos e inicialización. |

<a name="cpp-2-2"></a>
### 2.2. Tipos fundamentales, expresiones y conversiones

Enteros, tipos de coma flotante, `bool` y caracteres cubren necesidades distintas. Las expresiones combinan operandos y operadores bajo reglas de precedencia y conversiones; el resultado puede cambiar de tipo antes de asignarse. La división de dos enteros produce un cociente entero: guardar después ese resultado en `double` no recupera la fracción perdida. El tamaño exacto de algunos tipos depende de la implementación; si importa un rango mínimo, se escoge con ese requisito explícito.

Una conversión explícita debe señalar una decisión consciente, no ocultar un error de modelado. En cálculos numéricos se revisan rango, signo, precisión y unidades. Los números de coma flotante aproximan muchos valores decimales: comparar resultados requiere un criterio acorde con el problema.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Razonar el resultado de dividir dos enteros antes y después de convertir uno a coma flotante. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Esperar que el tipo de destino cambie retrospectivamente la operación. | Examinar los tipos de los operandos en el momento en que se evalúa la expresión. |

#### 💡 Resumen

Enteros, tipos de coma flotante, `bool` y caracteres cubren necesidades distintas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [2.1. Valores, objetos e inicialización](Cpp#cpp-2-1) | La inicialización permite observar conversiones antes de asignar un resultado. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan tipos fundamentales, expresiones y conversiones. |

<a name="cpp-2-3"></a>
### 2.3. Entrada, cadenas y enumeraciones

`std::cin` extrae datos de la entrada estándar y puede fallar si el texto no corresponde al tipo pedido. El programa debe comprobar el estado de lectura antes de usar el valor. `std::string` representa texto de longitud variable y evita gestionar manualmente una secuencia de caracteres en los primeros ejercicios. Para una línea con espacios hace falta pensar en la diferencia entre extracción por tokens y lectura de línea completa.

Una enumeración `enum class` modela un conjunto finito de alternativas con nombres significativos, por ejemplo una unidad de medida. Frente a un entero libre, reduce estados sin significado y obliga a tratar las opciones de forma clara. Ningún tipo elimina por sí solo la validación de entradas del exterior.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Diseñar la lectura de una cantidad y una unidad; especificar qué ocurrirá con texto incompleto y unidad desconocida. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Usar el valor de destino después de una extracción fallida. | Comprobar la lectura y separar el parseo de la operación de cálculo. |

#### 💡 Resumen

`std::cin` extrae datos de la entrada estándar y puede fallar si el texto no corresponde al tipo pedido.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.1. Condiciones, selección y bucles](Cpp#cpp-3-1) | Las condiciones usan el estado de lectura para decidir si continuar. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan entrada, cadenas y enumeraciones. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: calculadora de medidas con lecturas válidas e inválidas para observar conversiones. Imagen: relación entre valores, objetos, tipos y conversiones del cálculo. Vídeo: comparación de salidas y errores para justificar el tipo elegido. Estos materiales aún no existen y se acordarán antes de implementarlos.

<a name="cpp-3"></a>
## 3. Control de flujo y funciones

¿Cómo expresar decisiones repetibles sin perder de vista el estado y la responsabilidad de cada función?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["3.1. Condiciones, selección y bucles"]
    B["3.2. Ámbito y duración de variables locales"]
    C["3.3. Funciones, parámetros y retorno"]
    B -->|delimita estado| A
    A -->|organiza decisiones| C
    B -->|limita parámetros| C
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-3-1" "Abrir 3.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-3-2" "Abrir 3.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#cpp-3-3" "Abrir 3.3"
```

<a name="cpp-3-1"></a>
### 3.1. Condiciones, selección y bucles

`if` decide una ruta según una expresión convertible a `bool`; `switch` selecciona entre etiquetas de un tipo adecuado; los bucles `while` y `for` repiten trabajo mientras se cumpla una condición. Elegir una estructura depende de si el número de repeticiones es conocido y de cómo se actualiza el estado. Toda repetición debe tener una condición de salida razonada o una interrupción explícita.

En procesamiento de notas, primero se valida cada dato y luego se acumula. Mezclar lectura, validación y presentación dentro del mismo bucle dificulta saber qué hacer ante una entrada errónea. Un bucle correcto mantiene una invariante sencilla, como «la suma representa solo las notas ya aceptadas».

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Recorrer tres notas y anotar tras cada iteración contador, suma y condición de salida. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Usar `=` al querer comparar o dejar una condición que nunca cambia. | Comprobar la expresión booleana y el avance de la variable que gobierna el bucle. |

#### 💡 Resumen

`if` decide una ruta según una expresión convertible a `bool`; `switch` selecciona entre etiquetas de un tipo adecuado; los bucles `while` y `for` repiten trabajo mientras se cumpla una condición.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.3. Funciones, parámetros y retorno](Cpp#cpp-3-3) | Las funciones encapsulan la validación y el cálculo repetido en el bucle. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan condiciones, selección y bucles. |

<a name="cpp-3-2"></a>
### 3.2. Ámbito y duración de variables locales

El ámbito determina desde dónde puede usarse un nombre; la duración determina cuánto existe el objeto. Una variable local ordinaria creada al entrar en un bloque deja de existir al salir de él. Una función llamada varias veces crea objetos locales distintos en cada invocación. Una referencia devuelta a una de esas variables quedaría colgante cuando la función termine.

Reducir el ámbito ayuda a razonar: un acumulador puede pertenecer al bucle completo, mientras una lectura temporal puede vivir solo durante una iteración. Dos bloques pueden reutilizar un nombre, pero eso no convierte sus objetos en el mismo estado. Esta base prepara las reglas de [tiempo de vida](Cpp-Objetos#cpp-4-3).

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Marcar cuándo nacen y mueren el acumulador y la nota leída en dos iteraciones. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Creer que un nombre local conserva siempre su valor entre llamadas. | Identificar el bloque y la clase de duración antes de razonar sobre persistencia. |

#### 💡 Resumen

El ámbito determina desde dónde puede usarse un nombre; la duración determina cuánto existe el objeto.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.3. Tiempo de vida, propiedad e invalidación](Cpp-Objetos#cpp-4-3) | Las reglas de vida explican por qué una referencia local no puede escapar. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan ámbito y duración de variables locales. |

<a name="cpp-3-3"></a>
### 3.3. Funciones, parámetros y retorno

Una función define una operación con entradas y resultado. Un parámetro por valor recibe un objeto propio; una referencia permite trabajar con otro objeto sin copiarlo, y `const` puede impedir su modificación por esa vía. Devolver por valor es una opción natural para resultados pequeños o para transferir un objeto con semántica de valor. Separar validación, cálculo y presentación permite probar reglas sin depender de la terminal.

La sobrecarga distingue funciones del mismo nombre por sus parámetros; el tipo de retorno aislado no basta para decidir una llamada. La recursión expresa un problema en términos de casos más pequeños y exige un caso base y progreso hacia él. Un bucle suele ser más fácil de seguir para recorridos sencillos; la recursión ayuda cuando la estructura del problema es recursiva.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Definir en palabras una función `media` con precondición para lista vacía y resultado observable. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Suponer que un parámetro por valor modifica el argumento del llamador. | Escoger valor o referencia según propiedad, coste y necesidad de modificación. |

#### 💡 Resumen

Una función define una operación con entradas y resultado.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.1. Clases, invariantes y encapsulación](Cpp-Objetos#cpp-5-1) | Las invariantes de clase amplían los contratos de las funciones. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan funciones, parámetros y retorno. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: procesador de notas separado en validación, cálculo y presentación. Imagen: llamadas y ámbitos para mostrar duración local. Vídeo: depuración de una condición y una llamada para observar la ruta elegida. Estos materiales aún no existen y se acordarán antes de implementarlos.

## 🧭 Navegación

- 📑 [Índice maestro de C++](Cpp#indice-maestro-del-tema)
- Hojas siguientes: [C++ — Objetos, diseño y biblioteca estándar](Cpp-Objetos), [C++ — Organización, herramientas y aplicaciones](Cpp-Proyectos), [C++ — Concurrencia, OpenMP y GPU](Cpp-Paralelismo), [C++ — Trabajo Final](Cpp-Trabajo-Final)
- 🏠 [Inicio de Programación](Home)
