# Verificación de ambientes — Pruebas y Producción

Documento de evidencia del **Paso 4** ejecutado en GitHub Codespaces (Ubuntu 24.04). Todas las salidas de consola fueron tomadas directamente de la ejecución real en el Codespace.

---

## 1. Intento controlado de acceso

### 1.1 Antes de segmentar (despliegue "con prisa" sin aislar)

Se simuló copiar el playbook de pruebas cambiando únicamente la ruta `/opt/registro` por `/opt/registro-prod` (`produccion_con_prisa.yml`), manteniendo el usuario compartido `registro`, la misma clave y permisos por defecto en la carpeta. Al insertar 3 clientes de prueba e intentar acceder desde el usuario `registro`:

```bash
sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"
sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"
sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```

**Salida real obtenida:**
```text
1) Clave prod: SÍ: pruebas puede leer la clave de producción
2) Nombres:
Prueba de aprovisionamiento
Marta Gómez
Luis Herrera
Ana Ríos
3) Borrar:
4) Conteo final:
0
```

**Qué demuestra:** sin segmentación, el ambiente de pruebas pudo leer la clave de producción, ver los nombres de los clientes (además de mezclarse la visita ficticia `Prueba de aprovisionamiento`), borrar toda la tabla y dejar la base en `0` registros.

---

### 1.2 Después de segmentar (`produccion.yml`)

Con `produccion.yml` aplicado (usuario propio `registro-prod`, carpeta `/opt/registro-prod` en `0750`, `registro.env` en `0600`, `registro.db` en `0600`, y clave `REGISTRO_CLAVE_PROD` distinta), se insertaron los 3 clientes como administrador y se repitieron los intentos desde el usuario de pruebas `registro`:

```bash
sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"

sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"
```
```text
NO: acceso denegado
```

```bash
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
```
```text
Error: unable to open database "/opt/registro-prod/registro.db": unable to open database file
```

```bash
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"
```
```text
Error: unable to open database "/opt/registro-prod/registro.db": unable to open database file
```

```bash
sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```
```text
3
```

**Qué demuestra:** el sistema operativo bloqueó al usuario `registro` tanto para leer el archivo de secretos como para consultar o borrar los datos de producción; los `3` registros permanecieron intactos. *(Posteriormente se limpió y volvió a correr `produccion.yml` para dejar producción con `0` datos de prueba).*

---

## 2. Equivalencia entre pruebas y producción (Factor X)

Según el Factor X (*Dev/prod parity*) de *The Twelve-Factor App*, pruebas y producción deben coincidir en dependencias, versión de lenguaje, esquema de datos y zona horaria para que las pruebas reflejen el comportamiento real de producción.

1. **Dependencias de Python (`pip freeze`):**
   ```bash
   diff <(/opt/registro/venv/bin/python -m pip freeze | sort) <(sudo /opt/registro-prod/venv/bin/python -m pip freeze | sort) && echo "OK: dependencias idénticas"
   ```
   ```text
   OK: dependencias idénticas
   ```

2. **Versión de Python en ambos ambientes virtuales:**
   ```bash
   diff <(/opt/registro/venv/bin/python --version) <(sudo /opt/registro-prod/venv/bin/python --version) && /opt/registro/venv/bin/python --version
   ```
   ```text
   Python 3.12.3
   ```

3. **Esquema de la base de datos SQLite:**
   ```bash
   diff <(sqlite3 /opt/registro/registro.db ".schema") <(sudo sqlite3 /opt/registro-prod/registro.db ".schema") && echo "OK: esquema idéntico"
   ```
   ```text
   OK: esquema idéntico
   ```

4. **Zona horaria (`TZ`) sin exponer claves:**
   ```bash
   diff <(sudo grep '^TZ=' /opt/registro/registro.env) <(sudo grep '^TZ=' /opt/registro-prod/registro.env) && sudo grep '^TZ=' /opt/registro/registro.env
   ```
   ```text
   TZ=America/Bogota
   ```

