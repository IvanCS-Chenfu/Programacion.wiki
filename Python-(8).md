<a id="inicio-python-8"></a>

# Python (8)

> Continuación de la hoja **Python**. Esta página contiene los apartados **13 a 13** del temario general.

## ⬅️ Páginas anteriores

- [Volver a Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
- [Volver a Python-(2)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(2))
- [Volver a Python-(3)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(3))
- [Volver a Python-(4)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(4))
- [Volver a Python-(5)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(5))
- [Volver a Python-(6)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(6))
- [Volver a Python-(7)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(7))

## ➡️ Página siguiente

- [Ir a Python-(9)](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9))

---

<a id="indice-python-8"></a>

## 📑 Índice de esta página

13. **Matplotlib: visualización y representación de resultados**
   - [13.1. Figure, Axes y API orientada a objetos](#13-1-figure-axes-y-api-orientada-a-objetos)
   - [13.2. Gráficos de líneas, etiquetas, grid y leyenda](#13-2-graficos-de-lineas-etiquetas-grid-y-leyenda)
   - [13.3. Scatter, barras e histogramas](#13-3-scatter-barras-e-histogramas)
   - [13.4. Múltiples Axes y subplots](#13-4-multiples-axes-y-subplots)
   - [13.5. imshow, matrices e imágenes](#13-5-imshow-matrices-e-imagenes)
   - [13.6. Escalas, ticks y representación logarítmica](#13-6-escalas-ticks-y-representacion-logaritmica)
   - [13.7. Representación 3D básica](#13-7-representacion-3d-basica)
   - [13.8. Animaciones y datos que cambian con el tiempo](#13-8-animaciones-y-datos-que-cambian-con-el-tiempo)
   - [13.9. Guardar figuras y reproducibilidad visual](#13-9-guardar-figuras-y-reproducibilidad-visual)
   - [13.10. Integración NumPy + Matplotlib](#13-10-integracion-numpy-matplotlib)

---

<a id="13-matplotlib-visualizacion-y-representacion-de-resultados"></a>

# 13. Matplotlib: visualización y representación de resultados

Matplotlib se desarrolla porque una parte importante del aprendizaje técnico consiste en **ver los datos**. Se prioriza la interfaz orientada a objetos `Figure`/`Axes`, etiquetas y unidades, gráficos de líneas, scatter, barras, histogramas, imágenes, múltiples ejes, 3D básico, animación y guardado. El objetivo es crear figuras que expliquen resultados, no decorar gráficos.

## Bibliografía y enlaces de interés

- [Matplotlib documentation](https://matplotlib.org/stable/)
- [Quick start guide](https://matplotlib.org/stable/users/explain/quick_start.html)
- [Plot types](https://matplotlib.org/stable/plot_types/index.html)
- [Using Matplotlib](https://matplotlib.org/stable/users/index.html)

> Estas fuentes sirven como referencia técnica del apartado. La explicación de la wiki se organiza pedagógicamente y no pretende copiar la estructura de la documentación oficial.

## Mapa del apartado

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "htmlLabels": true, "curve": "basis"}, "theme": "default"}}%%
flowchart LR
    P([Python])
    S["13. Matplotlib: visualización y<br/>representación de resultados"]
    P --> S
    S --> A1["13.1. Figure, Axes y API orientada a<br/>objetos"]
    S --> A2["13.2. Gráficos de líneas, etiquetas,<br/>grid y leyenda"]
    S --> A3["13.3. Scatter, barras e histogramas"]
    S --> A4["13.4. Múltiples Axes y subplots"]
    S --> A5["13.5. imshow, matrices e imágenes"]
    S --> A6["13.6. Escalas, ticks y representación<br/>logarítmica"]
    S --> A7["13.7. Representación 3D básica"]
    S --> A8["13.8. Animaciones y datos que cambian<br/>con el tiempo"]
    S --> A9["13.9. Guardar figuras y<br/>reproducibilidad visual"]
    S --> A10["13.10. Integración NumPy + Matplotlib"]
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
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir al apartado 13"
    click A1 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-1-figure-axes-y-api-orientada-a-objetos" "Ir a 13.1"
    click A2 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-2-graficos-de-lineas-etiquetas-grid-y-leyenda" "Ir a 13.2"
    click A3 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-3-scatter-barras-e-histogramas" "Ir a 13.3"
    click A4 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-4-multiples-axes-y-subplots" "Ir a 13.4"
    click A5 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-5-imshow-matrices-e-imagenes" "Ir a 13.5"
    click A6 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-6-escalas-ticks-y-representacion-logaritmica" "Ir a 13.6"
    click A7 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-7-representacion-3d-basica" "Ir a 13.7"
    click A8 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-8-animaciones-y-datos-que-cambian-con-el-tiempo" "Ir a 13.8"
    click A9 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-9-guardar-figuras-y-reproducibilidad-visual" "Ir a 13.9"
    click A10 "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-10-integracion-numpy-matplotlib" "Ir a 13.10"
```

---

<a id="13-1-figure-axes-y-api-orientada-a-objetos"></a>

## 13.1. Figure, Axes y API orientada a objetos

> Una Figure es el lienzo completo; cada Axes es una región de datos con ejes, títulos y artistas.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.1. Figure, Axes y API orientada a objetos"]
    A --> C1["Figure"]
    A --> C2["Axes"]
    A --> C3["Artist"]
    A --> C4["plt.subplots"]
    A --> C5["OO API"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-1-figure-axes-y-api-orientada-a-objetos" "Ir a 13.1"
```

---

### 13.1.1. Objetivo e idea principal

`plt.subplots()` crea Figure y Axes y es un punto de entrada claro. Después se llama `ax.plot`, `ax.set_xlabel`, etc. `pyplot` sigue siendo útil para creación y presentación, pero mantener referencias explícitas a los Axes facilita figuras complejas y funciones reutilizables.

Una función de visualización bien diseñada puede recibir un Axes existente y dibujar sobre él, evitando decidir siempre dónde o cómo se muestra la figura.

### 13.1.2. Ejemplo mínimo

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 200)
y = np.sin(x)

fig, ax = plt.subplots()
ax.plot(x, y)
ax.set_xlabel("Ángulo [rad]")
ax.set_ylabel("sin(x)")
ax.set_title("Función seno")
# plt.show()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.1.3. Código explicativo previsto

`13_01_figure_axes_y_api_orientada_a_objetos.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Figure, Axes y API orientada a objetos** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.1.4. Resultado visual previsto

Primera figura completa con título, ejes y unidades.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 13.1.5. Ideas importantes

- **Figure** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Axes** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Artist** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **plt.subplots** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **OO API** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una Figure es el lienzo completo; cada Axes es una región de datos con ejes, títulos y artistas.

### 13.1.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Confundir Figure y Axes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar estado global de pyplot en funciones complejas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No etiquetar unidades. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.1.7. Ejercicio propuesto

Crea una función que reciba `ax`, `x` e `y` y dibuje una curva sin llamar a `plt.show()` dentro.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.1.8. Mini resumen

Una Figure es el lienzo completo; cada Axes es una región de datos con ejes, títulos y artistas. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.1.9. Conexiones con otros apartados

- [13.2. Gráficos de líneas, etiquetas, grid y leyenda](#13-2-graficos-de-lineas-etiquetas-grid-y-leyenda): siguiente paso dentro del mismo bloque.

---
<a id="13-2-graficos-de-lineas-etiquetas-grid-y-leyenda"></a>

## 13.2. Gráficos de líneas, etiquetas, grid y leyenda

> Las líneas son apropiadas cuando existe continuidad u orden natural en la variable horizontal.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.2. Gráficos de líneas, etiquetas, grid y leyenda"]
    A --> C1["plot"]
    A --> C2["label"]
    A --> C3["legend"]
    A --> C4["grid"]
    A --> C5["line"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-2-graficos-de-lineas-etiquetas-grid-y-leyenda" "Ir a 13.2"
```

---

### 13.2.1. Objetivo e idea principal

Una leyenda necesita etiquetas significativas; una rejilla puede ayudar a leer valores pero no debería dominar la figura. Diferenciar series debe hacerse con etiquetas y estilos que funcionen también en impresión y accesibilidad, no solo por un color concreto.

La escala de los ejes y sus límites pueden cambiar la percepción. Ajustarlos manualmente solo cuando existe una razón semántica.

### 13.2.2. Ejemplo mínimo

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 5, 100)
fig, ax = plt.subplots()
ax.plot(x, x, label="x")
ax.plot(x, x**2, label="x²")
ax.set_xlabel("x")
ax.set_ylabel("valor")
ax.grid(True, alpha=0.3)
ax.legend()
# plt.show()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.2.3. Código explicativo previsto

`13_02_graficos_de_lineas_etiquetas_grid_y_leyenda.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Gráficos de líneas, etiquetas, grid y leyenda** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.2.4. Resultado visual previsto

Gráfica de dos curvas con lectura clara.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 13.2.5. Ideas importantes

- **plot** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **label** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **legend** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **grid** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **line** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Las líneas son apropiadas cuando existe continuidad u orden natural en la variable horizontal.

### 13.2.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar línea para datos sin orden donde scatter sería mejor. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Leyendas con nombres “serie1”. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Manipular límites para exagerar diferencias sin explicarlo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.2.7. Ejercicio propuesto

Representa dos magnitudes continuas y añade unidades, leyenda y una rejilla discreta.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.2.8. Mini resumen

Las líneas son apropiadas cuando existe continuidad u orden natural en la variable horizontal. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.2.9. Conexiones con otros apartados

- [13.1. Figure, Axes y API orientada a objetos](#13-1-figure-axes-y-api-orientada-a-objetos): concepto anterior dentro del mismo bloque.
- [13.3. Scatter, barras e histogramas](#13-3-scatter-barras-e-histogramas): siguiente paso dentro del mismo bloque.

---
<a id="13-3-scatter-barras-e-histogramas"></a>

## 13.3. Scatter, barras e histogramas

> Cada tipo de gráfico responde a preguntas distintas: relación, comparación categórica o distribución.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.3. Scatter, barras e histogramas"]
    A --> C1["scatter"]
    A --> C2["bar"]
    A --> C3["hist"]
    A --> C4["distribution"]
    A --> C5["categorical"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-3-scatter-barras-e-histogramas" "Ir a 13.3"
```

---

### 13.3.1. Objetivo e idea principal

`scatter` muestra pares de observaciones y permite estudiar correlaciones o agrupaciones. `bar` compara categorías discretas. `hist` aproxima una distribución y depende del número/estrategia de bins. Elegir un gráfico correcto es una decisión analítica antes que estética.

Un histograma no es una curva de probabilidad exacta; cambiar bins puede alterar mucho su apariencia.

### 13.3.2. Ejemplo mínimo

```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(7)
x = rng.normal(size=300)
y = 2 * x + rng.normal(scale=0.5, size=300)

fig, ax = plt.subplots()
ax.scatter(x, y, s=15)
ax.set_xlabel("x")
ax.set_ylabel("y")
# plt.show()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.3.3. Código explicativo previsto

`13_03_scatter_barras_e_histogramas.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Scatter, barras e histogramas** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.3.4. Resultado visual previsto

Tres figuras posteriores que muestren el mismo conjunto desde preguntas distintas.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 13.3.5. Ideas importantes

- **scatter** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **bar** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **hist** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **distribution** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **categorical** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Cada tipo de gráfico responde a preguntas distintas: relación, comparación categórica o distribución.

### 13.3.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar barras para series temporales densas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Interpretar correlación visual como causalidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Elegir bins de histograma para favorecer una conclusión. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.3.7. Ejercicio propuesto

Genera una muestra aleatoria y decide qué pregunta responderías con scatter, bar e hist.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.3.8. Mini resumen

Cada tipo de gráfico responde a preguntas distintas: relación, comparación categórica o distribución. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.3.9. Conexiones con otros apartados

- [13.2. Gráficos de líneas, etiquetas, grid y leyenda](#13-2-graficos-de-lineas-etiquetas-grid-y-leyenda): concepto anterior dentro del mismo bloque.
- [13.4. Múltiples Axes y subplots](#13-4-multiples-axes-y-subplots): siguiente paso dentro del mismo bloque.

---
<a id="13-4-multiples-axes-y-subplots"></a>

## 13.4. Múltiples Axes y subplots

> Varias vistas relacionadas pueden organizarse en una misma Figure sin mezclar escalas incompatibles.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.4. Múltiples Axes y subplots"]
    A --> C1["subplots"]
    A --> C2["layout"]
    A --> C3["shared axes"]
    A --> C4["constrained layout"]
    A --> C5["comparison"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-4-multiples-axes-y-subplots" "Ir a 13.4"
```

---

### 13.4.1. Objetivo e idea principal

`plt.subplots(filas, columnas)` devuelve una estructura de Axes. Compartir ejes facilita comparar series con la misma escala. La figura debe tener una razón para agrupar paneles: mismo experimento, señales sincronizadas o vistas complementarias.

Evitar demasiados paneles diminutos. Cuando cada gráfico merece lectura independiente, varias figuras pueden ser mejores.

### 13.4.2. Ejemplo mínimo

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 2 * np.pi, 200)
fig, axes = plt.subplots(2, 1, sharex=True, constrained_layout=True)
axes[0].plot(x, np.sin(x))
axes[0].set_ylabel("sin")
axes[1].plot(x, np.cos(x))
axes[1].set_ylabel("cos")
axes[1].set_xlabel("Ángulo [rad]")
# plt.show()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.4.3. Código explicativo previsto

`13_04_multiples_axes_y_subplots.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Múltiples Axes y subplots** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.4.4. Resultado visual previsto

Figura de dos señales con eje temporal compartido.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 13.4.5. Ideas importantes

- **subplots** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **layout** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **shared axes** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **constrained layout** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **comparison** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Varias vistas relacionadas pueden organizarse en una misma Figure sin mezclar escalas incompatibles.

### 13.4.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Meter muchos paneles por ahorrar espacio. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Comparar escalas distintas sin señalizarlo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Usar ejes gemelos cuando generan ambigüedad visual. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.4.7. Ejercicio propuesto

Construye dos paneles sincronizados para posición y velocidad frente al mismo tiempo.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.4.8. Mini resumen

Varias vistas relacionadas pueden organizarse en una misma Figure sin mezclar escalas incompatibles. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.4.9. Conexiones con otros apartados

- [13.3. Scatter, barras e histogramas](#13-3-scatter-barras-e-histogramas): concepto anterior dentro del mismo bloque.
- [13.5. imshow, matrices e imágenes](#13-5-imshow-matrices-e-imagenes): siguiente paso dentro del mismo bloque.

---
<a id="13-5-imshow-matrices-e-imagenes"></a>

## 13.5. imshow, matrices e imágenes

> `imshow` representa arrays 2D como imágenes y requiere pensar en origen, extensión y mapa de valores.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.5. imshow, matrices e imágenes"]
    A --> C1["imshow"]
    A --> C2["image"]
    A --> C3["colormap"]
    A --> C4["colorbar"]
    A --> C5["extent"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-5-imshow-matrices-e-imagenes" "Ir a 13.5"
```

---

### 13.5.1. Objetivo e idea principal

Un array 2D puede representar una imagen de intensidad, una matriz de costes o un mapa. `colorbar` traduce color a valor y es esencial cuando el color representa una magnitud. `origin`, `extent` y `aspect` definen cómo se relacionan índices de array con coordenadas físicas.

El mapa de color debe elegirse según la semántica: secuencial para magnitudes ordenadas, divergente cuando existe un centro significativo, categórico para clases. No todo debe usar el clásico “jet”.

### 13.5.2. Ejemplo mínimo

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 100)
y = np.linspace(-2, 2, 80)
X, Y = np.meshgrid(x, y)
Z = np.exp(-(X**2 + Y**2))

fig, ax = plt.subplots()
im = ax.imshow(Z, origin="lower", extent=[-2, 2, -2, 2], aspect="auto")
fig.colorbar(im, ax=ax, label="intensidad")
# plt.show()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.5.3. Código explicativo previsto

`13_05_imshow_matrices_e_imagenes.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **imshow, matrices e imágenes** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.5.4. Resultado visual previsto

Mapa 2D con ejes físicos y colorbar.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 13.5.5. Ideas importantes

- **imshow** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **image** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **colormap** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **colorbar** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **extent** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `imshow` representa arrays 2D como imágenes y requiere pensar en origen, extensión y mapa de valores.

### 13.5.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| No añadir colorbar cuando el color codifica valor. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Confundir índice de píxel y coordenada física. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Elegir mapas de color que distorsionan percepción. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.5.7. Ejercicio propuesto

Representa una matriz de distancias 2D y añade una colorbar con unidades.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.5.8. Mini resumen

`imshow` representa arrays 2D como imágenes y requiere pensar en origen, extensión y mapa de valores. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.5.9. Conexiones con otros apartados

- [13.4. Múltiples Axes y subplots](#13-4-multiples-axes-y-subplots): concepto anterior dentro del mismo bloque.
- [13.6. Escalas, ticks y representación logarítmica](#13-6-escalas-ticks-y-representacion-logaritmica): siguiente paso dentro del mismo bloque.

---
<a id="13-6-escalas-ticks-y-representacion-logaritmica"></a>

## 13.6. Escalas, ticks y representación logarítmica

> La escala lineal no siempre es la más informativa; ejes logarítmicos permiten comparar órdenes de magnitud.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.6. Escalas, ticks y representación logarítmica"]
    A --> C1["log scale"]
    A --> C2["semilog"]
    A --> C3["ticks"]
    A --> C4["axis scale"]
    A --> C5["orders of magnitude"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-6-escalas-ticks-y-representacion-logaritmica" "Ir a 13.6"
```

---

### 13.6.1. Objetivo e idea principal

`ax.set_xscale("log")` o `set_yscale` cambia la transformación del eje. Un gráfico logarítmico exige valores compatibles y debe indicarse claramente. Los ticks y formateadores pueden adaptarse para fechas, porcentajes o notación científica.

Cambiar a log no es una técnica para “hacer recta” una figura sin explicación: modifica cómo el lector interpreta distancias.

### 13.6.2. Ejemplo mínimo

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.logspace(0, 4, 100)
y = 1 / x
fig, ax = plt.subplots()
ax.loglog(x, y)
ax.set_xlabel("x")
ax.set_ylabel("1/x")
# plt.show()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.6.3. Código explicativo previsto

`13_06_escalas_ticks_y_representacion_logaritmica.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Escalas, ticks y representación logarítmica** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.6.4. Resultado visual previsto

Comparación lineal frente a log-log.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 13.6.5. Ideas importantes

- **log scale** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **semilog** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **ticks** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **axis scale** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **orders of magnitude** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: La escala lineal no siempre es la más informativa; ejes logarítmicos permiten comparar órdenes de magnitud.

### 13.6.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Usar log con ceros/negativos sin estrategia. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Ocultar la escala en etiquetas. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Elegir escala por estética. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.6.7. Ejercicio propuesto

Grafica una ley de potencia en escala lineal y log-log; explica qué información se vuelve más visible.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.6.8. Mini resumen

La escala lineal no siempre es la más informativa; ejes logarítmicos permiten comparar órdenes de magnitud. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.6.9. Conexiones con otros apartados

- [13.5. imshow, matrices e imágenes](#13-5-imshow-matrices-e-imagenes): concepto anterior dentro del mismo bloque.
- [13.7. Representación 3D básica](#13-7-representacion-3d-basica): siguiente paso dentro del mismo bloque.

---
<a id="13-7-representacion-3d-basica"></a>

## 13.7. Representación 3D básica

> `mplot3d` permite curvas, puntos y superficies 3D, aunque no siempre mejora la comprensión.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.7. Representación 3D básica"]
    A --> C1["3D"]
    A --> C2["projection=3d"]
    A --> C3["surface"]
    A --> C4["scatter3D"]
    A --> C5["view"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-7-representacion-3d-basica" "Ir a 13.7"
```

---

### 13.7.1. Objetivo e idea principal

Una superficie puede ser útil para funciones de dos variables o trayectorias espaciales. Sin embargo, la proyección introduce oclusión y perspectiva; para datos cuantitativos a veces dos vistas 2D o un mapa de color son más claros.

El 3D debe justificarse por la dimensionalidad del problema, no como efecto visual.

### 13.7.2. Ejemplo mínimo

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(-2, 2, 40)
y = np.linspace(-2, 2, 40)
X, Y = np.meshgrid(x, y)
Z = np.sin(X) * np.cos(Y)

fig = plt.figure()
ax = fig.add_subplot(projection="3d")
ax.plot_surface(X, Y, Z)
# plt.show()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.7.3. Código explicativo previsto

`13_07_representacion_3d_basica.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Representación 3D básica** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.7.4. Resultado visual previsto

Pareja de vistas 3D y 2D del mismo campo.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 13.7.5. Ideas importantes

- **3D** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **projection=3d** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **surface** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **scatter3D** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **view** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: `mplot3d` permite curvas, puntos y superficies 3D, aunque no siempre mejora la comprensión.

### 13.7.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Añadir 3D a datos que se leen mejor en 2D. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No etiquetar los tres ejes. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Interpretar altura/perspectiva sin considerar proyección. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.7.7. Ejercicio propuesto

Representa la misma función como superficie 3D y como `imshow`/contour; decide cuál comunica mejor cada aspecto.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.7.8. Mini resumen

`mplot3d` permite curvas, puntos y superficies 3D, aunque no siempre mejora la comprensión. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.7.9. Conexiones con otros apartados

- [13.6. Escalas, ticks y representación logarítmica](#13-6-escalas-ticks-y-representacion-logaritmica): concepto anterior dentro del mismo bloque.
- [13.8. Animaciones y datos que cambian con el tiempo](#13-8-animaciones-y-datos-que-cambian-con-el-tiempo): siguiente paso dentro del mismo bloque.

---
<a id="13-8-animaciones-y-datos-que-cambian-con-el-tiempo"></a>

## 13.8. Animaciones y datos que cambian con el tiempo

> Matplotlib puede actualizar artistas para mostrar evolución temporal, útil cuando la dinámica es parte de la explicación.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.8. Animaciones y datos que cambian con el tiempo"]
    A --> C1["animation"]
    A --> C2["FuncAnimation"]
    A --> C3["update"]
    A --> C4["frame"]
    A --> C5["blitting"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-8-animaciones-y-datos-que-cambian-con-el-tiempo" "Ir a 13.8"
```

---

### 13.8.1. Objetivo e idea principal

`matplotlib.animation.FuncAnimation` llama repetidamente a una función de actualización. Una animación educativa debe mostrar un fenómeno temporal que una figura estática no explique igual de bien. Guardar vídeo/GIF añade dependencias de backend/codec que se resolverán cuando se creen los recursos del repositorio.

Para rendimiento, es preferible actualizar artistas existentes que borrar y redibujar toda la figura en cada frame.

### 13.8.2. Ejemplo mínimo

```python
# Esqueleto conceptual
# from matplotlib.animation import FuncAnimation
# fig, ax = plt.subplots()
# linea, = ax.plot([], [])
#
# def update(frame):
#     linea.set_data(...)
#     return (linea,)
#
# anim = FuncAnimation(fig, update, frames=100)
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.8.3. Código explicativo previsto

`13_08_animaciones_y_datos_que_cambian_con_el_tiempo.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Animaciones y datos que cambian con el tiempo** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.8.4. Resultado visual previsto

Animación posterior de trayectoria o señal incremental.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 13.8.5. Vídeo o animación prevista

Este es uno de los apartados donde un vídeo/GIF sí puede aportar información temporal real.

El recurso se añadirá solo si el comportamiento temporal aporta información que una captura estática no transmite.

### 13.8.6. Ideas importantes

- **animation** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **FuncAnimation** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **update** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **frame** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **blitting** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Matplotlib puede actualizar artistas para mostrar evolución temporal, útil cuando la dinámica es parte de la explicación.

### 13.8.7. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Crear animación cuando dos figuras estáticas bastan. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Recrear toda la Figure por frame. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Depender de un codec sin documentarlo. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.8.8. Ejercicio propuesto

Diseña qué variable pondrías en cada eje para animar una trayectoria 2D con un punto que avanza.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.8.9. Mini resumen

Matplotlib puede actualizar artistas para mostrar evolución temporal, útil cuando la dinámica es parte de la explicación. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.8.10. Conexiones con otros apartados

- [13.7. Representación 3D básica](#13-7-representacion-3d-basica): concepto anterior dentro del mismo bloque.
- [13.9. Guardar figuras y reproducibilidad visual](#13-9-guardar-figuras-y-reproducibilidad-visual): siguiente paso dentro del mismo bloque.

---
<a id="13-9-guardar-figuras-y-reproducibilidad-visual"></a>

## 13.9. Guardar figuras y reproducibilidad visual

> Una figura destinada a documentación debe poder regenerarse desde código con tamaño y resolución conocidos.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.9. Guardar figuras y reproducibilidad visual"]
    A --> C1["savefig"]
    A --> C2["dpi"]
    A --> C3["SVG"]
    A --> C4["PNG"]
    A --> C5["reproducibility"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-9-guardar-figuras-y-reproducibilidad-visual" "Ir a 13.9"
```

---

### 13.9.1. Objetivo e idea principal

`fig.savefig` permite guardar formatos raster como PNG y vectoriales como SVG/PDF. El formato depende del contenido y destino. Los gráficos con líneas/texto suelen beneficiarse de vectorial; imágenes densas pueden ser raster.

La figura debe generarse a partir de datos y código versionados siempre que sea posible. Editar manualmente una captura rompe reproducibilidad y dificulta actualizarla.

### 13.9.2. Ejemplo mínimo

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax.plot([0, 1, 2], [0, 1, 4])
ax.set_xlabel("x")
ax.set_ylabel("y")
fig.savefig("resultado.svg", bbox_inches="tight")
fig.savefig("resultado.png", dpi=150, bbox_inches="tight")
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.9.3. Código explicativo previsto

`13_09_guardar_figuras_y_reproducibilidad_visual.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Guardar figuras y reproducibilidad visual** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.9.4. Ideas importantes

- **savefig** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **dpi** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **SVG** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **PNG** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **reproducibility** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: Una figura destinada a documentación debe poder regenerarse desde código con tamaño y resolución conocidos.

### 13.9.5. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Guardar solo capturas de pantalla. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Recortar etiquetas por no revisar el layout. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Elegir DPI enorme sin necesidad. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.9.6. Ejercicio propuesto

Guarda la misma figura en SVG y PNG, compara tamaños y explica qué formato usarías en la wiki.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.9.7. Mini resumen

Una figura destinada a documentación debe poder regenerarse desde código con tamaño y resolución conocidos. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.9.8. Conexiones con otros apartados

- [13.8. Animaciones y datos que cambian con el tiempo](#13-8-animaciones-y-datos-que-cambian-con-el-tiempo): concepto anterior dentro del mismo bloque.
- [13.10. Integración NumPy + Matplotlib](#13-10-integracion-numpy-matplotlib): siguiente paso dentro del mismo bloque.

---
<a id="13-10-integracion-numpy-matplotlib"></a>

## 13.10. Integración NumPy + Matplotlib

> NumPy genera y transforma arrays; Matplotlib convierte esos resultados en representaciones visuales.

---

### Mapa del subapartado

```mermaid
flowchart LR
    S["13. Matplotlib: visualización y representación de resultados"] --> A["13.10. Integración NumPy + Matplotlib"]
    A --> C1["NumPy"]
    A --> C2["Matplotlib"]
    A --> C3["pipeline"]
    A --> C4["analysis"]
    A --> C5["visualization"]
    classDef section fill:#eef6ff,stroke:#0969da,stroke-width:1.5px;
    classDef item fill:#ffffff,stroke:#8c959f,stroke-width:1px;
    class S section;
    class A section;
    class C1 item;
    class C2 item;
    class C3 item;
    class C4 item;
    class C5 item;
    click S "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-matplotlib-visualizacion-y-representacion-de-resultados" "Ir a 13. Matplotlib: visualización y representación de resultados"
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(8)#13-10-integracion-numpy-matplotlib" "Ir a 13.10"
```

---

### 13.10.1. Objetivo e idea principal

La separación conceptual es útil: primero se calcula un resultado numérico reproducible y después se visualiza. La función de cálculo no debería depender de que exista una ventana gráfica; esto facilita tests y reutilización.

Muchos códigos grandes posteriores de la wiki seguirán el patrón datos → cálculo NumPy → figura Matplotlib → guardado opcional.

### 13.10.2. Ejemplo mínimo

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.linspace(0, 10, 500)
y = np.exp(-0.2 * x) * np.sin(2 * np.pi * x)

fig, ax = plt.subplots()
ax.plot(x, y)
ax.set_xlabel("Tiempo [s]")
ax.set_ylabel("Amplitud")
# plt.show()
```

El ejemplo es deliberadamente pequeño: su objetivo es aislar la idea del apartado antes de mezclarla con arquitectura, archivos o librerías adicionales.

### 13.10.3. Código explicativo previsto

`13_10_integracion_numpy_matplotlib.py`: se desarrollará **más adelante**, cuando se recorra la wiki apartado por apartado creando los programas completos del repositorio.

El futuro código deberá demostrar exactamente la idea de **Integración NumPy + Matplotlib** sin introducir dependencias que distraigan del concepto. El ejemplo mínimo anterior sí permanece dentro de la explicación porque ayuda a leer la sintaxis.

### 13.10.4. Resultado visual previsto

Ejemplo integrador posterior de cálculo y visualización.

La imagen se generará únicamente cuando exista el código correspondiente y se pueda reproducir el resultado.

### 13.10.5. Ideas importantes

- **NumPy** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **Matplotlib** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **pipeline** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **analysis** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- **visualization** forma parte del vocabulario que conviene saber reconocer y explicar en este contexto.
- Idea central: NumPy genera y transforma arrays; Matplotlib convierte esos resultados en representaciones visuales.

### 13.10.6. Errores comunes

| Error o mala interpretación | Por qué es un problema |
|---|---|
| Mezclar cálculo y GUI en una única función imposible de testear. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| Modificar datos solo para que la gráfica “se vea mejor”. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |
| No registrar parámetros usados para producir una figura. | Puede producir código incorrecto, poco claro o dependiente de supuestos que el lenguaje no garantiza. |

### 13.10.7. Ejercicio propuesto

Diseña dos funciones: una que calcule una señal y otra que reciba arrays y construya la figura.

> El objetivo del ejercicio es comprobar comprensión. El programa grande y sus recursos se crearán en una fase posterior.

### 13.10.8. Mini resumen

NumPy genera y transforma arrays; Matplotlib convierte esos resultados en representaciones visuales. Conviene poder explicar este concepto sin depender del ejemplo concreto y reconocer cuándo aparece en un proyecto real.

### 13.10.9. Conexiones con otros apartados

- [13.9. Guardar figuras y reproducibilidad visual](#13-9-guardar-figuras-y-reproducibilidad-visual): concepto anterior dentro del mismo bloque.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [Python-(9) →](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9))

La siguiente página continúa con **14. Modelo de ejecución avanzado, memoria y rendimiento**.

> **Siguiente lectura recomendada:** [14.1. Vida de objetos, referencias y recolección en CPython](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python-(9)#14-1-vida-de-objetos-referencias-y-recoleccion-en-cpython)

---

[⬆️ Volver al índice de esta página](#indice-python-8)  
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python)
