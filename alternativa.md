# Ejecucion con Skills — RAG Multi-Dominio

> Prompts potenciados con las skills de `habilidades.md` para cada tarea del proyecto.
> Cada prompt combina la tarea de `especificacion.md` con las skills que mejoran su resultado.

---

## Que cambia al usar skills?

Sin skills, el agente genera codigo funcional basado en su conocimiento general. Con skills instaladas, el agente aplica reglas especificas de la industria: patrones de FastAPI verificados, convenciones de Python moderno de Trail of Bits, las 29 reglas oficiales de Redis, optimizaciones de React contra re-renders, y disciplina TDD estricta. El codigo resultante es mas robusto, mas seguro y mas mantenible desde el primer intento.

---

## Paso previo: Instalar las skills

Antes de ejecutar los prompts, instala todas las skills. Copia y pega este bloque completo en tu terminal:

```bash
# Metodologia
npx cc-sdd@latest --claude

# Backend Python
npx skills add https://github.com/wshobson/agents --skill fastapi-templates
npx skills add https://github.com/sickn33/antigravity-awesome-skills --skill python-development-python-scaffold
npx skills add https://github.com/trailofbits/skills --skill modern-python
npx skills add https://github.com/wshobson/agents --skill async-python-patterns

# Redis
npx skills add https://github.com/redis/agent-skills --skill redis-development

# Frontend React
npx skills add https://github.com/sergiodxa/agent-skills --skill frontend-react-best-practices
npx skills add https://github.com/gohypergiant/agent-skills --skill react-best-practices
npx skills add https://github.com/anthropics/skills --skill frontend-design

# Testing
npx skills add https://github.com/manutej/luxor-claude-marketplace --skill pytest-patterns
npx skills add https://github.com/obra/superpowers --skill test-driven-development
npx skills add https://github.com/anthropics/skills --skill webapp-testing

# Seguridad
npx skills add https://github.com/hieutrtr/ai1-skills --skill code-review-security
npx skills add https://github.com/sickn33/antigravity-awesome-skills --skill security-scanning-security-sast

# DevOps
npx skills add https://github.com/jeffallan/claude-skills --skill devops-engineer
```

---

## Fase 1: Infraestructura y Configuracion

### Tarea 1.1 — Scaffold del proyecto backend

**Skills activas**: cc-sdd, fastapi-templates, python-development-python-scaffold, modern-python

```
Lee especificacion.md seccion 1.5 (Estructura de Directorios) y seccion 4 Tarea 1.1.

Usa la skill cc-sdd para verificar que la tarea tiene especificacion antes de implementar.
Usa la skill python-development-python-scaffold para generar el pyproject.toml con uv,
Ruff como linter/formatter, y pytest con soporte asyncio.
Usa la skill fastapi-templates para estructurar main.py con el patron de app factory,
CORS middleware, y el endpoint GET /health.
Usa la skill modern-python para asegurar Python 3.11+, tipado estricto y layout src/.

Crea estos archivos:
- backend/pyproject.toml
- backend/app/__init__.py
- backend/app/main.py
- backend/app/settings.py

Criterios de completitud:
- uvicorn app.main:app arranca sin error
- GET /health retorna {"ok": true}
- Ruff no reporta errores
- El pyproject.toml tiene todas las dependencias del proyecto:
  fastapi, uvicorn, langchain, langgraph, chromadb, redis, pydantic, pypdf
```

---

### Tarea 1.2 — Clientes de infraestructura (Chroma, Redis, Ollama)

**Skills activas**: fastapi-templates, redis-development, async-python-patterns, modern-python

```
Lee especificacion.md Tarea 1.2 y arquitectura.md seccion 5 (Vista de Componentes,
capa de infraestructura).

Usa la skill fastapi-templates para implementar el patron de Dependency Injection
con Depends() de FastAPI para cada cliente.
Usa la skill redis-development para configurar el cliente Redis con connection pooling,
naming conventions correctas para las claves, y manejo de reconexion.
Usa la skill async-python-patterns para implementar clientes asincrono-compatibles
con context managers async donde corresponda.
Usa la skill modern-python para tipado estricto con type hints en todas las funciones.

Crea estos archivos:
- backend/app/infra/__init__.py
- backend/app/infra/chroma.py    -> get_chroma_client(), get_or_create_collection(domain_id)
- backend/app/infra/redis.py     -> get_redis()
- backend/app/infra/ollama.py    -> get_llm(), get_embeddings()

Criterios de completitud:
- Importar cada modulo sin error
- get_or_create_collection("test") crea una coleccion en Chroma
- get_redis().ping() retorna True
- get_llm() retorna un objeto ChatOllama funcional
```

