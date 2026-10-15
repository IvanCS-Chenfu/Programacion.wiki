# 🌍 Programación

> Rutas de aprendizaje para comprender sistemas y programar con una base técnica sólida. Están disponibles las primeras versiones teóricas de **Linux** y **C++**.

La wiki está dirigida a quien sabe manejar archivos y carpetas, pero no necesita experiencia previa programando. La ruta de C++ presupone haber completado Linux y usa Ubuntu 24.04 o un entorno compatible.

> [!IMPORTANT]
> Las hojas de Linux y C++ desarrollan la primera versión teórica. Los códigos prácticos completos, imágenes y vídeos pendientes se identifican mediante TODO concretos; todavía no son recursos disponibles.

## 🎯 Qué encontrarás

| Bloque | Hojas disponibles | Qué aporta |
|---|---|---|
| 🧭 Fundamentos | [Primer contacto](Linux) | Terminal, archivos, flujos y texto |
| 🧩 Sistema | [Identidad y procesos](Linux-Sistema) | Permisos, software y diagnóstico |
| 🌐 Operación conectada | [Red y servicios](Linux-Red-y-Servicios) | Conectividad, SSH, unidades y entorno |
| ⚙️ Automatización | [Bash](Linux-Bash) | Scripts, errores y ejecución programada |
| 🛡️ Administración | [Mantenimiento y seguridad](Linux-Administracion) | Arranque, almacenamiento, copias y exposición |
| 🧪 Integración | [Trabajo Final](Linux-Trabajo-Final) | Diseño del laboratorio y criterios de revisión |
| 💻 Fundamentos de C++ | [Primer programa](Cpp), [objetos y biblioteca](Cpp-Objetos) | Del código fuente a tipos, funciones, clases y recursos |
| 🛠️ Desarrollo de software | [Proyectos y herramientas](Cpp-Proyectos) | Organización, CMake, depuración, pruebas y rendimiento |
| ⚡ Cómputo paralelo | [Concurrencia, OpenMP y GPU](Cpp-Paralelismo) | Threads, SIMD y offloading condicionado al hardware |
| 🧪 Integración de C++ | [Trabajo Final](Cpp-Trabajo-Final) | Aplicación de consola con ruta secuencial y paralela |

## 🧭 Explorar las hojas de Linux

| Hoja | Aprenderás a distinguir | Nivel |
|---|---|---|
| [Linux: terminal, archivos y flujos](Linux) | Kernel, distribución, shell; rutas y datos entre procesos | Inicial |
| [Linux: sistema y procesos](Linux-Sistema) | Identidad, permisos, paquetes, procesos y síntomas | Inicial → intermedio |
| [Linux: red y servicios](Linux-Red-y-Servicios) | DNS, puertos, SSH, systemd y entorno de Bash | Intermedio |
| [Linux: Bash y automatización](Linux-Bash) | Argumentos, quoting, control de flujo, fallos y calendario | Intermedio |
| [Linux: administración y seguridad](Linux-Administracion) | Arranque, montajes, restauración y cambios seguros | Intermedio |
| [Linux: Trabajo Final](Linux-Trabajo-Final) | Relacionar los bloques en un laboratorio verificable | Integrador; desarrollo práctico pendiente |

## 💻 Explorar las hojas de C++

| Hoja | Aprenderás a distinguir | Nivel |
|---|---|---|
| [Fundamentos, tipos y funciones](Cpp) | Fuente y ejecutable, valores y objetos, control de flujo | Inicial |
| [Objetos y biblioteca estándar](Cpp-Objetos) | Propiedad, tiempo de vida, clases, RAII y programación genérica | Inicial → intermedio |
| [Proyectos y herramientas](Cpp-Proyectos) | Unidades de traducción, CMake, pruebas, depuración y medición | Intermedio |
| [Concurrencia, OpenMP y GPU](Cpp-Paralelismo) | Sincronización, SIMD, coste de paralelizar y offloading verificable | Intermedio → avanzado |
| [Trabajo Final](Cpp-Trabajo-Final) | Integrar diseño, rutas secuencial y paralela y pruebas | Integrador; código pendiente |

## 🧠 Mapa global de conocimiento

```mermaid
flowchart LR
    L["Linux: uso y operación"] --> C["C++: fundamentos y diseño"]
    C --> P["Proyectos y herramientas"]
    P --> X["Concurrencia y paralelismo"]
    X --> F["Trabajo Final de C++"]
    L --> T["Trabajo Final de Linux"]
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux" "Abrir Linux"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp" "Abrir C++"
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Proyectos" "Abrir proyectos"
    click X "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Paralelismo" "Abrir paralelismo"
    click F "https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp-Trabajo-Final" "Abrir Trabajo Final de C++"
    click T "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final" "Abrir Trabajo Final"
```

Linux aporta el entorno de trabajo y las herramientas de diagnóstico para C++. Los índices maestros de [Linux](Linux#indice-maestro) y [C++](Cpp#indice-maestro-del-tema) desglosan sus respectivos apartados.

## 📚 Ruta de lectura

1. [Terminal, archivos y flujos](Linux): entender la sesión, las rutas y los datos.
2. [Identidad, software y procesos](Linux-Sistema): explicar accesos y observar fallos.
3. [Red, servicios y entorno](Linux-Red-y-Servicios): distinguir conectividad, estado y registros.
4. [Bash y automatización](Linux-Bash): diseñar tareas repetibles.
5. [Mantenimiento y seguridad](Linux-Administracion): revisar arranque, almacenamiento y exposición.
6. [Trabajo Final](Linux-Trabajo-Final): preparar la integración futura.
7. [Fundamentos de C++](Cpp): seguir sus hojas en orden desde el primer programa hasta la programación paralela.
8. [Trabajo Final de C++](Cpp-Trabajo-Final): diseñar una aplicación verificable tras estudiar los trece apartados anteriores.

## 🧪 Prácticas y recursos pendientes

> [!NOTE]
> **TODO — Prácticas y código:** preparar laboratorios desechables por apartado, con comandos y scripts probados en Ubuntu 24.04, salidas observables y casos de error. **TODO — Vídeos:** grabar las secuencias previstas en el mapa curricular para mostrar decisiones, resultados y verificaciones. El Trabajo Final ya describe el resultado y sus criterios de revisión; la implementación está pendiente.

En C++, cada apartado identifica el código, la imagen y el vídeo previstos para su fase práctica. El offloading a GPU y su grabación requieren un equipo y una toolchain compatibles, además de comprobar que la región se ejecuta en el dispositivo.

## 🌐 Accesos

- 💻 [Repositorio Programacion](https://github.com/IvanCS-Chenfu/Programacion)
- 🏠 [Wiki principal del ecosistema](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
