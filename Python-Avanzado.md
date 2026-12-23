# 🐍 Python — Tipos, protocolos y metaprogramación

⬅️ [Objetos e iteración](Python-Objetos) · ➡️ [Concurrencia e intérprete](Python-Ejecucion)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Avanzado |
| Apartados | 11–13 de 16 |
| Resultado | Diseñar abstracciones con tipos y protocolos y comprender cómo se construyen objetos de clase |

## 🧭 Antes de leer

Continúa desde [Python — Objetos, clases e iteración](Python-Objetos). Se presupone conocer funciones, clases, métodos especiales, herencia e iteradores.

## 📑 Índice de esta hoja

- [11. Funciones avanzadas y sistema de tipos](#py-11)

  - [11.1. Funciones como objetos y decoradores](#py-11-1)

  - [11.2. Anotaciones y evaluación de tipos](#py-11-2)

  - [11.3. Genéricos, protocolos y tipado estructural](#py-11-3)

- [12. Gestores de contexto y protocolos avanzados](#py-12)

  - [12.1. Gestores síncronos y `with`](#py-12-1)

  - [12.2. Gestores asíncronos y `async with`](#py-12-2)

  - [12.3. Descriptores y control de atributos](#py-12-3)

- [13. Metaprogramación y construcción de clases](#py-13)

  - [13.1. Decoradores de clases y fábricas](#py-13-1)

  - [13.2. Metaclases y creación de tipos](#py-13-2)

  - [13.3. Reflexión e introspección](#py-13-3)

<a name="py-11"></a>
## 11. Funciones avanzadas y sistema de tipos

Las funciones y anotaciones permiten construir contratos expresivos. Python conserva tipado dinámico, mientras que analizadores externos pueden usar las anotaciones para detectar incompatibilidades antes de ejecutar.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["11.1 Funciones y decoradores"] --> B["11.2 Anotaciones"] --> C["11.3 Genéricos y protocolos"]
    A --> C
    click A "#py-11-1" "Abrir 11.1"
    click B "#py-11-2" "Abrir 11.2"
    click C "#py-11-3" "Abrir 11.3"
```

<a name="py-11-1"></a>
### 11.1. Funciones como objetos y decoradores

Las funciones son objetos de primera clase: se pueden almacenar, pasar como argumento y devolver. Una closure combina una función con acceso a nombres de un ámbito envolvente. Un decorador es una transformación aplicada al objeto función o clase al definirlo; la forma `@decorador` equivale conceptualmente a enlazar el nombre al resultado de llamar al decorador con el objeto recién creado. Puede añadir comportamiento, pero también cambia identidad, introspección y firma aparente si no preserva metadatos.

`functools.wraps` copia metadatos y establece `__wrapped__` para que herramientas de introspección puedan seguir la función original. Los decoradores con parámetros suelen ser fábricas: reciben configuración y devuelven un decorador. El orden de varios decoradores importa porque se aplican de abajo hacia arriba. Hay que documentar cuándo se ejecutan y evitar esconder efectos importantes en una sintaxis decorativa.

**TODO — Ejemplo integrado:** envolver una función con medición de llamadas, usar `functools.wraps` y comparar el nombre/firma observados con y sin preservar metadatos.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Escribir un decorador y olvidar devolver el wrapper. | Revisar el contrato del objeto que el decorador sustituye. |
| Asumir que el orden de decoradores es intercambiable. | Seguir la composición desde el decorador más cercano a `def` hacia afuera. |

#### 💡 Resumen

Un decorador transforma un objeto al definirlo; preservar metadatos mantiene mejor su identidad observable.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [5.3. Ámbito, cierres y recursión](Python-Funciones#py-5-3) | Las fábricas de decoradores suelen capturar configuración en closures. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: definiciones de funciones](https://docs.python.org/3.15/reference/compound_stmts.html#function-definitions) | Evaluación de decoradores y funciones. |
| [functools.wraps](https://docs.python.org/3.15/library/functools.html#functools.wraps) | Preservación de metadatos de la función decorada. |

<a name="py-11-2"></a>
### 11.2. Anotaciones y evaluación de tipos

Una anotación asocia una expresión con un parámetro, retorno o variable. Se usa convencionalmente como pista de tipo, pero Python no impone automáticamente que los valores de ejecución la cumplan. Un type checker puede analizarla estáticamente; un validador en tiempo de ejecución es un mecanismo aparte. `Any` reduce comprobaciones estáticas y debe reservarse para fronteras donde realmente se desconoce el tipo.

Desde Python 3.14, las anotaciones se evalúan de forma perezosa por defecto: el intérprete conserva información para evaluarlas cuando se consultan. Esto permite referencias adelantadas, pero afecta a herramientas que inspeccionan anotaciones y a la diferencia entre obtener formas textuales y valores evaluados. Los alias `type` y parámetros genéricos también tienen reglas de ámbitos de anotación. Al escribir material actual se debe fijar la versión y verificar APIs de introspección (`annotationlib`, `typing.get_type_hints`) correspondientes.

```python
# Una anotación documenta una expectativa; no valida el argumento por sí sola.
def duplicar(texto: str) -> str:
    return texto * 2
```

**TODO — Ejemplo integrado:** comparar una llamada correcta y otra incorrecta al mismo objeto función; mostrar que la segunda puede ejecutarse aunque un analizador estático la marque, y consultar anotaciones en Python 3.14+.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar `x: int` como conversión o validación automática. | Explicar que es metadato convencional; validar explícitamente si se necesita garantía de ejecución. |
| Evaluar anotaciones a ciegas durante importación. | Considerar su evaluación diferida y usar la API de introspección indicada para la versión. |

#### 💡 Resumen

Las anotaciones describen; herramientas externas pueden analizarlas, pero el lenguaje no las convierte automáticamente en validación.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.3. Configuración, pruebas y distribución](Python-Funciones#py-7-3) | El type checker es una herramienta que se configura aparte del runtime. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: anotaciones](https://docs.python.org/3.15/reference/compound_stmts.html#annotations) | Papel semántico y evaluación perezosa, disponible desde Python 3.14. |
| [typing — soporte para type hints](https://docs.python.org/3.15/library/typing.html) | Tipos y constructos de anotación. |

<a name="py-11-3"></a>
### 11.3. Genéricos, protocolos y tipado estructural

Un genérico describe una operación o clase parametrizada por uno o varios tipos. La sintaxis de parámetros de tipo incorporada en Python 3.12 permite escribir parámetros genéricos directamente en una definición; `TypeVar` sigue siendo relevante para formas compatibles y APIs existentes. Los límites y restricciones expresan qué tipos acepta una abstracción y qué relaciones se mantienen entre entradas y salida.

`Protocol` representa tipado estructural: un objeto puede satisfacer el contrato por ofrecer operaciones compatibles, sin heredar explícitamente de una base. Los checkers estáticos usan la firma del protocolo; `@runtime_checkable` permite una comprobación limitada de presencia de atributos, no valida de forma completa firmas ni semántica. Los genéricos, `TypeVar`, `ParamSpec`, `Self`, `TypedDict` y uniones expresan situaciones distintas; no se usan como decoración. Los tipos genéricos no hacen que Python se ejecute con comprobación estática automática.

**TODO — Ejemplo integrado:** definir una función genérica que consuma un protocolo de lectura y comprobar un tipo que cumple estructuralmente sin heredar de `Protocol`.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar `isinstance` con un protocolo no marcado como runtime-checkable o asumir que esa prueba verifica tipos de retorno. | Limitar el uso runtime a la comprobación superficial documentada y usar un checker estático para las firmas. |

#### 💡 Resumen

Los genéricos expresan relaciones de tipos; los protocolos permiten describir capacidades por estructura.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [8.2. Métodos especiales y protocolos](Python-Objetos#py-8-2) | Los protocolos estáticos reflejan capacidades observables en objetos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [typing.Protocol](https://docs.python.org/3.15/library/typing.html#typing.Protocol) | Protocolos y subtipado estructural estático. |
| [Referencia: expresiones y parámetros de tipo](https://docs.python.org/3.15/reference/compound_stmts.html) | Sintaxis genérica de Python moderno. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** composición de función y decoradores con metadatos y tipos; separará objeto decorado, wrapper y anotaciones. **TODO — Código:** función genérica que satisface un protocolo más pruebas estáticas; demostrará qué se comprueba antes y durante la ejecución.

<a name="py-12"></a>
## 12. Gestores de contexto y protocolos avanzados

Los gestores de contexto definen qué ocurre al entrar y salir de un bloque. Los descriptores amplían el protocolo de acceso a atributos que subyace a propiedades y métodos.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["12.1 with"] --> B["12.2 async with"]
    A --> C["12.3 Descriptores"]
    click A "#py-12-1" "Abrir 12.1"
    click B "#py-12-2" "Abrir 12.2"
    click C "#py-12-3" "Abrir 12.3"
```

<a name="py-12-1"></a>
### 12.1. Gestores síncronos y `with`

Una sentencia `with` evalúa un gestor, entra en él y garantiza la llamada de salida al abandonar el bloque, incluso si se eleva una excepción. El protocolo síncrono usa `__enter__` y `__exit__`. El valor que devuelve `__enter__` se enlaza al nombre después de `as`. `__exit__` puede suprimir una excepción si devuelve verdad, por lo que hacerlo sin una razón clara puede ocultar un fallo.

El patrón es apropiado para archivos, bloqueos y recursos que necesiten adquirir/liberar estado en pareja. La biblioteca `contextlib` permite crear gestores con generadores (`@contextmanager`) y componerlos. Un gestor no hace que toda operación dentro del bloque sea transaccional; garantiza el protocolo de salida, no la reversión de efectos arbitrarios.

**TODO — Ejemplo integrado:** implementar un gestor que registre entrada/salida en los caminos normal y excepcional; comparar con el administrador de un archivo.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar `__exit__` para suprimir cualquier excepción. | Retornar falso salvo que la interfaz documente exactamente qué excepción se consume. |

#### 💡 Resumen

`with` delimita un recurso mediante entrada y salida garantizada del gestor.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.3. Archivos y gestores de contexto](Python-Funciones#py-6-3) | Aplica el protocolo al manejo de archivos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: `with`](https://docs.python.org/3.15/reference/compound_stmts.html#the-with-statement) | Orden de evaluación y llamadas del protocolo. |
| [contextlib](https://docs.python.org/3.15/library/contextlib.html) | Gestores definidos con generadores y utilidades de composición. |

<a name="py-12-2"></a>
### 12.2. Gestores asíncronos y `async with`

`async with` aplica el protocolo asíncrono `__aenter__` y `__aexit__`, cuyas operaciones son esperables. El bloque solo tiene sentido dentro de un contexto asíncrono capaz de esperarlas, como una corrutina. Permite mantener el mismo patrón de adquisición y liberación para recursos cuya apertura o cierre incluye espera no bloqueante.

La salida asíncrona debe seguir ocurriendo al cancelar o fallar una tarea. No se debe ejecutar una llamada síncrona bloqueante dentro del gestor creyendo que el prefijo `async` la vuelve no bloqueante. `contextlib.asynccontextmanager` expresa el patrón con un generador asíncrono y `finally`; una cancelación debe dejar el recurso en estado coherente.

**TODO — Ejemplo integrado:** gestor asíncrono con espera simulada y limpieza garantizada al éxito y a la cancelación; comparar sus métodos con los del gestor síncrono.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar `async with` para una operación que bloquea el thread. | Verificar que la implementación realmente coopera con el event loop. |

#### 💡 Resumen

`async with` espera protocolos de entrada y salida asíncronos dentro de una corrutina.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [14.2. Tareas, cancelación y sincronización](Python-Ejecucion#py-14-2) | La cancelación debe respetar la limpieza de recursos asíncronos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: `async with`](https://docs.python.org/3.15/reference/compound_stmts.html#the-async-with-statement) | Semántica de gestores asíncronos. |
| [contextlib.asynccontextmanager](https://docs.python.org/3.15/library/contextlib.html#contextlib.asynccontextmanager) | Construcción de gestores asíncronos mediante generadores. |

<a name="py-12-3"></a>
### 12.3. Descriptores y control de atributos

Un descriptor es un objeto de clase que define `__get__`, `__set__` o `__delete__`. Al acceder a un atributo, el algoritmo de lookup puede invocar esos métodos en lugar de devolver simplemente el objeto guardado en un diccionario. Un descriptor de datos que define set/delete tiene prioridad distinta a uno no-data; esa diferencia explica por qué una propiedad puede controlar un atributo y por qué los métodos enlazados funcionan.

`property` es un descriptor integrado que ofrece acceso calculado con interfaz de atributo. Los descriptores propios pueden reutilizar validación o almacenamiento en muchos campos, pero añaden indirecta; se justifican si el protocolo compartido realmente simplifica el diseño. `__set_name__` permite que una clase informe al descriptor del nombre con que fue declarado.

**TODO — Ejemplo integrado:** descriptor de validación reutilizable para dos atributos; dibujar el lookup frente a un atributo normal y una propiedad de datos.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Tratar todos los descriptores como si tuvieran igual precedencia. | Distinguir descriptor de datos y no-data y consultar la jerarquía de acceso. |

#### 💡 Resumen

Los descriptores participan en la búsqueda de atributos; `property` es una aplicación común del protocolo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [9.2. Métodos, propiedades y convenciones de acceso](Python-Objetos#py-9-2) | Relaciona properties con la interfaz de una clase. |
| [13.2. Metaclases y creación de tipos](#py-13-2) | La creación de clases llama a `__set_name__` en descriptores definidos en ellas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Modelo de datos: descriptores](https://docs.python.org/3.15/reference/datamodel.html#implementing-descriptors) | Protocolo y precedencia de descriptores. |
| [property](https://docs.python.org/3.15/library/functions.html#property) | Descriptor integrado para atributos administrados. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** secuencia entrada → bloque → salida y lookup descriptor/diccionario; aclarará cuándo se ejecutan los protocolos. **TODO — Código:** gestores síncrono y asíncrono con limpieza, más descriptor validado; mostrará rutas normales y de error.

<a name="py-13"></a>
## 13. Metaprogramación y construcción de clases

La metaprogramación crea o transforma funciones y clases mediante código. Es potente, pero se reserva para necesidades que no se resuelven con funciones, clases o decoradores más sencillos.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["13.1 Fábricas y decoradores"] --> B["13.2 Metaclases"] --> C["13.3 Introspección"]
    A --> C
    click A "#py-13-1" "Abrir 13.1"
    click B "#py-13-2" "Abrir 13.2"
    click C "#py-13-3" "Abrir 13.3"
```

<a name="py-13-1"></a>
### 13.1. Decoradores de clases y fábricas

Una fábrica devuelve una clase o instancia configurada; un decorador de clase recibe el objeto clase que ya se construyó y devuelve otro objeto, que puede ser esa clase, una subclase o un proxy. La decoración de clase no cambia el hecho de que el cuerpo de la clase ya se ejecutó. Registrar tipos o añadir métodos puede automatizar tareas, pero también oculta quién crea qué y afecta a herencia e introspección.

Antes de escribir un decorador de clase, comprueba si una función fábrica, un método de clase, una composición o un decorador de función expresa mejor la intención. Si se reemplaza una clase, hay que mantener atributos esperados (`__name__`, `__module__`, documentación), comportamiento de construcción y relaciones de herencia. Automatización que modifica clases debe estar probada frente a subclases y múltiples usos.

**TODO — Ejemplo integrado:** crear un registro explícito de clases primero y comparar con un decorador que las registra; verificar `isinstance`, nombre y herencia.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Cambiar la clase por un proxy sin conservar semántica de construcción o introspección. | Definir el contrato del reemplazo y probar usos ordinarios de la clase. |

#### 💡 Resumen

Un decorador de clase transforma el objeto clase ya construido; una fábrica controla la creación de objetos o tipos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.1. Funciones como objetos y decoradores](#py-11-1) | Comparte el mecanismo de decoración, aplicado a clases. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: definiciones de clase](https://docs.python.org/3.15/reference/compound_stmts.html#class-definitions) | Evaluación del cuerpo y decoradores de clase. |

<a name="py-13-2"></a>
### 13.2. Metaclases y creación de tipos

Las clases también son objetos; normalmente son instancias de `type`. Al ejecutar una definición de clase, Python resuelve bases, elige una metaclase, prepara un namespace, ejecuta el cuerpo y construye el objeto clase. Una metaclase personaliza esa construcción, por ejemplo validando nombres o generando atributos. `__prepare__` puede proporcionar el namespace usado durante el cuerpo y `__new__` crea el objeto clase. El orden de estos pasos es relevante para frameworks y herramientas de modelado.

Las metaclases pueden entrar en conflicto cuando bases distintas requieren metaclases incompatibles. Muchas tareas atribuidas a una metaclase se resuelven con decoradores, `__init_subclass__` o descriptores de forma más local. Una metaclase cambia la maquinaria de definición y hace que el modelo mental sea menos directo, así que debe utilizarse cuando la regla afecta realmente a la construcción de familias de tipos.

**TODO — Ejemplo integrado:** metaclase que verifica un atributo de clase requerido; contrastar la misma regla con `__init_subclass__` y decidir qué alcance es más claro.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar una metaclase para registrar una sola clase cuando basta un decorador. | Elegir el mecanismo de menor alcance que aplique la regla necesaria. |

#### 💡 Resumen

Una metaclase personaliza cómo se construye una clase; sus efectos se producen al ejecutar la definición.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [12.3. Descriptores y control de atributos](#py-12-3) | El proceso de creación de clase también notifica descriptores. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Modelo de datos: metaclases](https://docs.python.org/3.15/reference/datamodel.html#metaclasses) | Selección y secuencia de construcción de clases. |
| [Referencia: definiciones de clase](https://docs.python.org/3.15/reference/compound_stmts.html#class-definitions) | Sintaxis y evaluación del cuerpo de clase. |

<a name="py-13-3"></a>
### 13.3. Reflexión e introspección

La introspección examina objetos durante la ejecución. `type`, `isinstance`, `getattr`, `vars` e `inspect` permiten consultar tipos, atributos, firmas y metadatos, mientras que `setattr` o `exec` pueden modificar o crear cosas dinámicamente. La reflexión hace posibles herramientas y sistemas extensibles, pero puede esconder referencias y errores hasta el runtime. Antes de usar una cadena como nombre de atributo, conviene considerar si un mapping o una interfaz explícita sería más segura.

Las firmas inspeccionadas no siempre cuentan toda la verdad: wrappers y funciones nativas pueden tener información parcial. `inspect.signature` consulta `__signature__` y `__wrapped__` según corresponda. La introspección no debe tratar datos no confiables como código ejecutable; `eval` y `exec` ejecutan código y no constituyen una forma segura de procesar entradas arbitrarias.

**TODO — Ejemplo integrado:** inspeccionar una función normal, una decorada con `wraps` y un callable; comparar `signature`, `vars` y `getattr` sin ejecutar texto externo.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar `eval` como parser general de datos o como mecanismo seguro para entradas externas. | Utilizar un formato de datos y parser apropiado; `eval` ejecuta expresiones Python. |

#### 💡 Resumen

La introspección consulta estructura en tiempo de ejecución; la reflexión dinámica requiere controlar sus efectos y límites.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.1. Funciones como objetos y decoradores](#py-11-1) | La introspección de wrappers depende de preservar metadatos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [inspect](https://docs.python.org/3.15/library/inspect.html) | Inspección de objetos, funciones y firmas. |
| [Funciones incorporadas: eval y exec](https://docs.python.org/3.15/library/functions.html#eval) | Semántica de ejecución dinámica. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** fases de definición de una clase y relación entre clase, metaclase y descriptor. **TODO — Código:** aplicar un registro con decorador, reemplazarlo por validación de metaclase y comparar introspección. Su objetivo será reconocer cuándo la metaprogramación añade complejidad.

---

## 🧭 Navegación

- ⬅️ [Objetos e iteración](Python-Objetos)
- ➡️ [Concurrencia e intérprete](Python-Ejecucion)
- 🏠 [Home](Home)
