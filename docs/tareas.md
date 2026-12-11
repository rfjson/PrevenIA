# Tareas para Claude Code — PrevenIA

Cada tarea incluye: historia relacionada, prompt para pegar en Claude Code y cómo verificar que quedó bien.
Marca con `[x]` las tareas terminadas.

**Flujo por tarea:**
1. `/clear` para empezar con el contexto limpio.
2. Activa el modo plan (Shift+Tab hasta ver "plan mode"), pega el prompt y revisa el plan.
3. Aprueba el plan, deja que implemente y revisa el diff.
4. Ejecuta la verificación tú mismo.
5. Haz el commit con el mensaje sugerido.

---

## Sprint 1 — Base del backend (días 1–3)

### [ ] T01 · Esqueleto del proyecto + Docker Compose · HU-12
```
Lee CLAUDE.md. Crea el esqueleto del proyecto según la estructura indicada:
- backend/ con un proyecto Django 5 llamado "config", DRF instalado, settings leyendo variables
  de entorno con django-environ, zona horaria America/Lima e idioma es-pe.
- docker-compose.yml con dos servicios: "db" (postgres:16, con volumen y healthcheck) y
  "api" (Dockerfile en backend/, corre migrate y runserver en el puerto 8000, espera a la db).
- .env.example con todas las variables necesarias, .gitignore para Python/Node/env.
- Un endpoint GET /api/health/ que responda {"status": "ok"}.
No crees todavía las apps de negocio. Muéstrame el plan antes de empezar.
```
**Verificar:** `docker compose up --build` → abrir `http://localhost:8000/api/health/`.
**Commit:** `chore: project skeleton with Django, PostgreSQL and Docker Compose`

### [ ] T02 · Modelos y Django Admin · HU-03
```
Crea las apps accounts, stores e incidents según el dominio de CLAUDE.md:
- accounts: User personalizado (AbstractUser) con campo role (AGENT, SUPERVISOR, ADMIN) y
  store (FK opcional). Validación: un AGENT debe tener tienda.
- stores: Store (name, code único, district, address, is_active).
- incidents: Incident con los campos de CLAUDE.md, choices con TextChoices, índices en
  (store, occurred_at) y (type).
- Registra todo en el Django Admin con list_display, list_filter y search_fields útiles.
- Genera las migraciones.
Configura AUTH_USER_MODEL antes de la primera migración.
```
**Verificar:** `createsuperuser`, entrar a `/admin` y crear una tienda y un incidente.
**Commit:** `feat: user, store and incident models with admin`

### [ ] T03 · Autenticación JWT y permisos · HU-01, HU-02
```
Implementa la autenticación con djangorestframework-simplejwt:
- POST /api/auth/login/, POST /api/auth/refresh/, GET /api/auth/me/
- Clases de permiso en accounts/permissions.py: IsAgent, IsSupervisor.
- Configura DRF para exigir autenticación por defecto.
Agrega tests con pytest-django: login correcto, login fallido (401), /me sin token (401).
Configura pytest (pytest.ini o pyproject) y una fixture que cree usuarios de cada rol.
```
**Verificar:** `docker compose exec api pytest` en verde; probar el login con Postman o curl.
**Commit:** `feat: JWT authentication and role permissions`

### [ ] T04 · API de incidentes · HU-04, HU-05, HU-06
```
Implementa el CRUD de incidentes en /api/incidents/ con un ViewSet de DRF:
- Al crear: store y reported_by se asignan automáticamente desde el usuario (AGENT).
- Validaciones de HU-04 (descripción mínima, fecha no futura, pérdida no negativa).
- El queryset depende del rol: un AGENT solo ve su tienda; un SUPERVISOR ve todo.
- Filtros con django-filter: store, type, severity, status, date_from, date_to; ?search= sobre
  la descripción; paginación de 20; orden por occurred_at descendente.
- Acción PATCH /api/incidents/{id}/status/ solo para SUPERVISOR; no se puede reabrir un CLOSED.
- Usa select_related para evitar consultas N+1.
Tests: crear como agente, agente no ve otra tienda (404), filtro por tipo, cambio de estado
permitido y denegado.
```
**Verificar:** tests en verde + probar los filtros desde el navegador de DRF.
**Commit:** `feat: incidents API with filters, role scoping and status workflow`

