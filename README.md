# Renovate Config — alexcarol

Shared [Renovate](https://docs.renovatebot.com/) configuration for all repositories in the `alexcarol` GitHub account.

This repository uses Renovate's [shareable config presets](https://docs.renovatebot.com/config-presets/) feature. Each repo includes a small `renovate.json` that extends this shared preset — keeping per-repo configs minimal.

## How It Works

Renovate looks for `default.json` in `<user>/renovate-config` when a repo extends `github>alexcarol/renovate-config`. The preset is applied as a baseline; any per-repo `renovate.json` rules are merged on top.

Each repo needs a `renovate.json` that extends this preset:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>alexcarol/renovate-config"]
}
```

## What's Included

| Rule | Description |
|------|-------------|
| `config:best-practices` | Renovate's recommended base configuration |
| `packages:stylelint` | Stylelint ecosystem awareness |
| Weekly schedule | Renovate only opens/updates PRs early Monday morning (security fixes are exempt) |
| Non-major grouping | All minor, patch, digest and pin updates land in one `all non-major dependencies` PR |
| Major grouping | All major updates land in one `all major dependencies` PR (never automerged) |
| GitHub Actions grouping | Every GitHub Actions update (major, minor, patch, digest) lands in one `GitHub Actions` PR |
| Lock file maintenance | Monthly lock file refresh PR |
| Cloudflare grouping | Groups `wrangler` updates into a single PR; `compatibility_date` gets its own monthly PR |
| Dev tooling automerge | Auto-merges minor/patch updates for ESLint, Stylelint, Karma, and Jasmine packages |

Net effect: a repo sees at most a handful of Renovate PRs at a time (non-major, major, GitHub Actions, dev tooling, Cloudflare, lock file maintenance) instead of one PR per dependency.

## Adding Repo-Specific Rules

Add extra rules on top of the preset in the repo's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>alexcarol/renovate-config",
    "monorepo:react"
  ],
  "packageRules": [
    {
      "description": "Group Tailwind CSS packages",
      "matchPackageNames": ["tailwindcss", "@tailwindcss/**"],
      "groupName": "Tailwind CSS packages"
    }
  ]
}
```

The shared rules (Cloudflare grouping, dev tooling automerge, etc.) still apply.

## Official Documentation

- [Shareable Config Presets](https://docs.renovatebot.com/config-presets/) — how presets work
- [Config Presets for Organization](https://docs.renovatebot.com/config-presets/#organization-level-presets) — org-level presets