---

### Tarea 1.3 — Registro de dominios y archivos YAML

**Skills activas**: cc-sdd, fastapi-templates, modern-python

```
Lee especificacion.md Tarea 1.3 y Feature 01 (Registro y Carga de Dominios).

Usa la skill cc-sdd para verificar que la implementacion cumple con los criterios
de aceptacion Given/When/Then de la Feature 01.
Usa la skill fastapi-templates para modelar DomainConfig como Pydantic BaseModel
con validacion estricta.
Usa la skill modern-python para usar yaml.safe_load() (nunca yaml.load() inseguro)
y Path de pathlib para rutas de archivos.

Crea estos archivos:
- backend/app/core/__init__.py
- backend/app/core/domain_registry.py  -> load_domains(path), DOMAINS dict global
- backend/app/data/domains/restaurant.yaml
- backend/app/data/domains/hair_salon.yaml

Los YAML deben seguir el contrato de la Feature 01 con todos los campos obligatorios:
domain_id, display_name, tone, policies, retrieval, system_prompt, output_format.

Criterios de completitud:
- load_domains("./app/data/domains") retorna un dict con 2 claves
- Cada DomainConfig tiene system_prompt no vacio
- Un YAML malformado lanza error descriptivo sin crashear los demas dominios
```

---

## Fase 2: Esquemas, Chunking e Ingesta

### Tarea 2.1 — Esquemas Pydantic canonicos

**Skills activas**: cc-sdd, modern-python, test-driven-development

```
Lee especificacion.md Tarea 2.1 y los contratos de datos de las Features 02 y 03.
Lee tambien arquitectura.md seccion 6.3 (Esquemas Canonicos).

Usa la skill test-driven-development: PRIMERO escribe los tests que verifiquen que
DishCanonical y HairProductCanonical se instancian correctamente con datos de ejemplo,
y que campos obligatorios faltantes producen ValidationError. DESPUES escribe los modelos.
Usa la skill modern-python para tipado estricto con Literal types para severity
y domain_id.
Usa la skill cc-sdd para validar contra los contratos JSON de la especificacion.

Crea estos archivos:
- backend/app/core/schemas.py
- backend/tests/test_schemas.py  (TDD: este primero)

Modelos a implementar:
- DishAllergen(name, severity: Literal["info","warning","critical"], notes)
- DishCrossContamination(statement, traces_possible, kitchen_notes)
- DishCanonical (todos los campos del contrato Feature 02)
- HairChemical(inci_name, common_name, role, notes)
- HairContraindication(condition, guidance, evidence)
- HairProductCanonical (todos los campos del contrato Feature 02)

Criterios de completitud:
- Los tests pasan
- Instanciar con datos del Apendice A de especificacion.md funciona sin error
- Campos obligatorios ausentes producen ValidationError
```

---

### Tarea 2.2 — Motor de chunking semantico

**Skills activas**: test-driven-development, modern-python, pytest-patterns

```
Lee especificacion.md Tarea 2.2 y las Reglas de Chunking Semantico de la Feature 02.
Lee arquitectura.md seccion 6.4 (Chunk).

Usa la skill test-driven-development: PRIMERO escribe tests parametrizados
(un DishCanonical completo debe generar al menos 4 chunks; cada chunk debe tener
text no vacio y metadata con domain_id, dish_id, chunk_type).
Usa la skill pytest-patterns para parametrizar tests con multiples escenarios:
plato completo, plato sin cross_contamination, plato sin notas, producto con
chemicals pero sin contraindications.
Usa la skill modern-python para tipado de retorno list[dict] con TypedDict.

Crea estos archivos:
- backend/app/core/chunking.py
- backend/tests/test_chunking.py  (TDD: este primero)

Funciones a implementar:
- chunks_from_dish(dish: DishCanonical) -> list[dict]
- chunks_from_hair_product(product: HairProductCanonical) -> list[dict]

Seguir las tablas de la Feature 02 para los chunk_type y textos generados.

Criterios de completitud:
- Todos los tests pasan
- Un DishCanonical completo genera chunks: description, ingredients, allergens,
  cross_contamination, notes
- Cada chunk tiene text y metadata con domain_id, dish_id/product_id, chunk_type,
  source, chunk_id
```

