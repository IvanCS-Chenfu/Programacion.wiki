<a id="inicio"></a>

# Python

> Hoja explicativa de la subwiki **Programación** dedicada a **Python 3 moderno**, desde cero hasta un nivel avanzado. La prioridad es aprender el lenguaje y su ecosistema fundamental con profundidad, sin convertir esta hoja en documentación de ROS 2, OpenCV, Pandas o concurrencia con hilos/procesos.
>
> **Referencia principal actual:** documentación de Python **3.14**. Se priorizan características estables de Python 3 y se indica cuando un concepto pertenece específicamente a Python moderno o a CPython.
>
> **Estado de la hoja:** teoría, ejemplos mínimos y ejercicios desarrollados. Los códigos explicativos grandes, imágenes y vídeos se crearán posteriormente, apartado por apartado, siguiendo la misma filosofía de la hoja de Grafos.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Programación |
| Hoja | Python |
| Nivel | Básico → Intermedio → Avanzado |
| Requisitos | Ninguno de Python; conocimientos previos de programación son útiles pero no obligatorios |
| Sistema prioritario | Ubuntu / Linux |
| Lenguaje | Python 3 moderno |
| Implementación de referencia | CPython |
| Herramientas base | `python3`, `venv`, `pip`, `pytest`, herramientas de calidad |
| Librerías desarrolladas en esta hoja | NumPy y Matplotlib |
| Fuera de alcance | ROS 2, OpenCV, Pandas, `threading`, `multiprocessing` y repositorios especializados |
| Relación con C++ | Comparaciones puntuales cuando aclaran diferencias de modelo |
| Estado de códigos grandes | Se crearán después, apartado por apartado |
| Estado de imágenes/vídeos | Se generarán únicamente cuando el código correspondiente los justifique |

---

## 🧭 Antes de leer esta página

La hoja empieza desde cero. No es necesario conocer C++, aunque quien ya lo conozca encontrará comparaciones en conceptos donde trasladar directamente el modelo mental de C++ a Python podría llevar a errores.

Conviene estudiar el temario en orden al menos hasta dominar:

- nombres, objetos y mutabilidad;
- control de flujo y colecciones;
- funciones, módulos y excepciones;
- clases y protocolos del lenguaje.

Después puede saltarse entre typing, testing, `asyncio`, NumPy, Matplotlib y temas avanzados según el objetivo del proyecto.

---

<a id="indice"></a>

## 📑 Índice general

> Igual que en **Grafos**, los apartados principales estructuran visualmente el temario y **no son enlaces**. Los enlaces están en los subapartados. Este índice contiene toda la hoja lógica aunque los destinos estén repartidos entre varias páginas físicas.

1. **Python y el entorno de trabajo**
   - [1.1. Qué es Python, CPython y cómo se ejecuta un programa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-1-que-es-python-cpython-y-como-se-ejecuta-un-programa)
   - [1.2. Instalación y selección del intérprete en Ubuntu/Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-2-instalacion-y-seleccion-del-interprete-en-ubuntu-linux)
   - [1.3. REPL, scripts, módulos y notebooks](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-3-repl-scripts-modulos-y-notebooks)
   - [1.4. Entornos virtuales con venv y gestión básica con pip](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-4-entornos-virtuales-con-venv-y-gestion-basica-con-pip)
   - [1.5. Primer programa, indentación y reglas sintácticas básicas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-5-primer-programa-indentacion-y-reglas-sintacticas-basicas)
   - [1.6. Estructura inicial de un proyecto pequeño](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-6-estructura-inicial-de-un-proyecto-pequeno)
2. **Nombres, objetos, tipos y modelo de memoria**
   - [2.1. Nombres, objetos, referencias y tipado dinámico](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-1-nombres-objetos-referencias-y-tipado-dinamico)
   - [2.2. Identidad, igualdad, id() y operador is](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-2-identidad-igualdad-id-y-operador-is)
   - [2.3. Mutabilidad e inmutabilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-3-mutabilidad-e-inmutabilidad)
   - [2.4. Alias, copia superficial y copia profunda](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-4-alias-copia-superficial-y-copia-profunda)
   - [2.5. Números: int, float, complex y bool](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-5-numeros-int-float-complex-y-bool)
   - [2.6. Cadenas Unicode, f-strings y operaciones de texto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-6-cadenas-unicode-f-strings-y-operaciones-de-texto)
   - [2.7. bytes, bytearray y codificaciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-7-bytes-bytearray-y-codificaciones)
   - [2.8. None, truthiness y conversiones de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-8-none-truthiness-y-conversiones-de-tipos)
3. **Control de flujo y decisiones**
   - [3.1. if, elif, else y condiciones legibles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-1-if-elif-else-y-condiciones-legibles)
   - [3.2. match/case y pattern matching estructural](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-2-match-case-y-pattern-matching-estructural)
   - [3.3. Bucle for y protocolo de iteración](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-3-bucle-for-y-protocolo-de-iteracion)
   - [3.4. while, break, continue y else de los bucles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-4-while-break-continue-y-else-de-los-bucles)
   - [3.5. range, enumerate y zip](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-5-range-enumerate-y-zip)
   - [3.6. any, all y patrones Pythonic para reducir bucles](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-6-any-all-y-patrones-pythonic-para-reducir-bucles)
4. **Colecciones y estructuras de datos fundamentales**
   - [4.1. Listas: creación, acceso y métodos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-1-listas-creacion-acceso-y-metodos)
   - [4.2. Tuplas y registros inmutables simples](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-2-tuplas-y-registros-inmutables-simples)
   - [4.3. Diccionarios: claves, valores y acceso seguro](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-3-diccionarios-claves-valores-y-acceso-seguro)
   - [4.4. Conjuntos y frozenset](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-4-conjuntos-y-frozenset)
   - [4.5. Indexación y slicing](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-5-indexacion-y-slicing)
   - [4.6. Packing, unpacking y operador estrella](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-6-packing-unpacking-y-operador-estrella)
   - [4.7. Comprehensions de listas, conjuntos y diccionarios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-7-comprehensions-de-listas-conjuntos-y-diccionarios)
   - [4.8. collections: deque, Counter, defaultdict y namedtuple](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-8-collections-deque-counter-defaultdict-y-namedtuple)
   - [4.9. Elegir estructura y razonar sobre complejidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-9-elegir-estructura-y-razonar-sobre-complejidad)
5. **Funciones, ámbito y programación funcional**
   - [5.1. Definir funciones, parámetros y return](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-1-definir-funciones-parametros-y-return)
   - [5.2. Parámetros posicionales, nombrados, posicional-only y keyword-only](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-2-parametros-posicionales-nombrados-posicional-only-y-keyword-only)
   - [5.3. Valores por defecto y trampa de los mutables](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-3-valores-por-defecto-y-trampa-de-los-mutables)
   - [5.4. *args, **kwargs y desempaquetado en llamadas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-4-starargs-starstarkwargs-y-desempaquetado-en-llamadas)
   - [5.5. Ámbito LEGB, global y nonlocal](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-5-ambito-legb-global-y-nonlocal)
   - [5.6. Funciones como objetos, lambda y orden superior](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-6-funciones-como-objetos-lambda-y-orden-superior)
   - [5.7. Closures y factorías de funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-7-closures-y-factorias-de-funciones)
   - [5.8. Recursividad y sus límites prácticos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-8-recursividad-y-sus-limites-practicos)
   - [5.9. Docstrings y anotaciones como contrato legible](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-9-docstrings-y-anotaciones-como-contrato-legible)
6. **Módulos, paquetes y biblioteca estándar**
   - [6.1. Módulos, import y espacio de nombres](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-1-modulos-import-y-espacio-de-nombres)
   - [6.2. __name__, ejecución directa y punto de entrada](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-2-name-ejecucion-directa-y-punto-de-entrada)
   - [6.3. Paquetes, __init__.py e imports absolutos/relativos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-3-paquetes-init-py-e-imports-absolutos-relativos)
   - [6.4. pathlib, os, shutil y tempfile](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-4-pathlib-os-shutil-y-tempfile)
   - [6.5. JSON y CSV](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-5-json-y-csv)
   - [6.6. datetime, time y zonas horarias](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-6-datetime-time-y-zonas-horarias)
   - [6.7. math, statistics, decimal y fractions](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-7-math-statistics-decimal-y-fractions)
   - [6.8. random y generación pseudoaleatoria](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-8-random-y-generacion-pseudoaleatoria)
   - [6.9. Expresiones regulares con re](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-9-expresiones-regulares-con-re)
   - [6.10. itertools y functools](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-10-itertools-y-functools)
7. **Errores, excepciones, archivos y diagnóstico**
   - [7.1. Errores de sintaxis frente a excepciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-1-errores-de-sintaxis-frente-a-excepciones)
   - [7.2. try, except, else y finally](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-2-try-except-else-y-finally)
   - [7.3. raise, excepciones propias y encadenamiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-3-raise-excepciones-propias-y-encadenamiento)
   - [7.4. Context managers y sentencia with](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-4-context-managers-y-sentencia-with)
   - [7.5. Archivos de texto, binarios y codificación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-5-archivos-de-texto-binarios-y-codificacion)
   - [7.6. Logging: niveles, mensajes y contexto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-6-logging-niveles-mensajes-y-contexto)
   - [7.7. Depuración con breakpoint() y pdb](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-7-depuracion-con-breakpoint-y-pdb)
   - [7.8. Interfaces de línea de comandos con argparse](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-8-interfaces-de-linea-de-comandos-con-argparse)
8. **Programación orientada a objetos en Python**
   - [8.1. Clases, instancias, self y __init__](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-1-clases-instancias-self-y-init)
   - [8.2. Atributos de instancia y atributos de clase](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-2-atributos-de-instancia-y-atributos-de-clase)
   - [8.3. Métodos de instancia, classmethod y staticmethod](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-3-metodos-de-instancia-classmethod-y-staticmethod)
   - [8.4. Encapsulación, convenciones de nombres y property](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-4-encapsulacion-convenciones-de-nombres-y-property)
   - [8.5. Herencia, super() y Method Resolution Order](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-5-herencia-super-y-method-resolution-order)
   - [8.6. Composición y delegación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-6-composicion-y-delegacion)
   - [8.7. Polimorfismo y duck typing](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-7-polimorfismo-y-duck-typing)
   - [8.8. Clases abstractas con abc](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-8-clases-abstractas-con-abc)
   - [8.9. dataclasses para modelos de datos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-9-dataclasses-para-modelos-de-datos)
   - [8.10. Enum, IntEnum y estados explícitos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-10-enum-intenum-y-estados-explicitos)
   - [8.11. Métodos especiales y sobrecarga de operadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-11-metodos-especiales-y-sobrecarga-de-operadores)
   - [8.12. __slots__ como optimización y restricción opcional](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-12-slots-como-optimizacion-y-restriccion-opcional)
9. **Iteración, generadores, decoradores y patrones Pythonic**
   - [9.1. Iterables, iteradores, iter() y next()](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-1-iterables-iteradores-iter-y-next)
   - [9.2. Generadores y yield](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-2-generadores-y-yield)
   - [9.3. yield from y composición de generadores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-3-yield-from-y-composicion-de-generadores)
   - [9.4. Expresiones generadoras y evaluación perezosa](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-4-expresiones-generadoras-y-evaluacion-perezosa)
   - [9.5. Decoradores de funciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-5-decoradores-de-funciones)
   - [9.6. Decoradores parametrizados](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-6-decoradores-parametrizados)
   - [9.7. Context managers propios y contextlib](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-7-context-managers-propios-y-contextlib)
   - [9.8. EAFP, LBYL y tratamiento Pythonic de errores](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-8-eafp-lbyl-y-tratamiento-pythonic-de-errores)
   - [9.9. Introspección: dir, getattr, hasattr y callable](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-9-introspeccion-dir-getattr-hasattr-y-callable)
   - [9.10. Descriptores: introducción conceptual](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-10-descriptores-introduccion-conceptual)
   - [9.11. Metaclases: qué son y cuándo aparecen](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-11-metaclases-que-son-y-cuando-aparecen)
10. **Typing, testing, calidad y herramientas de proyecto**
   - [10.1. Type hints y tipado estático gradual](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-1-type-hints-y-tipado-estatico-gradual)
   - [10.2. Alias, Literal, Final y tipos de dominio](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-2-alias-literal-final-y-tipos-de-dominio)
   - [10.3. Generics, TypeVar y funciones genéricas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-3-generics-typevar-y-funciones-genericas)
   - [10.4. Protocol y tipado estructural](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-4-protocol-y-tipado-estructural)
   - [10.5. unittest y estructura básica de pruebas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-5-unittest-y-estructura-basica-de-pruebas)
   - [10.6. pytest: asserts, fixtures y parametrización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-6-pytest-asserts-fixtures-y-parametrizacion)
   - [10.7. Mocks, monkeypatch y límites de una prueba](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-7-mocks-monkeypatch-y-limites-de-una-prueba)
   - [10.8. PEP 8, nombres, docstrings y legibilidad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-8-pep-8-nombres-docstrings-y-legibilidad)
   - [10.9. Formatters, linters y analizadores de tipos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-9-formatters-linters-y-analizadores-de-tipos)
   - [10.10. pyproject.toml y configuración moderna de proyecto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-10-pyproject-toml-y-configuracion-moderna-de-proyecto)
   - [10.11. requirements, dependencias directas y herramientas de entorno](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-11-requirements-dependencias-directas-y-herramientas-de-entorno)
   - [10.12. Construcción, instalación editable y publicación: visión general](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-12-construccion-instalacion-editable-y-publicacion-vision-general)
11. **Programación asíncrona con async, await y asyncio**
   - [11.1. Qué es una corutina y sintaxis async/await](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-1-que-es-una-corutina-y-sintaxis-async-await)
   - [11.2. Event loop y asyncio.run()](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-2-event-loop-y-asyncio-run)
   - [11.3. Tasks y create_task()](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-3-tasks-y-create-task)
   - [11.4. gather y TaskGroup](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-4-gather-y-taskgroup)
   - [11.5. Timeouts, cancelación y cleanup](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-5-timeouts-cancelacion-y-cleanup)
   - [11.6. async for e iteradores asíncronos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-6-async-for-e-iteradores-asincronos)
   - [11.7. async with y context managers asíncronos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-7-async-with-y-context-managers-asincronos)
   - [11.8. Cuándo usar asyncio y dónde termina este temario](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-8-cuando-usar-asyncio-y-donde-termina-este-temario)
