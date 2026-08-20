<a id="inicio"></a>

# C++

> Curso completo de **C++ desde cero hasta nivel avanzado**, diseñado como base de programación para el resto de repositorios y wikis del proyecto.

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
| Biblioteca estándar | STL, ranges, utilities, filesystem, chrono, etc. |
| Biblioteca externa tratada | Eigen |
| Otras disciplinas | Se enlazan, pero no se duplican ROS 2, OpenCV, concurrencia ni teoría de algoritmos |

---

## 🧭 Antes de leer esta hoja

No se presupone experiencia previa programando. La progresión comienza explicando qué es un programa, cómo se construye un ejecutable y cómo C++ representa tipos y objetos.

La referencia principal es **C++20**. Las construcciones históricas se explican cuando son necesarias para comprender código existente o el modelo del lenguaje, pero la forma recomendada será la idiomática de C++ moderno.

Los ejemplos completos, imágenes y vídeos se crearán posteriormente en el repositorio `Programacion`. Cuando un recurso sea necesario, el subapartado ya describe **qué deberá mostrar** y **dónde se almacenará**, sin inventar enlaces a archivos todavía inexistentes.

---

<a id="indice"></a>

## 📑 Índice general

1. **[Programar, C++ y el proceso de construcción](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-programar-cpp-y-el-proceso-de-construccion)**
   - [1.1. Qué significa programar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-que-significa-programar)
   - [1.2. Qué es C++ y qué problemas resuelve](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-que-es-cpp-y-que-problemas-resuelve)
   - [1.3. Historia y estándares de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-historia-y-estandares-de-cpp)
   - [1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas)
   - [1.5. Primer programa y función main](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-5-primer-programa-y-funcion-main)
   - [1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado)
   - [1.7. Comentarios, formato y legibilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-7-comentarios-formato-y-legibilidad)
2. **[Objetos, tipos, variables, expresiones y entrada/salida](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-objetos-tipos-variables-expresiones-y-entrada-salida)**
   - [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable)
   - [2.2. Tipos fundamentales](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-tipos-fundamentales)
   - [2.3. Declaración, definición e inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-3-declaracion-definicion-e-inicializacion)
   - [2.4. Literales y sufijos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-4-literales-y-sufijos)
   - [2.5. const, constexpr, consteval y constinit](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-const-constexpr-consteval-y-constinit)
   - [2.6. auto, decltype y deducción de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-6-auto-decltype-y-deduccion-de-tipos)
   - [2.7. Operadores, precedencia y cortocircuito](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-7-operadores-precedencia-y-cortocircuito)
   - [2.8. Conversiones y casts](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-8-conversiones-y-casts)
   - [2.9. Entrada, salida y std::string](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-entrada-salida-y-std-string)
   - [2.10. Enumeraciones, enum class y alias de tipo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-enumeraciones-enum-class-y-alias-de-tipo)
3. **[Control de flujo, ámbito y decisiones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-control-de-flujo-ambito-y-decisiones)**
   - [3.1. if, else y condiciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-1-if-else-y-condiciones)
   - [3.2. switch y estados discretos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-2-switch-y-estados-discretos)
   - [3.3. for, while y do-while](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-3-for-while-y-do-while)
   - [3.4. range-for, break y continue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-range-for-break-y-continue)
   - [3.5. Ámbito de bloque y vida local](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-5-ambito-de-bloque-y-vida-local)
4. **[Funciones, interfaces y descomposición del programa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-funciones-interfaces-y-descomposicion-del-programa)**
   - [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones)
   - [4.2. Parámetros por valor](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-2-parametros-por-valor)
   - [4.3. Referencias y const reference como parámetros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-3-referencias-y-const-reference-como-parametros)
   - [4.4. Valores de retorno y múltiples resultados](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-4-valores-de-retorno-y-multiples-resultados)
   - [4.5. Sobrecarga y argumentos por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-5-sobrecarga-y-argumentos-por-defecto)
   - [4.6. Funciones inline, constexpr y noexcept](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-6-funciones-inline-constexpr-y-noexcept)
   - [4.7. Punteros a función, lambdas y std::function](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-punteros-a-funcion-lambdas-y-std-function)
   - [4.8. Recursión](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-8-recursion)
5. **[Referencias, punteros, arrays y tiempo de vida](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-referencias-punteros-arrays-y-tiempo-de-vida)**
   - [5.1. Direcciones, referencias y alias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias)
   - [5.2. Punteros y nullptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-punteros-y-nullptr)
   - [5.3. Arrays nativos y aritmética de punteros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-arrays-nativos-y-aritmetica-de-punteros)
   - [5.4. std::array, std::vector y std::span como alternativas modernas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-std-array-std-vector-y-std-span-como-alternativas-modernas)
   - [5.5. Duración de almacenamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-5-duracion-de-almacenamiento)
   - [5.6. Tiempo de vida y referencias colgantes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-tiempo-de-vida-y-referencias-colgantes)
   - [5.7. new/delete y por qué no son el estilo por defecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-7-new-delete-y-por-que-no-son-el-estilo-por-defecto)
   - [5.8. Memoria contigua, sizeof y alignof](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-memoria-contigua-sizeof-y-alignof)
   - [5.9. Modelo mental de ownership](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-modelo-mental-de-ownership)
6. **[Clases, objetos y diseño orientado a objetos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-clases-objetos-y-diseno-orientado-a-objetos)**
   - [6.1. class, struct, miembros y encapsulación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-class-struct-miembros-y-encapsulacion)
   - [6.2. Constructores y listas de inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-constructores-y-listas-de-inicializacion)
   - [6.3. Destructores y RAII dentro de una clase](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-destructores-y-raii-dentro-de-una-clase)
   - [6.4. this, métodos const, static y friend](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-4-this-metodos-const-static-y-friend)
   - [6.5. Sobrecarga de operadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-5-sobrecarga-de-operadores)
   - [6.6. Herencia y relación is-a](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-herencia-y-relacion-is-a)
   - [6.7. Polimorfismo dinámico y funciones virtuales](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-polimorfismo-dinamico-y-funciones-virtuales)
   - [6.8. Object slicing y copias a través de la base](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-8-object-slicing-y-copias-a-traves-de-la-base)
   - [6.9. Herencia múltiple, interfaces y virtual inheritance](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-herencia-multiple-interfaces-y-virtual-inheritance)
   - [6.10. Composición, dependencia y diseño de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-10-composicion-dependencia-y-diseno-de-tipos)
   - [6.11. PImpl, ocultación de implementación y estabilidad de interfaces](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-11-pimpl-ocultacion-de-implementacion-y-estabilidad-de-interfaces)
7. **[Copy/move, RAII y gestión moderna de recursos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-copy-move-raii-y-gestion-moderna-de-recursos)**
   - [7.1. Special member functions y Rule of Zero/Three/Five](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five)
   - [7.2. Semántica de copia](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-semantica-de-copia)
   - [7.3. Semántica de movimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-semantica-de-movimiento)
   - [7.4. RAII más allá de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-raii-mas-alla-de-memoria)
   - [7.5. std::unique_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-5-std-unique-ptr)
   - [7.6. std::shared_ptr y std::weak_ptr](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-6-std-shared-ptr-y-std-weak-ptr)
   - [7.7. Exception safety y recursos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-exception-safety-y-recursos)
8. **[Biblioteca estándar: contenedores, utilidades y vocabulario](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-biblioteca-estandar-contenedores-utilidades-y-vocabulario)**
   - [8.1. std::string y std::string_view](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-1-std-string-y-std-string-view)
   - [8.2. std::array y std::vector](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-std-array-y-std-vector)
   - [8.3. deque, list y forward_list](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-deque-list-y-forward-list)
   - [8.4. map, unordered_map, set y unordered_set](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-map-unordered-map-set-y-unordered-set)
   - [8.5. stack, queue y priority_queue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-5-stack-queue-y-priority-queue)
   - [8.6. pair, tuple y structured bindings](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-6-pair-tuple-y-structured-bindings)
   - [8.7. optional, variant y any](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-7-optional-variant-y-any)
   - [8.8. chrono, filesystem y random](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-8-chrono-filesystem-y-random)
   - [8.9. numeric, limits, bitset y utilidades numéricas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-9-numeric-limits-bitset-y-utilidades-numericas)
   - [8.10. Vistas no propietarias y lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-vistas-no-propietarias-y-lifetime)
   - [8.11. Ficheros, streams y formateo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-ficheros-streams-y-formateo)
9. **[Iteradores, algoritmos, lambdas y ranges](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-iteradores-algoritmos-lambdas-y-ranges)**
   - [9.1. Modelo de iteradores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores)
   - [9.2. Algoritmos no modificadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-algoritmos-no-modificadores)
   - [9.3. Algoritmos modificadores y ordenación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-algoritmos-modificadores-y-ordenacion)
   - [9.4. Lambdas en profundidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-lambdas-en-profundidad)
   - [9.5. Ranges C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-ranges-cpp20)
   - [9.6. Views y evaluación perezosa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-views-y-evaluacion-perezosa)
   - [9.7. Complejidad y elección de herramientas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-7-complejidad-y-eleccion-de-herramientas)
10. **[Templates, concepts y metaprogramación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-templates-concepts-y-metaprogramacion)**
   - [10.1. Function templates y class templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates)
   - [10.2. Deducción, CTAD y deduction guides](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-2-deduccion-ctad-y-deduction-guides)
   - [10.3. Especialización y partial specialization](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-3-especializacion-y-partial-specialization)
   - [10.4. Parameter packs y variadic templates](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-parameter-packs-y-variadic-templates)
   - [10.5. Fold expressions](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-5-fold-expressions)
   - [10.6. Type traits y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-6-type-traits-y-programacion-en-compilacion)
   - [10.7. SFINAE y std::enable_if](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-sfinae-y-std-enable-if)
   - [10.8. Concepts y requires](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-concepts-y-requires)
   - [10.9. Perfect forwarding y std::forward](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-perfect-forwarding-y-std-forward)
   - [10.10. Metaprogramación avanzada, CRTP y técnicas de diseño](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-10-metaprogramacion-avanzada-crtp-y-tecnicas-de-diseno)
11. **[Preprocesador, translation units, linkage y organización física](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-preprocesador-translation-units-linkage-y-organizacion-fisica)**
   - [11.1. Preprocesador y directivas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-1-preprocesador-y-directivas)
   - [11.2. Headers, include guards y pragma once](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-2-headers-include-guards-y-pragma-once)
   - [11.3. Translation units](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-translation-units)
   - [11.4. Declaración, definición y ODR](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-4-declaracion-definicion-y-odr)
   - [11.5. Linkage: internal, external y nombres](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-linkage-internal-external-y-nombres)
   - [11.6. Namespaces y ADL](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-6-namespaces-y-adl)
   - [11.7. Separar .hpp y .cpp](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-separar-hpp-y-cpp)
   - [11.8. Bibliotecas estáticas, compartidas y ABI](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-8-bibliotecas-estaticas-compartidas-y-abi)
   - [11.9. Modules C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-modules-cpp20)
12. **[Errores, excepciones, contratos y comportamiento indefinido](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-errores-excepciones-contratos-y-comportamiento-indefinido)**
   - [12.1. Errores de compilación, linker, runtime y lógica](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-errores-de-compilacion-linker-runtime-y-logica)
   - [12.2. Excepciones: throw, try y catch](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-2-excepciones-throw-try-y-catch)
   - [12.3. noexcept y destructores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-noexcept-y-destructores)
   - [12.4. Errores esperables: optional, códigos y tipos de resultado](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-4-errores-esperables-optional-codigos-y-tipos-de-resultado)
   - [12.5. assert y precondiciones internas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-5-assert-y-precondiciones-internas)
   - [12.6. Undefined, unspecified e implementation-defined](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-undefined-unspecified-e-implementation-defined)
   - [12.7. Errores de memoria y sanitizers como conexión](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-errores-de-memoria-y-sanitizers-como-conexion)
13. **[Modelo avanzado del lenguaje y C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-modelo-avanzado-del-lenguaje-y-cpp20)**
   - [13.1. lvalue, xvalue, prvalue y glvalue](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue)
   - [13.2. Rvalue references y reference collapsing](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-rvalue-references-y-reference-collapsing)
   - [13.3. std::move, std::forward y perfect forwarding](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-std-move-std-forward-y-perfect-forwarding)
   - [13.4. Temporales, lifetime extension y dangling](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-temporales-lifetime-extension-y-dangling)
   - [13.5. Copy elision y RVO](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-copy-elision-y-rvo)
   - [13.6. Object representation, padding y alineamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-object-representation-padding-y-alineamiento)
   - [13.7. Aliasing, reinterpret_cast y acceso a bytes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-7-aliasing-reinterpret-cast-y-acceso-a-bytes)
   - [13.8. Placement new y gestión manual de lifetime](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-placement-new-y-gestion-manual-de-lifetime)
   - [13.9. constexpr avanzada y programación en compilación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-9-constexpr-avanzada-y-programacion-en-compilacion)
   - [13.10. Coroutines C++20](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-coroutines-cpp20)
   - [13.11. Attributes y metainformación del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-11-attributes-y-metainformacion-del-compilador)
   - [13.12. Spaceship operator <=> y comparaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-12-spaceship-operator-y-comparaciones)
   - [13.13. User-defined literals](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-13-user-defined-literals)
   - [13.14. Unions, bit-fields, endianness y representación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-14-unions-bit-fields-endianness-y-representacion)
   - [13.15. Allocators, std::pmr y estrategias de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-allocators-std-pmr-y-estrategias-de-memoria)
   - [13.16. volatile y acceso a hardware: qué garantiza y qué no](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-16-volatile-y-acceso-a-hardware-que-garantiza-y-que-no)
14. **[Compiladores, CMake y estructura de proyectos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-compiladores-cmake-y-estructura-de-proyectos)**
   - [14.1. Opciones de compilación útiles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles)
   - [14.2. Estructura src/include/tests](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-estructura-src-include-tests)
   - [14.3. CMake mínimo y targets](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-cmake-minimo-y-targets)
   - [14.4. Bibliotecas con add_library](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-4-bibliotecas-con-add-library)
   - [14.5. PUBLIC, PRIVATE e INTERFACE](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-public-private-e-interface)
   - [14.6. Configure, build y generators](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-configure-build-y-generators)
   - [14.7. Dependencias externas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-7-dependencias-externas)
   - [14.8. Instalación, export y paquetes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-8-instalacion-export-y-paquetes)
15. **[Debugging, sanitizers, análisis estático y testing](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-debugging-sanitizers-analisis-estatico-y-testing)**
   - [15.1. Warnings como primera línea de defensa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa)
   - [15.2. GDB: breakpoints, step, backtrace y variables](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-gdb-breakpoints-step-backtrace-y-variables)
   - [15.3. AddressSanitizer y UBSan](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-addresssanitizer-y-ubsan)
   - [15.4. Valgrind como herramienta complementaria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-4-valgrind-como-herramienta-complementaria)
   - [15.5. clang-format y clang-tidy](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-5-clang-format-y-clang-tidy)
   - [15.6. GoogleTest: unidades y fixtures](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-googletest-unidades-y-fixtures)
   - [15.7. CTest e integración con CMake](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-ctest-e-integracion-con-cmake)
   - [15.8. Diseño para testabilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-8-diseno-para-testabilidad)
16. **[Eigen y consumo de bibliotecas externas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-eigen-y-consumo-de-bibliotecas-externas)**
   - [16.1. Qué aporta una biblioteca externa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-1-que-aporta-una-biblioteca-externa)
   - [16.2. Eigen como biblioteca header-only](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-eigen-como-biblioteca-header-only)
   - [16.3. Operaciones básicas con Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-operaciones-basicas-con-eigen)
   - [16.4. Alineamiento, expresiones y temporales en Eigen](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-alineamiento-expresiones-y-temporales-en-eigen)
   - [16.5. Integración con CMake](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-integracion-con-cmake)