---

### Tarea 2.3 — Endpoint de ingesta JSON

**Skills activas**: fastapi-templates, test-driven-development, pytest-patterns, modern-python

```
Lee especificacion.md Tarea 2.3 y el endpoint POST /v1/ingest/json de la Feature 02.

Usa la skill fastapi-templates para implementar el endpoint con Dependency Injection
de los clientes de ChromaDB y Ollama.
Usa la skill test-driven-development: PRIMERO escribe tests para los 4 escenarios
de la Feature 02 (ingesta exitosa, reingesta sin duplicados, producto peluqueria,
domain_id inexistente).
Usa la skill pytest-patterns para fixtures de DishCanonical y HairProductCanonical
reutilizables entre tests.

Crea estos archivos:
- backend/app/api/__init__.py
- backend/app/api/ingest.py  (parcial: solo ruta JSON)
- backend/tests/test_ingest_json.py  (TDD: este primero)

El endpoint debe:
1. Validar que domain_id existe en el registro
2. Validar el payload contra el esquema Pydantic del dominio
3. Generar chunks semanticos con chunking.py
4. Generar embeddings con Ollama
5. Hacer upsert en ChromaDB (coleccion kb_{domain_id})
6. Retornar { ok: true, domain_id, chunks: N }

Criterios de completitud:
- Tests pasan
- Ingestar un DishCanonical y verificar chunks en ChromaDB
- domain_id invalido retorna 400
- JSON invalido retorna 422
```

---

### Tarea 2.4 — Parser de PDF y endpoint de ingesta PDF

**Skills activas**: fastapi-templates, test-driven-development, pytest-patterns, modern-python

```
Lee especificacion.md Tarea 2.4, Feature 03 completa (flujo, parser heuristico,
encabezados regex, endpoint).

Usa la skill test-driven-development: PRIMERO escribe tests para el parser:
un texto con 2 platos separados por --- debe producir 2 DishCanonical con campos
parseados. Luego tests para el endpoint con los 4 escenarios de la Feature 03.
Usa la skill pytest-patterns para fixtures con textos de ejemplo de PDF.
Usa la skill modern-python para regex compilados y manejo seguro de archivos.

Crea estos archivos:
- backend/app/core/pdf_menu_parser.py
- backend/app/api/ingest.py  (completar con ruta PDF)
- backend/tests/test_pdf_parser.py  (TDD: este primero)
- backend/tests/test_ingest_pdf.py  (TDD: este primero)

El parser heuristico debe:
- Dividir por --- o por PLATO:/NOMBRE:
- Reconocer encabezados: PLATO, DESCRIPCION, INGREDIENTES, ALERGENOS,
  CONTAMINACION CRUZADA, NOTAS, CATEGORIA, TAGS
- Generar dish_id como slug del nombre
- Descartar registros sin nombre

El endpoint debe:
- Aceptar multipart/form-data con domain_id y file
- Validar que es PDF
- Si domain_id == "restaurant" -> parser canonico -> chunks semanticos
- Si otro dominio -> chunk unico tipo "raw_pdf"

Criterios de completitud:
- Tests del parser pasan
- Tests del endpoint pasan
- PDF con 2 platos produce 2 DishCanonical
- mode "canonical" para restaurant, "raw_pdf" para otros
```

---

## Fase 3: Pipeline RAG

### Tarea 3.1 — Modulo de retrieval

**Skills activas**: async-python-patterns, test-driven-development, modern-python

