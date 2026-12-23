# 🐧 Linux — Arranque, almacenamiento y seguridad

> **Referencia:** Ubuntu 24.04 LTS. Los conceptos generales se distinguen de los procedimientos específicos de Ubuntu. La edición actual desarrolla teoría; las prácticas, scripts y vídeos están planificados.

⬅️ [Bash y automatización](Linux-Bash) · ➡️ [Trabajo Final](Linux-Trabajo-Final)

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Bloque | Arranque, almacenamiento y seguridad |
| Antes de leer | [Bash y automatización](Linux-Bash) |
| Al terminar | Ubicar fallos de arranque y almacenamiento, diseñar restauraciones y revisar la exposición de servicios. |

## 🧭 Antes de leer

Relaciona estado de servicios, permisos, red y Bash antes de planear cambios del sistema.

## 📑 Índice de esta hoja

- [9. Arranque, almacenamiento y mantenimiento](#apartado-9)

  - [9.1. Arranque y recuperación inicial](#subapartado-9-1)

  - [9.2. Dispositivo, sistema de archivos y montaje](#subapartado-9-2)

  - [9.3. Copias, restauración y actualizaciones](#subapartado-9-3)

- [10. Seguridad y operación cotidiana](#apartado-10)

  - [10.1. Mínimos privilegios y mantenimiento](#subapartado-10-1)

  - [10.2. Servicios expuestos y firewall](#subapartado-10-2)

  - [10.3. Cambios y recuperación](#subapartado-10-3)

<a id="apartado-9"></a>

## 9. Arranque, almacenamiento y mantenimiento

¿Qué capas intervienen al arrancar y cómo se protege el estado del sistema? Este apartado reúne **Arranque y recuperación inicial**, **Dispositivo, sistema de archivos y montaje** y **Copias, restauración y actualizaciones**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Firmware y kernel"] --> B["systemd"]
    C["Dispositivo"] --> D["Sistema de archivos"] --> E["Montaje"]
    E --> F["Copia y restauración"]
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-9-1" "Ir al subapartado 9.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-9-1" "Ir al subapartado 9.1"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-9-2" "Ir al subapartado 9.2"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-9-2" "Ir al subapartado 9.2"
    click E "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-9-2" "Ir al subapartado 9.2"
    click F "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-9-3" "Ir al subapartado 9.3"
```

<a id="subapartado-9-1"></a>

### 9.1. Arranque y recuperación inicial

El firmware inicia el proceso de arranque; después se carga el kernel y el sistema de inicio prepara servicios. En Ubuntu 24.04, `systemd` es el gestor de inicio habitual. Para investigar un arranque lento o fallido, primero se reúnen datos de la sesión actual antes de cambiar unidades.

#### 9.1.1. Etapas del arranque

El proceso incluye firmware, gestor de arranque, kernel y servicios de usuario, aunque sus detalles cambian entre equipos. Un problema de arranque puede ocurrir antes o después de que `systemd` esté disponible. Distinguir la etapa evita aplicar soluciones de servicios a un fallo del cargador o del sistema de archivos.

#### 9.1.2. Ubicar el fallo

`systemd-analyze` resume tiempos; una unidad fallida necesita su propio estado y registros para conocer la causa. En un contenedor sin `systemd` estas órdenes pueden no funcionar.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** observar tiempos y unidades fallidas en una máquina virtual sin modificar el arranque real. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Desactivar una unidad fallida sin averiguar si otra depende de ella | Consulta dependencias, estado y registros antes de desactivar la unidad. |

#### 💡 Resumen

Documenta el fallo, identifica la unidad y cambia una cosa cada vez.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [servicios y journal](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#apartado-7) | El estado y el journal ayudan a ubicar fallos tras iniciar systemd. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de `systemd-analyze`](https://www.freedesktop.org/software/systemd/man/255/systemd-analyze.html) | Observación de tiempos de arranque. |
| [manual de `systemctl`](https://www.freedesktop.org/software/systemd/man/255/systemctl.html) | Estado y dependencias de unidades. |

<a id="subapartado-9-2"></a>

### 9.2. Dispositivo, sistema de archivos y montaje

Un disco puede contener particiones; sobre una partición u otro volumen puede haber un sistema de archivos, que se incorpora al árbol de rutas mediante un punto de montaje. `lsblk` muestra dispositivos de bloques; `findmnt` muestra montajes; `df` informa del espacio disponible en sistemas montados y `du` estima el uso de una ruta. Son vistas distintas.

<a id="subsubapartado-9-2-1"></a>

#### 9.2.1. Capas de almacenamiento

Un punto de montaje es una ruta existente cuyo contenido visible pasa a representar otro sistema de archivos mientras el volumen esté montado. `/etc/fstab` puede definir montajes persistentes, pero un error allí puede afectar al arranque. Primero se inspecciona el identificador del volumen y se prueba el montaje de forma reversible.

| Capa | Pregunta |
|---|---|
| Dispositivo o volumen | ¿Dónde están los bloques? |
| Sistema de archivos | ¿Cómo se organizan archivos y metadatos? |
| Punto de montaje | ¿En qué ruta aparece ese sistema de archivos? |

<a id="subsubapartado-9-2-2"></a>

#### 9.2.2. Medir y montar con criterio

Los ejemplos futuros de particionado o formateo deberán realizarse únicamente en un disco virtual desechable.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** comparar dispositivo, sistema de archivos y montaje en un volumen virtual desechable. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Comparar directamente `du` y `df` sin considerar archivos borrados aún abiertos, reservas y metadatos | Identifica qué mide cada herramienta y considera archivos abiertos y metadatos. |

#### 💡 Resumen

Identifica primero el dispositivo y el montaje, luego mide el espacio desde la vista adecuada.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [árbol de archivos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#apartado-2) | Un montaje cambia qué sistema de archivos aparece en una ruta. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de GNU Coreutils](https://www.gnu.org/software/coreutils/manual/coreutils.html) | Mediciones de espacio en sistemas de archivos. |
| [manual de `findmnt`](https://man7.org/linux/man-pages/man8/findmnt.8.html) | Consulta de montajes con `findmnt`. |

<a id="subapartado-9-3"></a>

### 9.3. Copias, restauración y actualizaciones

Una copia útil tiene alcance definido, destino separado y una prueba de restauración. `tar` crea un archivo; `sha256sum` detecta cambios posteriores en sus bytes, pero un checksum por sí solo no demuestra que los archivos puedan restaurarse. En el futuro se practicará con datos desechables.

#### 9.3.1. Diseño de una copia

La política de copias debe considerar frecuencia, retención, destino y tiempo aceptable para recuperar. Una copia en el mismo equipo puede ayudar ante un borrado accidental, pero no ante la pérdida del dispositivo. Las actualizaciones se planifican según el impacto del reinicio y el servicio que puedan interrumpir.

#### 9.3.2. Restauración y actualizaciones

Las actualizaciones de Ubuntu se consultan con `apt update` y `apt list --upgradable`; aplicar `apt upgrade` modifica paquetes y puede requerir reiniciar servicios. Lee antes la lista de cambios en un equipo importante.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** crear y restaurar una copia de archivos de prueba y comparar el resultado con el origen. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Mantener la copia en el mismo disco y considerarla protección frente a un fallo físico | Guarda una copia separada del origen y ensaya su restauración. |

#### 💡 Resumen

Separa origen y destino y comprueba una restauración real.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [APT](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#apartado-4) | APT gestiona las actualizaciones de paquetes en Ubuntu. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, copias con scripts](https://ubuntu.com/server/docs/reference/backups/) | Planificación y restauración de copias. |
| [Ubuntu, paquetes](https://ubuntu.com/server/docs/how-to/software/package-management/) | Consulta y aplicación de actualizaciones APT. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** capas de arranque y de dispositivo a montaje para ubicar un fallo.
>
> **TODO — Vídeo:** restauración de un archivo de prueba desde una copia y comparación con el original.

---

<a id="apartado-10"></a>

## 10. Seguridad y operación cotidiana

¿Cómo reducir la exposición y mantener cambios reversibles? Este apartado reúne **Mínimos privilegios y mantenimiento**, **Servicios expuestos y firewall** y **Cambios y recuperación**.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Cuenta y privilegios"] --> B["Servicio y dirección"] --> C["Firewall"]
    D["Estado inicial"] --> E["Cambio único"] --> F["Comprobación o reversión"]
    click A "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-10-1" "Ir al subapartado 10.1"
    click B "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-10-2" "Ir al subapartado 10.2"
    click C "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-10-2" "Ir al subapartado 10.2"
    click D "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-10-3" "Ir al subapartado 10.3"
    click E "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-10-3" "Ir al subapartado 10.3"
    click F "https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#subapartado-10-3" "Ir al subapartado 10.3"
```

<a id="subapartado-10-1"></a>

### 10.1. Mínimos privilegios y mantenimiento

Ejecuta tareas ordinarias con una cuenta normal y reserva `sudo` para cambios que lo necesiten. Revisa permisos de archivos, grupos y servicios activos antes de ampliar el acceso. Mantener paquetes al día también forma parte del mantenimiento; Ubuntu puede incorporar correcciones de seguridad a versiones de paquete que conservan su número de versión principal.

#### 10.1.1. Privilegios y acceso

Reducir privilegios limita el daño de errores y de procesos comprometidos. La revisión periódica incluye cuentas que aún necesitan acceso, permisos de datos, paquetes pendientes y servicios que ya no se usan. Cualquier cambio debe tener un motivo y una forma de comprobar su efecto.

#### 10.1.2. Actualizaciones y revisión

La lista de paquetes actualizables depende de un índice local reciente.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** inspeccionar cuentas, permisos y paquetes pendientes sin aplicar cambios automáticos. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Juzgar la seguridad solo por la versión principal de un programa, sin revisar la revisión del paquete distribuido por Ubuntu | Consulta la revisión del paquete y los avisos de seguridad de Ubuntu. |

#### 💡 Resumen

Limita permisos y examina el estado real del sistema.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [usuarios y permisos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#apartado-4) | Las cuentas y permisos concretan los mínimos privilegios. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, usuarios](https://ubuntu.com/server/docs/security-users/) | Mínimos privilegios en cuentas de Ubuntu. |
| [Ubuntu, gestión de paquetes](https://ubuntu.com/server/docs/how-to/software/package-management/) | Gestión de paquetes actualizables. |
| [Ubuntu, versiones y parches](https://documentation.ubuntu.com/security/security-features/network/version-banners/) | Parches de seguridad y versiones visibles. |

<a id="subapartado-10-2"></a>

### 10.2. Servicios expuestos y firewall

Un servicio puede escuchar solo en la interfaz local o en una dirección accesible desde la red. En Ubuntu, `ufw` ofrece una interfaz sencilla para reglas de firewall; su estado inicial puede ser inactivo. Activarlo en una sesión SSH sin permitir antes ese acceso puede cortar la conexión. Primero se inspeccionan los servicios y reglas existentes.

#### 10.2.1. Superficie de exposición

Un firewall filtra tráfico según reglas, pero no corrige vulnerabilidades del servicio ni sustituye una autenticación adecuada. La exposición se evalúa combinando dirección de escucha, red, reglas y comprobación desde otro host. En IPv6 también deben revisarse las reglas pertinentes si la máquina tiene conectividad IPv6.

| Elemento | Comprobación |
|---|---|
| Servicio | ¿Sigue siendo necesario y está actualizado? |
| Dirección de escucha | ¿Acepta solo conexiones locales o también de red? |
| Firewall | ¿Qué tráfico se permite realmente? |
| Cliente externo | ¿Se observa el efecto esperado desde otra máquina? |

#### 10.2.2. Reglas y prueba externa

En una máquina virtual, planifica una regla y comprueba su efecto con un segundo equipo de prueba. La documentación oficial describe `ufw --dry-run` para ver reglas sin aplicarlas.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** inspeccionar un servicio de prueba y comprobar desde otra máquina el efecto de una regla reversible. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Creer que cerrar un puerto en el firewall detiene el proceso que escucha, o que un servicio escuchando siempre es accesible desde fuera | Comprueba proceso, dirección de escucha, reglas y acceso desde otro host. |

#### 💡 Resumen

Revisa servicio, dirección, firewall y prueba externa.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [red y puertos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Red-y-Servicios#apartado-6) | Dirección y puerto determinan dónde escucha el servicio. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [Ubuntu, firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/index.html) | Reglas de firewall con UFW. |
| [Ubuntu, puertos abiertos](https://documentation.ubuntu.com/security/security-features/network/open-ports/) | Identificación de servicios y puertos expuestos. |

<a id="subapartado-10-3"></a>

### 10.3. Cambios y recuperación

Para operar con criterio, registra estado inicial, hipótesis, cambio, prueba y forma de volver atrás. Si un servicio falla, consulta `systemctl status` y `journalctl -u`; si una conexión falla, separa DNS, ruta, puerto y autenticación. Si falta espacio, compara `df`, `du` y archivos abiertos antes de borrar datos.

#### 10.3.1. Registrar el estado

Un procedimiento repetible empieza por medir el estado inicial y formular una hipótesis comprobable. Después se aplica un solo cambio y se vuelve a medir. Si el resultado empeora o no responde a la hipótesis, se revierte antes de probar otra intervención.

#### 10.3.2. Cambiar, medir y revertir

Una nota breve de incidente puede contener: hora, síntoma, comandos de inspección, observaciones, cambio aplicado y resultado.

#### 🧪 Ejemplo integrado pendiente

> [!NOTE]
> **TODO — Práctica con comandos:** documentar un incidente simulado con síntoma, hipótesis, cambio y prueba de recuperación. Se incluirán la salida esperada, un caso de error y una comprobación del resultado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Modificar simultáneamente permisos, firewall y configuración del servicio; después no se sabe qué resolvió el fallo | Aplica un cambio por vez y compara el resultado con el estado anterior. |

#### 💡 Resumen

Cada cambio necesita una prueba observable y un plan de recuperación.

#### 🔗 Contenido relacionado

| Contenido | Relación con este subapartado |
|---|---|
| [diagnóstico del sistema](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#apartado-5) | Usa síntomas, medidas e hipótesis antes de cambiar el sistema. |

#### 📚 Fuentes

| Fuente utilizada | Qué respalda |
|---|---|
| [manual de `journalctl`](https://www.freedesktop.org/software/systemd/man/255/journalctl.html) | Registros útiles para investigar cambios. |
| [Ubuntu, firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/index.html) | Verificación de reglas de firewall. |

### 🛠️ Recursos previstos para el apartado

> [!NOTE]
> **TODO — Diagrama:** superficie de exposición desde cuenta y servicio hasta puerto y firewall.
>
> **TODO — Vídeo:** revisión de un servicio de prueba antes y después de un cambio reversible.

---

## 🧭 Navegación

- ⬅️ [Bash y automatización](Linux-Bash)
- ➡️ [Trabajo Final](Linux-Trabajo-Final)
- 🐧 [Volver al índice maestro de Linux](Linux#indice-maestro)
- 🏠 [Inicio de la wiki de Programación](Home)