12. **NumPy: cálculo numérico y arrays multidimensionales**
   - [12.1. ndarray frente a listas de Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-1-ndarray-frente-a-listas-de-python)
   - [12.2. Creación de arrays, shape, ndim, size y dtype](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-2-creacion-de-arrays-shape-ndim-size-y-dtype)
   - [12.3. Indexación, slicing y máscaras booleanas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-3-indexacion-slicing-y-mascaras-booleanas)
   - [12.4. Vistas, copias y memoria compartida](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-4-vistas-copias-y-memoria-compartida)
   - [12.5. Operaciones vectorizadas y ufuncs](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-5-operaciones-vectorizadas-y-ufuncs)
   - [12.6. Broadcasting](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-6-broadcasting)
   - [12.7. reshape, transpose, newaxis y concatenación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-7-reshape-transpose-newaxis-y-concatenacion)
   - [12.8. Reducciones, ejes y estadísticas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-8-reducciones-ejes-y-estadisticas)
   - [12.9. Álgebra lineal: @, dot, solve y normas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-9-algebra-lineal-dot-solve-y-normas)
   - [12.10. Generación aleatoria moderna con Generator](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-10-generacion-aleatoria-moderna-con-generator)
   - [12.11. Entrada/salida de arrays y formatos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-11-entrada-salida-de-arrays-y-formatos)
13. **Matplotlib: visualización y representación de resultados**
   - [13.1. Figure, Axes y API orientada a objetos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-1-figure-axes-y-api-orientada-a-objetos)
   - [13.2. Gráficos de líneas, etiquetas, grid y leyenda](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-2-graficos-de-lineas-etiquetas-grid-y-leyenda)
   - [13.3. Scatter, barras e histogramas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-3-scatter-barras-e-histogramas)
   - [13.4. Múltiples Axes y subplots](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-4-multiples-axes-y-subplots)
   - [13.5. imshow, matrices e imágenes](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-5-imshow-matrices-e-imagenes)
   - [13.6. Escalas, ticks y representación logarítmica](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-6-escalas-ticks-y-representacion-logaritmica)
   - [13.7. Representación 3D básica](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-7-representacion-3d-basica)
   - [13.8. Animaciones y datos que cambian con el tiempo](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-8-animaciones-y-datos-que-cambian-con-el-tiempo)
   - [13.9. Guardar figuras y reproducibilidad visual](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-9-guardar-figuras-y-reproducibilidad-visual)
   - [13.10. Integración NumPy + Matplotlib](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-10-integracion-numpy-matplotlib)
14. **Modelo de ejecución avanzado, memoria y rendimiento**
   - [14.1. Vida de objetos, referencias y recolección en CPython](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-1-vida-de-objetos-referencias-y-recoleccion-en-cpython)
   - [14.2. __del__ y finalización: por qué usarla con cautela](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-2-del-y-finalizacion-por-que-usarla-con-cautela)
   - [14.3. weakref y cachés que no poseen objetos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-3-weakref-y-caches-que-no-poseen-objetos)
   - [14.4. Medición de microcódigo con timeit](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-4-medicion-de-microcodigo-con-timeit)
   - [14.5. Perfilado con cProfile](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-5-perfilado-con-cprofile)
   - [14.6. Memoria con tracemalloc](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-6-memoria-con-tracemalloc)
   - [14.7. Complejidad algorítmica antes que microoptimización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-7-complejidad-algoritmica-antes-que-microoptimizacion)
   - [14.8. Interoperabilidad con C y C++: visión general](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-8-interoperabilidad-con-c-y-cpp-vision-general)
   - [14.9. Cuándo no profundizar más: internals, bytecode y metaprogramación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-9-cuando-no-profundizar-mas-internals-bytecode-y-metaprogramacion)
15. **Resumen, códigos y conexiones**
   - [15.1. Ruta de aprendizaje y conceptos que deben quedar dominados](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-1-ruta-de-aprendizaje-y-conceptos-que-deben-quedar-dominados)
   - [15.2. Estrategia para los códigos explicativos futuros](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-2-estrategia-para-los-codigos-explicativos-futuros)
   - [15.3. Errores recurrentes que conviene reconocer](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-3-errores-recurrentes-que-conviene-reconocer)
   - [15.4. Conexiones con la hoja de C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-4-conexiones-con-la-hoja-de-cpp)
   - [15.5. Conexiones con futuras wikis especializadas](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-5-conexiones-con-futuras-wikis-especializadas)
   - [15.6. Qué estudiar después](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-6-que-estudiar-despues)

---

## 🧠 Mapa mental general de la hoja