```
Lee especificacion.md Tarea 3.1 y el nodo RETRIEVE de la Feature 04.
Lee arquitectura.md seccion 7.3 (Flujo de Consulta RAG).

Usa la skill async-python-patterns para implementar la busqueda vectorial
como funcion asincrona compatible con el event loop de FastAPI.
Usa la skill test-driven-development: PRIMERO escribe un test que con datos
previamente ingestados, retrieve("restaurant", "trucha", 5) retorne chunks relevantes.
Usa la skill modern-python para tipado estricto del retorno.

Crea estos archivos:
- backend/app/rag/__init__.py
- backend/app/rag/retrieval.py  -> retrieve(domain_id, query, top_k) -> list[dict]
- backend/tests/test_retrieval.py  (TDD: este primero)

La funcion debe:
1. Obtener la coleccion kb_{domain_id} de ChromaDB
2. Ejecutar similarity_search con el query
3. Aplicar filtro de domain_id en metadata
4. Retornar lista de {text, metadata, distance}

Criterios de completitud:
- Tests pasan
- Con datos ingestados, retrieve retorna chunks con text, metadata y distance
```

---

### Tarea 3.2 — Construccion de prompts y politicas

**Skills activas**: test-driven-development, pytest-patterns, modern-python

```
Lee especificacion.md Tarea 3.2, el Contrato del Prompt de Feature 04, y la
Feature 06 completa (Politicas de Seguridad).

Usa la skill test-driven-development: PRIMERO escribe tests parametrizados para:
- build_user_prompt("pregunta", context_blocks) genera string con contexto numerado
- must_add_disclaimer("restaurant", "soy celiaco") retorna True
- must_add_disclaimer("restaurant", "quiero postre") retorna False
- disclaimer_text("restaurant") retorna el texto correcto
- disclaimer_text("hair_salon") retorna el texto correcto
- Cada uno de los 10 HEALTH_TRIGGERS activa el disclaimer
Usa la skill pytest-patterns para parametrizar los 10 triggers en un solo test.

Crea estos archivos:
- backend/app/rag/prompts.py     -> build_user_prompt(question, context_blocks)
- backend/app/core/policies.py   -> must_add_disclaimer(domain_id, question),
                                    disclaimer_text(domain_id),
                                    HEALTH_TRIGGERS
- backend/tests/test_prompts.py   (TDD: este primero)
- backend/tests/test_policies.py  (TDD: este primero)

HEALTH_TRIGGERS = ["alerg", "celiac", "intoler", "embaraz", "asma",
                   "dermat", "urtic", "anafil", "hipert", "diabet"]

Disclaimers por dominio (Feature 06):
- restaurant: "Si tenes alergias o condiciones medicas, confirma con el
  personal del local antes de consumir."
- hair_salon: "Si tenes condiciones del cuero cabelludo o dudas de salud,
  consulta con un profesional antes de usar el producto."
- default: "Consulta con un profesional ante dudas de salud."

Criterios de completitud:
- Todos los tests pasan
- Los 10 triggers funcionan correctamente
- Los disclaimers son especificos por dominio
```

---

### Tarea 3.3 — Grafo LangGraph completo

**Skills activas**: async-python-patterns, test-driven-development, modern-python

```
Lee especificacion.md Tarea 3.3, el grafo de la Feature 04 y la Feature 06.
Lee arquitectura.md seccion 6.1 (RAGState) y seccion 8.3 (Pipeline Pattern).

Usa la skill async-python-patterns para implementar los nodos como funciones
asincronas que interactuan con Ollama y ChromaDB.
Usa la skill test-driven-development: PRIMERO escribe un test que verifique que
build_graph() retorna un grafo compilado, y que al invocarlo con un estado valido
produce un final con answer, warnings y sources.
Usa la skill modern-python para tipar RAGState como TypedDict.

Crea estos archivos:
- backend/app/rag/graph.py      -> RAGState, build_graph()
- backend/app/rag/formatters.py -> format_sources(context)
- backend/tests/test_graph.py    (TDD: este primero)

Nodos del grafo:
1. retrieve_node: similarity_search -> state.context
2. generate_node: build prompt + invoke LLM -> state.draft
3. validate_node: aplicar politicas -> state.warnings
4. format_node: estructurar -> state.final = {answer, warnings, sources}

Grafo: retrieve_node -> generate_node -> validate_node -> format_node -> END

Criterios de completitud:
- Tests pasan
- build_graph() retorna un grafo compilado sin error
- Invocar el grafo con estado valido produce final con answer, warnings, sources
```

---