### [ ] T05 · Comando de datos de prueba · HU-13
```
Crea el comando "python manage.py seed" que cargue datos realistas usando Faker (locale es):
- 5 tiendas en distritos de Lima, 1 supervisor, 2 agentes por tienda (contraseña "demo1234").
- 300 incidentes repartidos en los últimos 90 días, con descripciones creíbles en español
  según el tipo y pérdidas en soles coherentes con la gravedad.
- Opción --reset para borrar y volver a cargar. Que sea idempotente.
Imprime al final los usuarios de demo creados.
```
**Verificar:** ejecutar `seed`, revisar en el admin que los datos se vean realistas.
**Commit:** `feat: seed command with realistic demo data`

---

## Sprint 2 — Inteligencia artificial (días 4–6)

### [ ] T06 · Capa de proveedores LLM · base de HU-08/09/10
```
Crea la app "ai" con una capa de proveedores intercambiable:
- ai/providers/base.py: interfaz LLMProvider con métodos complete_json(prompt, schema) y
  chat_with_tools(messages, tools).
- ai/providers/mock.py: respuestas deterministas sin red (para desarrollo y tests).
- Un proveedor real (empieza por el que yo tenga clave: anthropic, openai o gemini), con
  timeout de 15 s y reintento único.
- Factory get_provider() que lee LLM_PROVIDER del entorno.
- Agrega las variables nuevas a .env.example.
Tests usando solo el proveedor mock.
```
**Verificar:** tests en verde; un script rápido en `manage.py shell` con el proveedor real.
**Commit:** `feat: pluggable LLM provider layer with mock provider`

### [ ] T07 · Clasificación automática · HU-08
```
Implementa POST /api/ai/classify/ según HU-08:
- Prompt en ai/prompts.py con instrucciones claras y 2-3 ejemplos (few-shot).
- Valida la salida del LLM con un serializer o pydantic; si es inválida o hay error/timeout,
  devuelve el valor por defecto de HU-08 y registra el error en el log.
- Al crear un incidente, si llega "use_ai": true, aplica la clasificación y marca
  ai_classified y ai_confidence.
Tests con el mock: respuesta válida, respuesta inválida → valor por defecto, proveedor que
lanza excepción → valor por defecto.
```
**Commit:** `feat: AI incident classification with schema validation and fallback`

### [ ] T08 · Asistente con herramientas · HU-09
```
Implementa el asistente de HU-09:
- ai/tools.py: funciones Python puras y validadas: count_incidents(store_code?, type?,
  date_from?, date_to?), top_stores(type?, days=30, limit=5), loss_summary(date_from, date_to).
  Cada una con su esquema JSON de parámetros.
- ai/agent.py: ciclo modelo → herramienta → modelo con un máximo de 5 pasos.
- POST /api/ai/assistant/ solo para SUPERVISOR; responde {answer, tools_used}.
- El system prompt indica responder en español, solo con datos de las herramientas y decir
  "no tengo esa información" si no hay herramienta adecuada.
Tests con el mock simulando una llamada a herramienta.
Explícame al final el ciclo del agente en 5 líneas (lo usaré en entrevistas).
```
**Commit:** `feat: supervisor assistant agent with safe tool calling`

### [ ] T09 · Resumen diario · HU-10
```
Implementa GET /api/ai/daily-summary/?date=YYYY-MM-DD según HU-10. Usa el caché de Django
(clave por fecha) para no llamar dos veces al LLM. Solo SUPERVISOR. Tests con el mock.
```
**Commit:** `feat: cached AI daily summary`

