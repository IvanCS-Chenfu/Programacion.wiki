<a id="inicio-linux-7"></a>

# Linux (7)

> Continuación de la hoja **Linux**. Esta página reúne los apartados **14–15** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
- [Volver a Linux (2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2))
- [Volver a Linux (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3))
- [Volver a Linux (4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(4))
- [Volver a Linux (5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(5))
- [Volver a Linux (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6))

---

<a id="indice-linux-7"></a>

## 📑 Índice de esta página

14. [Ejercicios y práctica integradora de Linux](#14-ejercicios-y-practica-integradora-de-linux)
   - [14.1. Ejercicios de terminal y archivos](#14-1-ejercicios-de-terminal-y-archivos)
   - [14.2. Ejercicios de Bash](#14-2-ejercicios-de-bash)
   - [14.3. Ejercicios de sistema y diagnóstico](#14-3-ejercicios-de-sistema-y-diagnostico)
   - [14.4. Ejercicios de Git y GitHub](#14-4-ejercicios-de-git-y-github)
   - [14.5. Práctica integradora: preparar y mantener un entorno reproducible](#14-5-practica-integradora-preparar-y-mantener-un-entorno-reproducible)
15. [Resumen, recursos previstos y conexiones](#15-resumen-recursos-previstos-y-conexiones)
   - [15.1. Modelo mental de trabajo en Linux](#15-1-modelo-mental-de-trabajo-en-linux)
   - [15.2. Referencia rápida de comandos por objetivo](#15-2-referencia-rapida-de-comandos-por-objetivo)
   - [15.3. Inventario de códigos, imágenes y vídeos pendientes](#15-3-inventario-de-codigos-imagenes-y-videos-pendientes)
   - [15.4. Conexiones con C++ y Python](#15-4-conexiones-con-c-y-python)
   - [15.5. Siguientes pasos recomendados](#15-5-siguientes-pasos-recomendados)

---

<a id="14-ejercicios-y-practica-integradora-de-linux"></a>

# 14. Ejercicios y práctica integradora de Linux

Los ejercicios deben obligar a combinar conceptos, no a repetir una lista de comandos de memoria. Se plantean tareas progresivas y una práctica integradora donde el lector prepara, valida y mantiene un entorno desde terminal. Los códigos completos se crearán más adelante apartado por apartado; aquí queda definido qué debería demostrar cada ejercicio.

## 📚 Bibliografía y enlaces de interés

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Referencia para resolver ejercicios de shell y Bash.
- [Pro Git Book](https://git-scm.com/book/en/v2) — Apoyo para ejercicios de historial, ramas, remotos y recuperación.
- [GitHub Skills](https://skills.github.com/) — Ejercicios interactivos de GitHub sobre repositorios y workflows.

## 🧠 Mapa del apartado 14

```mermaid
flowchart LR
    SEC["14. Ejercicios y práctica integradora de Linux"]
    SEC --> A14_1["14.1. Ejercicios de terminal y archivos"]
    click A14_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#14-1-ejercicios-de-terminal-y-archivos" "Ir a 14.1"
    SEC --> A14_2["14.2. Ejercicios de Bash"]
    click A14_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#14-2-ejercicios-de-bash" "Ir a 14.2"
    SEC --> A14_3["14.3. Ejercicios de sistema y diagnóstico"]
    click A14_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#14-3-ejercicios-de-sistema-y-diagnostico" "Ir a 14.3"
    SEC --> A14_4["14.4. Ejercicios de Git y GitHub"]
    click A14_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#14-4-ejercicios-de-git-y-github" "Ir a 14.4"
    SEC --> A14_5["14.5. Práctica integradora: preparar y mantener un entorno reproducible"]
    click A14_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#14-5-practica-integradora-preparar-y-mantener-un-entorno-reproducible" "Ir a 14.5"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#14-ejercicios-y-practica-integradora-de-linux" "Ir al apartado 14"
```

<a id="14-1-ejercicios-de-terminal-y-archivos"></a>

## 14.1. Ejercicios de terminal y archivos

Propuestas:

1. Crear un árbol `proyecto/{src,include,docs,logs}` usando una sola orden con expansión de llaves.
2. Generar varios archivos, moverlos y crear un enlace simbólico.
3. Encontrar todos los `.log` modificados recientemente y listar su tamaño.
4. Construir un pipeline que cuente cuántas líneas contienen `ERROR` por archivo.
5. Explicar antes de ejecutar qué rutas afectará un comodín determinado.

El criterio de evaluación debe incluir **seguridad y explicación**, no solo que la orden produzca una salida.

---

<a id="14-2-ejercicios-de-bash"></a>

## 14.2. Ejercicios de Bash

Propuestas:

- script que valide que recibe un directorio;
- recorrer archivos conservando espacios en nombres;
- aceptar `-o` para directorio de salida y `-v` para verbose;
- crear temporales con `mktemp` y limpiarlos con `trap`;
- devolver códigos de salida diferentes para uso incorrecto y fallo de procesamiento;
- ejecutar ShellCheck y justificar los cambios aplicados.

El script grande definitivo queda como `TODO` para la fase posterior de códigos.

---

<a id="14-3-ejercicios-de-sistema-y-diagnostico"></a>

## 14.3. Ejercicios de sistema y diagnóstico

Escenarios guiados:

- una partición se está llenando: usar `df` y `du` para localizar la causa;
- un servicio no arranca: `systemctl status` y `journalctl`;
- un puerto no responde: comprobar proceso, socket y ruta de red;
- un proceso no termina: identificar PID y escalar de `TERM` a otras medidas solo si corresponde;
- un script funciona en terminal pero no en cron: comparar entorno y rutas.

Los escenarios enseñan método de diagnóstico, no recetas aisladas.

---

<a id="14-4-ejercicios-de-git-y-github"></a>

## 14.4. Ejercicios de Git y GitHub

La teoría de Git y GitHub se desarrolla en la hoja lógica [Git](https://github.com/IvanCS-Chenfu/Programacion/wiki/Git). Aquí se propone únicamente una práctica transversal desde el entorno Linux.

Secuencia recomendada:

1. crear repositorio y varios commits coherentes;
2. abrir dos ramas que modifiquen la misma zona y provocar un conflicto controlado;
3. resolver y explicar el resultado;
4. usar `revert` para deshacer un commit publicado;
5. practicar `rebase` en una rama local de laboratorio;
6. recuperar un commit con `reflog`;
7. publicar en GitHub, abrir PR y ejecutar un workflow mínimo.

El repositorio de práctica debe diseñarse para que los errores sean recuperables y no contenga datos reales del usuario.

---

<a id="14-5-practica-integradora-preparar-y-mantener-un-entorno-reproducible"></a>

## 14.5. Práctica integradora: preparar y mantener un entorno reproducible

Proyecto propuesto: crear una herramienta Bash que prepare un pequeño entorno de trabajo sin instalar componentes peligrosos ni modificar configuración global sin permiso.

Debe incluir:

```text
- validación de dependencias
- creación de estructura de directorios
- archivo de configuración de ejemplo
- logs
- opciones --dry-run y --verbose
- cleanup de temporales
- comprobaciones de error
- repositorio Git con ramas y PR
- workflow de GitHub Actions que ejecute validaciones básicas
```

El script completo, capturas y vídeo se crearán posteriormente. La wiki documentará cada decisión cuando exista el recurso real.

---

## Recursos previstos del apartado

- **Código:** `TODO` — Colección de ejercicios y práctica integradora.
- **Imágenes:** `TODO` — Capturas de resultados de ejercicios seleccionados.
- **Vídeo:** `TODO` — Recorrido dla práctica integradora desde terminal hasta PR y CI.

---


<a id="15-resumen-recursos-previstos-y-conexiones"></a>

# 15. Resumen, recursos previstos y conexiones

Este último apartado sirve como referencia rápida y como mapa hacia otras hojas de Programación. No sustituye a las explicaciones anteriores: resume el modelo mental y deja inventariados los recursos grandes que deberán crearse en futuras iteraciones.

## 📚 Bibliografía y enlaces de interés

- [GNU manuals](https://www.gnu.org/manual/) — Índice general de manuales GNU para Bash, Coreutils, Grep, Findutils, Make y otras herramientas.
- [Linux man-pages](https://man7.org/linux/man-pages/) — Referencia web de muchas páginas de manual de Linux.
- [Git Documentation](https://git-scm.com/docs) — Índice oficial de comandos Git.
- [GitHub Docs](https://docs.github.com/) — Documentación oficial de GitHub.

## 🧠 Mapa del apartado 15

```mermaid
flowchart LR
    SEC["15. Resumen, recursos previstos y conexiones"]
    SEC --> A15_1["15.1. Modelo mental de trabajo en Linux"]
    click A15_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-1-modelo-mental-de-trabajo-en-linux" "Ir a 15.1"
    SEC --> A15_2["15.2. Referencia rápida de comandos por objetivo"]
    click A15_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-2-referencia-rapida-de-comandos-por-objetivo" "Ir a 15.2"
    SEC --> A15_3["15.3. Inventario de códigos, imágenes y vídeos pendientes"]
    click A15_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-3-inventario-de-codigos-imagenes-y-videos-pendientes" "Ir a 15.3"
    SEC --> A15_4["15.4. Conexiones con C++ y Python"]
    click A15_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-4-conexiones-con-c-y-python" "Ir a 15.4"
    SEC --> A15_5["15.5. Siguientes pasos recomendados"]
    click A15_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-5-siguientes-pasos-recomendados" "Ir a 15.5"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-resumen-recursos-previstos-y-conexiones" "Ir al apartado 15"
```

<a id="15-1-modelo-mental-de-trabajo-en-linux"></a>

## 15.1. Modelo mental de trabajo en Linux

Una sesión de trabajo puede pensarse como capas conectadas:

```text
rutas/archivos
   ↓
comandos y flujos
   ↓
permisos/procesos
   ↓
red/servicios
   ↓
Bash y automatización
   ↓
herramientas de desarrollo
   ↓
Git y GitHub
```

Cuando algo falla, identificar la capa correcta reduce pruebas al azar. Un “comando no encontrado” apunta antes a instalación/$PATH que a permisos de archivo; un servicio activo pero inaccesible puede requerir revisar socket/red/firewall.

---

<a id="15-2-referencia-rapida-de-comandos-por-objetivo"></a>

## 15.2. Referencia rápida de comandos por objetivo

| Objetivo | Comandos de partida |
|---|---|
| Dónde estoy | `pwd`, `ls`, `cd` |
| Archivos | `cp`, `mv`, `rm`, `file`, `stat` |
| Buscar | `grep`, `find`, `type`, `command -v` |
| Texto | `less`, `head`, `tail`, `sort`, `uniq`, `cut`, `tee` |
| Permisos | `id`, `chmod`, `chown`, `sudo` |
| Procesos | `ps`, `top`, `jobs`, `kill` |
| Espacio | `df`, `du`, `lsblk` |
| Paquetes | `apt`, `dpkg` |
| Red | `ip`, `ss`, `ping`, `ssh`, `rsync` |
| Servicios | `systemctl`, `journalctl` |
| Shell | `env`, `export`, `source`, `.bashrc` |
| Git | `status`, `diff`, `add`, `commit`, `switch`, `merge`, `fetch`, `push` |

La tabla indica **por dónde empezar**, no todas las opciones de cada herramienta.

---

<a id="15-3-inventario-de-codigos-imagenes-y-videos-pendientes"></a>

## 15.3. Inventario de códigos, imágenes y vídeos pendientes

Los recursos grandes no se incluyen todavía. Se crearán en iteraciones posteriores y solo entonces se enlazarán al repositorio `Programacion`.

Prioridad sugerida:

1. visual de filesystem/rutas;
2. laboratorio de pipes y logs;
3. script Bash robusto;
4. servicio systemd de demostración;
5. proyecto de diagnóstico con GDB/strace;
6. repositorio Git didáctico con conflictos y reflog;
7. proyecto GitHub con PR y Actions;
8. práctica integradora.

Hasta que exista cada archivo real, la wiki mantiene `TODO` en lugar de inventar enlaces.

---

<a id="15-4-conexiones-con-c-y-python"></a>

## 15.4. Conexiones con C++ y Python

Linux proporciona el entorno desde el que se ejecutan compiladores e intérpretes, pero los lenguajes se estudian en sus hojas propias:

- [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp) — sintaxis, tipos, funciones, memoria, clases y demás contenido del lenguaje. Desde Linux solo se explican herramientas como `g++`, build y depuración.
- [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) — sintaxis, estructuras, módulos y programación Python. Desde Linux se explica cómo localizar/ejecutar el intérprete y cómo encaja en `$PATH`.

La idea es evitar duplicación: una referencia interna debe llevar al lector al lugar donde el concepto se explica de verdad.

---

<a id="15-5-siguientes-pasos-recomendados"></a>

## 15.5. Siguientes pasos recomendados

Tras completar esta hoja, el lector debería poder:

- moverse por un Ubuntu/Linux sin depender de interfaz gráfica;
- construir pipelines y encontrar información en logs/archivos;
- entender permisos, procesos y servicios básicos;
- configurar su entorno Bash sin llenar `.bashrc` de efectos secundarios;
- escribir scripts Bash razonablemente robustos;
- usar herramientas de desarrollo desde terminal;
- trabajar con Git local y remoto;
- colaborar en GitHub y comprender un workflow de Actions.

La siguiente fase del proyecto será sustituir los `TODO` por códigos, imágenes y vídeos reales, revisando cada apartado de forma individual.

---

## Recursos previstos del apartado

- **Código:** `TODO` — Todos los recursos se enlazarán únicamente cuando existan en el repositorio.

---


---

[⬆️ Volver al índice de esta página](#indice-linux-7)  
[🏠 Volver al índice principal de Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#indice)