### Tarea 3.4 — Endpoint de chat sincrono

**Skills activas**: fastapi-templates, redis-development, test-driven-development

```
Lee especificacion.md Tarea 3.4 y el endpoint POST /v1/chat de la Feature 04.

Usa la skill fastapi-templates para el endpoint con Dependency Injection del
grafo, domain registry y Redis.
Usa la skill redis-development para implementar el almacenamiento de sesion
con LPUSH + LTRIM 10, usando la convencion de clave chat:{domain_id}:{session_id}.
Usa la skill test-driven-development: PRIMERO escribe tests para los 4 escenarios
de la Feature 04.

Crea estos archivos:
- backend/app/api/chat.py
- backend/tests/test_chat.py  (TDD: este primero)

El endpoint debe:
1. Validar domain_id y message
2. Cargar DomainConfig del registro
3. Construir estado inicial RAGState
4. Ejecutar el grafo LangGraph
5. Guardar pregunta en Redis (LPUSH + LTRIM 10)
6. Retornar {answer, warnings, sources}

Criterios de completitud:
- Tests pasan
- Con datos ingestados, una pregunta produce JSON con answer, warnings, sources
- domain_id invalido retorna 400
- message vacio retorna 400
- La sesion se almacena en Redis
```

---

### Tarea 3.5 — Endpoint de chat con streaming SSE

**Skills activas**: fastapi-templates, async-python-patterns, test-driven-development

```
Lee especificacion.md Tarea 3.5 y la Feature 05 completa (protocolo SSE).
Lee arquitectura.md seccion 7.4 (Flujo de Consulta RAG Streaming).

Usa la skill async-python-patterns para implementar el generador asincrono que
produce eventos SSE. El streaming de tokens de Ollama se consume como async iterator
y cada token se emite como evento SSE.
Usa la skill fastapi-templates para StreamingResponse con media_type="text/event-stream"
y headers Cache-Control: no-cache, X-Accel-Buffering: no.
Usa la skill test-driven-development: PRIMERO escribe tests que verifiquen el orden
de eventos y el formato SSE.

Crea estos archivos:
- backend/app/api/chat_stream.py
- backend/tests/test_chat_stream.py  (TDD: este primero)

Orden garantizado de eventos:
1. event: meta       -> data: {"domain_id": "..."}
2. event: sources    -> data: {"sources": [...]}
3. event: warnings   -> data: {"warnings": [...]}  (solo si hay)
4. event: start      -> data: {"ok": true}
5. event: token      -> data: {"t": "..."}  (N veces)
6. event: done       -> data: {"ok": true}

En caso de error: event: error -> data: {"message": "..."}

Criterios de completitud:
- Tests pasan
- Content-Type: text/event-stream
- Eventos en el orden especificado
- Los tokens concatenados forman una respuesta coherente
```

---

## Fase 4: Frontend

### Tarea 4.1 — Cliente SSE y estructura base React

**Skills activas**: frontend-react-best-practices, react-best-practices, frontend-design

```
Lee especificacion.md Tarea 4.1 y el Cliente SSE de la Feature 07.
Lee arquitectura.md seccion 4 (Vista de Contenedores, Frontend).

Usa la skill frontend-react-best-practices para estructurar el proyecto React
con componentes funcionales, hooks y composicion.
Usa la skill react-best-practices para evitar closures obsoletos en los callbacks
de streaming (usar useRef para el estado mutable durante el stream).
Usa la skill frontend-design para configurar variables CSS de tipografia, colores
y espaciado que den identidad visual al IA-Mozo.

Crea estos archivos:
- frontend/package.json  (React 18+, TypeScript, Vite)
- frontend/src/api.ts    -> chatStream(payload, callbacks)
- frontend/src/App.tsx

api.ts debe:
- Usar fetch() con method POST y body JSON (no EventSource nativo)
- Leer el ReadableStream con TextDecoder
- Parsear eventos SSE manualmente (split por \n\n, extraer event: y data:)
- Exponer callbacks tipados: onMeta, onSources, onWarnings, onToken, onDone, onError
- Manejar errores de red y HTTP

Criterios de completitud:
- chatStream() parsea correctamente los 6 tipos de evento SSE
- Los callbacks se disparan en el orden correcto
- npm run dev arranca sin errores
```

