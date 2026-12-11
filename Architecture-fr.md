[English](Architecture) | **[Français](Architecture-fr)** | [Español](Architecture-es) | [中文](Architecture-zh) | [Nederlands](Architecture-nl) | [Русский](Architecture-ru) | [한국어](Architecture-ko)

---

# Architecture — Comment Fonctionne Agent Skills™

Ce document décrit l'architecture interne d'Agent Skills™, y compris le format des compétences, l'agent Buddy™, le serveur MCP et le moteur d'audit.

## Vue d'Ensemble de l'Architecture

![Architecture de Buddy Agent](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/buddy-agent-architecture.png)

```mermaid
graph TB
    subgraph IDE["IDE (Cursor / Windsurf / VS Code)"]
        User[Utilisateur]
        Agent[Agent IA]
    end
    
    subgraph BuddyAgent["Buddy™ Agent"]
        Router[Routeur Multi-Modèle]
        Loader[Chargeur de Compétences]
        Audit[Moteur d'Audit]
    end
    
    subgraph Skills["Bibliothèque de Compétences"]
        SK1[Google Ads]
        SK2[Claude Mythos]
        SK3[AI Engineering]
        SK4[Autres...]
    end
    
    subgraph MCP["Serveur MCP"]
        API[API REST]
        WSS[WebSocket]
    end
    
    User --> Agent
    Agent --> Router
    Router --> Loader
    Loader --> Skills
    Router --> Audit
    Agent --> MCP
    MCP --> Skills
```

## Cycle de Vie de l'Agent

![Cycle de vie de l'agent](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/agent-lifecycle.png)

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant A as Agent IA
    participant B as Buddy™
    participant S as Compétences
    participant Au as Audit
    
    U->>A: Demande
    A->>B: Analyse de la requête
    B->>S: Charge la compétence pertinente
    S-->>B: Instructions SKILL.md
    B->>A: Prompt enrichi
    A->>U: Exécution experte
    A->>Au: Journal d'exécution
    Au-->>B: Score de qualité
```

## Spécification du Format de Compétence {#skill-format-specification}

Chaque compétence est définie dans un fichier `SKILL.md` suivant une structure standardisée :

```markdown
# Nom de la Compétence

> Description brève en une ligne

## Métadonnées
- **Catégorie :** google-ads | claude-mythos | ai-engineering | ...
- **Niveau :** Débutant | Intermédiaire | Avancé | Expert
- **Modèles :** claude-sonnet-5-5, gpt-6.2-sol, gemini-4-carbon
- **Tags :** mot-clé1, mot-clé2

## Quand Utiliser
Conditions de déclenchement et cas d'usage.

## Instructions
Instructions pas à pas que l'agent doit suivre.

## Exemples
Exemples d'entrée/sortie concrets.

## Garde-fous
Contraintes et limites à respecter.
```

### Champs Obligatoires

| Champ | Description |
|---|---|
| `Nom` | Identifiant unique de la compétence |
| `Description` | Résumé d'une ligne |
| `Catégorie` | Classification dans la taxonomie |
| `Niveau` | Complexité requise |
| `Instructions` | Étapes d'exécution détaillées |

### Champs Optionnels

| Champ | Description |
|---|---|
| `Modèles` | Modèles recommandés |
| `Tags` | Mots-clés pour la recherche |
| `Exemples` | Démonstrations d'utilisation |
| `Garde-fous` | Limites et avertissements |

## Routage Multi-Modèle

![Routage Multi-Modèle](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/images/multi-model-routing.png)

Le routeur multi-modèle analyse chaque requête et sélectionne le modèle optimal en fonction de la complexité, du coût et de la spécialisation requise.

| Critère | Modèle Sélectionné |
|---|---|
| Tâches complexes, raisonnement long | Claude Opus / GPT-6.2 Sol |
| Tâches courantes, bonne qualité | Claude Sonnet / GPT-6 Luna |
| Tâches rapides, faible coût | Claude Haiku / GPT-6 Luna |
| Tâches multimodales | Gemini Pro / GPT-6.2 Sol |

## Moteur d'Audit

Le moteur d'audit évalue chaque exécution de compétence sur plusieurs critères :

- **Complétude** — Toutes les étapes ont-elles été suivies ?
- **Exactitude** — Les résultats sont-ils corrects ?
- **Conformité** — Les garde-fous ont-ils été respectés ?
- **Performance** — Temps d'exécution et utilisation des tokens

## Voir Aussi

- [Référence API](API-Reference-fr) — Documentation détaillée des endpoints
- [Catalogue des Compétences](Skills-Catalog-fr) — Liste complète des compétences
- [Contribuer](Contributing-fr) — Comment ajouter de nouvelles compétences

---

*Retour à l'[Accueil](Home-fr) | Propulsé par [googleadsagent.ai™](https://googleadsagent.ai)*
