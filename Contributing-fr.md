[English](Contributing) | **[Français](Contributing-fr)** | [Español](Contributing-es) | [中文](Contributing-zh) | [Nederlands](Contributing-nl) | [Русский](Contributing-ru) | [한국어](Contributing-ko)

---

# Contribuer à Agent Skills™

Merci de votre intérêt pour Agent Skills™ ! Ce guide explique comment contribuer au projet, que ce soit en ajoutant des compétences, en corrigeant des bugs ou en améliorant la documentation.

## Code de Conduite

Ce projet adhère au [Contributor Covenant](https://www.contributor-covenant.org/). En participant, vous vous engagez à respecter un environnement accueillant, inclusif et respectueux pour tous.

## Comment Contribuer

### Signaler un Bug

1. Vérifiez que le bug n'a pas déjà été signalé dans les [Issues](https://github.com/itallstartedwithaidea/agent-skills/issues)
2. Créez une nouvelle issue avec le modèle « Bug Report »
3. Incluez : étapes de reproduction, comportement attendu vs observé, environnement

### Proposer une Fonctionnalité

1. Ouvrez une issue avec le modèle « Feature Request »
2. Décrivez le cas d'usage et la valeur ajoutée
3. Attendez la validation de la communauté avant de commencer le développement

### Ajouter une Compétence

C'est la contribution la plus précieuse ! Suivez ces étapes :

1. **Fork** le dépôt et créez une branche : `git checkout -b skill/nom-de-la-competence`
2. **Créez** le répertoire de la compétence sous `skills/<categorie>/<nom>/`
3. **Rédigez** le fichier `SKILL.md` en suivant la [spécification du format](Architecture-fr#skill-format-specification)
4. **Ajoutez** des tests dans `tests/skills/<nom>.test.ts`
5. **Soumettez** une Pull Request

### Structure d'une Compétence

```
skills/google-ads/ma-competence/
├── SKILL.md          # Définition principale
├── examples/         # Exemples d'utilisation
│   ├── input.md
│   └── output.md
└── tests/            # Tests de validation
    └── skill.test.ts
```

## Normes de Qualité

Chaque compétence doit respecter ces critères :

| Critère | Exigence |
|---|---|
| **Instructions** | Claires, détaillées, étape par étape |
| **Exemples** | Au moins 2 exemples d'entrée/sortie |
| **Garde-fous** | Limites et cas d'erreur documentés |
| **Tests** | Tests automatisés qui passent |
| **Documentation** | SKILL.md complet et bien formaté |

## Processus de Revue

1. Les mainteneurs vérifient la conformité au format
2. Le moteur d'audit évalue la qualité de la compétence
3. La communauté fournit des retours sur la Pull Request
4. Après approbation, la compétence est fusionnée dans `main`

## Développement Local

```bash
# Cloner votre fork
git clone https://github.com/<votre-utilisateur>/agent-skills.git
cd agent-skills

# Installer les dépendances
npm install

# Lancer les tests
npm test

# Lancer l'audit sur une compétence
npm run audit -- --skill=ma-competence

# Démarrer en mode développement
npm run dev
```

## Questions ?

- Ouvrez une [Discussion](https://github.com/itallstartedwithaidea/agent-skills/discussions)
- Consultez la [FAQ](FAQ-fr)
- Rejoignez la communauté sur Discord

---

*Retour à l'[Accueil](Home-fr) | Propulsé par [googleadsagent.ai™](https://googleadsagent.ai)*
