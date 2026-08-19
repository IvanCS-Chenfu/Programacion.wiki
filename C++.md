<a id="inicio"></a>

# C++

> Curso de C++ de **cero a avanzado**, diseñado como hoja de referencia de la subwiki **Programación**.  
> El objetivo es explicar el lenguaje con profundidad suficiente para que otros repositorios —ROS 2, OpenCV, robótica, métodos matemáticos, concurrencia, etc.— puedan enlazar a esta wiki sin repetir fundamentos de C++.

> **Estándar de referencia:** C++20.  
> **Entorno principal:** Ubuntu + GCC/G++.  
> **Filosofía:** C++ moderno, RAII, biblioteca estándar, ownership explícito, código comprobable y herramientas reales de desarrollo.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Programación |
| Lenguaje | C++ |
| Nivel | Cero → Básico → Intermedio → Avanzado |
| Estándar principal | C++20 |
| Sistema principal | Ubuntu/Linux |
| Compilador principal | GCC/G++ |
| Build system | CMake |
| Testing | GoogleTest + CTest |
| Debugging | GDB, sanitizers, Valgrind |
| Librerías tratadas | Standard Library, Eigen y herramientas del ecosistema |
| Concurrencia | Solo conexión; se desarrollará en repositorio propio |
| ROS 2 / OpenCV | Solo conexiones; tienen repositorios propios |
| Código del repositorio | `C++/01_...`, `C++/02_...`, etc. |
| Recursos | `C++/assets/01_...`, `C++/assets/02_...`, etc. |
| Utilidades | `C++/utils/` solo cuando sean necesarias |

---

## 🧭 Cómo utilizar esta hoja

La primera lectura debe seguir el orden del temario. A partir de nivel intermedio la página también funciona como referencia: cada concepto importante posee un ancla estable y puede enlazarse desde otras wikis.

La hoja **no enseña C como paso previo**. Cuando exista una forma moderna y segura de expresar una idea en C++, esa será la forma principal. Las construcciones históricas se nombran cuando son necesarias para comprender código existente o el propio modelo del lenguaje.

Los códigos, imágenes y vídeos se crearán posteriormente, apartado por apartado. Por eso cada concepto deja preparada una ruta coherente, pero no inserta enlaces rotos a archivos que todavía no existen.

---

<a id="indice"></a>

## 📑 Índice maestro completo

1. [Programar, C++ y el proceso de construcción](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-programar-cpp-y-el-proceso-de-construccion)
   - [1.1. Qué significa programar](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-1-que-significa-programar)
   - [1.2. Qué es C++ y qué problemas resuelve](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-2-que-es-cpp-y-que-problemas-resuelve)
   - [1.3. Historia y estándares de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-3-historia-y-estandares-de-cpp)
   - [1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas)
   - [1.5. Primer programa y función main](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-5-primer-programa-y-funcion-main)
   - [1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado)
   - [1.7. Comentarios, formato y legibilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-7-comentarios-formato-y-legibilidad)
2. [Objetos, tipos, variables, expresiones y entrada/salida](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-objetos-tipos-variables-expresiones-y-entrada-salida)
   - [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-1-objeto-valor-tipo-y-variable)
   - [2.2. Tipos fundamentales](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-2-tipos-fundamentales)
   - [2.3. Declaración, definición e inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-3-declaracion-definicion-e-inicializacion)
   - [2.4. Literales y sufijos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-4-literales-y-sufijos)
   - [2.5. const, constexpr, consteval y constinit](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-5-const-constexpr-consteval-y-constinit)
   - [2.6. auto, decltype y deducción de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-6-auto-decltype-y-deduccion-de-tipos)
   - [2.7. Operadores, precedencia y cortocircuito](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-7-operadores-precedencia-y-cortocircuito)
   - [2.8. Conversiones y casts](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-8-conversiones-y-casts)
   - [2.9. Entrada, salida y std::string](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-9-entrada-salida-y-std-string)
   - [2.10. Enumeraciones, enum class y alias de tipo](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-10-enumeraciones-enum-class-y-alias-de-tipo)
