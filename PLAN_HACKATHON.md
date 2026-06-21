# Plan de batalla — DejaBug (UC Berkeley AI Hackathon 2026)

Tiempo estimado total: ~7.5–8h de trabajo efectivo entre 2 personas, dejando colchón
dentro de las ~13h que quedan. Cada fase tiene su explicación, lo que TÚ tienes que hacer
como humano (con tutorial), y el mega-prompt para pegarle a Claude Code.

**Prioridad si el tiempo aprieta**: Fases 0–3 son innegociables (sin ellas no hay proyecto
submittable). Fase 4 (Arize) y Fase 5-frontend son las primeras que se pueden recortar sin
matar la submission. Fase 6 (demo + Devpost) nunca se recorta — sin eso no hay submission,
sin importar qué tan bueno esté el código.

---

## Fase 0 — Cuentas, credenciales y esqueleto del repo (objetivo: 45 min)

### Explicación
Antes de que Claude Code escriba una línea, necesitas las llaves de los servicios y el
repo inicializado. Esto es 100% trabajo humano — no se delega.

### Lo que tienes que hacer tú

1. **Repo nuevo** (no el de El Mercadito de AI): `gh repo create dejabug --private` o
   créalo desde GitHub.com. Clónalo local.
2. **Redis Cloud**: ve al booth de Redis o a redis.io/cloud, crea una cuenta free/con el
   crédito del sponsor, y crea una database con el módulo **RediSearch** habilitado (es el
   default en Redis Cloud nuevo, pero confírmalo — sin esto no hay vector search). Copia el
   `REDIS_URL` (formato `redis://default:<password>@<host>:<port>`).
3. **Sentry**: crea cuenta en sentry.io (o usa el código del booth), crea un proyecto tipo
   Python. Copia el `SENTRY_DSN` desde Settings → Client Keys. Para el API token (lo
   necesitas para leer issues vía API, no solo para reportarlos), ve a Settings → Auth
   Tokens → crea uno con scope `project:read`.
4. **Arize**: revisa en el booth de Arize qué cuentan como "uso de Arize" para el prize —
   si tienen un código de Arize AX (cloud) úsalo y guarda `ARIZE_SPACE_KEY` / `ARIZE_API_KEY`.
   Si no, **Arize Phoenix** (open source, mismo fabricante, corre local con
   `pip install arize-phoenix`) cuenta igual y es más confiable para el demo en vivo porque
   no depende de internet.
5. **Claude Code**: confirma que tienes `ANTHROPIC_API_KEY` con crédito (de los tokens que
   ya tienen) exportado en tu shell o en `.env`.
6. Crea `.env` en la raíz con todas las llaves de la sección "Variables de entorno" del
   `CLAUDE.md`, y un `.env.example` sin valores reales.
7. Copia el archivo `CLAUDE.md` (el que te di aparte) a la raíz del repo nuevo.
8. Divide roles: tú (Diego) — dashboard, Sentry, demo script, booth/Devpost. Juan —
   mcp-server, Redis, Arize. (Mismo patrón que en Mercadito, ya les funcionó.)

### Mega-prompt para Claude Code

```
Estamos en la raíz de un repo nuevo y vacío para un hackathon. Ya existe un archivo
CLAUDE.md en la raíz — léelo completo primero, es tu fuente de verdad para arquitectura,
convenciones y reglas del proyecto.

Tu tarea ahora es solo el esqueleto, NO implementación todavía:

1. Crea la estructura de carpetas: mcp-server/, dashboard/, demo-app/, .claude/
2. Crea mcp-server/requirements.txt con: mcp, redis, sentence-transformers, sentry-sdk,
   arize-phoenix, python-dotenv, fastapi, uvicorn
3. Crea un .gitignore apropiado para Python + Node (incluye .env, __pycache__, node_modules,
   *.pyc, .venv)
4. Crea .env.example con las llaves listadas en CLAUDE.md (sin valores)
5. Crea un README.md inicial con el pitch de una línea (está en CLAUDE.md) y un diagrama
   ASCII simple de la arquitectura
6. Inicializa un virtualenv de Python en mcp-server/ e instala las dependencias

No implementes lógica de negocio todavía. Cuando termines, dame un resumen de la
estructura creada.
```

---

## Fase 1 — Núcleo del MCP server + memoria vectorial en Redis (objetivo: 1.5h)