### [ ] T10 · Estadísticas · HU-11 (backend)
```
Implementa GET /api/stats/?days=30 con agregaciones en la base de datos (annotate/aggregate,
TruncWeek): totales por tienda, por tipo, por semana, pérdida total e incidentes abiertos.
Respeta el alcance por rol. Tests básicos.
```
**Commit:** `feat: stats endpoint with database aggregations`

---

## Sprint 3 — Frontend (días 7–8)

### [ ] T11 · Esqueleto React + login
```
Crea frontend/ con Vite + React + TypeScript. Agrega el servicio "frontend" a docker-compose.
- Cliente API (fetch o axios) con el token JWT y renovación automática cuando expire.
- Página de login, contexto de autenticación, rutas protegidas por rol con React Router.
- Layout con barra lateral: Incidentes, Dashboard, Asistente (este último solo SUPERVISOR).
- Estilos simples y limpios (CSS Modules o Tailwind, elige uno y justifícalo).
Configura CORS en Django para el origen del frontend.
```
**Commit:** `feat: React frontend skeleton with JWT auth and protected routes`

### [ ] T12 · Pantallas de incidentes · HU-04, HU-05, HU-06
```
Implementa:
- Lista de incidentes con tabla, filtros (tipo, gravedad, estado, tienda, fechas), búsqueda y
  paginación.
- Formulario de nuevo incidente con un botón "Sugerir con IA" que llama a /api/ai/classify/ y
  rellena tipo, gravedad y pérdida (el usuario puede corregirlos antes de guardar).
- Detalle de incidente con el cambio de estado para el supervisor.
Maneja estados de carga y error.
```
**Commit:** `feat: incident list, form with AI suggestion and detail views`

### [ ] T13 · Dashboard y asistente · HU-11, HU-09
```
- Dashboard con Recharts: barras por tienda, dona por tipo, línea por semana y 3 indicadores.
- Página de asistente tipo chat: historial en la sesión, indicador de "pensando", muestra
  las herramientas usadas debajo de cada respuesta, y 3 preguntas de ejemplo clicables.
```
**Commit:** `feat: dashboard charts and supervisor assistant chat`

---

## Sprint 4 — Calidad y entrega (días 9–10)

### [ ] T14 · Integración continua · HU-14
```
Crea .github/workflows/ci.yml: en push y PR, levanta PostgreSQL como servicio, instala las
dependencias, corre ruff (lint) y pytest con LLM_PROVIDER=mock; y en otro job, el build del
frontend. Agrega el badge al README.
```
**Commit:** `ci: GitHub Actions for lint, tests and frontend build`

### [ ] T15 · Despliegue · HU-15
```
Prepara el proyecto para producción: settings con DEBUG por variable, ALLOWED_HOSTS,
whitenoise para estáticos, gunicorn, y un Dockerfile de producción para el frontend (build +
nginx). Guíame paso a paso para desplegar en [Railway | Azure].
```
**Commit:** `chore: production settings and deployment config`

### [ ] T16 · README final · HU-15
```
Escribe el README.md: descripción en 2 líneas, demo en línea + usuarios de prueba, capturas,
diagrama de arquitectura en Mermaid, stack, cómo levantarlo con docker compose, decisiones
técnicas (por qué tool calling y no SQL libre, por qué la capa de proveedores, fallback de la
IA, caché del resumen), y próximos pasos.
```
**Commit:** `docs: complete README with architecture and decisions`

---

## Al terminar
- [ ] Graba un GIF o video corto de la demo y ponlo en el README.
- [ ] Actualiza el CV: "PrevenIA — Python, Django, DRF, PostgreSQL, React, Docker Compose, integración de LLMs (tool calling)".
- [ ] Repaso para la entrevista: explica sin leer el ciclo del agente, el fallback y la seguridad.
