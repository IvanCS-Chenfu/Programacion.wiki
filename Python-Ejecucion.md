# 🐍 Python — Concurrencia, intérprete y Trabajo Final

⬅️ [Abstracciones avanzadas](Python-Avanzado)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Avanzado / integrador |
| Apartados | 14–16 de 16 |
| Resultado | Elegir un modelo de ejecución, razonar sobre rendimiento y completar un paquete mantenible |

## 🧭 Antes de leer

Continúa desde [Python — Tipos, protocolos y metaprogramación](Python-Avanzado). Las secciones de threads y procesos enlazan con [procesos en Linux](Linux-Sistema#apartado-5) cuando sea útil observar su ejecución en el sistema.

## 📑 Índice de esta hoja

- [14. Concurrencia y asincronía](#py-14)

  - [14.1. Corrutinas y `async`/`await`](#py-14-1)

  - [14.2. Tareas, cancelación y sincronización](#py-14-2)

  - [14.3. Threads, procesos e intérpretes](#py-14-3)

- [15. Intérprete, rendimiento y evolución del lenguaje](#py-15)

  - [15.1. Bytecode y ejecución](#py-15-1)

  - [15.2. Memoria y recolección](#py-15-2)

  - [15.3. Versiones y compatibilidad](#py-15-3)

- [16. Trabajo Final](#py-16)

  - [16.1. Diseño y responsabilidades](#py-16-1)

  - [16.2. Abstracciones, errores y asincronía](#py-16-2)

  - [16.3. Entorno, pruebas y revisión](#py-16-3)

<a name="py-14"></a>
## 14. Concurrencia y asincronía

La concurrencia permite organizar tareas solapadas, pero no es sinónimo de paralelismo. Este apartado separa corrutinas, threads, procesos e intérpretes para escoger un modelo según la tarea y la implementación.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["14.1 Corrutinas"] --> B["14.2 Tareas y cancelación"]
    B --> C["14.3 Threads, procesos e intérpretes"]
    A --> C
    click A "#py-14-1" "Abrir 14.1"
    click B "#py-14-2" "Abrir 14.2"
    click C "#py-14-3" "Abrir 14.3"
```

<a name="py-14-1"></a>
### 14.1. Corrutinas y `async`/`await`

`async def` define una función de corrutina; llamarla produce un objeto corrutina, no ejecuta su cuerpo hasta que un event loop la impulsa. `await` suspende la corrutina actual mientras espera un awaitable y cede la oportunidad de avanzar a otras tareas del mismo loop. `asyncio` implementa un event loop y primitivas para programación asíncrona de una sola hebra. La asincronía sirve cuando las operaciones ceden durante esperas; una operación síncrona bloqueante dentro de la corrutina bloquea el loop entero.

No se debe añadir `async` a una función solo para que parezca moderna. Una llamada a una corrutina que no se espera ni se agenda no hace el trabajo y puede dejar una advertencia. Las bibliotecas síncronas y asíncronas tienen contratos diferentes; una API async no vuelve automáticamente asíncrono el código que llama.

**TODO — Ejemplo integrado:** dos corrutinas con esperas simuladas y una llamada bloqueante deliberada; registrar el orden y explicar por qué esa llamada detiene el event loop.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Llamar a una corrutina y descartar el objeto devuelto. | Esperarla con `await` o programarla en el event loop según el ciclo de vida requerido. |
| Suponer que `async` acelera cálculo CPU-bound. | Distinguir espera cooperativa de ejecución paralela. |

#### 💡 Resumen

Las corrutinas suspenden cooperativamente en puntos `await`; necesitan un event loop para avanzar.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [10.3. Generadores y evaluación perezosa](Python-Objetos#py-10-3) | Ambos mecanismos pueden suspender ejecución, pero sus protocolos y propósitos difieren. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: corrutinas](https://docs.python.org/3.15/reference/compound_stmts.html#coroutine-function-definition) | Definición y llamada de funciones de corrutina. |
| [asyncio — documentación oficial](https://docs.python.org/3.15/library/asyncio.html) | Event loops, corrutinas, tareas y sincronización. |

<a name="py-14-2"></a>
### 14.2. Tareas, cancelación y sincronización

Una `Task` agenda una corrutina en el loop y guarda su progreso; `gather` y `TaskGroup` permiten coordinar conjuntos de tareas con reglas de resultado y fallo. La cancelación solicita que se eleve `CancelledError` en un punto de suspensión; por eso una corrutina debe dejar recursos coherentes en `finally` y no tragarse la cancelación sin propósito. Los timeouts también se expresan mediante cancelación y deben tratarse como parte del contrato.

`asyncio.Lock`, `Event`, `Condition` y `Semaphore` sincronizan tareas cooperativas del mismo loop; no son sustitutos directos de primitivas de thread. Las tareas comparten el estado del proceso, por lo que operaciones compuestas pueden intercalarse al ceder. La seguridad depende de identificar dónde hay `await` y qué invariantes deben permanecer juntas.

**TODO — Ejemplo integrado:** grupo de tareas donde una falla, se cancelan sus hermanas y un gestor async libera el recurso; mostrar qué excepciones quedan visibles al salir del grupo.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Capturar y suprimir `CancelledError` como una excepción ordinaria. | Propagarla tras limpieza salvo que la API documente otra política. |
| Compartir un `asyncio.Lock` entre threads distintos. | Usar sincronización compatible con el dominio; los locks de asyncio coordinan tareas del loop. |

#### 💡 Resumen

Las tareas organizan corrutinas; cancelación y sincronización forman parte de su ciclo de vida y contrato.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [12.2. Gestores asíncronos y `async with`](Python-Avanzado#py-12-2) | La limpieza asíncrona debe sobrevivir a cancelación y errores. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [asyncio: tareas](https://docs.python.org/3.15/library/asyncio-task.html) | Task, TaskGroup, cancelación y timeouts. |
| [asyncio: sincronización](https://docs.python.org/3.15/library/asyncio-sync.html) | Primitivas cooperativas del event loop. |

<a name="py-14-3"></a>
### 14.3. Threads, procesos e intérpretes

Un thread comparte memoria con otros threads del proceso. Un proceso separado tiene su propio espacio de memoria y requiere comunicación o serialización para compartir resultados. `concurrent.futures` ofrece la interfaz `Executor` con `ThreadPoolExecutor`, `ProcessPoolExecutor` e `InterpreterPoolExecutor`; la elección depende del coste del trabajo, aislamiento y compatibilidad. Un `Future` no es lo mismo que una `asyncio.Future`.

En CPython tradicional, el GIL condiciona la ejecución de bytecode de Python en threads; desde Python 3.13 hay builds free-threaded opcionales que pueden ejecutarlos en paralelo, pero la compatibilidad de extensiones y el comportamiento concreto deben comprobarse. Python 3.15 mantiene mejoras en la disponibilidad de builds y ABI free-threaded. No se debe generalizar el GIL a todas las implementaciones ni asumir que quitarlo hace automáticamente más rápido un programa. La sincronización de estado compartido sigue siendo necesaria.

**TODO — Ejemplo integrado:** comparar trabajo de espera y CPU con thread, proceso e intérprete cuando estén disponibles; comprobar igualdad de resultado y medir arranque, transferencia y ejecución por separado.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Afirmar que los threads de Python nunca ejecutan en paralelo. | Precisar implementación, build con/sin GIL, extensiones y carga medida. |
| Elegir procesos solo por «tener varios núcleos». | Medir coste de serialización, arranque, intercambio y tamaño del trabajo. |

#### 💡 Resumen

Threads comparten memoria; procesos e intérpretes ofrecen otros límites. Paralelismo y rendimiento dependen de la implementación y la carga.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Linux: procesos, trabajos y señales](Linux-Sistema#subapartado-5-1) | Permite relacionar procesos Python con procesos visibles en el sistema. |
| [15.3. Versiones y compatibilidad](#py-15-3) | Los builds free-threaded y sus APIs dependen de versión e implementación. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [concurrent.futures](https://docs.python.org/3.15/library/concurrent.futures.html) | Executors basados en threads, procesos e intérpretes. |
| [Soporte de free threading](https://docs.python.org/3.15/howto/free-threading-python.html) | Build de CPython con GIL desactivado y consideraciones. |
| [FAQ: biblioteca y GIL](https://docs.python.org/3.15/faq/library.html) | Distinción del build free-threaded y condiciones actuales. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** ciclo de tareas del event loop frente a workers en threads/procesos; mostrará dónde puede ocurrir solapamiento o paralelismo. **TODO — Código:** misma carga limitada comparada con varias estrategias, resultados idénticos y medidas repetidas. **TODO — Vídeo:** inspección de la secuencia de tareas y cancelación en una ejecución controlada.

<a name="py-15"></a>
## 15. Intérprete, rendimiento y evolución del lenguaje

El comportamiento observable puede estar definido por Python o depender de CPython y de la plataforma. Medir y etiquetar esa diferencia evita convertir una observación local en regla universal.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["15.1 Fuente y bytecode"] --> B["15.2 Memoria"] --> C["15.3 Versiones"]
    A --> C
    click A "#py-15-1" "Abrir 15.1"
    click B "#py-15-2" "Abrir 15.2"
    click C "#py-15-3" "Abrir 15.3"
```

<a name="py-15-1"></a>
### 15.1. Bytecode y ejecución

En CPython, el código fuente se analiza, compila a bytecode y se ejecuta en una máquina virtual; el bytecode puede almacenarse en `__pycache__` para acelerar cargas posteriores cuando sea válido. El formato de bytecode es un detalle de implementación y puede cambiar entre versiones. El módulo `dis` permite inspeccionar instrucciones para estudiar o depurar, pero no constituye una interfaz portable para optimizar un programa basándose en opcodes concretos.

Otras implementaciones de Python pueden ejecutar el lenguaje con técnicas distintas, como interpretación, compilación JIT o combinaciones. El contrato portable es la semántica del lenguaje documentada; las APIs y observaciones de CPython se etiquetan como tales. La ejecución dinámica, imports y anotaciones también tienen efectos de inicio que pueden afectar a la arquitectura del programa.

**TODO — Ejemplo integrado:** inspeccionar una función con `dis` en una versión fijada y comparar dos implementaciones equivalentes; explicar qué se puede inferir y qué no es portable.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Optimizar según una instrucción concreta de bytecode y esperar estabilidad entre versiones. | Medir el programa y tratar `dis` como herramienta de inspección de implementación. |

#### 💡 Resumen

El bytecode ayuda a estudiar CPython, pero no forma parte del contrato portable del lenguaje.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.1. Programa, intérprete y ejecución](Python#py-1-1) | Introduce las fases generales de ejecución. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [dis — desmontador de bytecode](https://docs.python.org/3.15/library/dis.html) | Inspección de bytecode de CPython. |
| [Tutorial: modelo de ejecución](https://docs.python.org/3.15/tutorial/interpreter.html) | Ejecución de programas Python. |

<a name="py-15-2"></a>
### 15.2. Memoria y recolección

El lenguaje define comportamiento de objetos y referencias, pero no obliga a todas sus implementaciones a usar la misma estrategia de gestión de memoria. CPython usa principalmente conteo de referencias y un recolector para ciclos; liberar una referencia puede liberar un objeto cuando ya no hay referencias contadas, aunque no se debe usar ese detalle como sustituto de cierre explícito de archivos, sockets u otros recursos externos. El destructor `__del__` puede tener orden y temporización delicados.

`gc` expone controles e información sobre el recolector cíclico de CPython; `tracemalloc` ayuda a rastrear asignaciones. Son herramientas para investigar, no promesas de que una cantidad de memoria o un instante de liberación será igual en otra implementación. Recursos externos se administran determinísticamente con gestores de contexto o métodos explícitos de cierre.

**TODO — Ejemplo integrado:** observar un ciclo de referencias y usar `gc`/`tracemalloc` en una demostración pequeña; separar memoria Python de cierre de recurso externo mediante `with`.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confiar en `__del__` para cerrar recursos en un momento exacto. | Usar `with` o un método `close` y tratar la recolección como mecanismo de memoria. |

#### 💡 Resumen

La estrategia de memoria depende de la implementación; los recursos externos requieren cierre explícito y predecible.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [12.1. Gestores síncronos y `with`](Python-Avanzado#py-12-1) | El gestor ofrece una salida determinista para recursos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Modelo de datos: objetos](https://docs.python.org/3.15/reference/datamodel.html#objects-values-and-types) | Distinción entre objetos y detalles de implementación. |
| [gc](https://docs.python.org/3.15/library/gc.html) | Recolector cíclico de CPython. |
| [tracemalloc](https://docs.python.org/3.15/library/tracemalloc.html) | Seguimiento de asignaciones. |

<a name="py-15-3"></a>
### 15.3. Versiones y compatibilidad

Las versiones añaden, modifican y retiran sintaxis, APIs y comportamientos. El curso toma como referencia Python 3.15, estable desde octubre de 2026 según la documentación oficial consultada al preparar esta versión, pero cada ejemplo debe declarar su versión mínima y verificar la disponibilidad en el entorno del lector. Python 3.15 incorpora, entre otros cambios, lazy imports, el builtin `frozendict`, el builtin `sentinel`, UTF-8 como encoding por defecto y desempaquetado en comprensiones; cada característica se explicará solo cuando sea pedagógicamente pertinente.

Una distribución de Linux puede traer una versión diferente y mantenerla para herramientas del sistema. `requires-python` y los metadatos de proyecto expresan compatibilidad de distribución, mientras que `python -m` y `sys.version_info` ayudan a comprobar el intérprete activo. No se debe mezclar «versión más nueva» con «mejor opción»: compatibilidad de dependencias, soporte del proveedor y requisitos del proyecto también importan.

**TODO — Ejemplo integrado:** ejecutar una característica versionada bajo el intérprete acordado, mostrar una detección de versión clara y documentar una alternativa compatible o un límite explícito.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar una característica nueva sin declarar el mínimo de Python. | Añadir compatibilidad documentada y verificar la versión del intérprete. |
| Confundir el Python de la distribución con la versión estable más reciente. | Identificar el ejecutable y revisar el soporte del entorno antes de instalar otra versión. |

#### 💡 Resumen

La versión de Python forma parte del contrato del proyecto; las novedades deben etiquetarse y verificarse.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.1. Intérpretes y versiones](Python-Funciones#py-7-1) | Enseña a identificar el intérprete que ejecuta un programa. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Novedades de Python 3.15](https://docs.python.org/3.15/whatsnew/3.15.html) | Novedades y compatibilidad de Python 3.15. |
| [Calendario de versiones](https://devguide.python.org/versions/) | Ciclo de vida y soporte de versiones. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** recorrido fuente → bytecode en CPython → evaluación y ubicación de diferencias entre implementaciones. **TODO — Código:** medición repetida y rastreo de asignaciones, con observaciones etiquetadas por versión e implementación.

<a name="py-16"></a>
## 16. Trabajo Final

El Trabajo Final integra el lenguaje y sus herramientas sin introducir un dominio externo. La meta es producir un paquete Python mantenible que otros puedan comprender, probar y ejecutar desde un entorno reproducible.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["16.1 Diseño"] --> B["16.2 Abstracciones y ejecución"] --> C["16.3 Entorno y revisión"]
    A --> C
    click A "#py-16-1" "Abrir 16.1"
    click B "#py-16-2" "Abrir 16.2"
    click C "#py-16-3" "Abrir 16.3"
```

### Objetivo y límites

Diseñar una biblioteca y una pequeña interfaz de ejecución para un problema abstracto definido al desarrollar los recursos. El tema no elige un campo como IA, web o datos. El lector deberá tomar decisiones de estructura, tipos, protocolos y errores, justificar cuándo conviene una ejecución asíncrona y ofrecer un camino secuencial correcto. El trabajo no exige que cada mecanismo avanzado aparezca: debe justificar las abstracciones que sí utiliza y evitar complejidad decorativa.

<a name="py-16-1"></a>
### 16.1. Diseño y responsabilidades

Separar el paquete en módulos por responsabilidades y definir una interfaz pública documentada. Elegir entre funciones y clases a partir del estado y las invariantes. Las colecciones y tipos deberían representar claramente los datos; un protocolo se introduce cuando permite sustituir implementaciones con sentido. Los imports deben ser seguros y el punto de entrada no debe ejecutar la aplicación como efecto lateral durante una importación ordinaria.

**TODO — Entregable teórico:** diagrama de módulos y contrato público; servirá para revisar dependencias y responsabilidades antes del código.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Crear capas o clases sin responsabilidad distinta. | Justificar cada módulo y abstracción por un límite o contrato observable. |

#### 💡 Resumen

El diseño define límites del paquete, API e invariantes antes de integrar herramientas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.2. Paquetes y estructura](Python-Funciones#py-6-2) | Presenta la organización que utilizará el proyecto. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: módulos y paquetes](https://docs.python.org/3.15/tutorial/modules.html) | Organización e importación de módulos. |
| [typing — protocolos](https://docs.python.org/3.15/library/typing.html#typing.Protocol) | Contratos estructurales para interfaces. |

<a name="py-16-2"></a>
### 16.2. Abstracciones, errores y asincronía

Implementar comportamiento normal y entradas inválidas con excepciones que expresen el problema, preservando causas cuando se traduce un error. Añadir anotaciones donde ayuden a comunicar contratos y comprobarlos con un analizador estático. Incorporar una ruta asíncrona solo si hay operaciones esperables que se beneficien del solapamiento; si el trabajo es CPU-bound, explicar por qué el event loop no lo paraleliza por sí solo.

**TODO — Entregable práctico:** variante secuencial y asíncrona con pruebas de resultados y cancelación; enseñará a comparar contratos y comprobar que la asincronía no altera el resultado.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Añadir concurrencia sin una razón medible o necesaria. | Justificarla por espera, throughput o paralelismo disponible y compararla con la ruta simple. |

#### 💡 Resumen

Las abstracciones y la concurrencia se justifican por contratos y necesidades observables, no por novedad.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [14.1. Corrutinas y `async`/`await`](#py-14-1) | Define el modelo asíncrono que puede usar el proyecto. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [asyncio — documentación oficial](https://docs.python.org/3.15/library/asyncio.html) | Contratos de corrutinas y tareas. |
| [unittest](https://docs.python.org/3.15/library/unittest.html) | Verificación de resultados y casos de error. |

<a name="py-16-3"></a>
### 16.3. Entorno, pruebas y revisión

El paquete debe declarar requisitos y metadatos, recrearse en un entorno limpio y ejecutar sus pruebas con un comando reproducible. Revisar una instalación editable frente a un artefacto construido ayuda a descubrir dependencias accidentales del directorio de trabajo. Registrar versión de Python y herramientas hace que los resultados puedan interpretarse y repetirse.

La entrega explica límites conocidos: versiones admitidas, implementación asumida si la hay, comportamiento dependiente de plataforma y mediciones. La revisión debe confirmar que los imports no producen efectos inesperados, que los recursos se cierran y que los TODOs acordados de la fase práctica se han resuelto antes de declarar el tema terminado.

**TODO — Entregable práctico:** proyecto, tests y guía de recreación de entorno; verificar instalación desde el artefacto y ejecución desde otra carpeta.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Probar solo desde el checkout donde se escribió el paquete. | Construir e instalar en un entorno nuevo y ejecutar desde otro directorio. |

#### 💡 Resumen

Una entrega reproducible declara su entorno, incluye pruebas y explica compatibilidad y límites.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.3. Configuración, pruebas y distribución](Python-Funciones#py-7-3) | Describe las herramientas necesarias para esta comprobación final. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Packaging Python Projects — PyPA](https://packaging.python.org/en/latest/tutorials/packaging-projects/) | Construcción e instalación de paquetes. |
| [unittest](https://docs.python.org/3.15/library/unittest.html) | Ejecución de pruebas automatizadas. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Código:** paquete completo, configuración, pruebas y rutas secuencial/asíncrona justificadas; integrará el lenguaje y permitirá reconstruir el entorno. **TODO — Diagrama:** módulos, contratos y flujo de ejecución. **TODO — Vídeo:** creación del entorno, pruebas, depuración e instalación desde un artefacto.

---

## 🧭 Navegación

- ⬅️ [Abstracciones avanzadas](Python-Avanzado)
- 🏠 [Home](Home)