### Explicación
Esta es la fase más importante técnicamente. Aquí se implementan los 3 tools del MCP
server y la lógica de normalización de errores + embeddings + búsqueda vectorial en Redis.
Si esta fase sale bien, el resto es relativamente mecánico.

### Lo que tienes que hacer tú

1. Verifica que el `REDIS_URL` de Fase 0 funciona: `redis-cli -u $REDIS_URL ping` debe
   regresar `PONG`.
2. Mientras Claude Code trabaja, prepara 3–4 "errores clásicos" para usar después en el
   demo (ejemplos: `KeyError` por env var mal nombrada, race condition en un `async`,
   import circular, índice fuera de rango en un loop). Apunta el stack trace exacto de
   cada uno corriendo el código roto tú mismo — los vas a necesitar en Fase 5.
3. Revisa el código que Claude Code genera para `mcp-server/server.py` — en particular la
   función de normalización de traces, es el corazón técnico del proyecto y vale la pena
   que la entiendas bien para poder explicarla a los jueces.

### Mega-prompt para Claude Code

```
Ahora implementa el mcp-server completo siguiendo los contratos de tools definidos en
CLAUDE.md (search_similar_errors, record_error, mark_solution_success).

Requisitos:

1. mcp-server/embeddings.py — función normalize_trace(raw_trace: str) -> str que limpia
   el trace: quita números de línea, rutas absolutas de archivo, direcciones de memoria,
   nombres de variables específicos (reemplázalos por placeholders genéricos tipo VAR),
   pero conserva el tipo de excepción y la estructura del error. Después una función
   embed_trace(normalized: str) -> list[float] usando sentence-transformers con el modelo
   all-MiniLM-L6-v2 (cárgalo una sola vez a nivel módulo, no en cada llamada).

2. mcp-server/redis_store.py — funciones para:
   - crear el índice vectorial en Redis (RediSearch, HNSW, COSINE distance, dimensión 384)
     si no existe, idempotente
   - guardar un error (trace crudo, trace normalizado, embedding, solución, success_count,
     timestamp, sentry_issue_id opcional)
   - buscar los top-k errores más similares por embedding (KNN search), regresando
     similarity score
   - actualizar success_count de una solución existente

3. mcp-server/server.py — el MCP server en sí (usa el SDK oficial de Python `mcp`),
   exponiendo los 3 tools con los schemas EXACTOS de CLAUDE.md. Cada tool debe:
   - search_similar_errors: normalizar + embeber el trace de entrada, buscar en Redis,
     regresar matches con similarity >= 0.75 (umbral configurable), máximo 3 resultados
   - record_error: normalizar + embeber + guardar en Redis, regresar error_id (uuid)
   - mark_solution_success: actualizar el registro en Redis con la solución final y bump
     de success_count si success=true

4. Escribe un script mcp-server/test_manual.py que simule el flujo completo: registra 2
   errores distintos, busca uno similar a uno de ellos, y verifica que el match correcto
   sale primero. Corre este script y muéstrame el output.

No toques nada de Sentry, Arize, ni el dashboard todavía — solo el núcleo MCP+Redis.
Al terminar, registra el MCP server en Claude Code con `claude mcp add` y dime el comando
exacto que usaste para que yo lo replique en mi máquina.
```

---

## Fase 2 — Que Claude Code use DejaBug automáticamente (objetivo: 1h)

### Explicación
De nada sirve tener el MCP server si Claude Code no lo consulta de forma confiable. La
señal más fuerte para el demo es que esto pase *solo*, sin que el humano tenga que pedirlo
cada vez. Hay dos capas: (a) instrucciones de comportamiento en CLAUDE.md (ya las tienes),
y (b) opcionalmente un hook determinístico que dispare la consulta automáticamente cuando
un comando de bash falla, para no depender 100% de que el modelo "se acuerde".

### Lo que tienes que hacer tú

1. Confirma que el MCP server quedó registrado (`claude mcp list` debe mostrar `dejabug`).
2. Decide si quieres el hook determinístico (recomendado si hay tiempo, da más
   confiabilidad en vivo) o confiar solo en las instrucciones de CLAUDE.md (más rápido de
   hacer, un poco más arriesgado en demo).
3. Prueba tú mismo: corre un comando que falle a propósito dentro de una sesión de Claude
   Code y observa si efectivamente llama a `search_similar_errors` antes de ponerse a
   debuggear.

