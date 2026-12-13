<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# Trapar-waves Renovate Config

![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/renovate-config)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

---

[English](../README.md) | [日本語](./README-JP.md) | [Русский язык](./README-RU.md)

> Trapar Waves 各仓库共用的 Renovate preset。

## 使用方式

在各模板仓库的 `renovate.json` 中：

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>Trapar-waves/renovate-config"]
}
```

Renovate 会加载本仓库根目录的 [`default.json`](../default.json)。

## 策略摘要

- 基于 `config:best-practices`（每周 lockfile 维护、changelog 链接、replacements 等）
- `minimumReleaseAge`: 1 天，`internalChecksFilter`: flexible
- `rangeStrategy`: bump
- 分组：React、Rsbuild、`@trapar-waves/*`
- 不使用 Renovate 自动合并：PR 开出后交由审查
- 由本工作区的定时任务合并（`.claude/skills/workspace-pr-sync`，Orca automation `renovate-pr-sync`）：只合并机器人提交的非 major PR；冲突、草稿与无法归类的更新类型一律跳过并记录到 `.merge-results.json`
- Major 更新始终由人工合并

## 本地校验

```bash
npx --yes -p renovate renovate-config-validator default.json
```

## 注意事项

- `minimumReleaseAge` 对 lock file maintenance 类更新支持有限，详见 [Renovate 文档](https://docs.renovatebot.com/key-concepts/minimum-release-age)。
- 修改 `default.json` 合并到 `main` 后，所有 `extends` 本 preset 的仓库会在下一轮 Renovate 运行中生效。

## 版本

可选通过 tag 钉版本，例如：`github>Trapar-waves/renovate-config#v1.0.0`。

## License

MIT License © 2025 Trapar Waves

## 🔗 链接

- **仓库：** https://github.com/Trapar-waves/renovate-config
- **问题：** https://github.com/Trapar-waves/renovate-config/issues
- **网站：** https://trapar-waves.github.io/website/
- **文档：** https://trapar-waves.github.io/website/docs/

---

名字取自《交响诗篇》中的 trapar 波——我们只是造一些能乘上它们的模板。