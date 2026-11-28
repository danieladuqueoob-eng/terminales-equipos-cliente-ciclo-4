# Plan de trabajo — Kit de despliegue reproducible (Registro de Visitas)

**Fecha de creación:** 24 de noviembre de 2026  
**Fecha límite de entrega:** Jueves 3 de diciembre de 2026, 11:59 pm (en tu fork de GitHub, con `push`)  
**Guía base:** `Guia_IA_Antigravity.md` (en este repositorio)

> **Cómo usar este archivo en cualquier chat:**  
> Al abrir una conversación nueva, dile al agente:  
> *"Lee `planning.md` y `Guia_IA_Antigravity.md`. Vamos en el Paso [N]. Recuerda nuestras reglas: explícame antes de editar, un cambio a la vez, cero claves en archivos, versiones fijadas con `==`, no uses `sudo` en mi PC ni hagas `git push` sin preguntar, y dime cómo probar cada cambio en un Codespace nuevo."*

---

## 1. Contexto y reglas que no cambian

- **Qué es el proyecto:** Aplicación web en Flask (`app.py`, `crear_db.py`, `requirements.txt`) llamada **Registro de Visitas**.
- **Objetivo final:** Que cualquier persona pueda reconstruir desde cero dos ambientes en el mismo servidor (**pruebas** y **producción segmentada**) leyendo únicamente el `README.md`, sin preguntar nada.
- **Dónde se prueba todo:** En un **GitHub Codespace (Ubuntu 24, Python 3.12)**. En Windows no corre Ansible; la evidencia real (`PLAY RECAP`, salidas de permisos, `diff`) siempre sale del Codespace.
- **Reglas de trabajo con la IA:**
  1. Explicar en español sencillo **qué se va a cambiar y por qué** antes de editar archivos (explicando conceptos).
  2. **Un cambio a la vez.**
  3. Después de cada cambio, dar los **comandos exactos para probar en Codespace** y qué salida esperada confirma que quedó bien.
  4. **Nunca** escribir claves, contraseñas ni secretos reales en ningún archivo ni en el chat.
  5. Usar **versiones fijadas (`==`)** y no inventar versiones.
  6. **No** ejecutar `sudo` en el computador local ni `git push` sin permiso expreso.
  7. **No inventar evidencia:** las salidas de consola en `PROVISION.md` y `VERIFICACION_AMBIENTES.md` las copias tú directamente desde el Codespace.

---

## 2. Diagnóstico inicial (estado al 24-nov-2026)

| # | Requisito de entrega | Estado | Qué falta / qué hay hoy |
|---|---|---|---|
| 1 | `provisionar.yml` (pruebas completo e idempotente) | **A medias** | Crea usuario `registro`, `/opt/registro`, copia archivos, crea `registro.env` parcial y `.bashrc`. **Falta:** ambiente virtual + `pip install`, base de datos idempotente (hoy líneas 67-71 comentadas), leer `REGISTRO_CLAVE` del entorno con `assert` y `lookup`, `mode: '0600'` y `no_log: true` en `registro.env`. |
| 2 | `produccion.yml` (producción segmentada e idempotente) | **Falta** | El archivo aún no existe. Debe usar `registro-prod`, `/opt/registro-prod` en `0750`, `REGISTRO_CLAVE_PROD` distinta de `REGISTRO_CLAVE`, `registro.env` en `0600` con `no_log`, y sin datos de prueba. |
| 3 | `requirements-infra.txt` con Ansible fijado | **Listo** | Ya tiene `ansible-core==2.21.6`. Falta verificar su instalación en Codespace nuevo. |
| 4 | `inspeccionar.sh` que no muestra la clave | **A medias** | En la línea 21 hace `cat /opt/registro/registro.env 2>&1`, lo que mostraría `REGISTRO_CLAVE`. Hay que cambiarlo para no exponer el contenido de `registro.env`. |
| 5 | `README.md` completo desde cero | **A medias** | Solo cubre Fase 2 (`instalar.sh`, `verificar.sh`, `arrancar.sh`). Falta toda la reconstrucción con Ansible (claves, `requirements-infra.txt`, `PATH`, pruebas, producción, puertos 5000/5001, aislamiento). *(Nota: `app.py` hoy fija `port=5000`; revisar cómo arrancar ambas apps en puertos distintos).* |
| 6 | `PROVISION.md` completo | **A medias** | Tiene plantilla de idempotencia sin llenar (`(pega aquí el PLAY RECAP)`) y visita de verificación pendiente. Faltan: tabla de alcance, tratamiento de datos sensibles y sección **Uso de IA**. |
| 7 | `VERIFICACION_AMBIENTES.md` completo | **Falta** | El archivo aún no existe. Debe documentar: intento de acceso antes y después de segmentar, equivalencia pruebas/producción, diferencia no prevista + decisión, y decisión de aislamiento para una tienda pequeña. |
| 8 | Sin claves reales en el repo | **Listo** | Revisado `HEAD` y los 6 commits del historial (`git log`): solo hay ejemplos (`tu_clave`). Se debe re-verificar antes de la entrega final. |

