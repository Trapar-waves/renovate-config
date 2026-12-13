<p align="center">
  <img src="assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# Trapar-waves Renovate Config

![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/renovate-config)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[中文](./readme/README-CN.md) | [日本語](./readme/README-JP.md) | [Русский язык](./readme/README-RU.md)

> Shared Renovate preset for Trapar Waves repositories.

## Usage

In each repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>Trapar-waves/renovate-config"]
}
```

Renovate loads [`default.json`](./default.json) from the root of this repository.

## Policy summary

- Based on `config:best-practices` (weekly lockfile maintenance, changelog links, replacements, and more)
- `minimumReleaseAge`: 1 day, `internalChecksFilter`: flexible
- `rangeStrategy`: bump
- Grouped updates: React, Rsbuild, `@trapar-waves/*`
- No Renovate automerge: PRs are opened and left for review
- This workspace merges them on a schedule (`.claude/skills/workspace-pr-sync` run by the Orca automation `renovate-pr-sync`): bot-authored non-major PRs only; conflicts, drafts and unclassified update types are skipped and reported in `.merge-results.json`
- Major updates are always merged by a human

## Local validation

```bash
npx --yes -p renovate renovate-config-validator default.json
```

## Notes

- `minimumReleaseAge` has limited support for lock file maintenance updates; see the [Renovate documentation](https://docs.renovatebot.com/key-concepts/minimum-release-age).
- After changes to `default.json` are merged into `main`, repositories that extend this preset pick them up on the next Renovate run.

## Versioning

You can pin a release tag, for example: `github>Trapar-waves/renovate-config#v1.0.0`.

## License

MIT License © 2025 Trapar Waves

## 🔗 Links

- **Repository:** https://github.com/Trapar-waves/renovate-config
- **Issues:** https://github.com/Trapar-waves/renovate-config/issues
- **Website:** https://trapar-waves.github.io/website/
- **Docs:** https://trapar-waves.github.io/website/docs/

---

Named after the trapar waves of Eureka Seven — we just build templates that ride them.
