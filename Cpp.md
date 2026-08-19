<a id="inicio"></a>

# C++

> Hoja explicativa de la subwiki **Programación** dedicada al lenguaje C++, desde sus fundamentos hasta conceptos de C++ moderno y su aplicación en robótica, ROS 2, visión artificial, cálculo numérico y software de alto rendimiento.

> **Estado de la hoja:** Primera versión estructural y didáctica  
> **Objetivo actual:** establecer una base completa de C++ que pueda ampliarse progresivamente con códigos, imágenes, vídeos, ejercicios y proyectos almacenados en el repositorio `Programacion`.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Programación |
| Hoja | C++ |
| Nivel | Básico → Intermedio → Avanzado |
| Requisitos | Lógica de programación básica recomendada, pero no obligatoria |
| Herramientas | GCC / Clang / MSVC, CMake, GDB / LLDB, Git |
| Lenguaje | C++ |
| Paradigmas | Procedimental, orientación a objetos, programación genérica, programación funcional |
| Aplicaciones | Robótica, ROS 2, visión artificial, simulación, sistemas embebidos, videojuegos, algoritmos, cálculo científico |
| Proyecto relacionado | ROS 2, OpenCV, Gazebo, SLAM, Robot Manipulador |
| Código del repositorio | `cpp/` — pendiente de crear |
| Estado de imágenes | TODO |
| Estado de vídeos | TODO |

---

## 🧭 Antes de leer esta página

No es obligatorio conocer previamente otro lenguaje de programación.

Sin embargo, resultará útil tener presentes conceptos generales como:

- qué es un algoritmo;
- qué es una variable;
- qué significa ejecutar una instrucción;
- operaciones matemáticas básicas;
- lógica booleana;
- manejo básico de una terminal.

C++ será especialmente importante en otras áreas del proyecto porque aparece con frecuencia en:

- ROS 2;
- control de robots;
- SLAM;
- OpenCV;
- procesamiento de sensores;
- simuladores;
- sistemas embebidos;
- aplicaciones donde el rendimiento y el control de recursos son importantes.

---

<a id="indice"></a>

## 📑 Índice general