---

## 3. Requisitos previos en GitHub (antes de probar Ansible)

Antes de probar los pasos 1 y 2 en un Codespace, configura en tu repositorio de GitHub (**Settings → Secrets and variables → Codespaces**):
1. `REGISTRO_CLAVE`: una clave cualquiera para el ambiente de **pruebas**.
2. `REGISTRO_CLAVE_PROD`: una clave **distinta** para el ambiente de **producción**.

*(Después de agregar o cambiar secretos en GitHub, recuerda abrir un **Codespace nuevo** o reiniciar el actual para que tome las variables).*

---

## 4. Plan paso a paso (del más importante al menos importante)

### Paso 1 — Proteger `inspeccionar.sh` y completar `provisionar.yml` (Pruebas)
**Checklist:**
- [ ] **1A. Corregir `inspeccionar.sh`:** reemplazar `cat /opt/registro/registro.env` por una comprobación segura (por ejemplo, verificar si el archivo existe y sus permisos con `stat` o `ls -l`, sin imprimir las variables ni la clave).
- [ ] **1B. Completar `provisionar.yml`:**
  - Verificar que `REGISTRO_CLAVE` existe en el entorno usando `lookup('ansible.builtin.env', 'REGISTRO_CLAVE')` y un `ansible.builtin.assert` que detenga el playbook con un mensaje claro si falta.
  - Actualizar la tarea de `/opt/registro/registro.env` para incluir `REGISTRO_CLAVE={{ registro_clave }}`, `mode: '0600'` y `no_log: true`.
  - Instalar `python3-venv` (o equivalente necesario en Ubuntu 24 si no viene) y crear el ambiente virtual en `/opt/registro/venv` con las dependencias de `/opt/registro/requirements.txt` (usando `ansible.builtin.pip` con `virtualenv` y `virtualenv_command: python3 -m venv`, dueño `registro`).
  - Crear la base de datos `/opt/registro/registro.db` de forma **idempotente** (ejecutando `crear_db.py` solo si no existe `registro.db`, o con `creates`, y ajustando dueño `registro:registro` y permisos).
  - Resolver la visita de verificación de forma **idempotente** (consultar cuántas filas existen o si ya existe esa visita usando `register` y `when`, para que en la segunda corrida dé `ok` y no `changed`).
- [ ] **1C. Probar en un Codespace nuevo:**

```bash
# 1. Confirmar que el secreto está cargado (sin mostrarlo)
echo ${REGISTRO_CLAVE:+definida}

# 2. Instalar Ansible con versión fijada
pip install -r requirements-infra.txt
export PATH="$HOME/.local/bin:$PATH"

# 3. Probar idempotencia (dos corridas seguidas)
ansible-playbook provisionar.yml
ansible-playbook provisionar.yml

# 4. Probar que falla si falta la clave
env -u REGISTRO_CLAVE ansible-playbook provisionar.yml

# 5. Probar que tu usuario normal no puede leer registro.env ni inspeccionar.sh expone la clave
cat /opt/registro/registro.env
bash inspeccionar.sh

# 6. Probar que la app de pruebas arranca y guarda la hora de Colombia
sudo -u registro bash -c 'set -a; . /opt/registro/registro.env; set +a; cd /opt/registro; exec venv/bin/python app.py'
```

**Qué debes ver si quedó bien:**
- `definida`.
- En la **1.ª corrida**, tareas creadas (`changed > 0`, `failed=0`).
- En la **2.ª corrida**, **`changed=0`** y **`failed=0`**, y una sola visita de verificación en la base.
- Con `env -u REGISTRO_CLAVE`, el playbook **se detiene** en el `assert` con su mensaje de error.
- `cat /opt/registro/registro.env` responde **`Permission denied`**.
- `inspeccionar.sh` muestra el estado del servidor **sin imprimir ninguna clave**.
- En la pestaña **Ports → 5000 → Open in Browser**, al registrar un visitante aparece la hora actual de Colombia.
- **Acción tuya:** guarda/copia los `PLAY RECAP` de la 1.ª y 2.ª corrida (y de romper algo a propósito si lo repites) para el Paso 5 (`PROVISION.md`).

---

