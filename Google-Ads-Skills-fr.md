[English](Google-Ads-Skills) | **[Français](Google-Ads-Skills-fr)** | [Español](Google-Ads-Skills-es) | [中文](Google-Ads-Skills-zh) | [Nederlands](Google-Ads-Skills-nl) | [Русский](Google-Ads-Skills-ru) | [한국어](Google-Ads-Skills-ko)

---

# Compétences Google Ads — Gestion de Campagnes par IA

12 compétences spécialisées qui transforment votre agent IA en expert Google Ads, capable de créer, optimiser et auditer des campagnes publicitaires à grande échelle.

## Vue d'Ensemble

Les compétences Google Ads couvrent l'intégralité du cycle de vie publicitaire — de la recherche de mots-clés à l'audit de performances. Chaque compétence encode les meilleures pratiques de Google et les stratégies éprouvées des experts du secteur.

```mermaid
graph LR
    A[Recherche] --> B[Création]
    B --> C[Optimisation]
    C --> D[Analyse]
    D --> A
    
    A --- A1[Keyword Research]
    A --- A2[Audience Targeting]
    B --- B1[Campaign Builder]
    B --- B2[Ad Copy Generator]
    B --- B3[Performance Max]
    B --- B4[Shopping Campaigns]
    C --- C1[Bid Strategy Optimizer]
    C --- C2[Budget Allocator]
    C --- C3[A/B Test Designer]
    D --- D1[Conversion Tracking]
    D --- D2[Script Automation]
    D --- D3[Audit & Diagnostics]
```

## Compétences Détaillées

### 1. Campaign Builder
**Niveau :** Avancé | **Fichier :** `skills/google-ads/campaign-builder/SKILL.md`

Crée des campagnes Google Ads complètes avec la structure optimale : groupes d'annonces, mots-clés, extensions et paramètres de ciblage. Gère les campagnes Search, Display, Video et App.

### 2. Keyword Research
**Niveau :** Intermédiaire | **Fichier :** `skills/google-ads/keyword-research/SKILL.md`

Effectue une recherche approfondie de mots-clés avec analyse de volume, concurrence, CPC estimé et intention de recherche. Génère des listes de mots-clés négatifs.

### 3. Ad Copy Generator
**Niveau :** Intermédiaire | **Fichier :** `skills/google-ads/ad-copy-generator/SKILL.md`

Rédige des annonces textuelles optimisées respectant les limites de caractères, intégrant des appels à l'action efficaces et des arguments de vente uniques.

### 4. Bid Strategy Optimizer
**Niveau :** Avancé | **Fichier :** `skills/google-ads/bid-strategy/SKILL.md`

Analyse les performances et recommande la stratégie d'enchères optimale : CPA cible, ROAS cible, Maximiser les conversions ou enchères manuelles.

### 5. Audience Targeting
**Niveau :** Avancé | **Fichier :** `skills/google-ads/audience-targeting/SKILL.md`

Configure le ciblage d'audience avancé : audiences similaires, remarketing, segments personnalisés, données démographiques et ciblage par intention.

### 6. Performance Max
**Niveau :** Avancé | **Fichier :** `skills/google-ads/performance-max/SKILL.md`

Crée et configure des campagnes Performance Max avec groupes d'assets, signaux d'audience et objectifs de conversion optimisés.

### 7. Budget Allocator
**Niveau :** Intermédiaire | **Fichier :** `skills/google-ads/budget-allocator/SKILL.md`

Analyse la performance par campagne et recommande une répartition optimale du budget pour maximiser le retour sur investissement.

### 8. A/B Test Designer
**Niveau :** Intermédiaire | **Fichier :** `skills/google-ads/ab-test/SKILL.md`

Conçoit des expériences A/B rigoureuses pour les annonces, pages d'atterrissage et stratégies d'enchères avec calcul de significativité statistique.

### 9. Conversion Tracking
**Niveau :** Avancé | **Fichier :** `skills/google-ads/conversion-tracking/SKILL.md`

Configure le suivi de conversions via Google Tag, API de conversions côté serveur et intégration Google Analytics 4.

### 10. Shopping Campaigns
**Niveau :** Avancé | **Fichier :** `skills/google-ads/shopping/SKILL.md`

Crée et optimise les campagnes Google Shopping : flux de produits, groupes de produits, enchères par priorité et promotions.

### 11. Script Automation
**Niveau :** Expert | **Fichier :** `skills/google-ads/scripts/SKILL.md`

Développe des scripts Google Ads en JavaScript pour automatiser les tâches : rapports, alertes, ajustements d'enchères et gestion de flux.

### 12. Audit & Diagnostics
**Niveau :** Expert | **Fichier :** `skills/google-ads/audit/SKILL.md`

Réalise un audit complet du compte Google Ads : structure, qualité, performances, opportunités manquées et recommandations d'optimisation.

![Moteur d'audit](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/audit-engine.png)

## Utilisation

```bash
# Activer toutes les compétences Google Ads
cp -r agent-skills/skills/google-ads/ .cursor/skills/

# Ou via le serveur MCP
curl http://localhost:3000/skills/google-ads
```

## Voir Aussi

- [Catalogue des Compétences](Skills-Catalog-fr) — Toutes les catégories
- [Architecture](Architecture-fr) — Fonctionnement interne
- [Référence API](API-Reference-fr) — Endpoints MCP

---

*Retour à l'[Accueil](Home-fr) | Propulsé par [googleadsagent.ai™](https://googleadsagent.ai)*
