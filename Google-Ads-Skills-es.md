[English](Google-Ads-Skills) | [Français](Google-Ads-Skills-fr) | **[Español](Google-Ads-Skills-es)** | [中文](Google-Ads-Skills-zh) | [Nederlands](Google-Ads-Skills-nl) | [Русский](Google-Ads-Skills-ru) | [한국어](Google-Ads-Skills-ko)

---

# Habilidades de Google Ads — Gestión de Campañas con IA

12 habilidades especializadas que transforman tu agente IA en experto en Google Ads, capaz de crear, optimizar y auditar campañas publicitarias a gran escala.

## Vista General

Las habilidades de Google Ads cubren todo el ciclo de vida publicitario — desde la investigación de palabras clave hasta la auditoría de rendimiento. Cada habilidad codifica las mejores prácticas de Google y las estrategias probadas de expertos del sector.

```mermaid
graph LR
    A[Investigación] --> B[Creación]
    B --> C[Optimización]
    C --> D[Análisis]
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

## Habilidades Detalladas

### 1. Campaign Builder
**Nivel:** Avanzado | **Archivo:** `skills/google-ads/campaign-builder/SKILL.md`

Crea campañas completas de Google Ads con estructura óptima: grupos de anuncios, palabras clave, extensiones y configuración de targeting. Maneja campañas de Búsqueda, Display, Video y App.

### 2. Keyword Research
**Nivel:** Intermedio | **Archivo:** `skills/google-ads/keyword-research/SKILL.md`

Realiza investigación exhaustiva de palabras clave con análisis de volumen, competencia, CPC estimado e intención de búsqueda. Genera listas de palabras clave negativas.

### 3. Ad Copy Generator
**Nivel:** Intermedio | **Archivo:** `skills/google-ads/ad-copy-generator/SKILL.md`

Redacta anuncios de texto optimizados respetando límites de caracteres, integrando llamadas a la acción efectivas y argumentos de venta únicos.

### 4. Bid Strategy Optimizer
**Nivel:** Avanzado | **Archivo:** `skills/google-ads/bid-strategy/SKILL.md`

Analiza el rendimiento y recomienda la estrategia de puja óptima: CPA objetivo, ROAS objetivo, Maximizar conversiones o pujas manuales.

### 5. Audience Targeting
**Nivel:** Avanzado | **Archivo:** `skills/google-ads/audience-targeting/SKILL.md`

Configura targeting de audiencia avanzado: audiencias similares, remarketing, segmentos personalizados, datos demográficos y targeting por intención.

### 6. Performance Max
**Nivel:** Avanzado | **Archivo:** `skills/google-ads/performance-max/SKILL.md`

Crea y configura campañas Performance Max con grupos de assets, señales de audiencia y objetivos de conversión optimizados.

### 7. Budget Allocator
**Nivel:** Intermedio | **Archivo:** `skills/google-ads/budget-allocator/SKILL.md`

Analiza el rendimiento por campaña y recomienda una distribución óptima del presupuesto para maximizar el retorno de inversión.

### 8. A/B Test Designer
**Nivel:** Intermedio | **Archivo:** `skills/google-ads/ab-test/SKILL.md`

Diseña experimentos A/B rigurosos para anuncios, páginas de destino y estrategias de puja con cálculo de significancia estadística.

### 9. Conversion Tracking
**Nivel:** Avanzado | **Archivo:** `skills/google-ads/conversion-tracking/SKILL.md`

Configura seguimiento de conversiones mediante Google Tag, API de conversiones del lado del servidor e integración con Google Analytics 4.

### 10. Shopping Campaigns
**Nivel:** Avanzado | **Archivo:** `skills/google-ads/shopping/SKILL.md`

Crea y optimiza campañas de Google Shopping: feeds de productos, grupos de productos, pujas por prioridad y promociones.

### 11. Script Automation
**Nivel:** Experto | **Archivo:** `skills/google-ads/scripts/SKILL.md`

Desarrolla scripts de Google Ads en JavaScript para automatizar tareas: informes, alertas, ajustes de pujas y gestión de feeds.

### 12. Audit & Diagnostics
**Nivel:** Experto | **Archivo:** `skills/google-ads/audit/SKILL.md`

Realiza auditoría completa de la cuenta de Google Ads: estructura, calidad, rendimiento, oportunidades perdidas y recomendaciones de optimización.

![Motor de auditoría](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/audit-engine.png)

## Uso

```bash
# Activar todas las habilidades de Google Ads
cp -r agent-skills/skills/google-ads/ .cursor/skills/

# O a través del servidor MCP
curl http://localhost:3000/skills/google-ads
```

## Ver También

- [Catálogo de Habilidades](Skills-Catalog-es) — Todas las categorías
- [Arquitectura](Architecture-es) — Funcionamiento interno
- [Referencia de API](API-Reference-es) — Endpoints MCP

---

*Volver al [Inicio](Home-es) | Impulsado por [googleadsagent.ai™](https://googleadsagent.ai)*
