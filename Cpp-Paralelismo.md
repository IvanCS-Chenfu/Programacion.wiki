# 💻 C++ — Concurrencia, OpenMP y GPU

> Primera versión teórica del tema. Los códigos completos, imágenes y vídeos descritos como TODO se producirán tras la revisión del texto.

⬅️ [Hoja anterior: C++ — Organización, herramientas y aplicaciones](Cpp-Proyectos)
➡️ [Hoja siguiente: C++ — Trabajo Final](Cpp-Trabajo-Final)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Intermedio → avanzado |
| Apartados | 11–13 de 14 |
| Base editorial | C++20; soporte concreto de compilador y biblioteca por comprobar al crear los ejemplos |
| Entorno previsto | Ubuntu 24.04 o compatible; GPU opcional y condicionada a verificación |

## 🧭 Antes de leer

Continúa desde [C++ — Organización, herramientas y aplicaciones](Cpp-Proyectos). El [índice maestro](Cpp#indice-maestro-del-tema) permite volver a cualquier apartado. El recorrido de [Linux](Linux) sigue siendo el entorno de trabajo.

## 📑 Índice de esta hoja

- [11. Concurrencia y multithreading en C++](Cpp-Paralelismo#cpp-11)
  - [11.1. Concurrencia, paralelismo y vida de los threads](Cpp-Paralelismo#cpp-11-1)
  - [11.2. Datos compartidos, mutex y comunicación](Cpp-Paralelismo#cpp-11-2)
  - [11.3. Tareas asíncronas y atomics](Cpp-Paralelismo#cpp-11-3)
- [12. Paralelismo con OpenMP y SIMD](Cpp-Paralelismo#cpp-12)
  - [12.1. Regiones paralelas, bucles y reducciones](Cpp-Paralelismo#cpp-12-1)
  - [12.2. SIMD y relación con multithreading](Cpp-Paralelismo#cpp-12-2)
  - [12.3. Coste, corrección y medición](Cpp-Paralelismo#cpp-12-3)
- [13. Fundamentos de programación de GPU](Cpp-Paralelismo#cpp-13)
  - [13.1. Host, dispositivo y movimiento de datos](Cpp-Paralelismo#cpp-13-1)
  - [13.2. OpenMP target y ejecución efectiva](Cpp-Paralelismo#cpp-13-2)
  - [13.3. Portabilidad, límites y comparación con CPU](Cpp-Paralelismo#cpp-13-3)

<a name="cpp-11"></a>
## 11. Concurrencia y multithreading en C++

¿Cómo coordinar tareas simultáneas sin introducir accesos conflictivos a datos?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["11.1. Concurrencia, paralelismo y vida de los threads"]
    B["11.2. Datos compartidos, mutex y comunicación"]
    C["11.3. Tareas asíncronas y atomics"]
    A -->|comparte datos| B
    B -->|condiciona| C
    C -. "requiere vida controlada" .-> A
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-11-1" "Abrir 11.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-11-2" "Abrir 11.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-11-3" "Abrir 11.3"
```

<a name="cpp-11-1"></a>
### 11.1. Concurrencia, paralelismo y vida de los threads

Concurrencia describe tareas que progresan solapadas en el tiempo; paralelismo indica trabajo ejecutado simultáneamente en recursos distintos. Crear un thread no asegura aceleración ni un orden fijo. `std::thread` representa un hilo que debe terminarse o separarse antes de destruir un objeto aún asociable; `std::jthread` facilita la unión al destruirse y puede colaborar con una petición de parada. El contrato de vida de los objetos usados por un worker debe cubrir toda su ejecución.

Una aplicación de tareas necesita decidir quién produce trabajo, cuándo deja de producirlo y cómo saben los workers que pueden salir. Si un thread observa referencias a objetos locales, la función que los contiene no puede terminar mientras sigan en uso. La terminación limpia es parte del diseño, no un detalle posterior.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Dibujar productor, dos workers y el punto en que cada objeto compartido puede destruirse. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Suponer que el orden de mensajes de dos threads será siempre el mismo. | Comprobar propiedades de resultado y sincronización, no una intercalación concreta. |

#### 💡 Resumen

Concurrencia describe tareas que progresan solapadas en el tiempo; paralelismo indica trabajo ejecutado simultáneamente en recursos distintos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.2. Datos compartidos, mutex y comunicación](Cpp-Paralelismo#cpp-11-2) | El tiempo de vida de los datos compartidos se coordina entre threads. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador WG21 N4861 (C++20)](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4861.pdf) | Reglas del lenguaje y la biblioteca que sustentan concurrencia, paralelismo y vida de los threads. |

<a name="cpp-11-2"></a>
### 11.2. Datos compartidos, mutex y comunicación

Una carrera de datos aparece cuando acciones potencialmente concurrentes acceden de forma conflictiva a una ubicación, al menos una modifica y no existe la relación de orden requerida ni acceso atómico pertinente. En C++ produce comportamiento indefinido. Un `mutex` permite proteger una región crítica; un guardia de ámbito libera el bloqueo al salir. La sección protegida debe contener tanto la lectura como la actualización que forman una operación indivisible.

Una variable de condición permite esperar un cambio sin consumir CPU en un bucle ocupado. La espera debe comprobar un predicado, ya que puede despertar sin que el estado deseado se cumpla. Proteger datos con un mutex no implica que otra variable relacionada esté protegida: se documenta qué invariante cubre cada bloqueo y se evita mantenerlo durante trabajo que no necesita exclusión.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Razonar por qué dos workers que incrementan un contador compartido necesitan una operación sincronizada. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Bloquear solo la escritura y dejar la lectura de la misma variable sin coordinación. | Proteger todas las operaciones conflictivas con el mismo protocolo de sincronización. |

#### 💡 Resumen

Una carrera de datos aparece cuando acciones potencialmente concurrentes acceden de forma conflictiva a una ubicación, al menos una modifica y no existe la relación de orden requerida ni acceso atómico pertinente.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.3. Tareas asíncronas y atomics](Cpp-Paralelismo#cpp-11-3) | Los atomics resuelven ciertos accesos compartidos con otro contrato. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador C++: carreras de datos](https://eel.is/c++draft/intro.races) | Relaciones de orden y carreras de datos en datos compartidos, mutex y comunicación. |

<a name="cpp-11-3"></a>
### 11.3. Tareas asíncronas y atomics

`std::future` representa un resultado que estará disponible más adelante; `std::async` puede organizar una tarea, pero su política de lanzamiento importa para saber si se ejecuta en otro thread o se difiere. Un atómico permite determinadas operaciones sobre un dato compartido sin carrera de datos sobre ese dato; no vuelve atómicas varias variables ni sustituye el diseño de una invariante compuesta. Los órdenes de memoria exigen una justificación precisa.

Para un procesador de tareas pequeño se empieza por colas y bloqueo comprensibles. Si se optimiza, se mide primero el coste de contención y se preserva la corrección. ThreadSanitizer puede ayudar a detectar carreras durante ejecuciones instrumentadas, pero no demuestra que todas las intercalaciones posibles sean seguras.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Comparar contador atómico con actualización conjunta de contador y suma que exige una invariante compartida. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Usar un atómico para una variable y asumir que toda la estructura ya es segura. | Definir la operación que debe verse de forma coherente y escoger el mecanismo que la proteja. |

#### 💡 Resumen

`std::future` representa un resultado que estará disponible más adelante; `std::async` puede organizar una tarea, pero su política de lanzamiento importa para saber si se ejecuta en otro thread o se difiere.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [12.1. Regiones paralelas, bucles y reducciones](Cpp-Paralelismo#cpp-12-1) | OpenMP ofrece una forma distinta de repartir trabajo entre threads. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Borrador C++: carreras de datos](https://eel.is/c++draft/intro.races) | Relaciones de orden y carreras de datos en tareas asíncronas y atomics. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: dos workers con acceso no sincronizado analizado de forma controlada y versión corregida; probar resultados sin depender del orden de salida. Imagen: línea temporal de accesos y región crítica. Vídeo: inspección de threads y espera en GDB. Estos materiales aún no existen y se acordarán antes de implementarlos.

<a name="cpp-12"></a>
## 12. Paralelismo con OpenMP y SIMD

¿Cuándo compensa repartir datos entre threads o carriles SIMD y cómo se comprueba la corrección?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["12.1. Regiones paralelas, bucles y reducciones"]
    B["12.2. SIMD y relación con multithreading"]
    C["12.3. Coste, corrección y medición"]
    A -->|reparte iteraciones| C
    B -->|vectoriza datos| C
    A -. "puede combinarse con" .-> B
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-12-1" "Abrir 12.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-12-2" "Abrir 12.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-12-3" "Abrir 12.3"
```

<a name="cpp-12-1"></a>
### 12.1. Regiones paralelas, bucles y reducciones

OpenMP añade directivas y una biblioteca de ejecución para expresar paralelismo. Una región paralela crea un equipo de threads; un bucle de reparto distribuye iteraciones según las reglas de la directiva y del entorno. La utilidad depende de que las iteraciones sean suficientemente independientes y de que el trabajo compense crear y coordinar el equipo. Un contador o suma compartida no puede actualizarse ingenuamente desde todas las iteraciones.

Una reducción combina resultados parciales conforme al operador indicado. Hay que distinguir corrección matemática de reproducibilidad bit a bit: con coma flotante, cambiar el orden de suma puede producir pequeñas diferencias por redondeo. El criterio de igualdad debe reflejar la precisión exigida por el problema.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Particionar mentalmente diez elementos entre workers y sumar parciales antes de combinarlos. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Agregar a una variable compartida dentro del bucle sin reducción ni sincronización. | Declarar la reducción y comparar resultados con tolerancia justificada si hay coma flotante. |

#### 💡 Resumen

OpenMP añade directivas y una biblioteca de ejecución para expresar paralelismo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [12.3. Coste, corrección y medición](Cpp-Paralelismo#cpp-12-3) | La reducción cambia el coste y debe medirse con el mismo criterio. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Especificación OpenMP 5.2](https://www.openmp.org/spec-html/5.2/openmp.html) | Directivas y semántica de OpenMP relevantes para regiones paralelas, bucles y reducciones. |

<a name="cpp-12-2"></a>
### 12.2. SIMD y relación con multithreading

SIMD aplica una instrucción a varios elementos de datos, mientras el multithreading coordina varios flujos de ejecución. Son dimensiones distintas y pueden combinarse. Una directiva `simd` comunica al compilador propiedades de independencia del bucle bajo las reglas de OpenMP; no garantiza que el hardware ejecute una instrucción vectorial concreta. Dependencias entre iteraciones, accesos irregulares y llamadas no vectorizables pueden limitar su efecto.

Para estudiar una operación sobre vectores se separan tres versiones: secuencial, reparto entre threads y variante SIMD. Antes de comparar tiempos, deben producir resultados equivalentes y usar las mismas entradas. El informe del compilador o la inspección del código generado puede aportar evidencia de vectorización; la directiva por sí sola no la demuestra.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Identificar si cada elemento de salida depende solo del elemento de entrada del mismo índice. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Llamar SIMD a cualquier ejecución con varios threads. | Describir por separado carriles de datos y threads, y comprobar ambas implementaciones. |

#### 💡 Resumen

SIMD aplica una instrucción a varios elementos de datos, mientras el multithreading coordina varios flujos de ejecución.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [13.2. OpenMP target y ejecución efectiva](Cpp-Paralelismo#cpp-13-2) | El offloading también puede repartir datos y requiere verificar el dispositivo. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Especificación OpenMP 5.2](https://www.openmp.org/spec-html/5.2/openmp.html) | Directivas y semántica de OpenMP relevantes para simd y relación con multithreading. |

<a name="cpp-12-3"></a>
### 12.3. Coste, corrección y medición

Paralelizar introduce coordinación, sincronización, transferencia de datos y presión sobre memoria. Para tamaños pequeños el coste puede dominar y una versión secuencial ganar. La medida requiere fijar entrada, compilación, número de threads, entorno y región cronometrada; se repite para observar variación. Aceleración se calcula respecto a una base explícita, evitando comparar binarios compilados con opciones diferentes.

La primera pregunta siempre es si el algoritmo paralelo conserva el resultado esperado. Después se mide en varios tamaños y se explica dónde aparece el punto de equilibrio, si existe. No se promete una aceleración universal: depende del hardware, la carga y el soporte real del compilador para las directivas usadas.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Proponer tamaños pequeño, medio y grande y registrar resultados antes de interpretar una supuesta mejora. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Concluir que la paralelización funciona porque el programa «tardó menos» una vez. | Repetir, medir la misma región y mostrar variación y configuración. |

#### 💡 Resumen

Paralelizar introduce coordinación, sincronización, transferencia de datos y presión sobre memoria.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [10.2. Bibliotecas externas y rendimiento](Cpp-Proyectos#cpp-10-2) | La comparación con bibliotecas externas exige el mismo protocolo de medida. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Especificación OpenMP 5.2](https://www.openmp.org/spec-html/5.2/openmp.html) | Directivas y semántica de OpenMP relevantes para coste, corrección y medición. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: cálculo secuencial, OpenMP y SIMD con comparación de resultados y tiempos repetidos. Imagen: reparto entre threads y carriles SIMD. Vídeo: ejecución comparada explicando costes y ausencia de garantía de aceleración. Estos materiales aún no existen y se acordarán antes de implementarlos.

<a name="cpp-13"></a>
## 13. Fundamentos de programación de GPU

¿Cómo mover un cálculo a un dispositivo y comprobar que allí se ejecutó realmente?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["13.1. Host, dispositivo y movimiento de datos"]
    B["13.2. OpenMP target y ejecución efectiva"]
    C["13.3. Portabilidad, límites y comparación con CPU"]
    A -->|transfiere datos| B
    B -->|debe verificarse| C
    A -->|añade coste| C
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-13-1" "Abrir 13.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-13-2" "Abrir 13.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo#cpp-13-3" "Abrir 13.3"
```

<a name="cpp-13-1"></a>
### 13.1. Host, dispositivo y movimiento de datos

En el modelo de offloading, el host prepara datos y solicita trabajo a un dispositivo; ese dispositivo puede tener memoria y capacidades distintas. El coste de transferir entradas y resultados puede superar el cálculo si la tarea es pequeña. Por ello se identifica dónde se crean los datos, cuándo deben estar disponibles en el dispositivo y cuándo necesita el host la respuesta.

Una GPU ofrece muchos recursos de ejecución para trabajo sobre datos, pero no toda operación se adapta a ese patrón. Dependencias fuertes entre elementos o transferencias frecuentes pueden reducir la ventaja. El diseño del ejemplo se basará en una transformación de vectores con elementos independientes, y se medirá tanto la operación como el coste de movimiento de datos.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Trazar entrada en host → transferencia → cálculo → retorno y marcar qué costes incluiría cada medida. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Comparar solo el kernel GPU con toda la ejecución CPU y llamarlo comparación justa. | Declarar qué región se mide e incluir transferencias cuando formen parte de la tarea real. |

#### 💡 Resumen

En el modelo de offloading, el host prepara datos y solicita trabajo a un dispositivo; ese dispositivo puede tener memoria y capacidades distintas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [13.2. OpenMP target y ejecución efectiva](Cpp-Paralelismo#cpp-13-2) | La ejecución target necesita distinguir host de dispositivo efectivo. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [OpenMP 5.2: modelo de ejecución](https://www.openmp.org/spec-html/5.2/openmpse3.html) | Modelo de host y dispositivo en host, dispositivo y movimiento de datos. |

<a name="cpp-13-2"></a>
### 13.2. OpenMP target y ejecución efectiva

La directiva `target` pide ejecutar una región en un dispositivo conforme a OpenMP. La disponibilidad de un dispositivo compatible, el soporte de la toolchain y las opciones de compilación son condiciones prácticas que se verificarán en la fase de código. Una ejecución que produce la respuesta correcta podría haber usado el host como respaldo; por tanto, corrección y offloading real son pruebas diferentes.

La API de OpenMP permite consultar si el código está en el dispositivo inicial, por ejemplo con `omp_is_initial_device()` dentro de la región apropiada. Junto con información de dispositivo y configuración de ejecución, esto ayuda a documentar dónde se ejecutó. No se afirmará que hubo GPU por ver una directiva o por obtener un tiempo reducido.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Diseñar una comprobación que registre resultado y si la región se ejecutó en el dispositivo inicial. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Tomar el éxito de compilación como prueba de ejecución GPU. | Verificar en ejecución el dispositivo usado y dejar constancia de la toolchain y el hardware. |

#### 💡 Resumen

La directiva `target` pide ejecutar una región en un dispositivo conforme a OpenMP.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [9.3. Warnings, depurador, sanitizers y pruebas](Cpp-Proyectos#cpp-9-3) | Una prueba debe registrar resultado y dispositivo usado. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [OpenMP 5.2: modelo de ejecución](https://www.openmp.org/spec-html/5.2/openmpse3.html) | Modelo de host y dispositivo en openmp target y ejecución efectiva. |

<a name="cpp-13-3"></a>
### 13.3. Portabilidad, límites y comparación con CPU

La misma fuente puede tener distintas rutas de ejecución según hardware, runtime y compilador. La ruta CPU debe seguir siendo correcta y servir de referencia funcional. La versión offload se acepta solo si supera las pruebas de igualdad y si el entorno puede demostrar que se usó el dispositivo previsto. Si no existe un equipo compatible, el ejemplo práctico quedará condicionado y se documentará esa limitación sin fingir resultados.

La comparación debe incluir tamaño de datos, transferencias, calentamiento, repeticiones y variación. Una ganancia para lotes grandes no implica ganancia para entradas pequeñas. Registrar energía o uso de memoria puede ser útil en una ampliación, pero primero se conserva un protocolo simple y reproducible.

#### 🧪 Aplicación prevista

**TODO — Ejemplo práctico:** Proponer tres tamaños y distinguir caso en que la transferencia domina de otro con cálculo suficiente. Se desarrollará y revisará en la fase de recursos del subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Generalizar una medida de una GPU a todas las máquinas. | Publicar modelo de hardware, versiones, entradas y dispersión junto a la medida. |

#### 💡 Resumen

La misma fuente puede tener distintas rutas de ejecución según hardware, runtime y compilador.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [14.2. Corrección, construcción y pruebas](Cpp-Trabajo-Final#cpp-14-2) | El Trabajo Final conserva CPU como referencia antes de comparar GPU. |

#### 📚 Fuentes

| Fuente utilizada | Concepto respaldado |
|---|---|
| [Ejemplos oficiales OpenMP 5.2](https://www.openmp.org/wp-content/uploads/openmp-examples-5-2.pdf) | Ejemplos de offloading y comprobación en portabilidad, límites y comparación con cpu. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Recursos de la fase práctica:** Código: operación vectorial CPU/offload con igualdad y verificación de dispositivo, condicionada a hardware compatible. Imagen: memoria y flujo host ↔ GPU. Vídeo: compilación, verificación de dispositivo y resultados en un equipo apto. Estos materiales aún no existen y se acordarán antes de implementarlos.

## 🧭 Navegación

- ⬅️ [C++ — Organización, herramientas y aplicaciones](Cpp-Proyectos)
- 📑 [Índice maestro de C++](Cpp#indice-maestro-del-tema)
- ➡️ [C++ — Trabajo Final](Cpp-Trabajo-Final)
- 🏠 [Inicio de Programación](Home)