> El mapa utiliza `flowchart LR` y coloca las grandes familias en paralelo. Los nodos usan enlaces absolutos porque GitHub renderiza Mermaid en un visor independiente.

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    subgraph SG15["15. Resumen, códigos y conexiones"]
        direction LR
        S15N["15. Resumen, códigos y conexiones"]
        S15_1["15.1. Ruta de aprendizaje y conceptos<br/>que deben quedar dominados"]
        S15N --> S15_1
        S15_2["15.2. Estrategia para los códigos<br/>explicativos futuros"]
        S15_1 --> S15_2
        S15_3["15.3. Errores recurrentes que<br/>conviene reconocer"]
        S15_2 --> S15_3
        S15_4["15.4. Conexiones con la hoja de C++"]
        S15_3 --> S15_4
        S15_5["15.5. Conexiones con futuras wikis<br/>especializadas"]
        S15_4 --> S15_5
        S15_6["15.6. Qué estudiar después"]
        S15_5 --> S15_6
    end
    subgraph SG14["14. Modelo de ejecución avanzado, memoria y rendimiento"]
        direction LR
        S14N["14. Modelo de ejecución avanzado,<br/>memoria y rendimiento"]
        S14_1["14.1. Vida de objetos, referencias y<br/>recolección en CPython"]
        S14N --> S14_1
        S14_2["14.2. __del__ y finalización: por qué<br/>usarla con cautela"]
        S14_1 --> S14_2
        S14_3["14.3. weakref y cachés que no poseen<br/>objetos"]
        S14_2 --> S14_3
        S14_4["14.4. Medición de microcódigo con<br/>timeit"]
        S14_3 --> S14_4
        S14_5["14.5. Perfilado con cProfile"]
        S14_4 --> S14_5
        S14_6["14.6. Memoria con tracemalloc"]
        S14_5 --> S14_6
        S14_7["14.7. Complejidad algorítmica antes<br/>que microoptimización"]
        S14_6 --> S14_7
        S14_8["14.8. Interoperabilidad con C y C++:<br/>visión general"]
        S14_7 --> S14_8
        S14_9["14.9. Cuándo no profundizar más:<br/>internals, bytecode y<br/>metaprogramación"]
        S14_8 --> S14_9
    end
    subgraph SG13["13. Matplotlib: visualización y representación de resultados"]
        direction LR
        S13N["13. Matplotlib: visualización y<br/>representación de resultados"]
        S13_1["13.1. Figure, Axes y API orientada a<br/>objetos"]
        S13N --> S13_1
        S13_2["13.2. Gráficos de líneas, etiquetas,<br/>grid y leyenda"]
        S13_1 --> S13_2
        S13_3["13.3. Scatter, barras e histogramas"]
        S13_2 --> S13_3
        S13_4["13.4. Múltiples Axes y subplots"]
        S13_3 --> S13_4
        S13_5["13.5. imshow, matrices e imágenes"]
        S13_4 --> S13_5
        S13_6["13.6. Escalas, ticks y representación<br/>logarítmica"]
        S13_5 --> S13_6
        S13_7["13.7. Representación 3D básica"]
        S13_6 --> S13_7
        S13_8["13.8. Animaciones y datos que cambian<br/>con el tiempo"]
        S13_7 --> S13_8
        S13_9["13.9. Guardar figuras y<br/>reproducibilidad visual"]
        S13_8 --> S13_9
        S13_10["13.10. Integración NumPy + Matplotlib"]
        S13_9 --> S13_10
    end
    subgraph SG12["12. NumPy: cálculo numérico y arrays multidimensionales"]
        direction LR
        S12N["12. NumPy: cálculo numérico y arrays<br/>multidimensionales"]
        S12_1["12.1. ndarray frente a listas de<br/>Python"]
        S12N --> S12_1
        S12_2["12.2. Creación de arrays, shape,<br/>ndim, size y dtype"]
        S12_1 --> S12_2
        S12_3["12.3. Indexación, slicing y máscaras<br/>booleanas"]
        S12_2 --> S12_3
        S12_4["12.4. Vistas, copias y memoria<br/>compartida"]
        S12_3 --> S12_4
        S12_5["12.5. Operaciones vectorizadas y<br/>ufuncs"]
        S12_4 --> S12_5
        S12_6["12.6. Broadcasting"]
        S12_5 --> S12_6
        S12_7["12.7. reshape, transpose, newaxis y<br/>concatenación"]
        S12_6 --> S12_7
        S12_8["12.8. Reducciones, ejes y<br/>estadísticas"]
        S12_7 --> S12_8
        S12_9["12.9. Álgebra lineal: @, dot, solve y<br/>normas"]
        S12_8 --> S12_9
        S12_10["12.10. Generación aleatoria moderna<br/>con Generator"]
        S12_9 --> S12_10
        S12_11["12.11. Entrada/salida de arrays y<br/>formatos"]
        S12_10 --> S12_11
    end
    subgraph SG11["11. Programación asíncrona con async, await y asyncio"]
        direction LR
        S11N["11. Programación asíncrona con async,<br/>await y asyncio"]
        S11_1["11.1. Qué es una corutina y sintaxis<br/>async/await"]
        S11N --> S11_1
        S11_2["11.2. Event loop y asyncio.run()"]
        S11_1 --> S11_2
        S11_3["11.3. Tasks y create_task()"]
        S11_2 --> S11_3
        S11_4["11.4. gather y TaskGroup"]
        S11_3 --> S11_4
        S11_5["11.5. Timeouts, cancelación y cleanup"]
        S11_4 --> S11_5
        S11_6["11.6. async for e iteradores<br/>asíncronos"]
        S11_5 --> S11_6
        S11_7["11.7. async with y context managers<br/>asíncronos"]
        S11_6 --> S11_7
        S11_8["11.8. Cuándo usar asyncio y dónde<br/>termina este temario"]
        S11_7 --> S11_8
    end
    subgraph SG10["10. Typing, testing, calidad y herramientas de proyecto"]
        direction LR
        S10N["10. Typing, testing, calidad y<br/>herramientas de proyecto"]
        S10_1["10.1. Type hints y tipado estático<br/>gradual"]
        S10N --> S10_1
        S10_2["10.2. Alias, Literal, Final y tipos<br/>de dominio"]
        S10_1 --> S10_2
        S10_3["10.3. Generics, TypeVar y funciones<br/>genéricas"]
        S10_2 --> S10_3
        S10_4["10.4. Protocol y tipado estructural"]
        S10_3 --> S10_4
        S10_5["10.5. unittest y estructura básica de<br/>pruebas"]
        S10_4 --> S10_5
        S10_6["10.6. pytest: asserts, fixtures y<br/>parametrización"]
        S10_5 --> S10_6
        S10_7["10.7. Mocks, monkeypatch y límites de<br/>una prueba"]
        S10_6 --> S10_7
        S10_8["10.8. PEP 8, nombres, docstrings y<br/>legibilidad"]
        S10_7 --> S10_8
        S10_9["10.9. Formatters, linters y<br/>analizadores de tipos"]
        S10_8 --> S10_9
        S10_10["10.10. pyproject.toml y configuración<br/>moderna de proyecto"]
        S10_9 --> S10_10
        S10_11["10.11. requirements, dependencias<br/>directas y herramientas de entorno"]
        S10_10 --> S10_11
        S10_12["10.12. Construcción, instalación<br/>editable y publicación: visión<br/>general"]
        S10_11 --> S10_12
    end
    subgraph SG9["9. Iteración, generadores, decoradores y patrones Pythonic"]
        direction LR
        S9N["9. Iteración, generadores, decoradores<br/>y patrones Pythonic"]
        S9_1["9.1. Iterables, iteradores, iter() y<br/>next()"]
        S9N --> S9_1
        S9_2["9.2. Generadores y yield"]
        S9_1 --> S9_2
        S9_3["9.3. yield from y composición de<br/>generadores"]
        S9_2 --> S9_3
        S9_4["9.4. Expresiones generadoras y<br/>evaluación perezosa"]
        S9_3 --> S9_4
        S9_5["9.5. Decoradores de funciones"]
        S9_4 --> S9_5
        S9_6["9.6. Decoradores parametrizados"]
        S9_5 --> S9_6
        S9_7["9.7. Context managers propios y<br/>contextlib"]
        S9_6 --> S9_7
        S9_8["9.8. EAFP, LBYL y tratamiento<br/>Pythonic de errores"]
        S9_7 --> S9_8
        S9_9["9.9. Introspección: dir, getattr,<br/>hasattr y callable"]
        S9_8 --> S9_9
        S9_10["9.10. Descriptores: introducción<br/>conceptual"]
        S9_9 --> S9_10
        S9_11["9.11. Metaclases: qué son y cuándo<br/>aparecen"]
        S9_10 --> S9_11
    end
    subgraph SG8["8. Programación orientada a objetos en Python"]
        direction LR
        S8N["8. Programación orientada a objetos en<br/>Python"]
        S8_1["8.1. Clases, instancias, self y<br/>__init__"]
        S8N --> S8_1
        S8_2["8.2. Atributos de instancia y<br/>atributos de clase"]
        S8_1 --> S8_2
        S8_3["8.3. Métodos de instancia,<br/>classmethod y staticmethod"]
        S8_2 --> S8_3
        S8_4["8.4. Encapsulación, convenciones de<br/>nombres y property"]
        S8_3 --> S8_4
        S8_5["8.5. Herencia, super() y Method<br/>Resolution Order"]
        S8_4 --> S8_5
        S8_6["8.6. Composición y delegación"]
        S8_5 --> S8_6
        S8_7["8.7. Polimorfismo y duck typing"]
        S8_6 --> S8_7
        S8_8["8.8. Clases abstractas con abc"]
        S8_7 --> S8_8
        S8_9["8.9. dataclasses para modelos de<br/>datos"]
        S8_8 --> S8_9
        S8_10["8.10. Enum, IntEnum y estados<br/>explícitos"]
        S8_9 --> S8_10
        S8_11["8.11. Métodos especiales y sobrecarga<br/>de operadores"]
        S8_10 --> S8_11
        S8_12["8.12. __slots__ como optimización y<br/>restricción opcional"]
        S8_11 --> S8_12
    end
    subgraph SG7["7. Errores, excepciones, archivos y diagnóstico"]
        direction LR
        S7N["7. Errores, excepciones, archivos y<br/>diagnóstico"]
        S7_1["7.1. Errores de sintaxis frente a<br/>excepciones"]
        S7N --> S7_1
        S7_2["7.2. try, except, else y finally"]
        S7_1 --> S7_2
        S7_3["7.3. raise, excepciones propias y<br/>encadenamiento"]
        S7_2 --> S7_3
        S7_4["7.4. Context managers y sentencia<br/>with"]
        S7_3 --> S7_4
        S7_5["7.5. Archivos de texto, binarios y<br/>codificación"]
        S7_4 --> S7_5
        S7_6["7.6. Logging: niveles, mensajes y<br/>contexto"]
        S7_5 --> S7_6
        S7_7["7.7. Depuración con breakpoint() y<br/>pdb"]
        S7_6 --> S7_7
        S7_8["7.8. Interfaces de línea de comandos<br/>con argparse"]
        S7_7 --> S7_8
    end
    subgraph SG6["6. Módulos, paquetes y biblioteca estándar"]
        direction LR
        S6N["6. Módulos, paquetes y biblioteca<br/>estándar"]
        S6_1["6.1. Módulos, import y espacio de<br/>nombres"]
        S6N --> S6_1
        S6_2["6.2. __name__, ejecución directa y<br/>punto de entrada"]
        S6_1 --> S6_2
        S6_3["6.3. Paquetes, __init__.py e imports<br/>absolutos/relativos"]
        S6_2 --> S6_3
        S6_4["6.4. pathlib, os, shutil y tempfile"]
        S6_3 --> S6_4
        S6_5["6.5. JSON y CSV"]
        S6_4 --> S6_5
        S6_6["6.6. datetime, time y zonas horarias"]
        S6_5 --> S6_6
        S6_7["6.7. math, statistics, decimal y<br/>fractions"]
        S6_6 --> S6_7
        S6_8["6.8. random y generación<br/>pseudoaleatoria"]
        S6_7 --> S6_8
        S6_9["6.9. Expresiones regulares con re"]
        S6_8 --> S6_9
        S6_10["6.10. itertools y functools"]
        S6_9 --> S6_10
    end
    subgraph SG5["5. Funciones, ámbito y programación funcional"]
        direction LR
        S5N["5. Funciones, ámbito y programación<br/>funcional"]
        S5_1["5.1. Definir funciones, parámetros y<br/>return"]
        S5N --> S5_1
        S5_2["5.2. Parámetros posicionales,<br/>nombrados, posicional-only y<br/>keyword-only"]
        S5_1 --> S5_2
        S5_3["5.3. Valores por defecto y trampa de<br/>los mutables"]
        S5_2 --> S5_3
        S5_4["5.4. *args, **kwargs y desempaquetado<br/>en llamadas"]
        S5_3 --> S5_4
        S5_5["5.5. Ámbito LEGB, global y nonlocal"]
        S5_4 --> S5_5
        S5_6["5.6. Funciones como objetos, lambda y<br/>orden superior"]
        S5_5 --> S5_6
        S5_7["5.7. Closures y factorías de<br/>funciones"]
        S5_6 --> S5_7
        S5_8["5.8. Recursividad y sus límites<br/>prácticos"]
        S5_7 --> S5_8
        S5_9["5.9. Docstrings y anotaciones como<br/>contrato legible"]
        S5_8 --> S5_9
    end
    subgraph SG4["4. Colecciones y estructuras de datos fundamentales"]
        direction LR
        S4N["4. Colecciones y estructuras de datos<br/>fundamentales"]
        S4_1["4.1. Listas: creación, acceso y<br/>métodos"]
        S4N --> S4_1
        S4_2["4.2. Tuplas y registros inmutables<br/>simples"]
        S4_1 --> S4_2
        S4_3["4.3. Diccionarios: claves, valores y<br/>acceso seguro"]
        S4_2 --> S4_3
        S4_4["4.4. Conjuntos y frozenset"]
        S4_3 --> S4_4
        S4_5["4.5. Indexación y slicing"]
        S4_4 --> S4_5
        S4_6["4.6. Packing, unpacking y operador<br/>estrella"]
        S4_5 --> S4_6
        S4_7["4.7. Comprehensions de listas,<br/>conjuntos y diccionarios"]
        S4_6 --> S4_7
        S4_8["4.8. collections: deque, Counter,<br/>defaultdict y namedtuple"]
        S4_7 --> S4_8
        S4_9["4.9. Elegir estructura y razonar<br/>sobre complejidad"]
        S4_8 --> S4_9
    end
    subgraph SG3["3. Control de flujo y decisiones"]
        direction LR
        S3N["3. Control de flujo y decisiones"]
        S3_1["3.1. if, elif, else y condiciones<br/>legibles"]
        S3N --> S3_1
        S3_2["3.2. match/case y pattern matching<br/>estructural"]
        S3_1 --> S3_2
        S3_3["3.3. Bucle for y protocolo de<br/>iteración"]
        S3_2 --> S3_3
        S3_4["3.4. while, break, continue y else de<br/>los bucles"]
        S3_3 --> S3_4
        S3_5["3.5. range, enumerate y zip"]
        S3_4 --> S3_5
        S3_6["3.6. any, all y patrones Pythonic<br/>para reducir bucles"]
        S3_5 --> S3_6
    end
    subgraph SG2["2. Nombres, objetos, tipos y modelo de memoria"]
        direction LR
        S2N["2. Nombres, objetos, tipos y modelo de<br/>memoria"]
        S2_1["2.1. Nombres, objetos, referencias y<br/>tipado dinámico"]
        S2N --> S2_1
        S2_2["2.2. Identidad, igualdad, id() y<br/>operador is"]
        S2_1 --> S2_2
        S2_3["2.3. Mutabilidad e inmutabilidad"]
        S2_2 --> S2_3
        S2_4["2.4. Alias, copia superficial y copia<br/>profunda"]
        S2_3 --> S2_4
        S2_5["2.5. Números: int, float, complex y<br/>bool"]
        S2_4 --> S2_5
        S2_6["2.6. Cadenas Unicode, f-strings y<br/>operaciones de texto"]
        S2_5 --> S2_6
        S2_7["2.7. bytes, bytearray y<br/>codificaciones"]
        S2_6 --> S2_7
        S2_8["2.8. None, truthiness y conversiones<br/>de tipos"]
        S2_7 --> S2_8
    end
    subgraph SG1["1. Python y el entorno de trabajo"]
        direction LR
        S1N["1. Python y el entorno de trabajo"]
        S1_1["1.1. Qué es Python, CPython y cómo se<br/>ejecuta un programa"]
        S1N --> S1_1
        S1_2["1.2. Instalación y selección del<br/>intérprete en Ubuntu/Linux"]
        S1_1 --> S1_2
        S1_3["1.3. REPL, scripts, módulos y<br/>notebooks"]
        S1_2 --> S1_3
        S1_4["1.4. Entornos virtuales con venv y<br/>gestión básica con pip"]
        S1_3 --> S1_4
        S1_5["1.5. Primer programa, indentación y<br/>reglas sintácticas básicas"]
        S1_4 --> S1_5
        S1_6["1.6. Estructura inicial de un<br/>proyecto pequeño"]
        S1_5 --> S1_6
    end
    P --> S15N
    P --> S14N
    P --> S13N
    P --> S12N
    P --> S11N
    P --> S10N
    P --> S9N
    P --> S8N
    P --> S7N
    P --> S6N
    P --> S5N
    P --> S4N
    P --> S3N
    P --> S2N
    P --> S1N
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class P root;
    class S1N section;
    class S1_1 item;
    class S1_2 item;
    class S1_3 item;
    class S1_4 item;
    class S1_5 item;
    class S1_6 item;
    class S2N section;
    class S2_1 item;
    class S2_2 item;
    class S2_3 item;
    class S2_4 item;
    class S2_5 item;
    class S2_6 item;
    class S2_7 item;
    class S2_8 item;
    class S3N section;
    class S3_1 item;
    class S3_2 item;
    class S3_3 item;
    class S3_4 item;
    class S3_5 item;
    class S3_6 item;
    class S4N section;
    class S4_1 item;
    class S4_2 item;
    class S4_3 item;
    class S4_4 item;
    class S4_5 item;
    class S4_6 item;
    class S4_7 item;
    class S4_8 item;
    class S4_9 item;
    class S5N section;
    class S5_1 item;
    class S5_2 item;
    class S5_3 item;
    class S5_4 item;
    class S5_5 item;
    class S5_6 item;
    class S5_7 item;
    class S5_8 item;
    class S5_9 item;
    class S6N section;
    class S6_1 item;
    class S6_2 item;
    class S6_3 item;
    class S6_4 item;
    class S6_5 item;
    class S6_6 item;
    class S6_7 item;
    class S6_8 item;
    class S6_9 item;
    class S6_10 item;
    class S7N section;
    class S7_1 item;
    class S7_2 item;
    class S7_3 item;
    class S7_4 item;
    class S7_5 item;
    class S7_6 item;
    class S7_7 item;
    class S7_8 item;
    class S8N section;
    class S8_1 item;
    class S8_2 item;
    class S8_3 item;
    class S8_4 item;
    class S8_5 item;
    class S8_6 item;
    class S8_7 item;
    class S8_8 item;
    class S8_9 item;
    class S8_10 item;
    class S8_11 item;
    class S8_12 item;
    class S9N section;
    class S9_1 item;
    class S9_2 item;
    class S9_3 item;
    class S9_4 item;
    class S9_5 item;
    class S9_6 item;
    class S9_7 item;
    class S9_8 item;
    class S9_9 item;
    class S9_10 item;
    class S9_11 item;
    class S10N section;
    class S10_1 item;
    class S10_2 item;
    class S10_3 item;
    class S10_4 item;
    class S10_5 item;
    class S10_6 item;
    class S10_7 item;
    class S10_8 item;
    class S10_9 item;
    class S10_10 item;
    class S10_11 item;
    class S10_12 item;
    class S11N section;
    class S11_1 item;
    class S11_2 item;
    class S11_3 item;
    class S11_4 item;
    class S11_5 item;
    class S11_6 item;
    class S11_7 item;
    class S11_8 item;
    class S12N section;
    class S12_1 item;
    class S12_2 item;
    class S12_3 item;
    class S12_4 item;
    class S12_5 item;
    class S12_6 item;
    class S12_7 item;
    class S12_8 item;
    class S12_9 item;
    class S12_10 item;
    class S12_11 item;
    class S13N section;
    class S13_1 item;
    class S13_2 item;
    class S13_3 item;
    class S13_4 item;
    class S13_5 item;
    class S13_6 item;
    class S13_7 item;
    class S13_8 item;
    class S13_9 item;
    class S13_10 item;
    class S14N section;
    class S14_1 item;
    class S14_2 item;
    class S14_3 item;
    class S14_4 item;
    class S14_5 item;
    class S14_6 item;
    class S14_7 item;
    class S14_8 item;
    class S14_9 item;
    class S15N section;
    class S15_1 item;
    class S15_2 item;
    class S15_3 item;
    class S15_4 item;
    class S15_5 item;
    class S15_6 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S1N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-python-y-el-entorno-de-trabajo" "Ir a 1. Python y el entorno de trabajo"
    click S1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-1-que-es-python-cpython-y-como-se-ejecuta-un-programa" "Ir a 1.1"
    click S1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-2-instalacion-y-seleccion-del-interprete-en-ubuntu-linux" "Ir a 1.2"
    click S1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-3-repl-scripts-modulos-y-notebooks" "Ir a 1.3"
    click S1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-4-entornos-virtuales-con-venv-y-gestion-basica-con-pip" "Ir a 1.4"
    click S1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-5-primer-programa-indentacion-y-reglas-sintacticas-basicas" "Ir a 1.5"
    click S1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-6-estructura-inicial-de-un-proyecto-pequeno" "Ir a 1.6"
    click S2N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir a 2. Nombres, objetos, tipos y modelo de memoria"
    click S2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-1-nombres-objetos-referencias-y-tipado-dinamico" "Ir a 2.1"
    click S2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-2-identidad-igualdad-id-y-operador-is" "Ir a 2.2"
    click S2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-3-mutabilidad-e-inmutabilidad" "Ir a 2.3"
    click S2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-4-alias-copia-superficial-y-copia-profunda" "Ir a 2.4"
    click S2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-5-numeros-int-float-complex-y-bool" "Ir a 2.5"
    click S2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-6-cadenas-unicode-f-strings-y-operaciones-de-texto" "Ir a 2.6"
    click S2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-7-bytes-bytearray-y-codificaciones" "Ir a 2.7"
    click S2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-8-none-truthiness-y-conversiones-de-tipos" "Ir a 2.8"
    click S3N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-control-de-flujo-y-decisiones" "Ir a 3. Control de flujo y decisiones"
    click S3_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-1-if-elif-else-y-condiciones-legibles" "Ir a 3.1"
    click S3_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-2-match-case-y-pattern-matching-estructural" "Ir a 3.2"
    click S3_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-3-bucle-for-y-protocolo-de-iteracion" "Ir a 3.3"
    click S3_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-4-while-break-continue-y-else-de-los-bucles" "Ir a 3.4"
    click S3_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-5-range-enumerate-y-zip" "Ir a 3.5"
    click S3_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-6-any-all-y-patrones-pythonic-para-reducir-bucles" "Ir a 3.6"
    click S4N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-colecciones-y-estructuras-de-datos-fundamentales" "Ir a 4. Colecciones y estructuras de datos fundamentales"
    click S4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-1-listas-creacion-acceso-y-metodos" "Ir a 4.1"
    click S4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-2-tuplas-y-registros-inmutables-simples" "Ir a 4.2"
    click S4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-3-diccionarios-claves-valores-y-acceso-seguro" "Ir a 4.3"
    click S4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-4-conjuntos-y-frozenset" "Ir a 4.4"
    click S4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-5-indexacion-y-slicing" "Ir a 4.5"
    click S4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-6-packing-unpacking-y-operador-estrella" "Ir a 4.6"
    click S4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-7-comprehensions-de-listas-conjuntos-y-diccionarios" "Ir a 4.7"
    click S4_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-8-collections-deque-counter-defaultdict-y-namedtuple" "Ir a 4.8"
    click S4_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-9-elegir-estructura-y-razonar-sobre-complejidad" "Ir a 4.9"
    click S5N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-funciones-ambito-y-programacion-funcional" "Ir a 5. Funciones, ámbito y programación funcional"
    click S5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-1-definir-funciones-parametros-y-return" "Ir a 5.1"
    click S5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-2-parametros-posicionales-nombrados-posicional-only-y-keyword-only" "Ir a 5.2"
    click S5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-3-valores-por-defecto-y-trampa-de-los-mutables" "Ir a 5.3"
    click S5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-4-starargs-starstarkwargs-y-desempaquetado-en-llamadas" "Ir a 5.4"
    click S5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-5-ambito-legb-global-y-nonlocal" "Ir a 5.5"
    click S5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-6-funciones-como-objetos-lambda-y-orden-superior" "Ir a 5.6"
    click S5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-7-closures-y-factorias-de-funciones" "Ir a 5.7"
    click S5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-8-recursividad-y-sus-limites-practicos" "Ir a 5.8"
    click S5_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#5-9-docstrings-y-anotaciones-como-contrato-legible" "Ir a 5.9"
    click S6N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click S6_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-1-modulos-import-y-espacio-de-nombres" "Ir a 6.1"
    click S6_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-2-name-ejecucion-directa-y-punto-de-entrada" "Ir a 6.2"
    click S6_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-3-paquetes-init-py-e-imports-absolutos-relativos" "Ir a 6.3"
    click S6_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-4-pathlib-os-shutil-y-tempfile" "Ir a 6.4"
    click S6_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-5-json-y-csv" "Ir a 6.5"
    click S6_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-6-datetime-time-y-zonas-horarias" "Ir a 6.6"
    click S6_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-7-math-statistics-decimal-y-fractions" "Ir a 6.7"
    click S6_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-8-random-y-generacion-pseudoaleatoria" "Ir a 6.8"
    click S6_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-9-expresiones-regulares-con-re" "Ir a 6.9"
    click S6_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-10-itertools-y-functools" "Ir a 6.10"
    click S7N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir a 7. Errores, excepciones, archivos y diagnóstico"
    click S7_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-1-errores-de-sintaxis-frente-a-excepciones" "Ir a 7.1"
    click S7_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-2-try-except-else-y-finally" "Ir a 7.2"
    click S7_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-3-raise-excepciones-propias-y-encadenamiento" "Ir a 7.3"
    click S7_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-4-context-managers-y-sentencia-with" "Ir a 7.4"
    click S7_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-5-archivos-de-texto-binarios-y-codificacion" "Ir a 7.5"
    click S7_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-6-logging-niveles-mensajes-y-contexto" "Ir a 7.6"
    click S7_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-7-depuracion-con-breakpoint-y-pdb" "Ir a 7.7"
    click S7_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-8-interfaces-de-linea-de-comandos-con-argparse" "Ir a 7.8"
    click S8N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-programacion-orientada-a-objetos-en-python" "Ir a 8. Programación orientada a objetos en Python"
    click S8_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-1-clases-instancias-self-y-init" "Ir a 8.1"
    click S8_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-2-atributos-de-instancia-y-atributos-de-clase" "Ir a 8.2"
    click S8_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-3-metodos-de-instancia-classmethod-y-staticmethod" "Ir a 8.3"
    click S8_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-4-encapsulacion-convenciones-de-nombres-y-property" "Ir a 8.4"
    click S8_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-5-herencia-super-y-method-resolution-order" "Ir a 8.5"
    click S8_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-6-composicion-y-delegacion" "Ir a 8.6"
    click S8_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-7-polimorfismo-y-duck-typing" "Ir a 8.7"
    click S8_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-8-clases-abstractas-con-abc" "Ir a 8.8"
    click S8_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-9-dataclasses-para-modelos-de-datos" "Ir a 8.9"
    click S8_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-10-enum-intenum-y-estados-explicitos" "Ir a 8.10"
    click S8_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-11-metodos-especiales-y-sobrecarga-de-operadores" "Ir a 8.11"
    click S8_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-12-slots-como-optimizacion-y-restriccion-opcional" "Ir a 8.12"
    click S9N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-iteracion-generadores-decoradores-y-patrones-pythonic" "Ir a 9. Iteración, generadores, decoradores y patrones Pythonic"
    click S9_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-1-iterables-iteradores-iter-y-next" "Ir a 9.1"
    click S9_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-2-generadores-y-yield" "Ir a 9.2"
    click S9_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-3-yield-from-y-composicion-de-generadores" "Ir a 9.3"
    click S9_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-4-expresiones-generadoras-y-evaluacion-perezosa" "Ir a 9.4"
    click S9_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-5-decoradores-de-funciones" "Ir a 9.5"
    click S9_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-6-decoradores-parametrizados" "Ir a 9.6"
    click S9_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-7-context-managers-propios-y-contextlib" "Ir a 9.7"
    click S9_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-8-eafp-lbyl-y-tratamiento-pythonic-de-errores" "Ir a 9.8"
    click S9_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-9-introspeccion-dir-getattr-hasattr-y-callable" "Ir a 9.9"
    click S9_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-10-descriptores-introduccion-conceptual" "Ir a 9.10"
    click S9_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5)#9-11-metaclases-que-son-y-cuando-aparecen" "Ir a 9.11"
    click S10N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-typing-testing-calidad-y-herramientas-de-proyecto" "Ir a 10. Typing, testing, calidad y herramientas de proyecto"
    click S10_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-1-type-hints-y-tipado-estatico-gradual" "Ir a 10.1"
    click S10_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-2-alias-literal-final-y-tipos-de-dominio" "Ir a 10.2"
    click S10_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-3-generics-typevar-y-funciones-genericas" "Ir a 10.3"
    click S10_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-4-protocol-y-tipado-estructural" "Ir a 10.4"
    click S10_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-5-unittest-y-estructura-basica-de-pruebas" "Ir a 10.5"
    click S10_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-6-pytest-asserts-fixtures-y-parametrizacion" "Ir a 10.6"
    click S10_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-7-mocks-monkeypatch-y-limites-de-una-prueba" "Ir a 10.7"
    click S10_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-8-pep-8-nombres-docstrings-y-legibilidad" "Ir a 10.8"
    click S10_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-9-formatters-linters-y-analizadores-de-tipos" "Ir a 10.9"
    click S10_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-10-pyproject-toml-y-configuracion-moderna-de-proyecto" "Ir a 10.10"
    click S10_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-11-requirements-dependencias-directas-y-herramientas-de-entorno" "Ir a 10.11"
    click S10_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#10-12-construccion-instalacion-editable-y-publicacion-vision-general" "Ir a 10.12"
    click S11N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-programacion-asincrona-con-async-await-y-asyncio" "Ir a 11. Programación asíncrona con async, await y asyncio"
    click S11_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-1-que-es-una-corutina-y-sintaxis-async-await" "Ir a 11.1"
    click S11_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-2-event-loop-y-asyncio-run" "Ir a 11.2"
    click S11_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-3-tasks-y-create-task" "Ir a 11.3"
    click S11_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-4-gather-y-taskgroup" "Ir a 11.4"
    click S11_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-5-timeouts-cancelacion-y-cleanup" "Ir a 11.5"
    click S11_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-6-async-for-e-iteradores-asincronos" "Ir a 11.6"
    click S11_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-7-async-with-y-context-managers-asincronos" "Ir a 11.7"
    click S11_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6)#11-8-cuando-usar-asyncio-y-donde-termina-este-temario" "Ir a 11.8"
    click S12N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-numpy-calculo-numerico-y-arrays-multidimensionales" "Ir a 12. NumPy: cálculo numérico y arrays multidimensionales"
    click S12_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-1-ndarray-frente-a-listas-de-python" "Ir a 12.1"
    click S12_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-2-creacion-de-arrays-shape-ndim-size-y-dtype" "Ir a 12.2"
    click S12_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-3-indexacion-slicing-y-mascaras-booleanas" "Ir a 12.3"
    click S12_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-4-vistas-copias-y-memoria-compartida" "Ir a 12.4"
    click S12_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-5-operaciones-vectorizadas-y-ufuncs" "Ir a 12.5"
    click S12_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-6-broadcasting" "Ir a 12.6"
    click S12_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-7-reshape-transpose-newaxis-y-concatenacion" "Ir a 12.7"
    click S12_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-8-reducciones-ejes-y-estadisticas" "Ir a 12.8"
    click S12_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-9-algebra-lineal-dot-solve-y-normas" "Ir a 12.9"
    click S12_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-10-generacion-aleatoria-moderna-con-generator" "Ir a 12.10"
    click S12_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7)#12-11-entrada-salida-de-arrays-y-formatos" "Ir a 12.11"
    click S13N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click S13_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-1-figure-axes-y-api-orientada-a-objetos" "Ir a 13.1"
    click S13_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-2-graficos-de-lineas-etiquetas-grid-y-leyenda" "Ir a 13.2"
    click S13_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-3-scatter-barras-e-histogramas" "Ir a 13.3"
    click S13_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-4-multiples-axes-y-subplots" "Ir a 13.4"
    click S13_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-5-imshow-matrices-e-imagenes" "Ir a 13.5"
    click S13_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-6-escalas-ticks-y-representacion-logaritmica" "Ir a 13.6"
    click S13_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-7-representacion-3d-basica" "Ir a 13.7"
    click S13_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-8-animaciones-y-datos-que-cambian-con-el-tiempo" "Ir a 13.8"
    click S13_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-9-guardar-figuras-y-reproducibilidad-visual" "Ir a 13.9"
    click S13_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-10-integracion-numpy-matplotlib" "Ir a 13.10"
    click S14N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-modelo-de-ejecucion-avanzado-memoria-y-rendimiento" "Ir a 14. Modelo de ejecución avanzado, memoria y rendimiento"
    click S14_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-1-vida-de-objetos-referencias-y-recoleccion-en-cpython" "Ir a 14.1"
    click S14_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-2-del-y-finalizacion-por-que-usarla-con-cautela" "Ir a 14.2"
    click S14_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-3-weakref-y-caches-que-no-poseen-objetos" "Ir a 14.3"
    click S14_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-4-medicion-de-microcodigo-con-timeit" "Ir a 14.4"
    click S14_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-5-perfilado-con-cprofile" "Ir a 14.5"
    click S14_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-6-memoria-con-tracemalloc" "Ir a 14.6"
    click S14_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-7-complejidad-algoritmica-antes-que-microoptimizacion" "Ir a 14.7"
    click S14_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-8-interoperabilidad-con-c-y-cpp-vision-general" "Ir a 14.8"
    click S14_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-9-cuando-no-profundizar-mas-internals-bytecode-y-metaprogramacion" "Ir a 14.9"
    click S15N "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-resumen-codigos-y-conexiones" "Ir a 15. Resumen, códigos y conexiones"
    click S15_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-1-ruta-de-aprendizaje-y-conceptos-que-deben-quedar-dominados" "Ir a 15.1"
    click S15_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-2-estrategia-para-los-codigos-explicativos-futuros" "Ir a 15.2"
    click S15_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-3-errores-recurrentes-que-conviene-reconocer" "Ir a 15.3"
    click S15_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-4-conexiones-con-la-hoja-de-cpp" "Ir a 15.4"
    click S15_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-5-conexiones-con-futuras-wikis-especializadas" "Ir a 15.5"
    click S15_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#15-6-que-estudiar-despues" "Ir a 15.6"