17. **[Rendimiento, coste y diseño eficiente](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-rendimiento-coste-y-diseno-eficiente)**
   - [17.1. Medir antes de optimizar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar)
   - [17.2. Copias, movimientos y asignaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-2-copias-movimientos-y-asignaciones)
   - [17.3. Capacidad y reservas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-3-capacidad-y-reservas)
   - [17.4. Localidad de memoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-localidad-de-memoria)
   - [17.5. Optimización del compilador](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-5-optimizacion-del-compilador)
   - [17.6. Assembly como herramienta puntual](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-assembly-como-herramienta-puntual)
   - [17.7. Zero-cost abstractions como objetivo de diseño](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-7-zero-cost-abstractions-como-objetivo-de-diseno)
   - [17.8. Rendimiento frente a seguridad y mantenibilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-rendimiento-frente-a-seguridad-y-mantenibilidad)
18. **[Proyecto integrador, mapa de códigos y conexiones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-proyecto-integrador-mapa-de-codigos-y-conexiones)**
   - [18.1. Proyecto final: simulador de robot 2D en C++ puro](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-proyecto-final-simulador-de-robot-2d-en-cpp-puro)
   - [18.2. Arquitectura del proyecto final](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-arquitectura-del-proyecto-final)
   - [18.3. Modelo cinemático mínimo como caso de uso](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-3-modelo-cinematico-minimo-como-caso-de-uso)
   - [18.4. Mapa de códigos previstos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-mapa-de-codigos-previstos)
   - [18.5. Mapa de imágenes y vídeos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-mapa-de-imagenes-y-videos)
   - [18.6. Conexiones con otras wikis y siguientes lecturas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-conexiones-con-otras-wikis-y-siguientes-lecturas)

---

<a id="mapa-mental-general"></a>

## 🧠 Mapa mental general de la hoja

