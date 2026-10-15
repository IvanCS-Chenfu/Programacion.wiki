# 🌍 Programación

> Rutas de aprendizaje para comprender sistemas y, después, programar con una base técnica sólida. La primera ruta disponible es **Linux con Ubuntu 24.04**, desde el primer uso de la terminal hasta la administración, el diagnóstico y la automatización.

La wiki está dirigida a quien sabe manejar archivos y carpetas, pero no necesita experiencia previa con Linux ni programación. **C++** es el tema siguiente y aún está en planificación.

> [!IMPORTANT]
> La edición actual desarrolla la teoría de Linux. Los comandos de práctica, scripts, ejercicios y vídeos están planificados y aparecerán como TODO concretos; no se presentan como material ya comprobado.

## 🎯 Qué encontrarás

| Bloque | Hojas disponibles | Qué aporta |
|---|---|---|
| 🧭 Fundamentos | [Primer contacto](Linux) | Terminal, archivos, flujos y texto |
| 🧩 Sistema | [Identidad y procesos](Linux-Sistema) | Permisos, software y diagnóstico |
| 🌐 Operación conectada | [Red y servicios](Linux-Red-y-Servicios) | Conectividad, SSH, unidades y entorno |
| ⚙️ Automatización | [Bash](Linux-Bash) | Scripts, errores y ejecución programada |
| 🛡️ Administración | [Mantenimiento y seguridad](Linux-Administracion) | Arranque, almacenamiento, copias y exposición |
| 🧪 Integración | [Trabajo Final](Linux-Trabajo-Final) | Diseño del laboratorio y criterios de revisión |
| 💻 Siguiente tema | C++ — pendiente | Se estudiará después de Linux; aún no hay hojas publicadas |

## 🧭 Explorar las hojas de Linux

| Hoja | Aprenderás a distinguir | Nivel |
|---|---|---|
| [Linux: terminal, archivos y flujos](Linux) | Kernel, distribución, shell; rutas y datos entre procesos | Inicial |
| [Linux: sistema y procesos](Linux-Sistema) | Identidad, permisos, paquetes, procesos y síntomas | Inicial → intermedio |
| [Linux: red y servicios](Linux-Red-y-Servicios) | DNS, puertos, SSH, systemd y entorno de Bash | Intermedio |
| [Linux: Bash y automatización](Linux-Bash) | Argumentos, quoting, control de flujo, fallos y calendario | Intermedio |
| [Linux: administración y seguridad](Linux-Administracion) | Arranque, montajes, restauración y cambios seguros | Intermedio |
| [Linux: Trabajo Final](Linux-Trabajo-Final) | Relacionar los bloques en un laboratorio verificable | Integrador; desarrollo práctico pendiente |

## 🧠 Mapa global de conocimiento

```mermaid
flowchart LR
    L["Linux: uso y operación"] --> C["C++: pendiente"]
    L --> T["Trabajo Final de Linux"]
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux" "Abrir Linux"
    click T "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final" "Abrir Trabajo Final"
```

Linux aporta el entorno de trabajo y las herramientas de diagnóstico que servirán de base para el futuro recorrido de C++. Dentro de Linux, el [índice maestro](Linux#indice-maestro) desglosa los once apartados.

## 📚 Ruta de lectura

1. [Terminal, archivos y flujos](Linux): entender la sesión, las rutas y los datos.
2. [Identidad, software y procesos](Linux-Sistema): explicar accesos y observar fallos.
3. [Red, servicios y entorno](Linux-Red-y-Servicios): distinguir conectividad, estado y registros.
4. [Bash y automatización](Linux-Bash): diseñar tareas repetibles.
5. [Mantenimiento y seguridad](Linux-Administracion): revisar arranque, almacenamiento y exposición.
6. [Trabajo Final](Linux-Trabajo-Final): preparar la integración futura.

## 🧪 Prácticas y recursos pendientes

> [!NOTE]
> **TODO — Prácticas y código:** preparar laboratorios desechables por apartado, con comandos y scripts probados en Ubuntu 24.04, salidas observables y casos de error. **TODO — Vídeos:** grabar las secuencias previstas en el mapa curricular para mostrar decisiones, resultados y verificaciones. El Trabajo Final ya describe el resultado y sus criterios de revisión; la implementación está pendiente.

## 🌐 Accesos

- 💻 [Repositorio Programacion](https://github.com/IvanCS-Chenfu/Programacion)
- 🏠 [Wiki principal del ecosistema](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