```

---

## Convención para los apartados

La numeración principal representa **conceptos reales del temario**. Dentro de cada concepto se incorporan explicación, ejemplo mínimo, errores, ejercicio y conexiones. Los programas grandes y los recursos visuales no se inventan por adelantado: se crearán después cuando aporten valor pedagógico.

---

<a id="1-python-y-el-entorno-de-trabajo"></a>

# 1. Python y el entorno de trabajo

Este primer bloque prepara el terreno antes de estudiar sintaxis. Se distingue entre **Python como lenguaje**, **CPython como implementación**, el intérprete que ejecuta el programa, los paquetes externos y el entorno concreto de un proyecto. La prioridad práctica es **Ubuntu/Linux**, porque evita muchos problemas posteriores saber exactamente qué ejecutable de Python se está usando y dónde se instalan las dependencias.

## Bibliografía y enlaces de interés

- [Documentación de Python 3.14](https://docs.python.org/3.14/)
- [Tutorial oficial de Python](https://docs.python.org/3.14/tutorial/)
- [Using Python on Unix platforms](https://docs.python.org/3.14/using/unix.html)
- [venv](https://docs.python.org/3.14/library/venv.html)
- [Python Packaging User Guide](https://packaging.python.org/en/latest/)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["1. Python y el entorno de trabajo"]
    P --> S
    S --> A1["1.1. Qué es Python, CPython y cómo se<br/>ejecuta un programa"]
    S --> A2["1.2. Instalación y selección del<br/>intérprete en Ubuntu/Linux"]
    S --> A3["1.3. REPL, scripts, módulos y<br/>notebooks"]
    S --> A4["1.4. Entornos virtuales con venv y<br/>gestión básica con pip"]
    S --> A5["1.5. Primer programa, indentación y<br/>reglas sintácticas básicas"]
    S --> A6["1.6. Estructura inicial de un proyecto<br/>pequeño"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class P root;
    class S section;
    class A1 item;
    class A2 item;
    class A3 item;
    class A4 item;
    class A5 item;
    class A6 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-python-y-el-entorno-de-trabajo" "Ir al apartado 1"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-1-que-es-python-cpython-y-como-se-ejecuta-un-programa" "Ir a 1.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-2-instalacion-y-seleccion-del-interprete-en-ubuntu-linux" "Ir a 1.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-3-repl-scripts-modulos-y-notebooks" "Ir a 1.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-4-entornos-virtuales-con-venv-y-gestion-basica-con-pip" "Ir a 1.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-5-primer-programa-indentacion-y-reglas-sintacticas-basicas" "Ir a 1.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-6-estructura-inicial-de-un-proyecto-pequeno" "Ir a 1.6"
```

---