### Paso 2 — Crear `produccion.yml` (Producción segmentada en el mismo servidor)
**Checklist:**
- [ ] **2A. Crear `produccion.yml`** a partir del patrón de `provisionar.yml` (sin dañar `provisionar.yml`), con estas diferencias clave:
  - Usuario de sistema propio: `registro-prod` (`system: true`, `create_home: false`).
  - Carpeta `/opt/registro-prod` con `mode: '0750'`, `owner: registro-prod`, `group: registro-prod`.
  - Su propio ambiente virtual (`/opt/registro-prod/venv`) con las mismas dependencias de `requirements.txt`.
  - Su propia base de datos (`/opt/registro-prod/registro.db`) creada con `crear_db.py`, **sin visita de verificación ni datos de prueba**.
  - `assert` que compruebe que `REGISTRO_CLAVE_PROD` existe **y que es diferente** de `REGISTRO_CLAVE` (`REGISTRO_CLAVE_PROD != REGISTRO_CLAVE`).
  - `/opt/registro-prod/registro.env` con `REGISTRO_CLAVE={{ registro_clave_prod }}`, `TZ=America/Bogota`, `REGISTRO_DB=/opt/registro-prod/registro.db`, `mode: '0600'` y `no_log: true`.
  - Sin aviso de "SERVIDOR DE PRUEBAS" en `.bashrc` (o diferenciado si aplica, sin tocar el de pruebas).
- [ ] **2B. Probar en el Codespace (con `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` distintos):**

```bash
git pull
ansible-playbook produccion.yml
ansible-playbook produccion.yml

# Probar rechazo de clave repetida
REGISTRO_CLAVE_PROD="$REGISTRO_CLAVE" ansible-playbook produccion.yml
```

**Qué debes ver si quedó bien:**
- En la **2.ª corrida**, **`changed=0`** y **`failed=0`**.
- En el 3.er comando, el playbook **se detiene** en el `assert` indicando que la clave de producción no puede ser igual a la de pruebas.
- La base `/opt/registro-prod/registro.db` existe y tiene `0` visitas.

---

### Paso 3 — Resolver puertos para correr pruebas y producción a la vez
**Checklist:**
- [ ] Revisar `app.py` (línea 90 actualmente tiene `app.run(host="127.0.0.1", port=5000, debug=True)`).
- [ ] Definir la forma más limpia y segura de arrancar pruebas en el **puerto 5000** y producción en el **puerto 5001** (por ejemplo, leyendo `REGISTRO_PORT` del entorno con valor por defecto `5000`, o pasando el puerto en `registro.env`, manteniendo compatibilidad con Fase 2). *(También revisar `debug=True` si aplica como parte de la equivalencia o diferencia entre ambientes).*
- [ ] Probar en Codespace que ambas apps corren simultáneamente en puertos 5000 y 5001, cada una leyendo su propia base de datos (`registro.db` en `/opt/registro` y `/opt/registro-prod`).

**Qué debes ver si quedó bien:**
- Al registrar un visitante en el puerto 5000 (pruebas), **no** aparece en el puerto 5001 (producción) y viceversa.

---

### Paso 4 — Pruebas de aislamiento, equivalencia y creación de `VERIFICACION_AMBIENTES.md`
**Checklist:**
- [ ] **4A. (Opcional recomendado) Antes de segmentar:** simular un despliegue "con prisa" sin segmentar (carpeta con permisos por defecto/usuario compartido) o analizar qué pasaba antes de segmentar, y anotar el resultado.
- [ ] **4B. Intento controlado de acceso (después de segmentar)** en el Codespace:

```bash
# Insertar 3 clientes de prueba en producción (como admin)
sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"

# 1) Intentar leer la clave de producción desde el usuario de pruebas (sin imprimirla)
sudo -u registro test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"

# 2) Intentar ver nombres en producción desde el usuario de pruebas
sudo -u registro sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"

# 3) Intentar borrar visitas de producción desde el usuario de pruebas
sudo -u registro sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"

# 4) Contar visitas como administrador
sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```

**Qué debes ver:**
- `NO: acceso denegado`
- Dos errores de `sqlite3`: `unable to open database file`
- El conteo final en **`3`** (y después limpiar o dejar claro esos registros si vas a probar desde cero).

- [ ] **4C. Equivalencia pruebas vs. producción (Factor X de *The Twelve-Factor App*):** comparar en el Codespace (con `diff`):
  - Dependencias Python (`pip freeze` de `/opt/registro/venv` vs `/opt/registro-prod/venv`)
  - Versión de Python de ambos venvs
  - Esquema de SQLite (`.schema`) de ambas bases
  - Zona horaria (`TZ` en ambos `registro.env`, sin imprimir `REGISTRO_CLAVE`)