> Este mapa está escrito con `flowchart LR` para leerse de izquierda a derecha.  
> Cada recuadro agrupa un **apartado principal** y coloca sus subapartados en paralelo, siguiendo la misma filosofía visual de la hoja de Grafos.  
> Los nodos utilizan **URLs absolutas** hacia `Cpp`, `Cpp-(2)`, etc., para que el visor interno de Mermaid de GitHub pueda resolver correctamente la navegación.  
> Para verlo mejor en GitHub, abre el diagrama con el botón de ampliar y utiliza zoom/desplazamiento.  
> Si cambia un nombre o una página física, deben actualizarse tanto el índice maestro como los enlaces `click` del Mermaid.

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    subgraph G1["1. Programar, C++ y el proceso de construcción"]
        direction LR
        C1["1. Programar, C++ y el proceso de construcción"]
        C1 --> C1_1["1.1. Qué significa programar"]
        C1_1 --> C1_2["1.2. Qué es C++ y qué problemas resuelve"]
        C1_2 --> C1_3["1.3. Historia y estándares de C++"]
        C1_3 --> C1_4["1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas"]
        C1_4 --> C1_5["1.5. Primer programa y función main"]
        C1_5 --> C1_6["1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado"]
        C1_6 --> C1_7["1.7. Comentarios, formato y legibilidad"]
    end
    CPP --> C1
    subgraph G2["2. Objetos, tipos, variables, expresiones y entrada/salida"]
        direction LR
        C2["2. Objetos, tipos, variables, expresiones y entrada/salida"]
        C2 --> C2_1["2.1. Objeto, valor, tipo y variable"]
        C2_1 --> C2_2["2.2. Tipos fundamentales"]
        C2_2 --> C2_3["2.3. Declaración, definición e inicialización"]
        C2_3 --> C2_4["2.4. Literales y sufijos"]
        C2_4 --> C2_5["2.5. const, constexpr, consteval y constinit"]
        C2_5 --> C2_6["2.6. auto, decltype y deducción de tipos"]
        C2_6 --> C2_7["2.7. Operadores, precedencia y cortocircuito"]
        C2_7 --> C2_8["2.8. Conversiones y casts"]
        C2_8 --> C2_9["2.9. Entrada, salida y std::string"]
        C2_9 --> C2_10["2.10. Enumeraciones, enum class y alias de tipo"]
    end
    CPP --> C2
    subgraph G3["3. Control de flujo, ámbito y decisiones"]
        direction LR
        C3["3. Control de flujo, ámbito y decisiones"]
        C3 --> C3_1["3.1. if, else y condiciones"]
        C3_1 --> C3_2["3.2. switch y estados discretos"]
        C3_2 --> C3_3["3.3. for, while y do-while"]
        C3_3 --> C3_4["3.4. range-for, break y continue"]
        C3_4 --> C3_5["3.5. Ámbito de bloque y vida local"]
    end
    CPP --> C3
    subgraph G4["4. Funciones, interfaces y descomposición del programa"]
        direction LR
        C4["4. Funciones, interfaces y descomposición del programa"]
        C4 --> C4_1["4.1. Declarar, definir y llamar funciones"]
        C4_1 --> C4_2["4.2. Parámetros por valor"]
        C4_2 --> C4_3["4.3. Referencias y const reference como parámetros"]
        C4_3 --> C4_4["4.4. Valores de retorno y múltiples resultados"]
        C4_4 --> C4_5["4.5. Sobrecarga y argumentos por defecto"]
        C4_5 --> C4_6["4.6. Funciones inline, constexpr y noexcept"]
        C4_6 --> C4_7["4.7. Punteros a función, lambdas y std::function"]
        C4_7 --> C4_8["4.8. Recursión"]
    end
    CPP --> C4
    subgraph G5["5. Referencias, punteros, arrays y tiempo de vida"]
        direction LR
        C5["5. Referencias, punteros, arrays y tiempo de vida"]
        C5 --> C5_1["5.1. Direcciones, referencias y alias"]
        C5_1 --> C5_2["5.2. Punteros y nullptr"]
        C5_2 --> C5_3["5.3. Arrays nativos y aritmética de punteros"]
        C5_3 --> C5_4["5.4. std::array, std::vector y std::span como alternativas modernas"]
        C5_4 --> C5_5["5.5. Duración de almacenamiento"]
        C5_5 --> C5_6["5.6. Tiempo de vida y referencias colgantes"]
        C5_6 --> C5_7["5.7. new/delete y por qué no son el estilo por defecto"]
        C5_7 --> C5_8["5.8. Memoria contigua, sizeof y alignof"]
        C5_8 --> C5_9["5.9. Modelo mental de ownership"]
    end
    CPP --> C5
    subgraph G6["6. Clases, objetos y diseño orientado a objetos"]
        direction LR
        C6["6. Clases, objetos y diseño orientado a objetos"]
        C6 --> C6_1["6.1. class, struct, miembros y encapsulación"]
        C6_1 --> C6_2["6.2. Constructores y listas de inicialización"]
        C6_2 --> C6_3["6.3. Destructores y RAII dentro de una clase"]
        C6_3 --> C6_4["6.4. this, métodos const, static y friend"]
        C6_4 --> C6_5["6.5. Sobrecarga de operadores"]
        C6_5 --> C6_6["6.6. Herencia y relación is-a"]
        C6_6 --> C6_7["6.7. Polimorfismo dinámico y funciones virtuales"]
        C6_7 --> C6_8["6.8. Object slicing y copias a través de la base"]
        C6_8 --> C6_9["6.9. Herencia múltiple, interfaces y virtual inheritance"]
        C6_9 --> C6_10["6.10. Composición, dependencia y diseño de tipos"]
        C6_10 --> C6_11["6.11. PImpl, ocultación de implementación y estabilidad de interfaces"]
    end
    CPP --> C6
    subgraph G7["7. Copy/move, RAII y gestión moderna de recursos"]
        direction LR
        C7["7. Copy/move, RAII y gestión moderna de recursos"]
        C7 --> C7_1["7.1. Special member functions y Rule of Zero/Three/Five"]
        C7_1 --> C7_2["7.2. Semántica de copia"]
        C7_2 --> C7_3["7.3. Semántica de movimiento"]
        C7_3 --> C7_4["7.4. RAII más allá de memoria"]
        C7_4 --> C7_5["7.5. std::unique_ptr"]
        C7_5 --> C7_6["7.6. std::shared_ptr y std::weak_ptr"]
        C7_6 --> C7_7["7.7. Exception safety y recursos"]
    end
    CPP --> C7
    subgraph G8["8. Biblioteca estándar: contenedores, utilidades y vocabulario"]
        direction LR
        C8["8. Biblioteca estándar: contenedores, utilidades y vocabulario"]
        C8 --> C8_1["8.1. std::string y std::string_view"]
        C8_1 --> C8_2["8.2. std::array y std::vector"]
        C8_2 --> C8_3["8.3. deque, list y forward_list"]
        C8_3 --> C8_4["8.4. map, unordered_map, set y unordered_set"]
        C8_4 --> C8_5["8.5. stack, queue y priority_queue"]
        C8_5 --> C8_6["8.6. pair, tuple y structured bindings"]
        C8_6 --> C8_7["8.7. optional, variant y any"]
        C8_7 --> C8_8["8.8. chrono, filesystem y random"]
        C8_8 --> C8_9["8.9. numeric, limits, bitset y utilidades numéricas"]
        C8_9 --> C8_10["8.10. Vistas no propietarias y lifetime"]
        C8_10 --> C8_11["8.11. Ficheros, streams y formateo"]
    end
    CPP --> C8
    subgraph G9["9. Iteradores, algoritmos, lambdas y ranges"]
        direction LR
        C9["9. Iteradores, algoritmos, lambdas y ranges"]
        C9 --> C9_1["9.1. Modelo de iteradores"]
        C9_1 --> C9_2["9.2. Algoritmos no modificadores"]
        C9_2 --> C9_3["9.3. Algoritmos modificadores y ordenación"]
        C9_3 --> C9_4["9.4. Lambdas en profundidad"]
        C9_4 --> C9_5["9.5. Ranges C++20"]
        C9_5 --> C9_6["9.6. Views y evaluación perezosa"]
        C9_6 --> C9_7["9.7. Complejidad y elección de herramientas"]
    end
    CPP --> C9
    subgraph G10["10. Templates, concepts y metaprogramación"]
        direction LR
        C10["10. Templates, concepts y metaprogramación"]
        C10 --> C10_1["10.1. Function templates y class templates"]
        C10_1 --> C10_2["10.2. Deducción, CTAD y deduction guides"]
        C10_2 --> C10_3["10.3. Especialización y partial specialization"]
        C10_3 --> C10_4["10.4. Parameter packs y variadic templates"]
        C10_4 --> C10_5["10.5. Fold expressions"]
        C10_5 --> C10_6["10.6. Type traits y programación en compilación"]
        C10_6 --> C10_7["10.7. SFINAE y std::enable_if"]
        C10_7 --> C10_8["10.8. Concepts y requires"]
        C10_8 --> C10_9["10.9. Perfect forwarding y std::forward"]
        C10_9 --> C10_10["10.10. Metaprogramación avanzada, CRTP y técnicas de diseño"]
    end
    CPP --> C10
    subgraph G11["11. Preprocesador, translation units, linkage y organización física"]
        direction LR
        C11["11. Preprocesador, translation units, linkage y organización física"]
        C11 --> C11_1["11.1. Preprocesador y directivas"]
        C11_1 --> C11_2["11.2. Headers, include guards y pragma once"]
        C11_2 --> C11_3["11.3. Translation units"]
        C11_3 --> C11_4["11.4. Declaración, definición y ODR"]
        C11_4 --> C11_5["11.5. Linkage: internal, external y nombres"]
        C11_5 --> C11_6["11.6. Namespaces y ADL"]
        C11_6 --> C11_7["11.7. Separar .hpp y .cpp"]
        C11_7 --> C11_8["11.8. Bibliotecas estáticas, compartidas y ABI"]
        C11_8 --> C11_9["11.9. Modules C++20"]
    end
    CPP --> C11
    subgraph G12["12. Errores, excepciones, contratos y comportamiento indefinido"]
        direction LR
        C12["12. Errores, excepciones, contratos y comportamiento indefinido"]
        C12 --> C12_1["12.1. Errores de compilación, linker, runtime y lógica"]
        C12_1 --> C12_2["12.2. Excepciones: throw, try y catch"]
        C12_2 --> C12_3["12.3. noexcept y destructores"]
        C12_3 --> C12_4["12.4. Errores esperables: optional, códigos y tipos de resultado"]
        C12_4 --> C12_5["12.5. assert y precondiciones internas"]
        C12_5 --> C12_6["12.6. Undefined, unspecified e implementation-defined"]
        C12_6 --> C12_7["12.7. Errores de memoria y sanitizers como conexión"]
    end
    CPP --> C12
    subgraph G13["13. Modelo avanzado del lenguaje y C++20"]
        direction LR
        C13["13. Modelo avanzado del lenguaje y C++20"]
        C13 --> C13_1["13.1. lvalue, xvalue, prvalue y glvalue"]
        C13_1 --> C13_2["13.2. Rvalue references y reference collapsing"]
        C13_2 --> C13_3["13.3. std::move, std::forward y perfect forwarding"]
        C13_3 --> C13_4["13.4. Temporales, lifetime extension y dangling"]
        C13_4 --> C13_5["13.5. Copy elision y RVO"]
        C13_5 --> C13_6["13.6. Object representation, padding y alineamiento"]
        C13_6 --> C13_7["13.7. Aliasing, reinterpret_cast y acceso a bytes"]
        C13_7 --> C13_8["13.8. Placement new y gestión manual de lifetime"]
        C13_8 --> C13_9["13.9. constexpr avanzada y programación en compilación"]
        C13_9 --> C13_10["13.10. Coroutines C++20"]
        C13_10 --> C13_11["13.11. Attributes y metainformación del compilador"]
        C13_11 --> C13_12["13.12. Spaceship operator &lt;=&gt; y comparaciones"]
        C13_12 --> C13_13["13.13. User-defined literals"]
        C13_13 --> C13_14["13.14. Unions, bit-fields, endianness y representación"]
        C13_14 --> C13_15["13.15. Allocators, std::pmr y estrategias de memoria"]
        C13_15 --> C13_16["13.16. volatile y acceso a hardware: qué garantiza y qué no"]
    end
    CPP --> C13
    subgraph G14["14. Compiladores, CMake y estructura de proyectos"]
        direction LR
        C14["14. Compiladores, CMake y estructura de proyectos"]
        C14 --> C14_1["14.1. Opciones de compilación útiles"]
        C14_1 --> C14_2["14.2. Estructura src/include/tests"]
        C14_2 --> C14_3["14.3. CMake mínimo y targets"]
        C14_3 --> C14_4["14.4. Bibliotecas con add_library"]
        C14_4 --> C14_5["14.5. PUBLIC, PRIVATE e INTERFACE"]
        C14_5 --> C14_6["14.6. Configure, build y generators"]
        C14_6 --> C14_7["14.7. Dependencias externas"]
        C14_7 --> C14_8["14.8. Instalación, export y paquetes"]
    end
    CPP --> C14
    subgraph G15["15. Debugging, sanitizers, análisis estático y testing"]
        direction LR
        C15["15. Debugging, sanitizers, análisis estático y testing"]
        C15 --> C15_1["15.1. Warnings como primera línea de defensa"]
        C15_1 --> C15_2["15.2. GDB: breakpoints, step, backtrace y variables"]
        C15_2 --> C15_3["15.3. AddressSanitizer y UBSan"]
        C15_3 --> C15_4["15.4. Valgrind como herramienta complementaria"]
        C15_4 --> C15_5["15.5. clang-format y clang-tidy"]
        C15_5 --> C15_6["15.6. GoogleTest: unidades y fixtures"]
        C15_6 --> C15_7["15.7. CTest e integración con CMake"]
        C15_7 --> C15_8["15.8. Diseño para testabilidad"]
    end
    CPP --> C15
    subgraph G16["16. Eigen y consumo de bibliotecas externas"]
        direction LR
        C16["16. Eigen y consumo de bibliotecas externas"]
        C16 --> C16_1["16.1. Qué aporta una biblioteca externa"]
        C16_1 --> C16_2["16.2. Eigen como biblioteca header-only"]
        C16_2 --> C16_3["16.3. Operaciones básicas con Eigen"]
        C16_3 --> C16_4["16.4. Alineamiento, expresiones y temporales en Eigen"]
        C16_4 --> C16_5["16.5. Integración con CMake"]
    end
    CPP --> C16
    subgraph G17["17. Rendimiento, coste y diseño eficiente"]
        direction LR
        C17["17. Rendimiento, coste y diseño eficiente"]
        C17 --> C17_1["17.1. Medir antes de optimizar"]
        C17_1 --> C17_2["17.2. Copias, movimientos y asignaciones"]
        C17_2 --> C17_3["17.3. Capacidad y reservas"]
        C17_3 --> C17_4["17.4. Localidad de memoria"]
        C17_4 --> C17_5["17.5. Optimización del compilador"]
        C17_5 --> C17_6["17.6. Assembly como herramienta puntual"]
        C17_6 --> C17_7["17.7. Zero-cost abstractions como objetivo de diseño"]
        C17_7 --> C17_8["17.8. Rendimiento frente a seguridad y mantenibilidad"]
    end
    CPP --> C17
    subgraph G18["18. Proyecto integrador, mapa de códigos y conexiones"]
        direction LR
        C18["18. Proyecto integrador, mapa de códigos y conexiones"]
        C18 --> C18_1["18.1. Proyecto final: simulador de robot 2D en C++ puro"]
        C18_1 --> C18_2["18.2. Arquitectura del proyecto final"]
        C18_2 --> C18_3["18.3. Modelo cinemático mínimo como caso de uso"]
        C18_3 --> C18_4["18.4. Mapa de códigos previstos"]
        C18_4 --> C18_5["18.5. Mapa de imágenes y vídeos"]
        C18_5 --> C18_6["18.6. Conexiones con otras wikis y siguientes lecturas"]
    end
    CPP --> C18
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    click C1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-programar-cpp-y-el-proceso-de-construccion" "Ir al apartado 1"
    click C1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-que-significa-programar" "Ir a 1.1"
    click C1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-que-es-cpp-y-que-problemas-resuelve" "Ir a 1.2"
    click C1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-historia-y-estandares-de-cpp" "Ir a 1.3"
    click C1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas" "Ir a 1.4"
    click C1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-5-primer-programa-y-funcion-main" "Ir a 1.5"
    click C1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado" "Ir a 1.6"
    click C1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-7-comentarios-formato-y-legibilidad" "Ir a 1.7"
    click C2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-objetos-tipos-variables-expresiones-y-entrada-salida" "Ir al apartado 2"
    click C2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable" "Ir a 2.1"
    click C2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-tipos-fundamentales" "Ir a 2.2"
    click C2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-3-declaracion-definicion-e-inicializacion" "Ir a 2.3"
    click C2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-4-literales-y-sufijos" "Ir a 2.4"
    click C2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-const-constexpr-consteval-y-constinit" "Ir a 2.5"
    click C2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-6-auto-decltype-y-deduccion-de-tipos" "Ir a 2.6"
    click C2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-7-operadores-precedencia-y-cortocircuito" "Ir a 2.7"
    click C2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-8-conversiones-y-casts" "Ir a 2.8"
    click C2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-entrada-salida-y-std-string" "Ir a 2.9"
    click C2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-enumeraciones-enum-class-y-alias-de-tipo" "Ir a 2.10"
    click C3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-control-de-flujo-ambito-y-decisiones" "Ir al apartado 3"
    click C3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-1-if-else-y-condiciones" "Ir a 3.1"
    click C3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-2-switch-y-estados-discretos" "Ir a 3.2"
    click C3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-3-for-while-y-do-while" "Ir a 3.3"
    click C3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-4-range-for-break-y-continue" "Ir a 3.4"
    click C3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-5-ambito-de-bloque-y-vida-local" "Ir a 3.5"
    click C4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-funciones-interfaces-y-descomposicion-del-programa" "Ir al apartado 4"
    click C4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones" "Ir a 4.1"
    click C4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-2-parametros-por-valor" "Ir a 4.2"
    click C4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-3-referencias-y-const-reference-como-parametros" "Ir a 4.3"
    click C4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-4-valores-de-retorno-y-multiples-resultados" "Ir a 4.4"
    click C4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-5-sobrecarga-y-argumentos-por-defecto" "Ir a 4.5"
    click C4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-6-funciones-inline-constexpr-y-noexcept" "Ir a 4.6"
    click C4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-7-punteros-a-funcion-lambdas-y-std-function" "Ir a 4.7"
    click C4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-8-recursion" "Ir a 4.8"
    click C5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-referencias-punteros-arrays-y-tiempo-de-vida" "Ir al apartado 5"
    click C5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-1-direcciones-referencias-y-alias" "Ir a 5.1"
    click C5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-2-punteros-y-nullptr" "Ir a 5.2"
    click C5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-3-arrays-nativos-y-aritmetica-de-punteros" "Ir a 5.3"
    click C5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-4-std-array-std-vector-y-std-span-como-alternativas-modernas" "Ir a 5.4"
    click C5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-5-duracion-de-almacenamiento" "Ir a 5.5"
    click C5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-6-tiempo-de-vida-y-referencias-colgantes" "Ir a 5.6"
    click C5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-7-new-delete-y-por-que-no-son-el-estilo-por-defecto" "Ir a 5.7"
    click C5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-8-memoria-contigua-sizeof-y-alignof" "Ir a 5.8"
    click C5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#5-9-modelo-mental-de-ownership" "Ir a 5.9"
    click C6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-clases-objetos-y-diseno-orientado-a-objetos" "Ir al apartado 6"
    click C6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-1-class-struct-miembros-y-encapsulacion" "Ir a 6.1"
    click C6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-2-constructores-y-listas-de-inicializacion" "Ir a 6.2"
    click C6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-3-destructores-y-raii-dentro-de-una-clase" "Ir a 6.3"
    click C6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-4-this-metodos-const-static-y-friend" "Ir a 6.4"
    click C6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-5-sobrecarga-de-operadores" "Ir a 6.5"
    click C6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-6-herencia-y-relacion-is-a" "Ir a 6.6"
    click C6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-7-polimorfismo-dinamico-y-funciones-virtuales" "Ir a 6.7"
    click C6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-8-object-slicing-y-copias-a-traves-de-la-base" "Ir a 6.8"
    click C6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-9-herencia-multiple-interfaces-y-virtual-inheritance" "Ir a 6.9"
    click C6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-10-composicion-dependencia-y-diseno-de-tipos" "Ir a 6.10"
    click C6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#6-11-pimpl-ocultacion-de-implementacion-y-estabilidad-de-interfaces" "Ir a 6.11"
    click C7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-copy-move-raii-y-gestion-moderna-de-recursos" "Ir al apartado 7"
    click C7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-1-special-member-functions-y-rule-of-zero-three-five" "Ir a 7.1"
    click C7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-2-semantica-de-copia" "Ir a 7.2"
    click C7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-3-semantica-de-movimiento" "Ir a 7.3"
    click C7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-4-raii-mas-alla-de-memoria" "Ir a 7.4"
    click C7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-5-std-unique-ptr" "Ir a 7.5"
    click C7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-6-std-shared-ptr-y-std-weak-ptr" "Ir a 7.6"
    click C7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(3)#7-7-exception-safety-y-recursos" "Ir a 7.7"
    click C8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-biblioteca-estandar-contenedores-utilidades-y-vocabulario" "Ir al apartado 8"
    click C8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-1-std-string-y-std-string-view" "Ir a 8.1"
    click C8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-2-std-array-y-std-vector" "Ir a 8.2"
    click C8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-3-deque-list-y-forward-list" "Ir a 8.3"
    click C8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-4-map-unordered-map-set-y-unordered-set" "Ir a 8.4"
    click C8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-5-stack-queue-y-priority-queue" "Ir a 8.5"
    click C8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-6-pair-tuple-y-structured-bindings" "Ir a 8.6"
    click C8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-7-optional-variant-y-any" "Ir a 8.7"
    click C8_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-8-chrono-filesystem-y-random" "Ir a 8.8"
    click C8_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-9-numeric-limits-bitset-y-utilidades-numericas" "Ir a 8.9"
    click C8_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-10-vistas-no-propietarias-y-lifetime" "Ir a 8.10"
    click C8_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(4)#8-11-ficheros-streams-y-formateo" "Ir a 8.11"
    click C9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-iteradores-algoritmos-lambdas-y-ranges" "Ir al apartado 9"
    click C9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-1-modelo-de-iteradores" "Ir a 9.1"
    click C9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-2-algoritmos-no-modificadores" "Ir a 9.2"
    click C9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-3-algoritmos-modificadores-y-ordenacion" "Ir a 9.3"
    click C9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-4-lambdas-en-profundidad" "Ir a 9.4"
    click C9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-5-ranges-cpp20" "Ir a 9.5"
    click C9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-6-views-y-evaluacion-perezosa" "Ir a 9.6"
    click C9_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#9-7-complejidad-y-eleccion-de-herramientas" "Ir a 9.7"
    click C10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-templates-concepts-y-metaprogramacion" "Ir al apartado 10"
    click C10_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-1-function-templates-y-class-templates" "Ir a 10.1"
    click C10_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-2-deduccion-ctad-y-deduction-guides" "Ir a 10.2"
    click C10_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-3-especializacion-y-partial-specialization" "Ir a 10.3"
    click C10_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-4-parameter-packs-y-variadic-templates" "Ir a 10.4"
    click C10_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-5-fold-expressions" "Ir a 10.5"
    click C10_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-6-type-traits-y-programacion-en-compilacion" "Ir a 10.6"
    click C10_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-7-sfinae-y-std-enable-if" "Ir a 10.7"
    click C10_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-8-concepts-y-requires" "Ir a 10.8"
    click C10_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-9-perfect-forwarding-y-std-forward" "Ir a 10.9"
    click C10_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(5)#10-10-metaprogramacion-avanzada-crtp-y-tecnicas-de-diseno" "Ir a 10.10"
    click C11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-preprocesador-translation-units-linkage-y-organizacion-fisica" "Ir al apartado 11"
    click C11_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-1-preprocesador-y-directivas" "Ir a 11.1"
    click C11_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-2-headers-include-guards-y-pragma-once" "Ir a 11.2"
    click C11_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-3-translation-units" "Ir a 11.3"
    click C11_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-4-declaracion-definicion-y-odr" "Ir a 11.4"
    click C11_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-5-linkage-internal-external-y-nombres" "Ir a 11.5"
    click C11_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-6-namespaces-y-adl" "Ir a 11.6"
    click C11_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-7-separar-hpp-y-cpp" "Ir a 11.7"
    click C11_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-8-bibliotecas-estaticas-compartidas-y-abi" "Ir a 11.8"
    click C11_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#11-9-modules-cpp20" "Ir a 11.9"
    click C12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-errores-excepciones-contratos-y-comportamiento-indefinido" "Ir al apartado 12"
    click C12_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-1-errores-de-compilacion-linker-runtime-y-logica" "Ir a 12.1"
    click C12_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-2-excepciones-throw-try-y-catch" "Ir a 12.2"
    click C12_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-3-noexcept-y-destructores" "Ir a 12.3"
    click C12_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-4-errores-esperables-optional-codigos-y-tipos-de-resultado" "Ir a 12.4"
    click C12_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-5-assert-y-precondiciones-internas" "Ir a 12.5"
    click C12_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-6-undefined-unspecified-e-implementation-defined" "Ir a 12.6"
    click C12_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(6)#12-7-errores-de-memoria-y-sanitizers-como-conexion" "Ir a 12.7"
    click C13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-modelo-avanzado-del-lenguaje-y-cpp20" "Ir al apartado 13"
    click C13_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-1-lvalue-xvalue-prvalue-y-glvalue" "Ir a 13.1"
    click C13_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-2-rvalue-references-y-reference-collapsing" "Ir a 13.2"
    click C13_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-3-std-move-std-forward-y-perfect-forwarding" "Ir a 13.3"
    click C13_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-4-temporales-lifetime-extension-y-dangling" "Ir a 13.4"
    click C13_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-5-copy-elision-y-rvo" "Ir a 13.5"
    click C13_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-6-object-representation-padding-y-alineamiento" "Ir a 13.6"
    click C13_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-7-aliasing-reinterpret-cast-y-acceso-a-bytes" "Ir a 13.7"
    click C13_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-8-placement-new-y-gestion-manual-de-lifetime" "Ir a 13.8"
    click C13_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-9-constexpr-avanzada-y-programacion-en-compilacion" "Ir a 13.9"
    click C13_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-10-coroutines-cpp20" "Ir a 13.10"
    click C13_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-11-attributes-y-metainformacion-del-compilador" "Ir a 13.11"
    click C13_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-12-spaceship-operator-y-comparaciones" "Ir a 13.12"
    click C13_13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-13-user-defined-literals" "Ir a 13.13"
    click C13_14 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-14-unions-bit-fields-endianness-y-representacion" "Ir a 13.14"
    click C13_15 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-15-allocators-std-pmr-y-estrategias-de-memoria" "Ir a 13.15"
    click C13_16 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(7)#13-16-volatile-y-acceso-a-hardware-que-garantiza-y-que-no" "Ir a 13.16"
    click C14 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-compiladores-cmake-y-estructura-de-proyectos" "Ir al apartado 14"
    click C14_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-1-opciones-de-compilacion-utiles" "Ir a 14.1"
    click C14_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-2-estructura-src-include-tests" "Ir a 14.2"
    click C14_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-3-cmake-minimo-y-targets" "Ir a 14.3"
    click C14_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-4-bibliotecas-con-add-library" "Ir a 14.4"
    click C14_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-5-public-private-e-interface" "Ir a 14.5"
    click C14_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-6-configure-build-y-generators" "Ir a 14.6"
    click C14_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-7-dependencias-externas" "Ir a 14.7"
    click C14_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#14-8-instalacion-export-y-paquetes" "Ir a 14.8"
    click C15 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-debugging-sanitizers-analisis-estatico-y-testing" "Ir al apartado 15"
    click C15_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-1-warnings-como-primera-linea-de-defensa" "Ir a 15.1"
    click C15_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-2-gdb-breakpoints-step-backtrace-y-variables" "Ir a 15.2"
    click C15_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-3-addresssanitizer-y-ubsan" "Ir a 15.3"
    click C15_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-4-valgrind-como-herramienta-complementaria" "Ir a 15.4"
    click C15_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-5-clang-format-y-clang-tidy" "Ir a 15.5"
    click C15_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-6-googletest-unidades-y-fixtures" "Ir a 15.6"
    click C15_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-7-ctest-e-integracion-con-cmake" "Ir a 15.7"
    click C15_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(8)#15-8-diseno-para-testabilidad" "Ir a 15.8"
    click C16 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-eigen-y-consumo-de-bibliotecas-externas" "Ir al apartado 16"
    click C16_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-1-que-aporta-una-biblioteca-externa" "Ir a 16.1"
    click C16_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-2-eigen-como-biblioteca-header-only" "Ir a 16.2"
    click C16_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-3-operaciones-basicas-con-eigen" "Ir a 16.3"
    click C16_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-4-alineamiento-expresiones-y-temporales-en-eigen" "Ir a 16.4"
    click C16_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#16-5-integracion-con-cmake" "Ir a 16.5"
    click C17 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-rendimiento-coste-y-diseno-eficiente" "Ir al apartado 17"
    click C17_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-1-medir-antes-de-optimizar" "Ir a 17.1"
    click C17_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-2-copias-movimientos-y-asignaciones" "Ir a 17.2"
    click C17_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-3-capacidad-y-reservas" "Ir a 17.3"
    click C17_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-4-localidad-de-memoria" "Ir a 17.4"
    click C17_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-5-optimizacion-del-compilador" "Ir a 17.5"
    click C17_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-6-assembly-como-herramienta-puntual" "Ir a 17.6"
    click C17_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-7-zero-cost-abstractions-como-objetivo-de-diseno" "Ir a 17.7"
    click C17_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(9)#17-8-rendimiento-frente-a-seguridad-y-mantenibilidad" "Ir a 17.8"
    click C18 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-proyecto-integrador-mapa-de-codigos-y-conexiones" "Ir al apartado 18"
    click C18_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-1-proyecto-final-simulador-de-robot-2d-en-cpp-puro" "Ir a 18.1"
    click C18_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-2-arquitectura-del-proyecto-final" "Ir a 18.2"
    click C18_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-3-modelo-cinematico-minimo-como-caso-de-uso" "Ir a 18.3"
    click C18_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-4-mapa-de-codigos-previstos" "Ir a 18.4"
    click C18_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-5-mapa-de-imagenes-y-videos" "Ir a 18.5"
    click C18_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(10)#18-6-conexiones-con-otras-wikis-y-siguientes-lecturas" "Ir a 18.6"