<a id="1-1-que-es-python-cpython-y-como-se-ejecuta-un-programa"></a>

## 1.1. Qué es Python, CPython y cómo se ejecuta un programa

> Python es un lenguaje; CPython es la implementación de referencia más habitual. Separar ambos conceptos evita atribuir al lenguaje detalles que pertenecen al intérprete.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["1. Python y el entorno de trabajo"] --> A["1.1. Qué es Python, CPython y cómo se ejecuta un programa"]
    A --> C1["lenguaje"]
    A --> C2["CPython"]
    A --> C3["intérprete"]
    A --> C4["bytecode"]
    A --> C5["máquina virtual"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-python-y-el-entorno-de-trabajo" "Ir a 1. Python y el entorno de trabajo"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-1-que-es-python-cpython-y-como-se-ejecuta-un-programa" "Ir a 1.1"
```

---

### 1.1.1. Objetivo e idea principal

Un archivo `.py` contiene código fuente. En una ejecución normal con CPython, ese código se analiza, se compila a una representación intermedia de **bytecode** y se ejecuta mediante la máquina virtual de Python. El programador normalmente no compila ni enlaza manualmente como en C++, aunque sí existe una fase de compilación interna. Python también tiene otras implementaciones, por lo que conviene distinguir entre reglas del lenguaje y detalles de CPython.

La expresión “Python es interpretado” es útil como primera aproximación, pero no debe entenderse como “cada línea de texto se ejecuta literalmente sin ninguna transformación”. El modelo real es más rico. Esta distinción será importante cuando más adelante se hable de módulos, cachés `__pycache__`, memoria e interoperabilidad.

### 1.1.2. Ejemplo mínimo

```python
print("Hola, Python")

numero = 42
print(type(numero))
print(__import__("sys").implementation.name)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 1.1.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Compilación y ejecución en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 1.1.4. Alcance avanzado

Más adelante se nombrarán PyPy y extensiones nativas únicamente para entender que el lenguaje no está ligado a una única implementación.

### 1.1.5. Código explicativo previsto

`01_01_que_es_python_cpython_y_como_se_ejecuta_un_programa.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Qué es Python, CPython y cómo se ejecuta un programa** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 1.1.6. Ideas importantes

- **lenguaje** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **CPython** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **intérprete** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **bytecode** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **máquina virtual** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python es un lenguaje; CPython es la implementación de referencia más habitual. Separar ambos conceptos evita atribuir al lenguaje detalles que pertenecen al intérprete.

### 1.1.7. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Confundir Python con CPython. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Pensar que no existe ninguna fase de compilación interna. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Creer que un paquete como NumPy forma parte del lenguaje. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 1.1.8. Ejercicio propuesto

Comprueba qué implementación estás usando y explica con tus palabras la diferencia entre lenguaje, implementación e intérprete.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 1.1.9. Mini resumen

Python es un lenguaje; CPython es la implementación de referencia más habitual. Separar ambos conceptos evita atribuir al lenguaje detalles que pertenecen al intérprete. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 1.1.10. Conexiones con otros apartados

- [1.2. Instalación y selección del intérprete en Ubuntu/Linux](#1-2-instalacion-y-seleccion-del-interprete-en-ubuntu-linux): siguiente paso dentro del mismo bloque.
- [Compilación y ejecución en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="1-2-instalacion-y-seleccion-del-interprete-en-ubuntu-linux"></a>

## 1.2. Instalación y selección del intérprete en Ubuntu/Linux

> En Linux puede haber varios intérpretes instalados. Antes de instalar paquetes hay que saber qué `python3` se está ejecutando.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["1. Python y el entorno de trabajo"] --> A["1.2. Instalación y selección del intérprete en Ubuntu/Linux"]
    A --> C1["python3"]
    A --> C2["PATH"]
    A --> C3["which"]
    A --> C4["sys.executable"]
    A --> C5["apt"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-python-y-el-entorno-de-trabajo" "Ir a 1. Python y el entorno de trabajo"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-2-instalacion-y-seleccion-del-interprete-en-ubuntu-linux" "Ir a 1.2"
```

---

### 1.2.1. Objetivo e idea principal

En Ubuntu suele existir un Python gestionado por el sistema. No conviene tratar ese intérprete como si fuese el entorno privado de cada proyecto. La comprobación mínima consiste en mirar la versión, la ruta del ejecutable y el `sys.executable` que ve el propio proceso.

Para un proyecto se recomienda aislar dependencias mediante un entorno virtual. Instalar versiones alternativas de Python puede ser útil, pero debe hacerse conscientemente y sin sustituir a ciegas el Python que utiliza el sistema operativo.

### 1.2.2. Ejemplo mínimo

```bash
# Terminal
python3 --version
which python3
python3 -c "import sys; print(sys.executable); print(sys.version)"
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 1.2.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Compilador y toolchain de C++ en Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 1.2.4. Código explicativo previsto

`01_02_instalacion_y_seleccion_del_interprete_en_ubuntu_lin.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Instalación y selección del intérprete en Ubuntu/Linux** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 1.2.5. Ideas importantes

- **python3** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **PATH** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **which** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **sys.executable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **apt** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: En Linux puede haber varios intérpretes instalados. Antes de instalar paquetes hay que saber qué `python3` se está ejecutando.

### 1.2.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `sudo pip install` como solución habitual. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Cambiar enlaces del Python del sistema sin entender sus consecuencias. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Instalar con un `pip` y ejecutar con otro Python. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 1.2.7. Ejercicio propuesto

Obtén la ruta de tu intérprete, su versión y la lista de rutas de importación con `python3 -m site`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 1.2.8. Mini resumen

En Linux puede haber varios intérpretes instalados. Antes de instalar paquetes hay que saber qué `python3` se está ejecutando. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 1.2.9. Conexiones con otros apartados

- [1.1. Qué es Python, CPython y cómo se ejecuta un programa](#1-1-que-es-python-cpython-y-como-se-ejecuta-un-programa): concepto anterior dentro del mismo bloque.
- [1.3. REPL, scripts, módulos y notebooks](#1-3-repl-scripts-modulos-y-notebooks): siguiente paso dentro del mismo bloque.
- [Compilador y toolchain de C++ en Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="1-3-repl-scripts-modulos-y-notebooks"></a>

## 1.3. REPL, scripts, módulos y notebooks

> Python puede utilizarse de forma interactiva o mediante archivos; cada formato tiene un propósito distinto.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["1. Python y el entorno de trabajo"] --> A["1.3. REPL, scripts, módulos y notebooks"]
    A --> C1["REPL"]
    A --> C2["script"]
    A --> C3["módulo"]
    A --> C4["notebook"]
    A --> C5["Jupyter"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-python-y-el-entorno-de-trabajo" "Ir a 1. Python y el entorno de trabajo"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-3-repl-scripts-modulos-y-notebooks" "Ir a 1.3"
```

---

### 1.3.1. Objetivo e idea principal

El **REPL** es ideal para probar expresiones rápidas. Un **script** permite guardar, versionar y ejecutar una secuencia de instrucciones. Un archivo `.py` también puede actuar como **módulo** importable. Los notebooks resultan especialmente cómodos para exploración, cálculo y visualización con NumPy/Matplotlib, pero no sustituyen automáticamente a una estructura modular cuando el programa crece.

Una buena costumbre es mover la lógica reutilizable a funciones y módulos normales, dejando el notebook como capa de exploración o presentación cuando sea necesario.

### 1.3.2. Ejemplo mínimo

```python
# archivo saludo.py

def saludar(nombre: str) -> str:
    return f"Hola, {nombre}"

if __name__ == "__main__":
    print(saludar("Python"))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 1.3.3. Código explicativo previsto

`01_03_repl_scripts_modulos_y_notebooks.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **REPL, scripts, módulos y notebooks** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 1.3.4. Ideas importantes

- **REPL** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **script** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **módulo** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **notebook** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Jupyter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python puede utilizarse de forma interactiva o mediante archivos; cada formato tiene un propósito distinto.

### 1.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Acumular toda la lógica de un proyecto en un notebook. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Copiar manualmente código entre notebooks en vez de extraer funciones. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir “ejecutar un archivo” con “importarlo”. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 1.3.6. Ejercicio propuesto

Crea un archivo con una función y comprueba la diferencia entre ejecutarlo con `python3 archivo.py` e importarlo desde otro archivo.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 1.3.7. Mini resumen

Python puede utilizarse de forma interactiva o mediante archivos; cada formato tiene un propósito distinto. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 1.3.8. Conexiones con otros apartados

- [1.2. Instalación y selección del intérprete en Ubuntu/Linux](#1-2-instalacion-y-seleccion-del-interprete-en-ubuntu-linux): concepto anterior dentro del mismo bloque.
- [1.4. Entornos virtuales con venv y gestión básica con pip](#1-4-entornos-virtuales-con-venv-y-gestion-basica-con-pip): siguiente paso dentro del mismo bloque.

---
<a id="1-4-entornos-virtuales-con-venv-y-gestion-basica-con-pip"></a>

## 1.4. Entornos virtuales con venv y gestión básica con pip

> Un entorno virtual aísla el intérprete y los paquetes de un proyecto respecto a otros proyectos.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["1. Python y el entorno de trabajo"] --> A["1.4. Entornos virtuales con venv y gestión básica con pip"]
    A --> C1["venv"]
    A --> C2[".venv"]
    A --> C3["pip"]
    A --> C4["PyPI"]
    A --> C5["aislamiento"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-python-y-el-entorno-de-trabajo" "Ir a 1. Python y el entorno de trabajo"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-4-entornos-virtuales-con-venv-y-gestion-basica-con-pip" "Ir a 1.4"
```

---

### 1.4.1. Objetivo e idea principal

La práctica base será crear un `.venv` dentro del proyecto, activarlo y utilizar `python -m pip` para que quede explícita la relación entre el instalador y el intérprete activo. `pip` instala **distribuciones** desde índices como PyPI; el nombre de una distribución y el nombre usado en `import` no siempre coinciden.

El entorno virtual no reemplaza el control de versiones ni describe por sí mismo las dependencias. Por eso más adelante aparecerán `requirements.txt` y `pyproject.toml`.

### 1.4.2. Fuentes específicas

- [PyPA: pip y entornos virtuales](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/)

### 1.4.3. Ejemplo mínimo

```bash
# Terminal Linux
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip list

deactivate
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 1.4.4. Código explicativo previsto

`01_04_entornos_virtuales_con_venv_y_gestion_basica_con_pip.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Entornos virtuales con venv y gestión básica con pip** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 1.4.5. Ideas importantes

- **venv** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **.venv** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **pip** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **PyPI** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **aislamiento** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un entorno virtual aísla el intérprete y los paquetes de un proyecto respecto a otros proyectos.

### 1.4.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| No activar el entorno y creer que está activo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `pip` sin comprobar a qué Python pertenece. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Versionar la carpeta `.venv` dentro de Git. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 1.4.7. Ejercicio propuesto

Crea dos entornos virtuales, instala una librería solo en uno y verifica que el otro no puede importarla.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 1.4.8. Mini resumen

Un entorno virtual aísla el intérprete y los paquetes de un proyecto respecto a otros proyectos. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 1.4.9. Conexiones con otros apartados

- [1.3. REPL, scripts, módulos y notebooks](#1-3-repl-scripts-modulos-y-notebooks): concepto anterior dentro del mismo bloque.
- [1.5. Primer programa, indentación y reglas sintácticas básicas](#1-5-primer-programa-indentacion-y-reglas-sintacticas-basicas): siguiente paso dentro del mismo bloque.

---
<a id="1-5-primer-programa-indentacion-y-reglas-sintacticas-basicas"></a>

## 1.5. Primer programa, indentación y reglas sintácticas básicas

> La indentación forma parte de la sintaxis de Python y delimita bloques.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["1. Python y el entorno de trabajo"] --> A["1.5. Primer programa, indentación y reglas sintácticas básicas"]
    A --> C1["indentación"]
    A --> C2["bloques"]
    A --> C3["comentarios"]
    A --> C4["identificadores"]
    A --> C5["PEP 8"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-python-y-el-entorno-de-trabajo" "Ir a 1. Python y el entorno de trabajo"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-5-primer-programa-indentacion-y-reglas-sintacticas-basicas" "Ir a 1.5"
```

---

### 1.5.1. Objetivo e idea principal

Los dos puntos introducen muchos bloques (`if`, `for`, `while`, `def`, `class`, `try`, etc.) y la sangría determina qué instrucciones pertenecen al bloque. Por convención se utilizan **cuatro espacios** por nivel. Python distingue mayúsculas y minúsculas, los comentarios normales comienzan con `#` y las expresiones no necesitan punto y coma al final.

La sintaxis reducida no elimina la necesidad de estructura: nombres descriptivos, funciones pequeñas y separación de responsabilidades siguen siendo fundamentales.

### 1.5.2. Ejemplo mínimo

```python
temperatura = 23.5

if temperatura > 20:
    mensaje = "Temperatura alta"
else:
    mensaje = "Temperatura moderada"

print(mensaje)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 1.5.3. Código explicativo previsto

`01_05_primer_programa_indentacion_y_reglas_sintacticas_bas.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Primer programa, indentación y reglas sintácticas básicas** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 1.5.4. Ideas importantes

- **indentación** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **bloques** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **comentarios** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **identificadores** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **PEP 8** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: La indentación forma parte de la sintaxis de Python y delimita bloques.

### 1.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Mezclar tabuladores y espacios. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Indentar por estética en lugar de por estructura. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar nombres ambiguos como `x1`, `var2` cuando el significado es importante. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 1.5.6. Ejercicio propuesto

Escribe un programa que clasifique una temperatura en tres rangos y prueba los valores de frontera.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 1.5.7. Mini resumen

La indentación forma parte de la sintaxis de Python y delimita bloques. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 1.5.8. Conexiones con otros apartados

- [1.4. Entornos virtuales con venv y gestión básica con pip](#1-4-entornos-virtuales-con-venv-y-gestion-basica-con-pip): concepto anterior dentro del mismo bloque.
- [1.6. Estructura inicial de un proyecto pequeño](#1-6-estructura-inicial-de-un-proyecto-pequeno): siguiente paso dentro del mismo bloque.

---
<a id="1-6-estructura-inicial-de-un-proyecto-pequeno"></a>

## 1.6. Estructura inicial de un proyecto pequeño

> Desde el principio conviene diferenciar código fuente, pruebas, configuración y documentación.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["1. Python y el entorno de trabajo"] --> A["1.6. Estructura inicial de un proyecto pequeño"]
    A --> C1["src"]
    A --> C2["tests"]
    A --> C3["README"]
    A --> C4["pyproject.toml"]
    A --> C5[".gitignore"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-python-y-el-entorno-de-trabajo" "Ir a 1. Python y el entorno de trabajo"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#1-6-estructura-inicial-de-un-proyecto-pequeno" "Ir a 1.6"
```

---

### 1.6.1. Objetivo e idea principal

Un único archivo es suficiente para aprender una idea, pero una aplicación real necesita una estructura predecible. Para proyectos pequeños puede bastar un paquete y una carpeta de pruebas. En proyectos distribuibles es frecuente utilizar un **src layout**, que reduce ciertos errores de importación accidental desde el directorio de trabajo.

No existe una única estructura válida para todo, pero sí principios estables: una responsabilidad por módulo, dependencias claras y evitar nombres que colisionen con módulos estándar (`random.py`, `json.py`, `typing.py`, etc.).

### 1.6.2. Ejemplo mínimo

```text
proyecto/
├── pyproject.toml
├── README.md
├── src/
│   └── mi_paquete/
│       ├── __init__.py
│       └── calculos.py
└── tests/
    └── test_calculos.py
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 1.6.3. Código explicativo previsto

`01_06_estructura_inicial_de_un_proyecto_pequeno.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Estructura inicial de un proyecto pequeño** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 1.6.4. Ideas importantes

- **src** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **tests** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **README** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **pyproject.toml** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **.gitignore** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Desde el principio conviene diferenciar código fuente, pruebas, configuración y documentación.

### 1.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Llamar a un archivo igual que una librería estándar. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Crear una jerarquía de carpetas excesiva para un programa diminuto. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Mezclar datos generados y código fuente sin criterio. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 1.6.6. Ejercicio propuesto

Diseña en papel la estructura de un proyecto que lea mediciones, las procese y genere una gráfica. No implementes todavía la lógica.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 1.6.7. Mini resumen

Desde el principio conviene diferenciar código fuente, pruebas, configuración y documentación. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 1.6.8. Conexiones con otros apartados

- [1.5. Primer programa, indentación y reglas sintácticas básicas](#1-5-primer-programa-indentacion-y-reglas-sintacticas-basicas): concepto anterior dentro del mismo bloque.

---

<a id="2-nombres-objetos-tipos-y-modelo-de-memoria"></a>

# 2. Nombres, objetos, tipos y modelo de memoria

Este bloque construye una de las intuiciones más importantes de Python: **una variable es un nombre asociado a un objeto**. El tipo pertenece al objeto y una asignación puede crear alias en lugar de copiar datos. Entender esto pronto permite explicar mutabilidad, argumentos de funciones, listas compartidas, copias y muchas diferencias con C++.

## Bibliografía y enlaces de interés

- [Data model](https://docs.python.org/3.14/reference/datamodel.html)
- [Built-in types](https://docs.python.org/3.14/library/stdtypes.html)
- [copy — operaciones de copia](https://docs.python.org/3.14/library/copy.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["2. Nombres, objetos, tipos y modelo de<br/>memoria"]
    P --> S
    S --> A1["2.1. Nombres, objetos, referencias y<br/>tipado dinámico"]
    S --> A2["2.2. Identidad, igualdad, id() y<br/>operador is"]
    S --> A3["2.3. Mutabilidad e inmutabilidad"]
    S --> A4["2.4. Alias, copia superficial y copia<br/>profunda"]
    S --> A5["2.5. Números: int, float, complex y<br/>bool"]
    S --> A6["2.6. Cadenas Unicode, f-strings y<br/>operaciones de texto"]
    S --> A7["2.7. bytes, bytearray y codificaciones"]
    S --> A8["2.8. None, truthiness y conversiones<br/>de tipos"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class P root;
    class S section;
    class A1 item;
    class A2 item;
    class A3 item;
    class A4 item;
    class A5 item;
    class A6 item;
    class A7 item;
    class A8 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir al apartado 2"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-1-nombres-objetos-referencias-y-tipado-dinamico" "Ir a 2.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-2-identidad-igualdad-id-y-operador-is" "Ir a 2.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-3-mutabilidad-e-inmutabilidad" "Ir a 2.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-4-alias-copia-superficial-y-copia-profunda" "Ir a 2.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-5-numeros-int-float-complex-y-bool" "Ir a 2.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-6-cadenas-unicode-f-strings-y-operaciones-de-texto" "Ir a 2.6"
    click A7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-7-bytes-bytearray-y-codificaciones" "Ir a 2.7"
    click A8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-8-none-truthiness-y-conversiones-de-tipos" "Ir a 2.8"
```

---

<a id="2-1-nombres-objetos-referencias-y-tipado-dinamico"></a>

## 2.1. Nombres, objetos, referencias y tipado dinámico

> En Python el nombre no “contiene” el objeto: queda enlazado a él. El tipo se consulta sobre el objeto.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["2. Nombres, objetos, tipos y modelo de memoria"] --> A["2.1. Nombres, objetos, referencias y tipado dinámico"]
    A --> C1["nombre"]
    A --> C2["objeto"]
    A --> C3["referencia"]
    A --> C4["tipo"]
    A --> C5["asignación"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir a 2. Nombres, objetos, tipos y modelo de memoria"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-1-nombres-objetos-referencias-y-tipado-dinamico" "Ir a 2.1"
```

---

### 2.1.1. Objetivo e idea principal

La instrucción `a = 10` enlaza el nombre `a` con un objeto entero. Después `a = "diez"` simplemente cambia ese enlace. Esto es **tipado dinámico**, no ausencia de tipos: `10` y `"diez"` tienen tipos bien definidos.

Python también se considera de tipado fuerte porque no realiza cualquier conversión implícita entre tipos incompatibles. Por ejemplo, sumar un entero y una cadena produce un error en lugar de decidir arbitrariamente cómo combinarlos.

### 2.1.2. Ejemplo mínimo

```python
a = 10
print(a, type(a))

a = "diez"
print(a, type(a))

# 1 + "2"  # TypeError
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 2.1.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Variables y tipos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 2.1.4. Código explicativo previsto

`02_01_nombres_objetos_referencias_y_tipado_dinamico.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Nombres, objetos, referencias y tipado dinámico** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 2.1.5. Ideas importantes

- **nombre** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **objeto** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **referencia** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **tipo** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **asignación** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: En Python el nombre no “contiene” el objeto: queda enlazado a él. El tipo se consulta sobre el objeto.

### 2.1.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Decir que Python “no tiene tipos”. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Suponer que anotar un nombre cambia el modelo dinámico. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Trasladar exactamente la idea de variable de C++ a Python. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 2.1.7. Ejercicio propuesto

Dibuja un diagrama nombre → objeto para tres asignaciones sucesivas y predice qué objetos dejan de estar referenciados.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 2.1.8. Mini resumen

En Python el nombre no “contiene” el objeto: queda enlazado a él. El tipo se consulta sobre el objeto. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 2.1.9. Conexiones con otros apartados

- [2.2. Identidad, igualdad, id() y operador is](#2-2-identidad-igualdad-id-y-operador-is): siguiente paso dentro del mismo bloque.
- [Variables y tipos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="2-2-identidad-igualdad-id-y-operador-is"></a>

## 2.2. Identidad, igualdad, id() y operador is

> `==` pregunta si dos objetos son equivalentes en valor; `is` pregunta si son exactamente el mismo objeto.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["2. Nombres, objetos, tipos y modelo de memoria"] --> A["2.2. Identidad, igualdad, id() y operador is"]
    A --> C1["identidad"]
    A --> C2["igualdad"]
    A --> C3["id"]
    A --> C4["is"]
    A --> C5["=="]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir a 2. Nombres, objetos, tipos y modelo de memoria"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-2-identidad-igualdad-id-y-operador-is" "Ir a 2.2"
```

---

### 2.2.1. Objetivo e idea principal

La identidad es una propiedad distinta de la igualdad. Dos listas diferentes pueden contener los mismos elementos y, por tanto, ser iguales con `==`, pero no ser idénticas con `is`. `is` se utiliza de forma idiomática para comparar con el singleton `None`.

No se debe inferir demasiado del valor numérico devuelto por `id()`: su propósito es identificar un objeto durante su vida, no proporcionar una dirección de memoria portable.

### 2.2.2. Ejemplo mínimo

```python
a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)  # True
print(a is b)  # False
print(a is c)  # True

resultado = None
print(resultado is None)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 2.2.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Igualdad, direcciones y referencias en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 2.2.4. Código explicativo previsto

`02_02_identidad_igualdad_id_y_operador_is.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Identidad, igualdad, id() y operador is** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 2.2.5. Ideas importantes

- **identidad** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **igualdad** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **id** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **is** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **==** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `==` pregunta si dos objetos son equivalentes en valor; `is` pregunta si son exactamente el mismo objeto.

### 2.2.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `is` para comparar números o cadenas por su valor. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Interpretar siempre `id()` como dirección de memoria. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confiar en optimizaciones internas de objetos inmutables. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 2.2.7. Ejercicio propuesto

Crea dos listas iguales y un alias. Modifica una lista y explica por qué solo algunos nombres observan el cambio.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 2.2.8. Mini resumen

`==` pregunta si dos objetos son equivalentes en valor; `is` pregunta si son exactamente el mismo objeto. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 2.2.9. Conexiones con otros apartados

- [2.1. Nombres, objetos, referencias y tipado dinámico](#2-1-nombres-objetos-referencias-y-tipado-dinamico): concepto anterior dentro del mismo bloque.
- [2.3. Mutabilidad e inmutabilidad](#2-3-mutabilidad-e-inmutabilidad): siguiente paso dentro del mismo bloque.
- [Igualdad, direcciones y referencias en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="2-3-mutabilidad-e-inmutabilidad"></a>

## 2.3. Mutabilidad e inmutabilidad

> Un objeto mutable puede cambiar su estado conservando identidad; uno inmutable requiere crear otro objeto para representar un valor distinto.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["2. Nombres, objetos, tipos y modelo de memoria"] --> A["2.3. Mutabilidad e inmutabilidad"]
    A --> C1["mutable"]
    A --> C2["inmutable"]
    A --> C3["aliasing"]
    A --> C4["list"]
    A --> C5["tuple"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir a 2. Nombres, objetos, tipos y modelo de memoria"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-3-mutabilidad-e-inmutabilidad" "Ir a 2.3"
```

---

### 2.3.1. Objetivo e idea principal

Listas, diccionarios, conjuntos y muchas instancias de clases son mutables. Enteros, flotantes, cadenas y tuplas son inmutables. La mutabilidad influye en el comportamiento de alias, claves de diccionario, argumentos por defecto y estructuras anidadas.

Una tupla es inmutable en su **estructura**, pero puede contener un objeto mutable. Por ejemplo, una tupla que contiene una lista no permite reemplazar esa lista mediante asignación a un índice, pero la lista interior sí puede modificarse.

### 2.3.2. Ejemplo mínimo

```python
datos = [1, 2]
otro_nombre = datos
otro_nombre.append(3)
print(datos)  # [1, 2, 3]

contenedor = ([1, 2], "sensor")
contenedor[0].append(3)
print(contenedor)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 2.3.3. Código explicativo previsto

`02_03_mutabilidad_e_inmutabilidad.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Mutabilidad e inmutabilidad** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 2.3.4. Ideas importantes

- **mutable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **inmutable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **aliasing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **list** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **tuple** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un objeto mutable puede cambiar su estado conservando identidad; uno inmutable requiere crear otro objeto para representar un valor distinto.

### 2.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Creer que una tupla hace inmutables todos sus elementos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Compartir un mutable sin darse cuenta. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir “reasignar un nombre” con “mutar un objeto”. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 2.3.6. Ejercicio propuesto

Clasifica varios objetos (`int`, `str`, `list`, `tuple`, `dict`, `set`) como mutables o inmutables y demuestra dos casos con `id()`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 2.3.7. Mini resumen

Un objeto mutable puede cambiar su estado conservando identidad; uno inmutable requiere crear otro objeto para representar un valor distinto. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 2.3.8. Conexiones con otros apartados

- [2.2. Identidad, igualdad, id() y operador is](#2-2-identidad-igualdad-id-y-operador-is): concepto anterior dentro del mismo bloque.
- [2.4. Alias, copia superficial y copia profunda](#2-4-alias-copia-superficial-y-copia-profunda): siguiente paso dentro del mismo bloque.

---
<a id="2-4-alias-copia-superficial-y-copia-profunda"></a>

## 2.4. Alias, copia superficial y copia profunda

> Asignar otro nombre no copia un objeto; `copy.copy` y `copy.deepcopy` resuelven problemas diferentes.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["2. Nombres, objetos, tipos y modelo de memoria"] --> A["2.4. Alias, copia superficial y copia profunda"]
    A --> C1["alias"]
    A --> C2["copy"]
    A --> C3["deepcopy"]
    A --> C4["anidación"]
    A --> C5["referencias compartidas"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir a 2. Nombres, objetos, tipos y modelo de memoria"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-4-alias-copia-superficial-y-copia-profunda" "Ir a 2.4"
```

---

### 2.4.1. Objetivo e idea principal

Una **copia superficial** crea un nuevo contenedor, pero conserva referencias a objetos internos. Una **copia profunda** recorre recursivamente la estructura y trata de copiar también los objetos contenidos. Ninguna estrategia debe aplicarse mecánicamente: copiar puede ser costoso o incluso semánticamente incorrecto para recursos como sockets o archivos.

Para contenedores simples también existen formas idiomáticas de copia superficial: `lista.copy()`, `dict.copy()` o slicing completo en listas.

### 2.4.2. Ejemplo mínimo

```python
from copy import copy, deepcopy

original = [[1, 2], [3, 4]]
superficial = copy(original)
profunda = deepcopy(original)

original[0].append(99)
print(superficial)  # comparte la lista interior
print(profunda)     # no la comparte
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 2.4.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Copias, referencias y semántica de valor en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 2.4.4. Código explicativo previsto

`02_04_alias_copia_superficial_y_copia_profunda.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Alias, copia superficial y copia profunda** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 2.4.5. Ideas importantes

- **alias** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **copy** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **deepcopy** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **anidación** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **referencias compartidas** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Asignar otro nombre no copia un objeto; `copy.copy` y `copy.deepcopy` resuelven problemas diferentes.

### 2.4.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Pensar que `b = a` hace una copia. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `deepcopy` para todo sin analizar coste y semántica. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No detectar referencias compartidas en estructuras anidadas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 2.4.7. Ejercicio propuesto

Construye una matriz como lista de listas y compara `b = a`, `a.copy()` y `deepcopy(a)` al modificar un elemento interior.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 2.4.8. Mini resumen

Asignar otro nombre no copia un objeto; `copy.copy` y `copy.deepcopy` resuelven problemas diferentes. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 2.4.9. Conexiones con otros apartados

- [2.3. Mutabilidad e inmutabilidad](#2-3-mutabilidad-e-inmutabilidad): concepto anterior dentro del mismo bloque.
- [2.5. Números: int, float, complex y bool](#2-5-numeros-int-float-complex-y-bool): siguiente paso dentro del mismo bloque.
- [Copias, referencias y semántica de valor en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="2-5-numeros-int-float-complex-y-bool"></a>

## 2.5. Números: int, float, complex y bool

> Python incluye enteros de precisión arbitraria y flotantes binarios; `bool` es un subtipo de `int`.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["2. Nombres, objetos, tipos y modelo de memoria"] --> A["2.5. Números: int, float, complex y bool"]
    A --> C1["int"]
    A --> C2["float"]
    A --> C3["complex"]
    A --> C4["bool"]
    A --> C5["precisión"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir a 2. Nombres, objetos, tipos y modelo de memoria"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-5-numeros-int-float-complex-y-bool" "Ir a 2.5"
```

---

### 2.5.1. Objetivo e idea principal

Los enteros de Python crecen mientras haya memoria disponible, por lo que no tienen el desbordamiento fijo típico de un `int32_t`. Los `float` de CPython suelen seguir IEEE 754 de doble precisión, de modo que cantidades decimales como `0.1` no siempre tienen representación binaria exacta.

Para comparar resultados flotantes se utilizan tolerancias (`math.isclose`, `numpy.isclose` más adelante). Para decimal exacto de ciertos dominios existen `decimal.Decimal` y `fractions.Fraction`, que se estudiarán en la biblioteca estándar.

### 2.5.2. Ejemplo mínimo

```python
import math

print(10**100)
print(0.1 + 0.2)
print(math.isclose(0.1 + 0.2, 0.3))

z = 3 + 4j
print(abs(z))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 2.5.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [Tipos numéricos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 2.5.4. Código explicativo previsto

`02_05_numeros_int_float_complex_y_bool.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Números: int, float, complex y bool** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 2.5.5. Ideas importantes

- **int** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **float** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **complex** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **bool** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **precisión** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Python incluye enteros de precisión arbitraria y flotantes binarios; `bool` es un subtipo de `int`.

### 2.5.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Esperar desbordamiento silencioso de enteros como en tipos fijos de C/C++. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Comparar floats calculados con igualdad exacta. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `Decimal` mezclándolo sin criterio con `float`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 2.5.7. Ejercicio propuesto

Calcula `0.1 + 0.2`, compáralo con `0.3` usando `==` y `math.isclose`, y explica el resultado.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 2.5.8. Mini resumen

Python incluye enteros de precisión arbitraria y flotantes binarios; `bool` es un subtipo de `int`. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 2.5.9. Conexiones con otros apartados

- [2.4. Alias, copia superficial y copia profunda](#2-4-alias-copia-superficial-y-copia-profunda): concepto anterior dentro del mismo bloque.
- [2.6. Cadenas Unicode, f-strings y operaciones de texto](#2-6-cadenas-unicode-f-strings-y-operaciones-de-texto): siguiente paso dentro del mismo bloque.
- [Tipos numéricos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="2-6-cadenas-unicode-f-strings-y-operaciones-de-texto"></a>

## 2.6. Cadenas Unicode, f-strings y operaciones de texto

> `str` representa texto Unicode; las f-strings proporcionan interpolación legible y control de formato.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["2. Nombres, objetos, tipos y modelo de memoria"] --> A["2.6. Cadenas Unicode, f-strings y operaciones de texto"]
    A --> C1["str"]
    A --> C2["Unicode"]
    A --> C3["f-string"]
    A --> C4["slicing"]
    A --> C5["format spec"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir a 2. Nombres, objetos, tipos y modelo de memoria"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-6-cadenas-unicode-f-strings-y-operaciones-de-texto" "Ir a 2.6"
```

---

### 2.6.1. Objetivo e idea principal

Las cadenas son inmutables. Operaciones como `replace`, `upper` o concatenaciones producen nuevas cadenas. Las f-strings permiten insertar expresiones y aplicar especificadores de formato, lo que resulta útil para unidades, decimales y alineación.

La longitud de una cadena cuenta puntos de código de Python, no necesariamente “caracteres visuales” tal como los percibe un usuario en todos los idiomas. Para la mayoría de programas esto no causa problemas, pero es una razón para no confundir texto Unicode con bytes.

### 2.6.2. Ejemplo mínimo

```python
nombre = "sensor_imu"
frecuencia = 99.956

mensaje = f"{nombre}: {frecuencia:.1f} Hz"
print(mensaje)
print(nombre.removeprefix("sensor_"))
print(nombre[0:6])
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 2.6.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [std::string y formato de texto en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 2.6.4. Código explicativo previsto

`02_06_cadenas_unicode_f_strings_y_operaciones_de_texto.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Cadenas Unicode, f-strings y operaciones de texto** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 2.6.5. Ideas importantes

- **str** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Unicode** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **f-string** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **slicing** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **format spec** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `str` representa texto Unicode; las f-strings proporcionan interpolación legible y control de formato.

### 2.6.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Concatenar repetidamente grandes cantidades de texto en un bucle cuando `join` sería mejor. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir `str` con `bytes`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Olvidar que las cadenas son inmutables. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 2.6.7. Ejercicio propuesto

Genera una tabla de tres nombres y valores usando f-strings con ancho fijo y dos decimales.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 2.6.8. Mini resumen

`str` representa texto Unicode; las f-strings proporcionan interpolación legible y control de formato. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 2.6.9. Conexiones con otros apartados

- [2.5. Números: int, float, complex y bool](#2-5-numeros-int-float-complex-y-bool): concepto anterior dentro del mismo bloque.
- [2.7. bytes, bytearray y codificaciones](#2-7-bytes-bytearray-y-codificaciones): siguiente paso dentro del mismo bloque.
- [std::string y formato de texto en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="2-7-bytes-bytearray-y-codificaciones"></a>

## 2.7. bytes, bytearray y codificaciones

> Texto y datos binarios son conceptos distintos. `encode` y `decode` hacen explícita la frontera.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["2. Nombres, objetos, tipos y modelo de memoria"] --> A["2.7. bytes, bytearray y codificaciones"]
    A --> C1["bytes"]
    A --> C2["bytearray"]
    A --> C3["UTF-8"]
    A --> C4["encode"]
    A --> C5["decode"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir a 2. Nombres, objetos, tipos y modelo de memoria"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-7-bytes-bytearray-y-codificaciones" "Ir a 2.7"
```

---

### 2.7.1. Objetivo e idea principal

`bytes` es una secuencia inmutable de octetos; `bytearray` es su variante mutable. Aparecen al leer archivos binarios, trabajar con sockets, puertos serie o protocolos. Para convertir texto a bytes se elige una codificación, normalmente UTF-8; para recuperar texto se decodifica con la misma convención.

Que un byte se muestre como número entre 0 y 255 es una consecuencia natural de representar octetos. No se deben “sumar cadenas y bytes” esperando una conversión implícita.

### 2.7.2. Ejemplo mínimo

```python
texto = "posición"
paquete = texto.encode("utf-8")
print(paquete)
print(paquete.decode("utf-8"))

buffer = bytearray(b"ABC")
buffer[0] = 90
print(buffer)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 2.7.3. Código explicativo previsto

`02_07_bytes_bytearray_y_codificaciones.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **bytes, bytearray y codificaciones** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 2.7.4. Ideas importantes

- **bytes** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **bytearray** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **UTF-8** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **encode** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **decode** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Texto y datos binarios son conceptos distintos. `encode` y `decode` hacen explícita la frontera.

### 2.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Decodificar con una codificación distinta a la utilizada al codificar. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Tratar bytes recibidos de hardware como texto sin conocer el protocolo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar conversiones implícitas inexistentes entre `str` y `bytes`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 2.7.6. Ejercicio propuesto

Codifica una cadena con caracteres no ASCII a UTF-8, mira su longitud en caracteres y en bytes, y explica la diferencia.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 2.7.7. Mini resumen

Texto y datos binarios son conceptos distintos. `encode` y `decode` hacen explícita la frontera. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 2.7.8. Conexiones con otros apartados

- [2.6. Cadenas Unicode, f-strings y operaciones de texto](#2-6-cadenas-unicode-f-strings-y-operaciones-de-texto): concepto anterior dentro del mismo bloque.
- [2.8. None, truthiness y conversiones de tipos](#2-8-none-truthiness-y-conversiones-de-tipos): siguiente paso dentro del mismo bloque.

---
<a id="2-8-none-truthiness-y-conversiones-de-tipos"></a>

## 2.8. None, truthiness y conversiones de tipos

> `None` expresa ausencia de valor; la verdad lógica de un objeto depende de reglas de truthiness.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["2. Nombres, objetos, tipos y modelo de memoria"] --> A["2.8. None, truthiness y conversiones de tipos"]
    A --> C1["None"]
    A --> C2["truthiness"]
    A --> C3["bool()"]
    A --> C4["conversiones"]
    A --> C5["entrada"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-nombres-objetos-tipos-y-modelo-de-memoria" "Ir a 2. Nombres, objetos, tipos y modelo de memoria"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#2-8-none-truthiness-y-conversiones-de-tipos" "Ir a 2.8"
```

---

### 2.8.1. Objetivo e idea principal

En condiciones, Python considera falsos `False`, `None`, ceros numéricos y contenedores vacíos, entre otros. Esta característica permite código expresivo, pero no siempre debe usarse para mezclar estados conceptualmente distintos: una lista vacía y `None` pueden significar cosas diferentes.

`input()` devuelve texto. Las conversiones `int`, `float`, `str`, `list`, etc. son explícitas y pueden fallar. Cuando el dato viene del exterior, la conversión debe acompañarse de validación o manejo de excepciones.

### 2.8.2. Ejemplo mínimo

```python
dato = None
if dato is None:
    print("No hay medición")

texto = "42"
valor = int(texto)
print(valor + 1)

print(bool([]), bool([0]))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 2.8.3. Código explicativo previsto

`02_08_none_truthiness_y_conversiones_de_tipos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **None, truthiness y conversiones de tipos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 2.8.4. Ideas importantes

- **None** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **truthiness** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **bool()** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **conversiones** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **entrada** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `None` expresa ausencia de valor; la verdad lógica de un objeto depende de reglas de truthiness.

### 2.8.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `if not x` cuando `0` y `None` tienen significados distintos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Comparar `None` con `==` en vez de `is`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Convertir entrada externa sin considerar `ValueError`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 2.8.6. Ejercicio propuesto

Diseña una función que reciba `None`, `0` o un número positivo y produzca mensajes distintos para los tres casos.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 2.8.7. Mini resumen

`None` expresa ausencia de valor; la verdad lógica de un objeto depende de reglas de truthiness. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 2.8.8. Conexiones con otros apartados

- [2.7. bytes, bytearray y codificaciones](#2-7-bytes-bytearray-y-codificaciones): concepto anterior dentro del mismo bloque.

---

<a id="3-control-de-flujo-y-decisiones"></a>

# 3. Control de flujo y decisiones

Las estructuras de control determinan qué instrucciones se ejecutan y cuántas veces. Python favorece recorrer **iterables directamente** y dispone de herramientas como `enumerate`, `zip`, `any` y `all` que evitan bucles de índices innecesarios. También se introduce `match`, disponible en Python moderno para pattern matching estructural.

## Bibliografía y enlaces de interés

- [More Control Flow Tools](https://docs.python.org/3.14/tutorial/controlflow.html)
- [Compound statements](https://docs.python.org/3.14/reference/compound_stmts.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["3. Control de flujo y decisiones"]
    P --> S
    S --> A1["3.1. if, elif, else y condiciones<br/>legibles"]
    S --> A2["3.2. match/case y pattern matching<br/>estructural"]
    S --> A3["3.3. Bucle for y protocolo de<br/>iteración"]
    S --> A4["3.4. while, break, continue y else de<br/>los bucles"]
    S --> A5["3.5. range, enumerate y zip"]
    S --> A6["3.6. any, all y patrones Pythonic para<br/>reducir bucles"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class P root;
    class S section;
    class A1 item;
    class A2 item;
    class A3 item;
    class A4 item;
    class A5 item;
    class A6 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-control-de-flujo-y-decisiones" "Ir al apartado 3"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-1-if-elif-else-y-condiciones-legibles" "Ir a 3.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-2-match-case-y-pattern-matching-estructural" "Ir a 3.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-3-bucle-for-y-protocolo-de-iteracion" "Ir a 3.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-4-while-break-continue-y-else-de-los-bucles" "Ir a 3.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-5-range-enumerate-y-zip" "Ir a 3.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-6-any-all-y-patrones-pythonic-para-reducir-bucles" "Ir a 3.6"
```

---

<a id="3-1-if-elif-else-y-condiciones-legibles"></a>

## 3.1. if, elif, else y condiciones legibles

> Los condicionales expresan decisiones; una condición compleja debe seguir siendo comprensible.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["3. Control de flujo y decisiones"] --> A["3.1. if, elif, else y condiciones legibles"]
    A --> C1["if"]
    A --> C2["elif"]
    A --> C3["else"]
    A --> C4["truthiness"]
    A --> C5["comparaciones<br/>encadenadas"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-control-de-flujo-y-decisiones" "Ir a 3. Control de flujo y decisiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-1-if-elif-else-y-condiciones-legibles" "Ir a 3.1"
```

---

### 3.1.1. Objetivo e idea principal

Python permite encadenar comparaciones (`0 <= x <= 100`) y combinar condiciones con `and`, `or` y `not`. Las comparaciones encadenadas suelen expresar mejor rangos que repetir la variable. Para casos complejos conviene extraer predicados a funciones con nombres descriptivos en lugar de construir una única línea difícil de leer.

Los operadores `and` y `or` devuelven uno de sus operandos, no necesariamente un `bool`. Ese comportamiento permite idioms útiles, pero no debe abusarse de él cuando oscurece la intención.

### 3.1.2. Ejemplo mínimo

```python
bateria = 72
temperatura = 41.0

if bateria < 20:
    estado = "batería baja"
elif 35 <= temperatura <= 50:
    estado = "temperatura elevada"
else:
    estado = "normal"

print(estado)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 3.1.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [if/else y operadores lógicos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 3.1.4. Código explicativo previsto

`03_01_if_elif_else_y_condiciones_legibles.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **if, elif, else y condiciones legibles** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 3.1.5. Ideas importantes

- **if** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **elif** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **else** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **truthiness** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **comparaciones encadenadas** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Los condicionales expresan decisiones; una condición compleja debe seguir siendo comprensible.

### 3.1.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Anidar demasiados `if` en lugar de retornar pronto o separar funciones. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Repetir comparaciones que pueden encadenarse. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `and/or` como sustituto críptico de un `if`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 3.1.7. Ejercicio propuesto

Clasifica un valor en cinco intervalos sin repetir condiciones innecesarias.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 3.1.8. Mini resumen

Los condicionales expresan decisiones; una condición compleja debe seguir siendo comprensible. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 3.1.9. Conexiones con otros apartados

- [3.2. match/case y pattern matching estructural](#3-2-match-case-y-pattern-matching-estructural): siguiente paso dentro del mismo bloque.
- [if/else y operadores lógicos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="3-2-match-case-y-pattern-matching-estructural"></a>

## 3.2. match/case y pattern matching estructural

> `match` compara patrones y puede desestructurar datos, no es simplemente un `switch` con otra sintaxis.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["3. Control de flujo y decisiones"] --> A["3.2. match/case y pattern matching estructural"]
    A --> C1["match"]
    A --> C2["case"]
    A --> C3["patrones"]
    A --> C4["guards"]
    A --> C5["desestructuración"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-control-de-flujo-y-decisiones" "Ir a 3. Control de flujo y decisiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-2-match-case-y-pattern-matching-estructural" "Ir a 3.2"
```

---

### 3.2.1. Objetivo e idea principal

El pattern matching permite reconocer formas de datos: literales, secuencias, mappings o clases. Un `case _` actúa como patrón comodín y una **guard** añade una condición adicional. Conviene reservar `match` para estructuras donde el patrón aporta claridad; para una asociación simple clave → función, un diccionario puede ser mejor.

Los nombres escritos en patrones tienen reglas específicas: muchos nombres capturan valores en lugar de compararlos como constantes, por lo que es importante estudiar la semántica antes de trasladar mentalmente un `switch` de C++.

### 3.2.2. Ejemplo mínimo

```python
comando = ("mover", 1.5)

match comando:
    case ("mover", distancia) if distancia > 0:
        print(f"Mover {distancia} m")
    case ("parar",):
        print("Parar")
    case _:
        print("Comando desconocido")
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 3.2.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [switch y selección múltiple en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 3.2.4. Código explicativo previsto

`03_02_match_case_y_pattern_matching_estructural.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **match/case y pattern matching estructural** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 3.2.5. Ideas importantes

- **match** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **case** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **patrones** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **guards** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **desestructuración** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `match` compara patrones y puede desestructurar datos, no es simplemente un `switch` con otra sintaxis.

### 3.2.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `match` para cada decisión por moda. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir captura de nombres con comparación de constantes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Olvidar el caso por defecto cuando los datos son externos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 3.2.7. Ejercicio propuesto

Procesa tuplas que representen `("sumar", a, b)`, `("saludar", nombre)` y un caso desconocido.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 3.2.8. Mini resumen

`match` compara patrones y puede desestructurar datos, no es simplemente un `switch` con otra sintaxis. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 3.2.9. Conexiones con otros apartados

- [3.1. if, elif, else y condiciones legibles](#3-1-if-elif-else-y-condiciones-legibles): concepto anterior dentro del mismo bloque.
- [3.3. Bucle for y protocolo de iteración](#3-3-bucle-for-y-protocolo-de-iteracion): siguiente paso dentro del mismo bloque.
- [switch y selección múltiple en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="3-3-bucle-for-y-protocolo-de-iteracion"></a>

## 3.3. Bucle for y protocolo de iteración

> `for` recorre elementos de un iterable; normalmente no se controla manualmente un índice.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["3. Control de flujo y decisiones"] --> A["3.3. Bucle for y protocolo de iteración"]
    A --> C1["for"]
    A --> C2["iterable"]
    A --> C3["iterador"]
    A --> C4["secuencia"]
    A --> C5["recorrido"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-control-de-flujo-y-decisiones" "Ir a 3. Control de flujo y decisiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-3-bucle-for-y-protocolo-de-iteracion" "Ir a 3.3"
```

---

### 3.3.1. Objetivo e idea principal

Un `for elemento in colección` solicita un iterador y consume sus elementos hasta agotarlo. Esta abstracción funciona con listas, tuplas, diccionarios, archivos, generadores y muchos objetos personalizados. Por eso `for` es más general que un bucle indexado clásico.

Si solo interesa cada elemento, hay que iterar directamente. Si también se necesita la posición, `enumerate` expresa esa intención. El protocolo de iteración se estudiará en detalle en el bloque avanzado.

### 3.3.2. Ejemplo mínimo

```python
sensores = ["imu", "lidar", "camara"]

for sensor in sensores:
    print(sensor)

for indice, sensor in enumerate(sensores, start=1):
    print(indice, sensor)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 3.3.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [for clásico y range-based for en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 3.3.4. Código explicativo previsto

`03_03_bucle_for_y_protocolo_de_iteracion.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Bucle for y protocolo de iteración** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 3.3.5. Ideas importantes

- **for** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **iterable** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **iterador** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **secuencia** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **recorrido** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `for` recorre elementos de un iterable; normalmente no se controla manualmente un índice.

### 3.3.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `range(len(lista))` sin necesitar realmente el índice. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Modificar la colección estructuralmente mientras se itera sin analizar el efecto. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Asumir que todo iterable admite indexación. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 3.3.7. Ejercicio propuesto

Recorre una lista de mediciones mostrando posición y valor sin usar `range(len(...))`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 3.3.8. Mini resumen

`for` recorre elementos de un iterable; normalmente no se controla manualmente un índice. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 3.3.9. Conexiones con otros apartados

- [3.2. match/case y pattern matching estructural](#3-2-match-case-y-pattern-matching-estructural): concepto anterior dentro del mismo bloque.
- [3.4. while, break, continue y else de los bucles](#3-4-while-break-continue-y-else-de-los-bucles): siguiente paso dentro del mismo bloque.
- [for clásico y range-based for en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="3-4-while-break-continue-y-else-de-los-bucles"></a>

## 3.4. while, break, continue y else de los bucles

> `while` es apropiado cuando la repetición depende de una condición que cambia durante la ejecución.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["3. Control de flujo y decisiones"] --> A["3.4. while, break, continue y else de los bucles"]
    A --> C1["while"]
    A --> C2["break"]
    A --> C3["continue"]
    A --> C4["else"]
    A --> C5["centinela"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-control-de-flujo-y-decisiones" "Ir a 3. Control de flujo y decisiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-4-while-break-continue-y-else-de-los-bucles" "Ir a 3.4"
```

---

### 3.4.1. Objetivo e idea principal

`break` termina el bucle más cercano; `continue` salta a la siguiente iteración. Python permite además un `else` asociado al bucle, que se ejecuta si este termina **sin** `break`. Este patrón puede expresar búsquedas sin utilizar una bandera auxiliar.

Los bucles infinitos intencionales (`while True`) son válidos cuando existe una condición clara de salida mediante `break`, por ejemplo al procesar entradas hasta recibir un centinela.

### 3.4.2. Ejemplo mínimo

```python
datos = [3, 7, 11, 14]
objetivo = 11

for valor in datos:
    if valor == objetivo:
        print("Encontrado")
        break
else:
    print("No encontrado")
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 3.4.3. Código explicativo previsto

`03_04_while_break_continue_y_else_de_los_bucles.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **while, break, continue y else de los bucles** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 3.4.4. Ideas importantes

- **while** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **break** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **continue** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **else** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **centinela** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `while` es apropiado cuando la repetición depende de una condición que cambia durante la ejecución.

### 3.4.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear un `while` cuya condición nunca cambia accidentalmente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `continue` en exceso hasta hacer difícil seguir el flujo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir el `else` del bucle con el `else` de un `if`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 3.4.6. Ejercicio propuesto

Implementa una búsqueda con `for...else` y compárala con una versión que use una variable booleana.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 3.4.7. Mini resumen

`while` es apropiado cuando la repetición depende de una condición que cambia durante la ejecución. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 3.4.8. Conexiones con otros apartados

- [3.3. Bucle for y protocolo de iteración](#3-3-bucle-for-y-protocolo-de-iteracion): concepto anterior dentro del mismo bloque.
- [3.5. range, enumerate y zip](#3-5-range-enumerate-y-zip): siguiente paso dentro del mismo bloque.

---
<a id="3-5-range-enumerate-y-zip"></a>

## 3.5. range, enumerate y zip

> Estas herramientas cubren la mayoría de los casos donde se necesitan contadores o recorridos sincronizados.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["3. Control de flujo y decisiones"] --> A["3.5. range, enumerate y zip"]
    A --> C1["range"]
    A --> C2["enumerate"]
    A --> C3["zip"]
    A --> C4["strict"]
    A --> C5["iteración paralela"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-control-de-flujo-y-decisiones" "Ir a 3. Control de flujo y decisiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-5-range-enumerate-y-zip" "Ir a 3.5"
```

---

### 3.5.1. Objetivo e idea principal

`range` representa una secuencia aritmética de enteros sin materializar todos los valores como una lista. `enumerate` produce pares índice-elemento. `zip` combina iterables por posiciones y se detiene por defecto al agotarse el más corto; con `strict=True` puede exigir longitudes iguales y detectar errores silenciosos.

Utilizar la herramienta que expresa la intención evita contadores manuales y reduce errores off-by-one.

### 3.5.2. Ejemplo mínimo

```python
nombres = ["A", "B", "C"]
valores = [10, 20, 30]

for i, (nombre, valor) in enumerate(zip(nombres, valores, strict=True)):
    print(i, nombre, valor)

for k in range(0, 10, 2):
    print(k)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 3.5.3. Código explicativo previsto

`03_05_range_enumerate_y_zip.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **range, enumerate y zip** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 3.5.4. Ideas importantes

- **range** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **enumerate** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **zip** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **strict** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **iteración paralela** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Estas herramientas cubren la mayoría de los casos donde se necesitan contadores o recorridos sincronizados.

### 3.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Convertir `range` a lista sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `zip` con longitudes distintas sin darse cuenta. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Mantener un contador manual cuando `enumerate` es suficiente. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 3.5.6. Ejercicio propuesto

Combina tres listas relacionadas con `zip(..., strict=True)` y provoca intencionadamente un error de longitud.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 3.5.7. Mini resumen

Estas herramientas cubren la mayoría de los casos donde se necesitan contadores o recorridos sincronizados. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 3.5.8. Conexiones con otros apartados

- [3.4. while, break, continue y else de los bucles](#3-4-while-break-continue-y-else-de-los-bucles): concepto anterior dentro del mismo bloque.
- [3.6. any, all y patrones Pythonic para reducir bucles](#3-6-any-all-y-patrones-pythonic-para-reducir-bucles): siguiente paso dentro del mismo bloque.

---
<a id="3-6-any-all-y-patrones-pythonic-para-reducir-bucles"></a>

## 3.6. any, all y patrones Pythonic para reducir bucles

> Muchas búsquedas booleanas se expresan mejor con `any` o `all` y una expresión generadora.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["3. Control de flujo y decisiones"] --> A["3.6. any, all y patrones Pythonic para reducir bucles"]
    A --> C1["any"]
    A --> C2["all"]
    A --> C3["generador"]
    A --> C4["predicado"]
    A --> C5["cortocircuito"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-control-de-flujo-y-decisiones" "Ir a 3. Control de flujo y decisiones"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#3-6-any-all-y-patrones-pythonic-para-reducir-bucles" "Ir a 3.6"
```

---

### 3.6.1. Objetivo e idea principal

`any(iterable)` devuelve verdadero cuando encuentra el primer elemento verdadero; `all(iterable)` requiere que todos sean verdaderos. Ambos realizan cortocircuito y combinan muy bien con expresiones generadoras. Esto permite reemplazar ciertos bucles con banderas por una expresión declarativa.

No significa que todo bucle deba comprimirse. Si hace falta registrar, transformar o explicar varios pasos, un bucle explícito puede ser más legible.

### 3.6.2. Ejemplo mínimo

```python
temperaturas = [31.0, 36.2, 42.5, 34.1]

hay_alarma = any(t > 40 for t in temperaturas)
todas_validas = all(-20 <= t <= 85 for t in temperaturas)

print(hay_alarma, todas_validas)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 3.6.3. Código explicativo previsto

`03_06_any_all_y_patrones_pythonic_para_reducir_bucles.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **any, all y patrones Pythonic para reducir bucles** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 3.6.4. Ideas importantes

- **any** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **all** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **generador** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **predicado** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **cortocircuito** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Muchas búsquedas booleanas se expresan mejor con `any` o `all` y una expresión generadora.

### 3.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Convertir una lógica compleja en una expresión ilegible. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Olvidar el comportamiento de `all([])` y `any([])`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Materializar una lista temporal cuando basta un generador. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 3.6.6. Ejercicio propuesto

Reescribe un bucle que busca si existe un número divisible por 7 usando `any`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 3.6.7. Mini resumen

Muchas búsquedas booleanas se expresan mejor con `any` o `all` y una expresión generadora. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 3.6.8. Conexiones con otros apartados

- [3.5. range, enumerate y zip](#3-5-range-enumerate-y-zip): concepto anterior dentro del mismo bloque.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Python-(2) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2))

La siguiente página continúa con **4. Colecciones y estructuras de datos fundamentales**.

> **Siguiente lectura recomendada:** [4.1. Listas: creación, acceso y métodos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2)#4-1-listas-creacion-acceso-y-metodos)

---

[⬆️ Volver al índice de esta página](#indice)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
