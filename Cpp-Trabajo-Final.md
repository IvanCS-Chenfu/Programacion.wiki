# 💻 C++ — Trabajo Final

> Primera versión teórica del tema. Los códigos completos, imágenes y vídeos descritos como TODO se producirán tras la revisión del texto.

⬅️ [Hoja anterior: C++ — Concurrencia, OpenMP y GPU](Cpp-Paralelismo)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Integrador |
| Apartados | 14–14 de 14 |
| Base editorial | C++20; soporte concreto de compilador y biblioteca por comprobar al crear los ejemplos |
| Entorno previsto | Ubuntu 24.04 o compatible; GPU opcional y condicionada a verificación |

## 🧭 Antes de leer

Continúa desde [C++ — Concurrencia, OpenMP y GPU](Cpp-Paralelismo). El [índice maestro](Cpp#indice-maestro-del-tema) permite volver a cualquier apartado. El recorrido de [Linux](Linux) sigue siendo el entorno de trabajo.

## 📑 Índice de esta hoja

- [14. Trabajo Final](Cpp-Trabajo-Final#cpp-14)

  - [14.1. Producto, entradas y arquitectura](Cpp-Trabajo-Final#cpp-14-1)

  - [14.2. Corrección, construcción y pruebas](Cpp-Trabajo-Final#cpp-14-2)

  - [14.3. Medición y entrega crítica](Cpp-Trabajo-Final#cpp-14-3)

## 🎯 Entregable y criterio de revisión

La entrega prevista es una aplicación de consola con procesamiento secuencial y paralelo, construcción reproducible con CMake, pruebas y memoria de medición. La ruta GPU se incorpora solo si se puede verificar el hardware y la toolchain. En esta versión se fija el planteamiento; la implementación se decidirá en la fase práctica.

<a name="cpp-14"></a>
## 14. Trabajo Final

¿Cómo reunir diseño, construcción, pruebas y paralelismo en una aplicación verificable?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["14.1. Producto, entradas y arquitectura"]
    B["14.2. Corrección, construcción y pruebas"]
    C["14.3. Medición y entrega crítica"]
    A -->|define contratos| B
    B -->|habilita comparación| C
    C -. "retroalimenta diseño" .-> A
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Trabajo-Final#cpp-14-1" "Abrir 14.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Trabajo-Final#cpp-14-2" "Abrir 14.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Trabajo-Final#cpp-14-3" "Abrir 14.3"
```

<a name="cpp-14-1"></a>
### 14.1. Producto, entradas y arquitectura

El proyecto será una aplicación de consola que procese un conjunto de datos definido por el lector, por ejemplo registros numéricos con identificador y medida. Debe aceptar una entrada documentada, rechazar datos mal formados y producir un resumen reproducible. Se separarán lectura y validación, modelo de datos, cálculo y presentación para poder probar el núcleo sin depender de la terminal.

La arquitectura debe mostrar qué componente posee cada colección y qué funciones reciben solo vistas temporales. El cálculo secuencial se termina primero y proporciona una referencia funcional. Una ruta paralela se añade sobre el mismo contrato de salida; la ruta GPU queda condicionada a disponibilidad y verificación del dispositivo. El diseño evita que la elección de hardware cambie el significado del resultado.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Definir formato de tres registros, reglas de validación y resultado esperado sin implementar aún la aplicación. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Diseñar primero el offloading y dejar sin especificar la salida correcta. | Fijar un contrato de entrada y una referencia secuencial antes de paralelizar. |

#### 💡 Resumen

El proyecto será una aplicación de consola que procese un conjunto de datos definido por el lector, por ejemplo registros numéricos con identificador y medida.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [14.2. Corrección, construcción y pruebas](Cpp-Trabajo-Final#cpp-14-2) | Las pruebas validan el contrato del producto diseñado. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Orientaciones de diseño, propiedad y recursos usadas para producto, entradas y arquitectura. |

<a name="cpp-14-2"></a>
### 14.2. Corrección, construcción y pruebas

CMake describirá una biblioteca de procesamiento, un ejecutable y pruebas. Los casos incluirán entrada normal, entrada vacía, dato inválido, límites numéricos y comparación entre rutas secuencial y paralela. Para resultados de coma flotante se fijará una tolerancia acorde con magnitud y precisión; si se necesita igualdad exacta, el diseño de acumulación deberá justificarla.

El entregable recogerá instrucciones de construcción y ejecución, versión de herramientas y resultados de pruebas, sin presentar un caso aislado como prueba general. Un fallo reproducible se investigará con warnings, GDB o sanitizers según su clase. El código práctico y su ejecución se prepararán tras la aceptación editorial de esta primera versión.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Escribir una matriz de casos con entrada, salida esperada y ruta de ejecución que debe cubrirse. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Probar solo la ruta rápida con un conjunto de datos favorable. | Mantener la ruta secuencial como oráculo funcional y cubrir errores de entrada. |

#### 💡 Resumen

CMake describirá una biblioteca de procesamiento, un ejecutable y pruebas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [9.3. Warnings, depurador, sanitizers y pruebas](Cpp-Proyectos#cpp-9-3) | Las herramientas ayudan a investigar fallos de los casos de prueba. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [CMake: Testing and CTest](https://cmake.org/cmake/help/latest/guide/tutorial/Testing%20and%20CTest.html) | Definición y ejecución de pruebas relacionadas con corrección, construcción y pruebas. |

<a name="cpp-14-3"></a>
### 14.3. Medición y entrega crítica

La memoria final incluirá tamaño y procedencia del conjunto de datos, hardware, opciones de construcción, número de threads, región medida, repeticiones y dispersión. Se indicará si el tiempo incluye lectura y transferencias. La aceleración se calculará respecto a la misma tarea secuencial y se explicarán tamaños para los que el paralelismo no compensa.

La entrega mostrará límites conocidos y decisiones pendientes. Si el entorno no permite GPU verificada, no se inventará una medición: se presentarán la ruta CPU, el diseño de offload y la comprobación que quedaría por ejecutar. La evaluación prioriza corrección, trazabilidad y claridad de las decisiones sobre una cifra llamativa.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Preparar una tabla vacía de medidas con columnas para configuración, tamaño, repetición y validación de resultado. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Publicar solo el mejor tiempo de una ejecución. | Mostrar repeticiones, variación y criterios de igualdad con el entorno identificado. |

#### 💡 Resumen

La memoria final incluirá tamaño y procedencia del conjunto de datos, hardware, opciones de construcción, número de threads, región medida, repeticiones y dispersión.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [13.3. Portabilidad, límites y comparación con CPU](Cpp-Paralelismo#cpp-13-3) | Los criterios de medición paralela sustentan la memoria final. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [OpenMP 5.2: modelo de ejecución](https://www.openmp.org/spec-html/5.2/openmpse3.html) | Modelo de host y dispositivo en medición y entrega crítica. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: aplicación completa, CMake y pruebas de equivalencia y errores de entrada. Imagen: arquitectura y flujo de datos. Vídeo: configuración, pruebas, ejecución y análisis de resultados, grabado por el usuario. Estos materiales aún no existen y se acordarán antes de implementarlos.

## 🧭 Navegación

- ⬅️ [C++ — Concurrencia, OpenMP y GPU](Cpp-Paralelismo)
- 📑 [Índice maestro de C++](Cpp#indice-maestro-del-tema)
- 🏠 [Inicio de Programación](Home)
