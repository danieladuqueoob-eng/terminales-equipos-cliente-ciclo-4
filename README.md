# Registro de Visitas

Aplicación web sencilla para registrar visitantes. Guarda un nombre y la fecha
y hora en que se registró, y muestra la lista.

## Equipo de desarrollo (Fase 2)

**Sistema:** Linux (probado en GitHub Codespaces) · **Python:** 3.12

`instalar.sh` revisa las dos condiciones antes de empezar y se detiene si el
equipo no es el esperado.

```
bash instalar.sh
bash verificar.sh
export REGISTRO_CLAVE=tu_clave
bash arrancar.sh
```

Después abrir la pestaña **Ports** del Codespace (puerto 5000).

- `instalar.sh`: ambiente virtual `.venv`, dependencias de `requirements.txt`
  (versiones fijadas) y base de datos.
- `verificar.sh`: compara lo instalado contra `requirements.txt` y revisa la
  base. No arregla nada.
- `arrancar.sh`: exige `REGISTRO_CLAVE` en el entorno y fija la zona horaria
  `America/Bogota` antes de arrancar.

---

## Cómo reconstruir los dos ambientes desde cero (Pruebas y Producción)

Esta guía permite levantar **pruebas** (puerto `5000`) y **producción segmentada** (puerto `5001`) en el mismo servidor desde cero en un **GitHub Codespace** limpio (Ubuntu 24.04 con `apt`, `/usr/bin/python3` 3.12, `sudo` hacia `root` y acceso a internet).

### 1. Definir tus propias claves (sin guardarlas en archivos)

Cada ambiente usa su propia clave secreta y **deben ser distintas entre sí**:
- `REGISTRO_CLAVE`: para el ambiente de **pruebas**.
- `REGISTRO_CLAVE_PROD`: para el ambiente de **producción**.

Elige **una** de estas dos opciones:

- **Opción A — Secretos de GitHub Codespaces (recomendada):**
  1. En tu repositorio de GitHub ve a **Settings → Secrets and variables → Codespaces**.
  2. Crea `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` con valores propios y distintos.
  3. Abre un **Codespace nuevo** (o reconstruye el actual) para que cargue las variables.

- **Opción B — Definirlas en la terminal actual sin dejar rastro en el historial (`read -s`):**
  ```bash
  read -rsp "Clave de pruebas: " REGISTRO_CLAVE; echo
  read -rsp "Clave de produccion (distinta): " REGISTRO_CLAVE_PROD; echo
  export REGISTRO_CLAVE REGISTRO_CLAVE_PROD
  ```

Verifica que ambas quedaron cargadas (no muestra los valores):

```bash
echo "CLAVE=${REGISTRO_CLAVE:+definida} PROD=${REGISTRO_CLAVE_PROD:+definida}"
```

Debes ver `CLAVE=definida PROD=definida`.

---

### 2. Instalar Ansible con versión fijada

En la raíz del repositorio:

```bash
pip install -r requirements-infra.txt
export PATH="$HOME/.local/bin:$PATH"
ansible-playbook --version
```

Debes ver `ansible-playbook [core 2.21.6]`. *(Si abres una nueva terminal en el mismo Codespace y no encuentra `ansible-playbook`, vuelve a correr `export PATH="$HOME/.local/bin:$PATH"`).*

---

### 3. Montar el ambiente de pruebas (`provisionar.yml`)

Corre el playbook dos veces seguidas para construir el ambiente y verificar idempotencia:

```bash
ansible-playbook provisionar.yml
ansible-playbook provisionar.yml
```

Qué crea: usuario `registro`, carpeta `/opt/registro`, ambiente virtual `/opt/registro/venv` (Python 3.12 + `requirements.txt`), `/opt/registro/registro.env` (`mode 0600`, `TZ=America/Bogota`, `REGISTRO_PORT=5000`), y `/opt/registro/registro.db` con una única visita de verificación.

- **Resultado esperado en la 2.ª corrida:** **`changed=0`**, **`failed=0`** y la tarea de insertar la visita de verificación en **`skipping`** (`skipped=1`).
- **Inspección segura (sin exponer la clave):**
  ```bash
  bash inspeccionar.sh
  ```

---

### 4. Montar el ambiente de producción segmentado (`produccion.yml`)

Corre el playbook de producción dos veces seguidas:

```bash
ansible-playbook produccion.yml
ansible-playbook produccion.yml
```

Qué crea: usuario propio `registro-prod`, carpeta `/opt/registro-prod` en `0750`, ambiente virtual `/opt/registro-prod/venv`, `/opt/registro-prod/registro.env` (`mode 0600`, `REGISTRO_PORT=5001` y `REGISTRO_CLAVE_PROD`), y `/opt/registro-prod/registro.db` en `0600` **sin datos de prueba**. *(Si `REGISTRO_CLAVE_PROD` falta o es igual a `REGISTRO_CLAVE`, el playbook se detiene).*

- **Resultado esperado en la 2.ª corrida:** **`changed=0`** y **`failed=0`**.
- **Confirmar que la base de producción inicia vacía:**
  ```bash
  sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
  ```
  Debes ver `0`.

---

### 5. Arrancar pruebas y producción al mismo tiempo

Usa **dos terminales** en el Codespace (abre una segunda terminal con el botón **`+`**):

- **Terminal 1 — Pruebas (puerto `5000`):**
  ```bash
  sudo runuser -u registro -- bash -c 'set -a; . /opt/registro/registro.env; set +a; cd /opt/registro; exec venv/bin/python app.py'
  ```

- **Terminal 2 — Producción (puerto `5001`):**
  ```bash
  sudo runuser -u registro-prod -- bash -c 'set -a; . /opt/registro-prod/registro.env; set +a; cd /opt/registro-prod; exec venv/bin/python app.py'
  ```

Abre la pestaña **Ports** del Codespace y abre los puertos **5000** y **5001** en el navegador:
- Al registrar un visitante en el puerto **5000** (pruebas), aparece con la **hora actual de Colombia** (`America/Bogota`) y **no** aparece en el puerto **5001** (producción).
- Cuando termines de probar, detén cada servidor con **`Ctrl + C`** en su terminal.

---

### 6. Comprobar el aislamiento entre ambientes

Para verificar que el usuario de pruebas (`registro`) no puede leer la clave ni acceder a la base de datos de producción:

```bash
sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: acceso permitido" || echo "NO: acceso denegado"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"
```

Debes ver:
- `NO: acceso denegado`
- Dos errores de `sqlite3`: `unable to open database "/opt/registro-prod/registro.db": unable to open database file`

*(Para más detalles técnicos, alcance, evidencias y decisiones de diseño, consulta [PROVISION.md](PROVISION.md) y [VERIFICACION_AMBIENTES.md](VERIFICACION_AMBIENTES.md)).*
