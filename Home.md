# 💻 Programación

> Esta wiki reúne conocimientos de programación y herramientas de desarrollo utilizados en el resto del ecosistema: **C++**, **Python**, **Linux**, **Git** y **GitHub**, con explicaciones progresivas, referencias, prácticas y conexiones con robótica.

La documentación está organizada en **hojas lógicas**. C++, Python y Linux ocupan varias páginas físicas por su extensión, pero cada una debe leerse como una única hoja. Git y GitHub se desarrollan conjuntamente dentro de la hoja lógica **Git**.

> **TODO:** añadir una imagen, GIF o miniatura representativa cuando exista un proyecto de Programación suficientemente desarrollado.

---

## 🧭 Áreas principales

### ⚙️ C++

Lenguaje compilado de propósito general estudiado desde los fundamentos hasta C++ moderno, STL, gestión de recursos, templates, CMake, testing, Eigen y rendimiento.

[Explorar C++ →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)

### 🐍 Python

Lenguaje de alto nivel estudiado desde su modelo de objetos y estructuras fundamentales hasta POO, typing, testing, asincronía, NumPy, Matplotlib y rendimiento.

[Explorar Python →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)

### 🐧 Linux

Entorno de trabajo para terminal, sistema de archivos, procesos, red, Bash, automatización y herramientas de desarrollo.

[Explorar Linux →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)

### 🌿 Git

Control de versiones y colaboración: commits, ramas, remotos, recuperación, GitHub, pull requests, releases y GitHub Actions.

[Explorar Git →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Git)

```mermaid
flowchart LR
    P["Programación"]
    P --> CPP["C++"]
    P --> PY["Python"]
    P --> LIN["Linux"]
    P --> GIT["Git"]
    LIN --> CPP
    LIN --> PY
    LIN --> GIT
    CPP --> GIT
    PY --> GIT

    click CPP "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp" "Abrir C++"
    click PY "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python" "Abrir Python"
    click LIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux" "Abrir Linux"
    click GIT "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git" "Abrir Git"
```

---

## 📚 Explorar la wiki

### 💻 Lenguajes

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| C++ | Fundamentos, C++ moderno, STL, memoria, POO, templates, CMake, testing, Eigen y rendimiento | Básico → Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp) |
| Python | Fundamentos, colecciones, funciones, POO, módulos, typing, testing, asyncio, NumPy y Matplotlib | Básico → Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) |

### 🛠️ Entorno y herramientas

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Linux | Terminal, archivos, permisos, procesos, red, Bash, systemd y herramientas de desarrollo | Básico → Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux) |
| Git | Control de versiones, ramas, remotos, recuperación, GitHub y automatización | Básico → Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Git) |

> Las páginas `Cpp-(2)`, `Python-(3)`, `Linux-(6)`, etc. son únicamente **continuaciones físicas**. No constituyen hojas independientes y por eso no aparecen en este índice.

---

## 🧠 Mapa de la wiki

El mapa muestra la relación entre las hojas, no solo su existencia. Linux proporciona gran parte del entorno de ejecución y desarrollo; Git atraviesa el trabajo con todos los lenguajes; C++ y Python proporcionan dos modelos de programación complementarios.

```mermaid
flowchart LR
    P["Programación"]

    P --> LENG["Lenguajes"]
    P --> TOOLS["Entorno y herramientas"]

    LENG --> CPP["C++"]
    LENG --> PY["Python"]

    TOOLS --> LIN["Linux"]
    TOOLS --> GIT["Git y GitHub"]

    LIN --> CPP
    LIN --> PY
    LIN --> GIT
    CPP --> GIT
    PY --> GIT

    CPP --> ROB["Robótica y ROS 2"]
    PY --> ROB
    LIN --> ROB
    GIT --> ROB

    click CPP "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp" "Abrir C++"
    click PY "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python" "Abrir Python"
    click LIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux" "Abrir Linux"
    click GIT "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git" "Abrir Git"
    click ROB "https://github.com/IvanCS-Chenfu/ROS2/wiki" "Abrir ROS2"
```

