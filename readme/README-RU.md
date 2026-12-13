<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# Trapar-waves Renovate Config

![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/renovate-config)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

---

[English](../README.md) | [中文](./README-CN.md) | [日本語](./README-JP.md)

> Общий Renovate preset для репозиториев Trapar Waves.

## Использование

В `renovate.json` каждого шаблонного репозитория:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>Trapar-waves/renovate-config"]
}
```

Renovate загружает [`default.json`](../default.json) из корня этого репозитория.

## Кратко о политике

- На базе `config:best-practices` (еженедельное обслуживание lockfile, ссылки на changelog, replacements и др.)
- `minimumReleaseAge`: 1 день, `internalChecksFilter`: flexible
- `rangeStrategy`: bump
- Группировка: React, Rsbuild, `@trapar-waves/*`
- Автомерж Renovate не используется: PR создаются и ждут проверки
- Их сливает плановая задача этого воркспейса (`.claude/skills/workspace-pr-sync`, Orca automation `renovate-pr-sync`): только ботовые PR с non-major обновлениями; конфликты, черновики и неклассифицированные типы пропускаются и попадают в `.merge-results.json`
- Major-обновления всегда сливаются вручную

## Локальная проверка

```bash
npx --yes -p renovate renovate-config-validator default.json
```

## Примечания

- `minimumReleaseAge` ограниченно поддерживается для обновлений lock file maintenance; см. [документацию Renovate](https://docs.renovatebot.com/key-concepts/minimum-release-age).
- После слияния изменений `default.json` в `main` репозитории с `extends` этого preset применят их при следующем запуске Renovate.

## Версионирование

Можно закрепить тег, например: `github>Trapar-waves/renovate-config#v1.0.0`.

## License

MIT License © 2025 Trapar Waves

## 🔗 Ссылки

- **Репозиторий:** https://github.com/Trapar-waves/renovate-config
- **Проблемы:** https://github.com/Trapar-waves/renovate-config/issues
- **Сайт:** https://trapar-waves.github.io/website/
- **Документация:** https://trapar-waves.github.io/website/docs/

---

Название вдохновлено волнами трапар из «Эврики 7» — мы просто делаем шаблоны, которые на них катаются.