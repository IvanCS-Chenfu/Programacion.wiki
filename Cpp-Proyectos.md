# 💻 C++ — Organización, herramientas y aplicaciones

> Primera versión teórica del tema. Los códigos completos, imágenes y vídeos descritos como TODO se producirán tras la revisión del texto.

⬅️ [Hoja anterior: C++ — Objetos, diseño y biblioteca estándar](Cpp-Objetos)
➡️ [Hoja siguiente: C++ — Concurrencia, OpenMP y GPU](Cpp-Paralelismo)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Apartados | 8–10 de 14 |
| Base editorial | C++20; soporte concreto de compilador y biblioteca por comprobar al crear los ejemplos |
| Entorno previsto | Ubuntu 24.04 o compatible; GPU opcional y condicionada a verificación |

## 🧭 Antes de leer

Continúa desde [C++ — Objetos, diseño y biblioteca estándar](Cpp-Objetos). El [índice maestro](Cpp#indice-maestro-del-tema) permite volver a cualquier apartado. El recorrido de [Linux](Linux) sigue siendo el entorno de trabajo.

## 📑 Índice de esta hoja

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

<a name="cpp-8"></a>
## 8. Organización de programas y modelo del lenguaje

¿Cómo se reparte un programa entre archivos y cómo se reconocen los fallos de traducción y ejecución?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["8.1. Declaraciones, definiciones y unidades de traducción"]
    B["8.2. Preprocesador, linkage y módulos"]
    C["8.3. Excepciones, contratos y comportamiento indefinido"]
    A -->|se organiza mediante| B
    A -->|puede fallar al enlazar| C
    B -->|delimita diagnóstico| C
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos#cpp-8-1" "Abrir 8.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos#cpp-8-2" "Abrir 8.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos#cpp-8-3" "Abrir 8.3"
```

<a name="cpp-8-1"></a>
### 8.1. Declaraciones, definiciones y unidades de traducción

Una declaración informa de la existencia y el tipo de una entidad; una definición aporta aquello que permite usarla completamente según su clase. Al incluir cabeceras, cada fuente se preprocesa y forma una unidad de traducción. El enlazador debe resolver las referencias entre unidades. Una cabecera compartida puede declarar una función, mientras una fuente contiene su definición; duplicar definiciones no permitidas en varias unidades incumple la regla de una definición.

No toda definición repetida se trata igual: funciones `inline`, templates y otras entidades tienen reglas específicas. En la primera estructura del proyecto basta con distinguir interfaz pública, implementación y programa principal, manteniendo los archivos coherentes. El error de «símbolo no definido» se investiga buscando la declaración usada y la definición que faltó en la construcción.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Trazar tres archivos: cabecera con declaración, fuente con definición y `main` con la llamada. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Poner la misma función ordinaria definida en una cabecera incluida por varias fuentes. | Separar declaración de definición o usar correctamente mecanismos con reglas de múltiples unidades. |

#### 💡 Resumen

Una declaración informa de la existencia y el tipo de una entidad; una definición aporta aquello que permite usarla completamente según su clase.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [1.2. Fuente, traducción y enlace](Cpp#cpp-1-2) | La primera construcción mostró qué aporta cada fase de traducción. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan declaraciones, definiciones y unidades de traducción. |

<a name="cpp-8-2"></a>
### 8.2. Preprocesador, linkage y módulos

`#include` incorpora texto antes de compilar; las guardas de inclusión o `#pragma once` evitan inclusiones múltiples dentro de una unidad, pero no convierten automáticamente una definición en apta para varias unidades. El linkage determina si un nombre puede referirse a la misma entidad entre unidades. Un error de enlace puede provenir de una fuente omitida, un nombre distinto o una firma que no coincide.

Los módulos de C++ buscan expresar interfaces e importaciones sin depender del modelo textual de cabeceras, pero el soporte y la integración de herramientas deben verificarse por versión y plataforma. La primera versión usará cabeceras y fuentes convencionales como base; los módulos se presentan como otra opción de organización, no como sustitución automática de todos los componentes.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Comparar qué ve el preprocesador al incluir una cabecera dos veces y por qué aún importa el enlace. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Creer que una guarda de inclusión resuelve un símbolo duplicado entre fuentes. | Distinguir una unidad de traducción de la colección completa de objetos enlazados. |

#### 💡 Resumen

`#include` incorpora texto antes de compilar; las guardas de inclusión o `#pragma once` evitan inclusiones múltiples dentro de una unidad, pero no convierten automáticamente una definición en apta para varias unidades.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [9.2. CMake y dependencias](Cpp-Proyectos#cpp-9-2) | Los targets permiten organizar varias fuentes y bibliotecas. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan preprocesador, linkage y módulos. |

<a name="cpp-8-3"></a>
### 8.3. Excepciones, contratos y comportamiento indefinido

Hay fallos que el compilador debe diagnosticar, situaciones de ejecución recuperables y operaciones para las que el estándar no impone requisitos. Una excepción comunica que una operación no pudo cumplir su contrato y permite separar detección y tratamiento; no reemplaza la validación normal de toda entrada. Las precondiciones y postcondiciones describen qué espera y garantiza una función, aunque su comprobación concreta depende del diseño y las herramientas disponibles.

Acceder fuera de los límites válidos o usar un objeto cuya vida terminó puede producir comportamiento indefinido. Que una ejecución no falle no demuestra corrección. Se diseñan pruebas de rutas normales y de error, y se emplean herramientas para detectar clases de defectos; ninguna herramienta prueba por sí sola la ausencia de todos ellos.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Clasificar un error de tipo, una excepción por archivo ausente y un acceso inválido a memoria. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Interpretar una ejecución sin cierre inesperado como prueba de ausencia de comportamiento indefinido. | Revisar las precondiciones y usar pruebas y herramientas como evidencia parcial. |

#### 💡 Resumen

Hay fallos que el compilador debe diagnosticar, situaciones de ejecución recuperables y operaciones para las que el estándar no impone requisitos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [9.3. Warnings, depurador, sanitizers y pruebas](Cpp-Proyectos#cpp-9-3) | Las pruebas y herramientas buscan fallos de ejecución concretos. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan excepciones, contratos y comportamiento indefinido. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: programa de varias fuentes con fallo de definición controlado y excepción tratada. Imagen: unidades de traducción, símbolos y enlace. Vídeo: diagnóstico guiado desde el error hasta el archivo responsable. Estos materiales aún no existen y se acordarán antes de implementarlos.

<a name="cpp-9"></a>
## 9. Proyectos, construcción, depuración y pruebas

¿Cómo reproducir una construcción y obtener evidencia de que un programa funciona?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["9.1. Estructura del proyecto y opciones de compilación"]
    B["9.2. CMake y dependencias"]
    C["9.3. Warnings, depurador, sanitizers y pruebas"]
    A -->|se declara en targets| B
    B -->|ejecuta pruebas| C
    C -. "orienta cambios" .-> A
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos#cpp-9-1" "Abrir 9.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos#cpp-9-2" "Abrir 9.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos#cpp-9-3" "Abrir 9.3"
```

<a name="cpp-9-1"></a>
### 9.1. Estructura del proyecto y opciones de compilación

Un proyecto separa fuentes, cabeceras, pruebas y artefactos generados para que cada archivo tenga una función clara. La construcción debe declarar el dialecto de C++ requerido y tratar los diagnósticos como información sobre riesgos concretos. `-std=c++20` selecciona el dialecto en GCC; las opciones de warnings ayudan a detectar conversiones, usos sospechosos u omisiones, pero activar una opción no garantiza código correcto.

Durante depuración conviene conservar símbolos que permitan relacionar el ejecutable con el código fuente. En una entrega se distingue configuración de depuración de configuración optimizada: la optimización puede modificar cómo se observa una variable en GDB. La compilación y el enlace deben usar opciones compatibles, especialmente al introducir bibliotecas o instrumentación.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Planear un árbol pequeño con biblioteca de cálculo, ejecutable y pruebas; identificar dónde se escribe y dónde se genera. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Guardar artefactos generados junto a las fuentes y confundirlos con el código mantenido. | Construir fuera del árbol de fuentes y declarar explícitamente el estándar y los targets. |

#### 💡 Resumen

Un proyecto separa fuentes, cabeceras, pruebas y artefactos generados para que cada archivo tenga una función clara.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [9.2. CMake y dependencias](Cpp-Proyectos#cpp-9-2) | CMake declara el estándar y opciones que necesita cada target. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Manual de GCC: dialecto C++](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html) | Opciones de dialecto y soporte del compilador relevantes para estructura del proyecto y opciones de compilación. |

<a name="cpp-9-2"></a>
### 9.2. CMake y dependencias

CMake describe targets y relaciones entre ellos; al configurar genera el sistema de construcción apropiado para el entorno. Un ejecutable que usa una biblioteca debe enlazarla como dependencia, y las cabeceras deben exponerse con la visibilidad adecuada. Pensar en targets evita propagar globalmente rutas y opciones que solo pertenecen a una parte del proyecto.

Una dependencia externa añade versión, forma de obtención y compatibilidad que deben documentarse. Antes de integrarla se comprueba si resuelve una necesidad real y cómo se reproduce la construcción en otra máquina. La versión de CMake y del compilador disponibles en Ubuntu 24.04 se verificará al escribir el proyecto práctico, pues las capacidades concretas pueden cambiar.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Dibujar ejecutable → biblioteca de cálculo → dependencia externa opcional y asignar cada opción a su target. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Añadir rutas globales hasta que el proyecto compile sin saber qué target las necesita. | Expresar dependencias y requisitos en el target que los utiliza. |

#### 💡 Resumen

CMake describe targets y relaciones entre ellos; al configurar genera el sistema de construcción apropiado para el entorno.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [10.1. C++20 con criterio de compatibilidad](Cpp-Proyectos#cpp-10-1) | La integración de bibliotecas externas exige dependencias reproducibles. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Tutorial oficial de CMake](https://cmake.org/cmake/help/latest/guide/tutorial/) | Targets y construcción reproducible en cmake y dependencias. |

<a name="cpp-9-3"></a>
### 9.3. Warnings, depurador, sanitizers y pruebas

Una prueba comprueba un comportamiento con entradas y resultados esperados; puede pasar aunque existan otros defectos. CTest integra ejecución de pruebas definidas en CMake. GDB permite detenerse en un punto, inspeccionar variables y recorrer llamadas para contrastar una hipótesis. Los warnings señalan posibles problemas durante la traducción; AddressSanitizer, UndefinedBehaviorSanitizer y ThreadSanitizer instrumentan ejecuciones para detectar determinadas clases de fallos, con disponibilidad y limitaciones de herramienta.

La secuencia de diagnóstico empieza por reproducir el fallo y conservar una entrada mínima. Después se separa lo esperado de lo observado, se localiza el primer estado incorrecto y se añade una prueba que prevenga la regresión. Un informe de sanitizer es una pista técnica que debe interpretarse, no un parche automático.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Diseñar una prueba para una media vacía y otra para valores normales; señalar qué vería GDB al fallar. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Considerar «pruebas verdes» como demostración de corrección universal. | Revisar cobertura de casos y combinar pruebas con inspección y herramientas. |

#### 💡 Resumen

Una prueba comprueba un comportamiento con entradas y resultados esperados; puede pasar aunque existan otros defectos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.2. Datos compartidos, mutex y comunicación](Cpp-Paralelismo#cpp-11-2) | La sincronización introduce fallos que precisan pruebas especializadas. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [CMake: Testing and CTest](https://cmake.org/cmake/help/latest/guide/tutorial/Testing%20and%20CTest.html) | Definición y ejecución de pruebas relacionadas con warnings, depurador, sanitizers y pruebas. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: proyecto CMake con prueba que reproduce un defecto, corrección y nueva ejecución. Imagen: configuración → construcción → prueba → depuración. Vídeo: ciclo de fallo y corrección en Ubuntu 24.04. Estos materiales aún no existen y se acordarán antes de implementarlos.

<a name="cpp-10"></a>
## 10. Características avanzadas y aplicaciones

¿Qué herramientas del lenguaje y del ecosistema conviene adoptar cuando el programa ya tiene estructura?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["10.1. C++20 con criterio de compatibilidad"]
    B["10.2. Bibliotecas externas y rendimiento"]
    A -->|condiciona integración| B
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos#cpp-10-1" "Abrir 10.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos#cpp-10-2" "Abrir 10.2"
```

<a name="cpp-10-1"></a>
### 10.1. C++20 con criterio de compatibilidad

C++20 incorpora, entre otras piezas usadas en esta ruta, `std::span`, ranges, `concepts` y `std::jthread`. Cada una responde a un problema diferente: vistas de datos contiguos, composición de operaciones sobre rangos, restricciones de templates y gestión de la vida de threads. Es incorrecto tratar «compila con C++20» como garantía de que una implementación soporta toda la biblioteca: versión del compilador, biblioteca estándar y plataforma cuentan.

Antes de usar una característica en un ejercicio se comprueba la herramienta concreta y, cuando proceda, una prueba de compilación pequeña. `constexpr` y deducción de tipos pueden mejorar expresividad, pero su uso debe dejar claros el contrato y los costes. Una característica nueva no vuelve automáticamente mejor una solución que ya era simple y correcta.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Elegir entre una vista `span` y una copia `vector` según si la función debe conservar los datos. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Confundir soporte del lenguaje con soporte completo de la biblioteca. | Registrar compilador, biblioteca y resultado de una prueba mínima para la característica. |

#### 💡 Resumen

C++20 incorpora, entre otras piezas usadas en esta ruta, `std::span`, ranges, `concepts` y `std::jthread`.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [7.2. Lambdas y ranges](Cpp-Objetos#cpp-7-2) | Ranges y otras piezas de C++20 requieren soporte comprobado. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Manual de GCC: dialecto C++](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html) | Opciones de dialecto y soporte del compilador relevantes para c++20 con criterio de compatibilidad. |

<a name="cpp-10-2"></a>
### 10.2. Bibliotecas externas y rendimiento

Una biblioteca externa introduce una dependencia técnica y de mantenimiento. La decisión exige comprobar licencia, interfaz, versión, soporte y forma de reproducir la construcción; la fase práctica elegirá una biblioteca pequeña solo si aporta una función necesaria. Integrarla en CMake no debe ocultar qué target la usa. Si el componente es sustituible, una interfaz estrecha reduce el coste de cambio.

Rendimiento significa medir una magnitud definida bajo condiciones comparables. Una ejecución aislada mezcla calentamiento, carga del sistema y variación de entrada. Primero se verifica que dos implementaciones producen resultados equivalentes dentro del criterio del problema; después se registran tamaño de datos, configuración de construcción, número de repeticiones y dispersión. Un cambio más rápido en un caso puede ser más lento en otro.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Diseñar una comparación de dos maneras de resumir datos con misma entrada, salida y configuración. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Elegir la implementación por una sola medición sin verificar resultados. | Repetir medidas y publicar condiciones y variación observada. |

#### 💡 Resumen

Una biblioteca externa introduce una dependencia técnica y de mantenimiento.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [12.3. Coste, corrección y medición](Cpp-Paralelismo#cpp-12-3) | Las mismas reglas de medición se aplican a las rutas paralelas. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Tutorial oficial de CMake](https://cmake.org/cmake/help/latest/guide/tutorial/) | Targets y construcción reproducible en bibliotecas externas y rendimiento. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: ampliación del proyecto con una dependencia pequeña justificada y una medición repetible. Imagen: dependencias y puntos de medida. Vídeo: comparación bajo las mismas entradas con interpretación de variación. Estos materiales aún no existen y se acordarán antes de implementarlos.

## 🧭 Navegación

- ⬅️ [C++ — Objetos, diseño y biblioteca estándar](Cpp-Objetos)
- 📑 [Índice maestro de C++](Cpp#indice-maestro-del-tema)
- ➡️ [C++ — Concurrencia, OpenMP y GPU](Cpp-Paralelismo)
- 🏠 [Inicio de Programación](Home)
