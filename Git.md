<a id="inicio"></a>

# Git

> Hoja lógica de la subwiki **Programación** dedicada a Git y GitHub: control de versiones, historial, ramas, remotos, colaboración y automatización de flujos de desarrollo.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Programación |
| Tema | Git y GitHub |
| Nivel | Básico → Intermedio → Avanzado |
| Entorno principal | Terminal en Linux, aplicable también a otros sistemas |
| Herramientas | Git, GitHub, SSH, GitHub Actions |
| Aplicaciones | Control de versiones, colaboración, releases, CI y recuperación de cambios |

---

## 🧭 Antes de leer esta página

Conviene manejar una terminal y comprender rutas y archivos. Para ello puede consultarse [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux). Git es multiplataforma: se explica desde terminal porque hace explícito su modelo, no porque dependa de Linux.

---
<a id="indice"></a>

## 📑 Índice

1. [Git: control de versiones desde la terminal](#1-git-control-de-versiones-desde-la-terminal)
   - [1.1. Qué problema resuelve Git y modelo de estados](#1-1-que-problema-resuelve-git-y-modelo-de-estados)
   - [1.2. Instalación y configuración inicial](#1-2-instalacion-y-configuracion-inicial)
   - [1.3. Crear o clonar repositorios: init y clone](#1-3-crear-o-clonar-repositorios-init-y-clone)
   - [1.4. status, add y commit](#1-4-status-add-y-commit)
   - [1.5. diff, log y show](#1-5-diff-log-y-show)
   - [1.6. .gitignore y archivos que no deben versionarse](#1-6-gitignore-y-archivos-que-no-deben-versionarse)
   - [1.7. Ramas: branch, switch y merge](#1-7-ramas-branch-switch-y-merge)
   - [1.8. Conflictos de merge](#1-8-conflictos-de-merge)
   - [1.9. Remotos: remote, fetch, pull y push](#1-9-remotos-remote-fetch-pull-y-push)
   - [1.10. Tags](#1-10-tags)
   - [1.11. stash](#1-11-stash)
   - [1.12. restore, reset y revert](#1-12-restore-reset-y-revert)
   - [1.13. rebase y cherry-pick](#1-13-rebase-y-cherry-pick)
   - [1.14. reflog y recuperación de errores](#1-14-reflog-y-recuperacion-de-errores)
   - [1.15. Buenas prácticas de historial y flujo de trabajo](#1-15-buenas-practicas-de-historial-y-flujo-de-trabajo)

2. [GitHub: colaboración, autenticación y automatización](#2-github-colaboracion-autenticacion-y-automatizacion)
   - [2.1. Git frente a GitHub](#2-1-git-frente-a-github)
   - [2.2. Autenticación: SSH y tokens](#2-2-autenticacion-ssh-y-tokens)
   - [2.3. Crear un remoto y publicar una rama](#2-3-crear-un-remoto-y-publicar-una-rama)
   - [2.4. Forks y pull requests](#2-4-forks-y-pull-requests)
   - [2.5. Issues, revisiones y organización del trabajo](#2-5-issues-revisiones-y-organizacion-del-trabajo)
   - [2.6. Tags y Releases](#2-6-tags-y-releases)
   - [2.7. Qué es GitHub Actions](#2-7-que-es-github-actions)
   - [2.8. Workflow YAML mínimo](#2-8-workflow-yaml-minimo)
   - [2.9. Secrets, permisos y seguridad de Actions](#2-9-secrets-permisos-y-seguridad-de-actions)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    G["Git"]
    G --> S1["1. Git y control de versiones"]
    G --> S2["2. GitHub y colaboración"]
    S1 --> S2
    click S1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-git-control-de-versiones-desde-la-terminal" "Ir a Git"
    click S2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-github-colaboracion-autenticacion-y-automatizacion" "Ir a GitHub"
```

---

<a id="1-git-control-de-versiones-desde-la-terminal"></a>

# 1. Git: control de versiones desde la terminal

Git es una herramienta multiplataforma, no una característica exclusiva de Linux, pero encaja naturalmente en esta hoja porque gran parte del trabajo diario se realiza desde la terminal. El objetivo es comprender el **modelo de estados e historial**, no memorizar una secuencia de `add`/`commit`/`push`. Se estudian repositorios locales, ramas, remotos, recuperación y operaciones avanzadas antes de pasar a GitHub.

## 📚 Bibliografía y enlaces de interés

- [Git Reference](https://git-scm.com/docs) — Documentación oficial de todos los comandos Git.
- [Pro Git Book](https://git-scm.com/book/en/v2) — Libro oficial/gratuito con fundamentos, ramas, remotos, flujos y herramientas avanzadas.
- [git — reset, restore and revert](https://git-scm.com/docs/git) — La documentación general de Git diferencia explícitamente `reset`, `restore` y `revert`.
- [git-rebase Documentation](https://git-scm.com/docs/git-rebase) — Referencia oficial de rebase y resolución/continuación/abortado.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    SEC["1. Git: control de versiones desde la terminal"]
    SEC --> A1_1["1.1. Qué problema resuelve Git y modelo de estados"]
    click A1_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-1-que-problema-resuelve-git-y-modelo-de-estados" "Ir a 1.1"
    SEC --> A1_2["1.2. Instalación y configuración inicial"]
    click A1_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-2-instalacion-y-configuracion-inicial" "Ir a 1.2"
    SEC --> A1_3["1.3. Crear o clonar repositorios: init y clone"]
    click A1_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-3-crear-o-clonar-repositorios-init-y-clone" "Ir a 1.3"
    SEC --> A1_4["1.4. status, add y commit"]
    click A1_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-4-status-add-y-commit" "Ir a 1.4"
    SEC --> A1_5["1.5. diff, log y show"]
    click A1_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-5-diff-log-y-show" "Ir a 1.5"
    SEC --> A1_6["1.6. .gitignore y archivos que no deben versionarse"]
    click A1_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-6-gitignore-y-archivos-que-no-deben-versionarse" "Ir a 1.6"
    SEC --> A1_7["1.7. Ramas: branch, switch y merge"]
    click A1_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-7-ramas-branch-switch-y-merge" "Ir a 1.7"
    SEC --> A1_8["1.8. Conflictos de merge"]
    click A1_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-8-conflictos-de-merge" "Ir a 1.8"
    SEC --> A1_9["1.9. Remotos: remote, fetch, pull y push"]
    click A1_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-9-remotos-remote-fetch-pull-y-push" "Ir a 1.9"
    SEC --> A1_10["1.10. Tags"]
    click A1_10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-10-tags" "Ir a 1.10"
    SEC --> A1_11["1.11. stash"]
    click A1_11 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-11-stash" "Ir a 1.11"
    SEC --> A1_12["1.12. restore, reset y revert"]
    click A1_12 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-12-restore-reset-y-revert" "Ir a 1.12"
    SEC --> A1_13["1.13. rebase y cherry-pick"]
    click A1_13 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-13-rebase-y-cherry-pick" "Ir a 1.13"
    SEC --> A1_14["1.14. reflog y recuperación de errores"]
    click A1_14 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-14-reflog-y-recuperacion-de-errores" "Ir a 1.14"
    SEC --> A1_15["1.15. Buenas prácticas de historial y flujo de trabajo"]
    click A1_15 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-15-buenas-practicas-de-historial-y-flujo-de-trabajo" "Ir a 1.15"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#1-git-control-de-versiones-desde-la-terminal" "Ir al apartado 1"
```

<a id="1-1-que-problema-resuelve-git-y-modelo-de-estados"></a>

## 1.1. Qué problema resuelve Git y modelo de estados

Git registra **snapshots** del proyecto y permite crear historias de cambios, comparar versiones y trabajar en ramas.

Modelo mental inicial:

```text
Working tree
    ↓ git add
Index / staging area
    ↓ git commit
Repositorio local
    ↕ fetch / push
Repositorio remoto
```

`git status` es el comando de orientación principal: indica rama, cambios preparados, no preparados y archivos no seguidos.

---

<a id="1-2-instalacion-y-configuracion-inicial"></a>

## 1.2. Instalación y configuración inicial

En Ubuntu:

```bash
sudo apt install git
git --version
```

Identidad para commits:

```bash
git config --global user.name "Nombre"
git config --global user.email "correo@example.com"
```

Consultar configuración efectiva:

```bash
git config --list --show-origin
```

No conviene copiar configuraciones globales sin entenderlas, especialmente opciones de firma, credenciales, proxies o aliases destructivos.

---

<a id="1-3-crear-o-clonar-repositorios-init-y-clone"></a>

## 1.3. Crear o clonar repositorios: init y clone

Crear un repositorio en una carpeta existente:

```bash
git init
```

Clonar uno remoto:

```bash
git clone URL
```

Clonar descarga historial y configura normalmente un remoto llamado `origin`. `git init` no publica nada por sí solo y no crea automáticamente un repositorio en GitHub.

---

<a id="1-4-status-add-y-commit"></a>

## 1.4. status, add y commit

Flujo básico consciente:

```bash
git status
git add archivo.cpp
git diff --staged
git commit -m "Añade validación de entrada"
```

`git add` prepara **contenido** para el siguiente commit. Si modificas el archivo después de añadirlo, puede haber una versión staged y otra distinta en working tree.

Los commits deben representar cambios coherentes y mensajes que expliquen la intención, no solo “cambios” o “update”.

---

<a id="1-5-diff-log-y-show"></a>

## 1.5. diff, log y show

Inspección antes y después de commits:

```bash
git diff
git diff --staged
git log --oneline --graph --decorate --all
git show HEAD
```

`diff` sin opciones compara normalmente working tree con index; `--staged` compara index con el commit actual. Comprender esta diferencia hace visible el modelo de tres zonas.

---

<a id="1-6-gitignore-y-archivos-que-no-deben-versionarse"></a>

## 1.6. .gitignore y archivos que no deben versionarse

`.gitignore` describe patrones de archivos no seguidos que Git debe ignorar, por ejemplo builds, cachés o archivos generados:

```gitignore
build/
*.log
__pycache__/
```

No sirve para “desversionar mágicamente” un archivo ya trackeado. Tampoco es un sistema de seguridad: un secreto que ya fue committeado puede seguir existiendo en el historial.

---

<a id="1-7-ramas-branch-switch-y-merge"></a>

## 1.7. Ramas: branch, switch y merge

Crear y cambiar a una rama:

```bash
git switch -c feature/nueva-opcion
```

Listar:

```bash
git branch
```

Integrar en otra rama:

```bash
git switch main
git merge feature/nueva-opcion
```

Una rama es esencialmente un nombre móvil que apunta a un commit. Esta idea es más útil que imaginar que Git “copia toda la carpeta” cada vez que creas una rama.

---

<a id="1-8-conflictos-de-merge"></a>

## 1.8. Conflictos de merge

Un conflicto aparece cuando Git no puede decidir automáticamente cómo combinar cambios. El archivo puede contener marcadores:

```text
<<<<<<< HEAD
...
=======
...
>>>>>>> otra-rama
```

El usuario debe editar el contenido final correcto, marcarlo como resuelto con `git add` y completar la operación. No se resuelve un conflicto borrando marcadores al azar: hay que comprender qué intención tenía cada lado.

Si el merge no debe continuar:

```bash
git merge --abort
```

---

<a id="1-9-remotos-remote-fetch-pull-y-push"></a>

## 1.9. Remotos: remote, fetch, pull y push

Consultar remotos:

```bash
git remote -v
```

`fetch` descarga referencias y objetos sin integrar automáticamente en tu rama actual:

```bash
git fetch origin
```

`pull` combina descarga e integración según configuración; `push` publica commits/referencias:

```bash
git push -u origin mi-rama
```

Separar mentalmente `fetch` de la integración ayuda a entender qué cambios vienen del servidor y cuándo afectan a tu rama.

---

<a id="1-10-tags"></a>

## 1.10. Tags

Los tags nombran puntos concretos del historial, normalmente versiones:

```bash
git tag -a v1.0.0 -m "Versión 1.0.0"
git push origin v1.0.0
```

Una rama suele avanzar; un tag de release debería permanecer estable. GitHub puede usar tags como base para Releases, que se estudian en el siguiente apartado principal.

---

<a id="1-11-stash"></a>

## 1.11. stash

`git stash` guarda temporalmente cambios del working tree/index para poder cambiar de contexto:

```bash
git stash push -m "WIP: parser"
git stash list
git stash pop
```

No debe convertirse en un almacén permanente de trabajo olvidado. Para trabajo significativo, una rama y commits claros suelen ser más fáciles de recuperar y compartir.

---

<a id="1-12-restore-reset-y-revert"></a>

## 1.12. restore, reset y revert

Son comandos relacionados con “deshacer”, pero no equivalentes:

- `git restore`: restaura contenido de archivos/index.
- `git reset`: puede mover `HEAD` y modificar index/working tree según el modo.
- `git revert`: crea un nuevo commit que invierte otro commit.

Ejemplos prudentes:

```bash
git restore archivo.txt
git restore --staged archivo.txt
git revert COMMIT
```

`git reset --hard` puede descartar cambios no guardados y debe usarse solo cuando se entiende exactamente qué se perderá.

---

<a id="1-13-rebase-y-cherry-pick"></a>

## 1.13. rebase y cherry-pick

`rebase` reaplica commits sobre una nueva base y puede producir un historial lineal:

```bash
git rebase main
```

Si hay conflicto:

```bash
git rebase --continue
git rebase --abort
```

`cherry-pick` aplica un commit concreto sobre la rama actual:

```bash
git cherry-pick COMMIT
```

Como rebase reescribe commits, debe coordinarse cuidadosamente cuando la historia ya es compartida.

---

<a id="1-14-reflog-y-recuperacion-de-errores"></a>

## 1.14. reflog y recuperación de errores

`reflog` registra movimientos recientes de referencias locales:

```bash
git reflog
```

Puede ayudar a encontrar un commit que “desapareció” tras un reset o rebase. Después de localizar el hash correcto, se puede crear una rama de rescate antes de seguir manipulando el historial:

```bash
git branch rescate HASH
```

La primera reacción ante un error de Git debería ser **no ejecutar más comandos destructivos** hasta entender el estado actual.

---

<a id="1-15-buenas-practicas-de-historial-y-flujo-de-trabajo"></a>

## 1.15. Buenas prácticas de historial y flujo de trabajo

Principios útiles:

- `git status` antes y después de operaciones importantes;
- commits pequeños pero completos;
- revisar `git diff --staged` antes de commit;
- ramas para cambios independientes;
- no versionar secretos ni artefactos generados innecesarios;
- sincronizar antes de una integración importante;
- preferir `revert` sobre reescritura cuando un commit público debe deshacerse de forma trazable.

No existe un único flujo universal. Equipos distintos pueden usar trunk-based development, ramas de features u otras políticas.

---

## Recursos previstos del apartado

- **Código/repositorio de práctica:** `TODO` — Repositorio didáctico con historial preparado para ramas, merge conflict, rebase y recuperación con reflog.
- **Imagen/GIF:** `TODO` — Working tree → staging → commit → remote y movimiento de ramas.
- **Vídeo:** `TODO` — Historia completa: rama, commits, conflicto, merge, revert y rescate con reflog.

---


---

<a id="continuacion"></a>

---

<a id="2-github-colaboracion-autenticacion-y-automatizacion"></a>

# 2. GitHub: colaboración, autenticación y automatización

GitHub aloja repositorios Git y añade una capa de colaboración: pull requests, issues, releases, permisos, revisiones y automatización. Git y GitHub no son sinónimos: puedes usar Git sin GitHub y GitHub se apoya en Git para el historial. En esta hoja se cubre lo necesario para un flujo completo porque no habrá una hoja separada de GitHub.

## 📚 Bibliografía y enlaces de interés

- [GitHub Docs — Get started](https://docs.github.com/en/get-started) — Documentación oficial de conceptos y flujo de trabajo de GitHub.
- [GitHub Docs — Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) — Guía oficial de claves SSH para autenticación.
- [GitHub Docs — Pull requests](https://docs.github.com/en/pull-requests) — Documentación oficial de pull requests y colaboración.
- [GitHub Actions documentation](https://docs.github.com/en/actions) — Referencia oficial para workflows, jobs, steps, runners y automatización.
- [GitHub Docs — Security guides](https://docs.github.com/en/code-security) — Buenas prácticas y herramientas de seguridad relacionadas con repositorios.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    SEC["2. GitHub: colaboración, autenticación y automatización"]
    SEC --> A2_1["2.1. Git frente a GitHub"]
    click A2_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-1-git-frente-a-github" "Ir a 2.1"
    SEC --> A2_2["2.2. Autenticación: SSH y tokens"]
    click A2_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-2-autenticacion-ssh-y-tokens" "Ir a 2.2"
    SEC --> A2_3["2.3. Crear un remoto y publicar una rama"]
    click A2_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-3-crear-un-remoto-y-publicar-una-rama" "Ir a 2.3"
    SEC --> A2_4["2.4. Forks y pull requests"]
    click A2_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-4-forks-y-pull-requests" "Ir a 2.4"
    SEC --> A2_5["2.5. Issues, revisiones y organización del trabajo"]
    click A2_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-5-issues-revisiones-y-organizacion-del-trabajo" "Ir a 2.5"
    SEC --> A2_6["2.6. Tags y Releases"]
    click A2_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-6-tags-y-releases" "Ir a 2.6"
    SEC --> A2_7["2.7. Qué es GitHub Actions"]
    click A2_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-7-que-es-github-actions" "Ir a 2.7"
    SEC --> A2_8["2.8. Workflow YAML mínimo"]
    click A2_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-8-workflow-yaml-minimo" "Ir a 2.8"
    SEC --> A2_9["2.9. Secrets, permisos y seguridad de Actions"]
    click A2_9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-9-secrets-permisos-y-seguridad-de-actions" "Ir a 2.9"
    click SEC "https://github.com/IvanCS-Chenfu/Programacion/wiki/Git#2-github-colaboracion-autenticacion-y-automatizacion" "Ir al apartado 2"
```

<a id="2-1-git-frente-a-github"></a>

## 2.1. Git frente a GitHub

Separación conceptual:

```text
Git    = sistema de control de versiones distribuido
GitHub = plataforma que aloja Git + colaboración + automatización
```

Un commit existe localmente antes de publicarse. Un pull request no es un comando Git: es una entidad de colaboración de GitHub que compara ramas y permite revisión antes de integrar.

---

<a id="2-2-autenticacion-ssh-y-tokens"></a>

## 2.2. Autenticación: SSH y tokens

Para operaciones Git por SSH se registra una **clave pública** en GitHub y se conserva la privada en el equipo. Se puede probar la conectividad siguiendo la documentación oficial.

Para HTTPS, GitHub no utiliza la contraseña normal de la cuenta como autenticación Git; pueden intervenir tokens o gestores de credenciales según el flujo.

Nunca deben guardarse tokens en el repositorio, pegarse en capturas o incluirse en logs/vídeos.

---

<a id="2-3-crear-un-remoto-y-publicar-una-rama"></a>

## 2.3. Crear un remoto y publicar una rama

Si el repositorio local se creó con `git init`, puede conectarse a un remoto:

```bash
git remote add origin URL
git push -u origin main
```

`-u` establece upstream para que futuros `git push`/`git pull` puedan inferir la rama remota según configuración.

Antes de publicar un proyecto existente se debe revisar que no contenga credenciales, archivos enormes o configuraciones privadas.

---

<a id="2-4-forks-y-pull-requests"></a>

## 2.4. Forks y pull requests

Un **fork** crea un repositorio relacionado bajo otra cuenta/organización. Un **pull request (PR)** propone integrar cambios entre ramas o repositorios.

Flujo habitual:

```text
fork/clone → rama → commits → push → PR → revisión → cambios → merge
```

Un PR útil explica el objetivo, el alcance, cómo se probó y cualquier limitación. Los commits siguen siendo Git; la conversación y revisión pertenecen a GitHub.

---

<a id="2-5-issues-revisiones-y-organizacion-del-trabajo"></a>

## 2.5. Issues, revisiones y organización del trabajo

Issues permiten registrar bugs, tareas o propuestas. Las revisiones de PR pueden aprobar, comentar o solicitar cambios.

La wiki no pretende imponer un método de gestión concreto. El principio importante es mantener trazabilidad:

```text
problema → issue (si aplica) → rama/cambios → PR → revisión → merge
```

Las descripciones deberían enlazar contexto y pruebas, no convertirse en mensajes vacíos como “arreglado”.

---

<a id="2-6-tags-y-releases"></a>

## 2.6. Tags y Releases

Git aporta tags; GitHub puede construir una **Release** alrededor de un tag con notas y artefactos descargables.

Una política de versiones puede usar SemVer cuando sea apropiado, pero no todos los proyectos necesitan el mismo esquema. Lo importante es que el tag señale exactamente el commit publicado y que las notas expliquen cambios relevantes.

---

<a id="2-7-que-es-github-actions"></a>

## 2.7. Qué es GitHub Actions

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

<a id="2-8-workflow-yaml-minimo"></a>

## 2.8. Workflow YAML mínimo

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

<a id="2-9-secrets-permisos-y-seguridad-de-actions"></a>

## 2.9. Secrets, permisos y seguridad de Actions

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

---

## 🚀 Proyecto Final

> **TODO:** el Proyecto Final de Programación se definirá en una fase futura. Esta hoja no fija todavía un proyecto final propio; las prácticas se incorporarán cuando exista código real en el repositorio.

---

[⬆️ Volver al índice de esta página](#indice)
