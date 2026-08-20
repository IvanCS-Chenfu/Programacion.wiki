<a id="inicio-linux-7"></a>

# Linux (7)

> Continuación de la hoja **Linux**. Esta página desarrolla los apartados **15 a 17**.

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

15. **GitHub: colaboración, autenticación y automatización**
   - [15.1. Git frente a GitHub](#15-1-git-frente-a-github)
   - [15.2. Autenticación: SSH y tokens](#15-2-autenticacion-ssh-y-tokens)
   - [15.3. Crear un remoto y publicar una rama](#15-3-crear-un-remoto-y-publicar-una-rama)
   - [15.4. Forks y pull requests](#15-4-forks-y-pull-requests)
   - [15.5. Issues, revisiones y organización del trabajo](#15-5-issues-revisiones-y-organizacion-del-trabajo)
   - [15.6. Tags y Releases](#15-6-tags-y-releases)
   - [15.7. Qué es GitHub Actions](#15-7-que-es-github-actions)
   - [15.8. Workflow YAML mínimo](#15-8-workflow-yaml-minimo)
   - [15.9. Secrets, permisos y seguridad de Actions](#15-9-secrets-permisos-y-seguridad-de-actions)
16. **Ejercicios y proyecto final de Linux**
   - [16.1. Ejercicios de terminal y archivos](#16-1-ejercicios-de-terminal-y-archivos)
   - [16.2. Ejercicios de Bash](#16-2-ejercicios-de-bash)
   - [16.3. Ejercicios de sistema y diagnóstico](#16-3-ejercicios-de-sistema-y-diagnostico)
   - [16.4. Ejercicios de Git y GitHub](#16-4-ejercicios-de-git-y-github)
   - [16.5. Proyecto final: preparar y mantener un entorno reproducible](#16-5-proyecto-final-preparar-y-mantener-un-entorno-reproducible)
17. **Resumen, recursos previstos y conexiones**
   - [17.1. Modelo mental de trabajo en Linux](#17-1-modelo-mental-de-trabajo-en-linux)
   - [17.2. Referencia rápida de comandos por objetivo](#17-2-referencia-rapida-de-comandos-por-objetivo)
   - [17.3. Inventario de códigos, imágenes y vídeos pendientes](#17-3-inventario-de-codigos-imagenes-y-videos-pendientes)
   - [17.4. Conexiones con C++ y Python](#17-4-conexiones-con-c-y-python)
   - [17.5. Siguientes pasos recomendados](#17-5-siguientes-pasos-recomendados)

---


<a id="15-github-colaboracion-autenticacion-y-automatizacion"></a>

# 15. GitHub: colaboración, autenticación y automatización

GitHub aloja repositorios Git y añade una capa de colaboración: pull requests, issues, releases, permisos, revisiones y automatización. Git y GitHub no son sinónimos: puedes usar Git sin GitHub y GitHub se apoya en Git para el historial. En esta hoja se cubre lo necesario para un flujo completo porque no habrá una hoja separada de GitHub.

## Bibliografía y enlaces de interés

- [GitHub Docs — Get started](https://docs.github.com/en/get-started) — Documentación oficial de conceptos y flujo de trabajo de GitHub.
- [GitHub Docs — Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) — Guía oficial de claves SSH para autenticación.
- [GitHub Docs — Pull requests](https://docs.github.com/en/pull-requests) — Documentación oficial de pull requests y colaboración.
- [GitHub Actions documentation](https://docs.github.com/en/actions) — Referencia oficial para workflows, jobs, steps, runners y automatización.
- [GitHub Docs — Security guides](https://docs.github.com/en/code-security) — Buenas prácticas y herramientas de seguridad relacionadas con repositorios.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC15["15. GitHub: colaboración, autenticación y automatización"]
    L --> SEC15
    SEC15 --> A15_1["15.1. Git frente a GitHub"]
    SEC15 --> A15_2["15.2. Autenticación: SSH y tokens"]
    SEC15 --> A15_3["15.3. Crear un remoto y publicar una rama"]
    SEC15 --> A15_4["15.4. Forks y pull requests"]
    SEC15 --> A15_5["15.5. Issues, revisiones<br/>y organización del trabajo"]
    SEC15 --> A15_6["15.6. Tags y Releases"]
    SEC15 --> A15_7["15.7. Qué es GitHub Actions"]
    SEC15 --> A15_8["15.8. Workflow YAML mínimo"]
    SEC15 --> A15_9["15.9. Secrets, permisos y seguridad de Actions"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC15 section;
    class A15_1 item;
    class A15_2 item;
    class A15_3 item;
    class A15_4 item;
    class A15_5 item;
    class A15_6 item;
    class A15_7 item;
    class A15_8 item;
    class A15_9 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC15 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-github-colaboracion-autenticacion-y-automatizacion" "Ir al apartado 15"
    click A15_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-1-git-frente-a-github" "Ir a 15.1"
    click A15_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-2-autenticacion-ssh-y-tokens" "Ir a 15.2"
    click A15_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-3-crear-un-remoto-y-publicar-una-rama" "Ir a 15.3"
    click A15_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-4-forks-y-pull-requests" "Ir a 15.4"
    click A15_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-5-issues-revisiones-y-organizacion-del-trabajo" "Ir a 15.5"
    click A15_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-6-tags-y-releases" "Ir a 15.6"
    click A15_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-7-que-es-github-actions" "Ir a 15.7"
    click A15_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-8-workflow-yaml-minimo" "Ir a 15.8"
    click A15_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#15-9-secrets-permisos-y-seguridad-de-actions" "Ir a 15.9"
```

<a id="15-1-git-frente-a-github"></a>

## 15.1. Git frente a GitHub

Separación conceptual:

```text
Git    = sistema de control de versiones distribuido
GitHub = plataforma que aloja Git + colaboración + automatización
```

Un commit existe localmente antes de publicarse. Un pull request no es un comando Git: es una entidad de colaboración de GitHub que compara ramas y permite revisión antes de integrar.

---

<a id="15-2-autenticacion-ssh-y-tokens"></a>

## 15.2. Autenticación: SSH y tokens

Para operaciones Git por SSH se registra una **clave pública** en GitHub y se conserva la privada en el equipo. Se puede probar la conectividad siguiendo la documentación oficial.

Para HTTPS, GitHub no utiliza la contraseña normal de la cuenta como autenticación Git; pueden intervenir tokens o gestores de credenciales según el flujo.

Nunca deben guardarse tokens en el repositorio, pegarse en capturas o incluirse en logs/vídeos.

---

<a id="15-3-crear-un-remoto-y-publicar-una-rama"></a>

## 15.3. Crear un remoto y publicar una rama

Si el repositorio local se creó con `git init`, puede conectarse a un remoto:

```bash
git remote add origin URL
git push -u origin main
```

`-u` establece upstream para que futuros `git push`/`git pull` puedan inferir la rama remota según configuración.

Antes de publicar un proyecto existente se debe revisar que no contenga credenciales, archivos enormes o configuraciones privadas.

---

<a id="15-4-forks-y-pull-requests"></a>

## 15.4. Forks y pull requests

Un **fork** crea un repositorio relacionado bajo otra cuenta/organización. Un **pull request (PR)** propone integrar cambios entre ramas o repositorios.

Flujo habitual:

```text
fork/clone → rama → commits → push → PR → revisión → cambios → merge
```

Un PR útil explica el objetivo, el alcance, cómo se probó y cualquier limitación. Los commits siguen siendo Git; la conversación y revisión pertenecen a GitHub.

---

<a id="15-5-issues-revisiones-y-organizacion-del-trabajo"></a>

## 15.5. Issues, revisiones y organización del trabajo

Issues permiten registrar bugs, tareas o propuestas. Las revisiones de PR pueden aprobar, comentar o solicitar cambios.

La wiki no pretende imponer un método de gestión concreto. El principio importante es mantener trazabilidad:

```text
problema → issue (si aplica) → rama/cambios → PR → revisión → merge
```

Las descripciones deberían enlazar contexto y pruebas, no convertirse en mensajes vacíos como “arreglado”.

---

<a id="15-6-tags-y-releases"></a>

## 15.6. Tags y Releases

Git aporta tags; GitHub puede construir una **Release** alrededor de un tag con notas y artefactos descargables.

Una política de versiones puede usar SemVer cuando sea apropiado, pero no todos los proyectos necesitan el mismo esquema. Lo importante es que el tag señale exactamente el commit publicado y que las notas expliquen cambios relevantes.

---

<a id="15-7-que-es-github-actions"></a>

## 15.7. Qué es GitHub Actions

GitHub Actions ejecuta workflows definidos en el repositorio. Conceptos principales:

```text
workflow
 └─ job
     └─ step
         ├─ action reutilizable
         └─ comando shell
```

Un workflow puede reaccionar a `push`, `pull_request`, ejecución manual y otros eventos. Los jobs se ejecutan en runners con un entorno definido.

Aquí se introduce CI/CD sin convertir la hoja en un curso completo de DevOps.

---

<a id="15-8-workflow-yaml-minimo"></a>

## 15.8. Workflow YAML mínimo

Ejemplo conceptual:

```yaml
name: tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Ejecutar tests aquí"
```

Los workflows se guardan bajo `.github/workflows/`. En un proyecto real el step de prueba se sustituirá por el comando del lenguaje/build correspondiente.

La sintaxis completa y las versiones de actions deben verificarse siempre en la documentación actual.

---

<a id="15-9-secrets-permisos-y-seguridad-de-actions"></a>

## 15.9. Secrets, permisos y seguridad de Actions

Los secrets permiten entregar valores sensibles a workflows sin escribirlos directamente en el YAML, pero un workflow puede filtrarlos si ejecuta código malicioso o los imprime.

Buenas prácticas:

- conceder permisos mínimos al `GITHUB_TOKEN`;
- revisar actions de terceros y fijar versiones/commits según política;
- no ejecutar código no confiable con secretos disponibles;
- evitar imprimir variables sensibles;
- revisar especialmente cambios en `.github/workflows/`.

La automatización amplifica tanto buenas como malas configuraciones, por lo que merece revisión de código igual que la aplicación.

---

## Recursos previstos del apartado

- **Repositorio de práctica:** `TODO` — Proyecto GitHub con PR, issue, release y workflow de CI sencillo.
- **Imagen:** `TODO` — Relación Git local ↔ GitHub remoto ↔ PR ↔ Actions.
- **Vídeo:** `TODO` — Crear rama, abrir PR, revisar checks de Actions y fusionar.

---


<a id="16-ejercicios-y-proyecto-final-de-linux"></a>

# 16. Ejercicios y proyecto final de Linux

Los ejercicios deben obligar a combinar conceptos, no a repetir una lista de comandos de memoria. Se plantean tareas progresivas y un proyecto final donde el lector prepara, valida y mantiene un entorno desde terminal. Los códigos completos se crearán más adelante apartado por apartado; aquí queda definido qué debería demostrar cada ejercicio.

## Bibliografía y enlaces de interés

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Referencia para resolver ejercicios de shell y Bash.
- [Pro Git Book](https://git-scm.com/book/en/v2) — Apoyo para ejercicios de historial, ramas, remotos y recuperación.
- [GitHub Skills](https://skills.github.com/) — Ejercicios interactivos de GitHub sobre repositorios y workflows.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC16["16. Ejercicios y proyecto final de Linux"]
    L --> SEC16
    SEC16 --> A16_1["16.1. Ejercicios de terminal y archivos"]
    SEC16 --> A16_2["16.2. Ejercicios de Bash"]
    SEC16 --> A16_3["16.3. Ejercicios de sistema y diagnóstico"]
    SEC16 --> A16_4["16.4. Ejercicios de Git y GitHub"]
    SEC16 --> A16_5["16.5. Proyecto final: preparar<br/>y mantener un entorno reproducible"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC16 section;
    class A16_1 item;
    class A16_2 item;
    class A16_3 item;
    class A16_4 item;
    class A16_5 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC16 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-ejercicios-y-proyecto-final-de-linux" "Ir al apartado 16"
    click A16_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-1-ejercicios-de-terminal-y-archivos" "Ir a 16.1"
    click A16_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-2-ejercicios-de-bash" "Ir a 16.2"
    click A16_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-3-ejercicios-de-sistema-y-diagnostico" "Ir a 16.3"
    click A16_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-4-ejercicios-de-git-y-github" "Ir a 16.4"
    click A16_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#16-5-proyecto-final-preparar-y-mantener-un-entorno-reproducible" "Ir a 16.5"
```

<a id="16-1-ejercicios-de-terminal-y-archivos"></a>

## 16.1. Ejercicios de terminal y archivos

Propuestas:

1. Crear un árbol `proyecto/{src,include,docs,logs}` usando una sola orden con expansión de llaves.
2. Generar varios archivos, moverlos y crear un enlace simbólico.
3. Encontrar todos los `.log` modificados recientemente y listar su tamaño.
4. Construir un pipeline que cuente cuántas líneas contienen `ERROR` por archivo.
5. Explicar antes de ejecutar qué rutas afectará un comodín determinado.

El criterio de evaluación debe incluir **seguridad y explicación**, no solo que la orden produzca una salida.

---

<a id="16-2-ejercicios-de-bash"></a>

## 16.2. Ejercicios de Bash

Propuestas:

- script que valide que recibe un directorio;
- recorrer archivos conservando espacios en nombres;
- aceptar `-o` para directorio de salida y `-v` para verbose;
- crear temporales con `mktemp` y limpiarlos con `trap`;
- devolver códigos de salida diferentes para uso incorrecto y fallo de procesamiento;
- ejecutar ShellCheck y justificar los cambios aplicados.

El script grande definitivo queda como `TODO` para la fase posterior de códigos.

---

<a id="16-3-ejercicios-de-sistema-y-diagnostico"></a>

## 16.3. Ejercicios de sistema y diagnóstico

Escenarios guiados:

- una partición se está llenando: usar `df` y `du` para localizar la causa;
- un servicio no arranca: `systemctl status` y `journalctl`;
- un puerto no responde: comprobar proceso, socket y ruta de red;
- un proceso no termina: identificar PID y escalar de `TERM` a otras medidas solo si corresponde;
- un script funciona en terminal pero no en cron: comparar entorno y rutas.

Los escenarios enseñan método de diagnóstico, no recetas aisladas.

---

<a id="16-4-ejercicios-de-git-y-github"></a>

## 16.4. Ejercicios de Git y GitHub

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

<a id="16-5-proyecto-final-preparar-y-mantener-un-entorno-reproducible"></a>

## 16.5. Proyecto final: preparar y mantener un entorno reproducible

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

- **Código:** `TODO` — Colección de ejercicios y proyecto final.
- **Imágenes:** `TODO` — Capturas de resultados de ejercicios seleccionados.
- **Vídeo:** `TODO` — Recorrido del proyecto final desde terminal hasta PR y CI.

---


<a id="17-resumen-recursos-previstos-y-conexiones"></a>

# 17. Resumen, recursos previstos y conexiones

Este último apartado sirve como referencia rápida y como mapa hacia otras hojas de Programación. No sustituye a las explicaciones anteriores: resume el modelo mental y deja inventariados los recursos grandes que deberán crearse en futuras iteraciones.

## Bibliografía y enlaces de interés

- [GNU manuals](https://www.gnu.org/manual/) — Índice general de manuales GNU para Bash, Coreutils, Grep, Findutils, Make y otras herramientas.
- [Linux man-pages](https://man7.org/linux/man-pages/) — Referencia web de muchas páginas de manual de Linux.
- [Git Documentation](https://git-scm.com/docs) — Índice oficial de comandos Git.
- [GitHub Docs](https://docs.github.com/) — Documentación oficial de GitHub.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC17["17. Resumen, recursos previstos y conexiones"]
    L --> SEC17
    SEC17 --> A17_1["17.1. Modelo mental de trabajo en Linux"]
    SEC17 --> A17_2["17.2. Referencia rápida de comandos por objetivo"]
    SEC17 --> A17_3["17.3. Inventario de códigos,<br/>imágenes y vídeos pendientes"]
    SEC17 --> A17_4["17.4. Conexiones con C++ y Python"]
    SEC17 --> A17_5["17.5. Siguientes pasos recomendados"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC17 section;
    class A17_1 item;
    class A17_2 item;
    class A17_3 item;
    class A17_4 item;
    class A17_5 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC17 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-resumen-recursos-previstos-y-conexiones" "Ir al apartado 17"
    click A17_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-1-modelo-mental-de-trabajo-en-linux" "Ir a 17.1"
    click A17_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-2-referencia-rapida-de-comandos-por-objetivo" "Ir a 17.2"
    click A17_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-3-inventario-de-codigos-imagenes-y-videos-pendientes" "Ir a 17.3"
    click A17_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-4-conexiones-con-c-y-python" "Ir a 17.4"
    click A17_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(7)#17-5-siguientes-pasos-recomendados" "Ir a 17.5"
```

<a id="17-1-modelo-mental-de-trabajo-en-linux"></a>

## 17.1. Modelo mental de trabajo en Linux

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

<a id="17-2-referencia-rapida-de-comandos-por-objetivo"></a>

## 17.2. Referencia rápida de comandos por objetivo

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

<a id="17-3-inventario-de-codigos-imagenes-y-videos-pendientes"></a>

## 17.3. Inventario de códigos, imágenes y vídeos pendientes

Los recursos grandes no se incluyen todavía. Se crearán en iteraciones posteriores y solo entonces se enlazarán al repositorio `Programacion`.

Prioridad sugerida:

1. visual de filesystem/rutas;
2. laboratorio de pipes y logs;
3. script Bash robusto;
4. servicio systemd de demostración;
5. proyecto de diagnóstico con GDB/strace;
6. repositorio Git didáctico con conflictos y reflog;
7. proyecto GitHub con PR y Actions;
8. proyecto final integrador.

Hasta que exista cada archivo real, la wiki mantiene `TODO` en lugar de inventar enlaces.

---

<a id="17-4-conexiones-con-c-y-python"></a>

## 17.4. Conexiones con C++ y Python

Linux proporciona el entorno desde el que se ejecutan compiladores e intérpretes, pero los lenguajes se estudian en sus hojas propias:

- [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp) — sintaxis, tipos, funciones, memoria, clases y demás contenido del lenguaje. Desde Linux solo se explican herramientas como `g++`, build y depuración.
- [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) — sintaxis, estructuras, módulos y programación Python. Desde Linux se explica cómo localizar/ejecutar el intérprete y cómo encaja en `$PATH`.

La idea es evitar duplicación: una referencia interna debe llevar al lector al lugar donde el concepto se explica de verdad.

---

<a id="17-5-siguientes-pasos-recomendados"></a>

## 17.5. Siguientes pasos recomendados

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

## ⬅️ Volver a las páginas anteriores

- [Volver a Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
- [Volver a Linux (6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(6))

[⬆️ Volver al índice de esta página](#indice-linux-7)