### Mega-prompt para Claude Code

```
Vamos a hacer que el uso de DejaBug sea lo más automático posible dentro de Claude Code.

1. Crea un hook de Claude Code en .claude/hooks/ tipo PostToolUse para la tool Bash: si el
   exit code del comando es distinto de cero, el hook debe imprimir un mensaje recordatorio
   fuerte en stdout indicando "DejaBug: este comando falló, consulta search_similar_errors
   con el stderr antes de debuggear desde cero" — esto no llama al MCP directamente (los
   hooks no tienen acceso al modelo) pero refuerza la instrucción justo en el momento que
   importa, además de lo que ya dice CLAUDE.md.

2. Revisa el .claude/settings.json (o donde corresponda) para registrar este hook
   correctamente.

3. Crea un escenario de prueba simple: un script Python con un bug típico (ej. división
   por cero o KeyError), córrelo, deja que falle, y documenta en un archivo
   TESTING_NOTES.md si el flujo "falla -> hook avisa -> Claude consulta MCP -> Claude
   arregla -> Claude guarda solución" ocurrió de principio a fin. Si algo no disparó solo,
   anótalo para que lo ajustemos.

No hagas cambios al mcp-server en esta fase, solo a la capa de Claude Code.
```

---

## Fase 3 — Sentry: errores reales entrando al sistema (objetivo: 1h)

### Explicación
Hasta aquí DejaBug funciona con errores que el propio Claude Code encuentra. Sentry le da
una segunda fuente: errores de una app real corriendo, exactamente el caso de uso para el
que existe Sentry. Esto también es lo que hace que el track de "Best Use of Sentry API"
tenga sentido — no es Sentry de adorno, es la fuente real de datos.

### Lo que tienes que hacer tú

1. Confirma `SENTRY_DSN`, `SENTRY_API_TOKEN`, `SENTRY_ORG_SLUG`, `SENTRY_PROJECT_SLUG`
   están en tu `.env`.
2. Después de que Claude Code instrumente la demo-app, corre el script de bugs de prueba
   y ve a tu dashboard de Sentry para confirmar que los eventos están llegando de verdad
   (no simulados) — esto es importante para poder decirle a los jueces "esto es Sentry
   real, no mockeado".

### Mega-prompt para Claude Code

```
Vamos a integrar Sentry como fuente real de errores para DejaBug.

1. demo-app/ — crea una app Python pequeña (Flask o FastAPI) con 3-4 endpoints que
   contienen bugs intencionales pero realistas (no absurdos): un KeyError por variable de
   entorno mal nombrada, un IndexError en un loop con un edge case, un TypeError por
   comparar tipos incompatibles, y una race condition simple en código async. Instrumenta
   esta app con sentry-sdk usando SENTRY_DSN del .env, capturando excepciones automáticas.

2. mcp-server/sentry_bridge.py — una función fetch_recent_sentry_issues() que use la API
   REST de Sentry (GET /api/0/projects/{org}/{project}/issues/) para traer los issues más
   recientes no resueltos, extraer el stack trace de cada uno, y para cada uno: llamar a
   search_similar_errors internamente. Si hay match de alta similitud, marca el issue como
   "fix conocido disponible" (puede ser solo un print/log por ahora, no hace falta resolver
   automáticamente el issue en Sentry todavía). Si no hay match, queda pendiente.

3. Agrega un script mcp-server/sentry_poll.py que corra fetch_recent_sentry_issues() en un
   loop cada N segundos (configurable, default 15s) — esto es lo que vas a tener corriendo
   de fondo durante la demo en vivo para que se vea el flujo "Sentry captura -> DejaBug
   reconoce" en tiempo real.

4. Corre la demo-app, dispara los 3-4 bugs manualmente (con curl o un script), y confirma
   que aparecen en el dashboard de Sentry real. Pégame screenshot o describe qué viste.
```

---

## Fase 4 — Arize: métricas que cuentan la historia (objetivo: 1h)

### Explicación
Arize no es solo para cumplir el track — te da el material visual para demostrar que el
sistema realmente mejora con el tiempo (que es justo el punto del proyecto). La métrica
que más vale la pena mostrar: tiempo de resolución la primera vez que aparece un error vs.
la segunda vez que aparece (debería bajar de minutos a segundos).

