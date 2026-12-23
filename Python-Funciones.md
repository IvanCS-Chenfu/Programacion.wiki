# 🐍 Python — Funciones, módulos y entorno

⬅️ [Fundamentos, valores y control](Python) · ➡️ [Objetos e iteración](Python-Objetos)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Inicial → intermedio |
| Apartados | 5–7 de 16 |
| Resultado | Descomponer código, reutilizar módulos y preparar un entorno reproducible |

## 🧭 Antes de leer

Continúa desde [Python — Fundamentos, valores y control](Python). Para terminal, archivos y variables de entorno, consulta [Linux](Linux). Los comandos concretos dependen del sistema y del ejecutable instalado.

## 📑 Índice de esta hoja

- [5. Funciones y organización del código](#py-5)

  - [5.1. Definición, llamada y retorno](#py-5-1)

  - [5.2. Parámetros, argumentos y desempaquetado](#py-5-2)

  - [5.3. Ámbito, cierres y recursión](#py-5-3)

- [6. Módulos, paquetes y espacios de nombres](#py-6)

  - [6.1. Importaciones y búsqueda de módulos](#py-6-1)

  - [6.2. Paquetes y estructura](#py-6-2)

  - [6.3. Ejecución e importación](#py-6-3)

- [7. Entornos y herramientas de desarrollo](#py-7)

  - [7.1. Intérpretes y versiones](#py-7-1)

  - [7.2. Entornos virtuales y dependencias](#py-7-2)

  - [7.3. Configuración, pruebas y distribución](#py-7-3)

<a name="py-5"></a>
## 5. Funciones y organización del código

Una función da nombre a una operación y delimita una interfaz de entrada y salida. Sus parámetros y retorno permiten separar responsabilidades y probar piezas de manera independiente.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["5.1 Definir y devolver"] --> B["5.2 Pasar argumentos"] --> C["5.3 Ámbito y cierres"]
    A --> C
    click A "#py-5-1" "Abrir 5.1"
    click B "#py-5-2" "Abrir 5.2"
    click C "#py-5-3" "Abrir 5.3"
```

<a name="py-5-1"></a>
### 5.1. Definición, llamada y retorno

`def` crea un objeto función y enlaza su nombre. Al llamar la función se evalúan argumentos, se crea un marco de ejecución local y se ejecuta el cuerpo. `return` termina esa llamada y proporciona un resultado; sin `return`, el resultado es `None`. Una función puede devolver una tupla, que a menudo se desempaqueta en varios nombres, aunque una estructura con nombres puede expresar mejor el significado.

La llamada ejecuta el cuerpo; definirlo no. Las funciones son objetos y pueden asignarse a nombres, pasarse a otras funciones o devolverse. Una función debe tener una responsabilidad comprensible y comunicar resultados mediante su retorno cuando otro código necesite usarlos; imprimir desde dentro acopla cálculo y presentación.

**TODO — Ejemplo integrado:** separar validación y cálculo en funciones y comprobar sus retornos sin depender de `print`; mostrar qué pasa cuando una función no usa `return`.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Esperar que una función devuelva el valor que imprimió. | Añadir y usar un `return` explícito cuando el llamador necesite el resultado. |

#### 💡 Resumen

Definir una función crea un objeto; llamarla ejecuta su cuerpo y `return` comunica el resultado.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.1. Funciones como objetos y decoradores](Python-Avanzado#py-11-1) | Profundiza en funciones tratadas como valores. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: definición de funciones](https://docs.python.org/3.15/tutorial/controlflow.html#defining-functions) | Definición, llamada, retorno y parámetros. |

<a name="py-5-2"></a>
### 5.2. Parámetros, argumentos y desempaquetado

Los parámetros nombran las entradas formales de la función; los argumentos son los valores o expresiones aportados en la llamada. Python admite argumentos posicionales, argumentos por palabra clave, parámetros con valores por omisión y formas variádicas `*args` y `**kwargs`. La firma define qué combinaciones acepta una llamada. Los parámetros posicionales-only y keyword-only pueden documentar una interfaz más precisa.

Los valores por omisión se evalúan una sola vez cuando se ejecuta la definición. Por ello, un valor mutable como `[]` se comparte entre llamadas si se usa directamente como valor por omisión. Es preferible usar `None` como centinela y crear el objeto nuevo dentro del cuerpo. El desempaquetado de iterables y mappings facilita distribuir argumentos, pero el número y nombres deben encajar con la firma.

**TODO — Ejemplo integrado:** comparar llamadas posicionales y por nombre, usar parámetros keyword-only y demostrar el estado persistente accidental de una lista por omisión antes de corregirlo con `None`.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar un objeto mutable como valor por omisión esperando que se cree en cada llamada. | Usar un centinela y crear el mutable dentro de la función. |

#### 💡 Resumen

La firma controla cómo se pasan argumentos; los valores por omisión mutables se comparten entre llamadas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [3.2. Listas y tuplas](Python#py-3-2) | La mutabilidad de listas explica el riesgo de usarlas como defaults. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: argumentos](https://docs.python.org/3.15/tutorial/controlflow.html#more-on-defining-functions) | Clases de parámetros, argumentos y valores por omisión. |
| [Referencia: definiciones de funciones](https://docs.python.org/3.15/reference/compound_stmts.html#function-definitions) | Gramática y evaluación de una definición. |

<a name="py-5-3"></a>
### 5.3. Ámbito, cierres y recursión

Un ámbito determina dónde se resuelve un nombre. La regla LEGB describe la búsqueda habitual desde ámbito local, envolvente, global del módulo y builtins. Una asignación dentro de una función crea por defecto un nombre local; `global` y `nonlocal` modifican esa regla y suelen ser menos claros que devolver un resultado o mantener estado en un objeto. Las funciones anidadas pueden cerrar sobre nombres de un ámbito envolvente; el cierre conserva acceso a esas vinculaciones, no una copia congelada de todos sus valores.

La recursión resuelve un problema mediante llamadas a la misma función y necesita un caso base. En Python cada llamada consume pila; el intérprete limita la profundidad para evitar crecimiento sin control, por lo que un bucle suele ser mejor para recorridos largos. Una closure que capture variables de un bucle puede observar su valor final al ejecutarse más tarde si no se captura de otra manera.

**TODO — Ejemplo integrado:** trazar la búsqueda de nombres y el caso base de una función recursiva; contrastar una closure que observa un nombre mutable con una captura temprana explícita.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Creer que `nonlocal` declara una variable nueva en la función actual. | Usarlo solo cuando ya existe una vinculación en un ámbito envolvente de función. |

#### 💡 Resumen

Los nombres se resuelven por ámbitos; los cierres acceden a vinculaciones envolventes y la recursión requiere un caso base.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [13.1. Decoradores de clases y fábricas](Python-Avanzado#py-13-1) | Las fábricas suelen usar cierres para recordar configuración. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Referencia: resolución de nombres](https://docs.python.org/3.15/reference/executionmodel.html#resolution-of-names) | Ámbitos y resolución de nombres. |
| [Tutorial: herramientas funcionales](https://docs.python.org/3.15/tutorial/controlflow.html#lambda-expressions) | Funciones anidadas, cierres y expresiones lambda. |

<a name="py-6"></a>
## 6. Módulos, paquetes y espacios de nombres

Los módulos separan definiciones y ofrecen espacios de nombres. Los paquetes agrupan módulos relacionados y permiten que los nombres crezcan sin colisiones.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["6.1 Importar módulos"] --> B["6.2 Paquetes"] --> C["6.3 Ejecutar o importar"]
    A --> C
    click A "#py-6-1" "Abrir 6.1"
    click B "#py-6-2" "Abrir 6.2"
    click C "#py-6-3" "Abrir 6.3"
```

<a name="py-6-1"></a>
### 6.1. Importaciones y búsqueda de módulos

Un módulo corresponde normalmente a un archivo Python y su nombre se usa en importaciones. `import modulo` enlaza el nombre del módulo; `from modulo import nombre` enlaza un nombre dentro del ámbito actual. La primera forma deja visible el origen de una definición y reduce colisiones. Las importaciones ejecutan el código de nivel superior del módulo cuando se carga por primera vez; las importaciones posteriores suelen reutilizar el objeto almacenado en `sys.modules`.

El sistema de importación busca módulos mediante `sys.path`, que depende del modo de ejecución, instalación, entorno y configuración. Un archivo local llamado igual que un módulo estándar o externo puede ocultarlo. No conviene usar `from modulo import *`: dificulta saber de dónde salió cada nombre y qué se sobrescribió.

**TODO — Ejemplo integrado:** crear dos módulos con nombres distintos, importar una función de ambas formas y comprobar qué ruta se resolvió; mostrar una colisión de nombres sin depender de módulos externos.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Diagnosticar cualquier `ModuleNotFoundError` como paquete ausente. | Comprobar el nombre, `sys.path`, intérprete activo y posibles archivos locales que oculten módulos. |

#### 💡 Resumen

Los módulos crean espacios de nombres y la importación puede ejecutar código de nivel superior.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.1. Intérpretes y versiones](#py-7-1) | El intérprete y el entorno influyen en las rutas de búsqueda. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: módulos](https://docs.python.org/3.15/tutorial/modules.html) | Importaciones, caché y búsqueda de módulos. |
| [Referencia: sistema de importación](https://docs.python.org/3.15/reference/import.html) | Protocolo de importación y localización. |

<a name="py-6-2"></a>
### 6.2. Paquetes y estructura

Un paquete organiza módulos bajo un nombre cualificado, como `paquete.modulo`. Los paquetes regulares suelen incluir `__init__.py`, aunque Python también admite namespace packages bajo condiciones específicas. `__init__.py` puede exponer una interfaz pública, pero ejecutar demasiado trabajo durante la importación ralentiza el inicio y crea efectos laterales. La organización por módulos debe reflejar límites comprensibles, no una capa por cada función.

Las importaciones relativas empiezan desde el paquete actual y solo tienen sentido cuando el módulo se ejecuta como parte de ese paquete. Las absolutas expresan la ruta desde el nivel superior del proyecto. El archivo principal de un paquete y su instalación son conceptos relacionados, pero no idénticos: el primero ordena código fuente; la distribución se describe mediante herramientas y metadatos de empaquetado.

**TODO — Ejemplo integrado:** organizar tres módulos en un paquete regular, exponer una operación pública y comparar imports absolutos y relativos desde el contexto de paquete.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Ejecutar directamente un módulo que usa imports relativos y esperar contexto de paquete. | Ejecutar el módulo con `-m` desde la raíz adecuada o usar un punto de entrada de paquete. |

#### 💡 Resumen

Los paquetes agrupan módulos; la forma de ejecutarlos determina qué imports relativos son válidos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.3. Configuración, pruebas y distribución](#py-7-3) | Explica cómo describir y construir una distribución instalable. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: paquetes](https://docs.python.org/3.15/tutorial/modules.html#packages) | Namespace y organización de paquetes. |
| [Referencia: paquetes](https://docs.python.org/3.15/reference/import.html#packages) | Paquetes regulares y namespace packages. |

<a name="py-6-3"></a>
### 6.3. Ejecución e importación

Al ejecutar un archivo como programa, Python establece su módulo como `__main__`. Si ese mismo archivo se importa con su nombre normal, puede cargarse bajo otro nombre y ejecutarse de nuevo. Por eso se suele proteger el punto de entrada con `if __name__ == "__main__":`. La protección mantiene definiciones importables sin lanzar el programa principal como efecto lateral.

La opción `python -m paquete.modulo` busca el módulo dentro del sistema de paquetes y lo ejecuta en el contexto de módulo, lo que permite que las importaciones relativas funcionen. En proyectos mayores, una función `main()` separa preparación y lógica de entrada; una futura distribución puede definir scripts de consola mediante metadatos de empaquetado.

**TODO — Ejemplo integrado:** importar un módulo sin ejecutar la demostración y lanzar el mismo código con `-m`; anotar el valor de `__name__` en ambos casos.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Colocar ejecución sustancial en el nivel superior de un módulo importable. | Dejar definiciones arriba y llamar al punto de entrada solo bajo la guarda correspondiente. |

#### 💡 Resumen

`__main__` distingue la ejecución directa; una guarda evita que la importación dispare el punto de entrada.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.3. Configuración, pruebas y distribución](#py-7-3) | Las herramientas de proyecto pueden instalar puntos de entrada. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Tutorial: ejecutar módulos como scripts](https://docs.python.org/3.15/tutorial/modules.html#executing-modules-as-scripts) | Efectos de ejecución e importación y uso de `-m`. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Diagrama:** mapa de paquete, módulos, namespaces e importación; enseñará la búsqueda y el origen de cada nombre. **TODO — Código:** paquete mínimo con ejecución como programa e importación desde una prueba; demostrará la guarda `__main__`.

<a name="py-7"></a>
## 7. Entornos y herramientas de desarrollo

El programa que se ejecuta depende del intérprete seleccionado y de los módulos instalados para ese intérprete. Esta sección cubre cómo identificar esas piezas y mantenerlas separadas por proyecto.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["7.1 Intérprete y versión"] --> B["7.2 Entorno y dependencias"] --> C["7.3 Configuración, pruebas y distribución"]
    click A "#py-7-1" "Abrir 7.1"
    click B "#py-7-2" "Abrir 7.2"
    click C "#py-7-3" "Abrir 7.3"
```

<a name="py-7-1"></a>
### 7.1. Intérpretes y versiones

Una instalación de Python aporta un ejecutable, biblioteca estándar y módulos instalados. Un sistema puede tener varios intérpretes a la vez. `python --version` o `python3 --version` muestra la versión del ejecutable resuelto por el shell; `sys.executable`, `sys.version` y `sys.implementation` permiten consultar desde el propio proceso qué intérprete y qué implementación están activos. El nombre del comando no garantiza cuál se ejecuta: el `PATH` y el entorno activo influyen.

La versión de lenguaje y la versión de CPython son conceptos distintos de la revisión del paquete que el sistema instala. Una característica reciente puede no estar disponible en el Python de la distribución. El curso debe declarar una versión mínima para cada ejemplo, y marcar las construcciones más nuevas. No se debe reemplazar a ciegas el Python administrado por el sistema, pues algunas herramientas del sistema pueden depender de él.

**TODO — Ejemplo integrado:** inspeccionar `sys.executable`, `sys.version` y `sys.implementation` desde terminal y comparar con la ruta encontrada por el shell; registrar incompatibilidad controlada de versión.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Instalar un paquete con un `pip` distinto del Python que ejecutará el programa. | Invocar pip como módulo del intérprete elegido: `python -m pip ...`. |

#### 💡 Resumen

Un equipo puede tener varias instalaciones; hay que verificar el ejecutable y versión que realmente corren.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.1. Programa, intérprete y ejecución](Python#py-1-1) | Presenta el papel del intérprete al ejecutar código. |
| [Linux: variables, PATH y archivos de inicio](Linux-Red-y-Servicios#subapartado-7-3) | El shell determina qué ejecutable se encuentra primero. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Módulo sys](https://docs.python.org/3.15/library/sys.html) | Identificación del intérprete y su implementación. |
| [Novedades de Python 3.15](https://docs.python.org/3.15/whatsnew/3.15.html) | Características que dependen de la versión actual. |

<a name="py-7-2"></a>
### 7.2. Entornos virtuales y dependencias

`venv` crea un entorno virtual sobre una instalación base. Por defecto, su conjunto de paquetes queda aislado de otros entornos y del Python de sistema; la biblioteca estándar procede de la base. Activarlo en una shell ajusta principalmente la resolución de comandos para anteponer el ejecutable del entorno, pero la activación no es imprescindible: también puede invocarse directamente su Python. El directorio suele llamarse `.venv`, se puede borrar y recrear, y no contiene el código del proyecto.

`pip` instala distribuciones desde índices u otras ubicaciones. Una dependencia declarada permite reconstruir un entorno, pero un fichero con versiones exactas y hashes ofrece una reproducción más estricta que una lista de requisitos abiertos. Debe distinguirse un paquete de importación en el código de una distribución instalable. Los paquetes del sistema operativo y los de un entorno virtual pertenecen a capas de gestión distintas; no conviene mezclarlas sin intención.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install paquete
```

**TODO — Ejemplo integrado:** crear un entorno, instalar una dependencia didáctica, inspeccionar `sys.prefix`/`sys.base_prefix`, salir y recrearlo a partir de una declaración de dependencias.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Copiar un `.venv` a otra máquina o controlarlo en Git. | Recrearlo en destino desde la versión de Python y dependencias declaradas. |
| Suponer que activar el entorno es una propiedad intrínseca del proceso. | Comprobar el intérprete por ruta o prefijos; la activación es una comodidad del shell. |

#### 💡 Resumen

Los entornos virtuales separan paquetes de proyecto; las dependencias deben permitir reconstruirlos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.1. Importaciones y búsqueda de módulos](#py-6-1) | `sys.path` y los paquetes instalados determinan qué import se resuelve. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [venv — documentación oficial](https://docs.python.org/3.15/library/venv.html) | Creación, aislamiento, activación y ciclo de vida de entornos. |
| [Guía de PyPA: pip y entornos virtuales](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/) | Instalación de paquetes en un entorno. |
| [Especificación PyPA de entornos virtuales](https://packaging.python.org/en/latest/specifications/virtual-environments/) | Identificación de entornos y prefijos. |

<a name="py-7-3"></a>
### 7.3. Configuración, pruebas y distribución

`pyproject.toml` es el archivo de configuración común para herramientas y metadatos del proyecto. La tabla `[build-system]` declara el backend que construye una distribución; la tabla `[project]` puede declarar nombre, versión, requisitos y otras propiedades estandarizadas. El front-end de construcción coordina el backend; no existe un único backend obligatorio. Se debe distinguir el paquete fuente, la distribución construida y el proceso de publicar esa distribución.

Las pruebas comprueban comportamientos observables y casos límite, por ejemplo con `unittest` de la biblioteca estándar. El depurador permite detenerse y examinar estado; los logs ayudan a reconstruir la ejecución. Formateadores y analizadores estáticos son herramientas auxiliares, no parte de la semántica del lenguaje. Un proyecto debe declarar qué herramientas usa y cómo repetir las comprobaciones desde un entorno limpio.

**TODO — Ejemplo integrado:** preparar una biblioteca local con `pyproject.toml`, ejecutar una prueba automática, construir un artefacto y reinstalarlo en un entorno limpio; se explicará qué archivo controla cada paso.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Confundir el directorio importable con el artefacto de distribución o con lo publicado. | Separar código fuente, metadata/build backend, artefactos y eventual publicación. |
| Tratar anotaciones de tipos como pruebas de ejecución. | Ejecutar pruebas; un checker estático analiza anotaciones, pero el intérprete no valida todo automáticamente. |

#### 💡 Resumen

La configuración describe construcción y metadatos; pruebas y herramientas verifican aspectos distintos del programa.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.2. Anotaciones y evaluación de tipos](Python-Avanzado#py-11-2) | Los analizadores de tipos consumen anotaciones, pero son herramientas externas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Packaging Python Projects — PyPA](https://packaging.python.org/en/latest/tutorials/packaging-projects/) | Estructura, pyproject y construcción de distribuciones. |
| [Packaging Flow — PyPA](https://packaging.python.org/en/latest/flow/) | Roles de front-end, backend y artefactos. |
| [unittest — biblioteca estándar](https://docs.python.org/3.15/library/unittest.html) | Organización y ejecución de pruebas unitarias. |

### 🛠️ Recursos previstos para el apartado

> **TODO — Código:** proyecto aislado y reproducible con dependencia, configuración y prueba mínima; comprobará que el intérprete y los paquetes coinciden. **TODO — Diagrama:** intérprete base, `.venv`, sitio de paquetes, `pyproject.toml` y artefacto. **TODO — Vídeo:** crear, inspeccionar y recrear entorno en Linux con salida verificable.

---

## 🧭 Navegación

- ⬅️ [Fundamentos, valores y control](Python)
- ➡️ [Objetos e iteración](Python-Objetos)
- 🏠 [Home](Home)
