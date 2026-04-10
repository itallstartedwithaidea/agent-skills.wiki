[English](Getting-Started) | **[Français](Getting-Started-fr)** | [Español](Getting-Started-es) | [中文](Getting-Started-zh) | [Nederlands](Getting-Started-nl) | [Русский](Getting-Started-ru) | [한국어](Getting-Started-ko)

---

# Premiers Pas avec Agent Skills™

Ce guide vous accompagne dans l'installation, la configuration et la première utilisation d'Agent Skills™ dans votre IDE.

## Prérequis

- **Node.js** 18+ et **npm** 9+
- Un IDE compatible avec les agents IA (Cursor, Windsurf, VS Code + Copilot)
- Git installé sur votre système
- (Optionnel) Clé API Claude pour les compétences Claude Mythos

## Installation

### Méthode 1 : Clone Git (Recommandée)

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills
npm install
```

### Méthode 2 : Paquet NPM

```bash
npm install -g @agent-skills/cli
agent-skills init mon-projet
```

### Méthode 3 : Serveur MCP

```bash
npm install -g @agent-skills/mcp-server
agent-skills-mcp --port 3000
```

## Configuration

Créez un fichier `.agent-skills.yml` à la racine de votre projet :

```yaml
version: "1.0"
skills:
  - google-ads/*
  - claude-mythos/*
agent:
  model: claude-sonnet-4
  audit: true
mcp:
  enabled: true
  port: 3000
```

## Démarrage Rapide {#quick-start}

### Étape 1 : Activer les Compétences

Dans Cursor, ajoutez les compétences au répertoire `.cursor/skills/` :

```bash
cp -r agent-skills/skills/ .cursor/skills/
```

### Étape 2 : Tester une Compétence

Ouvrez votre IDE et demandez à votre agent :

> « Crée une campagne Google Ads Search avec les meilleures pratiques pour un e-commerce de chaussures. »

L'agent chargera automatiquement la compétence **Google Ads Campaign Builder** et générera une campagne optimisée.

### Étape 3 : Utiliser le Serveur MCP

```bash
npm run mcp:start
```

Le serveur expose les compétences via le protocole MCP, permettant à tout client compatible d'y accéder.

## Structure du Projet

```
agent-skills/
├── skills/                  # Bibliothèque de compétences
│   ├── google-ads/          # Compétences Google Ads (12)
│   ├── claude-mythos/       # Compétences Claude Mythos (10)
│   ├── ai-engineering/      # Ingénierie IA (10)
│   └── ...                  # Autres catégories
├── buddy-agent/             # Agent orchestrateur Buddy™
├── mcp-server/              # Serveur MCP
├── audit-engine/            # Moteur d'audit
└── docs/                    # Documentation
```

## Vérification de l'Installation

```bash
# Vérifier que tout fonctionne
npm test

# Lancer l'audit sur vos compétences
npm run audit

# Démarrer en mode développement
npm run dev
```

## Prochaines Étapes

- Parcourez le [Catalogue des Compétences](Skills-Catalog-fr) pour découvrir toutes les compétences
- Explorez les [Compétences Google Ads](Google-Ads-Skills-fr) pour la gestion de campagnes
- Consultez l'[Architecture](Architecture-fr) pour comprendre le fonctionnement interne
- Lisez la [Référence API](API-Reference-fr) pour l'intégration MCP

---

*Retour à l'[Accueil](Home-fr) | Propulsé par [googleadsagent.ai™](https://googleadsagent.ai)*
