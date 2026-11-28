# Bitácora del reto — Servidor de pruebas (27-oct-2026)

**Nombre:** Daniel (versión del profesor)
**Fecha y hora en que empecé:**
**Fecha y hora del push de provisionar.sh:**

## A. Mientras escribía el guion (Parte 1)

| # | Qué pasó (error, sorpresa, algo que tuve que hacer a mano) | Qué hice |
|---|---|---|
| 1 | Tuve un salto dentro del código que me dio este error "unterminated string literal"| Ajusté el salto de linea para ejecutar de nuevo|
| 2 | sqlite3 ya estaba instalado| No lo instalé; lo dejé tal cual estaba|
| 3 | apt-get update actualizó sqlite3 y sus librerías (de 3.45.1-1ubuntu2.8 a 2.11)| No lo instalé desde 0|
| 4  | Escribí un comando errado de la tabla de comandos de sudo                                                                              | No afectó                      |

## B. La prueba en el Codespace nuevo (Parte 2)

| Condición | 1.ª corrida | 2.ª corrida |
|---|---|---|
| ¿El guion terminó? (sí / se detuvo en la línea ___ con el error ___) | Si| No, Se detuvo en la línea del useradd, con el error user 'registro' already exists|
| 1. sqlite3 instalado | Instalado| Instalado|
| 2. Usuario registro | Existe| Existe|
| 3. Carpeta con los archivos | 5 archivos, todos de registro| 5 archivos, todos de registro|
| 4. ¿Cuántas visitas de verificación? | Una visita| Una visita |
| 5. ¿Cuántas líneas tiene registro.env? | Tiene dos lineas| Tiene dos lineas|
| 6. Dueño de /opt/registro | registro| registro|
| 7. ¿Cuántas veces sale el aviso al abrir una terminal nueva? | 1| 1|

**¿El servidor quedó en el estado del encargo después de la 2.ª corrida?** (sí / no — ¿en qué no?)
Sí. La segunda corrida se detuvo al intentar crear nuevamente el usuario registro, pero el servidor ya tenía todas las condiciones del encargo cumplidas: sqlite3, usuario, carpeta y archivos, una visita de verificación, configuración, propietario correcto y un aviso.

## C. Después de leer la Parte 3

**¿Cuál de los tres resultados tuvo mi guion (se cayó / se acumuló / se calló), y en qué línea?**
Se cayó en la línea de `sudo useradd --system registro`, porque el usuario registro ya existía.

**Mini-ejercicio** (idempotente o no, y por qué):
1. No idempotente: `sudo mkdir /opt/registro` falla en la segunda corrida porque la carpeta ya existe.
2. Idempotente: `sudo mkdir -p /opt/registro` conserva el mismo resultado si la carpeta ya existe.
3. Idempotente: `sudo tee` sin `-a` reemplaza el contenido y deja exactamente la línea indicada.
4. No idempotente: `sudo tee -a` agrega una línea en cada corrida y acumula contenido duplicado.
5. No idempotente: `sudo useradd --system registro` falla en la segunda corrida porque el usuario ya existe.
6. Idempotente: `sudo chown -R registro:registro /opt/registro` deja el mismo propietario después de una o varias corridas.

**Una línea de mi provisionar.sh escrita como paso, y cómo se diría como estado:**
`sudo useradd --system registro` se diría como estado: “El usuario de sistema registro existe”.