```

---

<a id="1-programar-cpp-y-el-proceso-de-construccion"></a>

# 1. Programar, C++ y el proceso de construcción

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Programar, C++ y el proceso de construcción**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [GCC — Standards](https://gcc.gnu.org/onlinedocs/gcc/Standards.html) — Documentación del compilador principal utilizado en esta wiki sobre estándares, opciones, diagnóstico y construcción.
- [GCC — manual](https://gcc.gnu.org/onlinedocs/gcc/) — Documentación del compilador principal utilizado en esta wiki sobre estándares, opciones, diagnóstico y construcción.

Este apartado parte de cero. Antes de memorizar sintaxis, el lector debe entender qué es un programa, qué diferencia existe entre código fuente y ejecutable y qué papel desempeñan compilador, linker y sistema operativo.

Este bloque agrupa los conceptos **1.1–1.7**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["1. Programar, C++ y el proceso de construcción"]
    MAIN --> T1["1.1. Qué significa programar"]
    MAIN --> T2["1.2. Qué es C++ y qué problemas resuelve"]
    MAIN --> T3["1.3. Historia y estándares de C++"]
    MAIN --> T4["1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas"]
    MAIN --> T5["1.5. Primer programa y función main"]
    MAIN --> T6["1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado"]
    MAIN --> T7["1.7. Comentarios, formato y legibilidad"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-programar-cpp-y-el-proceso-de-construccion" "Ir al apartado 1"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-que-significa-programar" "Ir a 1.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-que-es-cpp-y-que-problemas-resuelve" "Ir a 1.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-historia-y-estandares-de-cpp" "Ir a 1.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas" "Ir a 1.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-5-primer-programa-y-funcion-main" "Ir a 1.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado" "Ir a 1.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-7-comentarios-formato-y-legibilidad" "Ir a 1.7"
```

<a id="1-1-que-significa-programar"></a>

## 1.1. Qué significa programar

> **Nivel orientativo:** 🟢 Básico

Programar consiste en describir, mediante un lenguaje formal, una secuencia de operaciones y decisiones que una máquina puede ejecutar. Un programa no es solo código: también contiene datos, reglas, estados y una intención que debe poder verificarse.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N1_1["1.1. Qué significa programar"]
    N1_1 --> N1_1_1["1.1.1. Idea intuitiva y objetivo"]
    N1_1_1 --> N1_1_2["1.1.2. Conceptos fundamentales"]
    N1_1_2 --> N1_1_3["1.1.3. Cómo interpretar este concepto en C++"]
    N1_1_3 --> N1_1_4["1.1.4. Ejemplo mínimo"]
    N1_1_4 --> N1_1_5["1.1.5. Código ejemplo previsto"]
    N1_1_5 --> N1_1_6["1.1.6. Imágenes y resultado visual previstos"]
    N1_1_6 --> N1_1_7["1.1.7. Buenas prácticas"]
    N1_1_7 --> N1_1_8["1.1.8. Errores frecuentes"]
    N1_1_8 --> N1_1_9["1.1.9. Mini resumen"]
    N1_1_9 --> N1_1_10["1.1.10. Conexiones con otros apartados"]
    N1_1_10 --> N1_1_11["1.1.11. Posibles relaciones con otras disciplinas"]
    N1_1_11 --> N1_1_12["1.1.12. Siguiente lectura recomendada"]
    click N1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-que-significa-programar"
    click N1_1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-1-idea-intuitiva-y-objetivo"
    click N1_1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-2-conceptos-fundamentales"
    click N1_1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-3-como-interpretar-este-concepto-en-cpp"
    click N1_1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-4-ejemplo-minimo"
    click N1_1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-5-codigo-ejemplo-previsto"
    click N1_1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-6-imagenes-y-resultado-visual-previstos"
    click N1_1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-7-buenas-practicas"
    click N1_1_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-8-errores-frecuentes"
    click N1_1_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-9-mini-resumen"
    click N1_1_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-10-conexiones-con-otros-apartados"
    click N1_1_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-11-posibles-relaciones-con-otras-disciplinas"
    click N1_1_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-12-siguiente-lectura-recomendada"
```

<a id="1-1-1-idea-intuitiva-y-objetivo"></a>

### 1.1.1. Idea intuitiva y objetivo

Programar consiste en describir, mediante un lenguaje formal, una secuencia de operaciones y decisiones que una máquina puede ejecutar. Un programa no es solo código: también contiene datos, reglas, estados y una intención que debe poder verificarse.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="1-1-2-conceptos-fundamentales"></a>

### 1.1.2. Conceptos fundamentales

- **algoritmo frente a implementación.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **entrada, procesamiento y salida.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **estado y flujo de control.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **errores de especificación frente a errores de código.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="1-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 1.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="1-1-4-ejemplo-minimo"></a>

### 1.1.4. Ejemplo mínimo

```cpp
double temperatura = 23.5;
if (temperatura > 30.0) {
    // Decisión que formará parte del algoritmo.
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="1-1-5-codigo-ejemplo-previsto"></a>

### 1.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/01_programar_cpp_y_el_proceso_de_construccion/01_que_significa_programar.cpp`

El código completo deberá aislar **Qué significa programar** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="1-1-6-imagenes-y-resultado-visual-previstos"></a>

### 1.1.6. Imágenes y resultado visual previstos

Esquema entrada → procesamiento → salida y estado interno.

**Ruta prevista:** `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/01_que_significa_programar.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="1-1-7-buenas-practicas"></a>

### 1.1.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="1-1-8-errores-frecuentes"></a>

### 1.1.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

<a id="1-1-9-mini-resumen"></a>

### 1.1.9. Mini resumen

- **Qué es:** Qué significa programar.
- **Idea central:** Programar consiste en describir, mediante un lenguaje formal, una secuencia de operaciones y decisiones que una máquina puede ejecutar.
- **Recordatorio:** algoritmo frente a implementación.
- **Recordatorio:** entrada, procesamiento y salida.
- **Recordatorio:** estado y flujo de control.
- **Recordatorio:** errores de especificación frente a errores de código.

<a id="1-1-10-conexiones-con-otros-apartados"></a>

### 1.1.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [1.2. Qué es C++ y qué problemas resuelve](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-que-es-cpp-y-que-problemas-resuelve) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable) | Conecta este concepto con **Objetos, tipos, variables, expresiones y entrada/salida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="1-1-11-posibles-relaciones-con-otras-disciplinas"></a>

### 1.1.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="1-1-12-siguiente-lectura-recomendada"></a>

### 1.1.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [1.2. Qué es C++ y qué problemas resuelve](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-que-es-cpp-y-que-problemas-resuelve)

---

<a id="1-2-que-es-cpp-y-que-problemas-resuelve"></a>

## 1.2. Qué es C++ y qué problemas resuelve

> **Nivel orientativo:** 🟢 Básico

C++ es un lenguaje compilado, de tipado estático y multiparadigma. Permite trabajar con abstracciones de alto nivel sin perder la posibilidad de controlar representación, tiempo de vida y costes de ejecución cuando el problema lo exige.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N1_2["1.2. Qué es C++ y qué problemas resuelve"]
    N1_2 --> N1_2_1["1.2.1. Idea intuitiva y objetivo"]
    N1_2_1 --> N1_2_2["1.2.2. Conceptos fundamentales"]
    N1_2_2 --> N1_2_3["1.2.3. Cómo interpretar este concepto en C++"]
    N1_2_3 --> N1_2_4["1.2.4. Ejemplo mínimo"]
    N1_2_4 --> N1_2_5["1.2.5. Resultado esperado"]
    N1_2_5 --> N1_2_6["1.2.6. Código ejemplo previsto"]
    N1_2_6 --> N1_2_7["1.2.7. Imágenes y resultado visual previstos"]
    N1_2_7 --> N1_2_8["1.2.8. Vídeo previsto"]
    N1_2_8 --> N1_2_9["1.2.9. Buenas prácticas"]
    N1_2_9 --> N1_2_10["1.2.10. Errores frecuentes"]
    N1_2_10 --> N1_2_11["1.2.11. Mini resumen"]
    N1_2_11 --> N1_2_12["1.2.12. Conexiones con otros apartados"]
    N1_2_12 --> N1_2_13["1.2.13. Posibles relaciones con otras disciplinas"]
    N1_2_13 --> N1_2_14["1.2.14. Siguiente lectura recomendada"]
    click N1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-que-es-cpp-y-que-problemas-resuelve"
    click N1_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-1-idea-intuitiva-y-objetivo"
    click N1_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-2-conceptos-fundamentales"
    click N1_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-3-como-interpretar-este-concepto-en-cpp"
    click N1_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-4-ejemplo-minimo"
    click N1_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-5-resultado-esperado"
    click N1_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-6-codigo-ejemplo-previsto"
    click N1_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-7-imagenes-y-resultado-visual-previstos"
    click N1_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-8-video-previsto"
    click N1_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-9-buenas-practicas"
    click N1_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-10-errores-frecuentes"
    click N1_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-11-mini-resumen"
    click N1_2_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-12-conexiones-con-otros-apartados"
    click N1_2_13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-13-posibles-relaciones-con-otras-disciplinas"
    click N1_2_14 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-14-siguiente-lectura-recomendada"
```

<a id="1-2-1-idea-intuitiva-y-objetivo"></a>

### 1.2.1. Idea intuitiva y objetivo

C++ es un lenguaje compilado, de tipado estático y multiparadigma. Permite trabajar con abstracciones de alto nivel sin perder la posibilidad de controlar representación, tiempo de vida y costes de ejecución cuando el problema lo exige.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="1-2-2-conceptos-fundamentales"></a>

### 1.2.2. Conceptos fundamentales

- **tipado estático.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **compilación nativa.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **programación procedural, orientada a objetos y genérica.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **abstracciones de coste controlable.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="1-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 1.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="1-2-4-ejemplo-minimo"></a>

### 1.2.4. Ejemplo mínimo

```cpp
#include <iostream>

int main() {
    std::cout << "Hola, C++\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="1-2-5-resultado-esperado"></a>

### 1.2.5. Resultado esperado

```text
Hola, C++
```

<a id="1-2-6-codigo-ejemplo-previsto"></a>

### 1.2.6. Código ejemplo previsto

**Ruta prevista:** `C++/01_programar_cpp_y_el_proceso_de_construccion/02_que_es_cpp_y_que_problemas_resuelve.cpp`

El código completo deberá aislar **Qué es C++ y qué problemas resuelve** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="1-2-7-imagenes-y-resultado-visual-previstos"></a>

### 1.2.7. Imágenes y resultado visual previstos

Mapa de capas: código C++ → biblioteca estándar → compilador → sistema.

**Ruta prevista:** `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/02_que_es_cpp_y_que_problemas_resuelve.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="1-2-8-video-previsto"></a>

### 1.2.8. Vídeo previsto

Vídeo corto mostrando edición, compilación y ejecución del primer programa.

**Ruta prevista:** `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/02_que_es_cpp_y_que_problemas_resuelve.mp4`

El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="1-2-9-buenas-practicas"></a>

### 1.2.9. Buenas prácticas

Usar C++ moderno como punto de partida; no imitar patrones de C cuando la biblioteca estándar ofrece una abstracción mejor.

<a id="1-2-10-errores-frecuentes"></a>

### 1.2.10. Errores frecuentes

Pensar que C++ es simplemente 'C con clases' o que todo debe hacerse a bajo nivel.

---

<a id="1-2-11-mini-resumen"></a>

### 1.2.11. Mini resumen

- **Qué es:** Qué es C++ y qué problemas resuelve.
- **Idea central:** C++ es un lenguaje compilado, de tipado estático y multiparadigma.
- **Recordatorio:** tipado estático.
- **Recordatorio:** compilación nativa.
- **Recordatorio:** programación procedural, orientada a objetos y genérica.
- **Recordatorio:** abstracciones de coste controlable.

<a id="1-2-12-conexiones-con-otros-apartados"></a>

### 1.2.12. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [1.1. Qué significa programar](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-1-que-significa-programar) | Es el concepto anterior y aporta el contexto inmediato para **Qué es C++ y qué problemas resuelve**. |
| [1.3. Historia y estándares de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-historia-y-estandares-de-cpp) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable) | Conecta este concepto con **Objetos, tipos, variables, expresiones y entrada/salida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="1-2-13-posibles-relaciones-con-otras-disciplinas"></a>

### 1.2.13. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="1-2-14-siguiente-lectura-recomendada"></a>

### 1.2.14. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [1.3. Historia y estándares de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-historia-y-estandares-de-cpp)

---

<a id="1-3-historia-y-estandares-de-cpp"></a>

## 1.3. Historia y estándares de C++

> **Nivel orientativo:** 🟢 Básico

El lenguaje ha evolucionado durante décadas. Para leer código real conviene reconocer C++98/03, la gran modernización de C++11 y las ampliaciones posteriores. Esta wiki toma C++20 como referencia didáctica y menciona versiones posteriores cuando ayudan a entender la evolución.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N1_3["1.3. Historia y estándares de C++"]
    N1_3 --> N1_3_1["1.3.1. Idea intuitiva y objetivo"]
    N1_3_1 --> N1_3_2["1.3.2. Conceptos fundamentales"]
    N1_3_2 --> N1_3_3["1.3.3. Cómo interpretar este concepto en C++"]
    N1_3_3 --> N1_3_4["1.3.4. Ejemplo mínimo"]
    N1_3_4 --> N1_3_5["1.3.5. Código ejemplo previsto"]
    N1_3_5 --> N1_3_6["1.3.6. Imágenes y resultado visual previstos"]
    N1_3_6 --> N1_3_7["1.3.7. Buenas prácticas"]
    N1_3_7 --> N1_3_8["1.3.8. Errores frecuentes"]
    N1_3_8 --> N1_3_9["1.3.9. Mini resumen"]
    N1_3_9 --> N1_3_10["1.3.10. Conexiones con otros apartados"]
    N1_3_10 --> N1_3_11["1.3.11. Posibles relaciones con otras disciplinas"]
    N1_3_11 --> N1_3_12["1.3.12. Siguiente lectura recomendada"]
    click N1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-historia-y-estandares-de-cpp"
    click N1_3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-1-idea-intuitiva-y-objetivo"
    click N1_3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-2-conceptos-fundamentales"
    click N1_3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-3-como-interpretar-este-concepto-en-cpp"
    click N1_3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-4-ejemplo-minimo"
    click N1_3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-5-codigo-ejemplo-previsto"
    click N1_3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-6-imagenes-y-resultado-visual-previstos"
    click N1_3_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-7-buenas-practicas"
    click N1_3_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-8-errores-frecuentes"
    click N1_3_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-9-mini-resumen"
    click N1_3_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-10-conexiones-con-otros-apartados"
    click N1_3_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-11-posibles-relaciones-con-otras-disciplinas"
    click N1_3_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-12-siguiente-lectura-recomendada"
