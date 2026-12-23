# 🐧 Linux — Bash y automatización

> **Referencia:** Ubuntu 24.04 LTS. Los conceptos generales se distinguen de los procedimientos específicos de Ubuntu. La edición actual desarrolla teoría; las prácticas, scripts y vídeos están planificados.

⬅️ [Red, servicios y entorno](Linux-Red-y-Servicios) · ➡️ [Arranque, almacenamiento y seguridad](Linux-Administracion)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Bloque | Bash y automatización |
| Antes de leer | [Red, servicios y entorno](Linux-Red-y-Servicios) |
| Al terminar | Diseñar un script con entrada validada, salida observable, manejo de fallos y ejecución programada. |

## 🧭 Antes de leer

Usa lo visto sobre flujos, procesos, servicios y entorno: un script no recibe automáticamente la sesión interactiva en la que fue creado.

## 📑 Índice de esta hoja

- [8. Bash y automatización](#apartado-8)

  - [8.1. Scripts, argumentos y comillas](#subapartado-8-1)

  - [8.2. Condiciones, bucles y funciones](#subapartado-8-2)

  - [8.3. Errores, limpieza y depuración](#subapartado-8-3)

  - [8.4. Ejecución programada](#subapartado-8-4)

<a id="apartado-8"></a>

## 8. Bash y automatización

¿Cómo convertir una tarea manual en un proceso repetible y observable? Este apartado reúne **Scripts, argumentos y comillas**, **Condiciones, bucles y funciones**, **Errores, limpieza y depuración** y **Ejecución programada**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Entrada y argumentos"] --> B["Decisiones y bucles"] --> C["Errores y limpieza"] --> D["Ejecución programada"]
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#subapartado-8-1" "Ir al subapartado 8.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#subapartado-8-2" "Ir al subapartado 8.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#subapartado-8-3" "Ir al subapartado 8.3"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#subapartado-8-4" "Ir al subapartado 8.4"
```

<a id="subapartado-8-1"></a>

### 8.1. Scripts, argumentos y comillas

Un script Bash es un archivo de texto interpretado por Bash. La primera línea `#!/usr/bin/env bash` selecciona Bash cuando se ejecuta como programa; `bash archivo.sh` lo interpreta explícitamente. Los argumentos están en `$1`, `$2` y `"$@"`; `"$@"` conserva cada argumento como unidad. Las comillas dobles evitan que espacios y comodines dentro de variables se traten como separadores o patrones.

#### 8.1.1. Intérprete y parámetros

Las comillas simples preservan el contenido literal; las dobles permiten ciertas expansiones sin dividir el resultado en palabras. La diferencia importa para rutas, nombres y datos recibidos del usuario. Un script debe definir qué argumentos acepta y qué estado devuelve en cada error.

| Forma en Bash | Efecto principal |
|---|---|
| `'$var'` | Conserva el texto literal `$var` |
| `"$var"` | Expande la variable sin dividir el resultado en palabras |
| `$var` | Puede dividir palabras y expandir patrones; requiere intención explícita |

#### 8.1.2. Quoting y estado de salida

`$?` contiene el estado de la última orden: cero indica éxito, los demás valores requieren interpretar el contrato de esa orden.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** ejecutar un script con una ruta que contiene espacios y con argumentos inválidos, observando su estado. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Escribir `$1` sin comillas en una ruta que puede contener espacios | Cita la expansión cuando el argumento deba conservarse como una sola ruta. |

#### 💡 Resumen

Valida argumentos y cita expansiones.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [flujos y redirecciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#apartado-3) | Un script utiliza entrada, salida y redirecciones. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de Bash, scripts y parámetros](https://www.gnu.org/software/bash/manual/bash.html) | Argumentos, quoting y estados de salida de Bash. |

<a id="subapartado-8-2"></a>

### 8.2. Condiciones, bucles y funciones

`[[ ... ]]` evalúa condiciones de Bash; `if` elige una rama y `while` repite mientras su condición sea cierta. `IFS= read -r linea` lee una línea sin perder espacios iniciales ni interpretar barras invertidas. Las funciones agrupan operaciones con un propósito y pueden usar variables `local`.

#### 8.2.1. Decisiones y repetición

Una función devuelve un estado de salida; si necesita producir datos, puede escribirlos en la salida estándar o usar una variable acordada. Los bucles sobre archivos deben conservar espacios y barras invertidas. Las condiciones deben distinguir entrada inválida de una entrada válida que simplemente no coincide.

#### 8.2.2. Lectura de datos y funciones

Una lectura línea a línea debe considerar también la última línea si no termina en salto de línea.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** procesar un archivo línea a línea preservando espacios y distinguir entrada inválida de ausencia de coincidencia. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Usar `for x in $(cat archivo)` para leer líneas; la expansión separa palabras y puede alterar datos | Lee el archivo línea a línea sin dividirlo mediante sustitución de comandos. |

#### 💡 Resumen

Escoge una estructura acorde con el formato de entrada.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [procesamiento de texto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#apartado-3) | El formato de las líneas condiciona la estructura del bucle. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de Bash, comandos compuestos](https://www.gnu.org/software/bash/manual/bash.html) | Condiciones, bucles, lectura y funciones de Bash. |

<a id="subapartado-8-3"></a>

### 8.3. Errores, limpieza y depuración

`set -euo pipefail` puede ayudar a detectar ciertos fallos, pero sus reglas dependen del contexto de ejecución; no sustituye a comprobar explícitamente los errores esperados. `mktemp` crea nombres temporales de forma segura y `trap` registra una acción de limpieza al salir. `bash -n` comprueba sintaxis sin ejecutar; `bash -x` traza comandos, pero puede mostrar datos sensibles.

<a id="subsubapartado-8-3-1"></a>

#### 8.3.1. Fallos esperados

Un fallo esperado, como un argumento ausente o un archivo ilegible, necesita una comprobación explícita y un mensaje útil. El estado de salida debe distinguir el éxito del error para que otra herramienta pueda observarlo. Las órdenes que producen archivos deben comprobarse antes de dar por terminada la tarea.

<a id="subsubapartado-8-3-2"></a>

#### 8.3.2. Temporales, limpieza y depuración

`set -e` tiene excepciones en condiciones y listas de comandos; un script mantenible trata de forma explícita los fallos que espera. Un temporal debe crearse en el destino adecuado y retirarse tanto al finalizar bien como ante un error. La traza de depuración se limita cuando pueda revelar rutas o credenciales.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** validar entrada, limpiar temporales tras éxito y fallo, y comprobar un resultado escrito de forma segura. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Confiar en que `set -e` detecta todo fallo dentro de condiciones y tuberías | Comprueba explícitamente los fallos esperados y verifica el resultado final. |

#### 💡 Resumen

Valida entrada, observa estados y limpia recursos temporales.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [copias y mantenimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-9) | La limpieza y comprobación son necesarias al generar copias. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de Bash](https://www.gnu.org/software/bash/manual/bash.html) | Reglas de error, `trap` y depuración en Bash. |
| [GNU Coreutils, `mktemp`](https://www.gnu.org/software/coreutils/manual/coreutils.html) | Creación de archivos temporales con `mktemp`. |

<a id="subapartado-8-4"></a>

### 8.4. Ejecución programada

Para automatizar una tarea primero comprueba que funcione manualmente y que use rutas absolutas, registros y un usuario apropiado. `cron` ejecuta entradas de una crontab según calendario; los timers de `systemd` se asocian a unidades de servicio y pueden inspeccionarse con `systemctl list-timers`. Una tarea periódica no debe depender del directorio actual de una terminal interactiva.

#### 8.4.1. Entorno de ejecución

Cron y los timers de `systemd` tienen modelos distintos de configuración y observación. En ambos casos hay que definir usuario, entorno, zona horaria, frecuencia y qué hacer si una ejecución tarda más que el intervalo. Los logs y el estado de salida permiten saber si la tarea realmente cumplió su objetivo.

#### 8.4.2. Frecuencia y observación

Puede no haber crontab personal; ese resultado no significa que el sistema carezca de tareas programadas.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** programar en un entorno de prueba un script ya validado manualmente y verificar su resultado y registros. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Probar un script solo en una sesión que tiene variables de entorno especiales y luego programarlo con otro entorno | Prueba el script con el usuario, rutas y entorno de la tarea programada. |

#### 💡 Resumen

Define intérprete, rutas, permisos y forma de observar fallos.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [servicios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#apartado-7) | Los timers se integran con unidades y registros de servicios. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, copias con scripts y cron](https://ubuntu.com/server/docs/reference/backups/) | Programación de copias con cron. |
| [manual de timers de systemd](https://www.freedesktop.org/software/systemd/man/255/systemd.timer.html) | Funcionamiento de timers de systemd. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** flujo del script con validación, bifurcación de error y limpieza.
>
> **TODO — Vídeo:** ejecución con entrada válida e inválida y consulta del estado de salida.

---

## 🧭 Navegación

- ⬅️ [Red, servicios y entorno](Linux-Red-y-Servicios)
- ➡️ [Arranque, almacenamiento y seguridad](Linux-Administracion)
- 🐧 [Volver al índice maestro de Linux](Linux#indice-maestro)
- 🏠 [Inicio de la wiki de Programación](Home)
