# Historias de usuario — PrevenIA

**Roles:** Agente de seguridad · Supervisor · Administrador
**Prioridad:** 🔴 Imprescindible (MVP) · 🟡 Importante · 🟢 Deseable

---

## Épica 1 — Acceso y usuarios

### HU-01 · Iniciar sesión 🔴
**Como** usuario del sistema, **quiero** iniciar sesión con mi usuario y contraseña **para** acceder solo a lo que me corresponde.

**Criterios de aceptación**
- [ ] `POST /api/auth/login/` devuelve un token de acceso y uno de refresco (JWT).
- [ ] Con credenciales incorrectas responde 401 con un mensaje claro.
- [ ] El token de acceso expira y se puede renovar con `POST /api/auth/refresh/`.
- [ ] `GET /api/auth/me/` devuelve usuario, rol y tienda asignada.

### HU-02 · Permisos por rol 🔴
**Como** administrador, **quiero** que cada rol vea solo lo que le corresponde **para** proteger la información.

**Criterios de aceptación**
- [ ] El AGENT solo ve y registra incidentes de su tienda.
- [ ] El SUPERVISOR ve incidentes de todas las tiendas y puede cambiar su estado.
- [ ] Un AGENT que intenta ver incidentes de otra tienda recibe 404 (no revela que existen).

### HU-03 · Gestión de tiendas y usuarios 🔴
**Como** administrador, **quiero** gestionar tiendas y usuarios desde un panel **para** no depender de la base de datos.

**Criterios de aceptación**
- [ ] Tiendas y usuarios aparecen en el Django Admin con búsqueda y filtros.
- [ ] Un usuario AGENT debe tener una tienda asignada (validación).

---

## Épica 2 — Incidentes

### HU-04 · Registrar incidente 🔴
**Como** agente de seguridad, **quiero** registrar un incidente con su descripción, fecha y pérdida estimada **para** dejar constancia de lo ocurrido.

**Criterios de aceptación**
- [ ] `POST /api/incidents/` crea el incidente asociado a la tienda del agente y a él como autor.
- [ ] La descripción es obligatoria (mínimo 10 caracteres).
- [ ] La fecha del incidente no puede ser futura.
- [ ] La pérdida estimada es opcional y no negativa.
- [ ] El estado inicial es OPEN.

### HU-05 · Listar y filtrar incidentes 🔴
**Como** supervisor, **quiero** listar incidentes y filtrarlos por tienda, tipo, gravedad, estado y rango de fechas **para** encontrar rápido lo que necesito.

**Criterios de aceptación**
- [ ] `GET /api/incidents/` devuelve resultados paginados (20 por página).
- [ ] Filtros: `store`, `type`, `severity`, `status`, `date_from`, `date_to`.
- [ ] Búsqueda por texto en la descripción (`?search=`).
- [ ] Orden por fecha descendente por defecto.

### HU-06 · Cambiar estado de un incidente 🟡
**Como** supervisor, **quiero** cambiar el estado de un incidente (OPEN → IN_REVIEW → CLOSED) **para** hacer seguimiento.

**Criterios de aceptación**
- [ ] Solo el SUPERVISOR puede cambiar el estado.
- [ ] No se puede reabrir un incidente CLOSED.

### HU-07 · Adjuntar evidencia 🟢
**Como** agente, **quiero** adjuntar una foto al incidente **para** respaldar el reporte.

**Criterios de aceptación**
- [ ] Solo se aceptan imágenes JPG/PNG de hasta 5 MB.
- [ ] (Opcional) Se almacenan en Cloudinary.

---

## Épica 3 — Inteligencia artificial

### HU-08 · Clasificación automática 🔴
**Como** agente, **quiero** que el sistema sugiera el tipo, la gravedad y la pérdida estimada a partir de mi descripción **para** registrar más rápido y de forma uniforme.

**Criterios de aceptación**
- [ ] `POST /api/ai/classify/` recibe `{ "description": "..." }` y devuelve `{ type, severity, estimated_loss, confidence }`.
- [ ] La respuesta del LLM se valida contra un esquema; si es inválida, se devuelve un valor por defecto (`OTHER`, `LOW`, `confidence: 0`).
- [ ] Si el proveedor de IA falla o tarda más de 15 s, el registro manual sigue funcionando.
- [ ] Funciona con `LLM_PROVIDER=mock` sin conexión a internet.

### HU-09 · Asistente para supervisores 🟡
**Como** supervisor, **quiero** hacer preguntas en lenguaje natural ("¿qué tienda tuvo más hurtos este mes?") **para** obtener respuestas sin armar reportes a mano.

**Criterios de aceptación**
- [ ] `POST /api/ai/assistant/` recibe la pregunta y devuelve la respuesta en texto.
- [ ] El agente solo puede usar herramientas definidas (por ejemplo `count_incidents`, `top_stores`, `loss_summary`); nunca SQL libre.
- [ ] Máximo 5 llamadas a herramientas por pregunta.
- [ ] La respuesta indica qué herramientas se usaron (para transparencia).
- [ ] Solo disponible para SUPERVISOR.

### HU-10 · Resumen diario 🟢
**Como** supervisor, **quiero** un resumen escrito de los incidentes del día **para** informar a mi jefatura.

**Criterios de aceptación**
- [ ] `GET /api/ai/daily-summary/?date=YYYY-MM-DD` devuelve un resumen en texto.
- [ ] El resumen se guarda en caché para no llamar al LLM dos veces el mismo día.

---

## Épica 4 — Dashboard

### HU-11 · Panel de métricas 🟡
**Como** supervisor, **quiero** ver gráficos de incidentes por tienda, por tipo y por semana **para** detectar patrones.

**Criterios de aceptación**
- [ ] `GET /api/stats/` devuelve los totales agregados (calculados en la base de datos, no en Python).
- [ ] El frontend muestra al menos 3 gráficos y 3 indicadores (total del mes, pérdida total, incidentes abiertos).

---

## Épica 5 — Calidad y despliegue (historias técnicas)

### HU-12 · Entorno con un solo comando 🔴
**Como** desarrollador, **quiero** levantar todo el proyecto con `docker compose up` **para** que cualquiera pueda probarlo.

### HU-13 · Datos de prueba 🔴
**Como** evaluador, **quiero** cargar datos realistas con un comando **para** ver la demo con información.

### HU-14 · Integración continua 🟡
**Como** desarrollador, **quiero** que los tests corran en cada push **para** detectar errores a tiempo.

### HU-15 · Despliegue y documentación 🔴
**Como** reclutador, **quiero** ver la app en línea y un README claro **para** evaluar el proyecto en pocos minutos.
