# 💻 C++ — Objetos, diseño y biblioteca estándar

> Primera versión teórica del tema. Los códigos completos, imágenes y vídeos descritos como TODO se producirán tras la revisión del texto.

⬅️ [Hoja anterior: C++ — Fundamentos, tipos y funciones](Cpp)
➡️ [Hoja siguiente: C++ — Organización, herramientas y aplicaciones](Cpp-Proyectos)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Inicial → intermedio |
| Apartados | 4–7 de 14 |
| Base editorial | C++20; soporte concreto de compilador y biblioteca por comprobar al crear los ejemplos |
| Entorno previsto | Ubuntu 24.04 o compatible; GPU opcional y condicionada a verificación |

## 🧭 Antes de leer

Continúa desde [C++ — Fundamentos, tipos y funciones](Cpp). El [índice maestro](Cpp#indice-maestro-del-tema) permite volver a cualquier apartado. El recorrido de [Linux](Linux) sigue siendo el entorno de trabajo.

## 📑 Índice de esta hoja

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

<a name="cpp-4"></a>
## 4. Referencias, punteros, colecciones y tiempo de vida

¿Qué designa cada acceso a datos y durante cuánto tiempo sigue siendo válido?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["4.1. Referencias, punteros y nullptr"]
    B["4.2. Arrays, vector, array y span"]
    C["4.3. Tiempo de vida, propiedad e invalidación"]
    A -->|accede a| B
    A -->|exige validez| C
    B -->|puede invalidar| C
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-4-1" "Abrir 4.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-4-2" "Abrir 4.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-4-3" "Abrir 4.3"
```

<a name="cpp-4-1"></a>
### 4.1. Referencias, punteros y nullptr

Una referencia se vincula a un objeto y ofrece otro modo de nombrarlo. Un puntero guarda una dirección y puede representar ausencia mediante `nullptr`; antes de desreferenciarlo debe saberse que apunta a un objeto vivo y apropiado. Ninguno de los dos implica por sí mismo propiedad del recurso. Esta separación entre acceso y propiedad evita creer que «tener una dirección» autoriza a liberar o prolongar la vida de algo.

En una interfaz, una referencia comunica normalmente que se espera un objeto existente; un puntero puede comunicar opcionalidad si esa convención se documenta. `const` aplicado al objeto accesible expresa que esa operación no lo modificará por esa vía. No sustituye las reglas de sincronización cuando varios threads comparten el objeto.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Dibujar un objeto, una referencia y un puntero opcional; señalar qué cambia al poner el puntero a `nullptr`. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Desreferenciar un puntero solo porque su valor no es nulo. | Comprobar también validez, tipo, alineación y tiempo de vida del objeto señalado. |

#### 💡 Resumen

Una referencia se vincula a un objeto y ofrece otro modo de nombrarlo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.3. Tiempo de vida, propiedad e invalidación](Cpp-Objetos#cpp-4-3) | La vida del objeto señalado limita cualquier acceso por referencia o puntero. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Orientaciones de diseño, propiedad y recursos usadas para referencias, punteros y nullptr. |

<a name="cpp-4-2"></a>
### 4.2. Arrays, vector, array y span

Un array incorporado tiene tamaño fijo y exige cuidado al pasar a funciones. `std::array<T,N>` envuelve un tamaño fijo con una interfaz de contenedor; `std::vector<T>` gestiona una secuencia de tamaño variable; `std::span<T>` ofrece una vista no propietaria sobre elementos contiguos. Una vista permite escribir una función que reciba datos sin decidir cómo se almacenaron, pero no conserva vivo el almacenamiento.

Elegir el contenedor depende de quién posee los datos y de si el tamaño cambia. Para recorrer, conviene usar el rango real del contenedor antes que inventar índices. En `std::vector`, una inserción que cause realojamiento invalida referencias, punteros e iteradores anteriores; incluso sin realojamiento hay reglas de invalidación según la posición.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Comparar una función lectora sobre `std::array` y `std::vector` que reciba una vista temporal `std::span`. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Guardar un `std::span` después de destruir el contenedor que observa. | Hacer que la vida de la vista quede contenida dentro de la del almacenamiento. |

#### 💡 Resumen

Un array incorporado tiene tamaño fijo y exige cuidado al pasar a funciones.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.1. Contenedores, iteradores y algoritmos](Cpp-Objetos#cpp-7-1) | Los algoritmos operan sobre los rangos definidos por contenedores e iteradores. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador C++: modificadores de vector](https://eel.is/c++draft/vector.modifiers) | Reglas de realojamiento e invalidación aplicadas a arrays, vector, array y span. |

<a name="cpp-4-3"></a>
### 4.3. Tiempo de vida, propiedad e invalidación

Todo acceso necesita un objeto cuya vida no haya terminado. Una variable local deja de ser válida al abandonar su bloque; un elemento de `vector` puede cambiar de dirección al crecer el contenedor. Si una referencia o iterador queda invalidado, usarlo no se vuelve seguro porque «parezca funcionar» en una ejecución. La reserva de capacidad puede reducir realojamientos en un caso, pero no constituye un permiso general para conservar todas las referencias tras cualquier operación.

La propiedad debe estar clara: un contenedor posee sus elementos, mientras `span` o un puntero de observación normalmente solo los señalan. El criterio práctico es documentar quién crea y destruye el recurso y mantener las vistas dentro de su vida útil. [RAII](Cpp-Objetos#cpp-6-2) hará esta regla sistemática.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Razonar qué vista o referencia queda inválida después de crecimiento, borrado o salida de bloque sin ejecutar comportamiento indefinido. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Usar una salida aparentemente estable como prueba de validez. | Consultar la operación concreta de invalidación y evitar el acceso una vez terminada la vida. |

#### 💡 Resumen

Todo acceso necesita un objeto cuya vida no haya terminado.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.2. RAII y funciones especiales](Cpp-Objetos#cpp-6-2) | RAII hace explícito quién posee y libera los recursos observados. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador C++: modificadores de vector](https://eel.is/c++draft/vector.modifiers) | Reglas de realojamiento e invalidación aplicadas a tiempo de vida, propiedad e invalidación. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: procesamiento de `vector` mediante `span` y variante controlada de invalidación sin desreferencia inválida. Imagen: objetos y almacenamiento antes y después de crecer el vector. Vídeo: inspección de direcciones y vida en el depurador. Estos materiales aún no existen y se acordarán antes de implementarlos.

<a name="cpp-5"></a>
## 5. Clases y diseño con tipos

¿Cómo se representa una regla del dominio y qué partes de un objeto deben ser visibles desde otros archivos?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["5.1 Clases e invariantes"] --> B["5.2 Acceso público y privado"]
    B --> C["5.3 Uso desde otro .cpp"]
    A --> D["5.4 Composición y polimorfismo"]
    C --> E["5.5 Responsabilidades y operadores"]
    D --> E
    click A "#cpp-5-1" "Abrir 5.1"
    click B "#cpp-5-2" "Abrir 5.2"
    click C "#cpp-5-3" "Abrir 5.3"
    click D "#cpp-5-4" "Abrir 5.4"
    click E "#cpp-5-5" "Abrir 5.5"
```

<a name="cpp-5-1"></a>
### 5.1. Clases, objetos e invariantes

Una clase reúne estado y operaciones que deben respetar invariantes. Un inventario puede exigir que el identificador de un producto no esté vacío y que la cantidad no sea negativa. El constructor establece un estado inicial válido; las operaciones públicas deben preservar las reglas del tipo. Encapsular no significa esconder datos sin motivo: permite que los consumidores usen operaciones con significado en lugar de modificar una representación interna arbitraria.

Una instancia es un objeto creado a partir de una clase. Sus atributos guardan estado y sus métodos implementan operaciones. Un destructor participa en el final de vida, especialmente si el tipo administra recursos; los detalles de propiedad se desarrollan en [6. Copia, movimiento y gestión de recursos](Cpp-Objetos#cpp-6). Una función miembro `const` no modifica el estado observable del objeto a través de `this` por esa operación.

**TODO — Ejemplo integrado:** definir una clase de producto con constructor que rechace un identificador vacío y una operación que mantenga cantidad no negativa; mostrará una invariante protegida.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Exponer setters que permiten cualquier estado. | Diseñar operaciones del dominio y validar cambios donde se realizan. |

#### 💡 Resumen

Una clase define un tipo; sus operaciones deben crear y preservar los estados válidos de cada objeto.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.2. RAII y funciones especiales](Cpp-Objetos#cpp-6-2) | Extiende el ciclo de vida de objetos que poseen recursos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Diseño de clases, invariantes y encapsulación. |

<a name="cpp-5-2"></a>
### 5.2. Atributos y métodos públicos y privados

Los miembros de una clase pueden ser `public`, `private` o `protected`. Un miembro `public` forma parte de la interfaz disponible a los consumidores de la clase. Un miembro `private` solo se puede nombrar desde miembros y amigos autorizados; no es accesible directamente desde una función externa. `protected` permite acceso desde clases derivadas y por eso amplía la interfaz de extensión. Los niveles se aplican hasta que aparece otro especificador de acceso.

Un atributo privado protege detalles de representación; un método privado puede descomponer operaciones internas sin crear una API externa. La interfaz pública debe ser tan pequeña como permita el uso: cambiar un detalle privado suele afectar menos consumidores que cambiar un miembro público. El acceso no proporciona seguridad frente a memoria corrupta ni es una barrera contra código malicioso; es una regla de compilación que ayuda a expresar diseño.

```cpp
class Contador {
public:
    void incrementar() { ++valor_; }
    int valor() const { return valor_; }

private:
    int valor_ = 0;
};
```

**TODO — Ejemplo integrado:** intentar leer y modificar `valor_` desde una función externa, comparar el error de compilación con la operación pública y explicar por qué la interfaz conserva la invariante.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar `private` como protección de seguridad en runtime. | Entenderlo como control de acceso comprobado por el compilador, no como sandbox. |
| Hacer públicos los atributos para evitar escribir métodos. | Preguntar si el consumidor debe poder romper la invariante directamente. |

#### 💡 Resumen

`public` define la interfaz; `private` oculta implementación y permite proteger invariantes frente a accesos ordinarios.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.3. Acceso desde otro archivo `.cpp`](Cpp-Objetos#cpp-5-3) | Comprueba cómo los especificadores se aplican a un consumidor separado. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Borrador C++: miembros de clase](https://eel.is/c++draft/class.access) | Acceso a miembros y niveles `public`, `protected`, `private`. |

<a name="cpp-5-3"></a>
### 5.3. Acceso desde otro archivo `.cpp`

Separar declaración e implementación permite que un consumidor conozca la interfaz sin depender de cómo se implementa. La cabecera declara la clase y sus miembros; un archivo `.cpp` define métodos no inline, y otro `.cpp` puede incluir la cabecera y usar la clase. En varios archivos fuente, cada unidad se compila y después se enlaza. El hecho de separar archivos no cambia las reglas `public`/`private`: el compilador rechaza el acceso externo a un miembro privado antes del enlace.

Una cabecera debe tener protección frente a inclusiones repetidas y evitar definiciones que generen múltiples símbolos. Los métodos definidos dentro del cuerpo de clase son implícitamente `inline` en el sentido del lenguaje; para este recorrido se usarán definiciones separadas cuando ayuden a mostrar interfaz e implementación. Los diagnósticos de acceso y los errores de enlace son categorías distintas.

**TODO — Ejemplo integrado:** repartir `Contador` entre `contador.hpp`, `contador.cpp` y `main.cpp`; compilar una llamada pública y después una lectura privada para observar el diagnóstico de compilación, no un fallo de enlace.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que dos `.cpp` comparten automáticamente los nombres definidos en uno. | Incluir declaraciones compartidas mediante una cabecera y enlazar las definiciones necesarias. |
| Buscar un error de acceso privado durante el enlace. | Reconocer que la violación de acceso es error de compilación en el punto de uso. |

#### 💡 Resumen

La cabecera expone la interfaz a otro archivo; el compilador aplica el acceso al consumidor antes del enlace.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.1. Declaraciones, definiciones y unidades de traducción](Cpp-Proyectos#cpp-8-1) | Profundiza en cabeceras, unidades de traducción y enlace. |
| [9.1. Estructura del proyecto y opciones de compilación](Cpp-Proyectos#cpp-9-1) | Explica cómo compilar y enlazar varios `.cpp`. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Borrador C++: clases](https://eel.is/c++draft/class) | Declaración y estructura de clases. |
| [Borrador C++: acceso](https://eel.is/c++draft/class.access) | Restricciones de acceso comprobadas por el compilador. |

<a name="cpp-5-4"></a>
### 5.4. Composición, interfaces y polimorfismo

La composición expresa que un objeto contiene otros con responsabilidades propias. Una biblioteca puede contener registros de productos y movimientos; esa relación no exige herencia. La herencia pública tiene sentido cuando un derivado puede utilizarse de forma segura bajo el contrato de su base. Una interfaz polimórfica permite escoger una implementación durante la ejecución, pero añade condiciones sobre vida, destrucción y sustitución.

Para un modelo inicial conviene empezar con composición y funciones ordinarias. Una base abstracta se introduce cuando hay implementaciones alternativas reales que cumplen el mismo contrato. Una base polimórfica usada mediante puntero debe tener un destructor virtual cuando la destrucción dinámica a través de ella sea parte del uso previsto.

**TODO — Ejemplo integrado:** comparar un inventario que contiene movimientos con dos almacenamientos que implementan una interfaz; decidir qué relación expresa cada caso.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Heredar solo porque dos clases comparten campos. | Verificar sustitución y contrato, o usar composición. |

#### 💡 Resumen

Composición modela «contiene»; herencia pública modela sustitución bajo un contrato.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.2. RAII y funciones especiales](Cpp-Objetos#cpp-6-2) | La composición también define quién posee cada recurso. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Composición, polimorfismo y diseño de interfaces. |

<a name="cpp-5-5"></a>
### 5.5. Responsabilidades y operadores

Cada tipo debe tener una responsabilidad explicable. Producto, movimiento e inventario pueden separar identidad, cambio y conjunto; si todos mantienen el mismo saldo, aparecen estados duplicados que pueden discrepar. Los tipos fuertes y enumeraciones evitan mezclar identificadores, unidades o estados por accidente.

Un operador sobrecargado ayuda si conserva una interpretación esperable, como comparar valores del mismo dominio o sumar magnitudes compatibles. Para acciones con efectos laterales o significado ambiguo, un método con nombre suele aclarar la intención. El diseño se evalúa con escenarios concretos: alta, consulta, actualización inválida y transferencia.

**TODO — Ejemplo integrado:** asignar operaciones e invariantes a tipos del inventario y decidir si una operación es un operador natural o requiere un método con nombre.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar un operador para ocultar una acción sorprendente. | Preferir un nombre explícito cuando no exista una interpretación estable del operador. |

#### 💡 Resumen

Una buena interfaz distribuye responsabilidades y usa operadores solo cuando su significado resulta claro.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.3. Templates, deducción y concepts](Cpp-Objetos#cpp-7-3) | Los contratos genéricos deben respetar las responsabilidades de los tipos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Responsabilidad, interfaces y sobrecarga de operadores. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Código:** modelo de inventario en cabecera, implementación y consumidor `.cpp`; el consumidor llamará miembros públicos y se intentará compilar un acceso privado para comprobar el diagnóstico. **TODO — Figura:** clase, interfaz y detalles internos distribuidos entre archivos. **TODO — Vídeo:** compilar, observar el error de acceso y corregir el consumidor usando la interfaz.

<a name="cpp-6"></a>
## 6. Copia, movimiento y gestión de recursos

¿Quién posee un recurso y qué sucede con él al copiar, mover o fallar una operación?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["6.1. Semántica de valor, copia y movimiento"]
    B["6.2. RAII y funciones especiales"]
    C["6.3. Punteros inteligentes y seguridad ante errores"]
    B -->|rige propiedad| A
    B -->|facilita liberación| C
    A -->|define transferencia| C
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-6-1" "Abrir 6.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-6-2" "Abrir 6.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-6-3" "Abrir 6.3"
```

<a name="cpp-6-1"></a>
### 6.1. Semántica de valor, copia y movimiento

Copiar construye un objeto nuevo con un estado equivalente e independiente según el contrato del tipo. Mover permite transferir recursos desde un objeto que ya no necesita conservar su estado anterior; el objeto origen sigue existiendo y debe permanecer válido, aunque su valor concreto puede quedar sin especificar por el tipo. No debe asumirse que mover siempre evita todo trabajo ni que todos los tipos poseen recursos.

Un tipo que posee un archivo no puede copiar sin decidir qué significaría duplicarlo. En muchos casos la copia se prohíbe y el movimiento transfiere la propiedad. En cambio, copiar un `std::vector` produce otra secuencia de elementos. Distinguir valor lógico de recurso físico aclara la elección.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Razonar qué significa copiar o mover un registro simple y un manejador exclusivo de archivo. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Usar el contenido anterior de un objeto movido sin contrato que lo garantice. | Reinicializarlo o limitarse a operaciones admitidas sobre su estado válido. |

#### 💡 Resumen

Copiar construye un objeto nuevo con un estado equivalente e independiente según el contrato del tipo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.2. RAII y funciones especiales](Cpp-Objetos#cpp-6-2) | RAII organiza la transferencia de recursos al mover objetos. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Orientaciones de diseño, propiedad y recursos usadas para semántica de valor, copia y movimiento. |

<a name="cpp-6-2"></a>
### 6.2. RAII y funciones especiales

RAII vincula adquisición y liberación con la vida de un objeto. Si un constructor deja establecido un recurso, el destructor puede liberarlo al terminar el ámbito, incluso cuando una excepción interrumpe la ruta normal. Las funciones especiales —constructores, asignaciones y destructor— definen cómo se crea, copia, mueve y destruye el tipo; sus decisiones deben ser coherentes con la propiedad.

La regla práctica es preferir miembros de biblioteca que ya gestionan recursos, como `std::vector` y flujos, y dejar que el compilador genere las operaciones apropiadas cuando pueda. Solo se escribe gestión manual si el recurso o el contrato lo exige. Una limpieza manual al final de cada rama es fácil de omitir.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Seguir una apertura de archivo que sale por éxito y otra que sale por excepción: señalar cuándo se destruye el gestor. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Liberar el recurso solo en la ruta de éxito. | Colocar la propiedad en un objeto cuya destrucción cubra todas las salidas del ámbito. |

#### 💡 Resumen

RAII vincula adquisición y liberación con la vida de un objeto.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.3. Excepciones, contratos y comportamiento indefinido](Cpp-Proyectos#cpp-8-3) | Las excepciones obligan a conservar invariantes en rutas de error. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Orientaciones de diseño, propiedad y recursos usadas para raii y funciones especiales. |

<a name="cpp-6-3"></a>
### 6.3. Punteros inteligentes y seguridad ante errores

`std::unique_ptr` expresa propiedad exclusiva y se mueve para transferirla; `std::shared_ptr` cuenta propietarios y sirve cuando la vida compartida es una necesidad real; `std::weak_ptr` observa un objeto compartido sin prolongar su vida. El puntero inteligente no reemplaza por sí mismo el diseño de propiedad. Un ciclo de `shared_ptr` puede impedir la destrucción de los objetos.

Una operación segura ante errores mantiene las invariantes del programa si falla. Antes de modificar varios campos, se pregunta qué quedará si una reserva o construcción lanza una excepción. Crear primero el estado nuevo y confirmar después puede ofrecer una garantía más fuerte que modificar parcialmente y tratar de deshacer. El nivel de garantía debe indicarse cuando importa.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Dibujar un propietario único de archivo y una observación temporal; luego razonar sobre un ciclo entre dos propietarios compartidos. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Usar `shared_ptr` para evitar decidir quién posee el recurso. | Elegir propiedad exclusiva por defecto y compartir solo con un contrato claro. |

#### 💡 Resumen

`std::unique_ptr` expresa propiedad exclusiva y se mueve para transferirla; `std::shared_ptr` cuenta propietarios y sirve cuando la vida compartida es una necesidad real; `std::weak_ptr` observa un objeto compartido sin prolongar su vida.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.3. Excepciones, contratos y comportamiento indefinido](Cpp-Proyectos#cpp-8-3) | Las excepciones y el comportamiento indefinido requieren tratamientos distintos. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Orientaciones de diseño, propiedad y recursos usadas para punteros inteligentes y seguridad ante errores. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: gestor RAII de archivo con copia prohibida o definida y movimiento observable; ruta de error controlada. Imagen: línea temporal de construcción, transferencia y destrucción. Vídeo: seguimiento de una salida normal y otra con error. Estos materiales aún no existen y se acordarán antes de implementarlos.

<a name="cpp-7"></a>
## 7. Biblioteca estándar y programación genérica

¿Cómo reutilizar operaciones sobre datos de distintos tipos sin duplicar algoritmos?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["7.1. Contenedores, iteradores y algoritmos"]
    B["7.2. Lambdas y ranges"]
    C["7.3. Templates, deducción y concepts"]
    A -->|ofrece rangos| B
    A -->|exige requisitos| C
    B -->|acepta callable genérico| C
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-7-1" "Abrir 7.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-7-2" "Abrir 7.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Objetos#cpp-7-3" "Abrir 7.3"
```

<a name="cpp-7-1"></a>
### 7.1. Contenedores, iteradores y algoritmos

Un contenedor organiza elementos y define operaciones e invalidaciones; un iterador identifica posiciones de un recorrido; un algoritmo expresa una operación sobre un rango. Separar estos papeles permite aplicar una misma búsqueda o transformación a estructuras compatibles. La elección de contenedor afecta acceso, inserción y estabilidad de referencias, por lo que precede a microoptimizar un bucle.

Un par de iteradores delimita normalmente un rango semiaabierto: el inicio está incluido y el final marca la posición posterior al último elemento. La biblioteca ofrece algoritmos como búsqueda, ordenación y acumulación, pero sus requisitos importan: `std::sort` necesita iteradores de acceso aleatorio y modifica el rango.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Elegir contenedor y algoritmo para ordenar puntuaciones y calcular una suma sin perder el original si debe conservarse. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Suponer que todo algoritmo acepta cualquier contenedor. | Consultar requisitos de iteradores y efectos del algoritmo antes de aplicarlo. |

#### 💡 Resumen

Un contenedor organiza elementos y define operaciones e invalidaciones; un iterador identifica posiciones de un recorrido; un algoritmo expresa una operación sobre un rango.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.2. Arrays, vector, array y span](Cpp-Objetos#cpp-4-2) | La validez de iteradores depende de las operaciones del contenedor. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan contenedores, iteradores y algoritmos. |

<a name="cpp-7-2"></a>
### 7.2. Lambdas y ranges

Una lambda crea un objeto invocable que puede recibir parámetros y capturar estado. Capturar por referencia vincula su validez a la vida del objeto referido; guardar la lambda más tiempo puede dejar una referencia colgante. Capturar por valor copia un estado inicial que puede diferir del que después tenga el objeto original. La elección debe corresponder al contrato de uso.

La biblioteca de ranges permite describir operaciones y vistas con una sintaxis más cercana a «filtrar» o «transformar». Una vista puede evaluar de forma perezosa y normalmente no posee los elementos; por eso la vida del rango subyacente sigue siendo relevante. La claridad no elimina la necesidad de razonar sobre efectos y coste.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Describir una lambda que filtre notas aprobadas y comparar captura por valor y por referencia. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Devolver una vista que depende de una colección local ya destruida. | Mantener la colección viva durante el uso o devolver un contenedor propietario. |

#### 💡 Resumen

Una lambda crea un objeto invocable que puede recibir parámetros y capturar estado.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.3. Tiempo de vida, propiedad e invalidación](Cpp-Objetos#cpp-4-3) | Las vistas y capturas no deben sobrevivir a los objetos que observan. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan lambdas y ranges. |

<a name="cpp-7-3"></a>
### 7.3. Templates, deducción y concepts

Un template describe una familia de funciones o tipos que se concreta al usarla con argumentos adecuados. La deducción permite inferirlos en muchas llamadas, pero no garantiza que cualquier operación dentro del cuerpo sea válida. Los `concepts` expresan restricciones sobre tipos y pueden acercar el diagnóstico al contrato de la función. Una restricción como «se puede sumar y comparar» debe reflejar la operación real, no ser un nombre decorativo.

La programación genérica funciona mejor cuando una función necesita pocas capacidades y las documenta. Acoplarla a un contenedor concreto reduce reutilización; hacerla excesivamente abstracta dificulta leer y depurar. En el ejemplo de filtrado y resumen, se separará qué datos se recorren, qué criterio se aplica y qué resultado se entrega.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Diseñar el contrato de una función genérica de resumen y proponer un tipo que debe aceptarse y otro que debe rechazarse. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Interpretar un error de instanciación como fallo del compilador. | Revisar qué operación exige la plantilla y si la restricción la expresa. |

#### 💡 Resumen

Un template describe una familia de funciones o tipos que se concreta al usarla con argumentos adecuados.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [9.2. CMake y dependencias](Cpp-Proyectos#cpp-9-2) | CMake expresa los requisitos de compilación de las plantillas usadas. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan templates, deducción y concepts. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: filtrado y resumen genérico con iteradores, algoritmos y un `concept` útil. Imagen: contenedor → iterador → algoritmo → callable. Vídeo: comparación con un bucle manual y análisis de legibilidad. Estos materiales aún no existen y se acordarán antes de implementarlos.

## 🧭 Navegación

- ⬅️ [C++ — Fundamentos, tipos y funciones](Cpp)
- 📑 [Índice maestro de C++](Cpp#indice-maestro-del-tema)
- ➡️ [C++ — Organización, herramientas y aplicaciones](Cpp-Proyectos)
- 🏠 [Inicio de Programación](Home)