**Qué SÍ debe ser distinto entre ambos ambientes (y está separado por variables de entorno):**
- La clave secreta (`REGISTRO_CLAVE` vs. `REGISTRO_CLAVE_PROD`, validada por `assert` para que no coincidan).
- La ruta de base de datos (`REGISTRO_DB`: `/opt/registro/registro.db` vs. `/opt/registro-prod/registro.db`) y los datos iniciales (visita de verificación en pruebas vs. base vacía en producción).
- El puerto de escucha (`REGISTRO_PORT`: `5000` en pruebas vs. `5001` en producción).
- El usuario dueño del proceso y de los archivos (`registro` vs. `registro-prod`).

---

## 3. Diferencia no prevista y decisión

Al comparar los permisos reales de carpetas y bases de datos en el servidor apareció la siguiente diferencia:

```bash
sudo ls -ld /opt/registro /opt/registro-prod /opt/registro/registro.db /opt/registro-prod/registro.db
```
```text
drwxr-sr-x 3 registro      registro       4096 Nov 28 19:02 /opt/registro
drwxr-x--- 3 registro-prod registro-prod  4096 Nov 28 19:04 /opt/registro-prod
-rw------- 1 registro-prod registro-prod 12288 Nov 28 19:04 /opt/registro-prod/registro.db
-rw-r--r-- 1 registro      registro      12288 Nov 28 19:02 /opt/registro/registro.db
```

- **Qué es:** `/opt/registro` quedó con `0755` (`drwxr-sr-x`, con bit *setgid* heredado de `/opt`) y `registro.db` en `0644`, mientras que `/opt/registro-prod` tiene `0750` y su base de datos tiene `0600`.
- **Impacto en las pruebas:** para la aplicación Flask no cambia el resultado porque en ambos ambientes la app se ejecuta como el usuario dueño (`registro` en pruebas, `registro-prod` en producción). Sin embargo, un script externo sin privilegios (como `inspeccionar.sh`) sí puede leer `/opt/registro/registro.db`, mientras que en `/opt/registro-prod` sería rechazado.
- **Decisión — Aceptar la diferencia y documentarla:** en pruebas los permisos abiertos facilitan diagnosticar rápidamente con `inspeccionar.sh` sin `sudo`, mientras que en producción los permisos `0750` y `0600` son un requisito de seguridad para proteger datos reales de clientes. *(Nota adicional observada: `app.py` mantiene `debug=True` y el servidor de desarrollo de Flask en ambos ambientes para conservar paridad de código en `127.0.0.1`; si la app llegara a exponerse a internet público, se deberá desactivar `debug` mediante variable de entorno y usar un servidor WSGI de producción).*

---

## 4. Decisión sobre el aislamiento para una tienda pequeña

Para una tienda pequeña, la decisión recomendada es **mantener ambos ambientes en el mismo servidor debidamente segmentado** (como quedó implementado con `provisionar.yml` y `produccion.yml`) en lugar de pagar dos servidores independientes:

- **Costo vs. riesgo:** un solo servidor evita duplicar el costo mensual de infraestructura y administración, mientras que la segmentación por usuarios de sistema (`registro` y `registro-prod`), permisos (`0750` y `0600`), puertos distintos (`5000` y `5001`), bases separadas y claves distintas protege contra errores humanos y contra el acceso cruzado si el ambiente de pruebas llegara a fallar o verse comprometido.
- **Límite aceptado (cuándo cambiar de decisión):** al compartir el mismo servidor, ambos ambientes siguen compartiendo CPU, memoria RAM, disco y sistema operativo (si el servidor se cae o se llena el disco, afecta a los dos). Si en el futuro el negocio crece, maneja datos financieros/sensibles regulados o recibe alto tráfico, entonces sí se justificaría pagar un servidor dedicado exclusivamente para producción.
