<a id="inicio-linux-5"></a>

# Linux (5)

> Continuación de la hoja **Linux**. Esta página desarrolla los apartados **11 a 12**.

## ⬅️ Páginas anteriores

- [Volver a Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
- [Volver a Linux (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2))
- [Volver a Linux (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3))
- [Volver a Linux (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4))

## ➡️ Página siguiente

- [Ir a Linux (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6))

---

<a id="indice-linux-5"></a>

## 📑 Índice de esta página

11. **Bash scripting: fundamentos**
   - [11.1. Shebang, permisos y formas de ejecutar un script](#11-1-shebang-permisos-y-formas-de-ejecutar-un-script)
   - [11.2. Variables, comillas y expansiones](#11-2-variables-comillas-y-expansiones)
   - [11.3. Parámetros posicionales: $0, $1, $#, $@ y $?](#11-3-parametros-posicionales-0-1-y)
   - [11.4. Leer entrada con read](#11-4-leer-entrada-con-read)
   - [11.5. Tests, [[ ]], comparaciones y aritmética](#11-5-tests-comparaciones-y-aritmetica)
   - [11.6. if, elif, else y case](#11-6-if-elif-else-y-case)
   - [11.7. Bucles for, while y lectura línea a línea](#11-7-bucles-for-while-y-lectura-linea-a-linea)
   - [11.8. Funciones, local y valores de retorno](#11-8-funciones-local-y-valores-de-retorno)
   - [11.9. Arrays indexados y asociativos](#11-9-arrays-indexados-y-asociativos)
   - [11.10. Sustitución de comandos y sustitución de procesos](#11-10-sustitucion-de-comandos-y-sustitucion-de-procesos)
12. **Bash robusto y automatización**
   - [12.1. Estados de salida, &&, ||, ; y agrupación](#12-1-estados-de-salida-yy-y-agrupacion)
   - [12.2. set -euo pipefail: utilidad y límites](#12-2-set-euo-pipefail-utilidad-y-limites)
   - [12.3. trap y limpieza al salir](#12-3-trap-y-limpieza-al-salir)
   - [12.4. Archivos temporales con mktemp](#12-4-archivos-temporales-con-mktemp)
   - [12.5. Opciones de línea de comandos con getopts](#12-5-opciones-de-linea-de-comandos-con-getopts)
   - [12.6. Logs, depuración y ShellCheck](#12-6-logs-depuracion-y-shellcheck)
   - [12.7. Automatización con cron](#12-7-automatizacion-con-cron)
   - [12.8. Timers de systemd](#12-8-timers-de-systemd)
   - [12.9. Patrón de un script mantenible](#12-9-patron-de-un-script-mantenible)

---


<a id="11-bash-scripting-fundamentos"></a>

# 11. Bash scripting: fundamentos

Bash scripting permite convertir secuencias repetitivas de terminal en programas pequeños y automatizaciones. No sustituye a Python o C++ para cualquier problema: destaca al orquestar comandos, manipular archivos, preparar entornos y conectar herramientas. Los ejemplos grandes se dejarán como `TODO`, pero la hoja incluye fragmentos cortos suficientes para entender sintaxis y comportamiento.

## Bibliografía y enlaces de interés

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Referencia principal de sintaxis, expansiones, condicionales, arrays, funciones y builtins.
- [GNU Bash — Shell Expansions](https://www.gnu.org/software/bash/manual/html_node/Shell-Expansions.html) — Explica el orden de expansiones, comillas y sustituciones.
- [ShellCheck](https://www.shellcheck.net/) — Analizador estático para detectar errores y malas prácticas habituales en scripts shell.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC11["11. Bash scripting: fundamentos"]
    L --> SEC11
    SEC11 --> A11_1["11.1. Shebang, permisos y<br/>formas de ejecutar un script"]
    SEC11 --> A11_2["11.2. Variables, comillas y expansiones"]
    SEC11 --> A11_3["11.3. Parámetros posicionales: $0, $1, $#, $@ y $?"]
    SEC11 --> A11_4["11.4. Leer entrada con read"]
    SEC11 --> A11_5["11.5. Tests, [[ ]], comparaciones y aritmética"]
    SEC11 --> A11_6["11.6. if, elif, else y case"]
    SEC11 --> A11_7["11.7. Bucles for, while y lectura línea a línea"]
    SEC11 --> A11_8["11.8. Funciones, local y valores de retorno"]
    SEC11 --> A11_9["11.9. Arrays indexados y asociativos"]
    SEC11 --> A11_10["11.10. Sustitución de comandos<br/>y sustitución de procesos"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC11 section;
    class A11_1 item;
    class A11_2 item;
    class A11_3 item;
    class A11_4 item;
    class A11_5 item;
    class A11_6 item;
    class A11_7 item;
    class A11_8 item;
    class A11_9 item;
    class A11_10 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-bash-scripting-fundamentos" "Ir al apartado 11"
    click A11_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-1-shebang-permisos-y-formas-de-ejecutar-un-script" "Ir a 11.1"
    click A11_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-2-variables-comillas-y-expansiones" "Ir a 11.2"
    click A11_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-3-parametros-posicionales-0-1-y" "Ir a 11.3"
    click A11_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-4-leer-entrada-con-read" "Ir a 11.4"
    click A11_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-5-tests-comparaciones-y-aritmetica" "Ir a 11.5"
    click A11_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-6-if-elif-else-y-case" "Ir a 11.6"
    click A11_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-7-bucles-for-while-y-lectura-linea-a-linea" "Ir a 11.7"
    click A11_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-8-funciones-local-y-valores-de-retorno" "Ir a 11.8"
    click A11_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-9-arrays-indexados-y-asociativos" "Ir a 11.9"
    click A11_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#11-10-sustitucion-de-comandos-y-sustitucion-de-procesos" "Ir a 11.10"
```

<a id="11-1-shebang-permisos-y-formas-de-ejecutar-un-script"></a>

## 11.1. Shebang, permisos y formas de ejecutar un script

Script mínimo:

```bash
#!/usr/bin/env bash
printf 'Hola desde Bash\n'
```

Puede ejecutarse explícitamente:

```bash
bash script.sh
```

o como programa si tiene permiso de ejecución:

```bash
chmod +x script.sh
./script.sh
```

El shebang indica qué intérprete debe usar el sistema cuando el archivo se ejecuta directamente. `#!/usr/bin/env bash` busca Bash en el entorno; `#!/bin/bash` fija una ruta concreta. La elección depende del contexto de despliegue.

---

<a id="11-2-variables-comillas-y-expansiones"></a>

## 11.2. Variables, comillas y expansiones

Asignación sin espacios alrededor de `=`:

```bash
nombre="Ada"
printf 'Hola %s\n' "$nombre"
```

Regla muy importante: **citar expansiones cuando se desea que el resultado sea un único argumento**.

```bash
cp -- "$origen" "$destino"
```

Comillas simples no expanden `$variables`; dobles sí. Sin comillas, Bash puede realizar división de palabras y globbing sobre el resultado, provocando fallos con espacios o comodines.

---

<a id="11-3-parametros-posicionales-0-1-y"></a>

## 11.3. Parámetros posicionales: $0, $1, $#, $@ y $?

Un script recibe argumentos:

```bash
#!/usr/bin/env bash
printf 'Script: %s\n' "$0"
printf 'Primer argumento: %s\n' "$1"
printf 'Número de argumentos: %s\n' "$#"
```

`"$@"` representa los argumentos conservando sus límites y es normalmente la expansión correcta al reenviarlos:

```bash
otro_comando "$@"
```

`$?` contiene el estado de salida de la última orden. Un valor `0` representa éxito por convención; valores distintos indican algún tipo de fallo o condición no exitosa.

---

<a id="11-4-leer-entrada-con-read"></a>

## 11.4. Leer entrada con read

Ejemplo sencillo:

```bash
read -r -p "Nombre del proyecto: " nombre
printf 'Proyecto: %s\n' "$nombre"
```

`-r` evita que barras invertidas se interpreten de forma inesperada en muchos casos.

Los scripts automatizados deberían depender lo menos posible de preguntas interactivas si se pretende ejecutarlos desde CI, cron o systemd. Una buena interfaz suele combinar argumentos/opciones con prompts solo cuando corresponde.

---

<a id="11-5-tests-comparaciones-y-aritmetica"></a>

## 11.5. Tests, [[ ]], comparaciones y aritmética

Bash ofrece `[[ ... ]]` para condiciones:

```bash
if [[ -f "$archivo" ]]; then
    echo "Existe y es un archivo"
fi
```

Pruebas frecuentes: `-f` archivo, `-d` directorio, `-e` existe, `-n` cadena no vacía.

Para aritmética:

```bash
(( contador += 1 ))
if (( contador > 10 )); then
    echo "Más de diez"
fi
```

No se deben mezclar sin entender operadores de comparación de cadenas y números.

---

<a id="11-6-if-elif-else-y-case"></a>

## 11.6. if, elif, else y case

Condicional típico:

```bash
if [[ "$modo" == "debug" ]]; then
    echo "Depuración"
elif [[ "$modo" == "release" ]]; then
    echo "Producción"
else
    echo "Modo desconocido" >&2
fi
```

`case` es muy legible cuando una variable puede tomar varias opciones:

```bash
case "$1" in
  start) echo "Iniciar" ;;
  stop)  echo "Detener" ;;
  *)     echo "Uso: $0 {start|stop}" >&2 ;;
esac
```

---

<a id="11-7-bucles-for-while-y-lectura-linea-a-linea"></a>

## 11.7. Bucles for, while y lectura línea a línea

Recorrer argumentos:

```bash
for archivo in "$@"; do
    printf '%s\n' "$archivo"
done
```

Bucle while:

```bash
while IFS= read -r linea; do
    printf '%s\n' "$linea"
done < archivo.txt
```

Evita patrones frágiles como `for x in $(cat archivo)` cuando las líneas pueden contener espacios o caracteres especiales.

---

<a id="11-8-funciones-local-y-valores-de-retorno"></a>

## 11.8. Funciones, local y valores de retorno

Funciones permiten estructurar scripts:

```bash
saludar() {
    local nombre=$1
    printf 'Hola %s\n' "$nombre"
}
```

`return` devuelve un **estado numérico**, no una cadena arbitraria. Para producir datos se usa normalmente `stdout` y se captura si es necesario.

Mantener variables locales reduce colisiones en scripts medianos.

---

<a id="11-9-arrays-indexados-y-asociativos"></a>

## 11.9. Arrays indexados y asociativos

Array indexado:

```bash
archivos=(uno.txt dos.txt "tres cuatro.txt")
for f in "${archivos[@]}"; do
    echo "$f"
done
```

Bash también admite arrays asociativos con `declare -A`. Son útiles para scripts de configuración sencillos, pero si la estructura de datos empieza a ser compleja puede ser más mantenible pasar a Python. Consulta la hoja [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) para programación general con estructuras más ricas.

---

<a id="11-10-sustitucion-de-comandos-y-sustitucion-de-procesos"></a>

## 11.10. Sustitución de comandos y sustitución de procesos

Capturar salida:

```bash
fecha=$(date +%F)
```

La sustitución de procesos permite presentar la salida de un comando como si fuera un archivo en sistemas compatibles:

```bash
diff <(sort a.txt) <(sort b.txt)
```

Estas técnicas son potentes, pero pueden ocultar errores si se encadenan demasiadas operaciones en una sola línea. En scripts mantenibles es preferible dividir pasos y comprobar estados cuando el fallo importa.

---

## Recursos previstos del apartado

- **Código grande:** `TODO` — Script de organización/backup configurable usando argumentos, funciones, arrays y validación.
- **Imagen:** `TODO` — Flujo argumentos → validación → lógica → comandos → estado de salida.
- **Vídeo:** `TODO` — Construcción progresiva de un script desde 3 comandos manuales hasta función reutilizable.

---


<a id="12-bash-robusto-y-automatizacion"></a>

# 12. Bash robusto y automatización

Un script útil debe fallar de manera comprensible, limpiar temporales, aceptar opciones y poder ejecutarse sin intervención cuando corresponde. Este apartado introduce composición con estados de salida, `set -euo pipefail` con sus matices, `trap`, `mktemp`, `getopts`, depuración, ShellCheck y planificadores como cron o timers de systemd.

## Bibliografía y enlaces de interés

- [GNU Bash — The Set Builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html) — Referencia oficial para opciones como `-e` y `-u`.
- [GNU Bash — Bourne Shell Builtins](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html) — Incluye `trap`, `getopts` y otros builtins clave.
- [crontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html) — Formato y semántica de tablas cron.
- [systemd.timer manual](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) — Documentación oficial de temporizadores systemd.
- [ShellCheck Wiki](https://www.shellcheck.net/wiki/) — Explicaciones de diagnósticos comunes de ShellCheck.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC12["12. Bash robusto y automatización"]
    L --> SEC12
    SEC12 --> A12_1["12.1. Estados de salida, &&, ||, ; y agrupación"]
    SEC12 --> A12_2["12.2. set -euo pipefail: utilidad y límites"]
    SEC12 --> A12_3["12.3. trap y limpieza al salir"]
    SEC12 --> A12_4["12.4. Archivos temporales con mktemp"]
    SEC12 --> A12_5["12.5. Opciones de línea de comandos con getopts"]
    SEC12 --> A12_6["12.6. Logs, depuración y ShellCheck"]
    SEC12 --> A12_7["12.7. Automatización con cron"]
    SEC12 --> A12_8["12.8. Timers de systemd"]
    SEC12 --> A12_9["12.9. Patrón de un script mantenible"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC12 section;
    class A12_1 item;
    class A12_2 item;
    class A12_3 item;
    class A12_4 item;
    class A12_5 item;
    class A12_6 item;
    class A12_7 item;
    class A12_8 item;
    class A12_9 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-bash-robusto-y-automatizacion" "Ir al apartado 12"
    click A12_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-1-estados-de-salida-yy-y-agrupacion" "Ir a 12.1"
    click A12_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-2-set-euo-pipefail-utilidad-y-limites" "Ir a 12.2"
    click A12_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-3-trap-y-limpieza-al-salir" "Ir a 12.3"
    click A12_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-4-archivos-temporales-con-mktemp" "Ir a 12.4"
    click A12_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-5-opciones-de-linea-de-comandos-con-getopts" "Ir a 12.5"
    click A12_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-6-logs-depuracion-y-shellcheck" "Ir a 12.6"
    click A12_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-7-automatizacion-con-cron" "Ir a 12.7"
    click A12_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-8-timers-de-systemd" "Ir a 12.8"
    click A12_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5)#12-9-patron-de-un-script-mantenible" "Ir a 12.9"
```

<a id="12-1-estados-de-salida-yy-y-agrupacion"></a>

## 12.1. Estados de salida, &&, ||, ; y agrupación

Bash compone órdenes según su resultado:

```bash
mkdir -p build && cd build
comando || echo "Falló" >&2
```

`&&` ejecuta la derecha si la izquierda tuvo éxito; `||`, si falló. `;` ejecuta la siguiente independientemente del estado.

Un subshell `( ... )` aísla cambios como `cd` o variables; un grupo `{ ...; }` trabaja en la shell actual.

---

<a id="12-2-set-euo-pipefail-utilidad-y-limites"></a>

## 12.2. set -euo pipefail: utilidad y límites

Es común encontrar:

```bash
set -euo pipefail
```

- `-e`: intenta abortar ante ciertos fallos no controlados.
- `-u`: trata variables no definidas como error en muchos contextos.
- `pipefail`: hace que un pipeline refleje fallos de componentes anteriores.

No debe verse como un “modo seguro mágico”. `-e` tiene excepciones y contextos sutiles. Los fallos esperados deben tratarse explícitamente con `if`, `||` u otra lógica.

---

<a id="12-3-trap-y-limpieza-al-salir"></a>

## 12.3. trap y limpieza al salir

`trap` registra acciones ante señales o salida:

```bash
tmp=$(mktemp)
trap 'rm -f "$tmp"' EXIT
```

Así se limpia el temporal tanto en salida normal como en muchos errores. También pueden manejarse `INT` o `TERM` cuando un script necesita liberar recursos antes de terminar.

Los traps deben ser simples y previsibles; una rutina de limpieza compleja puede generar nuevos errores durante una situación ya excepcional.

---

<a id="12-4-archivos-temporales-con-mktemp"></a>

## 12.4. Archivos temporales con mktemp

Evita nombres previsibles como `/tmp/mi_script.tmp`. `mktemp` crea archivos/directorios con nombres únicos y permisos apropiados:

```bash
tmpdir=$(mktemp -d)
trap 'rm -rf -- "$tmpdir"' EXIT
```

El borrado recursivo es aceptable aquí solo porque `tmpdir` proviene directamente de `mktemp` y se cita correctamente. En scripts reales conviene validar cualquier variable utilizada en operaciones destructivas.

---

<a id="12-5-opciones-de-linea-de-comandos-con-getopts"></a>

## 12.5. Opciones de línea de comandos con getopts

`getopts` permite procesar opciones cortas de forma estructurada:

```bash
while getopts ':o:v' opt; do
  case "$opt" in
    o) salida=$OPTARG ;;
    v) verbose=1 ;;
    *) exit 2 ;;
  esac
done
```

Para interfaces complejas con subcomandos y opciones largas puede convenir otra estrategia o un lenguaje con una librería de CLI más rica.

---

<a id="12-6-logs-depuracion-y-shellcheck"></a>

## 12.6. Logs, depuración y ShellCheck

Para depurar:

```bash
bash -n script.sh   # sintaxis
bash -x script.sh   # traza
shellcheck script.sh
```

Una función de log sencilla puede añadir timestamp y escribir en `stderr`. No se deben imprimir secretos ni tokens al activar trazas; `set -x` puede revelar expansiones sensibles.

ShellCheck no sustituye a pruebas, pero detecta numerosas fuentes de bugs como variables sin comillas, globbing inesperado o usos no portables.

---

<a id="12-7-automatizacion-con-cron"></a>

## 12.7. Automatización con cron

Cron ejecuta tareas según un calendario. Una entrada conceptual:

```cron
30 2 * * * /home/ivan/.local/bin/backup >> /home/ivan/logs/backup.log 2>&1
```

El entorno de cron suele ser más limitado que tu terminal interactiva. Por eso los scripts deben usar rutas claras, definir lo necesario y no depender de aliases o de un `.bashrc` interactivo.

Siempre debe decidirse qué ocurre con la salida y los errores.

---

<a id="12-8-timers-de-systemd"></a>

## 12.8. Timers de systemd

Un `.timer` puede activar una unidad `.service` y ofrece integración con systemd, journal y dependencias. Es especialmente útil para tareas administradas por el sistema.

Conceptualmente:

```text
mi-tarea.timer ──activa──> mi-tarea.service ──ejecuta──> script/programa
```

No reemplaza cron en todos los casos, pero suele ser más observable mediante `systemctl` y `journalctl`.

---

<a id="12-9-patron-de-un-script-mantenible"></a>

## 12.9. Patrón de un script mantenible

Un script mediano puede organizarse así:

```text
1. shebang y opciones
2. constantes/configuración
3. funciones
4. parseo de argumentos
5. validación previa
6. ejecución principal
7. cleanup/traps
8. estados de salida claros
```

Cuando aparecen estructuras complejas, concurrencia, JSON avanzado, APIs grandes o pruebas extensas, probablemente convenga mover la lógica principal a [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) y dejar Bash como capa de orquestación.

---

## Recursos previstos del apartado

- **Código grande:** `TODO` — Automatizador robusto con `getopts`, `mktemp`, `trap`, logs y modo `--dry-run`.
- **Vídeo:** `TODO` — Comparar un script frágil con una versión revisada por ShellCheck y control de errores.

---


---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Linux (6) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6))

La siguiente página comienza con:

- **13. Herramientas de desarrollo en Linux**
- [13.1. Paquetes de desarrollo y build-essential](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6)#13-1-paquetes-de-desarrollo-y-build-essential)

[⬆️ Volver al índice de esta página](#indice-linux-5)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
