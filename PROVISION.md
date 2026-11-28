# Registro de provisión — Pruebas y Producción

## 1. Punto de partida de los playbooks

- **`provisionar.yml` (pruebas):** partió de la base del Taller S7 que ya estaba en este repositorio (creación del usuario `registro`, carpeta `/opt/registro`, copia de archivos, `registro.env` parcial, aviso en `.bashrc` y la visita de verificación comentada). Se completó con:
  - Lectura de `REGISTRO_CLAVE` desde el entorno (`lookup('ansible.builtin.env', 'REGISTRO_CLAVE')`) y validación con `ansible.builtin.assert`.
  - Archivo `/opt/registro/registro.env` con `REGISTRO_CLAVE`, `REGISTRO_PORT=5000`, `mode: '0600'` y `no_log: true`.
  - Instalación de `python3-venv` y `python3-packaging`, y creación del ambiente virtual `/opt/registro/venv` usando `/usr/bin/python3 -m venv` (Python 3.12).
  - Creación idempotente de `/opt/registro/registro.db` mediante `crear_db.py` (`creates`) y `runuser`.
  - Visita de verificación idempotente usando `register` + `when`.
- **`produccion.yml` (producción segmentada):** se creó a partir de `provisionar.yml` sin modificarlo, aislando usuario (`registro-prod`), carpeta (`/opt/registro-prod` en `0750`), base de datos (`0600`, sin datos de prueba), puerto (`REGISTRO_PORT=5001`) y secreto propio (`REGISTRO_CLAVE_PROD` validado para ser distinto de `REGISTRO_CLAVE`).

---

## 2. Verificación de idempotencia (salidas reales en Codespace)

### `provisionar.yml` — Pruebas (28-nov-2026)

- **1.ª corrida completa** *(tras ajustar el ambiente virtual; completó sobre una corrida parcial previa que había creado usuario, carpeta y archivos)*:
  ```text
  localhost                  : ok=16   changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
  ```
- **2.ª corrida (idempotencia):**
  ```text
  localhost                  : ok=15   changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
  ```
- **Romper algo a propósito:** se borró `/opt/registro/registro.env` a mano (`sudo rm -f /opt/registro/registro.env`) y se volvió a correr `ansible-playbook provisionar.yml`:
  ```text
  localhost                  : ok=15   changed=1    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
  ```
  Ansible detectó únicamente la ausencia de `registro.env`, lo recreó con permisos `0600` y dejó el resto en `ok` / `skipped`.

### `produccion.yml` — Producción segmentada (28-nov-2026)

- **1.ª corrida:**
  ```text
  localhost                  : ok=13   changed=10   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
  ```
- **2.ª corrida (idempotencia):**
  ```text
  localhost                  : ok=13   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
  ```

---

## 3. Cómo se resolvió la visita de verificación de forma idempotente

- **Qué pasaba antes:** la tarea suelta con `ansible.builtin.command` ejecutaba `INSERT INTO visitas ...` en cada corrida, salía siempre `changed` y acumulaba visitas duplicadas en la base de datos.
- **Por qué pasaba:** Ansible no sabe por sí solo qué efecto interno tiene una consulta SQL dentro de un `command`; si no se le indica una condición o estado previo, vuelve a ejecutar el comando cada vez.
- **Cómo quedó resuelto:**
  1. Primero se consulta con `sqlite3` cuántas filas tienen `'Prueba de aprovisionamiento'`, marcando `changed_when: false` (solo lectura) y guardando la salida en `register: visitas_verificacion`.
  2. La tarea de `INSERT` solo se ejecuta `when: (visitas_verificacion.stdout | trim | int) == 0`.
  - Así, en la 1.ª corrida inserta la visita (`changed`) y en la 2.ª corrida queda en `skipping`, logrando `changed=0` en el `PLAY RECAP`.

---

## 4. Tabla de alcance (qué dan por hecho los playbooks)

| Aspecto | Suposición del playbook | Qué pasa si no se cumple |
|---|---|---|
| Sistema operativo | Ubuntu 24.04 / Debian con gestor de paquetes `apt` | Falla el módulo `ansible.builtin.apt` |
| Python del sistema | `/usr/bin/python3` (Python 3.12) disponible para `venv` | Falla la creación del ambiente virtual y `python3-packaging` |
| Privilegios | Usuario con `sudo` sin contraseña hacia `root` (`become: true`) y `runuser` disponible | Falla al instalar paquetes, crear usuarios o escribir en `/opt` |
| Controlador Ansible | `ansible-core==2.21.6` instalado (`requirements-infra.txt`) y en el `PATH` | El comando `ansible-playbook` no se encuentra o cambia comportamiento |
| Secretos en el entorno | `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` exportados (distintos entre sí) | El `assert` inicial detiene el playbook antes de modificar nada |
| Conectividad | Acceso a internet desde el servidor para `apt` y `pip` | Falla la descarga de `sqlite3`, `python3-venv` o paquetes de `requirements.txt` |
| Archivos fuente | `app.py`, `crear_db.py` y `requirements.txt` en la misma carpeta del playbook | Falla la tarea `ansible.builtin.copy` |

---

## 5. Tratamiento de datos sensibles