---

### Tarea 4.2 — Componente de chat con streaming

**Skills activas**: frontend-react-best-practices, react-best-practices, frontend-design

```
Lee especificacion.md Tarea 4.2 y la Feature 07 completa (Chat con Streaming).
Lee la maquina de estados IDLE -> STREAMING -> IDLE.

Usa la skill frontend-react-best-practices para:
- Functional setState en lugar de object setState (evitar re-renders)
- Derived state para warnings y sources (no duplicar estado)
- Content-visibility para listas largas de mensajes
Usa la skill react-best-practices para:
- useRef para el texto acumulado durante streaming (evitar closures obsoletos)
- Cleanup del ReadableStream en useEffect para prevenir memory leaks
Usa la skill frontend-design para:
- Burbujas de chat con contraste visual usuario/asistente
- Panel de advertencias con color de alerta (amarillo/naranja)
- Panel de fuentes con estilo discreto y desplegable
- Selector de dominio con identidad visual

Crea estos archivos:
- frontend/src/components/Chat.tsx
- frontend/src/components/SourcesPanel.tsx
- frontend/src/components/WarningsPanel.tsx
- frontend/src/pages/ChatPage.tsx

Maquina de estados:
- IDLE: input habilitado, boton "Enviar"
- STREAMING: input deshabilitado, boton "...", tokens apareciendo
- De vuelta a IDLE al recibir done o error

Criterios de completitud:
- El usuario puede seleccionar dominio, escribir pregunta y enviar
- La respuesta aparece token por token
- Las advertencias y fuentes se muestran cuando estan disponibles
- El boton se deshabilita durante streaming
- No hay memory leaks al desmontar durante streaming
```

---

### Tarea 4.3 — Panel de administracion

**Skills activas**: frontend-react-best-practices, frontend-design

```
Lee especificacion.md Tarea 4.3 y la Feature 08 (Panel de Administracion).

Usa la skill frontend-react-best-practices para formularios controlados
con validacion client-side.
Usa la skill frontend-design para un layout de admin limpio con secciones
claramente separadas (subir PDF, subir JSON, smoke test).

Crea este archivo:
- frontend/src/pages/AdminIngest.tsx

Funcionalidades:
1. Subir PDF: selector de domain_id + input file + boton. Invoca POST /v1/ingest/pdf
2. Subir JSON: selector de domain_id + textarea para pegar JSON. Invoca POST /v1/ingest/json
3. Estado de ingesta: muestra respuesta del endpoint (chunks, mode, errores)
4. Smoke test: campo de texto + selector de dominio para probar una pregunta rapida

Criterios de completitud:
- El admin puede subir un PDF y ver cantidad de chunks creados
- El admin puede pegar JSON y ver resultado de ingesta
- El campo de smoke test muestra la respuesta del asistente
```

---

## Fase 5: Integracion y Validacion

### Tarea 5.1 — Test de integracion end-to-end

**Skills activas**: webapp-testing, pytest-patterns, code-review-security, security-scanning-security-sast

```
Lee especificacion.md Tarea 5.1.

Usa la skill webapp-testing (Anthropic/Playwright) para automatizar el flujo E2E:
levantar backend + frontend, navegar a la UI, enviar una pregunta, verificar que
los paneles de warnings y sources se renderizan correctamente, verificar streaming.
Usa la skill pytest-patterns para estructurar los tests E2E con fixtures de scope
"session" que levanten los servicios una sola vez.
Usa la skill code-review-security para ejecutar una auditoria OWASP Top 10
sobre todo el codigo generado hasta ahora.
Usa la skill security-scanning-security-sast para escaneo SAST del backend
Python y frontend React.

Ejecuta el flujo completo:
1. Levantar Redis, Ollama, FastAPI, React
2. Ingestar un PDF de ejemplo con platos
3. Hacer una pregunta via chat sincrono -> verificar answer + warnings + sources
4. Hacer una pregunta via streaming -> verificar orden de eventos SSE
5. Preguntar sobre alergias -> verificar que aparece disclaimer
6. Verificar contaminacion cruzada como warning
7. Ejecutar auditoria de seguridad sobre el codigo

Criterios de completitud:
- Todos los servicios arrancan sin error
- La ingesta produce chunks en ChromaDB
- El chat retorna respuestas basadas en los chunks
- El streaming funciona de principio a fin
- Los triggers de salud activan disclaimers
- La auditoria de seguridad no reporta hallazgos Critical o High
```

