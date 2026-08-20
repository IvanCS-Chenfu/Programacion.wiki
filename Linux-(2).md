<a id="inicio-linux-2"></a>

# Linux (2)

> Continuación de la hoja **Linux**. Esta página desarrolla los apartados **4 a 5**.

## ⬅️ Páginas anteriores

- [Volver a Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)

## ➡️ Página siguiente

- [Ir a Linux (3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3))

---

<a id="indice-linux-2"></a>

## 📑 Índice de esta página

4. **Entrada/salida, redirecciones, búsqueda y procesamiento de texto**
   - [4.1. stdin, stdout y stderr](#4-1-stdin-stdout-y-stderr)
   - [4.2. Redirecciones: >, >>, <, 2> y &>](#4-2-redirecciones-2-y-y)
   - [4.3. Pipelines con | y tee](#4-3-pipelines-con-y-tee)
   - [4.4. Buscar dentro de texto con grep y expresiones regulares](#4-4-buscar-dentro-de-texto-con-grep-y-expresiones-regulares)
   - [4.5. Buscar archivos: find, locate, which, type y whereis](#4-5-buscar-archivos-find-locate-which-type-y-whereis)
   - [4.6. Ordenar y transformar: sort, uniq, cut, tr, paste y column](#4-6-ordenar-y-transformar-sort-uniq-cut-tr-paste-y-column)
   - [4.7. xargs y nombres de archivo seguros](#4-7-xargs-y-nombres-de-archivo-seguros)
5. **Usuarios, grupos, permisos y sudo**
   - [5.1. Usuarios, grupos e identidad](#5-1-usuarios-grupos-e-identidad)
   - [5.2. Modelo rwx para usuario, grupo y otros](#5-2-modelo-rwx-para-usuario-grupo-y-otros)
   - [5.3. chmod: forma simbólica y octal](#5-3-chmod-forma-simbolica-y-octal)
   - [5.4. chown y chgrp](#5-4-chown-y-chgrp)
   - [5.5. sudo y el usuario root](#5-5-sudo-y-el-usuario-root)
   - [5.6. umask y permisos por defecto](#5-6-umask-y-permisos-por-defecto)
   - [5.7. Permisos en directorios](#5-7-permisos-en-directorios)
   - [5.8. ACLs: permisos adicionales cuando rwx no basta](#5-8-acls-permisos-adicionales-cuando-rwx-no-basta)

---


<a id="4-entrada-salida-redirecciones-busqueda-y-procesamiento-de-texto"></a>

# 4. Entrada/salida, redirecciones, búsqueda y procesamiento de texto

La terminal se vuelve realmente potente cuando los programas dejan de verse como órdenes aisladas y pasan a conectarse entre sí. Linux utiliza flujos estándar para entrada, salida y errores; Bash permite redirigir esos flujos y construir pipelines. Sobre esa base se combinan `grep`, `find`, `sort`, `cut`, `tee` y otras herramientas pequeñas para resolver tareas complejas sin escribir un programa grande.

## Bibliografía y enlaces de interés

- [GNU Bash — Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) — Referencia oficial sobre `>`, `>>`, `<`, descriptores y redirecciones de Bash.
- [GNU Grep Manual](https://www.gnu.org/software/grep/manual/) — Documentación oficial de `grep` y expresiones regulares.
- [GNU Findutils Manual](https://www.gnu.org/software/findutils/manual/) — Referencia para `find`, `locate` y `xargs`.
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/) — Documentación de `sort`, `uniq`, `cut`, `tr`, `tee`, `head`, `tail` y otras herramientas de texto.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC4["4. Entrada/salida, redirecciones, búsqueda y procesamiento de texto"]
    L --> SEC4
    SEC4 --> A4_1["4.1. stdin, stdout y stderr"]
    SEC4 --> A4_2["4.2. Redirecciones: >, >>, <, 2> y &>"]
    SEC4 --> A4_3["4.3. Pipelines con | y tee"]
    SEC4 --> A4_4["4.4. Buscar dentro de texto<br/>con grep y expresiones regulares"]
    SEC4 --> A4_5["4.5. Buscar archivos: find,<br/>locate, which, type y whereis"]
    SEC4 --> A4_6["4.6. Ordenar y transformar: sort,<br/>uniq, cut, tr, paste y column"]
    SEC4 --> A4_7["4.7. xargs y nombres de archivo seguros"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC4 section;
    class A4_1 item;
    class A4_2 item;
    class A4_3 item;
    class A4_4 item;
    class A4_5 item;
    class A4_6 item;
    class A4_7 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-entrada-salida-redirecciones-busqueda-y-procesamiento-de-texto" "Ir al apartado 4"
    click A4_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-1-stdin-stdout-y-stderr" "Ir a 4.1"
    click A4_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-2-redirecciones-2-y-y" "Ir a 4.2"
    click A4_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-3-pipelines-con-y-tee" "Ir a 4.3"
    click A4_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-4-buscar-dentro-de-texto-con-grep-y-expresiones-regulares" "Ir a 4.4"
    click A4_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-5-buscar-archivos-find-locate-which-type-y-whereis" "Ir a 4.5"
    click A4_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-6-ordenar-y-transformar-sort-uniq-cut-tr-paste-y-column" "Ir a 4.6"
    click A4_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#4-7-xargs-y-nombres-de-archivo-seguros" "Ir a 4.7"
```

<a id="4-1-stdin-stdout-y-stderr"></a>

## 4.1. stdin, stdout y stderr

Los procesos convencionales reciben tres flujos estándar:

```text
0 → stdin   → entrada estándar
1 → stdout  → salida estándar
2 → stderr  → salida de error
```

Por defecto, el terminal suele estar conectado a ellos. Un programa puede leer de teclado, escribir resultados en pantalla y enviar errores por un canal separado.

Separar `stdout` y `stderr` permite guardar resultados sin mezclar mensajes de diagnóstico. También explica por qué algunas redirecciones parecen no capturar un error: quizá solo se redirigió el descriptor `1`.

---

<a id="4-2-redirecciones-2-y-y"></a>

## 4.2. Redirecciones: >, >>, <, 2> y &>

Ejemplos básicos:

```bash
comando > salida.txt
comando >> salida.txt
comando 2> errores.txt
comando > salida.txt 2> errores.txt
comando &> todo.txt
```

`>` reemplaza el archivo de destino; `>>` añade al final. El orden de algunas redirecciones puede importar cuando se duplican descriptores.

Una práctica segura es recordar que la shell abre/trunca el archivo **antes** de ejecutar el comando. Un error como redirigir la salida hacia el mismo archivo que se está leyendo puede vaciarlo antes de que el programa lo procese.

---

<a id="4-3-pipelines-con-y-tee"></a>

## 4.3. Pipelines con | y tee

El operador `|` conecta `stdout` del programa de la izquierda con `stdin` del de la derecha:

```bash
ps aux | grep python
```

La idea es composicional:

```text
producir datos → filtrar → transformar → resumir
```

`tee` permite observar y guardar simultáneamente:

```bash
comando | tee salida.txt
```

Los pipelines son una de las ideas centrales de Unix: herramientas pequeñas con entradas/salidas de texto pueden combinarse para resolver problemas nuevos.

---

<a id="4-4-buscar-dentro-de-texto-con-grep-y-expresiones-regulares"></a>

## 4.4. Buscar dentro de texto con grep y expresiones regulares

`grep` selecciona líneas que coinciden con un patrón:

```bash
grep "ERROR" aplicacion.log
grep -i "error" aplicacion.log
grep -n "TODO" *.md
grep -R "main(" src/
```

Opciones frecuentes: `-i` ignora mayúsculas, `-n` muestra número de línea, `-R` recorre directorios, `-v` invierte el filtro y `-E` activa expresiones regulares extendidas.

Ejemplo:

```bash
grep -E 'ERROR|WARNING' aplicacion.log
```

No es necesario dominar regex de inmediato. Conviene empezar por texto literal y añadir patrones cuando aporten claridad.

---

<a id="4-5-buscar-archivos-find-locate-which-type-y-whereis"></a>

## 4.5. Buscar archivos: find, locate, which, type y whereis

Cada herramienta responde a una pregunta distinta:

```bash
find . -name '*.cpp'
find ~/proyectos -type f -size +10M
locate bashrc
which python3
type cd
whereis git
```

`find` recorre el sistema de archivos en tiempo real y permite combinar criterios. `locate` consulta una base de datos que puede no reflejar cambios recientes. `which` busca un ejecutable en `$PATH`, mientras que `type` entiende también aliases, funciones y builtins de la shell.

Para saber qué se ejecutará al escribir un nombre, `type -a nombre` suele ser una muy buena primera comprobación.

---

<a id="4-6-ordenar-y-transformar-sort-uniq-cut-tr-paste-y-column"></a>

## 4.6. Ordenar y transformar: sort, uniq, cut, tr, paste y column

Estas utilidades permiten transformar texto tabular sencillo:

```bash
sort nombres.txt
sort nombres.txt | uniq -c
cut -d: -f1 /etc/passwd
tr '[:lower:]' '[:upper:]' < nombres.txt
```

`sort | uniq -c` es un patrón frecuente para contar valores repetidos. `cut` extrae campos delimitados, `paste` combina líneas de archivos y `column -t` puede mejorar la visualización de datos simples.

Cuando el formato deja de ser sencillo, herramientas como `awk`, Python u otro lenguaje pueden resultar más legibles. La terminal no obliga a resolver todo con una cadena interminable de comandos.

---

<a id="4-7-xargs-y-nombres-de-archivo-seguros"></a>

## 4.7. xargs y nombres de archivo seguros

`xargs` convierte datos recibidos por entrada en argumentos de un comando. Es útil, pero los nombres con espacios, saltos de línea o caracteres especiales requieren cuidado.

Patrón robusto con `find`:

```bash
find . -type f -name '*.log' -print0 | xargs -0 grep -n 'ERROR'
```

El byte NUL evita ambigüedades entre nombres. En muchos casos, `find -exec ... {} +` es todavía más directo:

```bash
find . -type f -name '*.log' -exec grep -n 'ERROR' {} +
```

El objetivo no es memorizar una “receta mágica”, sino entender cómo se transportan nombres entre procesos.

---

## Recursos previstos del apartado

- **Código grande:** `TODO` — Analizador de una carpeta de logs que genere un resumen de errores y avisos.
- **Imagen:** `TODO` — Diagrama stdin/stdout/stderr y pipelines.
- **Vídeo:** `TODO` — Construcción progresiva de un pipeline desde una orden simple hasta un resumen.

---


<a id="5-usuarios-grupos-permisos-y-sudo"></a>

# 5. Usuarios, grupos, permisos y sudo

Linux es multiusuario y aplica permisos sobre archivos, directorios y procesos. Comprender `rwx`, propietarios, grupos y `sudo` evita dos extremos: trabajar sin permisos suficientes o resolver cualquier problema ejecutándolo todo como root. Este apartado desarrolla el modelo normal y deja ACLs como ampliación para casos donde los permisos tradicionales no bastan.

## Bibliografía y enlaces de interés

- [GNU Coreutils — File permissions](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html) — Referencia oficial de permisos y utilidades como `chmod`, `chown` y `chgrp`.
- [Ubuntu Server — User management](https://ubuntu.com/server/docs/how-to/security/user-management/) — Guía de Ubuntu para usuarios, grupos y administración básica.
- [sudo manual](https://www.sudo.ws/docs/man/sudo.man/) — Documentación oficial de `sudo`, su ejecución y opciones.

## Mapa del apartado

```mermaid
flowchart LR
    L([Linux])
    SEC5["5. Usuarios, grupos, permisos y sudo"]
    L --> SEC5
    SEC5 --> A5_1["5.1. Usuarios, grupos e identidad"]
    SEC5 --> A5_2["5.2. Modelo rwx para usuario, grupo y otros"]
    SEC5 --> A5_3["5.3. chmod: forma simbólica y octal"]
    SEC5 --> A5_4["5.4. chown y chgrp"]
    SEC5 --> A5_5["5.5. sudo y el usuario root"]
    SEC5 --> A5_6["5.6. umask y permisos por defecto"]
    SEC5 --> A5_7["5.7. Permisos en directorios"]
    SEC5 --> A5_8["5.8. ACLs: permisos adicionales<br/>cuando rwx no basta"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class L root;
    class SEC5 section;
    class A5_1 item;
    class A5_2 item;
    class A5_3 item;
    class A5_4 item;
    class A5_5 item;
    class A5_6 item;
    class A5_7 item;
    class A5_8 item;
    click L "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#linux" "Ir a Linux"
    click SEC5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-usuarios-grupos-permisos-y-sudo" "Ir al apartado 5"
    click A5_1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-1-usuarios-grupos-e-identidad" "Ir a 5.1"
    click A5_2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-2-modelo-rwx-para-usuario-grupo-y-otros" "Ir a 5.2"
    click A5_3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-3-chmod-forma-simbolica-y-octal" "Ir a 5.3"
    click A5_4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-4-chown-y-chgrp" "Ir a 5.4"
    click A5_5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-5-sudo-y-el-usuario-root" "Ir a 5.5"
    click A5_6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-6-umask-y-permisos-por-defecto" "Ir a 5.6"
    click A5_7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-7-permisos-en-directorios" "Ir a 5.7"
    click A5_8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(2)#5-8-acls-permisos-adicionales-cuando-rwx-no-basta" "Ir a 5.8"
```

<a id="5-1-usuarios-grupos-e-identidad"></a>

## 5.1. Usuarios, grupos e identidad

Comandos para saber con qué identidad se trabaja:

```bash
whoami
id
groups
```

Un proceso tiene identificadores de usuario y grupo que influyen en lo que puede leer, escribir o ejecutar. Los usuarios también pueden pertenecer a grupos adicionales para compartir acceso a recursos.

No debe confundirse el nombre visible del usuario con los permisos reales: `id` muestra UID, GID y grupos efectivos.

---

<a id="5-2-modelo-rwx-para-usuario-grupo-y-otros"></a>

## 5.2. Modelo rwx para usuario, grupo y otros

`ls -l` puede mostrar:

```text
-rwxr-x--- 1 ivan dev 1200 script.sh
```

Los nueve bits principales se agrupan en:

```text
rwx | r-x | ---
 u     g     o
```

- `r`: lectura.
- `w`: escritura.
- `x`: ejecución o, en directorios, capacidad de atravesarlos.

El primer carácter indica el tipo de archivo (`-`, `d`, `l`, etc.). Después aparecen propietario y grupo.

---

<a id="5-3-chmod-forma-simbolica-y-octal"></a>

## 5.3. chmod: forma simbólica y octal

Forma simbólica:

```bash
chmod u+x script.sh
chmod g-w archivo.txt
chmod o-r secreto.txt
```

Forma octal, donde `r=4`, `w=2`, `x=1`:

```bash
chmod 755 script.sh
chmod 640 config.ini
```

`755` significa `rwxr-xr-x`; `640`, `rw-r-----`.

Evita usar `chmod 777` como solución genérica. Concede escritura a cualquiera y suele ocultar el problema real de propietario, grupo o diseño de permisos.

---

<a id="5-4-chown-y-chgrp"></a>

## 5.4. chown y chgrp

Para cambiar propietario o grupo:

```bash
sudo chown ivan archivo.txt
sudo chown ivan:dev archivo.txt
sudo chgrp dev archivo.txt
```

La variante recursiva (`-R`) debe usarse solo cuando se entiende todo el árbol afectado. Cambiar propietarios dentro de directorios gestionados por paquetes o servicios puede romper su funcionamiento.

Antes de corregir permisos conviene preguntar: **¿quién debería poseer realmente este archivo y qué proceso necesita acceder a él?**

---

<a id="5-5-sudo-y-el-usuario-root"></a>

## 5.5. sudo y el usuario root

`sudo` permite ejecutar una orden concreta con privilegios elevados según la política configurada:

```bash
sudo apt update
```

No convierte mágicamente una mala orden en una buena. Si una ruta o un comodín son incorrectos, los privilegios solo aumentan el daño posible.

Es preferible elevar únicamente la operación necesaria en vez de abrir una sesión root permanente. También conviene evitar anteponer `sudo` automáticamente a cualquier comando que falla con “Permission denied”: primero hay que entender qué permiso falta y por qué.

---

<a id="5-6-umask-y-permisos-por-defecto"></a>

## 5.6. umask y permisos por defecto

`umask` limita los permisos que se conceden al crear archivos y directorios:

```bash
umask
```

De forma simplificada, una umask habitual como `022` hace que nuevos directorios partan de permisos equivalentes a `755` y archivos normales a `644` (los archivos no reciben ejecución automáticamente).

Cambiarla globalmente afecta a software y scripts posteriores, por lo que debe hacerse con intención y comprender el contexto de shell o servicio donde se aplica.

---

<a id="5-7-permisos-en-directorios"></a>

## 5.7. Permisos en directorios

En directorios, `r`, `w` y `x` tienen una interpretación distinta a la de archivos:

- `r`: listar nombres.
- `w`: crear/eliminar entradas, sujeto a otras condiciones.
- `x`: atravesar el directorio y acceder a rutas internas conocidas.

Por eso un directorio sin `x` puede resultar inaccesible aunque tenga `r`. Este detalle explica muchos casos donde `ls` y el acceso a un archivo parecen comportarse de forma contradictoria.

---

<a id="5-8-acls-permisos-adicionales-cuando-rwx-no-basta"></a>

## 5.8. ACLs: permisos adicionales cuando rwx no basta

Las ACL permiten conceder permisos a usuarios o grupos específicos sin cambiar el propietario/grupo principal. Herramientas habituales:

```bash
getfacl archivo
setfacl -m u:usuario:r archivo
```

No son la primera herramienta que debe aprender un principiante, pero conviene saber que existen. Si un `ls -l` muestra un `+` junto a los permisos, puede haber ACLs adicionales influyendo en el acceso.

---

## Recursos previstos del apartado

- **Imagen:** `TODO` — Descomposición visual de `-rwxr-x---` y tabla 4/2/1.
- **Vídeo:** `TODO` — Laboratorio seguro con usuarios/grupos y un directorio compartido.

---


---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Linux (3) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3))

La siguiente página comienza con:

- **6. Procesos, trabajos y señales**
- [6.1. Proceso, PID, PPID y árbol de procesos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-(3)#6-1-proceso-pid-ppid-y-arbol-de-procesos)

[⬆️ Volver al índice de esta página](#indice-linux-2)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux)
