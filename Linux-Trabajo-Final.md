# 🐧 Linux — Trabajo Final

> **Referencia:** Ubuntu 24.04 LTS. Los conceptos generales se distinguen de los procedimientos específicos de Ubuntu. La edición actual desarrolla teoría; las prácticas, scripts y vídeos están planificados.

⬅️ [Arranque, almacenamiento y seguridad](Linux-Administracion)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Bloque | Trabajo Final |
| Antes de leer | [Arranque, almacenamiento y seguridad](Linux-Administracion) |
| Al terminar | Definir un laboratorio reproducible con servicio, datos, copia y diagnóstico recuperable. |

## 🧭 Antes de leer

Este cierre integra los diez apartados anteriores. Su guía práctica y sus scripts están pendientes; aquí quedan definidos el resultado y la evidencia exigida.

## 📑 Índice de esta hoja

- [11. Trabajo Final](#apartado-11)

  - [11.1. Entorno y límites](#subapartado-11-1)

  - [11.2. Observación y automatización](#subapartado-11-2)

  - [11.3. Fallo controlado y recuperación](#subapartado-11-3)

## 🎯 Objetivo y entregable previstos

El Trabajo Final preparará un entorno aislado de Ubuntu 24.04 con cuentas, datos y un servicio local de prueba. El entregable será una ficha de configuración, una copia restaurable, una comprobación periódica y un informe de diagnóstico de un fallo reversible. Su implementación y validación quedan para la fase práctica.

**Conceptos integrados:** rutas, permisos, paquetes, procesos, red, servicios, registros, Bash, almacenamiento y seguridad. La elección de un servicio de prueba se concretará al preparar el laboratorio.

<a id="apartado-11"></a>

## 11. Trabajo Final

¿Cómo integrar el recorrido en un entorno de práctica que se pueda comprobar y recuperar? Este apartado reúne **Entorno y límites**, **Observación y automatización** y **Fallo controlado y recuperación**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Entorno aislado"] --> B["Servicio y datos"] --> C["Observación"] --> D["Copia"] --> E["Fallo reversible"] --> F["Recuperación"]
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final#subapartado-11-1" "Ir al subapartado 11.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final#subapartado-11-2" "Ir al subapartado 11.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final#subapartado-11-2" "Ir al subapartado 11.2"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final#subapartado-11-2" "Ir al subapartado 11.2"
    click E "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final#subapartado-11-3" "Ir al subapartado 11.3"
    click F "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final#subapartado-11-3" "Ir al subapartado 11.3"
```

<a id="subapartado-11-1"></a>

### 11.1. Entorno y límites

Se usará una máquina virtual o un equipo de prueba y un directorio de datos desechables. Antes de modificar cuentas, servicios o reglas de red se registrará el estado inicial. El ejercicio distinguirá operaciones de usuario normal de las que precisan privilegios administrativos. No requerirá C++, Python ni Git/GitHub.

#### 11.1.1. Límites del laboratorio

El laboratorio debe limitar las modificaciones a una máquina o volumen de prueba. Anota antes de empezar qué datos se pueden borrar, qué usuario ejecutará cada acción y cómo retirar el servicio al terminar. Una cuenta con privilegios administrativos solo se usará para operaciones que lo requieran.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** preparar una máquina virtual y registrar las cuentas, rutas y servicios que pertenecerán al ejercicio. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Comenzar con cambios globales sin poder identificar qué datos y servicios pertenecen al ejercicio | Delimita el laboratorio y registra los cambios para poder retirarlos. |

#### 💡 Resumen

Define alcance, permisos y forma de restaurar el estado inicial.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [usuarios y permisos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#apartado-4) | Define identidades y accesos del laboratorio. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, usuarios](https://ubuntu.com/server/docs/security-users/) | Cuentas y privilegios del laboratorio. |
| [Ubuntu, introducción a la terminal](https://ubuntu.com/server/docs/tutorial/welcome-to-the-terminal/) | Trabajo en terminal y rutas de prueba. |

<a id="subapartado-11-2"></a>

### 11.2. Observación y automatización

El resultado esperado incluirá una comprobación del estado del servicio, un registro comprensible y una copia de los datos del ejercicio. La automatización deberá validar entradas, distinguir éxito y fallo, limpiar temporales y usar rutas que no dependan del directorio actual. Una programación periódica solo se añadirá después de verificar la ejecución manual.

#### 11.2.1. Servicio observable

La comprobación del servicio tendrá una evidencia observable: estado, registro y respuesta local. La copia tendrá un destino definido, un resultado con fecha y una prueba de restauración. Solo entonces se decidirá la frecuencia de una ejecución programada.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** comprobar un servicio local y automatizar una copia con estado y registros verificables. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Considerar suficiente que el script termine sin mensaje de error; también se comprobará el archivo producido y su restauración | Verifica el archivo producido, sus datos y una restauración de prueba. |

#### 💡 Resumen

Automatizar implica verificar resultados, no solo lanzar comandos.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [Bash y automatización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#apartado-8) | Bash organiza la comprobación. |
| [copias y mantenimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-9) | La restauración valida la copia. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de Bash](https://www.gnu.org/software/bash/manual/bash.html) | Automatización y estados de salida de Bash. |
| [Ubuntu, copias con scripts](https://ubuntu.com/server/docs/reference/backups/) | Diseño y restauración de copias. |

<a id="subapartado-11-3"></a>

### 11.3. Fallo controlado y recuperación

Se introducirá un fallo reversible en el servicio o sus datos dentro del entorno aislado. El lector documentará síntoma, hipótesis, herramientas de observación, cambio aplicado y comprobación final. El criterio de cierre será poder explicar qué evidencia llevó a la corrección y demostrar que el entorno volvió a funcionar.

#### 11.3.1. Fallo reversible

El fallo elegido debe poder reproducirse y deshacerse dentro del laboratorio. El informe conservará síntoma, hora, hipótesis, pruebas y cambio realizado. La recuperación se demostrará con el estado del servicio y la comparación de los datos restaurados.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** introducir un fallo controlado, reunir pruebas y demostrar la restauración de servicio y datos. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Corregir un síntoma por ensayo y error sin guardar el estado anterior | Registra estado, hipótesis y pruebas antes de corregir y volver a comprobar. |

#### 💡 Resumen

La recuperación forma parte del trabajo, igual que su configuración inicial.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [procesos y diagnóstico](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#apartado-5) | Investiga el proceso y sus registros. |
| [seguridad y operación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#apartado-10) | Documenta el cambio y su reversión. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de `systemctl`](https://www.freedesktop.org/software/systemd/man/255/systemctl.html) | Estado del servicio de prueba. |
| [manual de `journalctl`](https://www.freedesktop.org/software/systemd/man/255/journalctl.html) | Registros que documentan el fallo y la recuperación. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** mapa del laboratorio con servicio, datos, copia y puntos de diagnóstico.
>
> **TODO — Vídeo:** ciclo completo de preparación, fallo, diagnóstico y recuperación.

---

## ✅ Criterios de revisión del futuro trabajo

| Evidencia esperada | Qué deberá demostrar |
|---|---|
| Inventario del laboratorio | Qué cuentas, archivos, servicios y reglas pertenecen al ejercicio |
| Copia y restauración | Que los datos recuperados coinciden con los de prueba |
| Automatización | Que informa de éxito y fallo y deja registros útiles |
| Diagnóstico | Que la corrección procede de una hipótesis y una comprobación |
| Reversión | Que el entorno vuelve al estado acordado |

> [!NOTE]
> **TODO — Código y práctica:** crear los scripts de preparación, comprobación y copia; ejecutar las pruebas de éxito y error en Ubuntu 24.04 y documentar los resultados.

## 🧭 Navegación

- ⬅️ [Arranque, almacenamiento y seguridad](Linux-Administracion)
- 🐧 [Volver al índice maestro de Linux](Linux#indice-maestro)
- 🏠 [Inicio de la wiki de Programación](Home)