---

### Tarea 5.2 — Agregar segundo dominio sin tocar codigo

**Skills activas**: cc-sdd, test-driven-development

```
Lee especificacion.md Tarea 5.2.

Usa la skill cc-sdd para verificar que la especificacion se cumple: agregar
un dominio nuevo NO debe requerir modificar codigo fuente.
Usa la skill test-driven-development: PRIMERO escribe un test que verifique
todo el flujo para hair_salon sin ningun cambio en archivos .py.

Verificaciones:
1. hair_salon.yaml ya existe (creado en Tarea 1.3)
2. Ingestar un producto de peluqueria via POST /v1/ingest/json con domain_id=hair_salon
3. Hacer una pregunta sobre el producto via POST /v1/chat con domain_id=hair_salon
4. Verificar que la respuesta usa el system_prompt de peluqueria
5. Verificar que el disclaimer dice "consulta con un profesional"
   (NO "consulta al personal del local")
6. Verificar que NO se modifico ningun archivo .py

Criterios de completitud:
- El test pasa
- hair_salon funciona solo con YAML + datos JSON
- Cero modificaciones en codigo fuente
```

---

## Tarea transversal: Auditoria final de seguridad

**Skills activas**: code-review-security, security-scanning-security-sast

```
Ejecuta una auditoria de seguridad completa sobre todo el proyecto.

Usa la skill code-review-security para generar security-review.md con hallazgos
clasificados por severidad (Critical, High, Medium, Low, Info).
Verifica especificamente:
- yaml.safe_load() en domain_registry.py (nunca yaml.load())
- Validacion de tipo MIME en ingesta PDF
- No hay eval(), exec() ni pickle.loads() en el backend
- No hay dangerouslySetInnerHTML en el frontend React
- No hay secretos hardcodeados en el codigo
- Las dependencias no tienen vulnerabilidades conocidas (pip-audit)

Usa la skill security-scanning-security-sast para escaneo SAST complementario
con Bandit (Python) y ESLint Security (JavaScript).

Genera un reporte security-review.md con todos los hallazgos y remediaciones.
```

---

## Tarea transversal: Containerizacion

**Skills activas**: devops-engineer

```
Lee arquitectura.md seccion 11.4 (Evolucion del Despliegue Post-MVP).

Usa la skill devops-engineer para crear:
1. backend/Dockerfile optimizado (multi-stage build, non-root user)
2. frontend/Dockerfile (build estático con nginx)
3. docker-compose.yml que orqueste los 4 servicios:
   backend, frontend, redis, ollama
4. Health checks para cada servicio
5. Volumenes persistentes para chroma_data y ollama_models

Restricciones de la skill devops-engineer:
- Nunca almacenar secretos en codigo o Dockerfiles
- Nunca usar tag "latest" en imagenes de produccion
- Configurar health checks en todos los servicios
- Documentar procedimiento de rollback
```

---

## Referencia rapida: Que skill usar en cada situacion

| Situacion | Skill a invocar |
|-----------|----------------|
| Antes de empezar cualquier tarea | cc-sdd (verificar especificacion) |
| Crear un endpoint FastAPI | fastapi-templates |
| Configurar pyproject.toml, linter, formatter | python-development-python-scaffold |
| Tipado, seguridad basica del codigo Python | modern-python |
| Implementar streaming, async generators | async-python-patterns |
| Claves Redis, TTL, connection pool | redis-development |
| Componentes React, hooks, optimizacion | frontend-react-best-practices |
| Closures, memory leaks, streaming en React | react-best-practices |
| Estilos, colores, tipografia de la UI | frontend-design |
| Escribir tests antes que el codigo | test-driven-development |
| Fixtures, parametrizacion, conftest | pytest-patterns |
| Tests E2E con navegador real | webapp-testing |
| Auditoria OWASP Top 10 | code-review-security |
| Escaneo estatico de seguridad | security-scanning-security-sast |
| Docker, CI/CD, despliegue | devops-engineer |
