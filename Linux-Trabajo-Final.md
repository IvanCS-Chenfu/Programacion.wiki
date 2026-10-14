# Linux — Trabajo Final

> Anterior: [mantenimiento y seguridad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion)

## Índice de esta página

1. [Trabajo Final](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Trabajo-Final#11-trabajo-final)

<a name="11-trabajo-final"></a>

## 11. Trabajo Final

Este trabajo reunirá terminal, archivos, permisos, procesos, red, servicios, Bash, copias y diagnóstico en un entorno de práctica de Ubuntu 24.04. El objetivo será preparar y mantener un pequeño servicio local con datos propios, observar su estado y resolver un fallo controlado. La implementación concreta, los ejemplos y la demostración se harán en el futuro.

### 11.1. Entorno y límites

Se usará una máquina virtual o un equipo de prueba y un directorio de datos desechables. Antes de modificar cuentas, servicios o reglas de red se registrará el estado inicial. El ejercicio distinguirá operaciones de usuario normal de las que precisan privilegios administrativos. No requerirá C++, Python ni Git/GitHub.

> **Ejemplo previsto:** se hará en el futuro.

**Error frecuente:** comenzar con cambios globales sin poder identificar qué datos y servicios pertenecen al ejercicio. **En resumen:** define alcance, permisos y forma de restaurar el estado inicial. **Relacionado:** [usuarios y permisos](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#4-usuarios-permisos-y-software). [Fuentes: Ubuntu, usuarios](https://ubuntu.com/server/docs/security-users/), [Ubuntu, introducción a la terminal](https://ubuntu.com/server/docs/tutorial/welcome-to-the-terminal/).

### 11.2. Observación y automatización

El resultado esperado incluirá una comprobación del estado del servicio, un registro comprensible y una copia de los datos del ejercicio. La automatización deberá validar entradas, distinguir éxito y fallo, limpiar temporales y usar rutas que no dependan del directorio actual. Una programación periódica solo se añadirá después de verificar la ejecución manual.

> **Ejemplo previsto:** se hará en el futuro.

**Error frecuente:** considerar suficiente que el script termine sin mensaje de error; también se comprobará el archivo producido y su restauración. **En resumen:** automatizar implica verificar resultados, no solo lanzar comandos. **Relacionado:** [Bash y automatización](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Bash#8-bash-y-automatizacion), [copias y mantenimiento](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#9-arranque-almacenamiento-y-mantenimiento). [Fuentes: manual de Bash](https://www.gnu.org/software/bash/manual/bash.html), [Ubuntu, copias con scripts](https://ubuntu.com/server/docs/reference/backups/).

### 11.3. Fallo controlado y recuperación

Se introducirá un fallo reversible en el servicio o sus datos dentro del entorno aislado. El lector documentará síntoma, hipótesis, herramientas de observación, cambio aplicado y comprobación final. El criterio de cierre será poder explicar qué evidencia llevó a la corrección y demostrar que el entorno volvió a funcionar.

> **Ejemplo previsto:** se hará en el futuro.

**Error frecuente:** corregir un síntoma por ensayo y error sin guardar el estado anterior. **En resumen:** la recuperación forma parte del trabajo, igual que su configuración inicial. **Relacionado:** [procesos y diagnóstico](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Sistema#5-procesos-y-diagnostico-del-sistema), [seguridad y operación](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion#10-seguridad-y-operacion-cotidiana). [Fuentes: manual de `systemctl`](https://www.freedesktop.org/software/systemd/man/255/systemctl.html), [manual de `journalctl`](https://www.freedesktop.org/software/systemd/man/255/journalctl.html).

## Criterios de revisión previstos

- El entorno de práctica se puede identificar y restaurar.
- Los permisos y servicios tienen una justificación.
- La automatización produce un resultado verificable y comunica sus fallos.
- La copia se restaura con los datos esperados.
- El diagnóstico explica el síntoma y la evidencia de su solución.

La realización y validación de estos criterios se hará en el futuro, cuando se desarrollen los ejemplos y recursos prácticos.

## Navegación

- Anterior: [mantenimiento y seguridad](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux-Administracion)
- Volver al [índice general de Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux#indice-del-tema)