### Lo que tienes que hacer tú

1. Decide Phoenix local vs Arize AX cloud (ver Fase 0, punto 4).
2. Si usas Phoenix: corre `python -m phoenix.server.main serve` y ten esa pestaña abierta
   durante todo el desarrollo — ahí vas a ver las trazas acumularse, útil para debug y para
   el demo.
3. Para el demo, vas a necesitar correr el mismo bug dos veces (primera vez sin caché,
   segunda vez con caché) para que la gráfica de "antes/después" tenga sentido — anota esto
   para el guion del demo (Fase 5).

### Mega-prompt para Claude Code

```
Vamos a instrumentar el mcp-server con Arize Phoenix para tracing y evals.

1. mcp-server/tracing.py — configura arize-phoenix (usando OpenInference instrumentation)
   para que cada llamada a search_similar_errors, record_error y mark_solution_success
   genere un span con: nombre del tool, duración, y atributos relevantes (similarity score
   en búsquedas, hit/miss, error_id).

2. Agrega timing real: mide el tiempo desde que se reporta un error hasta que se marca como
   resuelto (mark_solution_success), y guárdalo como atributo del span. Esto es lo que
   después convertimos en la gráfica "tiempo de resolución: primera vez vs. déjà vu".

3. Crea un eval simple en mcp-server/evals.py: cuando hay un match de search_similar_errors
   con similarity alta, después de aplicar la solución, registra si funcionó o no
   (success=true/false que ya viene de mark_solution_success) como score del eval. Esto te
   da una métrica de "% de fixes recuperados de memoria que funcionaron sin modificación".

4. Crea mcp-server/metrics_export.py con una función que calcule y regrese como JSON:
   - cache hit rate (% de búsquedas con match >= umbral)
   - tiempo promedio de resolución cuando hubo cache hit vs. cuando no
   - número total de errores únicos en memoria
   Esta función la va a consumir el dashboard de Diego en la Fase 5.

Verifica que las trazas SÍ aparecen en la UI de Phoenix (localhost:6006) corriendo el
test_manual.py de la Fase 1 de nuevo. Confírmame que las ves.
```

---

## Fase 5 — Repo de demo + dashboard (objetivo: 1.5h)

### Explicación
Esta fase junta todo en algo que se pueda ver y mostrar en 3 minutos. El dashboard no
necesita ser bonito, necesita contar la historia rápido: "aquí está el error, aquí está
cómo lo resolvimos, aquí está la segunda vez que lo vio y lo resolvió solo".

### Lo que tienes que hacer tú (Diego)

1. Define el guion de 3 escenas del demo (lo escribes tú con ayuda de Claude si quieres,
   pero la narrativa la decides tú porque tú haces el pitch):
   - Escena 1: bug nuevo, Claude lo debuggea normal, se guarda en DejaBug.
   - Escena 2: el "mismo" bug en otro archivo/contexto, DejaBug lo reconoce al instante.
   - Escena 3: dashboard mostrando la métrica de tiempo ahorrado + Sentry real + Arize real
     en pantalla simultáneamente.
2. Pre-siembra Redis con 1-2 errores ya resueltos ANTES de la demo en vivo (corriendo
   record_error + mark_solution_success manualmente) para que el "déjà vu" del demo no
   dependa de que algo se grabó bien en el momento — reduce el riesgo de que algo falle en
   vivo frente a los jueces.
3. Prueba el flujo completo end-to-end al menos 2 veces tú mismo antes de grabar/presentar.

### Mega-prompt para Claude Code