1. **Introducción a C++ y al proceso de compilación**
   - [1.1. Qué es C++](#1-1-que-es-cpp)
   - [1.2. Primer programa: Hola mundo](#1-2-primer-programa)
   - [1.3. Estructura básica de un programa](#1-3-estructura-programa)
   - [1.4. Compilación, enlazado y ejecución](#1-4-compilacion)
   - [1.5. Archivos de cabecera e `#include`](#1-5-includes)
   - [1.6. Espacios de nombres](#1-6-namespaces)

2. **Fundamentos del lenguaje**
   - [2.1. Variables y tipos de datos](#2-1-variables)
   - [2.2. `const`, `constexpr` y `auto`](#2-2-const-auto)
   - [2.3. Operadores](#2-3-operadores)
   - [2.4. Entrada y salida](#2-4-entrada-salida)
   - [2.5. Conversiones de tipos](#2-5-conversiones)
   - [2.6. Enumeraciones](#2-6-enum)
   - [2.7. `struct`](#2-7-struct)

3. **Control de flujo y funciones**
   - [3.1. Condicionales](#3-1-condicionales)
   - [3.2. Bucles](#3-2-bucles)
   - [3.3. Funciones](#3-3-funciones)
   - [3.4. Paso por valor y referencia](#3-4-parametros)
   - [3.5. Sobrecarga de funciones](#3-5-sobrecarga)
   - [3.6. Ámbito y tiempo de vida](#3-6-ambito)

4. **Memoria, referencias y punteros**
   - [4.1. Direcciones de memoria](#4-1-memoria)
   - [4.2. Referencias](#4-2-referencias)
   - [4.3. Punteros](#4-3-punteros)
   - [4.4. Stack y heap](#4-4-stack-heap)
   - [4.5. Memoria dinámica](#4-5-memoria-dinamica)
   - [4.6. RAII](#4-6-raii)
   - [4.7. Smart pointers](#4-7-smart-pointers)

5. **Contenedores y Standard Library**
   - [5.1. Arrays](#5-1-arrays)
   - [5.2. `std::array`](#5-2-std-array)
   - [5.3. `std::vector`](#5-3-vector)
   - [5.4. `std::string`](#5-4-string)
   - [5.5. Mapas y conjuntos](#5-5-mapas)
   - [5.6. Pilas, colas y `deque`](#5-6-colas)
   - [5.7. Iteradores](#5-7-iteradores)
   - [5.8. Algoritmos de la STL](#5-8-algoritmos)

6. **Programación orientada a objetos**
   - [6.1. Clases y objetos](#6-1-clases)
   - [6.2. Encapsulación](#6-2-encapsulacion)
   - [6.3. Constructores y destructores](#6-3-constructores)
   - [6.4. Herencia](#6-4-herencia)
   - [6.5. Polimorfismo](#6-5-polimorfismo)
   - [6.6. Clases abstractas](#6-6-abstractas)
   - [6.7. Composición frente a herencia](#6-7-composicion)

7. **C++ moderno y programación genérica**
   - [7.1. Templates](#7-1-templates)
   - [7.2. Lambdas](#7-2-lambdas)
   - [7.3. Semántica de copia y movimiento](#7-3-move)
   - [7.4. `std::optional` y `std::variant`](#7-4-optional)
   - [7.5. Deducción de tipos](#7-5-deduccion)
   - [7.6. Principios de C++ moderno](#7-6-cpp-moderno)

8. **Errores, concurrencia y rendimiento**
   - [8.1. Errores de compilación, enlazado y ejecución](#8-1-errores)
   - [8.2. Excepciones](#8-2-excepciones)
   - [8.3. Comportamiento indefinido](#8-3-ub)
   - [8.4. Threads](#8-4-threads)
   - [8.5. Mutex y condiciones de carrera](#8-5-mutex)
   - [8.6. Variables atómicas](#8-6-atomic)
   - [8.7. Rendimiento y optimización](#8-7-rendimiento)

9. **Organización de proyectos C++**
   - [9.1. Separación `.hpp` / `.cpp`](#9-1-hpp-cpp)
   - [9.2. Proyectos con varios archivos](#9-2-varios-archivos)
   - [9.3. CMake](#9-3-cmake)
   - [9.4. Bibliotecas](#9-4-bibliotecas)
   - [9.5. Debugging](#9-5-debugging)
   - [9.6. Testing](#9-6-testing)

10. **C++ aplicado a robótica**
   - [10.1. Por qué se utiliza C++ en robótica](#10-1-robotica)
   - [10.2. C++ y ROS 2](#10-2-ros2)
   - [10.3. C++ y Eigen](#10-3-eigen)
   - [10.4. C++ y OpenCV](#10-4-opencv)
   - [10.5. Diseño de software robótico](#10-5-diseno-robotico)
   - [10.6. Ejemplo conceptual de un robot](#10-6-ejemplo-robot)

11. **Ejercicios, códigos y conexiones**
   - [11.1. Ejercicios progresivos](#11-1-ejercicios)
   - [11.2. Proyecto final](#11-2-proyecto)
   - [11.3. Tabla de códigos](#11-3-codigos)
   - [11.4. Errores frecuentes](#11-4-errores)
   - [11.5. Resumen rápido](#11-5-resumen)
   - [11.6. Conexiones con otras hojas](#11-6-conexiones)

---

<a id="mapa-general"></a>

## 🧠 Mapa general de la hoja

```mermaid
flowchart LR
    CPP([C++])

    A["1. Introducción<br/>y compilación"]
    B["2. Fundamentos<br/>del lenguaje"]
    C["3. Control de flujo<br/>y funciones"]
    D["4. Memoria,<br/>referencias y punteros"]
    E["5. Contenedores<br/>y STL"]
    F["6. Programación<br/>orientada a objetos"]
    G["7. C++ moderno<br/>y templates"]
    H["8. Errores, concurrencia<br/>y rendimiento"]
    I["9. Organización<br/>de proyectos"]
    J["10. C++ aplicado<br/>a robótica"]
    K["11. Ejercicios,<br/>códigos y conexiones"]

    CPP --> A
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K

    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#1-introduccion-a-c-y-al-proceso-de-compilacion"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#2-fundamentos-del-lenguaje"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#3-control-de-flujo-y-funciones"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#4-memoria-referencias-y-punteros"
    click E "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#5-contenedores-y-standard-library"
    click F "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#6-programacion-orientada-a-objetos"
    click G "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#7-c-moderno-y-programacion-generica"
    click H "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#8-errores-concurrencia-y-rendimiento"
    click I "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#9-organizacion-de-proyectos-c"
    click J "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#10-c-aplicado-a-robotica"
    click K "https://github.com/IvanCS-Chenfu/Programacion/wiki/C%2B%2B#11-ejercicios-codigos-y-conexiones"
```

La hoja sigue una progresión intencionada:

```text
Sintaxis
   ↓
Control del programa
   ↓
Memoria
   ↓
Estructuras de datos
   ↓
Diseño de software
   ↓
C++ moderno
   ↓
Proyectos reales
   ↓
Robótica
```

---

# 1. Introducción a C++ y al proceso de compilación

## Bibliografía y enlaces de interés

- ISO C++ / Standard C++ Foundation.
- C++ Core Guidelines.
- Bjarne Stroustrup — *A Tour of C++*.
- Documentación de GCC y Clang.

---

<a id="1-1-que-es-cpp"></a>

## 1.1. Qué es C++

C++ es un lenguaje de programación compilado y de propósito general.

Permite trabajar a varios niveles de abstracción.

Podemos escribir algo relativamente sencillo:

```cpp
int suma(int a, int b)
{
    return a + b;
}
```

pero también controlar de forma precisa:

- memoria;
- recursos;
- representación de datos;
- concurrencia;
- objetos;
- hardware;
- rendimiento.

Esta combinación hace que C++ aparezca frecuentemente en aplicaciones donde necesitamos simultáneamente:

```text
Abstracción + Rendimiento + Control
```

En robótica esto es especialmente interesante porque un mismo programa puede tener que:

- recibir datos de sensores;
- procesar imágenes;
- calcular trayectorias;
- controlar actuadores;
- intercambiar mensajes mediante ROS 2;
- realizar operaciones matriciales;
- cumplir restricciones temporales.

---

<a id="1-2-primer-programa"></a>

## 1.2. Primer programa: Hola mundo

El programa C++ más sencillo suele ser:

```cpp
#include <iostream>

int main()
{
    std::cout << "Hola mundo\n";
    return 0;
}
```

Podemos distinguir cuatro elementos importantes.

### `#include <iostream>`

Incluye las declaraciones necesarias para utilizar las herramientas estándar de entrada y salida.

### `int main()`

`main()` es el punto de entrada del programa.

La ejecución comienza aquí.

### `std::cout`

Representa el flujo estándar de salida.

```cpp
std::cout << "Hola mundo\n";
```

envía texto hacia la terminal.

### `return 0`

Indica que el programa ha finalizado correctamente.

---

### Código previsto

```text
cpp/
└── 01_introduccion/
    └── 01_hola_mundo.cpp
```

---

<a id="1-3-estructura-programa"></a>

## 1.3. Estructura básica de un programa

Un programa real puede contener:

```text
Programa C++
│
├── Directivas del preprocesador
├── Includes
├── Namespaces
├── Constantes
├── Tipos
├── Clases
├── Funciones
└── main()
```

Ejemplo:

```cpp
#include <iostream>

double calcular_area(double ancho, double alto)
{
    return ancho * alto;
}

int main()
{
    double area = calcular_area(3.0, 4.0);

    std::cout << "Área: " << area << '\n';

    return 0;
}
```

Aquí `main()` no realiza directamente todo el trabajo.

Delega el cálculo en:

```cpp
calcular_area()
```

Este principio será fundamental a medida que los programas aumenten de tamaño.

---

<a id="1-4-compilacion"></a>

## 1.4. Compilación, enlazado y ejecución

Una diferencia importante respecto a lenguajes interpretados es que normalmente no ejecutamos directamente el archivo `.cpp`.

Un flujo simplificado es:

```mermaid
flowchart LR
    A["Código fuente<br/>programa.cpp"]
    B["Preprocesador"]
    C["Compilador"]
    D["Código objeto"]
    E["Linker"]
    F["Ejecutable"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

Con GCC:

```bash
g++ programa.cpp -o programa
```

y posteriormente:

```bash
./programa
```

Una opción recomendable durante el aprendizaje es activar advertencias:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic programa.cpp -o programa
```

Las advertencias del compilador permiten detectar muchos errores antes incluso de ejecutar el programa.

---

<a id="1-5-includes"></a>

## 1.5. Archivos de cabecera e `#include`

C++ dispone de una biblioteca estándar extensa.

Por ejemplo:

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <algorithm>
```

Cada cabecera proporciona determinadas herramientas.

| Cabecera | Algunos elementos |
|---|---|
| `<iostream>` | `std::cout`, `std::cin` |
| `<vector>` | `std::vector` |
| `<string>` | `std::string` |
| `<array>` | `std::array` |
| `<memory>` | smart pointers |
| `<algorithm>` | algoritmos |
| `<thread>` | threads |
| `<mutex>` | exclusión mutua |

No es recomendable añadir cabeceras sin necesidad.

---

<a id="1-6-namespaces"></a>

## 1.6. Espacios de nombres

La biblioteca estándar utiliza el namespace:

```cpp
std
```

Por eso escribimos:

```cpp
std::cout
std::vector
std::string
```

Un namespace evita colisiones entre nombres.

Podemos crear uno propio:

```cpp
namespace robot
{
    double velocidad_maxima = 2.0;
}
```

y acceder mediante:

```cpp
robot::velocidad_maxima
```

En ejemplos muy pequeños podemos encontrar:

```cpp
using namespace std;
```

pero en proyectos grandes resulta generalmente preferible indicar explícitamente:

```cpp
std::
```

porque hace más claro de dónde procede cada símbolo y reduce posibles conflictos.

---

# 2. Fundamentos del lenguaje

## Bibliografía y enlaces de interés

- C++ Core Guidelines.
- Bjarne Stroustrup — *Programming: Principles and Practice Using C++*.
- Documentación de la biblioteca estándar de C++.

---

<a id="2-1-variables"></a>

## 2.1. Variables y tipos de datos

Una variable almacena un valor.

```cpp
int edad = 25;
double velocidad = 1.5;
bool obstaculo = false;
char letra = 'A';
```

Algunos tipos fundamentales son:

| Tipo | Ejemplo | Uso habitual |
|---|---|---|
| `bool` | `true` | valores lógicos |
| `char` | `'A'` | caracteres |
| `int` | `42` | enteros |
| `float` | `1.5f` | reales |
| `double` | `1.5` | reales con mayor precisión habitual |
| `std::string` | `"Robot"` | texto |

Ejemplo robótico:

```cpp
double posicion_x = 1.2;
double posicion_y = -0.5;
double velocidad = 0.8;
bool emergencia = false;
```

---

<a id="2-2-const-auto"></a>

## 2.2. `const`, `constexpr` y `auto`

### `const`

Indica que un valor no debería modificarse después de inicializarlo.

```cpp
const double radio_rueda = 0.05;
```

Intentar posteriormente:

```cpp
radio_rueda = 0.10;
```

produciría un error.

### `constexpr`

Permite expresar valores que pueden conocerse en tiempo de compilación.

```cpp
constexpr double PI = 3.141592653589793;
```

### `auto`

Permite que el compilador deduzca el tipo.

```cpp
auto velocidad = 1.5;
auto numero_motores = 4;
```

No significa que C++ haya dejado de tener tipos.

El tipo sigue existiendo; simplemente es deducido por el compilador.

---

<a id="2-3-operadores"></a>

## 2.3. Operadores

### Aritméticos

```cpp
+  -  *  /  %
```

### Comparación

```cpp
==  !=  <  >  <=  >=
```

### Lógicos

```cpp
&&  ||  !
```

Ejemplo:

```cpp
if (distancia < 0.5 && velocidad > 0.0)
{
    std::cout << "Obstáculo cercano\n";
}
```

---

<a id="2-4-entrada-salida"></a>

## 2.4. Entrada y salida

Salida:

```cpp
std::cout << "Velocidad: " << velocidad << '\n';
```

Entrada:

```cpp
double velocidad;

std::cout << "Introduce velocidad: ";
std::cin >> velocidad;
```

Ejemplo completo:

```cpp
#include <iostream>

int main()
{
    double distancia;

    std::cout << "Distancia al obstáculo: ";
    std::cin >> distancia;

    if (distancia < 0.5)
    {
        std::cout << "Detener robot\n";
    }

    return 0;
}
```

---

<a id="2-5-conversiones"></a>

## 2.5. Conversiones de tipos

Algunas conversiones son implícitas:

```cpp
int numero = 10;
double valor = numero;
```

Otras deberían escribirse explícitamente.

```cpp
double distancia = 3.75;

int distancia_entera =
    static_cast<int>(distancia);
```

C++ proporciona distintas conversiones explícitas.

Una de las más utilizadas y fáciles de reconocer es:

```cpp
static_cast<T>()
```

Evitar conversiones innecesarias ayuda a reducir errores.

---

<a id="2-6-enum"></a>

## 2.6. Enumeraciones

Una enumeración permite representar un conjunto limitado de estados.

```cpp
enum class EstadoRobot
{
    Detenido,
    Moviendose,
    Error
};
```

Podemos usarla:

```cpp
EstadoRobot estado = EstadoRobot::Detenido;
```

Esto resulta mucho más descriptivo que utilizar números arbitrarios como:

```cpp
int estado = 0;
```

---

<a id="2-7-struct"></a>

## 2.7. `struct`

Una estructura agrupa datos relacionados.

```cpp
struct Pose2D
{
    double x;
    double y;
    double theta;
};
```

Podemos crear:

```cpp
Pose2D pose{1.0, 2.0, 0.5};

std::cout << pose.x << '\n';
```

Este ejemplo ya resulta muy cercano a problemas reales de robótica.

Una pose 2D puede representarse mediante:

\[
\mathbf{x}
=
\begin{bmatrix}
x \\
y \\
\theta
\end{bmatrix}
\]

y en C++ podemos agrupar esos tres valores mediante una estructura.

---

# 3. Control de flujo y funciones

## Bibliografía y enlaces de interés

- C++ Core Guidelines.
- Documentación del lenguaje C++.
- Bjarne Stroustrup — *A Tour of C++*.

---

<a id="3-1-condicionales"></a>

## 3.1. Condicionales

### `if`

```cpp
if (distancia < 0.3)
{
    detener();
}
else
{
    avanzar();
}
```

También podemos utilizar:

```cpp
if (...)
{
}
else if (...)
{
}
else
{
}
```

### `switch`

Es útil cuando una variable puede encontrarse en varios estados discretos.

```cpp
switch (modo)
{
    case 0:
        std::cout << "Manual\n";
        break;

    case 1:
        std::cout << "Automático\n";
        break;

    default:
        std::cout << "Modo desconocido\n";
        break;
}
```

---

<a id="3-2-bucles"></a>

## 3.2. Bucles

### `for`

```cpp
for (int i = 0; i < 10; ++i)
{
    std::cout << i << '\n';
}
```

### `while`

```cpp
while (robot_activo)
{
    actualizar_sensores();
}
```

### Range-based `for`

```cpp
std::vector<double> medidas{1.2, 1.5, 0.8};

for (double medida : medidas)
{
    std::cout << medida << '\n';
}
```

---

<a id="3-3-funciones"></a>

## 3.3. Funciones

Las funciones permiten dividir un problema en operaciones más pequeñas.

```cpp
double calcular_velocidad(
    double distancia,
    double tiempo)
{
    return distancia / tiempo;
}
```

Uso:

```cpp
double v = calcular_velocidad(10.0, 2.0);
```

Una función tiene:

```text
Tipo de retorno
      ↓
double calcular_velocidad(double distancia, double tiempo)
        ↑                    ↑
      Nombre              Parámetros
```

Una función que no devuelve ningún valor utiliza:

```cpp
void
```

Ejemplo:

```cpp
void detener_robot()
{
    std::cout << "Robot detenido\n";
}
```

---

<a id="3-4-parametros"></a>

## 3.4. Paso por valor y referencia

### Por valor

```cpp
void incrementar(int numero)
{
    numero++;
}
```

La función recibe una copia.

### Por referencia

```cpp
void incrementar(int& numero)
{
    numero++;
}
```

Ahora se modifica el objeto original.

### Referencia constante

Para objetos grandes que solo queremos leer es habitual utilizar:

```cpp
void mostrar_pose(const Pose2D& pose)
{
    std::cout << pose.x << '\n';
}
```

Esto expresa dos ideas:

```text
&       → no necesitamos copiar el objeto
const   → la función no debe modificarlo
```

---

<a id="3-5-sobrecarga"></a>

## 3.5. Sobrecarga de funciones

C++ permite utilizar el mismo nombre para funciones con parámetros diferentes.

```cpp
int suma(int a, int b)
{
    return a + b;
}

double suma(double a, double b)
{
    return a + b;
}
```

El compilador seleccionará la función adecuada según los argumentos.

---

<a id="3-6-ambito"></a>

## 3.6. Ámbito y tiempo de vida

Una variable definida dentro de un bloque solo está disponible dentro de ese ámbito.

```cpp
if (true)
{
    int valor = 10;
}

// valor ya no es accesible aquí
```

Este concepto será fundamental para comprender posteriormente:

- destrucción automática de objetos;
- RAII;
- gestión de recursos;
- referencias;
- punteros.

---

# 4. Memoria, referencias y punteros

## Bibliografía y enlaces de interés

- C++ Core Guidelines — Resource Management.
- Scott Meyers — *Effective Modern C++*.
- Bjarne Stroustrup — *A Tour of C++*.

---

<a id="4-1-memoria"></a>

## 4.1. Direcciones de memoria

Cuando creamos:

```cpp
int numero = 42;
```

el valor debe almacenarse en algún lugar de memoria.

Podemos obtener su dirección:

```cpp
std::cout << &numero << '\n';
```

Conceptualmente:

```text
Memoria

Dirección        Contenido
0x1000           42
                 ↑
               numero
```

Comprender esta separación entre:

```text
valor
```

y:

```text
dirección donde está el valor
```

es esencial para entender los punteros.

---

<a id="4-2-referencias"></a>

## 4.2. Referencias

Una referencia actúa como otro nombre para un objeto existente.

```cpp
int velocidad = 10;

int& referencia = velocidad;

referencia = 20;
```

Ahora:

```cpp
velocidad == 20
```

Podemos imaginar:

```text
velocidad ─┐
           ├──> mismo objeto
referencia ┘
```

---

<a id="4-3-punteros"></a>

## 4.3. Punteros

Un puntero almacena una dirección de memoria.

```cpp
int numero = 42;

int* ptr = &numero;
```

Representación conceptual:

```text
ptr
 │
 │ contiene dirección
 ▼
numero
42
```

Para acceder al valor apuntado:

```cpp
std::cout << *ptr << '\n';
```

El operador:

```cpp
*
```

permite desreferenciar el puntero.

Un puntero también puede no apuntar a ningún objeto:

```cpp
int* ptr = nullptr;
```

Antes de desreferenciar un puntero debemos asegurarnos de que apunta a un objeto válido.

---

<a id="4-4-stack-heap"></a>

## 4.4. Stack y heap

De forma simplificada, durante el aprendizaje podemos distinguir dos zonas conceptuales.

### Stack

Los objetos locales suelen tener duración automática.

```cpp
void funcion()
{
    int numero = 10;
}
```

Al finalizar la función, `numero` deja de existir.

### Heap

Permite reservar memoria dinámicamente.

Tradicionalmente:

```cpp
int* numero = new int(10);
```

y posteriormente:

```cpp
delete numero;
```

Sin embargo, en C++ moderno normalmente intentaremos evitar gestionar manualmente `new` y `delete` siempre que exista una alternativa adecuada.

---

<a id="4-5-memoria-dinamica"></a>

## 4.5. Memoria dinámica

El manejo manual de memoria introduce varios riesgos.

### Memory leak

Reservamos memoria:

```cpp
int* ptr = new int(5);
```

pero olvidamos:

```cpp
delete ptr;
```

### Dangling pointer

El puntero continúa almacenando una dirección cuyo objeto ya no existe.

### Double delete

Intentamos liberar dos veces el mismo recurso.

Estos problemas explican por qué uno de los conceptos más importantes de C++ moderno es:

> asociar la vida de un recurso a la vida de un objeto.

Esto nos lleva a RAII.

---

<a id="4-6-raii"></a>

## 4.6. RAII

RAII significa:

```text
Resource Acquisition Is Initialization
```

La idea esencial es que un recurso pertenece a un objeto.

Cuando el objeto se construye, adquiere el recurso.

Cuando el objeto se destruye, libera el recurso.

```mermaid
flowchart LR
    A["Constructor"]
    B["Objeto vivo"]
    C["Uso del recurso"]
    D["Destructor"]
    E["Recurso liberado"]

    A --> B
    B --> C
    C --> D
    D --> E
```

Esta filosofía no se aplica únicamente a memoria.

También puede utilizarse para:

- archivos;
- sockets;
- mutex;
- conexiones;
- dispositivos;
- recursos gráficos.

RAII es una de las ideas centrales para comprender correctamente C++.

---

<a id="4-7-smart-pointers"></a>

## 4.7. Smart pointers

C++ dispone de objetos que representan propiedad sobre memoria dinámica.

### `std::unique_ptr`

Representa propiedad exclusiva.

```cpp
#include <memory>

auto robot = std::make_unique<Robot>();
```

Existe un único propietario principal del objeto.

### `std::shared_ptr`

Permite compartir la propiedad.

```cpp
auto sensor = std::make_shared<Sensor>();
```

El recurso se mantiene mientras existan propietarios.

### `std::weak_ptr`

Permite observar un objeto gestionado mediante `shared_ptr` sin convertirse en propietario.

Regla conceptual:

```text
¿Puede existir un único propietario?
        │
       Sí
        ▼
unique_ptr

¿Necesitamos realmente propiedad compartida?
        │
       Sí
        ▼
shared_ptr
```

No deberíamos utilizar `shared_ptr` simplemente porque parezca más cómodo.

La propiedad de los objetos debería ser explícita.

---

# 5. Contenedores y Standard Library

## Bibliografía y enlaces de interés

- Documentación de la C++ Standard Library.
- C++ Core Guidelines.
- Bjarne Stroustrup — *A Tour of C++*.

---

<a id="5-1-arrays"></a>

## 5.1. Arrays

Un array clásico contiene un número fijo de elementos del mismo tipo.

```cpp
double sensores[3] = {1.0, 1.5, 2.0};
```

Accedemos mediante índices:

```cpp
sensores[0]
sensores[1]
sensores[2]
```

Los índices comienzan en:

```text
0
```

---

<a id="5-2-std-array"></a>

## 5.2. `std::array`

Para arrays de tamaño fijo podemos utilizar:

```cpp
#include <array>

std::array<double, 3> sensores{
    1.0,
    1.5,
    2.0
};
```

Tiene tamaño fijo, pero se integra mejor con otras herramientas de la biblioteca estándar.

---

<a id="5-3-vector"></a>

## 5.3. `std::vector`

`std::vector` es uno de los contenedores más importantes de C++.

```cpp
#include <vector>

std::vector<double> distancias{
    1.2,
    0.8,
    2.4
};
```

Podemos añadir elementos:

```cpp
distancias.push_back(1.5);
```

Consultar el tamaño:

```cpp
distancias.size();
```

Recorrerlo:

```cpp
for (double distancia : distancias)
{
    std::cout << distancia << '\n';
}
```

En robótica puede utilizarse para representar:

- mediciones;
- puntos;
- trayectorias;
- detecciones;
- landmarks;
- comandos.

---

<a id="5-4-string"></a>

## 5.4. `std::string`

Para manejar texto normalmente utilizaremos:

```cpp
std::string
```

Ejemplo:

```cpp
std::string nombre = "robot_01";
```

Concatenación:

```cpp
std::string mensaje =
    "Robot: " + nombre;
```

---

<a id="5-5-mapas"></a>

## 5.5. Mapas y conjuntos

### `std::map`

Relaciona una clave con un valor.

```cpp
std::map<std::string, double> sensores;

sensores["frontal"] = 0.8;
sensores["izquierdo"] = 1.4;
```

Conceptualmente:

| Clave | Valor |
|---|---:|
| frontal | 0.8 |
| izquierdo | 1.4 |

### `std::unordered_map`

Ofrece otra implementación basada habitualmente en hashing.

### `std::set`

Representa un conjunto de elementos únicos.

```cpp
std::set<int> ids;
```

---

<a id="5-6-colas"></a>

## 5.6. Pilas, colas y `deque`

C++ proporciona estructuras útiles para distintos algoritmos.

### Pila

```cpp
std::stack<int>
```

Principio:

```text
LIFO
Last In, First Out
```

### Cola

```cpp
std::queue<int>
```

Principio:

```text
FIFO
First In, First Out
```

Estas estructuras aparecerán también en algoritmos como:

- DFS;
- BFS;
- planificación;
- procesamiento de tareas.

---

<a id="5-7-iteradores"></a>

## 5.7. Iteradores

Los iteradores permiten recorrer contenedores de una forma común.

```cpp
for (
    auto it = valores.begin();
    it != valores.end();
    ++it)
{
    std::cout << *it << '\n';
}
```

Aunque muchas veces utilizaremos un range-based `for`, comprender los iteradores es importante porque gran parte de la biblioteca estándar está diseñada alrededor de ellos.

---

<a id="5-8-algoritmos"></a>

## 5.8. Algoritmos de la STL

En vez de programar manualmente operaciones comunes, podemos utilizar algoritmos existentes.

Ejemplo:

```cpp
#include <algorithm>

std::sort(
    valores.begin(),
    valores.end()
);
```

Buscar:

```cpp
auto it = std::find(
    valores.begin(),
    valores.end(),
    objetivo
);
```

Aplicar una operación:

```cpp
std::for_each(
    valores.begin(),
    valores.end(),
    [](double x)
    {
        std::cout << x << '\n';
    }
);
```

Una regla útil es:

> Antes de escribir manualmente un algoritmo genérico, comprobar si la biblioteca estándar ya proporciona una solución adecuada.

---

# 6. Programación orientada a objetos

## Bibliografía y enlaces de interés

- Bjarne Stroustrup — *A Tour of C++*.
- C++ Core Guidelines.
- Scott Meyers — *Effective C++*.

---

<a id="6-1-clases"></a>

## 6.1. Clases y objetos

Una clase permite agrupar:

```text
Estado + Comportamiento
```

Ejemplo:

```cpp
class Robot
{
public:
    void avanzar(double velocidad)
    {
        velocidad_ = velocidad;
    }

    double velocidad() const
    {
        return velocidad_;
    }

private:
    double velocidad_ = 0.0;
};
```

Podemos crear un objeto:

```cpp
Robot robot;

robot.avanzar(1.5);
```

---

<a id="6-2-encapsulacion"></a>

## 6.2. Encapsulación

Una clase puede controlar qué elementos son accesibles desde fuera.

```cpp
public:
```

Elementos accesibles desde el exterior.

```cpp
private:
```

Detalles internos de implementación.

Ejemplo:

```cpp
class Motor
{
public:
    void establecer_velocidad(double velocidad)
    {
        if (velocidad > velocidad_maxima_)
        {
            velocidad = velocidad_maxima_;
        }

        velocidad_ = velocidad;
    }

private:
    double velocidad_ = 0.0;
    double velocidad_maxima_ = 10.0;
};
```

El usuario de la clase no modifica directamente:

```cpp
velocidad_
```

sino que utiliza una operación controlada.

---

<a id="6-3-constructores"></a>

## 6.3. Constructores y destructores

Un constructor inicializa un objeto.

```cpp
class Robot
{
public:
    Robot(std::string nombre)
        : nombre_(std::move(nombre))
    {
    }

private:
    std::string nombre_;
};
```

Uso:

```cpp
Robot robot("TurtleBot");
```

El destructor se ejecuta cuando termina la vida del objeto.

```cpp
~Robot()
{
}
```

Esta relación entre vida del objeto y liberación de recursos conecta directamente con RAII.

---

<a id="6-4-herencia"></a>

## 6.4. Herencia

La herencia permite expresar una relación del tipo:

```text
A es un B
```

Ejemplo:

```cpp
class Sensor
{
public:
    void activar()
    {
    }
};

class Lidar : public Sensor
{
};
```

Podemos interpretar:

```text
Lidar ES un Sensor
```

---

<a id="6-5-polimorfismo"></a>

## 6.5. Polimorfismo

Podemos definir comportamiento virtual.

```cpp
class Sensor
{
public:
    virtual double leer() const = 0;

    virtual ~Sensor() = default;
};
```

Después:

```cpp
class Lidar : public Sensor
{
public:
    double leer() const override
    {
        return 2.4;
    }
};
```

y:

```cpp
class Ultrasonido : public Sensor
{
public:
    double leer() const override
    {
        return 0.8;
    }
};
```

Ambas clases pueden tratarse conceptualmente como:

```text
Sensor
```

aunque implementen el comportamiento de forma distinta.

---

<a id="6-6-abstractas"></a>

## 6.6. Clases abstractas

Una función virtual pura se escribe:

```cpp
virtual double leer() const = 0;
```

Una clase que contiene funciones virtuales puras puede utilizarse como interfaz.

Ejemplo conceptual:

```text
Sensor
├── Lidar
├── Cámara
├── Ultrasonido
└── Sensor infrarrojo
```

El resto del programa puede depender de la abstracción:

```text
Sensor
```

en lugar de depender directamente de todos los sensores concretos.

---

<a id="6-7-composicion"></a>

## 6.7. Composición frente a herencia

No todas las relaciones deberían implementarse mediante herencia.

Un robot:

```text
TIENE motores
TIENE sensores
TIENE batería
TIENE controlador
```

Por tanto, una representación natural podría ser:

```cpp
class Robot
{
private:
    Motor motor_izquierdo_;
    Motor motor_derecho_;
    Lidar lidar_;
    Bateria bateria_;
};
```

Esto es composición.

Comparación conceptual:

```text
Herencia:
Lidar ES un Sensor

Composición:
Robot TIENE un Lidar
```

Diseñar correctamente estas relaciones es una parte fundamental de la arquitectura del software.

---

# 7. C++ moderno y programación genérica

## Bibliografía y enlaces de interés

- Scott Meyers — *Effective Modern C++*.
- C++ Core Guidelines.
- Bjarne Stroustrup — *A Tour of C++*.

---

<a id="7-1-templates"></a>

## 7.1. Templates

Los templates permiten escribir código genérico.

```cpp
template<typename T>
T suma(T a, T b)
{
    return a + b;
}
```

Ahora puede utilizarse con distintos tipos:

```cpp
suma(2, 3);
suma(2.5, 3.1);
```

La STL hace un uso intensivo de programación genérica.

Por ejemplo:

```cpp
std::vector<int>
std::vector<double>
std::vector<Pose2D>
```

son instancias del mismo contenedor genérico con distintos tipos.

---

<a id="7-2-lambdas"></a>

## 7.2. Lambdas

Una lambda permite crear una función directamente en el lugar donde la necesitamos.

```cpp
auto cuadrado = [](double x)
{
    return x * x;
};
```

Uso:

```cpp
double resultado = cuadrado(3.0);
```

Las lambdas aparecen con frecuencia junto a:

- algoritmos de STL;
- callbacks;
- procesamiento de eventos;
- ROS 2;
- programación concurrente.

Ejemplo:

```cpp
std::sort(
    puntos.begin(),
    puntos.end(),
    [](const Punto& a, const Punto& b)
    {
        return a.x < b.x;
    }
);
```

---

<a id="7-3-move"></a>

## 7.3. Semántica de copia y movimiento

Supongamos un objeto grande.

Copiarlo puede implicar duplicar muchos recursos.

C++ permite distinguir conceptualmente entre:

```text
Copiar
```

y:

```text
Transferir recursos
```

La transferencia se relaciona con la semántica de movimiento.

```cpp
std::vector<int> a{1, 2, 3};

std::vector<int> b = std::move(a);
```

La idea no debería interpretarse simplemente como "hacer el programa más rápido".

Está relacionada con la transferencia de recursos y con el estado válido de los objetos después de la operación.

Este tema resulta especialmente importante al diseñar:

- clases;
- contenedores;
- objetos propietarios de recursos.

---

<a id="7-4-optional"></a>

## 7.4. `std::optional` y `std::variant`

### `std::optional`

Representa un valor que puede existir o no.

```cpp
std::optional<double> buscar_distancia();
```

Puede expresar mucho mejor una ausencia de resultado que utilizar un número artificial como:

```cpp
-9999
```

### `std::variant`

Permite representar uno entre varios tipos posibles.

```cpp
std::variant<int, double, std::string>
```

Ambos permiten expresar situaciones del programa de forma más explícita mediante el sistema de tipos.

---

<a id="7-5-deduccion"></a>

## 7.5. Deducción de tipos

`auto` resulta especialmente útil cuando el tipo completo sería innecesariamente largo.

```cpp
auto it = valores.begin();
```

También resulta natural con objetos creados mediante factories:

```cpp
auto robot = std::make_unique<Robot>();
```

Sin embargo:

> utilizar `auto` no debería hacer que el código resulte más difícil de comprender.

El objetivo es reducir ruido, no ocultar información importante.

---

<a id="7-6-cpp-moderno"></a>

## 7.6. Principios de C++ moderno

Algunas ideas que aparecerán repetidamente son:

- preferir objetos con vida automática;
- evitar `new` y `delete` manuales cuando no sean necesarios;
- utilizar RAII;
- expresar propiedad explícitamente;
- utilizar contenedores estándar;
- utilizar algoritmos estándar;
- usar `const` siempre que exprese correctamente la intención;
- minimizar estados globales;
- evitar punteros sin una semántica clara;
- dejar que los tipos representen la intención del programa.

Una evolución conceptual sería:

```text
C++ inicial
    ↓
"¿Cómo hago que funcione?"

C++ intermedio
    ↓
"¿Cómo organizo el programa?"

C++ moderno
    ↓
"¿Cómo expreso claramente propiedad,
vida, tipos y responsabilidades?"
```

---

# 8. Errores, concurrencia y rendimiento

## Bibliografía y enlaces de interés

- C++ Core Guidelines.
- Documentación de sanitizers de GCC/Clang.
- Documentación estándar de concurrencia de C++.

---

<a id="8-1-errores"></a>

## 8.1. Errores de compilación, enlazado y ejecución

Es útil distinguir varios tipos.

### Error de compilación

```cpp
int numero = "hola";
```

El compilador detecta que los tipos no son compatibles.

### Error de linker

Puede ocurrir si declaramos una función:

```cpp
void mover_robot();
```

la utilizamos, pero nunca proporcionamos su definición.

### Error de ejecución

El programa compila correctamente, pero falla durante su ejecución.

### Error lógico

El programa funciona aparentemente con normalidad, pero produce un resultado incorrecto.

Este último puede ser especialmente difícil de detectar.

---

<a id="8-2-excepciones"></a>

## 8.2. Excepciones

Las excepciones permiten representar determinados errores.

```cpp
throw std::runtime_error(
    "No se pudo abrir el sensor"
);
```

Podemos capturar:

```cpp
try
{
    iniciar_sensor();
}
catch (const std::exception& e)
{
    std::cerr << e.what() << '\n';
}
```

Las excepciones no sustituyen a todas las estrategias de gestión de errores.

La estrategia adecuada depende del contexto del programa y de los requisitos del sistema.

---

<a id="8-3-ub"></a>

## 8.3. Comportamiento indefinido

Uno de los conceptos más importantes de C++ es el comportamiento indefinido.

Ejemplo:

```cpp
int* ptr = nullptr;

std::cout << *ptr;
```

Estamos intentando acceder mediante un puntero que no apunta a un objeto válido.

Otros problemas habituales incluyen:

- accesos fuera de los límites de un array;
- utilizar objetos después de destruirlos;
- ciertas condiciones de carrera;
- utilizar valores no inicializados en determinados contextos.

Por ello es importante combinar:

```text
Diseño correcto
+
Warnings
+
Debugging
+
Sanitizers
+
Tests
```

---

<a id="8-4-threads"></a>

## 8.4. Threads

Un programa puede ejecutar diferentes tareas concurrentemente.

```cpp
#include <thread>

void leer_sensor()
{
}

int main()
{
    std::thread hilo(leer_sensor);

    hilo.join();
}
```

En robótica podríamos tener conceptualmente:

```text
Thread 1 → adquisición de sensor
Thread 2 → procesamiento
Thread 3 → comunicación
Thread 4 → interfaz
```

Sin embargo, añadir threads también introduce nuevos problemas de sincronización.

---

<a id="8-5-mutex"></a>

## 8.5. Mutex y condiciones de carrera

Supongamos que dos threads modifican el mismo dato simultáneamente.

```text
Thread A ─┐
          ├──> variable compartida
Thread B ─┘
```

Puede aparecer una condición de carrera.

Un mutex permite proteger una región.

```cpp
std::mutex mutex;

{
    std::lock_guard<std::mutex> lock(mutex);

    // recurso protegido
}
```

Aquí vuelve a aparecer RAII.

`lock_guard` bloquea el mutex al construirse y lo libera automáticamente cuando termina su vida.

---

<a id="8-6-atomic"></a>

## 8.6. Variables atómicas

Para determinadas operaciones simples puede utilizarse:

```cpp
std::atomic<bool> activo{true};
```

Una variable atómica permite ciertas operaciones concurrentes sin utilizar un mutex convencional.

Esto no significa que:

```text
atomic = solución universal a concurrencia
```

La concurrencia requiere comprender cuidadosamente:

- quién comparte los datos;
- quién los modifica;
- qué operaciones deben sincronizarse;
- qué garantías temporales necesitamos.

---

<a id="8-7-rendimiento"></a>

## 8.7. Rendimiento y optimización

C++ permite escribir software de alto rendimiento, pero optimizar demasiado pronto puede complicar innecesariamente el código.

Un proceso más razonable es:

```mermaid
flowchart LR
    A["Código correcto"]
    B["Medir"]
    C["Encontrar cuello de botella"]
    D["Optimizar"]
    E["Volver a medir"]

    A --> B
    B --> C
    C --> D
    D --> E
```

Aspectos que pueden influir:

- algoritmos;
- estructuras de datos;
- número de asignaciones;
- copias;
- acceso a memoria;
- caché;
- paralelismo;
- optimizaciones del compilador.

En muchos casos seleccionar un algoritmo adecuado produce una mejora mucho mayor que una microoptimización del código.

---

# 9. Organización de proyectos C++

## Bibliografía y enlaces de interés

- Documentación oficial de CMake.
- C++ Core Guidelines.
- Documentación de GCC / Clang.
- Documentación de GDB / LLDB.

---

<a id="9-1-hpp-cpp"></a>

## 9.1. Separación `.hpp` / `.cpp`

Un proyecto puede separar declaraciones e implementaciones.

### `robot.hpp`

```cpp
#pragma once

class Robot
{
public:
    void avanzar(double velocidad);

private:
    double velocidad_ = 0.0;
};
```

### `robot.cpp`

```cpp
#include "robot.hpp"

void Robot::avanzar(double velocidad)
{
    velocidad_ = velocidad;
}
```

### `main.cpp`

```cpp
#include "robot.hpp"

int main()
{
    Robot robot;

    robot.avanzar(1.0);

    return 0;
}
```

---

<a id="9-2-varios-archivos"></a>

## 9.2. Proyectos con varios archivos

Una estructura básica podría ser:

```text
robot_project/
│
├── CMakeLists.txt
│
├── include/
│   └── robot/
│       ├── robot.hpp
│       └── sensor.hpp
│
├── src/
│   ├── main.cpp
│   ├── robot.cpp
│   └── sensor.cpp
│
└── tests/
    └── test_robot.cpp
```

A medida que el proyecto aumenta de tamaño, la organización deja de ser una cuestión estética.

Ayuda a separar responsabilidades.

---

<a id="9-3-cmake"></a>

## 9.3. CMake

Compilar manualmente:

```bash
g++ main.cpp robot.cpp sensor.cpp -o robot
```

puede ser suficiente para un proyecto pequeño.

Pero un proyecto real puede tener:

- decenas de archivos;
- bibliotecas externas;
- distintos ejecutables;
- tests;
- opciones de compilación;
- configuraciones Debug y Release.

CMake permite describir el proyecto.

Ejemplo mínimo:

```cmake
cmake_minimum_required(VERSION 3.20)

project(robot_project LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(robot
    src/main.cpp
    src/robot.cpp
)
```

Configuración:

```bash
cmake -S . -B build
```

Compilación:

```bash
cmake --build build
```

Una idea importante es no confundir:

```text
CMake
```

con:

```text
Compilador
```

CMake organiza y genera el sistema de construcción.

El compilador sigue siendo, por ejemplo:

- GCC;
- Clang;
- MSVC.

---

<a id="9-4-bibliotecas"></a>

## 9.4. Bibliotecas

Un proyecto puede utilizar código agrupado en bibliotecas.

Conceptualmente:

```text
Aplicación
├── biblioteca_control
├── biblioteca_sensores
├── biblioteca_planificacion
└── dependencias externas
```

CMake permite crear objetivos independientes.

```cmake
add_library(robot_control
    src/controller.cpp
)

add_executable(robot
    src/main.cpp
)

target_link_libraries(robot
    PRIVATE robot_control
)
```

Esta forma de organizar proyectos resulta especialmente útil cuando posteriormente trabajemos con ROS 2.

---

<a id="9-5-debugging"></a>

## 9.5. Debugging

Depurar no consiste únicamente en añadir:

```cpp
std::cout
```

por todas partes.

Un debugger permite:

- detener el programa;
- colocar breakpoints;
- inspeccionar variables;
- ejecutar línea por línea;
- examinar la pila de llamadas.

Herramientas habituales:

```text
GCC   → GDB
Clang → LLDB
```

También pueden utilizarse desde IDEs como:

- Visual Studio;
- VS Code;
- CLion.

---

<a id="9-6-testing"></a>

## 9.6. Testing

Supongamos:

```cpp
double suma(double a, double b)
{
    return a + b;
}
```

Podemos comprobar automáticamente:

```text
suma(2, 3) == 5
suma(-1, 1) == 0
suma(0, 0) == 0
```

Un proyecto real debería poder ejecutar automáticamente un conjunto de pruebas.

En robótica esto resulta especialmente importante porque podemos separar:

```text
algoritmo
```

de:

```text
hardware real
```

y verificar componentes matemáticos o lógicos antes de probarlos físicamente en el robot.

---

# 10. C++ aplicado a robótica

## Bibliografía y enlaces de interés

- Documentación oficial de ROS 2.
- Documentación de `rclcpp`.
- Documentación de Eigen.
- Documentación oficial de OpenCV.
- C++ Core Guidelines.

---

<a id="10-1-robotica"></a>

## 10.1. Por qué se utiliza C++ en robótica

Un sistema robótico suele combinar muchas necesidades.

```text
Sensores
   ↓
Procesamiento
   ↓
Estimación
   ↓
Planificación
   ↓
Control
   ↓
Actuadores
```

En ese proceso pueden existir:

- cámaras;
- LiDAR;
- encoders;
- IMUs;
- mapas;
- matrices;
- optimizadores;
- comunicaciones;
- bucles de control.

C++ resulta especialmente útil cuando necesitamos controlar con precisión:

- recursos;
- memoria;
- tiempo de ejecución;
- estructuras de datos;
- interfaces con bibliotecas nativas.

---

<a id="10-2-ros2"></a>

## 10.2. C++ y ROS 2

ROS 2 proporciona una biblioteca cliente para C++:

```text
rclcpp
```

Un nodo C++ simplificado puede tener una estructura similar a:

```cpp
#include <memory>

#include "rclcpp/rclcpp.hpp"

class RobotNode : public rclcpp::Node
{
public:
    RobotNode()
        : Node("robot_node")
    {
        RCLCPP_INFO(
            get_logger(),
            "Nodo iniciado"
        );
    }
};

int main(int argc, char** argv)
{
    rclcpp::init(argc, argv);

    rclcpp::spin(
        std::make_shared<RobotNode>()
    );

    rclcpp::shutdown();

    return 0;
}
```

Obsérvese que aquí aparecen muchos conceptos estudiados anteriormente:

```text
#include
     ↓
Clases
     ↓
Herencia
     ↓
Constructor
     ↓
std::make_shared
     ↓
Smart pointers
     ↓
Callbacks
```

Por ello es recomendable entender C++ antes de intentar memorizar código de ROS 2.

---

<a id="10-3-eigen"></a>

## 10.3. C++ y Eigen

En robótica necesitamos realizar constantemente operaciones con:

- vectores;
- matrices;
- transformaciones;
- sistemas lineales.

Una biblioteca muy utilizada para álgebra lineal en C++ es Eigen.

Ejemplo:

```cpp
#include <Eigen/Dense>

Eigen::Vector3d posicion;

posicion << 1.0, 2.0, 3.0;
```

Matriz:

```cpp
Eigen::Matrix3d R =
    Eigen::Matrix3d::Identity();
```

Esto conecta directamente con hojas matemáticas como:

- vectores;
- matrices;
- matrices de rotación;
- matrices de transformación;
- cuaterniones;
- mínimos cuadrados;
- optimización.

---

<a id="10-4-opencv"></a>

## 10.4. C++ y OpenCV

OpenCV proporciona una API C++ para visión artificial.

Ejemplo conceptual:

```cpp
#include <opencv2/opencv.hpp>

int main()
{
    cv::Mat imagen =
        cv::imread("imagen.png");

    cv::imshow("Imagen", imagen);

    cv::waitKey(0);

    return 0;
}
```

Aquí aparecen de nuevo conceptos de esta hoja:

- objetos;
- namespaces;
- funciones;
- gestión automática de recursos;
- bibliotecas externas.

C++ puede utilizarse con OpenCV para:

- cámaras;
- detección de características;
- calibración;
- reconstrucción 3D;
- seguimiento;
- SLAM;
- percepción robótica.

---

<a id="10-5-diseno-robotico"></a>

## 10.5. Diseño de software robótico

Un error frecuente al comenzar es crear un único archivo enorme:

```text
main.cpp
├── sensores
├── motores
├── navegación
├── control
├── comunicaciones
├── planificación
└── interfaz
```

Una arquitectura más escalable podría separar responsabilidades:

```text
Robot
│
├── SensorManager
│   ├── Lidar
│   ├── Camera
│   └── IMU
│
├── Localization
│
├── Planner
│
├── Controller
│
└── HardwareInterface
```

Cada componente debería tener una responsabilidad clara.

Esto facilita:

- modificar el código;
- probar componentes;
- localizar errores;
- reutilizar módulos;
- sustituir sensores o algoritmos.

---

<a id="10-6-ejemplo-robot"></a>

## 10.6. Ejemplo conceptual de un robot

Podemos reunir muchos conceptos de la hoja.

```cpp
#include <iostream>
#include <string>
#include <vector>

struct Pose2D
{
    double x;
    double y;
    double theta;
};

class Robot
{
public:
    explicit Robot(std::string nombre)
        : nombre_(std::move(nombre))
    {
    }

    void actualizar_pose(
        const Pose2D& pose)
    {
        pose_ = pose;
        historial_.push_back(pose);
    }

    void mostrar_estado() const
    {
        std::cout
            << "Robot: " << nombre_ << '\n'
            << "x: " << pose_.x << '\n'
            << "y: " << pose_.y << '\n'
            << "theta: " << pose_.theta
            << '\n';
    }

    const std::vector<Pose2D>&
    historial() const
    {
        return historial_;
    }

private:
    std::string nombre_;

    Pose2D pose_{};

    std::vector<Pose2D> historial_;
};

int main()
{
    Robot robot("robot_01");

    robot.actualizar_pose(
        {1.0, 2.0, 0.3}
    );

    robot.actualizar_pose(
        {1.5, 2.4, 0.4}
    );

    robot.mostrar_estado();

    return 0;
}
```

Este pequeño programa utiliza:

- `struct`;
- clases;
- encapsulación;
- constructor;
- `std::string`;
- `std::vector`;
- referencias constantes;
- `const`;
- inicialización;
- métodos.

Todavía no utiliza ROS 2 ni hardware real.

La idea es demostrar que los conceptos fundamentales de C++ son precisamente las piezas con las que después construiremos software robótico mucho más complejo.

---

# 11. Ejercicios, códigos y conexiones

## Bibliografía y enlaces de interés

- Ejemplos del repositorio `Programacion`.
- C++ Core Guidelines.
- Documentación de CMake.
- Documentación oficial de ROS 2.

---

<a id="11-1-ejercicios"></a>

## 11.1. Ejercicios progresivos

### Nivel 1 — Fundamentos

1. Crear un programa que muestre `"Hola robot"`.
2. Leer dos números y mostrar su suma.
3. Convertir una temperatura.
4. Calcular velocidad a partir de distancia y tiempo.
5. Determinar si un robot está demasiado cerca de un obstáculo.

### Nivel 2 — Funciones

1. Crear una función para calcular distancia euclídea.
2. Crear una función para limitar una velocidad máxima.
3. Crear una función que determine el signo de un error.
4. Crear varias funciones sobrecargadas.

### Nivel 3 — Contenedores

1. Guardar diez medidas en un `std::vector`.
2. Calcular media, mínimo y máximo.
3. Ordenar las medidas.
4. Eliminar valores no válidos.
5. Representar sensores mediante un `std::map`.

### Nivel 4 — Objetos

Crear:

```text
Sensor
Motor
Robot
Pose2D
```

y hacer que un objeto `Robot` contenga varios componentes.

### Nivel 5 — C++ moderno

Modificar los ejercicios anteriores utilizando:

- RAII;
- smart pointers cuando tengan sentido;
- `const`;
- algoritmos estándar;
- lambdas;
- `std::optional`.

### Nivel 6 — Proyecto

Construir una pequeña simulación de robot móvil.

---

<a id="11-2-proyecto"></a>

## 11.2. Proyecto final

### Robot móvil 2D simplificado

El proyecto final de esta hoja puede ser un pequeño simulador programado únicamente en C++.

El robot tendrá un estado:

\[
\mathbf{x}
=
\begin{bmatrix}
x \\
y \\
\theta
\end{bmatrix}
\]

y recibirá comandos:

\[
\mathbf{u}
=
\begin{bmatrix}
v \\
\omega
\end{bmatrix}
\]

donde:

- \(v\) es la velocidad lineal;
- \(\omega\) es la velocidad angular.

Una integración sencilla permite actualizar:

\[
x_{k+1}
=
x_k
+
v\cos(\theta_k)\Delta t
\]

\[
y_{k+1}
=
y_k
+
v\sin(\theta_k)\Delta t
\]

\[
\theta_{k+1}
=
\theta_k
+
\omega\Delta t
\]

La arquitectura podría ser:

```text
Robot2D
│
├── Pose2D
├── Command
├── Controller
├── Simulator
└── Trajectory
```

El proyecto permitirá utilizar conjuntamente:

- clases;
- funciones;
- vectores;
- estructuras;
- referencias;
- STL;
- CMake;
- tests;
- organización en varios archivos.

Posteriormente este mismo concepto podrá conectarse con:

```text
C++ puro
   ↓
Simulación
   ↓
ROS 2
   ↓
Gazebo
   ↓
Robot real
```

---

<a id="11-3-codigos"></a>

## 11.3. Tabla de códigos

Los archivos todavía están pendientes de crearse en el repositorio.

Estructura propuesta:

```text
cpp/
│
├── 01_introduccion/
│   ├── 01_hola_mundo.cpp
│   └── 02_compilacion.cpp
│
├── 02_fundamentos/
│   ├── 01_variables.cpp
│   ├── 02_operadores.cpp
│   ├── 03_entrada_salida.cpp
│   └── 04_struct_enum.cpp
│
├── 03_control_y_funciones/
│   ├── 01_condicionales.cpp
│   ├── 02_bucles.cpp
│   └── 03_funciones.cpp
│
├── 04_memoria/
│   ├── 01_referencias.cpp
│   ├── 02_punteros.cpp
│   ├── 03_raii.cpp
│   └── 04_smart_pointers.cpp
│
├── 05_stl/
│   ├── 01_vector.cpp
│   ├── 02_map.cpp
│   └── 03_algoritmos.cpp
│
├── 06_poo/
│   ├── 01_clases.cpp
│   ├── 02_herencia.cpp
│   └── 03_polimorfismo.cpp
│
├── 07_cpp_moderno/
│   ├── 01_templates.cpp
│   ├── 02_lambdas.cpp
│   └── 03_move_semantics.cpp
│
├── 08_concurrencia/
│   ├── 01_threads.cpp
│   └── 02_mutex.cpp
│
├── 09_proyectos/
│   └── proyecto_cmake/
│
├── 10_robotica/
│   ├── 01_pose2d.cpp
│   └── 02_robot.cpp
│
├── 11_proyecto_final/
│   └── robot_2d/
│
└── assets/
    ├── images/
    └── videos/
```

Cuando se creen los archivos, este apartado deberá sustituirse por una tabla con enlaces directos.

---

<a id="11-4-errores"></a>

## 11.4. Errores frecuentes

| Error | Problema |
|---|---|
| No inicializar variables | El programa puede trabajar con estados inesperados |
| Confundir `=` y `==` | Asignación frente a comparación |
| Acceder fuera de un contenedor | Puede provocar errores graves |
| Desreferenciar `nullptr` | Acceso inválido |
| Abusar de `new` / `delete` | Gestión manual innecesaria de memoria |
| Usar `shared_ptr` para todo | Propiedad poco clara |
| Copiar objetos innecesariamente | Puede aumentar coste y ocultar intención |
| Omitir `const` | Hace menos explícitas las garantías |
| Ignorar warnings | Se pierden indicios de errores |
| Crear funciones gigantes | Dificulta pruebas y mantenimiento |
| Crear clases que hacen de todo | Responsabilidades mal separadas |
| Optimizar sin medir | Complejidad sin evidencia de beneficio |
| Introducir threads innecesariamente | Aumenta mucho la complejidad |
| Utilizar variables globales sin necesidad | Crea dependencias difíciles de controlar |

---

<a id="11-5-resumen"></a>

## 11.5. Resumen rápido

### Variables

```cpp
int numero = 10;
double velocidad = 1.5;
bool activo = true;
```

### Constante

```cpp
const double radio = 0.05;
```

### Condicional

```cpp
if (condicion)
{
}
```

### Bucle

```cpp
for (int i = 0; i < 10; ++i)
{
}
```

### Función

```cpp
double suma(double a, double b)
{
    return a + b;
}
```

### Referencia

```cpp
int& ref = numero;
```

### Puntero

```cpp
int* ptr = &numero;
```

### Vector

```cpp
std::vector<double> valores;
```

### Clase

```cpp
class Robot
{
};
```

### `unique_ptr`

```cpp
auto robot =
    std::make_unique<Robot>();
```

### Lambda

```cpp
auto f = [](double x)
{
    return x * x;
};
```

### Thread

```cpp
std::thread hilo(funcion);
hilo.join();
```

---

### Ideas esenciales

Si solo hubiera que recordar unas pocas ideas de toda la hoja serían estas:

1. **C++ es un lenguaje con un sistema de tipos fuerte y un modelo explícito de vida de objetos.**
2. **Comprender referencias, punteros y tiempo de vida es fundamental.**
3. **RAII es una de las ideas centrales del lenguaje.**
4. **La Standard Library debe ser nuestra primera opción para contenedores y algoritmos comunes.**
5. **La propiedad de los recursos debe estar clara.**
6. **Las clases sirven para representar responsabilidades, no simplemente para agrupar código.**
7. **C++ moderno intenta expresar intención y reducir la gestión manual de recursos.**
8. **El rendimiento debe medirse antes de optimizar.**
9. **CMake permite estructurar proyectos reales con múltiples archivos y dependencias.**
10. **Los conceptos básicos de C++ aparecen directamente en ROS 2 y otras herramientas de robótica.**

---

<a id="11-6-conexiones"></a>

## 11.6. Conexiones con otras hojas

C++ actuará como una hoja transversal dentro de la wiki.

```mermaid
flowchart LR
    CPP([C++])

    ROS["ROS 2"]
    CV["OpenCV"]
    GZ["Gazebo"]
    SLAM["SLAM"]
    MM["Métodos Matemáticos"]
    ROB["Robot Manipulador"]
    EMB["Sistemas Embebidos"]

    CPP --> ROS
    CPP --> CV
    CPP --> GZ
    CPP --> SLAM
    CPP --> MM
    CPP --> ROB
    CPP --> EMB
```

### Métodos Matemáticos

C++ permitirá implementar:

- matrices;
- vectores;
- transformaciones;
- grafos;
- optimización;
- métodos numéricos.

### ROS 2

Se necesitarán directamente:

- clases;
- herencia;
- smart pointers;
- callbacks;
- lambdas;
- templates;
- CMake.

### OpenCV

C++ permitirá trabajar con:

- imágenes;
- matrices;
- cámaras;
- características;
- algoritmos de visión.

### SLAM

Aparecerán:

- Eigen;
- contenedores;
- clases;
- optimización;
- grafos;
- concurrencia;
- gestión eficiente de memoria.

### Gazebo

C++ puede utilizarse para desarrollar:

- plugins;
- controladores;
- sensores;
- lógica de simulación.

---

## 🔄 Ruta de aprendizaje recomendada

```text
1. Sintaxis y compilación
        ↓
2. Variables y tipos
        ↓
3. Condicionales y bucles
        ↓
4. Funciones
        ↓
5. Referencias y punteros
        ↓
6. STL
        ↓
7. Clases y objetos
        ↓
8. RAII y C++ moderno
        ↓
9. CMake
        ↓
10. Concurrencia
        ↓
11. C++ aplicado a robótica
        ↓
12. ROS 2 / OpenCV / SLAM
```

---

## ✅ Objetivo final de la hoja

Después de estudiar y practicar esta hoja, el objetivo no es únicamente saber escribir sintaxis C++.

El lector debería poder mirar código como:

```cpp
auto node =
    std::make_shared<RobotNode>();

std::vector<Pose2D> trajectory;

controller.update(
    current_pose,
    target_pose
);
```

y entender qué representa cada elemento:

- qué objeto existe;
- quién es responsable de él;
- cuánto tiempo vive;
- qué datos contiene;
- si se está copiando o referenciando;
- cómo se organiza el proyecto;
- cómo podría probarse;
- cómo se relaciona con el resto del sistema robótico.

Ese conocimiento será la base para utilizar C++ posteriormente en:

```text
ROS 2
OpenCV
Gazebo
SLAM
Control
Planificación
Sistemas embebidos
Robótica
```

---

[⬆️ Volver al índice](#indice)  
[⬆️ Volver al inicio](#inicio)