- **Lectura desde el entorno:** ni `REGISTRO_CLAVE` ni `REGISTRO_CLAVE_PROD` se escriben en el repositorio. Se configuran como secretos de **GitHub Codespaces** y los playbooks los leen en tiempo de ejecución con `lookup('ansible.builtin.env', ...)`.
- **Validaciones con `assert`:** `provisionar.yml` se detiene si falta `REGISTRO_CLAVE`; `produccion.yml` se detiene si falta `REGISTRO_CLAVE_PROD` o si es igual a `REGISTRO_CLAVE`.
- **Protección en el servidor y en logs:**
  - Ambos `registro.env` tienen dueño exclusivo (`registro` o `registro-prod`) y permisos `0600` (un usuario normal recibe `Permission denied`).
  - `/opt/registro-prod` tiene permisos `0750` y `/opt/registro-prod/registro.db` tiene `0600`.
  - Las tareas que escriben `registro.env` llevan `no_log: true` para que Ansible nunca muestre la clave en pantalla ni en registros.
  - Se corrigió `inspeccionar.sh` para reemplazar `cat /opt/registro/registro.env` por `ls -l /opt/registro/registro.env`, evitando exponer el contenido del archivo.
- **Revisión del repositorio e historial:** se verificó que ni `HEAD` ni el historial de commits contienen claves reales (únicamente ejemplos como `tu_clave` y referencias `{{ ... }}`), por lo que no fue necesario rotar secretos filtrados en Git. *(Se re-verifica con `git grep -n "REGISTRO_CLAVE=" HEAD` antes de la entrega final).*

---

## 6. Uso de IA

### Qué se pidió a la IA (por archivo)
- **`inspeccionar.sh`:** reemplazar la lectura directa (`cat` y `wc -l`) de `registro.env` por una verificación segura de permisos (`ls -l`) que no exponga la clave.
- **`provisionar.yml`:** completar el playbook de pruebas con `lookup` + `assert` para `REGISTRO_CLAVE`, `registro.env` en `0600` con `no_log: true`, creación del ambiente virtual, base de datos idempotente y visita de verificación con `register` + `when`.
- **`produccion.yml`:** crear el playbook segmentado para producción (`registro-prod`, `/opt/registro-prod` en `0750`, `registro.env` y `registro.db` en `0600`, `REGISTRO_CLAVE_PROD` distinta de `REGISTRO_CLAVE`, y sin datos de prueba).
- **`app.py`:** leer `REGISTRO_PORT` del entorno (con valor por defecto `5000`) para correr pruebas (`5000`) y producción (`5001`) al mismo tiempo sin romper la Fase 2.
- **`VERIFICACION_AMBIENTES.md`, `PROVISION.md` y `README.md`:** estructurar la documentación y redactar las guías a partir de las salidas reales obtenidas en el Codespace.

### Qué revisé, cambié o decidí yo
- Trabajé paso a paso aprobando cada cambio antes de aplicarlo y sin entregar nunca claves reales en el chat ni en archivos.
- Al probar en el Codespace aparecieron dos fallos reales que ajustamos sobre la marcha:
  1. `become_user: registro` falló con `sudo: a password is required`, por lo que se cambió a `runuser -u registro -- ...` (y `runuser -u registro-prod -- ...`).
  2. El Codespace tenía Python 3.14 como predeterminado sin la librería `packaging`, por lo que se agregó `python3-packaging` vía `apt` y se fijó `ansible_python_interpreter: /usr/bin/python3` (Python 3.12).
- Decidí aceptar la diferencia de permisos entre pruebas (`0755`/`0644`) y producción (`0750`/`0600`) y mantener ambos ambientes en un mismo servidor segmentado para el caso de una tienda pequeña.
- Revisé cada cambio propuesto por la IA antes de aceptarlo y no dejé que editara archivos sin explicarme primero qué iba a hacer y por qué. Nunca compartí mis claves reales en el chat ni en ningún archivo.

### Qué verifiqué yo directamente en el Codespace
- Que `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` estaban cargadas como secretos de Codespaces (`CLAVE=definida PROD=definida`) e instalé `ansible-core==2.21.6` con `requirements-infra.txt`.
- Corridas 1 y 2 de `provisionar.yml` (`changed=0`, `skipped=1`), falla controlada con `env -u REGISTRO_CLAVE`, `Permission denied` en `cat /opt/registro/registro.env`, salida segura de `inspeccionar.sh`, y recuperación tras borrar `registro.env` (`changed=1`).
- Corridas 1 y 2 de `produccion.yml` (`changed=0`), rechazo cuando `REGISTRO_CLAVE_PROD="$REGISTRO_CLAVE"`, y base inicial en `0` visitas.
- Ejecución simultánea de la app en puerto `5000` (pruebas, con hora de Colombia) y puerto `5001` (producción, vacía y separada).
- Experimentos de aislamiento antes y después de segmentar, pruebas de equivalencia con `diff` (`pip freeze`, `Python 3.12.3`, `.schema`, `TZ=America/Bogota`) y comparación de permisos con `ls -ld`.
- Corrí `git grep -n "REGISTRO_CLAVE=" HEAD` en el Codespace y solo aparecieron ejemplos (`tu_clave`) y plantillas Jinja2 (`{{ registro_clave }}` y `{{ registro_clave_prod }}`), sin ninguna clave real. La prueba final del README en un Codespace limpio queda pendiente para que un compañero la haga antes de la entrega.
