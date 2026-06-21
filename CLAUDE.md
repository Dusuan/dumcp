# CLAUDE.md — DejaBug

> Este archivo vive en la raíz del repo. Claude Code lo lee automáticamente al arrancar.
> Hackathon: UC Berkeley AI Hackathon 2026. Deadline: Jun 21, 2026 @ 11:00am PDT.

## Qué es esto

DejaBug es un "Stack Overflow para agentes de IA": un MCP server que cualquier instancia de
Claude Code puede consultar cuando se topa con un error. Si el error (o uno muy similar) ya
fue resuelto antes, DejaBug regresa la solución guardada y Claude la aplica al instante en
vez de debuggear desde cero. Si es un error nuevo, Claude lo resuelve (solo o con ayuda
humana) y DejaBug guarda el trace + la solución para la próxima vez.

La metáfora del proyecto es "déjà vu": la segunda vez que un agente ve un bug que ya vio
antes (en este repo o en cualquier otro proyecto que use DejaBug), lo resuelve en segundos.

## Regla de oro: este repo es código NUEVO

**Está prohibido copiar/pegar código de otros repos previos (incluyendo otros hackathons).**
Las reglas del hackathon descalifican proyectos con código preexistente. Puedes traer
*conocimiento* y patrones que ya conoces, pero todo el código de este repo se escribe
durante el evento. Si en algún punto vas a copiar un archivo de otro proyecto, detente y
avisa al humano.

## Arquitectura

```
Claude Code agent
      |  busca/guarda fix (llamadas MCP)
      v
MCP server (DejaBug) ----> Redis (vector memory: embeddings + soluciones)
      ^                |
      |                +--> Arize (traces + evals: hit rate, tiempo de resolución)
   Sentry
(errores reales capturados en la app demo)
```

- **mcp-server/** — Python, expone 3 tools vía MCP SDK (`search_similar_errors`,
  `record_error`, `mark_solution_success`). Es el cerebro del sistema.
- **Redis** — Redis Stack con RediSearch (vector index). Guarda cada error como:
  trace crudo, firma normalizada, embedding (384-dim, `all-MiniLM-L6-v2` local, sin costo
  ni dependencia de red), solución, conteo de éxitos, timestamp.
- **Sentry** — instrumentado en la app demo (y opcionalmente en el propio mcp-server) para
  capturar excepciones reales con stack traces de verdad, no simulados.
- **Arize** (Phoenix, open source de Arize) — traza cada llamada al MCP server como spans,
  y corre un eval simple (¿la solución recuperada de verdad arregló el bug? sí/no) para
  poder mostrar métricas de hit-rate y tiempo ahorrado.
- **dashboard/** — frontend simple (Diego) que muestra el feed de errores+soluciones en
  vivo y las métricas de Arize. No es crítico para que el sistema funcione, es para la demo.

## Comportamiento esperado del agente (dogfooding)

Mientras trabajas en este mismo repo, si te topas con un error de verdad (un comando falla,
un test truena, un import no existe):

1. Antes de debuggear desde cero, llama a `search_similar_errors` con el trace.
2. Si hay match con similitud alta, aplica esa solución primero y dile al humano "ya había
   visto esto, aplicando fix conocido".
3. Si no hay match, resuelve el problema normalmente (tú solo o preguntando al humano).
4. Una vez resuelto, llama a `record_error` + `mark_solution_success` para guardar el fix.

Esto no es solo buena práctica — es la funcionalidad central del proyecto funcionando sobre
sí misma, y es un punto fuerte para la demo ("hasta nuestro propio entorno de desarrollo usa
DejaBug para recordar sus fixes").

## Contratos de los MCP tools

```jsonc
// search_similar_errors
// input
{ "trace": "string (stack trace o mensaje de error crudo)", "language": "string opcional" }
// output
{
  "matches": [
    {
      "error_id": "string",
      "similarity": 0.0,
      "solution": "string",
      "success_count": 0,
      "last_seen": "ISO8601"
    }
  ]
}

// record_error
// input
{ "trace": "string", "language": "string opcional", "sentry_issue_id": "string opcional" }
// output
{ "error_id": "string" }

// mark_solution_success
// input
{ "error_id": "string", "solution": "string", "success": true }
// output
{ "ok": true }
```

Normaliza el trace antes de embeber (quita nombres de variables, números de línea, rutas
absolutas de archivo) para que errores estructuralmente iguales en archivos distintos hagan
match. Esa normalización es el corazón técnico del proyecto — no la simplifiques de más.

## Variables de entorno (`.env`, nunca lo subas al repo)

```
REDIS_URL=
SENTRY_DSN=
SENTRY_API_TOKEN=
SENTRY_ORG_SLUG=
SENTRY_PROJECT_SLUG=
ARIZE_SPACE_KEY=        # solo si usas Arize AX cloud en vez de Phoenix local
ARIZE_API_KEY=
ANTHROPIC_API_KEY=
```

Incluye un `.env.example` con estas llaves vacías. Nunca hagas commit de `.env` real.

## Stack técnico y por qué

- **Python** para mcp-server (SDK oficial de MCP + redis-py + sentence-transformers +
  sentry-sdk + arize-phoenix). Todo corre local salvo Redis Cloud y Sentry.
- **Embeddings locales** (`all-MiniLM-L6-v2` vía `sentence-transformers`) en vez de un API
  de embeddings pagado — es rápido, gratis, determinístico, y no depende de internet en
  pleno demo en vivo. Esto es importante: la confiabilidad del demo en vivo pesa más que
  usar el embedding "más fancy".
- **Dashboard**: HTML+JS simple o React mínimo con Vite. Nada de Next.js — no hay tiempo
  para SSR ni build complejo. Un solo archivo HTML con fetch a un endpoint REST simple
  (FastAPI) que envuelve las queries a Redis es suficiente y rápido de hacer.

## Comandos

```bash
# levantar Redis Stack local (si no usas Redis Cloud)
docker run -d --name redis-stack -p 6379:6379 redis/redis-stack-server:latest

# instalar deps del mcp-server
cd mcp-server && pip install -r requirements.txt

# correr el mcp-server standalone para pruebas
python mcp-server/server.py

# registrar el MCP server en Claude Code (desde la raíz del repo)
claude mcp add dejabug -- python mcp-server/server.py

# levantar Arize Phoenix local (UI en localhost:6006)
python -m phoenix.server.main serve
```

## Qué NO hacer

- No hardcodear API keys ni DSNs en el código — todo vive en `.env`.
- No depender de que el demo en vivo tenga internet perfecto para la parte de embeddings
  (por eso son locales).
- No construir autenticación de usuarios, multi-tenant, ni nada que no sea necesario para
  la demo de 3 minutos.
- No sobre-diseñar el dashboard — funcionalidad del MCP server > pulido visual, en ese
  orden de prioridad si el tiempo aprieta.
- No reusar código de otros repos (ver "Regla de oro" arriba).

## Pitch de una línea (para Devpost / booth)

"DejaBug le da a los agentes de IA memoria de errores compartida: la primera vez que un
bug aparece, Claude lo resuelve; la segunda vez, en cualquier proyecto, lo reconoce y lo
arregla en segundos."