```

<a id="1-3-1-idea-intuitiva-y-objetivo"></a>

### 1.3.1. Idea intuitiva y objetivo

El lenguaje ha evolucionado durante décadas. Para leer código real conviene reconocer C++98/03, la gran modernización de C++11 y las ampliaciones posteriores. Esta wiki toma C++20 como referencia didáctica y menciona versiones posteriores cuando ayudan a entender la evolución.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="1-3-2-conceptos-fundamentales"></a>

### 1.3.2. Conceptos fundamentales

- **C++98/03 como base histórica.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **C++11: move semantics, lambdas, smart pointers y mucho más.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **C++14/17: evolución incremental.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **C++20: concepts, ranges, coroutines y modules.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **versiones posteriores como contexto, no como requisito.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="1-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 1.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="1-3-4-ejemplo-minimo"></a>

### 1.3.4. Ejemplo mínimo

```cpp
static_assert(__cplusplus >= 202002L, "Esta demo requiere C++20");
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="1-3-5-codigo-ejemplo-previsto"></a>

### 1.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/01_programar_cpp_y_el_proceso_de_construccion/03_historia_y_estandares_de_cpp.cpp`

El código completo deberá aislar **Historia y estándares de C++** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="1-3-6-imagenes-y-resultado-visual-previstos"></a>

### 1.3.6. Imágenes y resultado visual previstos

Línea temporal C++98 → C++11 → C++14 → C++17 → C++20 → estándares posteriores.

**Ruta prevista:** `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/03_historia_y_estandares_de_cpp.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="1-3-7-buenas-practicas"></a>

### 1.3.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="1-3-8-errores-frecuentes"></a>

### 1.3.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="1-3-9-mini-resumen"></a>

### 1.3.9. Mini resumen

- **Qué es:** Historia y estándares de C++.
- **Idea central:** El lenguaje ha evolucionado durante décadas.
- **Recordatorio:** C++98/03 como base histórica.
- **Recordatorio:** C++11: move semantics, lambdas, smart pointers y mucho más.
- **Recordatorio:** C++14/17: evolución incremental.
- **Recordatorio:** C++20: concepts, ranges, coroutines y modules.

<a id="1-3-10-conexiones-con-otros-apartados"></a>

### 1.3.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [1.2. Qué es C++ y qué problemas resuelve](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-2-que-es-cpp-y-que-problemas-resuelve) | Es el concepto anterior y aporta el contexto inmediato para **Historia y estándares de C++**. |
| [1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable) | Conecta este concepto con **Objetos, tipos, variables, expresiones y entrada/salida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="1-3-11-posibles-relaciones-con-otras-disciplinas"></a>

### 1.3.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="1-3-12-siguiente-lectura-recomendada"></a>

### 1.3.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas)

---

<a id="1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas"></a>

## 1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas

> **Nivel orientativo:** 🟢 Básico

En Ubuntu utilizaremos principalmente G++. El compilador debe verse como una herramienta independiente del editor: cualquier editor puede producir el mismo archivo .cpp y la terminal permite construirlo de forma reproducible.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N1_4["1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas"]
    N1_4 --> N1_4_1["1.4.1. Idea intuitiva y objetivo"]
    N1_4_1 --> N1_4_2["1.4.2. Conceptos fundamentales"]
    N1_4_2 --> N1_4_3["1.4.3. Cómo interpretar este concepto en C++"]
    N1_4_3 --> N1_4_4["1.4.4. Ejemplo mínimo"]
    N1_4_4 --> N1_4_5["1.4.5. Código ejemplo previsto"]
    N1_4_5 --> N1_4_6["1.4.6. Imágenes y resultado visual previstos"]
    N1_4_6 --> N1_4_7["1.4.7. Vídeo previsto"]
    N1_4_7 --> N1_4_8["1.4.8. Buenas prácticas"]
    N1_4_8 --> N1_4_9["1.4.9. Errores frecuentes"]
    N1_4_9 --> N1_4_10["1.4.10. Mini resumen"]
    N1_4_10 --> N1_4_11["1.4.11. Conexiones con otros apartados"]
    N1_4_11 --> N1_4_12["1.4.12. Posibles relaciones con otras disciplinas"]
    N1_4_12 --> N1_4_13["1.4.13. Siguiente lectura recomendada"]
    click N1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas"
    click N1_4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-1-idea-intuitiva-y-objetivo"
    click N1_4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-2-conceptos-fundamentales"
    click N1_4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-3-como-interpretar-este-concepto-en-cpp"
    click N1_4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-4-ejemplo-minimo"
    click N1_4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-5-codigo-ejemplo-previsto"
    click N1_4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-6-imagenes-y-resultado-visual-previstos"
    click N1_4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-7-video-previsto"
    click N1_4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-8-buenas-practicas"
    click N1_4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-9-errores-frecuentes"
    click N1_4_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-10-mini-resumen"
    click N1_4_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-11-conexiones-con-otros-apartados"
    click N1_4_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-12-posibles-relaciones-con-otras-disciplinas"
    click N1_4_13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-13-siguiente-lectura-recomendada"
```

<a id="1-4-1-idea-intuitiva-y-objetivo"></a>

### 1.4.1. Idea intuitiva y objetivo

En Ubuntu utilizaremos principalmente G++. El compilador debe verse como una herramienta independiente del editor: cualquier editor puede producir el mismo archivo .cpp y la terminal permite construirlo de forma reproducible.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="1-4-2-conceptos-fundamentales"></a>

### 1.4.2. Conceptos fundamentales

- **g++ frente a gcc.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **comprobar versión.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **opciones -std, -Wall, -Wextra y -Wpedantic.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **directorios de trabajo y permisos de ejecución.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="1-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 1.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="1-4-4-ejemplo-minimo"></a>

### 1.4.4. Ejemplo mínimo

```bash
g++ --version

g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp -o programa
./programa
```

<a id="1-4-5-codigo-ejemplo-previsto"></a>

### 1.4.5. Código ejemplo previsto

**Ruta prevista:** `C++/01_programar_cpp_y_el_proceso_de_construccion/04_preparar_ubuntu_gcc_g_y_herramientas_basicas.cpp`

El código completo deberá aislar **Preparar Ubuntu: GCC, G++ y herramientas básicas** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="1-4-6-imagenes-y-resultado-visual-previstos"></a>

### 1.4.6. Imágenes y resultado visual previstos

Captura de terminal con versión, compilación limpia y ejecución.

**Ruta prevista:** `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/04_preparar_ubuntu_gcc_g_y_herramientas_basicas.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="1-4-7-video-previsto"></a>

### 1.4.7. Vídeo previsto

Grabación propia: instalar/verificar G++, compilar y ejecutar desde una terminal limpia.

**Ruta prevista:** `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/04_preparar_ubuntu_gcc_g_y_herramientas_basicas.mp4`

El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="1-4-8-buenas-practicas"></a>

### 1.4.8. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="1-4-9-errores-frecuentes"></a>

### 1.4.9. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="1-4-10-mini-resumen"></a>

### 1.4.10. Mini resumen

- **Qué es:** Preparar Ubuntu: GCC, G++ y herramientas básicas.
- **Idea central:** En Ubuntu utilizaremos principalmente G++.
- **Recordatorio:** g++ frente a gcc.
- **Recordatorio:** comprobar versión.
- **Recordatorio:** opciones -std, -Wall, -Wextra y -Wpedantic.
- **Recordatorio:** directorios de trabajo y permisos de ejecución.

<a id="1-4-11-conexiones-con-otros-apartados"></a>

### 1.4.11. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [1.3. Historia y estándares de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-3-historia-y-estandares-de-cpp) | Es el concepto anterior y aporta el contexto inmediato para **Preparar Ubuntu: GCC, G++ y herramientas básicas**. |
| [1.5. Primer programa y función main](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-5-primer-programa-y-funcion-main) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable) | Conecta este concepto con **Objetos, tipos, variables, expresiones y entrada/salida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="1-4-12-posibles-relaciones-con-otras-disciplinas"></a>

### 1.4.12. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="1-4-13-siguiente-lectura-recomendada"></a>

### 1.4.13. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [1.5. Primer programa y función main](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-5-primer-programa-y-funcion-main)

---

<a id="1-5-primer-programa-y-funcion-main"></a>

## 1.5. Primer programa y función main

> **Nivel orientativo:** 🟢 Básico

Todo programa alojado de C++ tiene un punto de entrada main. En un ejemplo mínimo aparecen ya varios conceptos: una directiva include, un nombre cualificado de la biblioteca estándar, una llamada implícita al runtime y un valor de retorno al sistema.

<a id="1-5-1-idea-intuitiva-y-objetivo"></a>

### 1.5.1. Idea intuitiva y objetivo

Todo programa alojado de C++ tiene un punto de entrada main. En un ejemplo mínimo aparecen ya varios conceptos: una directiva include, un nombre cualificado de la biblioteca estándar, una llamada implícita al runtime y un valor de retorno al sistema.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="1-5-2-conceptos-fundamentales"></a>

### 1.5.2. Conceptos fundamentales

- **#include <iostream>.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **int main().** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::cout.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **códigos de salida.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **caracteres de nueva línea.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="1-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 1.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="1-5-4-ejemplo-minimo"></a>

### 1.5.4. Ejemplo mínimo

```cpp
#include <iostream>

