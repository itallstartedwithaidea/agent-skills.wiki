[English](Contributing) | [Français](Contributing-fr) | [Español](Contributing-es) | [中文](Contributing-zh) | **[Nederlands](Contributing-nl)** | [Русский](Contributing-ru) | [한국어](Contributing-ko)

---

# Bijdragen aan Agent Skills™

> Leer hoe u kunt bijdragen aan het Agent Skills™-project — van het rapporteren van bugs tot het creëren van nieuwe vaardigheden.

## Hoe Bijdragen

We verwelkomen bijdragen van de gemeenschap! Hier zijn de manieren waarop u kunt helpen:

### 1. Nieuwe Vaardigheid Creëren

```mermaid
graph LR
    A[Fork Repository] --> B[Maak Branch]
    B --> C[Schrijf SKILL.md]
    C --> D[Voeg Tests Toe]
    D --> E[Open Pull Request]
    E --> F[Code Review]
    F --> G[Samengevoegd!]
```

**Stappen:**

1. Fork de repository op GitHub
2. Maak een feature-branch: `git checkout -b skill/mijn-nieuwe-vaardigheid`
3. Schrijf uw `SKILL.md` volgens het [vaardigheidsformaat](Architecture-nl#vaardigheidsformaat-specificatie)
4. Voeg tests toe in de `tests/`-map
5. Open een Pull Request

### 2. Bugs Rapporteren

Open een [GitHub Issue](https://github.com/itallstartedwithaidea/agent-skills/issues) met:
- Beschrijving van het probleem
- Stappen om te reproduceren
- Verwacht vs. werkelijk gedrag
- Omgevingsinformatie

### 3. Documentatie Verbeteren

Verbeteringen aan de documentatie zijn altijd welkom, inclusief:
- Typefouten corrigeren
- Voorbeelden toevoegen
- Vertalingen verbeteren
- Onduidelijke secties verduidelijken

## Richtlijnen voor Vaardigheden

| Criterium | Vereiste |
|-----------|---------|
| Formaat | Geldig `SKILL.md` met alle verplichte secties |
| Kwaliteit | Professioneel geschreven, duidelijke instructies |
| Tests | Minimaal 3 testgevallen |
| Documentatie | Beschrijving, voorbeelden en gebruiksscenario's |
| Uniekheid | Geen duplicaat van bestaande vaardigheden |

## Code Stijl

- TypeScript voor alle broncode
- ESLint en Prettier configuratie volgen
- Commitberichten in conventioneel formaat: `feat:`, `fix:`, `docs:`

## Code of Conduct

We verwachten dat alle bijdragers zich houden aan onze gedragscode. Behandel iedereen met respect en creëer een inclusieve omgeving.

## Gerelateerde Pagina's

- 🏗️ [Architectuur](Architecture-nl) — Vaardigheidsformaat
- ❓ [FAQ](FAQ-nl) — Veelgestelde vragen
- 🗺️ [Routekaart](Roadmap-nl) — Toekomstplannen

---

*Terug naar [Startpagina](Home-nl)*
