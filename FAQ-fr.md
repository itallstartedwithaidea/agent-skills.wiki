[English](FAQ) | **[Français](FAQ-fr)** | [Español](FAQ-es) | [中文](FAQ-zh) | [Nederlands](FAQ-nl) | [Русский](FAQ-ru) | [한국어](FAQ-ko)

---

# Questions Fréquentes

Réponses aux questions les plus courantes sur Agent Skills™.

## Général

### Qu'est-ce qu'Agent Skills™ ?

Agent Skills™ est une bibliothèque open source de plus de 73 compétences structurées conçues pour les agents IA dans les IDE modernes. Chaque compétence est un fichier `SKILL.md` qui enseigne à votre agent comment accomplir une tâche spécifique avec une expertise de niveau professionnel.

### Quels IDE sont compatibles ?

Agent Skills™ fonctionne avec tout IDE prenant en charge les agents IA :
- **Cursor** — Intégration native via `.cursor/skills/`
- **Windsurf** — Via le serveur MCP
- **VS Code + Copilot** — Via le serveur MCP
- **Tout client MCP** — Accès complet via le protocole MCP

### Agent Skills™ est-il gratuit ?

Oui. Agent Skills™ est publié sous licence MIT. Vous pouvez l'utiliser, le modifier et le distribuer librement, y compris dans des projets commerciaux.

## Installation et Configuration

### Comment installer Agent Skills™ ?

Consultez le guide [Premiers Pas](Getting-Started-fr) pour les instructions détaillées. En résumé :

```bash
git clone https://github.com/itallstartedwithaidea/agent-skills.git
cd agent-skills && npm install
```

### Le serveur MCP est-il obligatoire ?

Non. Vous pouvez utiliser les compétences directement en les copiant dans le répertoire de compétences de votre IDE. Le serveur MCP est optionnel et offre un accès programmatique supplémentaire.

### Comment mettre à jour les compétences ?

```bash
cd agent-skills
git pull origin main
npm install
```

## Compétences

### Qu'est-ce qu'un fichier SKILL.md ?

Un fichier `SKILL.md` est un document Markdown structuré qui contient les instructions, exemples et garde-fous qu'un agent IA doit suivre pour accomplir une tâche spécifique. Voir la [spécification du format](Architecture-fr#skill-format-specification).

### Puis-je créer mes propres compétences ?

Absolument ! Suivez le guide [Contribuer](Contributing-fr) pour apprendre comment créer et partager vos propres compétences.

### Les noms de compétences sont-ils traduits ?

Non. Les noms de compétences restent en anglais car ce sont des identifiants techniques. Les descriptions et instructions peuvent être localisées.

## Buddy™ Agent

### Qu'est-ce que Buddy™ Agent ?

Buddy™ est l'agent orchestrateur d'Agent Skills™. Il gère le routage multi-modèle, le chargement automatique de compétences et l'audit de qualité. Voir [Architecture](Architecture-fr) pour les détails.

### Quels modèles IA sont supportés ?

Buddy™ prend en charge plusieurs fournisseurs :
- **Anthropic** — Claude Opus, Sonnet, Haiku
- **OpenAI** — GPT-4o, GPT-4o-mini, GPT-3.5
- **Google** — Gemini Pro, Gemini Flash

### Comment fonctionne le routage multi-modèle ?

Le routeur analyse la complexité de chaque requête et sélectionne automatiquement le modèle le plus adapté en termes de qualité, coût et vitesse. Voir [Architecture](Architecture-fr).

## Dépannage

### L'agent ne charge pas les compétences

1. Vérifiez que les fichiers sont dans le bon répertoire (`.cursor/skills/`)
2. Redémarrez votre IDE
3. Vérifiez les logs : `npm run dev -- --verbose`

### Le serveur MCP ne démarre pas

1. Vérifiez que le port 3000 est disponible
2. Vérifiez Node.js 18+ : `node --version`
3. Réinstallez les dépendances : `rm -rf node_modules && npm install`

## Voir Aussi

- [Premiers Pas](Getting-Started-fr) — Guide d'installation
- [Architecture](Architecture-fr) — Fonctionnement interne
- [Contribuer](Contributing-fr) — Comment participer

---

*Retour à l'[Accueil](Home-fr) | Propulsé par [googleadsagent.ai™](https://googleadsagent.ai)*
