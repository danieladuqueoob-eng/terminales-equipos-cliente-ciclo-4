Taller — El servidor de pruebas
Módulo 099 · Terminales / Equipos Clientes · Sesión 7 · Martes 27 de octubre de 2026
Apertura de la Fase 3 · Trabajo autónomo
Hoy no hay clase en vivo: este taller la reemplaza. Lo haces por tu cuenta, a tu ritmo, y el martes 3 de
noviembre lo revisamos juntos en clase.
Antes de empezar
Cuánto toma: unas 3 horas. Puedes hacerlo de una vez o en dos tandas (por ejemplo, Partes 0 a 3 un día y
Partes 4 a 6 otro).
Qué necesitas: tu fork en GitHub y un Codespace. Nada más.
Qué entregas: todo queda en tu fork, con push antes de la clase del martes 3 de noviembre. La lista exacta
está en la Parte 6.
Una regla, la más importante del taller: el taller tiene tres señales de pare . Cuando llegues a una, no
leas lo que sigue hasta haber hecho lo que se pide antes. Lo que viene después de cada pare te explica lo
que acabas de vivir, y si lo lees antes, te quita justamente lo que el ejercicio te iba a enseñar. Nadie te va a
revisar si leíste antes; es una decisión tuya.
Si te trabas: al final hay una sección "Si algo falla" con los errores más comunes. Si no está ahí, escríbeme
por (canal que defina Daniel) con una captura del error.
Parte 0 — Preparar el terreno (10 min)
Hasta ahora trabajamos sobre tu computador de desarrollo: tu kit de la Fase 2 instala la app donde se
programa. Pero una aplicación no vive en el computador del que la programa: vive en un servidor. En tu
ficha del 22 de septiembre declaraste tres ambientes: desarrollo, pruebas y producción. Hoy vamos por el
segundo: el servidor de pruebas.
Paso 0.1. Abre tu fork en GitHub → botón Code → pestaña Codespaces → +. Espera a que cargue.
Paso 0.2. En la raíz de tu fork crea un archivo llamado inspeccionar.sh y pega exactamente esto:
#!/usr/bin/env bash
# Mira cómo está el servidor de pruebas. No cambia nada.
echo "== 1. Programa sqlite3"
command -v sqlite3 || echo "NO está instalado"
echo "== 2. Usuario registro"
id registro 2>&1
echo "== 3. Carpeta /opt/registro"
ls -la /opt/registro 2>&1
echo "== 4. Visitas en la base"
python3 -c "
import sqlite3
for fila in sqlite3.connect('file:/opt/registro/registro.db?mode=ro', uri=True).execute('SELECT
id, nombre, momento FROM visitas'):
 print(fila)
" 2>&1
echo "== 5. Configuración (registro.env)"
cat /opt/registro/registro.env 2>&1
echo "(líneas: $(wc -l 2>/dev/null < /opt/registro/registro.env || echo 0))"
echo "== 7. Avisos en .bashrc"
grep -c "SERVIDOR DE PRUEBAS" ~/.bashrc
Este guion no cambia nada: solo mira cómo está el servidor y lo imprime. Es tu instrumento de medición de
hoy.
Paso 0.3. Córrelo para ver el servidor vacío:
bash inspeccionar.sh
 Deberías ver casi todo en "no existe" / "NO está instalado" / 0. Así está el servidor antes de que hagas
nada.
Paso 0.4. Crea también un archivo BITACORA_RETO.md en la raíz de tu fork y copia adentro la plantilla que
está en el Anexo 1 (al final de este taller). Ahí vas a ir anotando.
Paso 0.5. Commit y push (panel de control de versiones, el ícono de las ramitas a la izquierda).
Parte 1 — El reto: provisionar.sh (45–60 min)
El encargo
Este Codespace va a hacer de servidor de pruebas del Registro de Visitas. Escribe un guion,
provisionar.sh, en la raíz de tu fork, que deje el servidor en este estado:
1. El servidor tiene instalado el programa sqlite3, para que soporte pueda revisar la base de datos.
2. Existe un usuario del sistema llamado registro. La app no va a correr con el usuario de una persona.
3. Existe la carpeta /opt/registro, con app.py, crear_db.py y requirements.txt copiados adentro.
4. Existe la base de datos /opt/registro/registro.db, y tiene una visita de verificación: Prueba de
aprovisionamiento. Así el que pruebe sabe que la base funciona.
5. Existe el archivo /opt/registro/registro.env con toda la configuración que la aplicación necesita
para arrancar en este ambiente.
6. Todo lo que hay en /opt/registro es del usuario registro.
7. Cada vez que alguien abre una terminal en el servidor, ve el aviso *** SERVIDOR DE PRUEBAS -
Registro de Visitas ***. Para que nadie confunda este servidor con otro.
Cómo trabajar
• Varios de los comandos que necesitas no los has visto. Por eso tienes la tarjeta de comandos (abajo):
cada comando con una línea que dice qué hace. Lo que la tarjeta no dice es cómo se arma: el orden, qué
va primero, qué hace falta. Eso es tuyo.
• Puedes correr tu guion todas las veces que quieras mientras lo escribes: bash provisionar.sh. Y para
ver cómo quedó el servidor: bash inspeccionar.sh.
• Puedes usar la tarjeta, el --help de cada comando y tu kit de la Fase 2. En esta parte, no uses IA: no
porque esté mal, sino porque lo que importa hoy es lo que se te ocurra a ti, con sus errores. En la Parte 4
sí la puedes usar.
• Todo lo que salga mal, o te sorprenda, o tengas que hacer a mano, va a la sección A de tu bitácora: qué
pasó y qué hiciste. Eso vale tanto como el guion.
• Recuerda lo de la Fase 2: el guion empieza con #!/usr/bin/env bash, set -euo pipefail y cd
"$(dirname "$0")".
 ¿Por qué sudo? Es correr un comando como administrador: crear un usuario o escribir en /opt no se le
permite a cualquiera. ¿Por qué /opt? Es la carpeta donde, por convención en Linux, se instalan las
aplicaciones que no vienen con el sistema.
Tarjeta de comandos
Todos los comandos tienen más opciones de las que aparecen aquí: comando --help.
Comando Qué hace
sudo <comando> Ejecuta el comando como administrador.
sudo apt-get update Actualiza la lista de programas que el sistema puede
instalar.
sudo apt-get install -y sqlite3 Instala el programa sqlite3.
sudo useradd --system registro Crea un usuario de sistema llamado registro.
id registro Muestra los datos del usuario registro, si existe.
sudo mkdir /opt/registro Crea la carpeta /opt/registro.
sudo cp archivo1 archivo2 /opt/registro/ Copia archivos a la carpeta.
sudo chown -R registro:registro /opt/registro Hace que la carpeta y todo lo que tiene adentro sea del
usuario registro.
sudo env REGISTRO_DB=/opt/registro/registro.db
python3 /opt/registro/crear_db.py
Crea la base de datos en /opt/registro.
sudo sqlite3 /opt/registro/registro.db "INSERT
INTO visitas (nombre, momento) VALUES ('Prueba de
aprovisionamiento', '2026-10-27 18:30');"
Agrega una visita a la base de datos.
echo "TEXTO" | sudo tee /ruta/archivo Escribe TEXTO en un archivo del sistema. Lo que tuviera
antes, se reemplaza.
echo "TEXTO" | sudo tee -a /ruta/archivo Agrega TEXTO como una línea nueva al final de un archivo
del sistema.
echo 'TEXTO' >> ~/.bashrc Agrega TEXTO como una línea nueva al final de tu .bashrc.
Lo que está en .bashrc se ejecuta cada vez que se abre una
terminal.
echo 'TEXTO' > archivo Escribe TEXTO en un archivo. Lo que tuviera antes, se
reemplaza. Cuidado con .bashrc.
if <condición>; then ... fi Ejecuta lo de adentro solo si la condición se cumple.
[ -f /ruta/archivo ] Condición: el archivo existe.
[ -d /ruta/carpeta ] Condición: la carpeta existe.
grep -q "TEXTO" archivo Condición: el archivo contiene TEXTO.
 Para el aviso de la condición 7: lo que se escribe en .bashrc es un comando que imprime el aviso. Por
ejemplo, la línea echo "*** SERVIDOR DE PRUEBAS - Registro de Visitas ***".
Cuándo terminaste la Parte 1
Cuando corres bash provisionar.sh y después bash inspeccionar.sh muestra las siete condiciones
cumplidas. Si después de una hora no lo logras, no importa: haz commit y push de lo que tengas y sigue a la
Parte 2 con eso. También es un resultado.
Commit y push.
🛑PARE 1
No sigas leyendo hasta que tu provisionar.sh esté en GitHub (commit y push). La Parte 2 se hace en un
Codespace nuevo, y lo que no esté en GitHub no va a estar ahí.
Parte 2 — La prueba en un equipo limpio (15 min)
Igual que en la Fase 2: un guion se prueba en un equipo que no lo ha visto nunca.
Paso 2.1. Borra el Codespace en el que trabajaste (en GitHub: Code → Codespaces → ⋯ → Delete) y crea
uno nuevo sobre tu fork.
Paso 2.2. En la terminal del Codespace nuevo:
bash provisionar.sh
bash inspeccionar.sh
Anota en tu bitácora, sección B, columna "1.ª corrida", lo que diga la inspección.
🛑PARE 2
Antes de seguir, asegúrate de haber llenado la columna "1.ª corrida".
Paso 2.3. Ahora córrelo otra vez, en el mismo Codespace:
bash provisionar.sh
bash inspeccionar.sh
¿Para qué? Porque así se usa un guion de servidor en la vida real. No se corre una vez y se guarda: se corre
cada vez que algo cambia — sale una versión nueva de la app, se agrega una condición, se reinicia el
servidor, o llega un compañero que no sabe si ya lo corrieron. Un guion que solo se puede correr una vez es
un guion del que alguien tiene que acordarse si ya lo corrió. Y eso es depender de una persona.
Paso 2.4. Por último, abre una terminal nueva (el + del panel de terminal) y mira cuántas veces sale el aviso.
Llena la columna "2.ª corrida" de la bitácora y responde la pregunta final de la sección B: ¿el servidor quedó
en el estado del encargo después de la segunda corrida?
Commit y push de la bitácora. Después, borra este Codespace: la Parte 4 arranca en uno nuevo.
🛑PARE 3
No sigas hasta tener las dos columnas de la bitácora llenas y en GitHub. Y no corrijas provisionar.sh ni la
bitácora después de leer lo que sigue. Lo que pasó hoy es el Momento 1 de la Fase 3 en tu diario de
formación, y el Momento 1 no se corrige: su valor está en mostrar de dónde partiste.
Parte 3 — Lo que pasó la segunda vez (20 min de lectura)
Tres resultados posibles
Mira tu bitácora. En la segunda corrida pasó una de estas tres cosas (o una mezcla):
1. Se cayó. Algo como useradd: user 'registro' already exists, o mkdir: cannot create
directory '/opt/registro': File exists, y el guion se detuvo. Tu guion dice "crea el usuario", y el
usuario ya existe: crearlo otra vez es imposible. Como tiene set -e, se detiene — que es lo que le pedimos
en la Fase 2: fallar en voz alta. El guion no está mal escrito: está escrito como una lista de pasos, y un paso
como "crear" solo tiene sentido una vez.
2. Se acumuló, en silencio. El guion terminó feliz, sin una línea roja. Pero la base tiene dos visitas de
verificación, el aviso sale dos veces y registro.env tiene líneas repetidas. El encargo decía una visita: el
servidor ya no está en el estado pedido, y nadie se enteró. ¿Te suena? Es lo mismo que la hora del 29 de
septiembre: todo funciona y los datos están mal. De los tres, este es el peor.
3. Se calló. Si le pusiste || true a algún comando, o le quitaste el set -e, el guion terminó. Pero mira lo
que dice || true: "si esto falla, haz de cuenta que no falló". No distingue por qué falló. Si useradd falla
porque el usuario ya existe, bien. Si falla porque escribiste mal el nombre o el disco está lleno, también lo
calla. Le quitaste al guion lo que aprendimos el 13 de octubre: fallar rápido (Shore, 2004).
 ¿Tu segunda corrida terminó y el servidor quedó exactamente igual — una visita, un aviso?
Entonces, mientras escribías, se te ocurrió preguntar antes de actuar: if ! id registro, mkdir -p, >
en lugar de >>… Acabas de inventar lo que viene a continuación. Escribe en tu bitácora (sección C) cómo
se te ocurrió.
Pasos contra estado
Vuelve a leer el encargo de la Parte 1. No tiene ni un solo verbo de acción. No dice "crea un usuario": dice
"existe un usuario". No dice "agrega una visita": dice "la base tiene una visita". El encargo describe cómo
tiene que quedar el servidor, no qué hacer.
Y casi todos lo traducimos a pasos: crea, copia, agrega, inserta. En esa traducción se perdió todo.
Imperativo: los pasos Declarativo: el estado
Crea el usuario registro El usuario registro existe
Crea la carpeta /opt/registro La carpeta /opt/registro existe
Agrega el aviso al final de .bashrc El aviso está en .bashrc
Inserta una visita Hay exactamente una visita de verificación
A la izquierda, cómo se hace (imperativo: dar órdenes). A la derecha, cómo tiene que quedar (declarativo:
declarar el estado). Kief Morris, en su libro Infrastructure as Code (2020), lo concluye así: para
infraestructura, se describe el estado. Por lo que acabas de vivir: si el usuario ya existe y la descripción dice
"el usuario existe", no hay nada que hacer. La frase se cumple. Se puede decir cien veces y el servidor queda
igual.
Idempotente
Eso tiene nombre: idempotente. La palabra la inventó el matemático Benjamin Peirce en 1870. Una
operación es idempotente si hacerla muchas veces da el mismo resultado que hacerla una vez.
• El botón del ascensor: lo aprietas una vez, viene el ascensor. Lo aprietas veinte veces, viene el ascensor.
Una vez. Idempotente.
• Guardar un archivo: Ctrl+S diez veces, el archivo queda igual. Idempotente.
• El interruptor que alterna (un toque prende, otro apaga): el resultado depende de cuántas veces lo
toques. No idempotente.
• "Transfiera 50.000": si el botón se presiona dos veces, salen 100.000. No idempotente. Por eso los
bancos se cuidan tanto de esto.
Y fíjate: algunos comandos de tu guion ya eran idempotentes sin que hicieras nada. apt-get install
sqlite3 dos veces: la segunda dice "ya está instalado" y no hace nada. crear_db.py dos veces: no pasa
nada, porque adentro dice CREATE TABLE IF NOT EXISTS — créala si no existe. Esos comandos ya traen la
pregunta adentro: ¿ya está? Entonces no hago nada.
Mini-ejercicio (5 min)
En tu bitácora, sección C, clasifica cada uno como idempotente o no idempotente, con una frase de por qué.
Las respuestas están al final del taller (Anexo 2) — míralas después de responder.
1. sudo mkdir /opt/registro
2. sudo mkdir -p /opt/registro
3. echo "TZ=America/Bogota" | sudo tee /opt/registro/registro.env
4. echo "TZ=America/Bogota" | sudo tee -a /opt/registro/registro.env
5. sudo useradd --system registro
6. sudo chown -R registro:registro /opt/registro
Converger, y por qué importa
En 1993, Mark Burgess, un físico noruego que administraba los servidores de su universidad, se cansó de los
guiones que se dañaban en la segunda corrida e inventó una herramienta, CFEngine, con una idea central: el
programa no ejecuta pasos, sino que compara el servidor con la descripción y solo corrige lo que difiere. Lo
llamó convergencia: no importa de dónde arranque el servidor — limpio, a medias, o desviado porque
alguien instaló algo a mano —; después de correr la descripción, llega al estado declarado.
¿Y por qué importa tanto? Por el espiral del miedo de Morris que vimos en la Fase 2: la gente no corre los
guiones de sus servidores porque le da miedo correrlos dos veces. No saben si ya se corrió, no saben qué va
a duplicar. Entonces no lo corren, el servidor se desvía, y da más miedo. Con una descripción idempotente, la
respuesta a "¿ya lo corrieron?" es: "no sé, córrelo". Eso rompe el espiral.
Escribir todas esas preguntas a mano (if ! id ..., if [ ! -f ... ]) se puede. Pero para siete
condiciones son decenas de líneas, y para un servidor real, cientos. Hay herramientas que ya traen la
pregunta adentro de cada instrucción. La del módulo se llama Ansible.
Parte 4 — El mismo servidor, descrito con Ansible (60 min)
Crea un Codespace nuevo sobre tu fork: el servidor de pruebas otra vez limpio, para ver desde cero qué
hace Ansible.
4.1 — Instalar Ansible, con versión fijada (10 min)
Ansible es un programa de Python. Lo creó Michael DeHaan en 2012; desde 2015 lo mantiene Red Hat, y es
software libre. Y como todo en este módulo, se instala con versión fijada.
Paso 1. Mira qué versiones hay:
python3 -m pip index versions ansible-core
La primera versión de la lista es la más reciente. Anótala (por ejemplo, 2.19.3; la tuya puede ser otra).
Paso 2. Crea en la raíz de tu fork un archivo requirements-infra.txt con una sola línea, usando tu
versión:
ansible-core==2.19.3
La app tiene su requirements.txt; la infraestructura tiene el suyo.
Paso 3. Instala desde ese archivo y comprueba:
python3 -m pip install -r requirements-infra.txt
ansible --version
 Deberías ver la primera línea con la versión que fijaste: ansible [core 2.19.3].
4.2 — Tu primer playbook (15 min)
El archivo de Ansible se llama playbook (libro de jugadas). Se escribe en un formato que se llama YAML, que
se lee casi como texto normal. Una advertencia que te va a ahorrar media hora: en YAML la sangría
importa. Siempre dos espacios por nivel, siempre espacios, nunca tabulador. Si copias, revisa que la sangría
quede igual.
Crea provisionar.yml en la raíz de tu fork:
# Servidor de pruebas del Registro de Visitas.
# Se corre con: ansible-playbook provisionar.yml
- name: Servidor de pruebas - Registro de Visitas
 hosts: localhost
 connection: local
 become: true
 tasks:
 - name: Existe el usuario de sistema registro
 ansible.builtin.user:
 name: registro
 system: true
 create_home: false
 - name: Existe la carpeta de la aplicación
 ansible.builtin.file:
 path: /opt/registro
 state: directory
 owner: registro
 group: registro
 - name: El aviso aparece al abrir la terminal
 become: false
 ansible.builtin.lineinfile:
 path: "{{ lookup('env', 'HOME') }}/.bashrc"
 line: 'echo "*** SERVIDOR DE PRUEBAS - Registro de Visitas ***"'
Léelo despacio. Fíjate en los nombres de las tareas: "Existe el usuario", "Existe la carpeta", "El aviso
aparece". Son las condiciones del encargo, casi textuales. Un playbook se lee como el encargo, no como una
receta.
Línea Qué quiere decir
hosts: localhost · connection: local Trabaja sobre esta misma máquina. (Ansible normalmente maneja
servidores a distancia, pero el mismo archivo serviría.)
become: true Es el sudo de Ansible.
ansible.builtin.user Módulo para usuarios. "El usuario registro existe, y es de sistema."
ansible.builtin.file con state:
directory
"Esta ruta es una carpeta, y es de registro." Fíjate en la palabra: no dice
crea, dice el estado es.
ansible.builtin.lineinfile "Esta línea está en este archivo." Si ya está, no la agrega. Es tu >> del
reto, pero con la pregunta adentro.
become: false (en la tarea del aviso) El .bashrc es tuyo, no del administrador: esta tarea no necesita sudo.
4.3 — Dos corridas (10 min)
Primera corrida:
ansible-playbook provisionar.yml
Va a salir un aviso amarillo de que no hay inventario y solo está disponible localhost. Es una advertencia, no
un error: le estamos diciendo que trabaje sobre esta máquina y nos avisa que se dio cuenta.
Mira los colores de cada tarea:
• changed (amarillo) = "el servidor no estaba así, y lo cambié".
• ok (verde) = "ya estaba así, no hice nada".
Y al final, el resumen (PLAY RECAP), algo como:
localhost : ok=4 changed=3 unreachable=0 failed=0 skipped=0 ...
Tres cambios: el servidor estaba limpio y Ansible tuvo que poner las tres cosas. (El ok=4 cuenta una tarea
más que Ansible hace siempre al empezar: mirar cómo es la máquina.)
Segunda corrida — la que le hizo daño a tu guion:
ansible-playbook provisionar.yml
 Deberías ver changed=0. Todo verde. Ansible preguntó cada cosa, encontró que ya estaba así, y no tocó
nada.
Esa línea, changed=0, es la verificación de idempotencia que pide el entregable de la Fase 3.
Paso final. Crea PROVISION.md en la raíz de tu fork y pega ahí, con fecha, el PLAY RECAP de la primera y de
la segunda corrida:
# Registro de provisión — Fase 3
## Verificación de idempotencia
### 27-oct · primer playbook (3 tareas)
1.ª corrida: (pega aquí el PLAY RECAP)
2.ª corrida: (pega aquí el PLAY RECAP)
Commit y push.
4.4 — Completa el encargo (20 min)
Ahora agrega al playbook las condiciones 1, 3, 5 y 6 del encargo. (La 4, la visita, no: esa va en la Parte 5.) Esta
tabla te dice qué módulo usar para cada una; escribir la tarea es tuyo. Desde aquí sí puedes usar IA si te
trabas — pero verifica lo que te dé con la prueba de siempre: dos corridas, la segunda en changed=0.
Condición Módulo Cómo se dice el estado
1. sqlite3 instalado ansible.builtin.apt name: sqlite3, state: present, update_cache: true,
cache_valid_time: 3600
3. Archivos de la app en
/opt/registro
ansible.builtin.copy Una tarea por archivo: src: app.py, dest:
/opt/registro/app.py, owner: registro, group:
registro
5. registro.env con la
configuración
ansible.builtin.copy dest: /opt/registro/registro.env y, en vez de src,
content: | con las líneas debajo, sangradas
6. Todo es de registro (ya lo cubren) Si cada tarea dice owner: registro y group: registro, la
condición se cumple sola
Ejemplo de content (la barra | quiere decir "lo que sigue, tal cual, con sus saltos de línea"):
 - name: La configuración del ambiente de pruebas
 ansible.builtin.copy:
 dest: /opt/registro/registro.env
 content: |
 TZ=America/Bogota
 REGISTRO_DB=/opt/registro/registro.db
 owner: registro
 group: registro
(Las líneas de configuración son las que tú decidas que la app necesita. Este ejemplo no está completo a
propósito: completarlo es parte del encargo.)
Cuando lo tengas: dos corridas, la segunda en changed=0, y pega los dos PLAY RECAP en PROVISION.md con
un título nuevo ("27-oct · playbook con condiciones 1, 3, 5, 6"). Commit y push.
 Nombres de tareas: escríbelos siempre como estado ("Existe…", "Está instalado…", "El archivo
tiene…"), nunca como paso ("Crear…", "Instalar…"). Parece un detalle, y no lo es: si el nombre es un paso,
la cabeza sigue pensando en pasos.
4.5 — Romper algo a propósito (5 min)
Imagina que alguien entra al servidor y "arregla una cosita" a mano. Por ejemplo, borra la configuración:
sudo rm /opt/registro/registro.env
ansible-playbook provisionar.yml
 Deberías ver changed=1. Una. Ansible no rehízo todo: encontró la única cosa que se había desviado y la
devolvió a su estado. Eso es la convergencia de Burgess.
¿Te acuerdas de verificar.sh, de la Fase 2? Él detectaba la diferencia y decía "DIFERENCIA", pero no
arreglaba nada. El playbook hace las dos cosas: compara y corrige.
Anota este resultado en PROVISION.md en una línea: qué borraste y qué dijo el resumen.
Parte 5 — Donde Ansible no te salva (15 min)
Falta la condición 4: la base con una visita de verificación. No existe un módulo de Ansible que se llame
"visita". Así que haz lo que haría cualquiera: dile a Ansible que corra un comando. Agrega esta tarea al final
del playbook:
 - name: La base existe con la visita de verificación
 ansible.builtin.command: >
 sqlite3 /opt/registro/registro.db
 "CREATE TABLE IF NOT EXISTS visitas (id INTEGER PRIMARY KEY AUTOINCREMENT, nombre TEXT
NOT NULL, momento TEXT NOT NULL);
 INSERT INTO visitas (nombre, momento) VALUES ('Prueba de aprovisionamiento', '2026-10-
27 18:30');"
Córrelo dos veces y mira la base:
ansible-playbook provisionar.yml
ansible-playbook provisionar.yml
bash inspeccionar.sh
¿Qué dice esa tarea en cada corrida, ok o changed? ¿Cuántas visitas hay?
Lo que acabas de ver es lo más importante de la parte de Ansible: Ansible no te hace idempotente por arte
de magia. Te da módulos que ya traen la pregunta adentro — user, file, copy, lineinfile, apt —. Pero
cuando le dices "corre este comando", Ansible no tiene cómo saber qué hace el comando, y vuelve a ser una
lista de pasos. command es bash disfrazado de Ansible.
Tu tarea aquí no es resolverlo. Es pensarlo. En PROVISION.md, agrega una sección:
## La visita de verificación (pendiente)
Qué pasó en dos corridas: ...
Por qué pasa: ...
Cómo creo que se podría evitar (idea, no código): ...
Después quita esa tarea del playbook (o ponle # al principio de cada línea para comentarla), para no dejar
un servidor que acumula visitas. El martes 3 lo resolvemos juntos, partiendo de las ideas de ustedes.
Commit y push.
Parte 6 — Antes de cerrar (10 min)
Lo que debe estar en tu fork antes del martes 3 de noviembre
☐ inspeccionar.sh
☐ provisionar.sh — tal como quedó en la Parte 1, sin corregir. Es el Momento 1 de la Fase 3 en tu
diario.
☐ BITACORA_RETO.md con las secciones A, B y C llenas.
☐ requirements-infra.txt con Ansible fijado (==).
☐ provisionar.yml con las condiciones 1, 2, 3, 5, 6 y 7. Nombres de tarea en forma de estado.
☐ PROVISION.md con:
• las dos corridas del primer playbook,
• las dos corridas del playbook completo, la segunda en changed=0,
• la línea de "romper algo a propósito",
• la sección "La visita de verificación (pendiente)".
☐ Todo con commit y push.
Y borra tus Codespaces cuando termines: consumen cuota.
Para pensar el martes (sin escribir nada)
Tu playbook dice TZ=America/Bogota. ¿Por qué esa sí la escribiste, y el idioma del sistema no? ¿Y la versión
del sistema operativo? ¿Y la de Python? ¿Qué estás dando por hecho que nunca escribiste? Esa es la
discusión con la que abrimos el 3 de noviembre.
Si algo falla
Error o síntoma Qué es Qué hacer
Permission denied al escribir en
/opt/...
Faltó sudo. Agrega sudo al comando.
tee:
/opt/registro/registro.env: No
such file or directory
La carpeta todavía no existe
cuando intentas escribir.
Revisa el orden: primero la carpeta, después el
archivo.
sudo: sqlite3: command not
found
Todavía no está instalado. Revisa el orden: primero apt-get install.
sudo apt-get update termina con
error de NO_PUBKEY o de un
repositorio de yarn u otro
Un repositorio de terceros
de la imagen del Codespace
tiene un problema. No es
culpa tuya.
Anótalo en la bitácora y quita las líneas de apt-get
del guion. Si sqlite3 no queda instalado, usa para la
visita esta línea en lugar de la de la tarjeta: sudo
python3 -c "import sqlite3; c =
sqlite3.connect('/opt/registro/registro.db');
c.execute(\"INSERT INTO visitas (nombre,
momento) VALUES ('Prueba de
aprovisionamiento', '2026-10-27 18:30')\");
c.commit()"
no such table: visitas Insertaste la visita antes de Revisa el orden: primero crear_db.py.
crear la base.
bash: provisionar.sh: No such
file or directory en el
Codespace nuevo
No hiciste push, o hiciste
commit sin push.
Vuelve al Codespace anterior (si no lo borraste) y haz
push. Anótalo en la bitácora.
$'\r': command not found El archivo quedó con finales
de línea de Windows.
Abajo a la derecha en VS Code, donde dice CRLF, haz
clic y elige LF. Guarda.
ansible: command not found
(después de instalarlo)
La carpeta donde pip instaló
Ansible no está en el PATH.
export PATH="$HOME/.local/bin:$PATH" y vuelve a
intentar. Anótalo en PROVISION.md: es una condición
del ambiente.
ERROR! ... mapping values are
not allowed here o did not find
expected key
La sangría del YAML. Mira la línea que dice el error y la de arriba. Revisa
que sean espacios (no tabuladores) y que cada nivel
tenga dos espacios más que el anterior.
ERROR! couldn't resolve
module/action
El nombre del módulo está
mal escrito.
Revisa: ansible.builtin.user,
ansible.builtin.file, etc.
Could not find or access
'app.py'
Corriste ansible-playbook
desde otra carpeta.
Corre el playbook desde la raíz de tu fork, donde
están los archivos.
La segunda corrida de Ansible no da
changed=0
Alguna tarea todavía está
escrita como paso.
Mira cuál tarea sale en amarillo. Si es un command o un
shell, busca si hay un módulo que diga ese estado.
Anótalo en PROVISION.md.
Rompiste el Codespace y no sabes
cómo quedó
— Push de lo que tengas, borra el Codespace y crea uno
nuevo. Es exactamente para lo que sirven. Anótalo.
Si tu error no está aquí: captura de pantalla y escríbeme por (canal que defina Daniel).
Anexo 1 — Plantilla de BITACORA_RETO.md
Copia esto en tu archivo BITACORA_RETO.md.
# Bitácora del reto — Servidor de pruebas (27-oct-2026)
**Nombre:**
**Fecha y hora en que empecé:**
**Fecha y hora del push de provisionar.sh:**
## A. Mientras escribía el guion (Parte 1)
| # | Qué pasó (error, sorpresa, algo que tuve que hacer a mano) | Qué hice |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
## B. La prueba en el Codespace nuevo (Parte 2)
| Condición | 1.ª corrida | 2.ª corrida |
|---|---|---|
| ¿El guion terminó? (sí / se detuvo en la línea ___ con el error ___) | | |
| 1. sqlite3 instalado | | |
| 2. Usuario registro | | |
| 3. Carpeta con los archivos | | |
| 4. ¿Cuántas visitas de verificación? | | |
| 5. ¿Cuántas líneas tiene registro.env? | | |
| 6. Dueño de /opt/registro | | |
| 7. ¿Cuántas veces sale el aviso al abrir una terminal nueva? | | |
**¿El servidor quedó en el estado del encargo después de la 2.ª corrida?** (sí / no — ¿en qué
no?)
## C. Después de leer la Parte 3
**¿Cuál de los tres resultados tuvo mi guion (se cayó / se acumuló / se calló), y en qué
línea?**
**Mini-ejercicio** (idempotente o no, y por qué):
1.
2.
3.
4.
5.
6.
**Una línea de mi provisionar.sh escrita como paso, y cómo se diría como estado:**
Anexo 2 — Respuestas del mini-ejercicio
(Míralas solo después de responder.)
1. mkdir /opt/registro — no. La segunda vez falla: File exists.
2. mkdir -p /opt/registro — sí. -p quiere decir "créala si no existe; si existe, no hagas nada".
3. tee (sin -a) — sí. Reemplaza el contenido: después de una o de diez veces, el archivo tiene
exactamente esa línea.
4. tee -a — no. Agrega una línea cada vez: después de diez corridas, diez líneas iguales.
5. useradd — no. La segunda vez falla: user already exists.
6. chown -R — sí. Después de una o de diez veces, el dueño es registro.
Fundamentos de este taller: Peirce, B. (1870), Linear Associative Algebra* (el término idempotente) ·
Burgess, M. (1995), "Cfengine: a site configuration engine", USENIX Computing Systems 8 (convergencia) ·
Morris, K. (2020), Infrastructure as Code, 2.ª ed., O'Reilly (imperativo vs. declarativo; espiral del miedo) ·
Shore, J. (2004), "Fail Fast", IEEE Software 21(5) · Kapur, M. (2014), "Productive Failure in Learning Math",
Cognitive Science 38(5) (por qué el reto va antes de la explicación).*