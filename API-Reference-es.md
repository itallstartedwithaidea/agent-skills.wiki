[English](API-Reference) | [Français](API-Reference-fr) | **[Español](API-Reference-es)** | [中文](API-Reference-zh) | [Nederlands](API-Reference-nl) | [Русский](API-Reference-ru) | [한국어](API-Reference-ko)

---

# Referencia de API — Buddy™ Agent y Servidor MCP

Documentación completa de la API REST y WebSocket del servidor MCP de Agent Skills™.

## URL Base

```
http://localhost:3000/api/v1
```

## Autenticación

Las solicitudes requieren un token Bearer en el encabezado `Authorization`:

```bash
curl -H "Authorization: Bearer <tu-token>" http://localhost:3000/api/v1/skills
```

## Endpoints de Habilidades

### Listar todas las habilidades

```
GET /skills
```

**Parámetros de consulta:**

| Parámetro | Tipo | Descripción |
|---|---|---|
| `category` | string | Filtrar por categoría (ej: `google-ads`) |
| `level` | string | Filtrar por nivel (`beginner`, `intermediate`, `advanced`, `expert`) |
| `search` | string | Búsqueda textual en nombres y descripciones |
| `limit` | number | Número de resultados (defecto: 20, máx: 100) |
| `offset` | number | Desplazamiento para paginación |

**Respuesta:**

```json
{
  "skills": [
    {
      "id": "campaign-builder",
      "name": "Campaign Builder",
      "category": "google-ads",
      "level": "advanced",
      "description": "Creación y estructuración de campañas Google Ads"
    }
  ],
  "total": 73,
  "limit": 20,
  "offset": 0
}
```

### Obtener una habilidad

```
GET /skills/:id
```

Devuelve el contenido completo del `SKILL.md`, incluyendo metadatos, instrucciones y ejemplos.

### Cargar una habilidad en el contexto

```
POST /skills/:id/load
```

Carga la habilidad en el contexto del agente activo. Devuelve el prompt enriquecido listo para usar.

## Endpoints de Buddy™ Agent

### Crear una sesión

```
POST /agent/session
```

**Cuerpo de la solicitud:**

```json
{
  "model": "claude-sonnet-4",
  "skills": ["campaign-builder", "keyword-research"],
  "audit": true
}
```

### Enviar un mensaje

```
POST /agent/session/:sessionId/message
```

**Cuerpo de la solicitud:**

```json
{
  "content": "Crea una campaña Search para un e-commerce de zapatos",
  "attachments": []
}
```

### Obtener el informe de auditoría

```
GET /agent/session/:sessionId/audit
```

Devuelve el informe de auditoría de la sesión, incluyendo puntuaciones de calidad por criterio.

## Protocolo MCP

El servidor implementa el protocolo MCP (Model Context Protocol) estándar:

### Listar herramientas disponibles

```
POST /mcp
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "method": "tools/list",
  "id": 1
}
```

### Llamar a una herramienta

```
POST /mcp
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "load_skill",
    "arguments": { "skill_id": "campaign-builder" }
  },
  "id": 2
}
```

## WebSocket

Conéctate para actualizaciones en tiempo real:

```javascript
const ws = new WebSocket('ws://localhost:3000/ws');
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Evento:', data.type, data.payload);
};
```

## Códigos de Error

| Código | Significado |
|---|---|
| `400` | Solicitud inválida |
| `401` | No autenticado |
| `404` | Habilidad no encontrada |
| `429` | Límite de solicitudes alcanzado |
| `500` | Error interno del servidor |

## Ver También

- [Arquitectura](Architecture-es) — Funcionamiento interno
- [Primeros Pasos](Getting-Started-es) — Iniciar el servidor MCP
- [Contribuir](Contributing-es) — Añadir endpoints

---

*Volver al [Inicio](Home-es) | Impulsado por [googleadsagent.ai™](https://googleadsagent.ai)*
