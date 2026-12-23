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

<a name="cpp-11"></a>
## 11. Concurrencia y multithreading en C++

¿Cómo organizar tareas simultáneas, proteger estado compartido y sincronizar fases completas?

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["11.1 Concurrencia y vida"] --> B["11.2 Carreras y mutex"]
    B --> C["11.3 Esperas, condición y semáforo"]
    C --> D["11.4 Barreras y latches"]
    D --> E["11.5 Tareas y atomics"]
    A --> E
    click A "#cpp-11-1" "Abrir 11.1"
    click B "#cpp-11-2" "Abrir 11.2"
    click C "#cpp-11-3" "Abrir 11.3"
    click D "#cpp-11-4" "Abrir 11.4"
    click E "#cpp-11-5" "Abrir 11.5"
```

<a name="cpp-11-1"></a>
### 11.1. Concurrencia, paralelismo y vida de los threads

Concurrencia describe tareas cuyo progreso se solapa; paralelismo describe ejecución simultánea en recursos distintos. Crear threads no garantiza aceleración ni un orden de salida fijo. `std::thread` debe unirse o separarse antes de destruirse si sigue asociado; `std::jthread` facilita la unión automática y admite petición de parada cooperativa. Una solicitud de parada no mata el thread: el worker debe observarla y terminar según el diseño.

Los objetos observados por un worker deben vivir hasta que el worker deje de acceder a ellos. Conviene definir quién crea tareas, cuándo deja de producir y cómo se espera su finalización. La terminación forma parte del contrato de vida del programa, igual que cerrar un recurso.

**TODO — Ejemplo integrado:** seguir productor, worker y objetos capturados desde creación hasta join; mostrar un cierre ordenado con petición de parada.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que `request_stop()` interrumpe inmediatamente cualquier operación. | Hacer que el worker consulte el token en puntos apropiados y diseñar salida cooperativa. |

#### 💡 Resumen

Concurrencia y paralelismo son conceptos distintos; la vida de threads y datos debe estar coordinada.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [6.2. RAII y funciones especiales](Cpp-Objetos#cpp-6-2) | El join automático de `jthread` aplica el control de vida de recursos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Borrador C++: threads](https://eel.is/c++draft/thread.threads) | Construcción, join y vida de threads. |

<a name="cpp-11-2"></a>
### 11.2. Carreras de datos y exclusión mutua

Una carrera de datos aparece cuando evaluaciones potencialmente concurrentes acceden conflictivamente a una ubicación, al menos una modifica y no hay la sincronización requerida ni una operación atómica pertinente. En C++ una carrera de datos causa comportamiento indefinido. No basta con que una variable sea un entero ni con observar que un programa «funcionó» durante una ejecución.

Un `std::mutex` protege una región crítica; `std::lock_guard` o `std::scoped_lock` vinculan el desbloqueo a la salida del ámbito. Todas las lecturas y escrituras que participan en una misma invariante deben seguir un protocolo coherente. Mantener el bloqueo lo más acotado posible reduce contención; adquirir varios bloqueos en órdenes inconsistentes puede causar interbloqueos.

**TODO — Ejemplo integrado:** identificar una carrera en un contador compartido, proteger su operación y contrastar el resultado funcional con una ejecución instrumentada por ThreadSanitizer.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Bloquear solo la escritura dejando una lectura conflictiva sin sincronizar. | Proteger cada operación conflictiva con el mismo protocolo. |
| Creer que observar el resultado correcto prueba ausencia de carrera. | Usar razonamiento del modelo de memoria y herramientas como apoyo, no como prueba total. |

#### 💡 Resumen

Los accesos conflictivos requieren sincronización; un mutex protege una invariante si todas las rutas respetan el bloqueo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.4. Barreras y latches](Cpp-Paralelismo#cpp-11-4) | La exclusión mutua protege estado; las barreras coordinan fases de grupo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Borrador C++: carreras de datos](https://eel.is/c++draft/intro.races) | Conflicto, relación de orden y comportamiento de carreras. |
| [Borrador C++: mutex](https://eel.is/c++draft/thread.mutex) | Exclusión mutua y operaciones de bloqueo. |

<a name="cpp-11-3"></a>
### 11.3. Variables de condición y semáforos

Una variable de condición permite que un thread duerma hasta que otro notifique un posible cambio de estado. Se usa junto con un mutex y un predicado: el waiter libera el mutex mientras espera, lo recupera al despertar y vuelve a comprobar el predicado. Puede despertar sin que la condición deseada se cumpla, por lo que `wait(lock, predicado)` expresa el patrón correcto. La notificación no almacena por sí sola el estado; ese estado vive en los datos protegidos.

Un semáforo mantiene un contador de permisos. `acquire` espera y consume un permiso; `release` lo devuelve. Puede limitar cuántos workers acceden a una capacidad concurrente, mientras que una variable de condición suele expresar espera por un predicado sobre estado compartido. Elegir una primitiva por analogía superficial puede ocultar la invariante; conviene decidir si se cuenta disponibilidad o se espera una condición.

**TODO — Ejemplo integrado:** cola productor-consumidor con predicado y una capacidad fija con semáforo; comparar qué estado representa cada herramienta.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Usar `wait` sin volver a comprobar el predicado. | Esperar con el predicado bajo el mutex, considerando despertares espurios. |
| Suponer que una notificación queda guardada como permiso. | Actualizar el estado protegido y notificar; la condición se deriva de ese estado. |

#### 💡 Resumen

La condición espera un predicado de estado; el semáforo cuenta permisos disponibles.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [11.2. Carreras de datos y exclusión mutua](Cpp-Paralelismo#cpp-11-2) | Condiciones y semáforos coordinan estado concurrente con reglas distintas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Borrador C++: condition_variable](https://eel.is/c++draft/thread.condition) | Espera, predicados y notificaciones. |
| [Borrador C++: semáforos](https://eel.is/c++draft/thread.sema) | Contadores de permisos y operaciones de semáforo. |

<a name="cpp-11-4"></a>
### 11.4. Barreras y latches

Un `std::barrier` coordina fases repetidas entre un conjunto esperado de participantes. Cada participante llega a la barrera; la fase avanza cuando han llegado los participantes requeridos, y los threads pueden continuar en la fase siguiente. Puede adjuntarse una completion step que se ejecuta al completar una fase. El número de participantes puede reducirse mediante `arrive_and_drop` cuando un worker deja de participar en fases futuras. El diseño debe garantizar que los participantes esperados realmente lleguen o se descuelguen.

Un `std::latch` es una cuenta de llegada que solo se reduce; los threads esperan a que llegue a cero. Es apropiado para una fase única de inicialización o preparación. No se reinicia. Una barrera es reutilizable por fases; un latch es de una sola dirección. Ninguna de las dos reemplaza un mutex para proteger datos mutables entre accesos arbitrarios.

**TODO — Ejemplo integrado:** tres workers calculan parciales, llegan a una barrera y continúan con el resultado de fase; contrastar con un latch de inicialización que se espera una sola vez.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Configurar más participantes de los que llegarán a la barrera. | Contabilizar salidas y usar `arrive_and_drop` cuando un participante abandone fases futuras. |
| Usar una barrera para proteger cualquier actualización compartida. | Separar coordinación de fase de la exclusión mutua necesaria para estado conflictivo. |

#### 💡 Resumen

Una barrera coordina fases repetidas; un latch espera una única cuenta de llegadas que alcanza cero.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [12.1. Regiones paralelas, bucles, tareas y reducciones](Cpp-Paralelismo#cpp-12-1) | OpenMP también separa fases de trabajo mediante barreras implícitas o explícitas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Borrador C++: barreras](https://eel.is/c++draft/thread.barrier) | Fases, llegadas, finalización y descarte de participantes. |
| [Borrador C++: latches](https://eel.is/c++draft/thread.latch) | Cuenta de llegada y espera de latch. |

<a name="cpp-11-5"></a>
### 11.5. Tareas asíncronas, atomics y elección del mecanismo

`std::future` representa un resultado disponible posteriormente. `std::async` puede lanzar trabajo concurrente o diferirlo según la política elegida; la política debe ser explícita cuando el diseño depende del lanzamiento inmediato. Un atómico permite operaciones individuales sobre un objeto sin carrera de datos sobre ese objeto, pero no protege por sí solo una relación entre varias variables. `memory_order` controla relaciones de sincronización y no debe relajarse sin comprender qué comunicación garantiza.

El mecanismo más simple que preserve la invariante suele ser el mejor punto de partida. Para un dato aislado puede bastar un atómico; para un conjunto coherente, un mutex suele expresar con mayor claridad la sección crítica. Las tareas, workers y sincronización deben seleccionarse por estructura del trabajo, ciclo de vida y medición, no por una expectativa abstracta de velocidad.

**TODO — Ejemplo integrado:** comparar contador atómico con actualización conjunta de contador y suma bajo mutex; medir sin depender del orden de mensajes y documentar por qué las operaciones requieren mecanismos distintos.

#### ⚠️ Errores frecuentes

| Error | Criterio de corrección |
|---|---|
| Suponer que hacer atómico un contador vuelve segura una invariante que incluye otros datos. | Proteger conjuntamente la operación que mantiene la invariante. |
| Asumir que `async` siempre crea un thread. | Elegir o verificar política de lanzamiento y separar asincronía de paralelismo. |

#### 💡 Resumen

Futures transportan resultados; atomics protegen operaciones individuales y mutexes pueden proteger invariantes compuestas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [12.1. Regiones paralelas, bucles, tareas y reducciones](Cpp-Paralelismo#cpp-12-1) | OpenMP ofrece otra forma de expresar reparto y sincronización. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Borrador C++: carreras y atomics](https://eel.is/c++draft/intro.races) | Orden de memoria, atomicidad y carreras. |
| [Borrador C++: `std::async`](https://eel.is/c++draft/futures.async) | Políticas de lanzamiento y estado compartido de futuros. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Código:** procesador con workers, condición, mutex, semáforo y una barrera de fase; incluir carrera controlada y versión corregida. **TODO — Imagen:** línea temporal que contraste exclusión mutua, espera por predicado y sincronización de fase. **TODO — Vídeo:** depurar una espera incompleta y observar la fase que libera la barrera.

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
