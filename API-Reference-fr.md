[English](API-Reference) | **[Français](API-Reference-fr)** | [Español](API-Reference-es) | [中文](API-Reference-zh) | [Nederlands](API-Reference-nl) | [Русский](API-Reference-ru) | [한국어](API-Reference-ko)

---

# Référence API — Buddy™ Agent et Serveur MCP

Documentation complète de l'API REST et WebSocket du serveur MCP d'Agent Skills™.

## URL de Base

```
http://localhost:3000/api/v1
```

## Authentification

Les requêtes nécessitent un jeton Bearer dans l'en-tête `Authorization` :

```bash
curl -H "Authorization: Bearer <votre-token>" http://localhost:3000/api/v1/skills
```

## Endpoints des Compétences

### Lister toutes les compétences

```
GET /skills
```

**Paramètres de requête :**

| Paramètre | Type | Description |
|---|---|---|
| `category` | string | Filtrer par catégorie (ex: `google-ads`) |
| `level` | string | Filtrer par niveau (`beginner`, `intermediate`, `advanced`, `expert`) |
| `search` | string | Recherche textuelle dans les noms et descriptions |
| `limit` | number | Nombre de résultats (défaut : 20, max : 100) |
| `offset` | number | Décalage pour la pagination |

**Réponse :**

```json
{
  "skills": [
    {
      "id": "campaign-builder",
      "name": "Campaign Builder",
      "category": "google-ads",
      "level": "advanced",
      "description": "Création et structuration de campagnes Google Ads"
    }
  ],
  "total": 73,
  "limit": 20,
  "offset": 0
}
```

### Obtenir une compétence

```
GET /skills/:id
```

Retourne le contenu complet du `SKILL.md`, y compris les métadonnées, instructions et exemples.

### Charger une compétence dans le contexte

```
POST /skills/:id/load
```

Charge la compétence dans le contexte de l'agent actif. Retourne le prompt enrichi prêt à l'emploi.

## Endpoints Buddy™ Agent

### Créer une session

```
POST /agent/session
```

**Corps de la requête :**

```json
{
  "model": "claude-sonnet-4",
  "skills": ["campaign-builder", "keyword-research"],
  "audit": true
}
```

### Envoyer un message

```
POST /agent/session/:sessionId/message
```

**Corps de la requête :**

```json
{
  "content": "Crée une campagne Search pour un e-commerce de chaussures",
  "attachments": []
}
```

### Obtenir le rapport d'audit

```
GET /agent/session/:sessionId/audit
```

Retourne le rapport d'audit de la session, y compris les scores de qualité par critère.

## Protocole MCP

Le serveur implémente le protocole MCP (Model Context Protocol) standard :

### Lister les outils disponibles

```
POST /mcp
Content-Type: application/json

{
  "jsonrpc": "2.0",
  "method": "tools/list",
  "id": 1
}
```

### Appeler un outil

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

Connectez-vous pour les mises à jour en temps réel :

```javascript
const ws = new WebSocket('ws://localhost:3000/ws');
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Événement:', data.type, data.payload);
};
```

## Codes d'Erreur

| Code | Signification |
|---|---|
| `400` | Requête invalide |
| `401` | Non authentifié |
| `404` | Compétence non trouvée |
| `429` | Limite de requêtes atteinte |
| `500` | Erreur serveur interne |

## Voir Aussi

- [Architecture](Architecture-fr) — Fonctionnement interne
- [Premiers Pas](Getting-Started-fr) — Démarrer le serveur MCP
- [Contribuer](Contributing-fr) — Ajouter des endpoints

---

*Retour à l'[Accueil](Home-fr) | Propulsé par [googleadsagent.ai™](https://googleadsagent.ai)*
