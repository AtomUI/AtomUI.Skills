# AtomUI Skills

[简体中文](README.md)

A collection of skills for AI coding assistants working in the AtomUI ecosystem. Draft Git commit messages, review and fix code comments, upgrade AtomUI dependencies in consuming projects, apply API migrations, and create and maintain language packs.

The skills follow the Agent Skills open standard and support Claude Code, Codex, and Cursor. [Agent Skills specification](https://agentskills.io/specification)

## Quick start

Run these commands in the project where you want to use the skills. Node.js and `npx` are required.

**List available skills**

```bash
npx skills add AtomUI/AtomUI.Skills --list
```

**Install interactively**

```bash
npx skills add AtomUI/AtomUI.Skills
```

**Install a single skill by name**

```bash
npx skills add AtomUI/AtomUI.Skills --skill git-commit
```

Pass a skill name from the table below to `--skill`. It matches the `name` field in `SKILL.md`.

## Skills

<!-- The skills list is generated from catalog.json, SKILL.md, and skill.json. -->

| Skill | Purpose | Category | Version |
| --- | --- | --- | --- |
| [`git-commit`](skills/Development/git-commit/SKILL.md) | Drafts Git commit messages, checks the staged changes, and creates and verifies local commits when explicitly authorized. Use for “msg”, “commit msg”, “写提交信息”, “提交前检查”, “提交”, or “创建 commit” in a Git context. | `Development` | 1.0.0 |
| [`upgrade-project-atomui`](skills/Development/upgrade-project-atomui/SKILL.md) | Assess or upgrade AtomUI NuGet packages in consuming apps and libraries. Check API breaks, migrate C#, AXAML and themes, and diagnose build or runtime regressions outside the framework repository. | `Development` | 1.3.0 |
| [`review-and-fix-atomui-ecosystem-code-comments`](skills/Development/review-and-fix-atomui-ecosystem-code-comments/SKILL.md) | Use when reviewing or fixing source comments in AtomUI and its ecosystem projects, including missing XML documentation, control and theme contracts, or staged pre-commit comment reviews. | `Development` | 1.0.0 |
| [`atomui-create-language-pack`](skills/Development/atomui-create-language-pack/SKILL.md) | Creates, updates and verifies static XLIFF 2.1 NuGet language packs when adding a locale or syncing translations for third-party or official components that use AtomUI Localization and standard PackageReference integration. | `Development` | 1.0.0 |

[AtomUI source comment guidelines (v1.0 reference, Chinese)](skills/Development/review-and-fix-atomui-ecosystem-code-comments/references/atomui-code-comment-guidelines.md)

## Upgrade AtomUI in your project

```bash
npx skills add AtomUI/AtomUI.Skills --skill upgrade-project-atomui
```

Ask your assistant to “upgrade AtomUI to the latest stable release and verify the project” or “assess the impact of this version without editing files.” If you have already upgraded, share the error and target version.

`upgrade-atomui-package-references` has been renamed to `upgrade-project-atomui`. Install the new name and update explicit invocations. Once you confirm the new skill is available, disable the old copy.

## Contributing

1. Choose an enabled top-level category on atomui.net and create a directory at `skills/<category>/<skill-key>/`. [Skill template](template/AtomUIOSS/)
2. Write `SKILL.md` and `skill.json` with the same directory name, skill key, and `name`. [Authoring guidelines (Chinese)](docs/standards/skill-authoring.md) · [Metadata reference (Chinese)](docs/standards/skill-metadata.md)
3. Register the skill in its category and check that the catalog path matches the directory. [Catalog](catalog.json) · [Repository specification (Chinese)](docs/standards/skillshub-engineering.md)

## License

[MIT License](LICENSE)
