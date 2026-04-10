[English](Google-Ads-Skills) | [Français](Google-Ads-Skills-fr) | [Español](Google-Ads-Skills-es) | **[中文](Google-Ads-Skills-zh)** | [Nederlands](Google-Ads-Skills-nl) | [Русский](Google-Ads-Skills-ru) | [한국어](Google-Ads-Skills-ko)

---

# Google Ads技能 — AI驱动的广告管理

12项专业技能，将您的AI代理转变为Google Ads专家，能够大规模创建、优化和审计广告活动。

## 概览

Google Ads技能覆盖广告的完整生命周期——从关键词研究到效果审计。每项技能都编码了Google最佳实践和行业专家的成熟策略。

```mermaid
graph LR
    A[研究] --> B[创建]
    B --> C[优化]
    C --> D[分析]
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

## 技能详情

### 1. Campaign Builder
**级别：** 高级 | **文件：** `skills/google-ads/campaign-builder/SKILL.md`

创建完整的Google Ads广告系列，包含最优结构：广告组、关键词、扩展和定位设置。支持搜索、展示、视频和应用广告系列。

### 2. Keyword Research
**级别：** 中级 | **文件：** `skills/google-ads/keyword-research/SKILL.md`

进行深入的关键词研究，包括搜索量分析、竞争程度、预估CPC和搜索意图分析。生成否定关键词列表。

### 3. Ad Copy Generator
**级别：** 中级 | **文件：** `skills/google-ads/ad-copy-generator/SKILL.md`

撰写优化的文字广告，遵守字符限制，融入有效的行动号召和独特卖点。

### 4. Bid Strategy Optimizer
**级别：** 高级 | **文件：** `skills/google-ads/bid-strategy/SKILL.md`

分析效果数据并推荐最优出价策略：目标CPA、目标ROAS、最大化转化或手动出价。

### 5. Audience Targeting
**级别：** 高级 | **文件：** `skills/google-ads/audience-targeting/SKILL.md`

配置高级受众定位：相似受众、再营销、自定义细分、人口统计和意向定位。

### 6. Performance Max
**级别：** 高级 | **文件：** `skills/google-ads/performance-max/SKILL.md`

创建和配置Performance Max广告系列，包括资产组、受众信号和优化的转化目标。

### 7. Budget Allocator
**级别：** 中级 | **文件：** `skills/google-ads/budget-allocator/SKILL.md`

按广告系列分析效果，推荐最优预算分配以最大化投资回报率。

### 8. A/B Test Designer
**级别：** 中级 | **文件：** `skills/google-ads/ab-test/SKILL.md`

为广告、着陆页和出价策略设计严谨的A/B实验，包含统计显著性计算。

### 9. Conversion Tracking
**级别：** 高级 | **文件：** `skills/google-ads/conversion-tracking/SKILL.md`

通过Google Tag、服务器端转化API和Google Analytics 4集成配置转化跟踪。

### 10. Shopping Campaigns
**级别：** 高级 | **文件：** `skills/google-ads/shopping/SKILL.md`

创建和优化Google购物广告系列：产品Feed、产品组、优先级出价和促销活动。

### 11. Script Automation
**级别：** 专家 | **文件：** `skills/google-ads/scripts/SKILL.md`

用JavaScript开发Google Ads脚本，自动化任务：报告、告警、出价调整和Feed管理。

### 12. Audit & Diagnostics
**级别：** 专家 | **文件：** `skills/google-ads/audit/SKILL.md`

对Google Ads账户进行全面审计：结构、质量、效果、错失的机会和优化建议。

![审计引擎](https://raw.githubusercontent.com/itallstartedwithaidea/agent-skills/main/assets/screenshots/audit-engine.png)

## 使用方法

```bash
# 激活所有Google Ads技能
cp -r agent-skills/skills/google-ads/ .cursor/skills/

# 或通过MCP服务器
curl http://localhost:3000/skills/google-ads
```

## 另请参阅

- [技能目录](Skills-Catalog-zh) — 所有类别
- [架构](Architecture-zh) — 内部工作原理
- [API参考](API-Reference-zh) — MCP端点

---

*返回[首页](Home-zh) | 由[googleadsagent.ai™](https://googleadsagent.ai)提供支持*