- [ ] **4D. Redactar `VERIFICACION_AMBIENTES.md`** con:
  - Salidas reales copiadas del Codespace (antes y después de segmentar).
  - Salida real de las pruebas de equivalencia.
  - **Una diferencia no prevista** que hayas encontrado al comparar (ej. puertos, datos iniciales, permisos `0750` vs `0755`, `debug`, etc.) y tu decisión (corregirla o aceptarla, y por qué).
  - **Decisión sobre el aislamiento:** análisis de cuánto aislamiento puede pagar una tienda pequeña (mismo servidor segmentado vs. dos servidores separados, costo vs. riesgo).

---

### Paso 5 — Completar `PROVISION.md`
**Checklist:**
- [ ] Indicar punto de partida de los playbooks (por ejemplo, si partió del del docente o de tu taller anterior y qué se completó).
- [ ] Pegar los **`PLAY RECAP` reales** del Codespace (1.ª corrida, 2.ª corrida con `changed=0`, y prueba de "romper algo a propósito" recuperada).
- [ ] Explicar con tus palabras cómo se resolvió la visita de verificación de forma idempotente.
- [ ] Agregar **Tabla de alcance** (qué da por hecho el playbook del ambiente: Ubuntu/Debian, Python 3.12, usuario con `sudo`, etc.).
- [ ] Agregar **Tratamiento de datos sensibles** (por qué `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` vienen del entorno, `0600`, `no_log: true`, y si hubo o no que rotar claves del historial).
- [ ] Agregar sección **Uso de IA** (Prompt 8): qué se pidió por archivo, qué revisaste/cambiaste, y qué verificaste tú en el Codespace (completando los `[COMPLETAR]`).

---

### Paso 6 — Actualizar `README.md` y prueba final desde cero
**Checklist:**
- [ ] Agregar en `README.md` la sección **"Cómo reconstruir los dos ambientes desde cero"** pensada para alguien que nunca vio el proyecto y no puede preguntarte nada:
  1. Requisitos previos y cómo definir sus propias claves (`REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD`, como secretos de Codespace o con `read -s`, nunca las tuyas).
  2. Cómo instalar Ansible (`pip install -r requirements-infra.txt` y `export PATH="$HOME/.local/bin:$PATH"`).
  3. Cómo montar pruebas (`provisionar.yml`) y producción (`produccion.yml`), y qué debe dar la 2.ª corrida (`changed=0`).
  4. Cómo arrancar pruebas (puerto 5000) y producción (puerto 5001) y abrirlas en **Ports**.
  5. Cómo comprobar el aislamiento (`inspeccionar.sh` / comandos de verificación).
- [ ] **Simulación "rol de compañero":** pedirle al agente que revise el `README.md` como si no supiera nada del proyecto para detectar pasos implícitos o huecos.
- [ ] **Prueba real en un Codespace totalmente nuevo:** clonar/abrir Codespace limpio y seguir el `README.md` al pie de la letra.
- [ ] **Auditoría final de seguridad (Punto 8):** correr en el Codespace:
  ```bash
  git grep -n "REGISTRO_CLAVE=" HEAD
  ```
  Confirmar que solo salen ejemplos (`tu_clave`) o referencias de plantilla (`{{ ... }}`), nunca un secreto real.
- [ ] **Entrega final:** verificar que todos los archivos requeridos estén en tu fork y hacer `git push` antes del **jueves 3 de diciembre, 11:59 pm**.

---

## 5. Registro rápido de progreso (para actualizar al terminar cada paso)

| Paso | Descripción | Estado | Fecha / Notas |
|---|---|---|---|
| 0 | Diagnóstico inicial del repo e historial git | **Hecho** | 24-nov-2026 |
| 1 | `inspeccionar.sh` seguro + `provisionar.yml` completo | **Hecho** | 28-nov-2026 · `changed=0`, `failed=0`, `Permission denied`, app en 5000 con hora de Colombia |
| 2 | `produccion.yml` segmentado e idempotente | **Hecho** | 28-nov-2026 · `changed=0`, rechazo de clave repetida, base en 0 visitas |
| 3 | Puertos distintos (5000 pruebas / 5001 producción) | **Hecho** | 28-nov-2026 · `REGISTRO_PORT` en `app.py` y ambos `registro.env` |
| 4 | Pruebas en Codespace + `VERIFICACION_AMBIENTES.md` | **Hecho** | 28-nov-2026 · Antes/después de segmentar, equivalencia, diferencia de permisos aceptada |
| 5 | `PROVISION.md` completo (evidencia + alcance + secretos + IA) | **Hecho** | 28-nov-2026 |
| 6 | `README.md` + prueba en Codespace nuevo + `git grep` final | **Hecho** | 28-nov-2026 · `git grep` limpio; prueba del README por compañero pendiente antes del 3-dic |