3. [Control de flujo, ámbito y decisiones](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#3-control-de-flujo-ambito-y-decisiones)
   - [3.1. if, else y condiciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#3-1-if-else-y-condiciones)
   - [3.2. switch y estados discretos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#3-2-switch-y-estados-discretos)
   - [3.3. for, while y do-while](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#3-3-for-while-y-do-while)
   - [3.4. range-for, break y continue](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#3-4-range-for-break-y-continue)
   - [3.5. Ámbito de bloque y vida local](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#3-5-ambito-de-bloque-y-vida-local)
4. [Funciones, interfaces y descomposición del programa](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-funciones-interfaces-y-descomposicion-del-programa)
   - [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-1-declarar-definir-y-llamar-funciones)
   - [4.2. Parámetros por valor](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-2-parametros-por-valor)
   - [4.3. Referencias y const reference como parámetros](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-3-referencias-y-const-reference-como-parametros)
   - [4.4. Valores de retorno y múltiples resultados](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-4-valores-de-retorno-y-multiples-resultados)
   - [4.5. Sobrecarga y argumentos por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-5-sobrecarga-y-argumentos-por-defecto)
   - [4.6. Funciones inline, constexpr y noexcept](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-6-funciones-inline-constexpr-y-noexcept)
   - [4.7. Punteros a función, lambdas y std::function](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-7-punteros-a-funcion-lambdas-y-std-function)
   - [4.8. Recursión](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-8-recursion)
5. [Referencias, punteros, arrays y tiempo de vida](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-referencias-punteros-arrays-y-tiempo-de-vida)
   - [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-1-direcciones-referencias-y-alias)
   - [5.2. Punteros y nullptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-2-punteros-y-nullptr)
   - [5.3. Arrays nativos y aritmética de punteros](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-3-arrays-nativos-y-aritmetica-de-punteros)
   - [5.4. std::array, std::vector y std::span como alternativas modernas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-4-std-array-std-vector-y-std-span-como-alternativas-modernas)
   - [5.5. Duración de almacenamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-5-duracion-de-almacenamiento)
   - [5.6. Tiempo de vida y referencias colgantes](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-6-tiempo-de-vida-y-referencias-colgantes)
   - [5.7. new/delete y por qué no son el estilo por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-7-new-delete-y-por-que-no-son-el-estilo-por-defecto)
   - [5.8. Memoria contigua, sizeof y alignof](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-8-memoria-contigua-sizeof-y-alignof)
   - [5.9. Modelo mental de ownership](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-9-modelo-mental-de-ownership)
6. [Clases, objetos y diseño orientado a objetos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-clases-objetos-y-diseno-orientado-a-objetos)
   - [6.1. class, struct, miembros y encapsulación](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-1-class-struct-miembros-y-encapsulacion)
   - [6.2. Constructores y listas de inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-2-constructores-y-listas-de-inicializacion)
   - [6.3. Destructores y RAII dentro de una clase](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-3-destructores-y-raii-dentro-de-una-clase)
   - [6.4. this, métodos const, static y friend](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-4-this-metodos-const-static-y-friend)
   - [6.5. Sobrecarga de operadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-5-sobrecarga-de-operadores)
   - [6.6. Herencia y relación is-a](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-6-herencia-y-relacion-is-a)
   - [6.7. Polimorfismo dinámico y funciones virtuales](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-7-polimorfismo-dinamico-y-funciones-virtuales)
   - [6.8. Object slicing y copias a través de la base](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-8-object-slicing-y-copias-a-traves-de-la-base)
   - [6.9. Herencia múltiple, interfaces y virtual inheritance](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-9-herencia-multiple-interfaces-y-virtual-inheritance)
   - [6.10. Composición, dependencia y diseño de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-10-composicion-dependencia-y-diseno-de-tipos)
   - [6.11. PImpl, ocultación de implementación y estabilidad de interfaces](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-11-pimpl-ocultacion-de-implementacion-y-estabilidad-de-interfaces)
7. [Copy/move, RAII y gestión moderna de recursos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#7-copy-move-raii-y-gestion-moderna-de-recursos)
   - [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#7-1-special-member-functions-y-rule-of-zero-three-five)
   - [7.2. Semántica de copia](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#7-2-semantica-de-copia)
   - [7.3. Semántica de movimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#7-3-semantica-de-movimiento)
   - [7.4. RAII más allá de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#7-4-raii-mas-alla-de-memoria)
   - [7.5. std::unique_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#7-5-std-unique-ptr)
   - [7.6. std::shared_ptr y std::weak_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#7-6-std-shared-ptr-y-std-weak-ptr)
   - [7.7. Exception safety y recursos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#7-7-exception-safety-y-recursos)
8. [Biblioteca estándar: contenedores, utilidades y vocabulario](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-biblioteca-estandar-contenedores-utilidades-y-vocabulario)
   - [8.1. std::string y std::string_view](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-1-std-string-y-std-string-view)
   - [8.2. std::array y std::vector](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-2-std-array-y-std-vector)
   - [8.3. deque, list y forward_list](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-3-deque-list-y-forward-list)
   - [8.4. map, unordered_map, set y unordered_set](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-4-map-unordered-map-set-y-unordered-set)
   - [8.5. stack, queue y priority_queue](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-5-stack-queue-y-priority-queue)
   - [8.6. pair, tuple y structured bindings](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-6-pair-tuple-y-structured-bindings)
   - [8.7. optional, variant y any](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-7-optional-variant-y-any)
   - [8.8. chrono, filesystem y random](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-8-chrono-filesystem-y-random)
   - [8.9. numeric, limits, bitset y utilidades numéricas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-9-numeric-limits-bitset-y-utilidades-numericas)
   - [8.10. Vistas no propietarias y lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-10-vistas-no-propietarias-y-lifetime)
   - [8.11. Ficheros, streams y formateo](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-11-ficheros-streams-y-formateo)
9. [Iteradores, algoritmos, lambdas y ranges](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#9-iteradores-algoritmos-lambdas-y-ranges)
   - [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#9-1-modelo-de-iteradores)
   - [9.2. Algoritmos no modificadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#9-2-algoritmos-no-modificadores)
   - [9.3. Algoritmos modificadores y ordenación](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#9-3-algoritmos-modificadores-y-ordenacion)
   - [9.4. Lambdas en profundidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#9-4-lambdas-en-profundidad)
   - [9.5. Ranges C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#9-5-ranges-cpp20)
   - [9.6. Views y evaluación perezosa](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#9-6-views-y-evaluacion-perezosa)
   - [9.7. Complejidad y elección de herramientas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#9-7-complejidad-y-eleccion-de-herramientas)
10. [Templates, concepts y metaprogramación](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-templates-concepts-y-metaprogramacion)
   - [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-1-function-templates-y-class-templates)
   - [10.2. Deducción, CTAD y deduction guides](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-2-deduccion-ctad-y-deduction-guides)
   - [10.3. Especialización y partial specialization](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-3-especializacion-y-partial-specialization)
   - [10.4. Parameter packs y variadic templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-4-parameter-packs-y-variadic-templates)
   - [10.5. Fold expressions](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-5-fold-expressions)
   - [10.6. Type traits y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-6-type-traits-y-programacion-en-compilacion)
   - [10.7. SFINAE y std::enable_if](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-7-sfinae-y-std-enable-if)
   - [10.8. Concepts y requires](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-8-concepts-y-requires)
   - [10.9. Perfect forwarding y std::forward](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-9-perfect-forwarding-y-std-forward)
   - [10.10. Metaprogramación avanzada, CRTP y técnicas de diseño](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-10-metaprogramacion-avanzada-crtp-y-tecnicas-de-diseno)
11. [Preprocesador, translation units, linkage y organización física](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-preprocesador-translation-units-linkage-y-organizacion-fisica)
   - [11.1. Preprocesador y directivas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-1-preprocesador-y-directivas)
   - [11.2. Headers, include guards y pragma once](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-2-headers-include-guards-y-pragma-once)
   - [11.3. Translation units](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-3-translation-units)
   - [11.4. Declaración, definición y ODR](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-4-declaracion-definicion-y-odr)
   - [11.5. Linkage: internal, external y nombres](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-5-linkage-internal-external-y-nombres)
   - [11.6. Namespaces y ADL](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-6-namespaces-y-adl)
   - [11.7. Separar .hpp y .cpp](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-7-separar-hpp-y-cpp)
   - [11.8. Bibliotecas estáticas, compartidas y ABI](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-8-bibliotecas-estaticas-compartidas-y-abi)
   - [11.9. Modules C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-9-modules-cpp20)
12. [Errores, excepciones, contratos y comportamiento indefinido](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#12-errores-excepciones-contratos-y-comportamiento-indefinido)
   - [12.1. Errores de compilación, linker, runtime y lógica](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#12-1-errores-de-compilacion-linker-runtime-y-logica)
   - [12.2. Excepciones: throw, try y catch](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#12-2-excepciones-throw-try-y-catch)
   - [12.3. noexcept y destructores](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#12-3-noexcept-y-destructores)
   - [12.4. Errores esperables: optional, códigos y tipos de resultado](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#12-4-errores-esperables-optional-codigos-y-tipos-de-resultado)
   - [12.5. assert y precondiciones internas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#12-5-assert-y-precondiciones-internas)
   - [12.6. Undefined, unspecified e implementation-defined](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#12-6-undefined-unspecified-e-implementation-defined)
   - [12.7. Errores de memoria y sanitizers como conexión](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#12-7-errores-de-memoria-y-sanitizers-como-conexion)
13. [Modelo avanzado del lenguaje y C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-modelo-avanzado-del-lenguaje-y-cpp20)
   - [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue)
   - [13.2. Rvalue references y reference collapsing](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-2-rvalue-references-y-reference-collapsing)
   - [13.3. std::move, std::forward y perfect forwarding](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-3-std-move-std-forward-y-perfect-forwarding)
   - [13.4. Temporales, lifetime extension y dangling](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-4-temporales-lifetime-extension-y-dangling)
   - [13.5. Copy elision y RVO](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-5-copy-elision-y-rvo)
   - [13.6. Object representation, padding y alineamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-6-object-representation-padding-y-alineamiento)
   - [13.7. Aliasing, reinterpret_cast y acceso a bytes](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-7-aliasing-reinterpret-cast-y-acceso-a-bytes)
   - [13.8. Placement new y gestión manual de lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-8-placement-new-y-gestion-manual-de-lifetime)
   - [13.9. constexpr avanzada y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-9-constexpr-avanzada-y-programacion-en-compilacion)
   - [13.10. Coroutines C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-10-coroutines-cpp20)
   - [13.11. Attributes y metainformación del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-11-attributes-y-metainformacion-del-compilador)
   - [13.12. Spaceship operator <=> y comparaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-12-spaceship-operator-y-comparaciones)
   - [13.13. User-defined literals](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-13-user-defined-literals)
   - [13.14. Unions, bit-fields, endianness y representación](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-14-unions-bit-fields-endianness-y-representacion)
   - [13.15. Allocators, std::pmr y estrategias de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-15-allocators-std-pmr-y-estrategias-de-memoria)
   - [13.16. volatile y acceso a hardware: qué garantiza y qué no](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-16-volatile-y-acceso-a-hardware-que-garantiza-y-que-no)
14. [Compiladores, CMake y estructura de proyectos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-compiladores-cmake-y-estructura-de-proyectos)
   - [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-1-opciones-de-compilacion-utiles)
   - [14.2. Estructura src/include/tests](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-2-estructura-src-include-tests)
   - [14.3. CMake mínimo y targets](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-3-cmake-minimo-y-targets)
   - [14.4. Bibliotecas con add_library](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-4-bibliotecas-con-add-library)
   - [14.5. PUBLIC, PRIVATE e INTERFACE](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-5-public-private-e-interface)
   - [14.6. Configure, build y generators](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-6-configure-build-y-generators)
   - [14.7. Dependencias externas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-7-dependencias-externas)
   - [14.8. Instalación, export y paquetes](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-8-instalacion-export-y-paquetes)
15. [Debugging, sanitizers, análisis estático y testing](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-debugging-sanitizers-analisis-estatico-y-testing)
   - [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-1-warnings-como-primera-linea-de-defensa)
   - [15.2. GDB: breakpoints, step, backtrace y variables](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-2-gdb-breakpoints-step-backtrace-y-variables)
   - [15.3. AddressSanitizer y UBSan](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-3-addresssanitizer-y-ubsan)
   - [15.4. Valgrind como herramienta complementaria](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-4-valgrind-como-herramienta-complementaria)
   - [15.5. clang-format y clang-tidy](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-5-clang-format-y-clang-tidy)
   - [15.6. GoogleTest: unidades y fixtures](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-6-googletest-unidades-y-fixtures)
   - [15.7. CTest e integración con CMake](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-7-ctest-e-integracion-con-cmake)
   - [15.8. Diseño para testabilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-8-diseno-para-testabilidad)
16. [Eigen y consumo de bibliotecas externas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#16-eigen-y-consumo-de-bibliotecas-externas)
   - [16.1. Qué aporta una biblioteca externa](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#16-1-que-aporta-una-biblioteca-externa)
   - [16.2. Eigen como biblioteca header-only](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#16-2-eigen-como-biblioteca-header-only)
   - [16.3. Operaciones básicas con Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#16-3-operaciones-basicas-con-eigen)
   - [16.4. Alineamiento, expresiones y temporales en Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#16-4-alineamiento-expresiones-y-temporales-en-eigen)
   - [16.5. Integración con CMake](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#16-5-integracion-con-cmake)
17. [Rendimiento, coste y diseño eficiente](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-rendimiento-coste-y-diseno-eficiente)
   - [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-1-medir-antes-de-optimizar)
   - [17.2. Copias, movimientos y asignaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-2-copias-movimientos-y-asignaciones)
   - [17.3. Capacidad y reservas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-3-capacidad-y-reservas)
   - [17.4. Localidad de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-4-localidad-de-memoria)
   - [17.5. Optimización del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-5-optimizacion-del-compilador)
   - [17.6. Assembly como herramienta puntual](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-6-assembly-como-herramienta-puntual)
   - [17.7. Zero-cost abstractions como objetivo de diseño](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-7-zero-cost-abstractions-como-objetivo-de-diseno)
   - [17.8. Rendimiento frente a seguridad y mantenibilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-8-rendimiento-frente-a-seguridad-y-mantenibilidad)
18. [Proyecto integrador, mapa de códigos y conexiones](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(10)#18-proyecto-integrador-mapa-de-codigos-y-conexiones)
   - [18.1. Proyecto final: simulador de robot 2D en C++ puro](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(10)#18-1-proyecto-final-simulador-de-robot-2d-en-cpp-puro)
   - [18.2. Arquitectura del proyecto final](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(10)#18-2-arquitectura-del-proyecto-final)
   - [18.3. Modelo cinemático mínimo como caso de uso](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(10)#18-3-modelo-cinematico-minimo-como-caso-de-uso)
   - [18.4. Mapa de códigos previstos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(10)#18-4-mapa-de-codigos-previstos)
   - [18.5. Mapa de imágenes y vídeos](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(10)#18-5-mapa-de-imagenes-y-videos)
   - [18.6. Conexiones con otras wikis y siguientes lecturas](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(10)#18-6-conexiones-con-otras-wikis-y-siguientes-lecturas)

---

## 🧠 Mapa general de la hoja

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++: de 0 a avanzado"])
    CPP --> S1["1. Programar, C++ y el proceso de construcción"]
    CPP --> S2["2. Objetos, tipos, variables, expresiones y entrada/salida"]
    S1 --> S2
    CPP --> S3["3. Control de flujo, ámbito y decisiones"]
    S2 --> S3
    CPP --> S4["4. Funciones, interfaces y descomposición del programa"]
    S3 --> S4
    CPP --> S5["5. Referencias, punteros, arrays y tiempo de vida"]
    S4 --> S5
    CPP --> S6["6. Clases, objetos y diseño orientado a objetos"]
    S5 --> S6
    CPP --> S7["7. Copy/move, RAII y gestión moderna de recursos"]
    S6 --> S7
    CPP --> S8["8. Biblioteca estándar: contenedores, utilidades y vocabulario"]
    S7 --> S8
    CPP --> S9["9. Iteradores, algoritmos, lambdas y ranges"]
    S8 --> S9
    CPP --> S10["10. Templates, concepts y metaprogramación"]
    S9 --> S10
    CPP --> S11["11. Preprocesador, translation units, linkage y organización física"]
    S10 --> S11
    CPP --> S12["12. Errores, excepciones, contratos y comportamiento indefinido"]
    S11 --> S12
    CPP --> S13["13. Modelo avanzado del lenguaje y C++20"]
    S12 --> S13
    CPP --> S14["14. Compiladores, CMake y estructura de proyectos"]
    S13 --> S14
    CPP --> S15["15. Debugging, sanitizers, análisis estático y testing"]
    S14 --> S15
    CPP --> S16["16. Eigen y consumo de bibliotecas externas"]
    S15 --> S16
    CPP --> S17["17. Rendimiento, coste y diseño eficiente"]
    S16 --> S17
    CPP --> S18["18. Proyecto integrador, mapa de códigos y conexiones"]
    S17 --> S18
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    click CPP "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B" "Ir a C++"
    click S1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-programar-cpp-y-el-proceso-de-construccion" "Ir al apartado 1"
    click S2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-objetos-tipos-variables-expresiones-y-entrada-salida" "Ir al apartado 2"
    click S3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#3-control-de-flujo-ambito-y-decisiones" "Ir al apartado 3"
    click S4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#4-funciones-interfaces-y-descomposicion-del-programa" "Ir al apartado 4"
    click S5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2)#5-referencias-punteros-arrays-y-tiempo-de-vida" "Ir al apartado 5"
    click S6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#6-clases-objetos-y-diseno-orientado-a-objetos" "Ir al apartado 6"
    click S7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(3)#7-copy-move-raii-y-gestion-moderna-de-recursos" "Ir al apartado 7"
    click S8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(4)#8-biblioteca-estandar-contenedores-utilidades-y-vocabulario" "Ir al apartado 8"
    click S9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#9-iteradores-algoritmos-lambdas-y-ranges" "Ir al apartado 9"
    click S10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(5)#10-templates-concepts-y-metaprogramacion" "Ir al apartado 10"
    click S11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#11-preprocesador-translation-units-linkage-y-organizacion-fisica" "Ir al apartado 11"
    click S12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(6)#12-errores-excepciones-contratos-y-comportamiento-indefinido" "Ir al apartado 12"
    click S13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(7)#13-modelo-avanzado-del-lenguaje-y-cpp20" "Ir al apartado 13"
    click S14 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#14-compiladores-cmake-y-estructura-de-proyectos" "Ir al apartado 14"
    click S15 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(8)#15-debugging-sanitizers-analisis-estatico-y-testing" "Ir al apartado 15"
    click S16 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#16-eigen-y-consumo-de-bibliotecas-externas" "Ir al apartado 16"
    click S17 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(9)#17-rendimiento-coste-y-diseno-eficiente" "Ir al apartado 17"
    click S18 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(10)#18-proyecto-integrador-mapa-de-codigos-y-conexiones" "Ir al apartado 18"
```

---

## 🗂️ Distribución física

| Página | Apartados |
|---|---|
| `C++` | 1–2 |
| `C++-(2)` | 3–5 |
| `C++-(3)` | 6–7 |
| `C++-(4)` | 8 |
| `C++-(5)` | 9–10 |
| `C++-(6)` | 11–12 |
| `C++-(7)` | 13 |
| `C++-(8)` | 14–15 |
| `C++-(9)` | 16–17 |
| `C++-(10)` | 18 |

---

## 🗃️ Organización prevista del repositorio

```text
C++/
├── 01_programar_cpp_y_el_proceso_de_construccion/
├── 02_objetos_tipos_variables_expresiones_y_entrada_salida/
├── 03_control_de_flujo_ambito_y_decisiones/
├── 04_funciones_interfaces_y_descomposicion_del_programa/
├── 05_referencias_punteros_arrays_y_tiempo_de_vida/
├── 06_clases_objetos_y_diseno_orientado_a_objetos/
├── 07_copy_move_raii_y_gestion_moderna_de_recursos/
├── 08_biblioteca_estandar_contenedores_utilidades_y_vocabulario/
├── 09_iteradores_algoritmos_lambdas_y_ranges/
├── 10_templates_concepts_y_metaprogramacion/
├── 11_preprocesador_translation_units_linkage_y_organizacion_fisica/
├── 12_errores_excepciones_contratos_y_comportamiento_indefinido/
├── 13_modelo_avanzado_del_lenguaje_y_cpp20/
├── 14_compiladores_cmake_y_estructura_de_proyectos/
├── 15_debugging_sanitizers_analisis_estatico_y_testing/
├── 16_eigen_y_consumo_de_bibliotecas_externas/
├── 17_rendimiento_coste_y_diseno_eficiente/
├── 18_proyecto_integrador_mapa_de_codigos_y_conexiones/
├── assets/
│   ├── 01_programar_cpp_y_el_proceso_de_construccion/
│   ├── 02_objetos_tipos_variables_expresiones_y_entrada_salida/
│   └── ...
└── utils/
```

`assets/` replica la numeración conceptual. `utils/` solo contendrá utilidades auxiliares que ayuden a producir o visualizar resultados; no será un cajón genérico.

---

<a id="1-programar-cpp-y-el-proceso-de-construccion"></a>

# 1. Programar, C++ y el proceso de construcción

Este apartado parte de cero. Antes de memorizar sintaxis, el lector debe entender qué es un programa, qué diferencia existe entre código fuente y ejecutable y qué papel desempeñan compilador, linker y sistema operativo.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    ROOT(["C++"]) --> C1["1. Programar, C++ y el proceso de construcción"]
    C1 --> C1_1["1.1. Qué significa programar"]
    C1 --> C1_2["1.2. Qué es C++ y qué problemas resuelve"]
    C1_1 -. progresión .-> C1_2
    C1 --> C1_3["1.3. Historia y estándares de C++"]
    C1_2 -. progresión .-> C1_3
    C1 --> C1_4["1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas"]
    C1_3 -. progresión .-> C1_4
    C1 --> C1_5["1.5. Primer programa y función main"]
    C1_4 -. progresión .-> C1_5
    C1 --> C1_6["1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado"]
    C1_5 -. progresión .-> C1_6
    C1 --> C1_7["1.7. Comentarios, formato y legibilidad"]
    C1_6 -. progresión .-> C1_7
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class ROOT root;
    class C1 section;
    click C1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-programar-cpp-y-el-proceso-de-construccion" "Ir al apartado 1"
    click C1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-1-que-significa-programar" "Ir a 1.1"
    click C1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-2-que-es-cpp-y-que-problemas-resuelve" "Ir a 1.2"
    click C1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-3-historia-y-estandares-de-cpp" "Ir a 1.3"
    click C1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas" "Ir a 1.4"
    click C1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-5-primer-programa-y-funcion-main" "Ir a 1.5"
    click C1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado" "Ir a 1.6"
    click C1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-7-comentarios-formato-y-legibilidad" "Ir a 1.7"
```

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/)
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/)
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html)
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html)
- [GCC — Standards](https://gcc.gnu.org/onlinedocs/gcc/Standards.html)
- [GCC — manual](https://gcc.gnu.org/onlinedocs/gcc/)

<a id="1-1-que-significa-programar"></a>

## 1.1. Qué significa programar

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Programar consiste en describir, mediante un lenguaje formal, una secuencia de operaciones y decisiones que una máquina puede ejecutar. Un programa no es solo código: también contiene datos, reglas, estados y una intención que debe poder verificarse.

### Conceptos que deben quedar claros

- **algoritmo frente a implementación.**
- **entrada, procesamiento y salida.**
- **estado y flujo de control.**
- **errores de especificación frente a errores de código.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Qué significa programar**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **algoritmo frente a implementación** en este contexto y qué garantía aporta?
- ¿Qué significa **entrada, procesamiento y salida** en este contexto y qué garantía aporta?
- ¿Qué significa **estado y flujo de control** en este contexto y qué garantía aporta?
- ¿Qué significa **errores de especificación frente a errores de código** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
double temperatura = 23.5;
if (temperatura > 30.0) {
    // Decisión que formará parte del algoritmo.
}
```

### 💻 Código completo previsto

- Ruta prevista: `C++/01_programar_cpp_y_el_proceso_de_construccion/01_que_significa_programar.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Recurso visual previsto

Esquema entrada → procesamiento → salida y estado interno.

- Ruta base prevista: `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/01_que_significa_programar.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

### 🔗 Conexiones

La noción de algoritmo se reutilizará en todas las wikis técnicas.

---

<a id="1-2-que-es-cpp-y-que-problemas-resuelve"></a>

## 1.2. Qué es C++ y qué problemas resuelve

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

C++ es un lenguaje compilado, de tipado estático y multiparadigma. Permite trabajar con abstracciones de alto nivel sin perder la posibilidad de controlar representación, tiempo de vida y costes de ejecución cuando el problema lo exige.

### Conceptos que deben quedar claros

- **tipado estático.**
- **compilación nativa.**
- **programación procedural, orientada a objetos y genérica.**
- **abstracciones de coste controlable.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Qué es C++ y qué problemas resuelve**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **tipado estático** en este contexto y qué garantía aporta?
- ¿Qué significa **compilación nativa** en este contexto y qué garantía aporta?
- ¿Qué significa **programación procedural, orientada a objetos y genérica** en este contexto y qué garantía aporta?
- ¿Qué significa **abstracciones de coste controlable** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
#include <iostream>

int main() {
    std::cout << "Hola, C++\n";
}
```

### Resultado esperado

```text
Hola, C++
```

### 💻 Código completo previsto

- Ruta prevista: `C++/01_programar_cpp_y_el_proceso_de_construccion/02_que_es_cpp_y_que_problemas_resuelve.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Recurso visual previsto

Mapa de capas: código C++ → biblioteca estándar → compilador → sistema.

- Ruta base prevista: `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/02_que_es_cpp_y_que_problemas_resuelve.png`

### 🎥 Vídeo previsto

Vídeo corto mostrando edición, compilación y ejecución del primer programa.

- Ruta base prevista: `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/02_que_es_cpp_y_que_problemas_resuelve.mp4`

### ✅ Buena práctica

Usar C++ moderno como punto de partida; no imitar patrones de C cuando la biblioteca estándar ofrece una abstracción mejor.

### ⚠️ Errores frecuentes

Pensar que C++ es simplemente 'C con clases' o que todo debe hacerse a bajo nivel.

---

<a id="1-3-historia-y-estandares-de-cpp"></a>

## 1.3. Historia y estándares de C++

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

El lenguaje ha evolucionado durante décadas. Para leer código real conviene reconocer C++98/03, la gran modernización de C++11 y las ampliaciones posteriores. Esta wiki toma C++20 como referencia didáctica y menciona versiones posteriores cuando ayudan a entender la evolución.

### Conceptos que deben quedar claros

- **C++98/03 como base histórica.**
- **C++11: move semantics, lambdas, smart pointers y mucho más.**
- **C++14/17: evolución incremental.**
- **C++20: concepts, ranges, coroutines y modules.**
- **versiones posteriores como contexto, no como requisito.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Historia y estándares de C++**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **C++98/03 como base histórica** en este contexto y qué garantía aporta?
- ¿Qué significa **C++11: move semantics, lambdas, smart pointers y mucho más** en este contexto y qué garantía aporta?
- ¿Qué significa **C++14/17: evolución incremental** en este contexto y qué garantía aporta?
- ¿Qué significa **C++20: concepts, ranges, coroutines y modules** en este contexto y qué garantía aporta?
- ¿Qué significa **versiones posteriores como contexto, no como requisito** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
static_assert(__cplusplus >= 202002L, "Esta demo requiere C++20");
```

### 💻 Código completo previsto

- Ruta prevista: `C++/01_programar_cpp_y_el_proceso_de_construccion/03_historia_y_estandares_de_cpp.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Recurso visual previsto

Línea temporal C++98 → C++11 → C++14 → C++17 → C++20 → estándares posteriores.

- Ruta base prevista: `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/03_historia_y_estandares_de_cpp.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas"></a>

## 1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

En Ubuntu utilizaremos principalmente G++. El compilador debe verse como una herramienta independiente del editor: cualquier editor puede producir el mismo archivo .cpp y la terminal permite construirlo de forma reproducible.

### Conceptos que deben quedar claros

- **g++ frente a gcc.**
- **comprobar versión.**
- **opciones -std, -Wall, -Wextra y -Wpedantic.**
- **directorios de trabajo y permisos de ejecución.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Preparar Ubuntu: GCC, G++ y herramientas básicas**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **g++ frente a gcc** en este contexto y qué garantía aporta?
- ¿Qué significa **comprobar versión** en este contexto y qué garantía aporta?
- ¿Qué significa **opciones -std, -Wall, -Wextra y -Wpedantic** en este contexto y qué garantía aporta?
- ¿Qué significa **directorios de trabajo y permisos de ejecución** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```bash
g++ --version

g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp -o programa
./programa
```

### 💻 Código completo previsto

- Ruta prevista: `C++/01_programar_cpp_y_el_proceso_de_construccion/04_preparar_ubuntu_gcc_g_y_herramientas_basicas.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Recurso visual previsto

Captura de terminal con versión, compilación limpia y ejecución.

- Ruta base prevista: `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/04_preparar_ubuntu_gcc_g_y_herramientas_basicas.png`

### 🎥 Vídeo previsto

Grabación propia: instalar/verificar G++, compilar y ejecutar desde una terminal limpia.

- Ruta base prevista: `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/04_preparar_ubuntu_gcc_g_y_herramientas_basicas.mp4`

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="1-5-primer-programa-y-funcion-main"></a>

## 1.5. Primer programa y función main

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Todo programa alojado de C++ tiene un punto de entrada main. En un ejemplo mínimo aparecen ya varios conceptos: una directiva include, un nombre cualificado de la biblioteca estándar, una llamada implícita al runtime y un valor de retorno al sistema.

### Conceptos que deben quedar claros

- **#include <iostream>.**
- **int main().**
- **std::cout.**
- **códigos de salida.**
- **caracteres de nueva línea.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Primer programa y función main**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **#include <iostream>** en este contexto y qué garantía aporta?
- ¿Qué significa **int main()** en este contexto y qué garantía aporta?
- ¿Qué significa **std::cout** en este contexto y qué garantía aporta?
- ¿Qué significa **códigos de salida** en este contexto y qué garantía aporta?
- ¿Qué significa **caracteres de nueva línea** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
#include <iostream>

int main() {
    std::cout << "Hola mundo\n";
    return 0;
}
```

### Resultado esperado

```text
Hola mundo
```

### 💻 Código completo previsto

- Ruta prevista: `C++/01_programar_cpp_y_el_proceso_de_construccion/05_primer_programa_y_funcion_main.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/01_programar_cpp_y_el_proceso_de_construccion/05_primer_programa_y_funcion_main.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir '\n' cuando no se necesita forzar un flush.

### ⚠️ Errores frecuentes

Copiar `using namespace std;` en todos los ejemplos sin comprender sus efectos.

---

<a id="1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado"></a>

## 1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Un archivo fuente no se ejecuta directamente. De forma simplificada pasa por preprocesado, traducción a código objeto y enlazado. Entender esta cadena permite diagnosticar por qué un error de compilación es distinto de un error de linker.

### Conceptos que deben quedar claros

- **translation unit.**
- **archivo objeto .o.**
- **símbolos.**
- **linker.**
- **bibliotecas.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **De .cpp a ejecutable: preprocesado, compilación y enlazado**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **translation unit** en este contexto y qué garantía aporta?
- ¿Qué significa **archivo objeto .o** en este contexto y qué garantía aporta?
- ¿Qué significa **símbolos** en este contexto y qué garantía aporta?
- ¿Qué significa **linker** en este contexto y qué garantía aporta?
- ¿Qué significa **bibliotecas** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```bash
g++ -std=c++20 -c main.cpp -o main.o
g++ main.o -o programa
./programa
```

### 💻 Código completo previsto

- Ruta prevista: `C++/01_programar_cpp_y_el_proceso_de_construccion/06_de_cpp_a_ejecutable_preprocesado_compilacion_y_enlazado.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Recurso visual previsto

Mermaid detallado .cpp → preprocesador → compilador → .o → linker → ejecutable.

- Ruta base prevista: `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/06_de_cpp_a_ejecutable_preprocesado_compilacion_y_enlazado.png`

### 🎥 Vídeo previsto

Vídeo de terminal generando primero main.o y después el ejecutable.

- Ruta base prevista: `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/06_de_cpp_a_ejecutable_preprocesado_compilacion_y_enlazado.mp4`

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="1-7-comentarios-formato-y-legibilidad"></a>

## 1.7. Comentarios, formato y legibilidad

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

La legibilidad no es un adorno: el código se lee muchas más veces de las que se escribe. Los comentarios deben explicar intención, restricciones o decisiones; no repetir literalmente lo que una instrucción ya expresa.

### Conceptos que deben quedar claros

- **// y /* ... */.**
- **indentación consistente.**
- **nombres expresivos.**
- **comentarios sobre el porqué.**
- **evitar código comentado permanentemente.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Comentarios, formato y legibilidad**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **// y /* ... */** en este contexto y qué garantía aporta?
- ¿Qué significa **indentación consistente** en este contexto y qué garantía aporta?
- ¿Qué significa **nombres expresivos** en este contexto y qué garantía aporta?
- ¿Qué significa **comentarios sobre el porqué** en este contexto y qué garantía aporta?
- ¿Qué significa **evitar código comentado permanentemente** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
// Límite físico del actuador; no superar este valor.
constexpr double velocidad_maxima = 2.0;
```

### 💻 Código completo previsto

- Ruta prevista: `C++/01_programar_cpp_y_el_proceso_de_construccion/07_comentarios_formato_y_legibilidad.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/01_programar_cpp_y_el_proceso_de_construccion/07_comentarios_formato_y_legibilidad.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Nombrar variables y funciones de forma que el comentario pueda centrarse en la intención.

### ⚠️ Errores frecuentes

Comentarios desactualizados, abreviaturas crípticas y bloques gigantes sin funciones.

---

## 🧠 Qué deberías saber después del apartado 1

- [ ] Puedo explicar **Qué significa programar** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Qué es C++ y qué problemas resuelve** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Historia y estándares de C++** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Preparar Ubuntu: GCC, G++ y herramientas básicas** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Primer programa y función main** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **De .cpp a ejecutable: preprocesado, compilación y enlazado** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Comentarios, formato y legibilidad** con mis propias palabras y reconocerlo en código.

[⬆️ Volver al mapa del apartado](#1-programar-cpp-y-el-proceso-de-construccion)

---

<a id="2-objetos-tipos-variables-expresiones-y-entrada-salida"></a>

# 2. Objetos, tipos, variables, expresiones y entrada/salida

C++ razona constantemente en términos de tipos y objetos. Este bloque establece la base para comprender qué se almacena, cómo se inicializa, qué operaciones son válidas y cuándo una conversión puede perder información.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    ROOT(["C++"]) --> C2["2. Objetos, tipos, variables, expresiones y entrada/salida"]
    C2 --> C2_1["2.1. Objeto, valor, tipo y variable"]
    C2 --> C2_2["2.2. Tipos fundamentales"]
    C2_1 -. progresión .-> C2_2
    C2 --> C2_3["2.3. Declaración, definición e inicialización"]
    C2_2 -. progresión .-> C2_3
    C2 --> C2_4["2.4. Literales y sufijos"]
    C2_3 -. progresión .-> C2_4
    C2 --> C2_5["2.5. const, constexpr, consteval y constinit"]
    C2_4 -. progresión .-> C2_5
    C2 --> C2_6["2.6. auto, decltype y deducción de tipos"]
    C2_5 -. progresión .-> C2_6
    C2 --> C2_7["2.7. Operadores, precedencia y cortocircuito"]
    C2_6 -. progresión .-> C2_7
    C2 --> C2_8["2.8. Conversiones y casts"]
    C2_7 -. progresión .-> C2_8
    C2 --> C2_9["2.9. Entrada, salida y std::string"]
    C2_8 -. progresión .-> C2_9
    C2 --> C2_10["2.10. Enumeraciones, enum class y alias de tipo"]
    C2_9 -. progresión .-> C2_10
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class ROOT root;
    class C2 section;
    click C2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-objetos-tipos-variables-expresiones-y-entrada-salida" "Ir al apartado 2"
    click C2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-1-objeto-valor-tipo-y-variable" "Ir a 2.1"
    click C2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-2-tipos-fundamentales" "Ir a 2.2"
    click C2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-3-declaracion-definicion-e-inicializacion" "Ir a 2.3"
    click C2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-4-literales-y-sufijos" "Ir a 2.4"
    click C2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-5-const-constexpr-consteval-y-constinit" "Ir a 2.5"
    click C2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-6-auto-decltype-y-deduccion-de-tipos" "Ir a 2.6"
    click C2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-7-operadores-precedencia-y-cortocircuito" "Ir a 2.7"
    click C2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-8-conversiones-y-casts" "Ir a 2.8"
    click C2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-9-entrada-salida-y-std-string" "Ir a 2.9"
    click C2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-10-enumeraciones-enum-class-y-alias-de-tipo" "Ir a 2.10"
```

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/)
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/)
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html)
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html)
- [cppreference — Fundamental types](https://en.cppreference.com/w/cpp/language/types)
- [cppreference — Initialization](https://en.cppreference.com/w/cpp/language/initialization)
- [cppreference — Expressions](https://en.cppreference.com/w/cpp/language/expressions)

<a id="2-1-objeto-valor-tipo-y-variable"></a>

## 2.1. Objeto, valor, tipo y variable

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Una variable es un nombre asociado a un objeto; el objeto tiene un tipo y en cada instante posee un valor y un tiempo de vida. Separar estos conceptos evita confundir el nombre escrito en el código con los bytes reales que existen durante la ejecución.

### Conceptos que deben quedar claros

- **identidad del objeto.**
- **tipo estático.**
- **valor almacenado.**
- **nombre y ámbito.**
- **tiempo de vida.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Objeto, valor, tipo y variable**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **identidad del objeto** en este contexto y qué garantía aporta?
- ¿Qué significa **tipo estático** en este contexto y qué garantía aporta?
- ¿Qué significa **valor almacenado** en este contexto y qué garantía aporta?
- ¿Qué significa **nombre y ámbito** en este contexto y qué garantía aporta?
- ¿Qué significa **tiempo de vida** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
int numero_motores = 4;
double velocidad = 1.25;
bool activo = true;
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/01_objeto_valor_tipo_y_variable.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/01_objeto_valor_tipo_y_variable.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-2-tipos-fundamentales"></a>

## 2.2. Tipos fundamentales

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Los tipos fundamentales cubren booleanos, caracteres, enteros y coma flotante. No debe asumirse un tamaño exacto salvo que el estándar o un tipo de anchura fija lo garantice; para límites se utiliza std::numeric_limits.

### Conceptos que deben quedar claros

- **bool.**
- **char y variantes.**
- **signed/unsigned.**
- **short/int/long/long long.**
- **float/double/long double.**
- **std::size_t.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Tipos fundamentales**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **bool** en este contexto y qué garantía aporta?
- ¿Qué significa **char y variantes** en este contexto y qué garantía aporta?
- ¿Qué significa **signed/unsigned** en este contexto y qué garantía aporta?
- ¿Qué significa **short/int/long/long long** en este contexto y qué garantía aporta?
- ¿Qué significa **float/double/long double** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
#include <limits>
#include <iostream>

int main() {
    std::cout << std::numeric_limits<int>::max() << "\n";
}
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/02_tipos_fundamentales.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Recurso visual previsto

Tabla propia con categorías, propósito y ejemplos, evitando prometer tamaños dependientes de plataforma.

- Ruta base prevista: `C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/02_tipos_fundamentales.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-3-declaracion-definicion-e-inicializacion"></a>

## 2.3. Declaración, definición e inicialización

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Inicializar un objeto en el momento de crearlo reduce estados inválidos. C++ ofrece varias formas de inicialización; la inicialización con llaves es especialmente útil para detectar conversiones estrechantes.

### Conceptos que deben quedar claros

- **default-initialization.**
- **value-initialization.**
- **direct initialization.**
- **list initialization.**
- **narrowing.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Declaración, definición e inicialización**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **default-initialization** en este contexto y qué garantía aporta?
- ¿Qué significa **value-initialization** en este contexto y qué garantía aporta?
- ¿Qué significa **direct initialization** en este contexto y qué garantía aporta?
- ¿Qué significa **list initialization** en este contexto y qué garantía aporta?
- ¿Qué significa **narrowing** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
int a = 10;
int b{20};
double c{3.5};
// int d{3.5}; // error: narrowing
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/03_declaracion_definicion_e_inicializacion.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/03_declaracion_definicion_e_inicializacion.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Inicializar siempre que sea posible y preferir estados válidos desde la construcción.

### ⚠️ Errores frecuentes

Declarar una variable y asignarla mucho después sin necesidad.

---

<a id="2-4-literales-y-sufijos"></a>

## 2.4. Literales y sufijos

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Los literales escriben valores directamente en el código. Su forma determina un tipo inicial: 42 suele ser int, 3.14 suele ser double y los sufijos permiten expresar intenciones diferentes.

### Conceptos que deben quedar claros

- **literales enteros.**
- **binario/hexadecimal.**
- **separadores de dígitos.**
- **float f.**
- **caracteres y cadenas.**
- **nullptr.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Literales y sufijos**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **literales enteros** en este contexto y qué garantía aporta?
- ¿Qué significa **binario/hexadecimal** en este contexto y qué garantía aporta?
- ¿Qué significa **separadores de dígitos** en este contexto y qué garantía aporta?
- ¿Qué significa **float f** en este contexto y qué garantía aporta?
- ¿Qué significa **caracteres y cadenas** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
auto mascara = 0b1010'0101;
auto radio = 0.05f;
auto nombre = "robot";
auto sin_objeto = nullptr;
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/04_literales_y_sufijos.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/04_literales_y_sufijos.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-5-const-constexpr-consteval-y-constinit"></a>

## 2.5. const, constexpr, consteval y constinit

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Estas palabras no significan lo mismo. const impide modificar mediante ese acceso; constexpr permite uso en expresiones constantes cuando se cumplen las reglas; consteval obliga a evaluación en compilación; constinit exige inicialización estática constante sin volver constante al objeto.

### Conceptos que deben quedar claros

- **const-correctness.**
- **constexpr variables y funciones.**
- **consteval C++20.**
- **constinit C++20.**
- **diferencia entre inmutabilidad y evaluación en compilación.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **const, constexpr, consteval y constinit**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **const-correctness** en este contexto y qué garantía aporta?
- ¿Qué significa **constexpr variables y funciones** en este contexto y qué garantía aporta?
- ¿Qué significa **consteval C++20** en este contexto y qué garantía aporta?
- ¿Qué significa **constinit C++20** en este contexto y qué garantía aporta?
- ¿Qué significa **diferencia entre inmutabilidad y evaluación en compilación** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
constexpr double cuadrado(double x) { return x * x; }
consteval int id_fijo() { return 42; }

constexpr auto area = cuadrado(3.0);
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/05_const_constexpr_consteval_y_constinit.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Recurso visual previsto

Diagrama que separe «no modificable» de «conocido en compilación».

- Ruta base prevista: `C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/05_const_constexpr_consteval_y_constinit.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-6-auto-decltype-y-deduccion-de-tipos"></a>

## 2.6. auto, decltype y deducción de tipos

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

La deducción evita repetir tipos largos, pero el tipo no desaparece. auto deduce a partir del inicializador; decltype permite preguntar por el tipo de una expresión siguiendo reglas específicas.

### Conceptos que deben quedar claros

- **auto.**
- **auto& y const auto&.**
- **decltype.**
- **decltype(auto).**
- **cuándo la deducción mejora o empeora legibilidad.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **auto, decltype y deducción de tipos**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **auto** en este contexto y qué garantía aporta?
- ¿Qué significa **auto& y const auto&** en este contexto y qué garantía aporta?
- ¿Qué significa **decltype** en este contexto y qué garantía aporta?
- ¿Qué significa **decltype(auto)** en este contexto y qué garantía aporta?
- ¿Qué significa **cuándo la deducción mejora o empeora legibilidad** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
std::vector<int> datos{1, 2, 3};
auto it = datos.begin();
const auto& primero = datos.front();
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/06_auto_decltype_y_deduccion_de_tipos.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/06_auto_decltype_y_deduccion_de_tipos.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-7-operadores-precedencia-y-cortocircuito"></a>

## 2.7. Operadores, precedencia y cortocircuito

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Las expresiones combinan operadores y operandos. La precedencia decide agrupación sintáctica, pero no debe utilizarse como sustituto de claridad. && y || cortocircuitan, lo que permite proteger accesos posteriores.

### Conceptos que deben quedar claros

- **aritméticos.**
- **comparación.**
- **lógicos.**
- **asignación compuesta.**
- **incremento.**
- **precedencia.**
- **short-circuit.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Operadores, precedencia y cortocircuito**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **aritméticos** en este contexto y qué garantía aporta?
- ¿Qué significa **comparación** en este contexto y qué garantía aporta?
- ¿Qué significa **lógicos** en este contexto y qué garantía aporta?
- ¿Qué significa **asignación compuesta** en este contexto y qué garantía aporta?
- ¿Qué significa **incremento** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
if (sensor != nullptr && sensor->valido()) {
    // La segunda parte solo se evalúa si sensor no es nulo.
}
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/07_operadores_precedencia_y_cortocircuito.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/07_operadores_precedencia_y_cortocircuito.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Usar paréntesis cuando mejoren lectura aunque la precedencia ya sea correcta.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-8-conversiones-y-casts"></a>

## 2.8. Conversiones y casts

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

C++ realiza algunas conversiones implícitas, pero las conversiones explícitas deben expresar intención. static_cast cubre muchas conversiones verificables; dynamic_cast se asocia al polimorfismo; const_cast y reinterpret_cast son herramientas de uso mucho más delicado.

### Conceptos que deben quedar claros

- **promociones.**
- **narrowing.**
- **static_cast.**
- **dynamic_cast.**
- **const_cast.**
- **reinterpret_cast.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Conversiones y casts**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **promociones** en este contexto y qué garantía aporta?
- ¿Qué significa **narrowing** en este contexto y qué garantía aporta?
- ¿Qué significa **static_cast** en este contexto y qué garantía aporta?
- ¿Qué significa **dynamic_cast** en este contexto y qué garantía aporta?
- ¿Qué significa **const_cast** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
double distancia = 3.75;
int metros = static_cast<int>(distancia);
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/08_conversiones_y_casts.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/08_conversiones_y_casts.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Usar casts estilo C porque ocultan qué clase de conversión se está solicitando.

---

<a id="2-9-entrada-salida-y-std-string"></a>

## 2.9. Entrada, salida y std::string

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

La entrada/salida formateada básica se realiza con streams. La entrada externa siempre puede fallar y debe validarse. Para texto de propósito general, std::string gestiona almacenamiento y tamaño automáticamente.

### Conceptos que deben quedar claros

- **std::cout/std::cerr.**
- **std::cin.**
- **estado de stream.**
- **std::string.**
- **std::getline.**
- **mezcla de >> y getline.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Entrada, salida y std::string**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **std::cout/std::cerr** en este contexto y qué garantía aporta?
- ¿Qué significa **std::cin** en este contexto y qué garantía aporta?
- ¿Qué significa **estado de stream** en este contexto y qué garantía aporta?
- ¿Qué significa **std::string** en este contexto y qué garantía aporta?
- ¿Qué significa **std::getline** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
#include <iostream>
#include <string>

int main() {
    std::string nombre;
    std::cout << "Nombre: ";
    std::getline(std::cin, nombre);
    std::cout << "Hola, " << nombre << "\n";
}
```

### Resultado esperado

```text
Nombre: Ada
Hola, Ada
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/09_entrada_salida_y_std_string.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/09_entrada_salida_y_std_string.png`

### 🎥 Vídeo previsto

Vídeo propio de terminal introduciendo datos válidos e inválidos para observar el estado del stream.

- Ruta base prevista: `C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/09_entrada_salida_y_std_string.mp4`

### ✅ Buena práctica

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

### ⚠️ Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-10-enumeraciones-enum-class-y-alias-de-tipo"></a>

## 2.10. Enumeraciones, enum class y alias de tipo

> **Nivel orientativo:** 🟢 Básico

### Idea y objetivo

Las enumeraciones representan conjuntos cerrados de valores con nombre. enum class evita conversiones implícitas no deseadas y mantiene los enumeradores dentro de su ámbito. Los alias con using permiten dar nombres de dominio a tipos complejos sin crear un tipo nuevo.

### Conceptos que deben quedar claros

- **enum frente a enum class.**
- **underlying type.**
- **scoped enumerators.**
- **using Alias = Tipo.**
- **alias no crea un tipo distinto.**

### Cómo razonar sobre este concepto

Al leer código relacionado con **Enumeraciones, enum class y alias de tipo**, no basta con reconocer la sintaxis. Hay que identificar qué objetos participan, qué tipo tiene cada expresión, qué operaciones están permitidas y qué ocurre con el tiempo de vida de los datos.

Preguntas de comprobación:

- ¿Qué significa **enum frente a enum class** en este contexto y qué garantía aporta?
- ¿Qué significa **underlying type** en este contexto y qué garantía aporta?
- ¿Qué significa **scoped enumerators** en este contexto y qué garantía aporta?
- ¿Qué significa **using Alias = Tipo** en este contexto y qué garantía aporta?
- ¿Qué significa **alias no crea un tipo distinto** en este contexto y qué garantía aporta?

Cuando una regla dependa de la implementación, la plataforma o el compilador, se indicará explícitamente. La wiki evita convertir observaciones de GCC/Linux en reglas universales del estándar.

### Fragmento mínimo

```cpp
enum class Modo { manual, automatico, emergencia };
using Metros = double;
Modo modo = Modo::manual;
```

### 💻 Código completo previsto

- Ruta prevista: `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/10_enumeraciones_enum_class_y_alias_de_tipo.cpp`
- Se creará al desarrollar este subapartado en el repositorio.
- La página conservará un fragmento didáctico y enlazará al código completo cuando exista.

### 🖼️ Imagen / diagrama

No se fuerza una imagen si no añade información. Si aparece un resultado visual útil durante la implementación, se guardará en:

`C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/10_enumeraciones_enum_class_y_alias_de_tipo.png`

### 🎥 Vídeo

No es necesario por defecto. Se añadirá cuando una ejecución, animación o interacción temporal aporte más que texto e imagen estática.

### ✅ Buena práctica

Preferir enum class para estados discretos salvo una razón concreta para usar una enumeración no scoped.

### ⚠️ Errores frecuentes

Representar estados con enteros mágicos como 0, 1 y 2 cuando existe un conjunto cerrado de opciones.

---

## 🧠 Qué deberías saber después del apartado 2

- [ ] Puedo explicar **Objeto, valor, tipo y variable** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Tipos fundamentales** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Declaración, definición e inicialización** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Literales y sufijos** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **const, constexpr, consteval y constinit** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **auto, decltype y deducción de tipos** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Operadores, precedencia y cortocircuito** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Conversiones y casts** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Entrada, salida y std::string** con mis propias palabras y reconocerlo en código.
- [ ] Puedo explicar **Enumeraciones, enum class y alias de tipo** con mis propias palabras y reconocerlo en código.

[⬆️ Volver al mapa del apartado](#2-objetos-tipos-variables-expresiones-y-entrada-salida)

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [C++ (2) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B-(2))

La siguiente página comienza con:

- **3. Control de flujo, ámbito y decisiones**
- **3.1. if, else y condiciones**

[⬆️ Volver al índice maestro](#indice)  \
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B)
