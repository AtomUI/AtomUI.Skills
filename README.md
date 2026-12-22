# AtomUI Skills

[English](README.en.md)

面向 AtomUI 生态开发的 AI 编程助手技能库。提供 Git 提交消息起草、代码注释检查与补齐、AtomUI 依赖升级与 API 迁移，以及多语言包创建与维护工作流。

技能遵循 Agent Skills 开放规范，支持 Claude Code、Codex 和 Cursor。 [Agent Skills 规范](https://agentskills.io/specification)

## 快速开始

在要使用技能的项目目录运行命令。需要 Node.js 和 `npx`。

**查看可用技能**

```bash
npx skills add AtomUI/AtomUI.Skills --list
```

**交互式安装**

```bash
npx skills add AtomUI/AtomUI.Skills
```

**按名称安装单个技能**

```bash
npx skills add AtomUI/AtomUI.Skills --skill git-commit
```

`--skill` 使用下表中的技能名，对应 `SKILL.md` 的 `name` 字段。

## 技能一览

<!-- 技能列表由 catalog.json、SKILL.md 和 skill.json 生成。 -->

| 技能 | 用途 | 分类 | 版本 |
| --- | --- | --- | --- |
| [`git-commit`](skills/Development/git-commit/SKILL.md) | 检查 Git 暂存改动，按仓库约定起草提交消息，并在用户明确授权后创建和核验本地提交。 | `Development` | 1.0.0 |
| [`upgrade-project-atomui`](skills/Development/upgrade-project-atomui/SKILL.md) | 评估和升级客户项目中的 AtomUI 包，逐条核对 API Breaks，迁移 C#、AXAML 和主题，验证实际交互。 | `Development` | 1.3.0 |
| [`review-and-fix-atomui-ecosystem-code-comments`](skills/Development/review-and-fix-atomui-ecosystem-code-comments/SKILL.md) | 检查并补齐 AtomUI 及生态项目中的源码注释，覆盖公开 API、控件与主题契约、实现说明和提交前暂存审查。 | `Development` | 1.0.0 |
| [`atomui-create-language-pack`](skills/Development/atomui-create-language-pack/SKILL.md) | 为采用 AtomUI Localization 的第三方或官方组件创建、更新和验证 XLIFF 2.1 静态 NuGet 语言包，支持标准 PackageReference 引入。 | `Development` | 1.0.0 |

[AtomUI 源码注释规范（1.0 详细参考）](skills/Development/review-and-fix-atomui-ecosystem-code-comments/references/atomui-code-comment-guidelines.md)

## 升级项目中的 AtomUI

```bash
npx skills add AtomUI/AtomUI.Skills --skill upgrade-project-atomui
```

在项目中告诉助手「将 AtomUI 升到最新稳定版并验证」，或「先评估升级到指定版本的影响，不要改文件」。如果已经升级，可以直接提供报错和目标版本。

原技能 `upgrade-atomui-package-references` 已更名为 `upgrade-project-atomui`。已安装旧版的开发者请按新名称安装并更新显式调用。确认新技能可用后，再停用旧副本。

## 贡献指南

1. 选用 atomui.net 已启用的顶层分类，在 `skills/<category>/<skill-key>/` 创建技能目录。 [技能模板](template/AtomUIOSS/)
2. 编写 `SKILL.md` 和 `skill.json`，使目录名、技能 Key 和 `name` 一致。 [技能编写规范](docs/standards/skill-authoring.md) · [元数据规范](docs/standards/skill-metadata.md)
3. 将技能登记到对应分类，并核对登记路径和实际目录。 [目录清单](catalog.json) · [工程规范](docs/standards/skillshub-engineering.md)

## 许可证

[MIT License](LICENSE)
