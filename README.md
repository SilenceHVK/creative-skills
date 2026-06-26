# Creative Skills

个人优先的 agent / Claude skill 仓库，用于沉淀可复用的工作流、技巧和参考资料。

这个仓库主要服务于我自己的日常使用，同时保持清晰的 GitHub 展示，方便未来复用和参考。

## 仓库结构

```text
creative-skills/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── skills/
│   ├── README.md
│   └── _template/
│       └── SKILL.md
└── docs/
    └── superpowers/
        ├── specs/
        └── plans/
```

## Skills

所有 skill 都放在 `skills/` 目录下。每个 skill 使用独立目录：

```text
skills/
└── skill-name/
    └── SKILL.md
```

新增 skill 时，可以从 `skills/_template/SKILL.md` 开始复制和修改。

## 创建新 Skill

1. 复制模板目录：

   ```bash
   cp -R skills/_template skills/my-new-skill
   ```

2. 编辑 `skills/my-new-skill/SKILL.md`。
3. 更新 frontmatter 中的 `name` 和 `description`。
4. 用经过验证、可复用的指导内容替换模板文本。
5. 确认 skill 可用后再提交。

## 使用约定

- `_template` 只是模板，不是可直接使用的正式 skill。
- 真实 skill 在标记为完成前应先经过测试。
- 每个 skill 应聚焦一个可复用的工作流、技巧或参考主题。
- 支持文件只在确有必要时添加，例如示例、脚本、模板或较长参考资料。

## 许可证

本仓库使用 MIT License。详见 [LICENSE](LICENSE)。