---

## 🚀 Proyecto Final

El Proyecto Final de Programación **se definirá en una fase futura**, cuando las hojas principales estén suficientemente enriquecidas con código, imágenes, vídeos y prácticas reales.

> **TODO:** definir el Proyecto Final integrador sin forzar todavía una arquitectura o unos recursos que no existen en el repositorio.

No se considera Proyecto Final ninguna de las prácticas integradoras propuestas dentro de las hojas actuales; esas prácticas sirven únicamente para aplicar conocimientos concretos durante el aprendizaje.

---

## 🛣️ Cómo recorrer esta wiki

No existe un único orden obligatorio. Estas dos rutas cubren los recorridos más habituales.

### 💻 Ruta de programación

```mermaid
flowchart LR
    LIN["Linux básico"] --> CPP["C++"]
    LIN --> PY["Python"]
    CPP --> GIT["Git"]
    PY --> GIT

    click LIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux" "Empezar Linux"
    click CPP "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp" "Estudiar C++"
    click PY "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python" "Estudiar Python"
    click GIT "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git" "Estudiar Git"
```

Puedes elegir C++ o Python primero según el objetivo. Ambos pueden estudiarse desde cero y se comparan cuando esa comparación ayuda a comprender el modelo de cada lenguaje.

### 🛠️ Ruta de entorno y colaboración

```mermaid
flowchart LR
    LIN["Linux y terminal"] --> BASH["Bash y automatización"]
    BASH --> GIT["Git"]
    GIT --> GH["GitHub y Actions"]

    click LIN "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux" "Abrir Linux"
    click BASH "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-bash-scripting-fundamentos" "Ir a Bash"
    click GIT "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-git-control-de-versiones-desde-la-terminal" "Ir a Git"
    click GH "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-github-colaboracion-autenticacion-y-automatizacion" "Ir a GitHub"
```

---

## 🌐 Conexiones con otras wikis

```mermaid
flowchart LR
    P["Programación"]
    P --> ROS["ROS2"]
    P --> GAZ["Gazebo"]
    P --> MM["Métodos Matemáticos"]
    P --> CV["Visión por Computador"]
    P --> MR["Robot Manipulador"]

    click ROS "https://github.com/IvanCS-Chenfu/ROS2/wiki" "Abrir ROS2"
    click GAZ "https://github.com/IvanCS-Chenfu/Gazebo/wiki" "Abrir Gazebo"
    click MM "https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki" "Abrir Métodos Matemáticos"
    click CV "https://github.com/IvanCS-Chenfu/OpenCV/wiki" "Abrir Visión por Computador"
    click MR "https://github.com/IvanCS-Chenfu/Manipulator-Robot/wiki" "Abrir Robot Manipulador"
```

| Wiki | Relación con Programación |
|---|---|
| [ROS2](https://github.com/IvanCS-Chenfu/ROS2/wiki) | Utiliza C++ y Python para nodos, comunicación, herramientas y aplicaciones robóticas |
| [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) | Requiere herramientas Linux y puede integrar plugins, scripts y proyectos programados |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Proporciona teoría matemática que posteriormente se implementa en C++ o Python |
| [Visión por Computador](https://github.com/IvanCS-Chenfu/OpenCV/wiki) | Consume Python/C++, NumPy y herramientas de desarrollo para algoritmos de percepción |
| [Robot Manipulador](https://github.com/IvanCS-Chenfu/Manipulator-Robot/wiki) | Aplica programación a cinemática, simulación, control e integración robótica |

---

## 🔗 Accesos rápidos

- ⚙️ [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp)
- 🐍 [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- 🐧 [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
- 🌿 [Git](https://github.com/IvanCS-Chenfu/Programacion/wiki/Git)
- 💻 [Repositorio Programacion](https://github.com/IvanCS-Chenfu/Programacion)
- 🏠 [Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
