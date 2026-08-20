<a id="inicio-python-3"></a>

# Python (3)

> Continuación de la hoja **Python**. Esta página contiene los apartados **6 a 7** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- [Volver a Python-(2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2))

## ➡️ Página siguiente

- [Ir a Python-(4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))

---

<a id="indice-python-3"></a>

## 📑 Índice de esta página

6. **Módulos, paquetes y biblioteca estándar**
   - [6.1. Módulos, import y espacio de nombres](#6-1-modulos-import-y-espacio-de-nombres)
   - [6.2. __name__, ejecución directa y punto de entrada](#6-2-name-ejecucion-directa-y-punto-de-entrada)
   - [6.3. Paquetes, __init__.py e imports absolutos/relativos](#6-3-paquetes-init-py-e-imports-absolutos-relativos)
   - [6.4. pathlib, os, shutil y tempfile](#6-4-pathlib-os-shutil-y-tempfile)
   - [6.5. JSON y CSV](#6-5-json-y-csv)
   - [6.6. datetime, time y zonas horarias](#6-6-datetime-time-y-zonas-horarias)
   - [6.7. math, statistics, decimal y fractions](#6-7-math-statistics-decimal-y-fractions)
   - [6.8. random y generación pseudoaleatoria](#6-8-random-y-generacion-pseudoaleatoria)
   - [6.9. Expresiones regulares con re](#6-9-expresiones-regulares-con-re)
   - [6.10. itertools y functools](#6-10-itertools-y-functools)
7. **Errores, excepciones, archivos y diagnóstico**
   - [7.1. Errores de sintaxis frente a excepciones](#7-1-errores-de-sintaxis-frente-a-excepciones)
   - [7.2. try, except, else y finally](#7-2-try-except-else-y-finally)
   - [7.3. raise, excepciones propias y encadenamiento](#7-3-raise-excepciones-propias-y-encadenamiento)
   - [7.4. Context managers y sentencia with](#7-4-context-managers-y-sentencia-with)
   - [7.5. Archivos de texto, binarios y codificación](#7-5-archivos-de-texto-binarios-y-codificacion)
   - [7.6. Logging: niveles, mensajes y contexto](#7-6-logging-niveles-mensajes-y-contexto)
   - [7.7. Depuración con breakpoint() y pdb](#7-7-depuracion-con-breakpoint-y-pdb)
   - [7.8. Interfaces de línea de comandos con argparse](#7-8-interfaces-de-linea-de-comandos-con-argparse)

---

<a id="6-modulos-paquetes-y-biblioteca-estandar"></a>

# 6. Módulos, paquetes y biblioteca estándar

Cuando un programa crece deja de ser razonable mantener todo en un archivo. Python organiza código mediante **módulos** y **paquetes**, mientras que la biblioteca estándar aporta soluciones maduras para rutas, sistema operativo, fechas, formatos de datos, expresiones regulares, iteración y muchas tareas cotidianas. El objetivo no es memorizar toda la biblioteca estándar, sino aprender a descubrir y elegir herramientas antes de reinventarlas.

## Bibliografía y enlaces de interés

- [Modules](https://docs.python.org/3.14/tutorial/modules.html)
- [The Python Standard Library](https://docs.python.org/3.14/library/)
- [importlib](https://docs.python.org/3.14/library/importlib.html)
- [pathlib](https://docs.python.org/3.14/library/pathlib.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["6. Módulos, paquetes y biblioteca estándar"]
    P --> S
    S --> A1["6.1. Módulos, import y espacio de<br/>nombres"]
    S --> A2["6.2. __name__, ejecución directa y<br/>punto de entrada"]
    S --> A3["6.3. Paquetes, __init__.py e imports<br/>absolutos/relativos"]
    S --> A4["6.4. pathlib, os, shutil y tempfile"]
    S --> A5["6.5. JSON y CSV"]
    S --> A6["6.6. datetime, time y zonas horarias"]
    S --> A7["6.7. math, statistics, decimal y<br/>fractions"]
    S --> A8["6.8. random y generación<br/>pseudoaleatoria"]
    S --> A9["6.9. Expresiones regulares con re"]
    S --> A10["6.10. itertools y functools"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class P root;
    class S section;
    class A1 item;
    class A2 item;
    class A3 item;
    class A4 item;
    class A5 item;
    class A6 item;
    class A7 item;
    class A8 item;
    class A9 item;
    class A10 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir al apartado 6"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-1-modulos-import-y-espacio-de-nombres" "Ir a 6.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-2-name-ejecucion-directa-y-punto-de-entrada" "Ir a 6.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-3-paquetes-init-py-e-imports-absolutos-relativos" "Ir a 6.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-4-pathlib-os-shutil-y-tempfile" "Ir a 6.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-5-json-y-csv" "Ir a 6.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-6-datetime-time-y-zonas-horarias" "Ir a 6.6"
    click A7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-7-math-statistics-decimal-y-fractions" "Ir a 6.7"
    click A8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-8-random-y-generacion-pseudoaleatoria" "Ir a 6.8"
    click A9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-9-expresiones-regulares-con-re" "Ir a 6.9"
    click A10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-10-itertools-y-functools" "Ir a 6.10"
```

---

<a id="6-1-modulos-import-y-espacio-de-nombres"></a>

## 6.1. Módulos, import y espacio de nombres

> Cada archivo `.py` puede actuar como módulo y posee su propio espacio de nombres.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.1. Módulos, import y espacio de nombres"]
    A --> C1["módulo"]
    A --> C2["import"]
    A --> C3["namespace"]
    A --> C4["sys.modules"]
    A --> C5["caché"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-1-modulos-import-y-espacio-de-nombres" "Ir a 6.1"
```

---

### 6.1.1. Objetivo e idea principal

`import modulo` ejecuta el módulo cuando es necesario y enlaza el objeto módulo en el namespace actual. Los módulos importados se registran en `sys.modules`, por lo que una importación posterior normalmente reutiliza el objeto ya cargado en lugar de ejecutar de nuevo el archivo desde cero.

`from modulo import nombre` trae un nombre concreto al namespace actual. Es cómodo, pero puede hacer menos evidente su procedencia. Los imports con `*` deben evitarse en código normal porque contaminan el namespace y dificultan el análisis.

### 6.1.2. Ejemplo mínimo

```python
# calculos.py
PI_APROX = 3.14159

def area_circulo(r):
    return PI_APROX * r**2

# main.py
# import calculos
# print(calculos.area_circulo(2.0))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.1.3. Código explicativo previsto

`06_01_modulos_import_y_espacio_de_nombres.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Módulos, import y espacio de nombres** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.1.4. Ideas importantes

- **módulo** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **import** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **namespace** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **sys.modules** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **caché** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Cada archivo `.py` puede actuar como módulo y posee su propio espacio de nombres.

### 6.1.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear imports circulares por una mala separación de responsabilidades. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `from modulo import *`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Nombrar un archivo igual que un módulo estándar o externo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.1.6. Ejercicio propuesto

Divide un programa de conversión de unidades en `conversiones.py` y `main.py`; importa el módulo completo en lugar de copiar funciones.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.1.7. Mini resumen

Cada archivo `.py` puede actuar como módulo y posee su propio espacio de nombres. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.1.8. Conexiones con otros apartados

- [6.2. __name__, ejecución directa y punto de entrada](#6-2-name-ejecucion-directa-y-punto-de-entrada): siguiente paso dentro del mismo bloque.

---
<a id="6-2-name-ejecucion-directa-y-punto-de-entrada"></a>

## 6.2. __name__, ejecución directa y punto de entrada

> Un módulo puede distinguir si se ejecuta directamente o si ha sido importado.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.2. __name__, ejecución directa y punto de entrada"]
    A --> C1["__name__"]
    A --> C2["__main__"]
    A --> C3["entry point"]
    A --> C4["main()"]
    A --> C5["import"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-2-name-ejecucion-directa-y-punto-de-entrada" "Ir a 6.2"
```

---

### 6.2.1. Objetivo e idea principal

Cuando un archivo se ejecuta como programa, su `__name__` vale `"__main__"`. Cuando se importa, suele coincidir con el nombre del módulo. El patrón `if __name__ == "__main__":` permite mantener definiciones importables sin lanzar automáticamente la lógica principal.

Encapsular la ejecución en una función `main()` facilita pruebas y evita llenar el namespace global de variables temporales.

### 6.2.2. Ejemplo mínimo

```python
def main() -> None:
    print("Aplicación iniciada")

if __name__ == "__main__":
    main()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.2.3. Código explicativo previsto

`06_02_name_ejecucion_directa_y_punto_de_entrada.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **__name__, ejecución directa y punto de entrada** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.2.4. Ideas importantes

- **__name__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__main__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **entry point** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **main()** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **import** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un módulo puede distinguir si se ejecuta directamente o si ha sido importado.

### 6.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Escribir toda la aplicación directamente al nivel del módulo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Introducir efectos secundarios costosos durante un import. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Creer que `__main__` es obligatorio para cualquier archivo Python. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.2.6. Ejercicio propuesto

Crea un módulo que imprima un mensaje solo cuando se ejecute directamente; comprueba que importarlo no imprime ese mensaje.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.2.7. Mini resumen

Un módulo puede distinguir si se ejecuta directamente o si ha sido importado. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.2.8. Conexiones con otros apartados

- [6.1. Módulos, import y espacio de nombres](#6-1-modulos-import-y-espacio-de-nombres): concepto anterior dentro del mismo bloque.
- [6.3. Paquetes, __init__.py e imports absolutos/relativos](#6-3-paquetes-init-py-e-imports-absolutos-relativos): siguiente paso dentro del mismo bloque.

---
<a id="6-3-paquetes-init-py-e-imports-absolutos-relativos"></a>

## 6.3. Paquetes, __init__.py e imports absolutos/relativos

> Un paquete agrupa módulos bajo un espacio de nombres común.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.3. Paquetes, __init__.py e imports absolutos/relativos"]
    A --> C1["package"]
    A --> C2["__init__.py"]
    A --> C3["absolute import"]
    A --> C4["relative import"]
    A --> C5["estructura"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-3-paquetes-init-py-e-imports-absolutos-relativos" "Ir a 6.3"
```

---

### 6.3.1. Objetivo e idea principal

En un paquete normal, `__init__.py` marca el directorio como paquete y puede definir qué API se expone en su nivel superior. Los imports absolutos suelen ser más claros; los relativos (`from .modulo import x`) pueden ser útiles para referencias internas.

No hay que convertir `__init__.py` en un archivo que importe todo indiscriminadamente. Una API pública deliberada puede ser cómoda, pero un exceso de imports aumenta acoplamiento y riesgo de ciclos.

### 6.3.2. Ejemplo mínimo

```text
mi_paquete/
├── __init__.py
├── geometria.py
└── filtros/
    ├── __init__.py
    └── media.py

# Dentro de filtros/media.py podría existir:
# from ..geometria import distancia
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.3.3. Código explicativo previsto

`06_03_paquetes_init_py_e_imports_absolutos_relativos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Paquetes, __init__.py e imports absolutos/relativos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.3.4. Ideas importantes

- **package** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__init__.py** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **absolute import** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **relative import** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **estructura** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un paquete agrupa módulos bajo un espacio de nombres común.

### 6.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Imports relativos demasiado profundos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ejecutar como script un archivo interno que depende de imports de paquete. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `__init__.py` para lógica de aplicación. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.3.6. Ejercicio propuesto

Diseña un paquete con dos submódulos y decide qué nombres deberían formar parte de su API pública.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.3.7. Mini resumen

Un paquete agrupa módulos bajo un espacio de nombres común. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.3.8. Conexiones con otros apartados

- [6.2. __name__, ejecución directa y punto de entrada](#6-2-name-ejecucion-directa-y-punto-de-entrada): concepto anterior dentro del mismo bloque.
- [6.4. pathlib, os, shutil y tempfile](#6-4-pathlib-os-shutil-y-tempfile): siguiente paso dentro del mismo bloque.

---
<a id="6-4-pathlib-os-shutil-y-tempfile"></a>

## 6.4. pathlib, os, shutil y tempfile

> Las rutas se manipulan preferentemente como objetos `Path`, dejando `os` para operaciones del sistema que no cubra pathlib.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.4. pathlib, os, shutil y tempfile"]
    A --> C1["Path"]
    A --> C2["os"]
    A --> C3["shutil"]
    A --> C4["tempfile"]
    A --> C5["filesystem"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-4-pathlib-os-shutil-y-tempfile" "Ir a 6.4"
```

---

### 6.4.1. Objetivo e idea principal

`pathlib.Path` permite construir rutas con `/`, consultar sufijos, iterar directorios y leer/escribir archivos. Evita concatenar manualmente separadores y hace el código portable. `shutil` aporta operaciones de alto nivel como copiar árboles; `tempfile` crea archivos y directorios temporales de forma segura.

Antes de escribir un archivo hay que considerar qué ocurre si el directorio no existe, si faltan permisos o si el nombre procede de entrada externa.

### 6.4.2. Ejemplo mínimo

```python
from pathlib import Path

base = Path("datos")
ruta = base / "medidas.csv"
print(ruta.name)
print(ruta.suffix)
print(ruta.parent)

base.mkdir(parents=True, exist_ok=True)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.4.3. Código explicativo previsto

`06_04_pathlib_os_shutil_y_tempfile.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **pathlib, os, shutil y tempfile** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.4.4. Ideas importantes

- **Path** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **os** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **shutil** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **tempfile** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **filesystem** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las rutas se manipulan preferentemente como objetos `Path`, dejando `os` para operaciones del sistema que no cubra pathlib.

### 6.4.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Concatenar rutas con `"/"` en strings. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Asumir que el directorio actual siempre es el del script. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Borrar rutas construidas con entrada externa sin validación. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.4.6. Ejercicio propuesto

Crea una carpeta temporal, escribe dos archivos y lista únicamente los que tengan extensión `.txt` usando `Path.glob`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.4.7. Mini resumen

Las rutas se manipulan preferentemente como objetos `Path`, dejando `os` para operaciones del sistema que no cubra pathlib. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.4.8. Conexiones con otros apartados

- [6.3. Paquetes, __init__.py e imports absolutos/relativos](#6-3-paquetes-init-py-e-imports-absolutos-relativos): concepto anterior dentro del mismo bloque.
- [6.5. JSON y CSV](#6-5-json-y-csv): siguiente paso dentro del mismo bloque.

---
<a id="6-5-json-y-csv"></a>

## 6.5. JSON y CSV

> JSON sirve para datos estructurados simples; CSV para tablas planas. Ambos requieren decisiones sobre tipos y validación.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.5. JSON y CSV"]
    A --> C1["json"]
    A --> C2["csv"]
    A --> C3["serialización"]
    A --> C4["deserialización"]
    A --> C5["encoding"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-5-json-y-csv" "Ir a 6.5"
```

---

### 6.5.1. Objetivo e idea principal

El módulo `json` transforma entre objetos Python compatibles y texto JSON. `csv` maneja delimitadores, comillas y nuevas líneas de forma más segura que dividir manualmente cadenas por comas. En ambos casos la carga de datos no implica que estos sean válidos para la lógica del programa: hay que validar campos, tipos y unidades.

JSON no conserva automáticamente clases Python, tuplas frente a listas, tipos NumPy ni otros objetos complejos. Serializar requiere definir un formato de intercambio estable.

### 6.5.2. Ejemplo mínimo

```python
import json

config = {"nombre": "sensor", "frecuencia_hz": 100, "activo": True}
texto = json.dumps(config, indent=2, ensure_ascii=False)
print(texto)
recuperado = json.loads(texto)
print(recuperado["frecuencia_hz"])
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.5.3. Código explicativo previsto

`06_05_json_y_csv.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **JSON y CSV** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.5.4. Ideas importantes

- **json** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **csv** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **serialización** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **deserialización** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **encoding** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: JSON sirve para datos estructurados simples; CSV para tablas planas. Ambos requieren decisiones sobre tipos y validación.

### 6.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `eval` para leer datos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Suponer que JSON conserva todos los tipos Python. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Separar CSV con `linea.split(",")` ignorando comillas y escapes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.5.6. Ejercicio propuesto

Diseña una configuración JSON con tres campos obligatorios y valida su presencia tras cargarla.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.5.7. Mini resumen

JSON sirve para datos estructurados simples; CSV para tablas planas. Ambos requieren decisiones sobre tipos y validación. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.5.8. Conexiones con otros apartados

- [6.4. pathlib, os, shutil y tempfile](#6-4-pathlib-os-shutil-y-tempfile): concepto anterior dentro del mismo bloque.
- [6.6. datetime, time y zonas horarias](#6-6-datetime-time-y-zonas-horarias): siguiente paso dentro del mismo bloque.

---
<a id="6-6-datetime-time-y-zonas-horarias"></a>

## 6.6. datetime, time y zonas horarias

> El tiempo necesita distinguir fecha/hora civil, duración y reloj monotónico.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.6. datetime, time y zonas horarias"]
    A --> C1["datetime"]
    A --> C2["timedelta"]
    A --> C3["timezone"]
    A --> C4["monotonic"]
    A --> C5["timestamp"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-6-datetime-time-y-zonas-horarias" "Ir a 6.6"
```

---

### 6.6.1. Objetivo e idea principal

`datetime` modela fechas y horas; `timedelta` modela duraciones. Para medir tiempos de ejecución no se debe usar el reloj civil, porque puede ajustarse: `time.perf_counter()` o `time.monotonic()` son apropiados según el caso. Las aplicaciones que intercambian marcas temporales entre sistemas deberían decidir explícitamente su política de zona horaria.

Los `datetime` “naive” no contienen información de zona; los “aware” sí. Mezclar ambos sin estrategia puede producir errores sutiles.

### 6.6.2. Ejemplo mínimo

```python
from datetime import datetime, timezone, timedelta
import time

ahora_utc = datetime.now(timezone.utc)
print(ahora_utc.isoformat())

inicio = time.perf_counter()
time.sleep(0.01)
print(time.perf_counter() - inicio)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.6.3. Código explicativo previsto

`06_06_datetime_time_y_zonas_horarias.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **datetime, time y zonas horarias** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.6.4. Ideas importantes

- **datetime** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **timedelta** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **timezone** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **monotonic** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **timestamp** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: El tiempo necesita distinguir fecha/hora civil, duración y reloj monotónico.

### 6.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Medir rendimiento con `datetime.now()`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Guardar horas locales ambiguas sin zona. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir timestamp, fecha civil y duración. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.6.6. Ejercicio propuesto

Mide la duración de una operación con `perf_counter` y genera una marca temporal UTC en formato ISO 8601.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.6.7. Mini resumen

El tiempo necesita distinguir fecha/hora civil, duración y reloj monotónico. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.6.8. Conexiones con otros apartados

- [6.5. JSON y CSV](#6-5-json-y-csv): concepto anterior dentro del mismo bloque.
- [6.7. math, statistics, decimal y fractions](#6-7-math-statistics-decimal-y-fractions): siguiente paso dentro del mismo bloque.

---
<a id="6-7-math-statistics-decimal-y-fractions"></a>

## 6.7. math, statistics, decimal y fractions

> La biblioteca estándar incluye cálculo elemental, estadísticas básicas y representaciones numéricas alternativas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.7. math, statistics, decimal y fractions"]
    A --> C1["math"]
    A --> C2["statistics"]
    A --> C3["Decimal"]
    A --> C4["Fraction"]
    A --> C5["precisión"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-7-math-statistics-decimal-y-fractions" "Ir a 6.7"
```

---

### 6.7.1. Objetivo e idea principal

`math` contiene trigonometría, raíces, constantes y utilidades numéricas; `statistics` ofrece media, mediana, varianza y otras medidas para conjuntos modestos. `Decimal` implementa aritmética decimal configurable y `Fraction` racional exacta.

Elegir una representación depende del dominio. Para álgebra vectorizada se utilizará NumPy; para dinero o reglas decimales exactas puede tener sentido `Decimal`; para razones exactas pequeñas, `Fraction`.

### 6.7.2. Ejemplo mínimo

```python
from math import radians, sin
from statistics import mean
from decimal import Decimal
from fractions import Fraction

print(sin(radians(30)))
print(mean([1, 2, 3, 4]))
print(Decimal("0.1") + Decimal("0.2"))
print(Fraction(1, 3) + Fraction(1, 6))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.7.3. Código explicativo previsto

`06_07_math_statistics_decimal_y_fractions.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **math, statistics, decimal y fractions** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.7.4. Ideas importantes

- **math** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **statistics** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Decimal** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Fraction** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **precisión** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: La biblioteca estándar incluye cálculo elemental, estadísticas básicas y representaciones numéricas alternativas.

### 6.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Construir `Decimal` desde un float esperando eliminar su error previo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `statistics` donde se necesita cálculo vectorizado masivo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Mezclar tipos numéricos sin entender conversiones. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.7.6. Ejercicio propuesto

Repite la suma 0.1 + 0.2 con float y con `Decimal` creado desde strings; explica la diferencia.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.7.7. Mini resumen

La biblioteca estándar incluye cálculo elemental, estadísticas básicas y representaciones numéricas alternativas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.7.8. Conexiones con otros apartados

- [6.6. datetime, time y zonas horarias](#6-6-datetime-time-y-zonas-horarias): concepto anterior dentro del mismo bloque.
- [6.8. random y generación pseudoaleatoria](#6-8-random-y-generacion-pseudoaleatoria): siguiente paso dentro del mismo bloque.

---
<a id="6-8-random-y-generacion-pseudoaleatoria"></a>

## 6.8. random y generación pseudoaleatoria

> `random` genera números pseudoaleatorios útiles para simulación básica, muestreo y pruebas no criptográficas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.8. random y generación pseudoaleatoria"]
    A --> C1["random"]
    A --> C2["seed"]
    A --> C3["choice"]
    A --> C4["sample"]
    A --> C5["reproducibilidad"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-8-random-y-generacion-pseudoaleatoria" "Ir a 6.8"
```

---

### 6.8.1. Objetivo e idea principal

Fijar una semilla permite reproducir una secuencia pseudoaleatoria, algo valioso en ejemplos y pruebas. Sin embargo, el módulo `random` no es adecuado para contraseñas, tokens o secretos; para seguridad se utiliza `secrets`.

En NumPy se estudiará su API moderna de generadores para arrays y simulaciones numéricas.

### 6.8.2. Ejemplo mínimo

```python
import random

rng = random.Random(1234)
print(rng.uniform(-1.0, 1.0))
print(rng.choice(["A", "B", "C"]))
print(rng.sample(range(10), k=3))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.8.3. Código explicativo previsto

`06_08_random_y_generacion_pseudoaleatoria.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **random y generación pseudoaleatoria** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.8.4. Ideas importantes

- **random** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **seed** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **choice** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **sample** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **reproducibilidad** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `random` genera números pseudoaleatorios útiles para simulación básica, muestreo y pruebas no criptográficas.

### 6.8.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar `random` para seguridad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Fijar siempre la misma semilla en producción sin razón. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Depender de una secuencia exacta entre implementaciones/versiones como contrato. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.8.6. Ejercicio propuesto

Genera 100 muestras reproducibles y calcula su media; después cambia la semilla.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.8.7. Mini resumen

`random` genera números pseudoaleatorios útiles para simulación básica, muestreo y pruebas no criptográficas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.8.8. Conexiones con otros apartados

- [6.7. math, statistics, decimal y fractions](#6-7-math-statistics-decimal-y-fractions): concepto anterior dentro del mismo bloque.
- [6.9. Expresiones regulares con re](#6-9-expresiones-regulares-con-re): siguiente paso dentro del mismo bloque.

---
<a id="6-9-expresiones-regulares-con-re"></a>

## 6.9. Expresiones regulares con re

> Las expresiones regulares describen patrones de texto y son útiles para validaciones y extracción moderadamente estructuradas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.9. Expresiones regulares con re"]
    A --> C1["re"]
    A --> C2["pattern"]
    A --> C3["match"]
    A --> C4["search"]
    A --> C5["groups"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-9-expresiones-regulares-con-re" "Ir a 6.9"
```

---

### 6.9.1. Objetivo e idea principal

El prefijo de cadena raw (`r"..."`) reduce conflictos entre escapes de Python y escapes de la expresión regular. `fullmatch` exige que toda la cadena encaje; `search` busca en cualquier posición. Los grupos capturados permiten extraer partes.

Una regex no debe reemplazar a un parser real cuando el formato tiene una gramática compleja. También conviene compilar y nombrar patrones reutilizados.

### 6.9.2. Ejemplo mínimo

```python
import re

patron = re.compile(r"^(?P<sensor>[A-Z]+)-(?P<id>\d+)$")
m = patron.fullmatch("IMU-17")
if m:
    print(m.group("sensor"), int(m.group("id")))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.9.3. Código explicativo previsto

`06_09_expresiones_regulares_con_re.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Expresiones regulares con re** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.9.4. Ideas importantes

- **re** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **pattern** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **match** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **search** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **groups** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las expresiones regulares describen patrones de texto y son útiles para validaciones y extracción moderadamente estructuradas.

### 6.9.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| No usar raw strings y duplicar escapes confusos. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Validar formatos complejos con una regex inmanejable. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `match` cuando realmente se necesita `fullmatch` o `search`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.9.6. Ejercicio propuesto

Valida identificadores con formato tres letras mayúsculas, guion y cuatro dígitos.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.9.7. Mini resumen

Las expresiones regulares describen patrones de texto y son útiles para validaciones y extracción moderadamente estructuradas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.9.8. Conexiones con otros apartados

- [6.8. random y generación pseudoaleatoria](#6-8-random-y-generacion-pseudoaleatoria): concepto anterior dentro del mismo bloque.
- [6.10. itertools y functools](#6-10-itertools-y-functools): siguiente paso dentro del mismo bloque.

---
<a id="6-10-itertools-y-functools"></a>

## 6.10. itertools y functools

> Estas bibliotecas aportan combinadores de iteración y herramientas funcionales reutilizables.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["6. Módulos, paquetes y biblioteca estándar"] --> A["6.10. itertools y functools"]
    A --> C1["itertools"]
    A --> C2["functools"]
    A --> C3["chain"]
    A --> C4["islice"]
    A --> C5["partial"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-modulos-paquetes-y-biblioteca-estandar" "Ir a 6. Módulos, paquetes y biblioteca estándar"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#6-10-itertools-y-functools" "Ir a 6.10"
```

---

### 6.10.1. Objetivo e idea principal

`itertools` construye iteradores eficientes para cadenas, combinaciones, cortes y agrupaciones. `functools` incluye herramientas como `partial`, `lru_cache`, `cached_property`, `reduce` y `wraps`. No hay que memorizar cada función; conviene reconocer los problemas que resuelven.

`lru_cache` puede transformar radicalmente ciertas funciones puras costosas, pero introduce memoria y presupone que los argumentos son hashables y que reutilizar resultados es semánticamente válido.

### 6.10.2. Ejemplo mínimo

```python
from itertools import chain, islice
from functools import partial

print(list(chain([1, 2], [3, 4])))
print(list(islice(range(100), 5, 10)))

potencia_de_2 = partial(pow, 2)
print(potencia_de_2(8))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 6.10.3. Código explicativo previsto

`06_10_itertools_y_functools.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **itertools y functools** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 6.10.4. Ideas importantes

- **itertools** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **functools** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **chain** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **islice** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **partial** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Estas bibliotecas aportan combinadores de iteración y herramientas funcionales reutilizables.

### 6.10.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Reimplementar herramientas que ya existen en itertools. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `reduce` cuando `sum`, `min` o un bucle son más claros. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Cachear funciones con efectos laterales. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 6.10.6. Ejercicio propuesto

Resuelve una concatenación perezosa de tres iterables con `chain` y crea una función parametrizada con `partial`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 6.10.7. Mini resumen

Estas bibliotecas aportan combinadores de iteración y herramientas funcionales reutilizables. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 6.10.8. Conexiones con otros apartados

- [6.9. Expresiones regulares con re](#6-9-expresiones-regulares-con-re): concepto anterior dentro del mismo bloque.

---

<a id="7-errores-excepciones-archivos-y-diagnostico"></a>

# 7. Errores, excepciones, archivos y diagnóstico

Los programas reales fallan: datos inválidos, archivos inexistentes, errores de red o estados no previstos. Python utiliza excepciones para separar el flujo normal de los casos excepcionales. Este bloque enseña a capturar solo lo que se puede gestionar, a liberar recursos con `with`, a trabajar con archivos de texto/binarios y a registrar información útil para diagnosticar problemas.

## Bibliografía y enlaces de interés

- [Errors and Exceptions](https://docs.python.org/3.14/tutorial/errors.html)
- [Built-in Exceptions](https://docs.python.org/3.14/library/exceptions.html)
- [with statement](https://docs.python.org/3.14/reference/compound_stmts.html#the-with-statement)
- [logging](https://docs.python.org/3.14/library/logging.html)
- [pdb](https://docs.python.org/3.14/library/pdb.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["7. Errores, excepciones, archivos y<br/>diagnóstico"]
    P --> S
    S --> A1["7.1. Errores de sintaxis frente a<br/>excepciones"]
    S --> A2["7.2. try, except, else y finally"]
    S --> A3["7.3. raise, excepciones propias y<br/>encadenamiento"]
    S --> A4["7.4. Context managers y sentencia with"]
    S --> A5["7.5. Archivos de texto, binarios y<br/>codificación"]
    S --> A6["7.6. Logging: niveles, mensajes y<br/>contexto"]
    S --> A7["7.7. Depuración con breakpoint() y pdb"]
    S --> A8["7.8. Interfaces de línea de comandos<br/>con argparse"]
    classDef root fill:#f3f0ff,stroke:#6f42c1,stroke-width:2px;
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class P root;
    class S section;
    class A1 item;
    class A2 item;
    class A3 item;
    class A4 item;
    class A5 item;
    class A6 item;
    class A7 item;
    class A8 item;
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python#inicio" "Ir a Python"
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir al apartado 7"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-1-errores-de-sintaxis-frente-a-excepciones" "Ir a 7.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-2-try-except-else-y-finally" "Ir a 7.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-3-raise-excepciones-propias-y-encadenamiento" "Ir a 7.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-4-context-managers-y-sentencia-with" "Ir a 7.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-5-archivos-de-texto-binarios-y-codificacion" "Ir a 7.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-6-logging-niveles-mensajes-y-contexto" "Ir a 7.6"
    click A7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-7-depuracion-con-breakpoint-y-pdb" "Ir a 7.7"
    click A8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-8-interfaces-de-linea-de-comandos-con-argparse" "Ir a 7.8"
```

---

<a id="7-1-errores-de-sintaxis-frente-a-excepciones"></a>

## 7.1. Errores de sintaxis frente a excepciones

> Un SyntaxError impide analizar el programa; una excepción aparece durante la ejecución de código sintácticamente válido.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["7. Errores, excepciones, archivos y diagnóstico"] --> A["7.1. Errores de sintaxis frente a excepciones"]
    A --> C1["SyntaxError"]
    A --> C2["exception"]
    A --> C3["traceback"]
    A --> C4["runtime"]
    A --> C5["TypeError"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir a 7. Errores, excepciones, archivos y diagnóstico"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-1-errores-de-sintaxis-frente-a-excepciones" "Ir a 7.1"
```

---

### 7.1.1. Objetivo e idea principal

El traceback muestra la cadena de llamadas que llevó al error y suele ser la primera fuente de diagnóstico. Leerlo desde abajo identifica el tipo y mensaje de la excepción; subir por las llamadas permite localizar cómo se llegó a ese estado.

No todas las excepciones son “fallos inesperados”: algunas forman parte de una API, por ejemplo `KeyError` al pedir una clave inexistente o `StopIteration` dentro del protocolo de iteración.

### 7.1.2. Ejemplo mínimo

```python
def dividir(a, b):
    return a / b

try:
    print(dividir(10, 0))
except ZeroDivisionError as exc:
    print(type(exc).__name__, exc)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 7.1.3. Código explicativo previsto

`07_01_errores_de_sintaxis_frente_a_excepciones.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Errores de sintaxis frente a excepciones** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 7.1.4. Ideas importantes

- **SyntaxError** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **exception** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **traceback** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **runtime** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **TypeError** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un SyntaxError impide analizar el programa; una excepción aparece durante la ejecución de código sintácticamente válido.

### 7.1.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Leer solo la primera línea del traceback. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Capturar una excepción sin entender su origen. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir error lógico con excepción: un programa puede dar un resultado incorrecto sin lanzar nada. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 7.1.6. Ejercicio propuesto

Provoca y estudia `ValueError`, `TypeError`, `KeyError` y `IndexError`; identifica qué información aporta cada traceback.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 7.1.7. Mini resumen

Un SyntaxError impide analizar el programa; una excepción aparece durante la ejecución de código sintácticamente válido. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 7.1.8. Conexiones con otros apartados

- [7.2. try, except, else y finally](#7-2-try-except-else-y-finally): siguiente paso dentro del mismo bloque.

---
<a id="7-2-try-except-else-y-finally"></a>

## 7.2. try, except, else y finally

> Cada parte del bloque tiene un propósito: capturar, continuar tras éxito y garantizar limpieza.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["7. Errores, excepciones, archivos y diagnóstico"] --> A["7.2. try, except, else y finally"]
    A --> C1["try"]
    A --> C2["except"]
    A --> C3["else"]
    A --> C4["finally"]
    A --> C5["scope"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir a 7. Errores, excepciones, archivos y diagnóstico"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-2-try-except-else-y-finally" "Ir a 7.2"
```

---

### 7.2.1. Objetivo e idea principal

El `try` debería contener la parte mínima susceptible de lanzar la excepción que se quiere manejar. `else` ejecuta código solo si el `try` termina sin excepción; `finally` se ejecuta tanto si hubo error como si no y se reserva para limpieza que no pueda expresarse mejor con un context manager.

Capturar `Exception` puede ser correcto en fronteras de aplicación donde se registra y transforma el fallo, pero no es una licencia para ignorar errores.

### 7.2.2. Ejemplo mínimo

```python
def convertir_entero(texto):
    try:
        valor = int(texto)
    except ValueError:
        return None
    else:
        return valor
    finally:
        pass  # aquí solo iría limpieza necesaria

print(convertir_entero("42"))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 7.2.3. Código explicativo previsto

`07_02_try_except_else_y_finally.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **try, except, else y finally** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 7.2.4. Ideas importantes

- **try** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **except** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **else** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **finally** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **scope** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Cada parte del bloque tiene un propósito: capturar, continuar tras éxito y garantizar limpieza.

### 7.2.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| `except:` desnudo que captura incluso señales especiales. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Un try enorme que atrapa errores no relacionados. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Un `finally` que oculta la excepción original al lanzar otra sin contexto. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 7.2.6. Ejercicio propuesto

Escribe una función que cargue un entero de texto y diferencie valor inválido de valor válido 0.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 7.2.7. Mini resumen

Cada parte del bloque tiene un propósito: capturar, continuar tras éxito y garantizar limpieza. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 7.2.8. Conexiones con otros apartados

- [7.1. Errores de sintaxis frente a excepciones](#7-1-errores-de-sintaxis-frente-a-excepciones): concepto anterior dentro del mismo bloque.
- [7.3. raise, excepciones propias y encadenamiento](#7-3-raise-excepciones-propias-y-encadenamiento): siguiente paso dentro del mismo bloque.

---
<a id="7-3-raise-excepciones-propias-y-encadenamiento"></a>

## 7.3. raise, excepciones propias y encadenamiento

> Una excepción propia comunica un fallo del dominio mejor que un mensaje genérico.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["7. Errores, excepciones, archivos y diagnóstico"] --> A["7.3. raise, excepciones propias y encadenamiento"]
    A --> C1["raise"]
    A --> C2["custom exception"]
    A --> C3["raise from"]
    A --> C4["__cause__"]
    A --> C5["jerarquía"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir a 7. Errores, excepciones, archivos y diagnóstico"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-3-raise-excepciones-propias-y-encadenamiento" "Ir a 7.3"
```

---

### 7.3.1. Objetivo e idea principal

Las excepciones personalizadas suelen heredar de `Exception` o de una subclase apropiada. `raise ... from exc` conserva la relación causal cuando se traduce un error de bajo nivel a uno del dominio. Esto produce tracebacks más informativos y APIs más estables.

No es necesario crear una clase nueva para cada posible fallo. Una excepción propia merece la pena cuando el llamador necesita distinguir ese tipo de error o cuando mejora claramente la semántica.

### 7.3.2. Ejemplo mínimo

```python
class ConfiguracionError(Exception):
    pass


def leer_frecuencia(texto):
    try:
        valor = float(texto)
    except ValueError as exc:
        raise ConfiguracionError("frecuencia inválida") from exc
    if valor <= 0:
        raise ConfiguracionError("la frecuencia debe ser positiva")
    return valor
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 7.3.3. Código explicativo previsto

`07_03_raise_excepciones_propias_y_encadenamiento.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **raise, excepciones propias y encadenamiento** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 7.3.4. Ideas importantes

- **raise** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **custom exception** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **raise from** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__cause__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **jerarquía** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una excepción propia comunica un fallo del dominio mejor que un mensaje genérico.

### 7.3.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear jerarquías enormes sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Perder la causa original al traducir errores. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar excepciones para control de flujo normal extremadamente frecuente sin razón. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 7.3.6. Ejercicio propuesto

Define una excepción para configuración inválida y traduce un `ValueError` conservando su causa.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 7.3.7. Mini resumen

Una excepción propia comunica un fallo del dominio mejor que un mensaje genérico. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 7.3.8. Conexiones con otros apartados

- [7.2. try, except, else y finally](#7-2-try-except-else-y-finally): concepto anterior dentro del mismo bloque.
- [7.4. Context managers y sentencia with](#7-4-context-managers-y-sentencia-with): siguiente paso dentro del mismo bloque.

---
<a id="7-4-context-managers-y-sentencia-with"></a>

## 7.4. Context managers y sentencia with

> `with` delimita la adquisición y liberación de un recurso incluso si ocurre una excepción.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["7. Errores, excepciones, archivos y diagnóstico"] --> A["7.4. Context managers y sentencia with"]
    A --> C1["with"]
    A --> C2["context manager"]
    A --> C3["__enter__"]
    A --> C4["__exit__"]
    A --> C5["resource"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir a 7. Errores, excepciones, archivos y diagnóstico"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-4-context-managers-y-sentencia-with" "Ir a 7.4"
```

---

### 7.4.1. Objetivo e idea principal

Archivos, locks, conexiones y otros recursos pueden necesitar limpieza determinista. `with` centraliza ese patrón y evita olvidarse de cerrar recursos en caminos de error. Más adelante se construirán context managers propios.

No todos los objetos que necesitan limpieza implementan un context manager, pero cuando lo hacen, usarlo suele ser la opción más segura y legible.

### 7.4.2. Ejemplo mínimo

```python
from pathlib import Path

ruta = Path("ejemplo.txt")
with ruta.open("w", encoding="utf-8") as f:
    f.write("línea 1\n")
    f.write("línea 2\n")

with ruta.open("r", encoding="utf-8") as f:
    print(f.read())
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 7.4.3. Comparación o conexión con C++

Cuando se compare este concepto con C++, la referencia base es [RAII y gestión de recursos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp). La comparación se utiliza para aclarar **diferencias de modelo mental**, no para traducir sintaxis línea por línea.

### 7.4.4. Código explicativo previsto

`07_04_context_managers_y_sentencia_with.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Context managers y sentencia with** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 7.4.5. Ideas importantes

- **with** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **context manager** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__enter__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **__exit__** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **resource** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `with` delimita la adquisición y liberación de un recurso incluso si ocurre una excepción.

### 7.4.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Abrir archivos y olvidar `close()`. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Mantener un recurso abierto mucho más tiempo del necesario. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Capturar errores dentro del context manager sin saber si deben propagarse. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 7.4.7. Ejercicio propuesto

Escribe un archivo dentro de `with`, provoca una excepción antes de terminar y verifica después que el archivo quedó cerrado.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 7.4.8. Mini resumen

`with` delimita la adquisición y liberación de un recurso incluso si ocurre una excepción. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 7.4.9. Conexiones con otros apartados

- [7.3. raise, excepciones propias y encadenamiento](#7-3-raise-excepciones-propias-y-encadenamiento): concepto anterior dentro del mismo bloque.
- [7.5. Archivos de texto, binarios y codificación](#7-5-archivos-de-texto-binarios-y-codificacion): siguiente paso dentro del mismo bloque.
- [RAII y gestión de recursos en C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp): comparación con el modelo de C++ cuando resulte útil.

---
<a id="7-5-archivos-de-texto-binarios-y-codificacion"></a>

## 7.5. Archivos de texto, binarios y codificación

> Abrir un archivo exige decidir modo, texto/binario y codificación.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["7. Errores, excepciones, archivos y diagnóstico"] --> A["7.5. Archivos de texto, binarios y codificación"]
    A --> C1["open"]
    A --> C2["text mode"]
    A --> C3["binary mode"]
    A --> C4["encoding"]
    A --> C5["newline"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir a 7. Errores, excepciones, archivos y diagnóstico"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-5-archivos-de-texto-binarios-y-codificacion" "Ir a 7.5"
```

---

### 7.5.1. Objetivo e idea principal

En modo texto Python decodifica bytes a `str` usando una codificación. Para formatos binarios se usan `rb`/`wb` y se trabaja con `bytes`. Es buena práctica especificar `encoding="utf-8"` en archivos de texto cuyo formato controla el proyecto.

Para archivos grandes puede ser mejor iterar línea a línea que llamar a `read()` y cargarlo entero en memoria. La escritura crítica puede requerir estrategias atómicas, que se pueden implementar escribiendo a un temporal y renombrando.

### 7.5.2. Ejemplo mínimo

```python
from pathlib import Path

ruta = Path("datos.txt")
ruta.write_text("A\nB\nC\n", encoding="utf-8")

for linea in ruta.read_text(encoding="utf-8").splitlines():
    print(linea)

binario = Path("paquete.bin")
binario.write_bytes(bytes([1, 2, 3, 255]))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 7.5.3. Código explicativo previsto

`07_05_archivos_de_texto_binarios_y_codificacion.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Archivos de texto, binarios y codificación** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 7.5.4. Ideas importantes

- **open** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **text mode** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **binary mode** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **encoding** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **newline** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Abrir un archivo exige decidir modo, texto/binario y codificación.

### 7.5.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Depender de la codificación por defecto de la máquina. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Leer un archivo enorme completo sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Abrir un archivo binario como texto. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 7.5.6. Ejercicio propuesto

Crea un archivo UTF-8 con caracteres acentuados y otro binario; compara lo que devuelven `read_text` y `read_bytes`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 7.5.7. Mini resumen

Abrir un archivo exige decidir modo, texto/binario y codificación. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 7.5.8. Conexiones con otros apartados

- [7.4. Context managers y sentencia with](#7-4-context-managers-y-sentencia-with): concepto anterior dentro del mismo bloque.
- [7.6. Logging: niveles, mensajes y contexto](#7-6-logging-niveles-mensajes-y-contexto): siguiente paso dentro del mismo bloque.

---
<a id="7-6-logging-niveles-mensajes-y-contexto"></a>

## 7.6. Logging: niveles, mensajes y contexto

> `logging` separa los mensajes de diagnóstico de la salida normal del programa.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["7. Errores, excepciones, archivos y diagnóstico"] --> A["7.6. Logging: niveles, mensajes y contexto"]
    A --> C1["logging"]
    A --> C2["DEBUG"]
    A --> C3["INFO"]
    A --> C4["WARNING"]
    A --> C5["ERROR"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir a 7. Errores, excepciones, archivos y diagnóstico"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-6-logging-niveles-mensajes-y-contexto" "Ir a 7.6"
```

---

### 7.6.1. Objetivo e idea principal

Los niveles permiten controlar el detalle sin editar cada `print`. Una biblioteca normalmente obtiene un logger con `logging.getLogger(__name__)` y deja la configuración global a la aplicación. Los mensajes deberían aportar contexto accionable: qué operación falló, sobre qué recurso y con qué identificador.

El logging no sustituye a las excepciones: una excepción modela control de errores; un log registra información para observabilidad.

### 7.6.2. Ejemplo mínimo

```python
import logging

logger = logging.getLogger(__name__)


def procesar(sensor, valor):
    logger.debug("Procesando sensor=%s valor=%s", sensor, valor)
    if valor < 0:
        logger.warning("Valor negativo en %s: %s", sensor, valor)
    return abs(valor)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 7.6.3. Código explicativo previsto

`07_06_logging_niveles_mensajes_y_contexto.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Logging: niveles, mensajes y contexto** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 7.6.4. Ideas importantes

- **logging** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **DEBUG** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **INFO** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **WARNING** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **ERROR** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `logging` separa los mensajes de diagnóstico de la salida normal del programa.

### 7.6.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Configurar logging global dentro de una biblioteca importable. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar `print` para todo diagnóstico. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Registrar secretos o datos sensibles. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 7.6.6. Ejercicio propuesto

Sustituye varios `print` de diagnóstico por un logger y prueba dos niveles de configuración.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 7.6.7. Mini resumen

`logging` separa los mensajes de diagnóstico de la salida normal del programa. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 7.6.8. Conexiones con otros apartados

- [7.5. Archivos de texto, binarios y codificación](#7-5-archivos-de-texto-binarios-y-codificacion): concepto anterior dentro del mismo bloque.
- [7.7. Depuración con breakpoint() y pdb](#7-7-depuracion-con-breakpoint-y-pdb): siguiente paso dentro del mismo bloque.

---
<a id="7-7-depuracion-con-breakpoint-y-pdb"></a>

## 7.7. Depuración con breakpoint() y pdb

> Un depurador permite detener la ejecución e inspeccionar el estado real del programa.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["7. Errores, excepciones, archivos y diagnóstico"] --> A["7.7. Depuración con breakpoint() y pdb"]
    A --> C1["breakpoint"]
    A --> C2["pdb"]
    A --> C3["stack"]
    A --> C4["step"]
    A --> C5["inspect"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir a 7. Errores, excepciones, archivos y diagnóstico"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-7-depuracion-con-breakpoint-y-pdb" "Ir a 7.7"
```

---

### 7.7.1. Objetivo e idea principal

`breakpoint()` entra en el depurador configurado. Con `pdb` se pueden examinar variables, avanzar línea a línea, entrar en funciones y observar la pila. Los IDEs ofrecen interfaces gráficas sobre ideas similares.

El depurador es especialmente útil cuando el estado intermedio importa. Para regresiones reproducibles, una vez identificado el problema conviene convertirlo en una prueba automática.

### 7.7.2. Ejemplo mínimo

```python
def normalizar(x, minimo, maximo):
    # breakpoint()  # descomentar al depurar
    return (x - minimo) / (maximo - minimo)

print(normalizar(5, 0, 10))
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 7.7.3. Código explicativo previsto

`07_07_depuracion_con_breakpoint_y_pdb.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Depuración con breakpoint() y pdb** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 7.7.4. Ideas importantes

- **breakpoint** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **pdb** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **stack** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **step** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **inspect** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Un depurador permite detener la ejecución e inspeccionar el estado real del programa.

### 7.7.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Añadir prints aleatorios sin aislar la causa. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Corregir un bug sin añadir una prueba cuando es posible. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Dejar breakpoints accidentales en código publicado. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 7.7.6. Ejercicio propuesto

Depura una función con un error intencional y observa parámetros, variables locales y pila de llamadas.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 7.7.7. Mini resumen

Un depurador permite detener la ejecución e inspeccionar el estado real del programa. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 7.7.8. Conexiones con otros apartados

- [7.6. Logging: niveles, mensajes y contexto](#7-6-logging-niveles-mensajes-y-contexto): concepto anterior dentro del mismo bloque.
- [7.8. Interfaces de línea de comandos con argparse](#7-8-interfaces-de-linea-de-comandos-con-argparse): siguiente paso dentro del mismo bloque.

---
<a id="7-8-interfaces-de-linea-de-comandos-con-argparse"></a>

## 7.8. Interfaces de línea de comandos con argparse

> `argparse` convierte argumentos de terminal en una interfaz documentada y validable.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["7. Errores, excepciones, archivos y diagnóstico"] --> A["7.8. Interfaces de línea de comandos con argparse"]
    A --> C1["argparse"]
    A --> C2["CLI"]
    A --> C3["options"]
    A --> C4["positional"]
    A --> C5["--help"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-errores-excepciones-archivos-y-diagnostico" "Ir a 7. Errores, excepciones, archivos y diagnóstico"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3)#7-8-interfaces-de-linea-de-comandos-con-argparse" "Ir a 7.8"
```

---

### 7.8.1. Objetivo e idea principal

Una aplicación de terminal debería ofrecer ayuda, nombres claros y mensajes de error razonables. `argparse` genera parsing y `--help` sin tener que manipular manualmente `sys.argv`. Para herramientas instalables, más adelante se verá cómo publicar entry points desde `pyproject.toml`.

La lógica de dominio debe permanecer separada del parsing para poder probarla sin simular la terminal.

### 7.8.2. Ejemplo mínimo

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("archivo")
parser.add_argument("--umbral", type=float, default=0.5)
# args = parser.parse_args()
# print(args.archivo, args.umbral)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 7.8.3. Código explicativo previsto

`07_08_interfaces_de_linea_de_comandos_con_argparse.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Interfaces de línea de comandos con argparse** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 7.8.4. Ideas importantes

- **argparse** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **CLI** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **options** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **positional** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **--help** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `argparse` convierte argumentos de terminal en una interfaz documentada y validable.

### 7.8.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Procesar `sys.argv` manualmente para interfaces complejas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Mezclar parsing y algoritmo en una sola función. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar flags booleanos ambiguos sin documentación. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 7.8.6. Ejercicio propuesto

Diseña una CLI con archivo de entrada, opción `--salida` y un umbral numérico; comprueba el texto de `--help`.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 7.8.7. Mini resumen

`argparse` convierte argumentos de terminal en una interfaz documentada y validable. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 7.8.8. Conexiones con otros apartados

- [7.7. Depuración con breakpoint() y pdb](#7-7-depuracion-con-breakpoint-y-pdb): concepto anterior dentro del mismo bloque.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Python-(4) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))

La siguiente página continúa con **8. Programación orientada a objetos en Python**.

> **Siguiente lectura recomendada:** [8.1. Clases, instancias, self y __init__](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4)#8-1-clases-instancias-self-y-init)

---

[⬆️ Volver al índice de esta página](#indice-python-3)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