```
Vamos a construir el dashboard y dejar todo listo para demo.

1. dashboard/ — un dashboard simple (HTML + JS vanilla, sin framework pesado, servido por
   FastAPI desde mcp-server/api.py) con 3 secciones:
   - Feed en vivo de errores registrados (trace normalizado, solución, success_count,
     timestamp) ordenado por más reciente, que se refresca cada pocos segundos (polling
     simple, no hace falta websockets)
   - Las métricas de metrics_export.py (Fase 4) como números grandes + una gráfica de
     barras simple (tiempo de resolución: primer encuentro vs. déjà vu) usando Chart.js
   - Un indicador de "Sentry: conectado" y "Arize: trazando" con un check verde si las
     conexiones están vivas

2. mcp-server/api.py — un FastAPI mínimo que expone endpoints REST que el dashboard
   consume: GET /errors (lista desde Redis), GET /metrics (de metrics_export.py), GET
   /health (status de Redis/Sentry/Arize).

3. demo-app/seed_demo_data.py — un script que yo voy a correr a mano ANTES del demo en
   vivo: registra 1-2 errores ya "resueltos" en Redis directamente (sin pasar por todo el
   flujo de Sentry) para tener algo de historial visible desde el arranque del dashboard.

4. Escribe demo-app/demo_script.md con los comandos EXACTOS, en orden, que voy a correr
   en vivo para las 3 escenas del guion (bug nuevo -> mismo bug en otro lado -> dashboard
   con métricas). Que sea copy-paste, sin ambigüedad, para no improvisar en el escenario.

Corre todo el flujo end-to-end tú mismo y dime si encontraste algún punto de fricción.
```

---

## Fase 6 — Devpost, video y submission (objetivo: 1h, no se recorta)

### Explicación
Un proyecto increíble sin submission completa no gana nada. Esta fase es 100% tuya
(Diego), apóyate en Claude solo para redactar texto, no para tomar decisiones de último
minuto sobre el producto.

### Lo que tienes que hacer tú

1. Graba el video de demo (≤3 min para algunos tracks como el de UFB, pero generalmente
   sin límite estricto salvo donde se indique — revisa cada track específico al que
   apliques). Sigue el guion de Fase 5.
2. En la descripción de Devpost, menciona EXPLÍCITAMENTE cada sponsor tech usado: Claude
   (Claude Code de principio a fin), Redis (vector search para memoria de agentes), Sentry
   (captura real de errores), Arize (observability/evals). Esto es lo que hace que el
   proyecto aparezca correctamente etiquetado para cada track — no asumas que los jueces
   van a inferirlo del código.
3. Sube el repo de GitHub (público o con acceso a los jueces, según las reglas) e incluye
   una imagen del proyecto (screenshot del dashboard funcionando).
4. Marca explícitamente en el formulario de submission los tracks a los que aplicas: Best
   Use of Claude, Best Use of Redis ("Using Redis Beyond Caching"), Best Use of Sentry API,
   Best Use of Arize, y los genéricos (Most Technical Hack, Best Use of The Token Company —
   este último no requiere integración extra, solo que el proyecto sea bueno y usen Claude
   Code, revisa los criterios al momento de aplicar).
5. Doble check final: ¿el repo tiene commits SOLO de este fin de semana? Confírmalo antes
   de submittear — es motivo de descalificación si no.

### Mega-prompt para Claude Code (apoyo de redacción, no de producto)

```
Ayúdame a escribir el texto de Devpost para DejaBug. Necesito:

1. Un "inspiration" de 2-3 líneas: por qué construimos esto (la frustración de que cada
   agente de IA debuggea desde cero el mismo error que otro agente ya resolvió).
2. Un "what it does" de un párrafo, claro para alguien no técnico.
3. Un "how we built it" que mencione explícitamente: Claude Code para todo el desarrollo,
   MCP server custom como orquestador, Redis con vector search como memoria, Sentry para
   captura real de errores, Arize Phoenix para observability y evals.
4. Un "challenges we ran into" honesto (no le des spin de marketing, escribe los problemas
   técnicos reales que tuvimos durante las fases anteriores — revisa TESTING_NOTES.md y
   los mensajes de esta sesión para encontrarlos).
5. Un "what's next" de 2-3 líneas sobre hacia dónde llevaríamos esto después del hackathon.

Mantén todo conciso — los jueces leen muchas submissions, no quieras impresionar con
longitud.
```

---

## Notas finales

- **Track "Best Use of The Token Company"** y categorías genéricas como Most Technical
  Hack o Hacker's Choice no necesitan trabajo adicional — se ganan (o no) con la calidad
  general del proyecto y de la presentación, no con una integración específica. No gastes
  tiempo de desarrollo en ellas, solo asegúrate de que el Devpost y el demo estén pulidos.
- Si el tiempo se pone crítico, el orden de recorte es: dashboard bonito > Arize > hook
  determinístico de Fase 2 > nunca recortes Fase 6.
- Guarda 30-45 min de colchón antes del deadline de las 11:00am para problemas de último
  minuto en el submission form de Devpost (sube de más, no de menos).
