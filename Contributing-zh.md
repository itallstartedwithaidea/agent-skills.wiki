[English](Contributing) | [Français](Contributing-fr) | [Español](Contributing-es) | **[中文](Contributing-zh)** | [Nederlands](Contributing-nl) | [Русский](Contributing-ru) | [한국어](Contributing-ko)

---

# 贡献指南

感谢您对Agent Skills™的关注！本指南说明如何为项目做贡献，无论是添加技能、修复Bug还是改进文档。

## 行为准则

本项目遵循[贡献者公约](https://www.contributor-covenant.org/)。参与即表示您承诺维护一个友好、包容和尊重所有人的环境。

## 如何贡献

### 报告Bug

1. 检查该Bug是否已在[Issues](https://github.com/itallstartedwithaidea/agent-skills/issues)中报告
2. 使用"Bug Report"模板创建新的issue
3. 包含：复现步骤、预期行为与实际行为、环境信息

### 提议新功能

1. 使用"Feature Request"模板创建issue
2. 描述使用场景和附加价值
3. 等待社区验证后再开始开发

### 添加技能

这是最有价值的贡献！请按以下步骤操作：

1. **Fork**仓库并创建分支：`git checkout -b skill/skill-name`
2. **创建**技能目录：`skills/<category>/<name>/`
3. **编写**`SKILL.md`文件，遵循[格式规范](Architecture-zh#skill-format-specification)
4. **添加**测试到`tests/skills/<name>.test.ts`
5. **提交**Pull Request

### 技能目录结构

```
skills/google-ads/my-skill/
├── SKILL.md          # 主定义文件
├── examples/         # 使用示例
│   ├── input.md
│   └── output.md
└── tests/            # 验证测试
    └── skill.test.ts
```

## 质量标准

每项技能必须满足以下标准：

| 标准 | 要求 |
|---|---|
| **指令** | 清晰、详细、逐步说明 |
| **示例** | 至少2个输入/输出示例 |
| **护栏** | 记录限制和错误情况 |
| **测试** | 通过自动化测试 |
| **文档** | 完整且格式良好的SKILL.md |

## 审查流程

1. 维护者检查格式合规性
2. 审计引擎评估技能质量
3. 社区在Pull Request上提供反馈
4. 批准后，技能合并到`main`分支

## 本地开发

```bash
# 克隆您的fork
git clone https://github.com/<your-username>/agent-skills.git
cd agent-skills

# 安装依赖
npm install

# 运行测试
npm test

# 对技能运行审计
npm run audit -- --skill=my-skill

# 以开发模式启动
npm run dev
```

## 有问题？

- 发起一个[讨论](https://github.com/itallstartedwithaidea/agent-skills/discussions)
- 查看[常见问题](FAQ-zh)
- 加入Discord社区

---

*返回[首页](Home-zh) | 由[googleadsagent.ai™](https://googleadsagent.ai)提供支持*
