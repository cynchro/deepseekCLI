# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el proyecto adhiere a [Versionado Semántico](https://semver.org/lang/es/).

## [Unreleased]

### Added
- **Routing de costo PRO/FLASH para `spawn_agent`** — motivado por la suba de precio de
  DeepSeek: la idea es preservar `deep` como CLI usable sin que el costo por sesión se
  dispare, sin sacrificar razonamiento ni confiabilidad. Hasta ahora
  `AgentLoop._spawn_subagent()` heredaba `model=self.model` del padre — un padre en PRO
  generaba sub-agentes íntegramente en PRO, sin ningún ahorro, aunque `spawn_agent` es el
  mecanismo pensado para delegar el mayor volumen de trabajo ("una parte grande y
  autocontenida"). Se conecta `ROLE_MODELS` (tabla ya existente en `core/models.py`, sin
  usar hasta ahora) vía una nueva función `core/router.py::model_for(role)`. La tool
  `spawn_agent(task, context_files=None, role="build")` ahora resuelve el modelo del hijo
  por ROL en vez de heredarlo: default `"build"` → FLASH (~3× más barato), y quien orquesta
  puede pedir explícitamente un role PRO (`orchestrate`/`plan`/`review`/`decide`/`reflect`)
  cuando la parte delegada realmente necesita diseño, ambigüedad a resolver o juicio propio.
  `DEFAULT_SYSTEM` actualizado con la nueva filosofía: PRO decide QUÉ código debe existir y
  escribe directo cuando hay razonamiento/diseño/algoritmos/detalles sutiles; delega la
  ejecución (`generate_code`/`apply_edit` para un archivo, `spawn_agent(role=...)` para una
  tarea autocontenida) cuando ya está suficientemente especificada y es mecánica/de bajo
  riesgo — reemplaza la filosofía anterior ("VOS escribís el código, no delegues la parte
  que importa") que forzaba todo por PRO. `/cost` ahora también muestra el split de costo
  PRO vs FLASH de la sesión. Protecciones existentes intactas y sin tocar: `_explore` sigue
  fijo en FLASH read-only, `_auto_verify` sigue siendo responsabilidad exclusiva del padre,
  plan mode sigue bloqueando `spawn_agent` a nivel de schema, `max_depth`/paralelismo
  (`ThreadPoolExecutor`/`_confirm_lock`)/permisos sin cambios — el `role` solo alimenta la
  resolución de modelo, nunca la profundidad ni las exclusiones de tools. Tests nuevos
  (`tests/test_spawn_roles.py`) verifican de punta a punta que un padre PRO delega en FLASH
  por default y que un padre FLASH puede pedir PRO explícitamente por rol — regresión directa
  del bug que motivó el cambio.
- **Extensión de Chrome como backend real del navegador** (`chrome_bridge/`): hasta ahora
  `browser_navigate`/`browser_click`/etc. solo podían controlar un Chromium aislado (vía
  Playwright) o un Chrome real conectado por el puerto CDP (`--remote-debugging-port`) — pero
  Chrome moderno (M136+) bloquea ese puerto en el perfil default por seguridad, así que nunca se
  podía tocar la sesión logueada real del usuario. Replicando el mecanismo de "Claude in Chrome":
  una extensión Manifest V3 (`chrome_bridge/extension/`, permiso `debugger`) instalada en el
  perfil real habla CDP crudo vía `chrome.debugger` desde ADENTRO del navegador — permitido ahí
  porque es un permiso de extensión que el usuario otorgó explícitamente, no una conexión TCP
  remota. Se comunica con un native host local (`chrome_bridge/native_host.py`, relay puro
  stdio↔WebSocket vía Chrome Native Messaging) que dialoga con un endpoint nuevo del daemon
  (`/ws/browser-bridge` en `pwa/main.py`, puente sync↔async en `pwa/browser_bridge.py`,
  `BrowserBridge`). `core/tools/browser.py` ahora elige el backend en runtime
  (`_ensure_driver`): extensión conectada → si no, la cadena Playwright/CDP existente
  (`DEEPSEEK_CDP_URL` → puerto 9222 → Chromium propio visible, con fallback a headless sin
  `$DISPLAY`) — mismos 8 nombres de tool para el modelo, transparente qué los implementa. Nuevo
  comando `deep browser install-extension [--port]` que detecta navegadores Chromium instalados
  (`~/.config/{google-chrome,chromium,opera,microsoft-edge,vivaldi,BraveSoftware/Brave-Browser}`)
  y registra el manifest de Native Messaging Host + un launcher ejecutable. `browser_click`/
  `browser_type` ahora también muestran un cursor visual (punto rojo inyectado vía
  `Runtime.evaluate`, se desliza hasta el elemento y pulsa al actuar) — versión liviana del
  indicador visual de Claude in Chrome, sin content script propio ni cambios al manifest.
  Verificado end-to-end contra un Chrome real (navigate/read_page/click/type/eval/console/
  network/screenshot/close), encontrando y corrigiendo en el camino: timeout de socket del
  native host matando la conexión cada 10s de inactividad, permiso `storage` faltante en el
  manifest, conflicto de `chrome.debugger.attach` con un attachment obsoleto de una sesión
  anterior, un race condition leyendo `document.title` demasiado pronto tras `Page.navigate`, y
  duplicación de logs de consola por escuchar `Log.entryAdded` y `Runtime.consoleAPICalled` a la
  vez (Chrome espeja console.\* en ambos dominios CDP).

### Added
- **Daemon multi-sesión con attach en vivo** (`deep serve`): la terminal y la PWA (celular) pasan a
  ser clientes intercambiables de la misma sesión de agente, viendo los mismos eventos en vivo por
  WebSocket y pudiendo responder confirmaciones de permisos desde cualquiera de los dos lados — la
  misma sesión se puede seguir trabajando desde la consola y desde el celular a la vez, como en
  Claude Code. Nuevo `pwa/session_hub.py` (`SessionHub`/`SessionRegistry`: fan-out a N suscriptores,
  confirm round-trip con `threading.Event`, timeout de 120s que deniega por default si nadie
  contesta) y `cli/daemon_client.py` (autoarranca `deep serve` en background si no hay uno
  corriendo, cliente WS síncrono). Nuevos comandos de REPL `/sessions` (lista las sesiones activas
  del daemon) y `/attach <id>` (se ataches a una en curso). Solo un cliente puede mandar un turno a
  la vez; el resto ve "sesión ocupada" en vez de pisarlo. Auth obligatoria siempre (token
  autogenerado en `~/.config/deep/config.json`, compartido entre terminal y PWA). Nueva dependencia
  core: `websocket-client`. Alcance: solo workspaces locales — sobre SSH (`--host`/`/remote`) la
  terminal sigue ejecutando el `AgentLoop` en el propio proceso, sin pasar por el daemon. Verificado
  con un `deep serve` real (no solo mocks): autoarranque, fan-out entre dos clientes independientes
  contra un uvicorn de verdad, y un smoke test completo en Chrome.
- `pwa/static/app.js`: el modo agente migró de streaming SSE a WebSocket, con un panel de
  "Sesiones activas" (atacheate a cualquiera con un tap) y confirmación de permisos con botones
  (Sí / No / "No preguntar más") en vez de no poder contestarle al agente desde el celular.
- `deep doctor` reporta si el token del daemon ya existe.
- **Selector interactivo para `/mode`**: escribir `/mode` sin argumento ya no solo imprime la
  lista de modos — abre un picker inline (↑↓ para moverse, Enter confirma, Esc/Ctrl-C cancela)
  con la descripción de cada modo y el actual resaltado, en vez de tener que recordar y tipear
  el nombre del modo a mano. `cli/agent_repl.py::_pick_mode`, con una `Application` mínima de
  `prompt_toolkit` (mismo patrón que ya usaba el REPL, sin dependencias nuevas). Cae al listado
  de texto de siempre si `prompt_toolkit` no está disponible.
- **Plan mode con ciclo de vida real** (`/mode plan`), estilo Claude Code: el modo `plan` ya
  existía como bloqueo estático de escritura/shell, ahora tiene flujo completo de
  investigar → proponer → aprobar → ejecutar. En modo `plan`, `AgentLoop` excluye del schema
  (no solo del gate en runtime) todas las tools con efecto secundario y le indica al modelo que
  investigue y proponga con la nueva tool `exit_plan_mode(plan)` en vez de intentar escribir.
  Aprobar el plan (`¿Aprobás este plan y pasás a modo ejecución? [s/N]`) cambia el modo
  automáticamente al que estaba activo *antes* de entrar a `plan` — no a `ask` fijo — y el
  agente sigue ejecutando el plan en el mismo turno, sin repetir el pedido; rechazarlo lo deja
  en `plan` para ajustar la propuesta. Reusa el mismo mecanismo de confirm round-trip que ya
  existía (cero transporte nuevo): funciona igual en la terminal, en `deep serve` y desde la
  PWA (burbuja de plan dedicada en `app.js`, con `marked.parse`). De paso cierra dos gaps de
  permisos preexistentes que nunca pasaban por ningún gate: `write_tasks`/`update_task` y las
  tools `browser_click`/`browser_type`/`browser_eval`/`browser_screenshot`, ahora bloqueadas en
  modo `plan` igual que el resto.

### Fixed
- **Plan mode a veces no proponía nada**: en modo `plan`, el modelo a veces respondía el plan
  como texto libre en el turno final en vez de llamar a `exit_plan_mode`, así que el usuario
  nunca veía el prompt de aprobación y el modo quedaba "trabado" en `plan` sin salida. Ahora
  `AgentLoop` detecta ese caso (respuesta final sin tool_calls, en modo plan, sin haber llamado
  `exit_plan_mode` en el turno) y reinyecta un pedido forzando la tool — un solo reintento, para
  no loopear si la pregunta era puramente informativa y no había ningún plan que proponer.

### Fixed
- El autocompletado del REPL (`WordCompleter`) desplegaba la lista completa de `/comandos` cada vez
  que arrancabas una palabra nueva escribiendo una tarea en texto plano — pasaba porque una palabra
  vacía matchea con cualquier prefijo. Ahora solo sugiere si la línea empieza con `/`, y además
  filtra bien por prefijo después de la barra (antes `/mo` no acotaba a `/mode`/`/model`).

### Removed
- `/api/agent` (streaming SSE) y `DEEP_REMOTE_SHELL`, reemplazados por `/ws/session` y el confirm
  round-trip real: el celular pregunta permiso igual que la terminal, ya no hace falta una política
  fija de shell bloqueado.

### Fixed
- **El daemon local no arrancaba en Windows con codepage ANSI** (`cli/daemon_client.py`):
  el daemon se lanzaba con stdout/stderr redirigidos a `serve.log` sin fijar codificación, así
  que en Windows el hijo heredaba el codepage ANSI (`cp1252`) y `run_serve` moría con
  `UnicodeEncodeError` al imprimir los emojis de arranque (`🚀`) — antes de abrir el puerto. El
  REPL reportaba "No se pudo levantar el daemon local". Ahora el daemon se lanza con
  `PYTHONIOENCODING=utf-8` y el log se abre en UTF-8. Test de regresión en
  `tests/test_daemon_client.py`.

## [0.10.0] - 2026-07-23

### Added
- **Manejo de texto pegado (paste) en el REPL**: pegar código o texto largo ya
  no dispara el menú de autocompletado de `/comandos` — pasaba porque cualquier
  `/` dentro del contenido pegado activaba `complete_while_typing`. Los pegados
  multilínea o de más de 200 caracteres se colapsan a un placeholder
  (`[Pasted text #1 +12 lines]`) que se expande al texto real recién al enviar
  la línea, igual que en Claude Code. Nuevo `cli/paste.py`, usado por
  `cli/agent_repl.py` y `cli/repl.py`.
- **`uninstall.sh` / `uninstall.ps1`**: desinstalan lo que crean `install.sh`/`install.ps1`
  (el venv aislado en `~/.local/share/deepseekcli` y el comando `deep`). En Windows
  también sacan esa ruta del PATH de usuario (que `install.ps1` agrega directo a la
  variable de entorno); en Linux/macOS no se toca `~/.bashrc`/`~/.zshrc` a mano —
  `~/.local/bin` lo comparten otras herramientas, no es seguro editarlo a ciegas.
  Flag `--purge`/`-Purge` para además borrar `~/.config/deep` (API key, idioma,
  historial); sin ese flag se conserva por si reinstalás después.
- **Workspace remoto vía SSH** (`deep agent --host usuario@servidor -w /ruta/absoluta`):
  el agente puede leer, editar y ejecutar comandos en otra máquina sin instalar `deep`
  ahí, solo con `sshd` corriendo. Auth únicamente por clave/ssh-agent (reusa
  `~/.ssh/config`/`known_hosts`, sin passwords). Nuevo `core/ssh_workspace.py`
  (`SSHConnection` + `SSHPath`, que implementa la misma interfaz que `pathlib.Path`
  usada por el resto del motor). Extra opcional `pip install "deepseek-builder[ssh]"`
  (`paramiko`). Alcance: solo `deep agent`, solo remotos POSIX.
- **Picker interactivo de carpeta remota**: `--host` sin `-w` abre un navegador de
  directorios por texto (arranca en el home remoto; número entra, `..` sube, ruta
  absoluta salta directo, Enter confirma) en vez de exigir de antemano la ruta
  absoluta del proyecto.
- **`deep remote --host usuario@servidor`**: REPL interactivo sobre un workspace
  remoto — mismo loop y `/comandos` que `deep` local (salvo `/scan`/`/show`, que
  dependen del scanner legacy y no están soportados ahí todavía), pero sin
  reconectar en cada turno.
- **Soporte Windows para el backend SSH** (verificado en vivo contra un Win32-OpenSSH
  real): detección automática de SO al conectar (`cmd`/`posix`/`powershell`, esta
  última falla con mensaje claro en vez de comandos rotos), `run_command` arma
  sintaxis `cmd.exe` (`cd /d "..." && ...`), el system prompt le avisa al modelo que
  use `dir`/`type`/`findstr` en vez de `ls`/`grep`/`cat`, y `-w`/el picker aceptan
  rutas nativas (`C:\Users\...`). Fix de encoding: la salida de `run_command` se
  decodifica con el codepage OEM real del sistema (detectado vía registro), no
  UTF-8 — confirmado en vivo que `chcp 65001` no tiene ningún efecto sobre salida
  redirigida/en pipe pese a reportarse como "activo". Límites conocidos documentados
  en el README: `type`/`findstr` sobre contenido UTF-8 (como escriben
  `read_file`/`write_file`) puede mostrarse mal; un `run_command` cortado por
  timeout puede dejar el proceso corriendo del lado Windows.
- **`/remote` en el REPL**: conecta la sesión actual a un workspace SSH pidiendo el
  host y la carpeta paso a paso (mismo picker que `deep remote --host`), para no
  tener que recordar la sintaxis completa del comando. Verificado en vivo con un
  pty real (`pexpect`) — con stdin en pipe (no interactivo) el picker se rompe por
  una interacción conocida entre `prompt_toolkit` y `input()` con lectura adelantada
  de buffer; con una terminal real funciona sin problemas.
- **`/disconnect` (alias `/logout`)**: inverso de `/remote` — cierra la conexión SSH
  y vuelve a trabajar en el directorio local, sin salir de `deep`.
- **i18n para todo lo nuevo de SSH**: `/remote`, `/disconnect`, y el picker de
  carpetas (`core/ssh_workspace.py::browse_remote_directory`) ahora usan `core/i18n.py`
  igual que el resto del REPL — español/inglés según el idioma configurado. Los
  mensajes de error de más bajo nivel de `core/ssh_workspace.py` (fallas de auth,
  host key, etc.) quedan en español, igual que el resto de `core/` (nunca estuvieron
  traducidos, es el mismo criterio que ya usa todo el módulo).
- **Documentación para habilitar SSH del lado remoto** (Linux/macOS/Windows) en el
  README, incluyendo el gotcha real que encontramos con `administrators_authorized_keys`
  en cuentas Administrador de Windows.

### Changed
- **Visibilidad durante esperas largas**: la CLI ya no queda en silencio si una
  llamada al modelo o un `run_command` tardan — muestra un contador de segundos
  transcurridos, y los reintentos por rate-limit/errores de conexión se imprimen en
  pantalla (antes solo iban al debug log).
- `run_command` corre ahora sobre `subprocess.Popen` con polling en vez de
  `subprocess.run`: el timeout se cumple de verdad aunque el comando deje procesos
  huérfanos reteniendo el pipe de stdout/stderr (antes podía colgarse indefinidamente
  en ese caso, sobre todo en Windows).
- **Reorganización de documentación**: `arquitectura.md`, `CHANGELOG.md`,
  `MEJORAS.md`, `PHILOSOPHY.md`, `PLAN.md`, `diferencias.md`/`differences.md` se
  movieron a `doc/`. `README.md`, `LICENSE`, `CODE_OF_CONDUCT.md` y
  `CONTRIBUTING.md` quedan en la raíz (convención de GitHub).

### Fixed
- **`/exit` y `/quit` no cerraban la conexión SSH** en un workspace remoto: al
  no llamar `close()`, el hilo no-daemon de `paramiko` podía dejar el proceso
  colgado tras el mensaje de despedida, forzando a cerrar la terminal a mano.
  Ahora cierran la conexión igual que `/disconnect` antes de salir.

## [0.9.0] - 2026-06-22

Planner adaptativo + conciencia de proyectos existentes (PR #5), con refinamientos.

### Added
- **Planner adaptativo iterativo por archivo**: el build pasó de un solo tiro a
  `plan estructurado → generación por archivo → re-plan → revisión/parche → revisión
  final`, con memoria intra-build (`core/planner.py`, `core/build_state.py`,
  `core/context_builder.py`).
- **Onboarding de proyectos existentes**: comando `scan` que analiza el proyecto y
  cachea su contexto (`core/project_scanner.py`); `.deep/PROJECT.md` editable que el
  CLI respeta en build y update.
- **`scan` + auto-onboarding en el REPL agente-first** (`/scan`). El onboarding es
  **opt-in**: al entrar a un proyecto sin contexto lo detecta y sugiere `/scan`, sin
  disparar la llamada LLM en el arranque (sin costo ni demora sorpresa).

### Changed
- **claudejob usa el plan de Claude como plan estructurado directo**: DeepSeek
  construye exactamente los archivos declarados en `TASKS` sin re-planificar ni
  inventar (honra la regla "no crear archivos fuera de TASKS"). Si un módulo no
  nombra archivos, cae al plan de texto sembrado.

### Fixed
- Resiliencia en el build paralelo y consistencia de `_api_lock`.
- El evaluador final ya no penaliza requisitos fuera del alcance pedido.

## [0.8.1] - 2026-06-21

### Fixed
- **RAG**: se saltea `vendor/` al indexar (proyectos PHP/Composer) y se calculan los
  embeddings por lotes, acotando el pico de RAM; persistencia incremental de vectores
  para no recalcular todo ante una interrupción.

## [0.8.0] - 2026-06-19

Consola bilingüe (español / inglés): apertura a uso internacional.

### Added
- **Interfaz internacionalizada** (`core/i18n.py`): banner, ayuda, prompts y mensajes de
  ambos REPLs se muestran en español o inglés según el idioma elegido. Un **único setting**
  (`language`) controla las respuestas del modelo **y** la interfaz: `es` → consola en
  español; cualquier otro idioma (`en`/`pt`/`zh`/`fr`/`de`) → consola en inglés (base
  internacional), con respuestas del modelo en el idioma elegido.
- **Comando `/lang`** en el REPL agente-first para cambiar de idioma; `config set-lang` del
  REPL clásico ahora también cambia la interfaz. Ambos REPLs preguntan el idioma en el
  primer arranque.
- **`differences.md`**: versión en inglés de `diferencias.md`, enlazadas entre sí.

## [0.7.1] - 2026-06-19

Cierre estable: modelo de embeddings configurable + validación end-to-end.

### Added
- **`DEEP_EMBED_MODEL`**: elige el modelo de embeddings de `fastembed`. Para consultas en
  español conviene uno multilingüe (ej. `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`),
  que mejora notablemente el ranking sobre código en inglés (margen #1 vs #2 de ~0.04 a 0.32).

### Notes
- Validación grande end-to-end: build de una librería de 3 módulos independientes (prompt en
  español) que descompuso en tareas, delegó los módulos en paralelo, generó código en inglés y
  dejó 87 tests en verde vía auto-verify. Todo el stack funcionando junto.
- Se decidió mantener el motor single-shot legacy (`core/system.py`, usado por la PWA y los
  comandos `build`/`claudejob`) y diferir los checkpoints de git, por estabilidad.

## [0.7.0] - 2026-06-19

Control de idioma: describir en tu idioma, obtener código en inglés.

### Added
- **Código en inglés por defecto** sin importar el idioma del pedido: identificadores,
  comentarios, docstrings y mensajes de commit/log en inglés (estándar de industria, facilita
  soporte/reventa). El agente conversa con vos en tu idioma, pero el código va en inglés.
  Configurable con `DEEP_CODE_LANG` (ej. `=español`).
- **Idioma de comentarios independiente** (`DEEP_COMMENT_LANG`): permite código en inglés con
  comentarios/docstrings en otro idioma. Los comentarios referencian los identificadores por su
  nombre real en inglés, sin traducirlos (ej. `getSeller()`/`seller`). Default = `DEEP_CODE_LANG`.
- Validado el camino real de la búsqueda semántica con `fastembed` instalado (embeddings de
  384 dims; rescata coincidencias cross-idioma que BM25 no ve).

## [0.6.0] - 2026-06-19

Refina la escala: búsqueda semántica opcional y autonomía en builds largos.

### Added
- **Búsqueda semántica opcional en `search_code`**: con `pip install "deepseek-builder[semantic]"`
  (fastembed), el índice suma embeddings locales y `search_code` usa score híbrido (BM25 + coseno),
  que además rescata coincidencias cross-idioma (consulta en español sobre código en inglés). Sin
  la extra, sigue funcionando con BM25 puro. El backend es perezoso y enchufable (no importa nada
  pesado al cargar); se apaga con `DEEP_NO_SEMANTIC=1`. Vectores incrementales en `.deep/index/`.
- **Auto-resume en builds largos**: al agotar `max_steps` con tareas abiertas en el plan
  (`.deep/tasks.json`), el agente se auto-reanuda solo (hasta `max_auto_resume=3`) en vez de cortar
  y pedir `continuá` a mano. No aplica a sub-agentes ni cuando no hay plan abierto.

## [0.5.0] - 2026-06-19

Escala a codebases y proyectos grandes con tres mejoras de fondo del agent loop.

### Added
- **RAG en el loop (`search_code`)**: índice BM25 léxico en Python puro (sin dependencias,
  offline) con tokenización code-aware (parte camelCase/snake_case). Ubica "dónde se hace X"
  por relevancia —mejor que grep— y devuelve los fragmentos con `archivo:línea`. Índice
  incremental por fingerprint (mtime+size), persistido en `.deep/index/`. DeepSeek no expone
  embeddings (verificado), así que el scoring queda desacoplado para enchufar `fastembed`
  opcional más adelante. (`core/rag.py`)
- **Sub-agentes en paralelo**: si el agente emite 2+ `spawn_agent` en el mismo turno (partes
  independientes), corren concurrentes (ThreadPoolExecutor, `max_parallel=4`) en vez de
  secuencial. Permisos serializados con lock; los sub-agentes no auto-verifican (evita N
  pytest a la vez) y el padre verifica una sola vez al cerrar con lo que tocaron todos.

### Changed
- **Compactación de contexto fiel** (`core/compaction.py`): ya no pre-trunca cada mensaje a
  1500 chars; usa map-reduce (segmenta, resume y combina) para historiales enormes y un prompt
  estructurado anti-alucinación con `temperature=0` que prohíbe inventar archivos/decisiones y
  exige reportar los tests que fallan como fallos. Reemplaza el resumen one-shot que perdía
  diffs, rutas y resultados (y podía declarar falsamente "tests OK").

## [0.4.0] - 2026-06-18

Salto de calidad estilo Claude Code: el modelo fuerte escribe el código (se revierte
el "truco de tokens"), con diffs visibles, edición quirúrgica y verificación automática.
La premisa: maximizar la calidad sin perderla por ahorrar tokens — DeepSeek ya es barato.

### Changed
- **PRO escribe el código directo** con `write_file`/`edit_file`, en vez de delegar los
  bytes a FLASH. El techo de calidad pasa a ser PRO, no el modelo débil. `generate_code`/
  `apply_edit` (FLASH) quedan como excepción para volumen mecánico de bajo riesgo. System
  prompt reescrito con disciplina de código (seguir convenciones, no inventar APIs, ser
  quirúrgico) y un loop de verificación obligatorio.
- **`apply_edit` quirúrgico**: FLASH devuelve bloques `SEARCH/REPLACE` que se aplican de
  forma determinística, en vez de reescribir el archivo entero (se elimina el drift).

### Added
- **`explore`**: investigación read-only delegada a FLASH. PRO le hace una pregunta sobre
  el código y un mini-agente lector (solo `read_file`/`grep`/`list_dir`/`glob`) devuelve un
  resumen compacto, descargando el contexto caro de PRO sin tocar la calidad.
- **Diffs visibles**: `edit_file`/`write_file`/`apply_edit` muestran el diff real en la
  consola y se lo devuelven a PRO para auto-revisión.
- **Verificación automática**: tras un turno que tocó código, corre los tests del proyecto
  (pytest / `npm test` detectados) y reinyecta el fallo al loop hasta dejarlo en verde
  (máx 2 intentos). Respeta los permisos: en modo plan o remoto (shell bloqueado) no corre.
- **Guard read-before-edit**: editar un archivo no leído en la sesión se bloquea (anti-alucinación).
- FLASH (`generate_code`/`apply_edit`) hereda el `project_context` (DEEP.md) y las reglas.

## [0.3.0] - 2026-06-17

Escala a proyectos grandes con dos patrones de Claude Code: lista de tareas
persistente y subagentes.

### Added
- **Lista de tareas persistente** (`.deep/tasks.json`): el agente descompone el
  trabajo con `write_tasks` y marca el progreso con `update_task`. Se inyecta al
  arrancar, así un build grande sobrevive al límite de pasos, al `continuá` y al
  reinicio. Comando `/tasks` y vista en vivo en la consola.
- **Subagentes** (`spawn_agent`): el agente delega una parte grande y autocontenida
  a un sub-agente con contexto fresco, que devuelve un resumen compacto — el
  orquestador se mantiene liviano. Comparte cliente (telemetría), workspace y
  permisos; con guardas de profundidad (`max_depth`) y aislamiento del plan global
  (los sub-agentes no tocan `.deep/tasks.json`).

Validado en un build real: una API REST en FastAPI (JWT, SQLite, módulos de
usuarios/proyectos/tareas, tests) — 11/11 tareas, 33 tests en verde, ~$0.05 (95%
de prompt cache hits en el orquestador).

## [0.2.0] - 2026-06-17

`deep` evoluciona de un **generador single-shot** a un **agente de programación
estilo Claude Code**, manteniendo la PWA remota y optimizando con el split de
modelos DeepSeek **PRO (decide) / FLASH (construye)**.

### Added
- **Agente con tool calling** (`deep agent`, y el REPL por defecto): loop
  conversacional donde el modelo decide qué herramientas usar, observa el
  resultado e itera hasta terminar — en vez de generar todo en una sola llamada.
- **Herramientas** (`core/tools/`): `read_file`, `write_file`, `edit_file`
  (edición quirúrgica por reemplazo de string), `list_dir`, `glob`, `grep`,
  `run_command`, `generate_code` y `apply_edit`. Seguridad de paths (no se sale
  del workspace) y errores devueltos como texto para que el agente se recupere.
- **Orquestación PRO/FLASH**: PRO orquesta y decide; `generate_code`/`apply_edit`
  delegan la generación de código a FLASH (más barato y rápido). Comparten el
  mismo cliente, así la telemetría suma ambos modelos.
- **REPL agente-first** (`cli/agent_repl.py`): el texto natural va al agente; los
  `/comando` son slash commands (`/init`, `/mode`, `/model`, `/cost`, `/clear`,
  `/rules`, `/skills`, `/skill`) + passthrough de los comandos legacy.
- **`DEEP.md`** — contexto de proyecto jerárquico (global + del proyecto),
  inyectado como instrucciones autoritativas. `/init` explora el proyecto y lo
  escribe automáticamente.
- **Permisos por modo** (`ask` / `auto` / `plan` / `yolo`) con `/mode`, y la
  opción `a` en el prompt para no volver a preguntar en toda la sesión.
- **PWA con agente en streaming**: endpoint `/api/agent` (SSE) que muestra la
  actividad de herramientas en vivo, con toggle 🤖 en el front. Permiso remoto
  seguro (shell bloqueado salvo `DEEP_REMOTE_SHELL=1`).
- **Compactación de contexto** automática para builds largos (resume el trabajo
  previo con FLASH sin romper los grupos de tool calls).
- **Telemetría de costo por modelo** + aprovechamiento del **prompt caching** de
  DeepSeek (visible en `/cost`).
- **`deep claudejob`** — flujo opcional donde Claude (u otro arquitecto externo)
  planifica y DeepSeek construye y corrige. Un solo archivo fuente (`.deep/job.md`)
  con secciones `PLAN`/`RULES`/`TASKS`; DeepSeek construye módulo por módulo usando
  el plan de Claude y se saltea su propia fase de planificación. Subcomandos:
  `--init` (plantilla; `--force` regenera y guarda copia `.bak`), `--review`
  (vuelca estado + formato para Claude) y `--fix <review.md>` (aplica las
  correcciones de Claude). El estado de cada módulo se guarda en
  `.deep/claudejob/state/`. No modifica el comportamiento de `deep build`.
- Persistencia del historial de chat entre sesiones.
- `config set-lang` — idioma preferido de las respuestas, persistido.

### Changed
- Modelos por defecto migrados a `deepseek-v4-pro` / `deepseek-v4-flash`. Los
  anteriores `deepseek-chat` / `deepseek-reasoner` se deprecan el 2026-07-24 y se
  remapean automáticamente.
- `deep` sin argumentos ahora abre el **REPL agente-first**; el REPL clásico sigue
  disponible con `DEEP_CLASSIC_REPL=1`.

### Fixed
- **PWA — streaming**: el middleware `log_requests` reinyectaba `request._receive`,
  lo que rompía `StreamingResponse` (SSE) y, según la versión de Starlette, también
  los handlers normales (`Unexpected message received: http.request`). Ahora no
  consume el body. Mejora la estabilidad de toda la PWA.
- **Escritura de archivos generados** (`core/writer.py`): el extractor exigía bloques
  con fences ```` ``` ````, pero el modelo emite los archivos como `### archivo: ruta`
  seguido de código crudo. Como consecuencia, algunos `build` no escribían ningún
  archivo (solo `RESPONSE.md`), o tomaban encabezados de sección de un README
  (`Instalación`, `Uso`, `Tests`) como nombres de archivo. Ahora la extracción se
  delimita por los marcadores `### archivo:` y conserva los fences internos del
  contenido. Afecta a todos los comandos que escriben archivos, no solo `claudejob`.
- Crash en la validación posterior al build (`core/postcheck.py` llamaba a
  `FileWriter._extract_named_blocks` sin instancia); ahora es `@staticmethod`.

## [0.1.3]

### Added
- Instalación de la PWA vía Tailscale (HTTPS) y túnel con cloudflared.
- Chequeo de actualización al iniciar.

### Fixed
- `prompt_toolkit` pasa a ser dependencia requerida.
- Flechas e historial habilitados en el modo REPL básico.
- Autodetección de puerto libre en `deep serve`.

## [0.1.1]

### Fixed
- Metadatos de `pyproject.toml` para compatibilidad con PyPI.
- Anchors HTML en los badges del README para evitar problemas de parseo de URL.

## [0.1.0]

### Added
- Primera versión open source: pipeline de generación, heurísticas de evaluación
  y validación del proyecto generado.

[Unreleased]: https://github.com/cynchro/deepseekCLI/compare/v0.9.0...HEAD
[0.9.0]: https://github.com/cynchro/deepseekCLI/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/cynchro/deepseekCLI/compare/v0.8.0...v0.8.1
[0.3.0]: https://github.com/cynchro/deepseekCLI/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/cynchro/deepseekCLI/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/cynchro/deepseekCLI/compare/v0.1.1...v0.1.3
[0.1.1]: https://github.com/cynchro/deepseekCLI/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/cynchro/deepseekCLI/releases/tag/v0.1.0
