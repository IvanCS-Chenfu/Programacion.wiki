# Linux — Bash y automatización

> Anterior: [red, servicios y entorno](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios)

## Índice de esta página

1. [Bash y automatización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#8-bash-y-automatizacion)

<a name="8-bash-y-automatizacion"></a>

## 8. Bash y automatización

### 8.1. Scripts, argumentos y comillas

Un script Bash es un archivo de texto interpretado por Bash. La primera línea `#!/usr/bin/env bash` selecciona Bash cuando se ejecuta como programa; `bash archivo.sh` lo interpreta explícitamente. Los argumentos están en `$1`, `$2` y `"$@"`; `"$@"` conserva cada argumento como unidad. Las comillas dobles evitan que espacios y comodines dentro de variables se traten como separadores o patrones.

Las comillas simples preservan el contenido literal; las dobles permiten ciertas expansiones sin dividir el resultado en palabras. La diferencia importa para rutas, nombres y datos recibidos del usuario. Un script debe definir qué argumentos acepta y qué estado devuelve en cada error.

> **Ejemplo previsto:** se hará en el futuro.

`$?` contiene el estado de la última orden: cero indica éxito, los demás valores requieren interpretar el contrato de esa orden. **Error frecuente:** escribir `$1` sin comillas en una ruta que puede contener espacios. **En resumen:** valida argumentos y cita expansiones. **Relacionado:** [flujos y redirecciones](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-flujos-de-datos-y-procesamiento-de-texto). [Fuente: manual de Bash, scripts y parámetros](https://www.gnu.org/software/bash/manual/bash.html).

### 8.2. Condiciones, bucles y funciones

`[[ ... ]]` evalúa condiciones de Bash; `if` elige una rama y `while` repite mientras su condición sea cierta. `IFS= read -r linea` lee una línea sin perder espacios iniciales ni interpretar barras invertidas. Las funciones agrupan operaciones con un propósito y pueden usar variables `local`.

Una función devuelve un estado de salida; si necesita producir datos, puede escribirlos en la salida estándar o usar una variable acordada. Los bucles sobre archivos deben conservar espacios y barras invertidas. Las condiciones deben distinguir entrada inválida de una entrada válida que simplemente no coincide.

> **Ejemplo previsto:** se hará en el futuro.

Una lectura línea a línea debe considerar también la última línea si no termina en salto de línea. **Error frecuente:** usar `for x in $(cat archivo)` para leer líneas; la expansión separa palabras y puede alterar datos. **En resumen:** escoge una estructura acorde con el formato de entrada. **Relacionado:** [procesamiento de texto](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#3-flujos-de-datos-y-procesamiento-de-texto). [Fuente: manual de Bash, comandos compuestos](https://www.gnu.org/software/bash/manual/bash.html).

### 8.3. Errores, limpieza y depuración

`set -euo pipefail` puede ayudar a detectar ciertos fallos, pero sus reglas dependen del contexto de ejecución; no sustituye a comprobar explícitamente los errores esperados. `mktemp` crea nombres temporales de forma segura y `trap` registra una acción de limpieza al salir. `bash -n` comprueba sintaxis sin ejecutar; `bash -x` traza comandos, pero puede mostrar datos sensibles.

Un futuro script integrará argumentos, validación, lectura línea a línea, archivo temporal, limpieza y un resultado escrito mediante `mv`.

`set -e` tiene excepciones en condiciones y listas de comandos; un script mantenible trata de forma explícita los fallos que espera. Un temporal debe crearse en el destino adecuado y retirarse tanto al finalizar bien como ante un error. La traza de depuración se limita cuando pueda revelar rutas o credenciales.

> **Ejemplo previsto:** se hará en el futuro.

**Error frecuente:** confiar en que `set -e` detecta todo fallo dentro de condiciones y tuberías. **En resumen:** valida entrada, observa estados y limpia recursos temporales. **Relacionado:** [copias y mantenimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#9-arranque-almacenamiento-y-mantenimiento). [Fuentes: manual de Bash](https://www.gnu.org/software/bash/manual/bash.html), [GNU Coreutils, `mktemp`](https://www.gnu.org/software/coreutils/manual/coreutils.html).

### 8.4. Ejecución programada

Para automatizar una tarea primero comprueba que funcione manualmente y que use rutas absolutas, registros y un usuario apropiado. `cron` ejecuta entradas de una crontab según calendario; los timers de `systemd` se asocian a unidades de servicio y pueden inspeccionarse con `systemctl list-timers`. Una tarea periódica no debe depender del directorio actual de una terminal interactiva.

Cron y los timers de `systemd` tienen modelos distintos de configuración y observación. En ambos casos hay que definir usuario, entorno, zona horaria, frecuencia y qué hacer si una ejecución tarda más que el intervalo. Los logs y el estado de salida permiten saber si la tarea realmente cumplió su objetivo.

> **Ejemplo previsto:** se hará en el futuro.

Puede no haber crontab personal; ese resultado no significa que el sistema carezca de tareas programadas. **Error frecuente:** probar un script solo en una sesión que tiene variables de entorno especiales y luego programarlo con otro entorno. **En resumen:** define intérprete, rutas, permisos y forma de observar fallos. **Relacionado:** [servicios](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#7-servicios-entorno-y-configuracion-de-shell). [Fuentes: Ubuntu, copias con scripts y cron](https://ubuntu.com/server/docs/reference/backups/), [manual de timers de systemd](https://www.freedesktop.org/software/systemd/man/255/systemd.timer.html).

### Ejemplo integrado del apartado

Se hará en el futuro.

## Navegación

- Anterior: [red, servicios y entorno](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios)
- Siguiente: [arranque, almacenamiento y seguridad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion)
