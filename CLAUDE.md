# PrevenIA — Sistema de reporte de incidentes para tiendas retail

Claude Code lee este archivo automáticamente en cada sesión. Aquí está el contexto del proyecto y las reglas de trabajo.

## Qué es
Aplicación web para que el personal de seguridad de tiendas retail registre incidentes
(hurto, merma, intento de robo, daño) y para que los supervisores los analicen con ayuda de IA
(clasificación automática, asistente con herramientas y resumen diario).

Es un proyecto de portafolio: el código debe ser limpio, legible y fácil de explicar en una entrevista.

## Stack
- **Backend:** Python 3.12, Django 5, Django REST Framework, djangorestframework-simplejwt, django-filter
- **Base de datos:** PostgreSQL 16
- **IA:** capa propia `ai/` con proveedor intercambiable (`LLM_PROVIDER=mock|anthropic|openai|gemini`)
- **Frontend:** React + TypeScript + Vite, React Router, Recharts
- **Tests:** pytest + pytest-django (backend), Vitest (frontend, opcional)
- **Infra:** Docker + Docker Compose, GitHub Actions, despliegue en Railway o Azure

## Estructura esperada
```
prevenia/
├── backend/
│   ├── config/            # settings, urls, wsgi
│   ├── accounts/          # usuarios y roles
│   ├── stores/            # tiendas
│   ├── incidents/         # incidentes (modelo principal)
│   ├── ai/                # proveedores LLM, clasificación, agente, resumen
│   ├── tests/
│   ├── manage.py
│   └── requirements.txt
├── frontend/
├── docs/                  # historias de usuario y tareas
├── docker-compose.yml
├── .env.example
└── README.md
```

## Comandos
```bash
docker compose up --build                                  # levantar todo
docker compose exec api python manage.py migrate
docker compose exec api python manage.py seed              # datos de prueba
docker compose exec api pytest                             # tests backend
```

## Reglas para Claude Code
1. **Una tarea a la vez.** Trabaja solo en la tarea indicada en `docs/tareas.md`. No adelantes otras.
2. **Planifica primero.** Antes de escribir código, muestra un plan corto (archivos a crear o modificar) y espera aprobación.
3. **Nada de secretos en el código.** Todo va en variables de entorno; actualiza `.env.example` cuando agregues una.
4. **Tests.** Cada endpoint nuevo lleva al menos un test (caso feliz y un caso de error o permiso).
5. **Sin llamadas reales a la IA en tests.** Usa siempre `LLM_PROVIDER=mock`.
6. **Seguridad del agente IA.** El LLM nunca ejecuta SQL ni código: solo llama funciones Python definidas y validadas en `ai/tools.py`.
7. **Código en inglés, interfaz en español.** Nombres de variables, modelos y funciones en inglés; textos visibles para el usuario en español.
8. **Explica al terminar.** Resume qué hiciste, cómo probarlo y propón un mensaje de commit (Conventional Commits: `feat:`, `fix:`, `test:`, `docs:`, `chore:`).
9. **No hagas commit ni push** a menos que te lo pida.

## Dominio
- **Roles:** `AGENT` (agente de seguridad: registra incidentes de su tienda), `SUPERVISOR` (ve todas las tiendas, cambia estados, usa el asistente IA), `ADMIN` (gestiona tiendas y usuarios desde el Django Admin).
- **Incident:** store, reported_by, type (THEFT, ATTEMPTED_THEFT, SHRINKAGE, DAMAGE, OTHER), severity (LOW, MEDIUM, HIGH), status (OPEN, IN_REVIEW, CLOSED), occurred_at, description, estimated_loss (PEN), ai_classified (bool), ai_confidence, created_at.
- **Moneda:** soles (PEN). **Zona horaria:** America/Lima.