int main() {
    std::cout << "Hola mundo\n";
    return 0;
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="1-5-5-resultado-esperado"></a>

### 1.5.5. Resultado esperado

```text
Hola mundo
```

<a id="1-5-6-codigo-ejemplo-previsto"></a>

### 1.5.6. Código ejemplo previsto

**Ruta prevista:** `C++/01_programar_cpp_y_el_proceso_de_construccion/05_primer_programa_y_funcion_main.cpp`

El código completo deberá aislar **Primer programa y función main** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="1-5-7-buenas-practicas"></a>

### 1.5.7. Buenas prácticas

Preferir '\n' cuando no se necesita forzar un flush.

<a id="1-5-8-errores-frecuentes"></a>

### 1.5.8. Errores frecuentes

Copiar `using namespace std;` en todos los ejemplos sin comprender sus efectos.

---

<a id="1-5-9-mini-resumen"></a>

### 1.5.9. Mini resumen

- **Qué es:** Primer programa y función main.
- **Idea central:** Todo programa alojado de C++ tiene un punto de entrada main.
- **Recordatorio:** #include <iostream>.
- **Recordatorio:** int main().
- **Recordatorio:** std::cout.
- **Recordatorio:** códigos de salida.

<a id="1-5-10-conexiones-con-otros-apartados"></a>

### 1.5.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-4-preparar-ubuntu-gcc-g-y-herramientas-basicas) | Es el concepto anterior y aporta el contexto inmediato para **Primer programa y función main**. |
| [1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable) | Conecta este concepto con **Objetos, tipos, variables, expresiones y entrada/salida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="1-5-11-posibles-relaciones-con-otras-disciplinas"></a>

### 1.5.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="1-5-12-siguiente-lectura-recomendada"></a>

### 1.5.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado)

---

<a id="1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado"></a>

## 1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado

> **Nivel orientativo:** 🟢 Básico

Un archivo fuente no se ejecuta directamente. De forma simplificada pasa por preprocesado, traducción a código objeto y enlazado. Entender esta cadena permite diagnosticar por qué un error de compilación es distinto de un error de linker.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N1_6["1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado"]
    N1_6 --> N1_6_1["1.6.1. Idea intuitiva y objetivo"]
    N1_6_1 --> N1_6_2["1.6.2. Conceptos fundamentales"]
    N1_6_2 --> N1_6_3["1.6.3. Cómo interpretar este concepto en C++"]
    N1_6_3 --> N1_6_4["1.6.4. Ejemplo mínimo"]
    N1_6_4 --> N1_6_5["1.6.5. Código ejemplo previsto"]
    N1_6_5 --> N1_6_6["1.6.6. Imágenes y resultado visual previstos"]
    N1_6_6 --> N1_6_7["1.6.7. Vídeo previsto"]
    N1_6_7 --> N1_6_8["1.6.8. Buenas prácticas"]
    N1_6_8 --> N1_6_9["1.6.9. Errores frecuentes"]
    N1_6_9 --> N1_6_10["1.6.10. Mini resumen"]
    N1_6_10 --> N1_6_11["1.6.11. Conexiones con otros apartados"]
    N1_6_11 --> N1_6_12["1.6.12. Posibles relaciones con otras disciplinas"]
    N1_6_12 --> N1_6_13["1.6.13. Siguiente lectura recomendada"]
    click N1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado"
    click N1_6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-1-idea-intuitiva-y-objetivo"
    click N1_6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-2-conceptos-fundamentales"
    click N1_6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-3-como-interpretar-este-concepto-en-cpp"
    click N1_6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-4-ejemplo-minimo"
    click N1_6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-5-codigo-ejemplo-previsto"
    click N1_6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-6-imagenes-y-resultado-visual-previstos"
    click N1_6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-7-video-previsto"
    click N1_6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-8-buenas-practicas"
    click N1_6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-9-errores-frecuentes"
    click N1_6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-10-mini-resumen"
    click N1_6_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-11-conexiones-con-otros-apartados"
    click N1_6_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-12-posibles-relaciones-con-otras-disciplinas"
    click N1_6_13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-13-siguiente-lectura-recomendada"
```

<a id="1-6-1-idea-intuitiva-y-objetivo"></a>

### 1.6.1. Idea intuitiva y objetivo

Un archivo fuente no se ejecuta directamente. De forma simplificada pasa por preprocesado, traducción a código objeto y enlazado. Entender esta cadena permite diagnosticar por qué un error de compilación es distinto de un error de linker.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="1-6-2-conceptos-fundamentales"></a>

### 1.6.2. Conceptos fundamentales

- **translation unit.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **archivo objeto .o.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **símbolos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **linker.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **bibliotecas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="1-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 1.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="1-6-4-ejemplo-minimo"></a>

### 1.6.4. Ejemplo mínimo

```bash
g++ -std=c++20 -c main.cpp -o main.o
g++ main.o -o programa
./programa
```

<a id="1-6-5-codigo-ejemplo-previsto"></a>

### 1.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/01_programar_cpp_y_el_proceso_de_construccion/06_de_cpp_a_ejecutable_preprocesado_compilacion_y_enlazado.cpp`

El código completo deberá aislar **De .cpp a ejecutable: preprocesado, compilación y enlazado** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="1-6-6-imagenes-y-resultado-visual-previstos"></a>

### 1.6.6. Imágenes y resultado visual previstos

Mermaid detallado .cpp → preprocesador → compilador → .o → linker → ejecutable.

**Ruta prevista:** `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/06_de_cpp_a_ejecutable_preprocesado_compilacion_y_enlazado.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="1-6-7-video-previsto"></a>

### 1.6.7. Vídeo previsto

Vídeo de terminal generando primero main.o y después el ejecutable.

**Ruta prevista:** `C++/assets/01_programar_cpp_y_el_proceso_de_construccion/06_de_cpp_a_ejecutable_preprocesado_compilacion_y_enlazado.mp4`

El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="1-6-8-buenas-practicas"></a>

### 1.6.8. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="1-6-9-errores-frecuentes"></a>

### 1.6.9. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="1-6-10-mini-resumen"></a>

### 1.6.10. Mini resumen

- **Qué es:** De .cpp a ejecutable: preprocesado, compilación y enlazado.
- **Idea central:** Un archivo fuente no se ejecuta directamente.
- **Recordatorio:** translation unit.
- **Recordatorio:** archivo objeto .o.
- **Recordatorio:** símbolos.
- **Recordatorio:** linker.

<a id="1-6-11-conexiones-con-otros-apartados"></a>

### 1.6.11. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [1.5. Primer programa y función main](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-5-primer-programa-y-funcion-main) | Es el concepto anterior y aporta el contexto inmediato para **De .cpp a ejecutable: preprocesado, compilación y enlazado**. |
| [1.7. Comentarios, formato y legibilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-7-comentarios-formato-y-legibilidad) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable) | Conecta este concepto con **Objetos, tipos, variables, expresiones y entrada/salida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="1-6-12-posibles-relaciones-con-otras-disciplinas"></a>

### 1.6.12. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="1-6-13-siguiente-lectura-recomendada"></a>

### 1.6.13. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [1.7. Comentarios, formato y legibilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-7-comentarios-formato-y-legibilidad)

---

<a id="1-7-comentarios-formato-y-legibilidad"></a>

## 1.7. Comentarios, formato y legibilidad

> **Nivel orientativo:** 🟢 Básico

La legibilidad no es un adorno: el código se lee muchas más veces de las que se escribe. Los comentarios deben explicar intención, restricciones o decisiones; no repetir literalmente lo que una instrucción ya expresa.

<a id="1-7-1-idea-intuitiva-y-objetivo"></a>

### 1.7.1. Idea intuitiva y objetivo

La legibilidad no es un adorno: el código se lee muchas más veces de las que se escribe. Los comentarios deben explicar intención, restricciones o decisiones; no repetir literalmente lo que una instrucción ya expresa.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="1-7-2-conceptos-fundamentales"></a>

### 1.7.2. Conceptos fundamentales

- **// y /* ... */.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **indentación consistente.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **nombres expresivos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **comentarios sobre el porqué.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **evitar código comentado permanentemente.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="1-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 1.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="1-7-4-ejemplo-minimo"></a>

### 1.7.4. Ejemplo mínimo

```cpp
// Límite físico del actuador; no superar este valor.
constexpr double velocidad_maxima = 2.0;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="1-7-5-codigo-ejemplo-previsto"></a>

### 1.7.5. Código ejemplo previsto

**Ruta prevista:** `C++/01_programar_cpp_y_el_proceso_de_construccion/07_comentarios_formato_y_legibilidad.cpp`

El código completo deberá aislar **Comentarios, formato y legibilidad** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="1-7-6-buenas-practicas"></a>

### 1.7.6. Buenas prácticas

Nombrar variables y funciones de forma que el comentario pueda centrarse en la intención.

<a id="1-7-7-errores-frecuentes"></a>

### 1.7.7. Errores frecuentes

Comentarios desactualizados, abreviaturas crípticas y bloques gigantes sin funciones.

<a id="1-7-8-mini-resumen"></a>

### 1.7.8. Mini resumen

- **Qué es:** Comentarios, formato y legibilidad.
- **Idea central:** La legibilidad no es un adorno: el código se lee muchas más veces de las que se escribe.
- **Recordatorio:** // y /* ... */.
- **Recordatorio:** indentación consistente.
- **Recordatorio:** nombres expresivos.
- **Recordatorio:** comentarios sobre el porqué.

<a id="1-7-9-conexiones-con-otros-apartados"></a>

### 1.7.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#1-6-de-cpp-a-ejecutable-preprocesado-compilacion-y-enlazado) | Es el concepto anterior y aporta el contexto inmediato para **Comentarios, formato y legibilidad**. |
| [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable) | Conecta este concepto con **Objetos, tipos, variables, expresiones y entrada/salida**, donde la misma base se utiliza desde otra perspectiva. |

<a id="1-7-10-posibles-relaciones-con-otras-disciplinas"></a>

### 1.7.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="1-7-11-siguiente-lectura-recomendada"></a>

### 1.7.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2. Objetos, tipos, variables, expresiones y entrada/salida](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-objetos-tipos-variables-expresiones-y-entrada-salida)

---

## 🧠 Qué deberías saber después del apartado 1

- [ ] Puedo explicar **1.1. Qué significa programar** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **1.2. Qué es C++ y qué problemas resuelve** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **1.3. Historia y estándares de C++** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **1.4. Preparar Ubuntu: GCC, G++ y herramientas básicas** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **1.5. Primer programa y función main** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **1.6. De .cpp a ejecutable: preprocesado, compilación y enlazado** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **1.7. Comentarios, formato y legibilidad** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#1-programar-cpp-y-el-proceso-de-construccion)

---

<a id="2-objetos-tipos-variables-expresiones-y-entrada-salida"></a>

# 2. Objetos, tipos, variables, expresiones y entrada/salida

## Bibliografía y enlaces de interés

- [cppreference — referencia de C++](https://en.cppreference.com/w/cpp/) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Objetos, tipos, variables, expresiones y entrada/salida**.
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) — Guía de buenas prácticas de C++ moderno, especialmente útil para diseño, interfaces, recursos, seguridad y mantenibilidad.
- [WG21 — Comité de estandarización de C++](https://www.open-std.org/jtc1/sc22/wg21/) — Portal del comité de estandarización; útil para entender la evolución del lenguaje y localizar documentos normativos y propuestas.
- [Bjarne Stroustrup — Programming: Principles and Practice Using C++](https://www.stroustrup.com/programming.html) — Libro orientado al aprendizaje progresivo de programación y C++, adecuado para reforzar fundamentos y metodología.
- [Bjarne Stroustrup — publicaciones y A Tour of C++](https://www.stroustrup.com/papers.html) — Material de Bjarne Stroustrup para contexto, diseño del lenguaje y evolución de C++.
- [cppreference — Fundamental types](https://en.cppreference.com/w/cpp/language/types) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Objetos, tipos, variables, expresiones y entrada/salida**.
- [cppreference — Initialization](https://en.cppreference.com/w/cpp/language/initialization) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Objetos, tipos, variables, expresiones y entrada/salida**.
- [cppreference — Expressions](https://en.cppreference.com/w/cpp/language/expressions) — Referencia técnica para consultar las reglas, sintaxis y biblioteca estándar relacionadas con **Objetos, tipos, variables, expresiones y entrada/salida**.

C++ razona constantemente en términos de tipos y objetos. Este bloque establece la base para comprender qué se almacena, cómo se inicializa, qué operaciones son válidas y cuándo una conversión puede perder información.

Este bloque agrupa los conceptos **2.1–2.10**. La lectura recomendada sigue la numeración, porque cada subapartado prepara vocabulario o reglas que reaparecen en los siguientes.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    CPP(["C++"])
    CPP --> MAIN["2. Objetos, tipos, variables, expresiones y entrada/salida"]
    MAIN --> T1["2.1. Objeto, valor, tipo y variable"]
    MAIN --> T2["2.2. Tipos fundamentales"]
    MAIN --> T3["2.3. Declaración, definición e inicialización"]
    MAIN --> T4["2.4. Literales y sufijos"]
    MAIN --> T5["2.5. const, constexpr, consteval y constinit"]
    MAIN --> T6["2.6. auto, decltype y deducción de tipos"]
    MAIN --> T7["2.7. Operadores, precedencia y cortocircuito"]
    MAIN --> T8["2.8. Conversiones y casts"]
    MAIN --> T9["2.9. Entrada, salida y std::string"]
    MAIN --> T10["2.10. Enumeraciones, enum class y alias de tipo"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef main fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    class CPP root;
    class MAIN main;
    click MAIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-objetos-tipos-variables-expresiones-y-entrada-salida" "Ir al apartado 2"
    click T1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable" "Ir a 2.1"
    click T2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-tipos-fundamentales" "Ir a 2.2"
    click T3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-3-declaracion-definicion-e-inicializacion" "Ir a 2.3"
    click T4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-4-literales-y-sufijos" "Ir a 2.4"
    click T5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-const-constexpr-consteval-y-constinit" "Ir a 2.5"
    click T6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-6-auto-decltype-y-deduccion-de-tipos" "Ir a 2.6"
    click T7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-7-operadores-precedencia-y-cortocircuito" "Ir a 2.7"
    click T8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-8-conversiones-y-casts" "Ir a 2.8"
    click T9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-entrada-salida-y-std-string" "Ir a 2.9"
    click T10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-enumeraciones-enum-class-y-alias-de-tipo" "Ir a 2.10"
```

<a id="2-1-objeto-valor-tipo-y-variable"></a>

## 2.1. Objeto, valor, tipo y variable

> **Nivel orientativo:** 🟢 Básico

Una variable es un nombre asociado a un objeto; el objeto tiene un tipo y en cada instante posee un valor y un tiempo de vida. Separar estos conceptos evita confundir el nombre escrito en el código con los bytes reales que existen durante la ejecución.

<a id="2-1-1-idea-intuitiva-y-objetivo"></a>

### 2.1.1. Idea intuitiva y objetivo

Una variable es un nombre asociado a un objeto; el objeto tiene un tipo y en cada instante posee un valor y un tiempo de vida. Separar estos conceptos evita confundir el nombre escrito en el código con los bytes reales que existen durante la ejecución.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-1-2-conceptos-fundamentales"></a>

### 2.1.2. Conceptos fundamentales

- **identidad del objeto.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tipo estático.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **valor almacenado.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **nombre y ámbito.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **tiempo de vida.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-1-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.1.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-1-4-ejemplo-minimo"></a>

### 2.1.4. Ejemplo mínimo

```cpp
int numero_motores = 4;
double velocidad = 1.25;
bool activo = true;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-1-5-codigo-ejemplo-previsto"></a>

### 2.1.5. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/01_objeto_valor_tipo_y_variable.cpp`

El código completo deberá aislar **Objeto, valor, tipo y variable** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-1-6-buenas-practicas"></a>

### 2.1.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="2-1-7-errores-frecuentes"></a>

### 2.1.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-1-8-mini-resumen"></a>

### 2.1.8. Mini resumen

- **Qué es:** Objeto, valor, tipo y variable.
- **Idea central:** Una variable es un nombre asociado a un objeto; el objeto tiene un tipo y en cada instante posee un valor y un tiempo de vida.
- **Recordatorio:** identidad del objeto.
- **Recordatorio:** tipo estático.
- **Recordatorio:** valor almacenado.
- **Recordatorio:** nombre y ámbito.

<a id="2-1-9-conexiones-con-otros-apartados"></a>

### 2.1.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.2. Tipos fundamentales](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-tipos-fundamentales) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-1-10-posibles-relaciones-con-otras-disciplinas"></a>

### 2.1.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-1-11-siguiente-lectura-recomendada"></a>

### 2.1.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2.2. Tipos fundamentales](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-tipos-fundamentales)

---

<a id="2-2-tipos-fundamentales"></a>

## 2.2. Tipos fundamentales

> **Nivel orientativo:** 🟢 Básico

Los tipos fundamentales cubren booleanos, caracteres, enteros y coma flotante. No debe asumirse un tamaño exacto salvo que el estándar o un tipo de anchura fija lo garantice; para límites se utiliza std::numeric_limits.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N2_2["2.2. Tipos fundamentales"]
    N2_2 --> N2_2_1["2.2.1. Idea intuitiva y objetivo"]
    N2_2_1 --> N2_2_2["2.2.2. Conceptos fundamentales"]
    N2_2_2 --> N2_2_3["2.2.3. Cómo interpretar este concepto en C++"]
    N2_2_3 --> N2_2_4["2.2.4. Ejemplo mínimo"]
    N2_2_4 --> N2_2_5["2.2.5. Código ejemplo previsto"]
    N2_2_5 --> N2_2_6["2.2.6. Imágenes y resultado visual previstos"]
    N2_2_6 --> N2_2_7["2.2.7. Buenas prácticas"]
    N2_2_7 --> N2_2_8["2.2.8. Errores frecuentes"]
    N2_2_8 --> N2_2_9["2.2.9. Mini resumen"]
    N2_2_9 --> N2_2_10["2.2.10. Conexiones con otros apartados"]
    N2_2_10 --> N2_2_11["2.2.11. Posibles relaciones con otras disciplinas"]
    N2_2_11 --> N2_2_12["2.2.12. Siguiente lectura recomendada"]
    click N2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-tipos-fundamentales"
    click N2_2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-1-idea-intuitiva-y-objetivo"
    click N2_2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-2-conceptos-fundamentales"
    click N2_2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-3-como-interpretar-este-concepto-en-cpp"
    click N2_2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-4-ejemplo-minimo"
    click N2_2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-5-codigo-ejemplo-previsto"
    click N2_2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-6-imagenes-y-resultado-visual-previstos"
    click N2_2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-7-buenas-practicas"
    click N2_2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-8-errores-frecuentes"
    click N2_2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-9-mini-resumen"
    click N2_2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-10-conexiones-con-otros-apartados"
    click N2_2_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-11-posibles-relaciones-con-otras-disciplinas"
    click N2_2_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-12-siguiente-lectura-recomendada"
```

<a id="2-2-1-idea-intuitiva-y-objetivo"></a>

### 2.2.1. Idea intuitiva y objetivo

Los tipos fundamentales cubren booleanos, caracteres, enteros y coma flotante. No debe asumirse un tamaño exacto salvo que el estándar o un tipo de anchura fija lo garantice; para límites se utiliza std::numeric_limits.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-2-2-conceptos-fundamentales"></a>

### 2.2.2. Conceptos fundamentales

- **bool.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **char y variantes.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **signed/unsigned.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **short/int/long/long long.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **float/double/long double.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::size_t.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-2-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.2.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-2-4-ejemplo-minimo"></a>

### 2.2.4. Ejemplo mínimo

```cpp
#include <limits>
#include <iostream>

int main() {
    std::cout << std::numeric_limits<int>::max() << "\n";
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-2-5-codigo-ejemplo-previsto"></a>

### 2.2.5. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/02_tipos_fundamentales.cpp`

El código completo deberá aislar **Tipos fundamentales** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-2-6-imagenes-y-resultado-visual-previstos"></a>

### 2.2.6. Imágenes y resultado visual previstos

Tabla propia con categorías, propósito y ejemplos, evitando prometer tamaños dependientes de plataforma.

**Ruta prevista:** `C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/02_tipos_fundamentales.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="2-2-7-buenas-practicas"></a>

### 2.2.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="2-2-8-errores-frecuentes"></a>

### 2.2.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-2-9-mini-resumen"></a>

### 2.2.9. Mini resumen

- **Qué es:** Tipos fundamentales.
- **Idea central:** Los tipos fundamentales cubren booleanos, caracteres, enteros y coma flotante.
- **Recordatorio:** bool.
- **Recordatorio:** char y variantes.
- **Recordatorio:** signed/unsigned.
- **Recordatorio:** short/int/long/long long.

<a id="2-2-10-conexiones-con-otros-apartados"></a>

### 2.2.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.1. Objeto, valor, tipo y variable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-1-objeto-valor-tipo-y-variable) | Es el concepto anterior y aporta el contexto inmediato para **Tipos fundamentales**. |
| [2.3. Declaración, definición e inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-3-declaracion-definicion-e-inicializacion) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-2-11-posibles-relaciones-con-otras-disciplinas"></a>

### 2.2.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-2-12-siguiente-lectura-recomendada"></a>

### 2.2.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2.3. Declaración, definición e inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-3-declaracion-definicion-e-inicializacion)

---

<a id="2-3-declaracion-definicion-e-inicializacion"></a>

## 2.3. Declaración, definición e inicialización

> **Nivel orientativo:** 🟢 Básico

Inicializar un objeto en el momento de crearlo reduce estados inválidos. C++ ofrece varias formas de inicialización; la inicialización con llaves es especialmente útil para detectar conversiones estrechantes.

<a id="2-3-1-idea-intuitiva-y-objetivo"></a>

### 2.3.1. Idea intuitiva y objetivo

Inicializar un objeto en el momento de crearlo reduce estados inválidos. C++ ofrece varias formas de inicialización; la inicialización con llaves es especialmente útil para detectar conversiones estrechantes.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-3-2-conceptos-fundamentales"></a>

### 2.3.2. Conceptos fundamentales

- **default-initialization.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **value-initialization.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **direct initialization.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **list initialization.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **narrowing.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-3-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.3.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-3-4-ejemplo-minimo"></a>

### 2.3.4. Ejemplo mínimo

```cpp
int a = 10;
int b{20};
double c{3.5};
// int d{3.5}; // error: narrowing
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-3-5-codigo-ejemplo-previsto"></a>

### 2.3.5. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/03_declaracion_definicion_e_inicializacion.cpp`

El código completo deberá aislar **Declaración, definición e inicialización** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-3-6-buenas-practicas"></a>

### 2.3.6. Buenas prácticas

Inicializar siempre que sea posible y preferir estados válidos desde la construcción.

<a id="2-3-7-errores-frecuentes"></a>

### 2.3.7. Errores frecuentes

Declarar una variable y asignarla mucho después sin necesidad.

---

<a id="2-3-8-mini-resumen"></a>

### 2.3.8. Mini resumen

- **Qué es:** Declaración, definición e inicialización.
- **Idea central:** Inicializar un objeto en el momento de crearlo reduce estados inválidos.
- **Recordatorio:** default-initialization.
- **Recordatorio:** value-initialization.
- **Recordatorio:** direct initialization.
- **Recordatorio:** list initialization.

<a id="2-3-9-conexiones-con-otros-apartados"></a>

### 2.3.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.2. Tipos fundamentales](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-2-tipos-fundamentales) | Es el concepto anterior y aporta el contexto inmediato para **Declaración, definición e inicialización**. |
| [2.4. Literales y sufijos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-4-literales-y-sufijos) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-3-10-posibles-relaciones-con-otras-disciplinas"></a>

### 2.3.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-3-11-siguiente-lectura-recomendada"></a>

### 2.3.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2.4. Literales y sufijos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-4-literales-y-sufijos)

---

<a id="2-4-literales-y-sufijos"></a>

## 2.4. Literales y sufijos

> **Nivel orientativo:** 🟢 Básico

Los literales escriben valores directamente en el código. Su forma determina un tipo inicial: 42 suele ser int, 3.14 suele ser double y los sufijos permiten expresar intenciones diferentes.

<a id="2-4-1-idea-intuitiva-y-objetivo"></a>

### 2.4.1. Idea intuitiva y objetivo

Los literales escriben valores directamente en el código. Su forma determina un tipo inicial: 42 suele ser int, 3.14 suele ser double y los sufijos permiten expresar intenciones diferentes.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-4-2-conceptos-fundamentales"></a>

### 2.4.2. Conceptos fundamentales

- **literales enteros.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **binario/hexadecimal.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **separadores de dígitos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **float f.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **caracteres y cadenas.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **nullptr.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-4-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.4.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-4-4-ejemplo-minimo"></a>

### 2.4.4. Ejemplo mínimo

```cpp
auto mascara = 0b1010'0101;
auto radio = 0.05f;
auto nombre = "robot";
auto sin_objeto = nullptr;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-4-5-codigo-ejemplo-previsto"></a>

### 2.4.5. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/04_literales_y_sufijos.cpp`

El código completo deberá aislar **Literales y sufijos** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-4-6-buenas-practicas"></a>

### 2.4.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="2-4-7-errores-frecuentes"></a>

### 2.4.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-4-8-mini-resumen"></a>

### 2.4.8. Mini resumen

- **Qué es:** Literales y sufijos.
- **Idea central:** Los literales escriben valores directamente en el código.
- **Recordatorio:** literales enteros.
- **Recordatorio:** binario/hexadecimal.
- **Recordatorio:** separadores de dígitos.
- **Recordatorio:** float f.

<a id="2-4-9-conexiones-con-otros-apartados"></a>

### 2.4.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.3. Declaración, definición e inicialización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-3-declaracion-definicion-e-inicializacion) | Es el concepto anterior y aporta el contexto inmediato para **Literales y sufijos**. |
| [2.5. const, constexpr, consteval y constinit](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-const-constexpr-consteval-y-constinit) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-4-10-posibles-relaciones-con-otras-disciplinas"></a>

### 2.4.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-4-11-siguiente-lectura-recomendada"></a>

### 2.4.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2.5. const, constexpr, consteval y constinit](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-const-constexpr-consteval-y-constinit)

---

<a id="2-5-const-constexpr-consteval-y-constinit"></a>

## 2.5. const, constexpr, consteval y constinit

> **Nivel orientativo:** 🟢 Básico

Estas palabras no significan lo mismo. const impide modificar mediante ese acceso; constexpr permite uso en expresiones constantes cuando se cumplen las reglas; consteval obliga a evaluación en compilación; constinit exige inicialización estática constante sin volver constante al objeto.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N2_5["2.5. const, constexpr, consteval y constinit"]
    N2_5 --> N2_5_1["2.5.1. Idea intuitiva y objetivo"]
    N2_5_1 --> N2_5_2["2.5.2. Conceptos fundamentales"]
    N2_5_2 --> N2_5_3["2.5.3. Cómo interpretar este concepto en C++"]
    N2_5_3 --> N2_5_4["2.5.4. Ejemplo mínimo"]
    N2_5_4 --> N2_5_5["2.5.5. Código ejemplo previsto"]
    N2_5_5 --> N2_5_6["2.5.6. Imágenes y resultado visual previstos"]
    N2_5_6 --> N2_5_7["2.5.7. Buenas prácticas"]
    N2_5_7 --> N2_5_8["2.5.8. Errores frecuentes"]
    N2_5_8 --> N2_5_9["2.5.9. Mini resumen"]
    N2_5_9 --> N2_5_10["2.5.10. Conexiones con otros apartados"]
    N2_5_10 --> N2_5_11["2.5.11. Posibles relaciones con otras disciplinas"]
    N2_5_11 --> N2_5_12["2.5.12. Siguiente lectura recomendada"]
    click N2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-const-constexpr-consteval-y-constinit"
    click N2_5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-1-idea-intuitiva-y-objetivo"
    click N2_5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-2-conceptos-fundamentales"
    click N2_5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-3-como-interpretar-este-concepto-en-cpp"
    click N2_5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-4-ejemplo-minimo"
    click N2_5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-5-codigo-ejemplo-previsto"
    click N2_5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-6-imagenes-y-resultado-visual-previstos"
    click N2_5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-7-buenas-practicas"
    click N2_5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-8-errores-frecuentes"
    click N2_5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-9-mini-resumen"
    click N2_5_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-10-conexiones-con-otros-apartados"
    click N2_5_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-11-posibles-relaciones-con-otras-disciplinas"
    click N2_5_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-12-siguiente-lectura-recomendada"
```

<a id="2-5-1-idea-intuitiva-y-objetivo"></a>

### 2.5.1. Idea intuitiva y objetivo

Estas palabras no significan lo mismo. const impide modificar mediante ese acceso; constexpr permite uso en expresiones constantes cuando se cumplen las reglas; consteval obliga a evaluación en compilación; constinit exige inicialización estática constante sin volver constante al objeto.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-5-2-conceptos-fundamentales"></a>

### 2.5.2. Conceptos fundamentales

- **const-correctness.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **constexpr variables y funciones.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **consteval C++20.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **constinit C++20.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **diferencia entre inmutabilidad y evaluación en compilación.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-5-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.5.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-5-4-ejemplo-minimo"></a>

### 2.5.4. Ejemplo mínimo

```cpp
constexpr double cuadrado(double x) { return x * x; }
consteval int id_fijo() { return 42; }

constexpr auto area = cuadrado(3.0);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-5-5-codigo-ejemplo-previsto"></a>

### 2.5.5. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/05_const_constexpr_consteval_y_constinit.cpp`

El código completo deberá aislar **const, constexpr, consteval y constinit** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-5-6-imagenes-y-resultado-visual-previstos"></a>

### 2.5.6. Imágenes y resultado visual previstos

Diagrama que separe «no modificable» de «conocido en compilación».

**Ruta prevista:** `C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/05_const_constexpr_consteval_y_constinit.png`

La imagen deberá mostrar el estado, flujo o relación entre elementos que no resulte igual de clara mediante texto o salida de terminal.

<a id="2-5-7-buenas-practicas"></a>

### 2.5.7. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="2-5-8-errores-frecuentes"></a>

### 2.5.8. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-5-9-mini-resumen"></a>

### 2.5.9. Mini resumen

- **Qué es:** const, constexpr, consteval y constinit.
- **Idea central:** Estas palabras no significan lo mismo.
- **Recordatorio:** const-correctness.
- **Recordatorio:** constexpr variables y funciones.
- **Recordatorio:** consteval C++20.
- **Recordatorio:** constinit C++20.

<a id="2-5-10-conexiones-con-otros-apartados"></a>

### 2.5.10. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.4. Literales y sufijos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-4-literales-y-sufijos) | Es el concepto anterior y aporta el contexto inmediato para **const, constexpr, consteval y constinit**. |
| [2.6. auto, decltype y deducción de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-6-auto-decltype-y-deduccion-de-tipos) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-5-11-posibles-relaciones-con-otras-disciplinas"></a>

### 2.5.11. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-5-12-siguiente-lectura-recomendada"></a>

### 2.5.12. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2.6. auto, decltype y deducción de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-6-auto-decltype-y-deduccion-de-tipos)

---

<a id="2-6-auto-decltype-y-deduccion-de-tipos"></a>

## 2.6. auto, decltype y deducción de tipos

> **Nivel orientativo:** 🟢 Básico

La deducción evita repetir tipos largos, pero el tipo no desaparece. auto deduce a partir del inicializador; decltype permite preguntar por el tipo de una expresión siguiendo reglas específicas.

<a id="2-6-1-idea-intuitiva-y-objetivo"></a>

### 2.6.1. Idea intuitiva y objetivo

La deducción evita repetir tipos largos, pero el tipo no desaparece. auto deduce a partir del inicializador; decltype permite preguntar por el tipo de una expresión siguiendo reglas específicas.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-6-2-conceptos-fundamentales"></a>

### 2.6.2. Conceptos fundamentales

- **auto.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **auto& y const auto&.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **decltype.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **decltype(auto).** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **cuándo la deducción mejora o empeora legibilidad.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-6-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.6.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-6-4-ejemplo-minimo"></a>

### 2.6.4. Ejemplo mínimo

```cpp
std::vector<int> datos{1, 2, 3};
auto it = datos.begin();
const auto& primero = datos.front();
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-6-5-codigo-ejemplo-previsto"></a>

### 2.6.5. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/06_auto_decltype_y_deduccion_de_tipos.cpp`

El código completo deberá aislar **auto, decltype y deducción de tipos** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-6-6-buenas-practicas"></a>

### 2.6.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="2-6-7-errores-frecuentes"></a>

### 2.6.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-6-8-mini-resumen"></a>

### 2.6.8. Mini resumen

- **Qué es:** auto, decltype y deducción de tipos.
- **Idea central:** La deducción evita repetir tipos largos, pero el tipo no desaparece.
- **Recordatorio:** auto.
- **Recordatorio:** auto& y const auto&.
- **Recordatorio:** decltype.
- **Recordatorio:** decltype(auto).

<a id="2-6-9-conexiones-con-otros-apartados"></a>

### 2.6.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.5. const, constexpr, consteval y constinit](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-5-const-constexpr-consteval-y-constinit) | Es el concepto anterior y aporta el contexto inmediato para **auto, decltype y deducción de tipos**. |
| [2.7. Operadores, precedencia y cortocircuito](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-7-operadores-precedencia-y-cortocircuito) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-6-10-posibles-relaciones-con-otras-disciplinas"></a>

### 2.6.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-6-11-siguiente-lectura-recomendada"></a>

### 2.6.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2.7. Operadores, precedencia y cortocircuito](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-7-operadores-precedencia-y-cortocircuito)

---

<a id="2-7-operadores-precedencia-y-cortocircuito"></a>

## 2.7. Operadores, precedencia y cortocircuito

> **Nivel orientativo:** 🟢 Básico

Las expresiones combinan operadores y operandos. La precedencia decide agrupación sintáctica, pero no debe utilizarse como sustituto de claridad. && y || cortocircuitan, lo que permite proteger accesos posteriores.

<a id="2-7-1-idea-intuitiva-y-objetivo"></a>

### 2.7.1. Idea intuitiva y objetivo

Las expresiones combinan operadores y operandos. La precedencia decide agrupación sintáctica, pero no debe utilizarse como sustituto de claridad. && y || cortocircuitan, lo que permite proteger accesos posteriores.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-7-2-conceptos-fundamentales"></a>

### 2.7.2. Conceptos fundamentales

- **aritméticos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **comparación.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **lógicos.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **asignación compuesta.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **incremento.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **precedencia.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **short-circuit.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-7-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.7.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-7-4-ejemplo-minimo"></a>

### 2.7.4. Ejemplo mínimo

```cpp
if (sensor != nullptr && sensor->valido()) {
    // La segunda parte solo se evalúa si sensor no es nulo.
}
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-7-5-codigo-ejemplo-previsto"></a>

### 2.7.5. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/07_operadores_precedencia_y_cortocircuito.cpp`

El código completo deberá aislar **Operadores, precedencia y cortocircuito** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-7-6-buenas-practicas"></a>

### 2.7.6. Buenas prácticas

Usar paréntesis cuando mejoren lectura aunque la precedencia ya sea correcta.

<a id="2-7-7-errores-frecuentes"></a>

### 2.7.7. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-7-8-mini-resumen"></a>

### 2.7.8. Mini resumen

- **Qué es:** Operadores, precedencia y cortocircuito.
- **Idea central:** Las expresiones combinan operadores y operandos.
- **Recordatorio:** aritméticos.
- **Recordatorio:** comparación.
- **Recordatorio:** lógicos.
- **Recordatorio:** asignación compuesta.

<a id="2-7-9-conexiones-con-otros-apartados"></a>

### 2.7.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.6. auto, decltype y deducción de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-6-auto-decltype-y-deduccion-de-tipos) | Es el concepto anterior y aporta el contexto inmediato para **Operadores, precedencia y cortocircuito**. |
| [2.8. Conversiones y casts](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-8-conversiones-y-casts) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-7-10-posibles-relaciones-con-otras-disciplinas"></a>

### 2.7.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-7-11-siguiente-lectura-recomendada"></a>

### 2.7.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2.8. Conversiones y casts](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-8-conversiones-y-casts)

---

<a id="2-8-conversiones-y-casts"></a>

## 2.8. Conversiones y casts

> **Nivel orientativo:** 🟢 Básico

C++ realiza algunas conversiones implícitas, pero las conversiones explícitas deben expresar intención. static_cast cubre muchas conversiones verificables; dynamic_cast se asocia al polimorfismo; const_cast y reinterpret_cast son herramientas de uso mucho más delicado.

<a id="2-8-1-idea-intuitiva-y-objetivo"></a>

### 2.8.1. Idea intuitiva y objetivo

C++ realiza algunas conversiones implícitas, pero las conversiones explícitas deben expresar intención. static_cast cubre muchas conversiones verificables; dynamic_cast se asocia al polimorfismo; const_cast y reinterpret_cast son herramientas de uso mucho más delicado.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-8-2-conceptos-fundamentales"></a>

### 2.8.2. Conceptos fundamentales

- **promociones.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **narrowing.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **static_cast.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **dynamic_cast.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **const_cast.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **reinterpret_cast.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-8-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.8.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-8-4-ejemplo-minimo"></a>

### 2.8.4. Ejemplo mínimo

```cpp
double distancia = 3.75;
int metros = static_cast<int>(distancia);
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-8-5-codigo-ejemplo-previsto"></a>

### 2.8.5. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/08_conversiones_y_casts.cpp`

El código completo deberá aislar **Conversiones y casts** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-8-6-buenas-practicas"></a>

### 2.8.6. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="2-8-7-errores-frecuentes"></a>

### 2.8.7. Errores frecuentes

Usar casts estilo C porque ocultan qué clase de conversión se está solicitando.

---

<a id="2-8-8-mini-resumen"></a>

### 2.8.8. Mini resumen

- **Qué es:** Conversiones y casts.
- **Idea central:** C++ realiza algunas conversiones implícitas, pero las conversiones explícitas deben expresar intención.
- **Recordatorio:** promociones.
- **Recordatorio:** narrowing.
- **Recordatorio:** static_cast.
- **Recordatorio:** dynamic_cast.

<a id="2-8-9-conexiones-con-otros-apartados"></a>

### 2.8.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.7. Operadores, precedencia y cortocircuito](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-7-operadores-precedencia-y-cortocircuito) | Es el concepto anterior y aporta el contexto inmediato para **Conversiones y casts**. |
| [2.9. Entrada, salida y std::string](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-entrada-salida-y-std-string) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-8-10-posibles-relaciones-con-otras-disciplinas"></a>

### 2.8.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-8-11-siguiente-lectura-recomendada"></a>

### 2.8.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2.9. Entrada, salida y std::string](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-entrada-salida-y-std-string)

---

<a id="2-9-entrada-salida-y-std-string"></a>

## 2.9. Entrada, salida y std::string

> **Nivel orientativo:** 🟢 Básico

La entrada/salida formateada básica se realiza con streams. La entrada externa siempre puede fallar y debe validarse. Para texto de propósito general, std::string gestiona almacenamiento y tamaño automáticamente.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N2_9["2.9. Entrada, salida y std::string"]
    N2_9 --> N2_9_1["2.9.1. Idea intuitiva y objetivo"]
    N2_9_1 --> N2_9_2["2.9.2. Conceptos fundamentales"]
    N2_9_2 --> N2_9_3["2.9.3. Cómo interpretar este concepto en C++"]
    N2_9_3 --> N2_9_4["2.9.4. Ejemplo mínimo"]
    N2_9_4 --> N2_9_5["2.9.5. Resultado esperado"]
    N2_9_5 --> N2_9_6["2.9.6. Código ejemplo previsto"]
    N2_9_6 --> N2_9_7["2.9.7. Vídeo previsto"]
    N2_9_7 --> N2_9_8["2.9.8. Buenas prácticas"]
    N2_9_8 --> N2_9_9["2.9.9. Errores frecuentes"]
    N2_9_9 --> N2_9_10["2.9.10. Mini resumen"]
    N2_9_10 --> N2_9_11["2.9.11. Conexiones con otros apartados"]
    N2_9_11 --> N2_9_12["2.9.12. Posibles relaciones con otras disciplinas"]
    N2_9_12 --> N2_9_13["2.9.13. Siguiente lectura recomendada"]
    click N2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-entrada-salida-y-std-string"
    click N2_9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-1-idea-intuitiva-y-objetivo"
    click N2_9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-2-conceptos-fundamentales"
    click N2_9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-3-como-interpretar-este-concepto-en-cpp"
    click N2_9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-4-ejemplo-minimo"
    click N2_9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-5-resultado-esperado"
    click N2_9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-6-codigo-ejemplo-previsto"
    click N2_9_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-7-video-previsto"
    click N2_9_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-8-buenas-practicas"
    click N2_9_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-9-errores-frecuentes"
    click N2_9_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-10-mini-resumen"
    click N2_9_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-11-conexiones-con-otros-apartados"
    click N2_9_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-12-posibles-relaciones-con-otras-disciplinas"
    click N2_9_13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-13-siguiente-lectura-recomendada"
```

<a id="2-9-1-idea-intuitiva-y-objetivo"></a>

### 2.9.1. Idea intuitiva y objetivo

La entrada/salida formateada básica se realiza con streams. La entrada externa siempre puede fallar y debe validarse. Para texto de propósito general, std::string gestiona almacenamiento y tamaño automáticamente.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-9-2-conceptos-fundamentales"></a>

### 2.9.2. Conceptos fundamentales

- **std::cout/std::cerr.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::cin.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **estado de stream.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::string.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **std::getline.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **mezcla de >> y getline.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-9-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.9.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-9-4-ejemplo-minimo"></a>

### 2.9.4. Ejemplo mínimo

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

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-9-5-resultado-esperado"></a>

### 2.9.5. Resultado esperado

```text
Nombre: Ada
Hola, Ada
```

<a id="2-9-6-codigo-ejemplo-previsto"></a>

### 2.9.6. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/09_entrada_salida_y_std_string.cpp`

El código completo deberá aislar **Entrada, salida y std::string** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-9-7-video-previsto"></a>

### 2.9.7. Vídeo previsto

Vídeo propio de terminal introduciendo datos válidos e inválidos para observar el estado del stream.

**Ruta prevista:** `C++/assets/02_objetos_tipos_variables_expresiones_y_entrada_salida/09_entrada_salida_y_std_string.mp4`

El vídeo será corto y demostrativo: deberá mostrar la ejecución o evolución temporal que una captura estática no puede representar adecuadamente.

<a id="2-9-8-buenas-practicas"></a>

### 2.9.8. Buenas prácticas

Preferir la forma que haga explícitas intención, ownership, lifetime y restricciones; reutilizar la biblioteca estándar antes de duplicar una abstracción existente.

<a id="2-9-9-errores-frecuentes"></a>

### 2.9.9. Errores frecuentes

Quedarse en la sintaxis e ignorar precondiciones, conversiones, tiempo de vida o invalidación de referencias e iteradores.

---

<a id="2-9-10-mini-resumen"></a>

### 2.9.10. Mini resumen

- **Qué es:** Entrada, salida y std::string.
- **Idea central:** La entrada/salida formateada básica se realiza con streams.
- **Recordatorio:** std::cout/std::cerr.
- **Recordatorio:** std::cin.
- **Recordatorio:** estado de stream.
- **Recordatorio:** std::string.

<a id="2-9-11-conexiones-con-otros-apartados"></a>

### 2.9.11. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.8. Conversiones y casts](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-8-conversiones-y-casts) | Es el concepto anterior y aporta el contexto inmediato para **Entrada, salida y std::string**. |
| [2.10. Enumeraciones, enum class y alias de tipo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-enumeraciones-enum-class-y-alias-de-tipo) | Continúa la progresión del apartado y reutiliza las ideas introducidas aquí. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-9-12-posibles-relaciones-con-otras-disciplinas"></a>

### 2.9.12. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-9-13-siguiente-lectura-recomendada"></a>

### 2.9.13. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [2.10. Enumeraciones, enum class y alias de tipo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-enumeraciones-enum-class-y-alias-de-tipo)

---

<a id="2-10-enumeraciones-enum-class-y-alias-de-tipo"></a>

## 2.10. Enumeraciones, enum class y alias de tipo

> **Nivel orientativo:** 🟢 Básico

Las enumeraciones representan conjuntos cerrados de valores con nombre. enum class evita conversiones implícitas no deseadas y mantiene los enumeradores dentro de su ámbito. Los alias con using permiten dar nombres de dominio a tipos complejos sin crear un tipo nuevo.

### Mapa del subapartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    N2_10["2.10. Enumeraciones, enum class y alias de tipo"]
    N2_10 --> N2_10_1["2.10.1. Idea intuitiva y objetivo"]
    N2_10_1 --> N2_10_2["2.10.2. Conceptos fundamentales"]
    N2_10_2 --> N2_10_3["2.10.3. Cómo interpretar este concepto en C++"]
    N2_10_3 --> N2_10_4["2.10.4. Ejemplo mínimo"]
    N2_10_4 --> N2_10_5["2.10.5. Código ejemplo previsto"]
    N2_10_5 --> N2_10_6["2.10.6. Buenas prácticas"]
    N2_10_6 --> N2_10_7["2.10.7. Errores frecuentes"]
    N2_10_7 --> N2_10_8["2.10.8. Mini resumen"]
    N2_10_8 --> N2_10_9["2.10.9. Conexiones con otros apartados"]
    N2_10_9 --> N2_10_10["2.10.10. Posibles relaciones con otras disciplinas"]
    N2_10_10 --> N2_10_11["2.10.11. Siguiente lectura recomendada"]
    click N2_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-enumeraciones-enum-class-y-alias-de-tipo"
    click N2_10_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-1-idea-intuitiva-y-objetivo"
    click N2_10_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-2-conceptos-fundamentales"
    click N2_10_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-3-como-interpretar-este-concepto-en-cpp"
    click N2_10_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-4-ejemplo-minimo"
    click N2_10_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-5-codigo-ejemplo-previsto"
    click N2_10_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-6-buenas-practicas"
    click N2_10_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-7-errores-frecuentes"
    click N2_10_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-8-mini-resumen"
    click N2_10_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-9-conexiones-con-otros-apartados"
    click N2_10_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-10-posibles-relaciones-con-otras-disciplinas"
    click N2_10_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-10-11-siguiente-lectura-recomendada"
```

<a id="2-10-1-idea-intuitiva-y-objetivo"></a>

### 2.10.1. Idea intuitiva y objetivo

Las enumeraciones representan conjuntos cerrados de valores con nombre. enum class evita conversiones implícitas no deseadas y mantiene los enumeradores dentro de su ámbito. Los alias con using permiten dar nombres de dominio a tipos complejos sin crear un tipo nuevo.

La meta es poder reconocer el concepto en código real y explicar qué problema resuelve antes de memorizar la sintaxis.

<a id="2-10-2-conceptos-fundamentales"></a>

### 2.10.2. Conceptos fundamentales

- **enum frente a enum class.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **underlying type.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **scoped enumerators.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **using Alias = Tipo.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.
- **alias no crea un tipo distinto.** Debe poder identificarse en código y relacionarse con el contrato del tipo, expresión u operación correspondiente.

<a id="2-10-3-como-interpretar-este-concepto-en-cpp"></a>

### 2.10.3. Cómo interpretar este concepto en C++

Para analizar código de este tema conviene responder, en este orden:

1. ¿Qué tipos y objetos participan?
2. ¿Quién posee o modifica cada dato?
3. ¿Qué operaciones permite el lenguaje y cuáles dependen de la biblioteca?
4. ¿Qué restricciones de ámbito, lifetime, conversión o invalidación aparecen?
5. ¿Qué parte es garantía del estándar y qué parte depende del compilador o plataforma?

<a id="2-10-4-ejemplo-minimo"></a>

### 2.10.4. Ejemplo mínimo

```cpp
enum class Modo { manual, automatico, emergencia };
using Metros = double;
Modo modo = Modo::manual;
```

El fragmento es deliberadamente corto: el programa completo se almacenará en el repositorio para que la explicación no quede enterrada en código extenso.

<a id="2-10-5-codigo-ejemplo-previsto"></a>

### 2.10.5. Código ejemplo previsto

**Ruta prevista:** `C++/02_objetos_tipos_variables_expresiones_y_entrada_salida/10_enumeraciones_enum_class_y_alias_de_tipo.cpp`

El código completo deberá aislar **Enumeraciones, enum class y alias de tipo** en un ejemplo ejecutable y pequeño. Mostrará el caso correcto y, cuando aporte valor didáctico, un caso alternativo o un error controlado para comparar comportamientos.

Cuando el archivo exista, esta ruta se sustituirá por un enlace directo al código del repositorio.

<a id="2-10-6-buenas-practicas"></a>

### 2.10.6. Buenas prácticas

Preferir enum class para estados discretos salvo una razón concreta para usar una enumeración no scoped.

<a id="2-10-7-errores-frecuentes"></a>

### 2.10.7. Errores frecuentes

Representar estados con enteros mágicos como 0, 1 y 2 cuando existe un conjunto cerrado de opciones.

<a id="2-10-8-mini-resumen"></a>

### 2.10.8. Mini resumen

- **Qué es:** Enumeraciones, enum class y alias de tipo.
- **Idea central:** Las enumeraciones representan conjuntos cerrados de valores con nombre.
- **Recordatorio:** enum frente a enum class.
- **Recordatorio:** underlying type.
- **Recordatorio:** scoped enumerators.
- **Recordatorio:** using Alias = Tipo.

<a id="2-10-9-conexiones-con-otros-apartados"></a>

### 2.10.9. Conexiones con otros apartados

| Apartado | Relación |
|---|---|
| [2.9. Entrada, salida y std::string](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp#2-9-entrada-salida-y-std-string) | Es el concepto anterior y aporta el contexto inmediato para **Enumeraciones, enum class y alias de tipo**. |
| [4.1. Declarar, definir y llamar funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#4-1-declarar-definir-y-llamar-funciones) | Conecta este concepto con **Funciones, interfaces y descomposición del programa**, donde la misma base se utiliza desde otra perspectiva. |

<a id="2-10-10-posibles-relaciones-con-otras-disciplinas"></a>

### 2.10.10. Posibles relaciones con otras disciplinas

| Disciplina / Wiki | Relación futura |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2) | ROS 2 utiliza C++ para nodos, callbacks, ownership, CMake y APIs basadas en objetos. |
| [OpenCV](https://github.com/IvanCS-Chenfu/OpenCV) | OpenCV consume tipos, contenedores, gestión de memoria, CMake y APIs C++. |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos) | C++ sirve como lenguaje de implementación para métodos numéricos, estructuras y cálculo científico. |
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | Las transformaciones y matrices pueden implementarse con tipos numéricos y Eigen. |
| Concurrencia | Los elementos de concurrencia de C++ se desarrollarán en su repositorio específico, enlazando aquí para tipos, lifetime, RAII y herramientas. |

<a id="2-10-11-siguiente-lectura-recomendada"></a>

### 2.10.11. Siguiente lectura recomendada

**Siguiente lectura recomendada:** [3. Control de flujo, ámbito y decisiones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-control-de-flujo-ambito-y-decisiones)

---

## 🧠 Qué deberías saber después del apartado 2

- [ ] Puedo explicar **2.1. Objeto, valor, tipo y variable** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **2.2. Tipos fundamentales** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **2.3. Declaración, definición e inicialización** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **2.4. Literales y sufijos** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **2.5. const, constexpr, consteval y constinit** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **2.6. auto, decltype y deducción de tipos** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **2.7. Operadores, precedencia y cortocircuito** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **2.8. Conversiones y casts** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **2.9. Entrada, salida y std::string** y reconocer un ejemplo correcto de uso.
- [ ] Puedo explicar **2.10. Enumeraciones, enum class y alias de tipo** y reconocer un ejemplo correcto de uso.

[⬆️ Volver al mapa del apartado](#2-objetos-tipos-variables-expresiones-y-entrada-salida)
---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [C++ (2) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2))

La siguiente página continúa con:

- **3. Control de flujo, ámbito y decisiones**
- **3.1. if, else y condiciones**

> **Siguiente lectura recomendada:**  
> [3.1. if, else y condiciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-(2)#3-1-if-else-y-condiciones)

---

[⬆️ Volver al índice de esta página](#indice)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
