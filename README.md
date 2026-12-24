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
| `group:stylelint` | Keeps `stylelint` and its `stylelint-config-*` / plugin packages in one PR, so majors with peer ranges (e.g. `stylelint-config-standard` → `stylelint`) land together instead of failing the lock file update one by one |
| Stylelint custom syntaxes | Adds `postcss-html`, `postcss-scss` and `postcss-less` to the same `stylelint packages` PR, because stylelint configs declare them as peers (e.g. `stylelint-config-astro` → `postcss-html`) |
| Lock file maintenance | Periodic lock file refresh PRs |
| GitHub Actions grouping | Every GitHub Actions update (major, minor, patch, digest) lands in one `GitHub Actions` PR |
| Cloudflare grouping | Groups `wrangler` and `@cloudflare/vite-plugin` minor/patch updates into a single monthly PR |
| Cloudflare compatibility date | Raises Workers `compatibility_date` bumps monthly in their own PR, never automerged. Kept out of the non-major group because one update without automerge blocks automerge for its whole PR |
| Dev tooling automerge | Auto-merges minor/patch updates for ESLint, Stylelint, Karma, and Jasmine packages |
| Own packages skip release age | `@alexcarol/*` npm packages are raised as soon as they are published, without the 3-day `minimumReleaseAge` from `config:best-practices`. Matched by npm scope, which only its owner can publish to, not by source URL, which any package can claim. This only covers Renovate: a repo whose `.npmrc` sets npm's own `min-release-age` also needs `min-release-age-exclude[]=@alexcarol/*` (npm 11.17+) |
| ESLint majors grouping | Groups major updates to ESLint core, plugins and configs (including scoped ones like `@stylistic/eslint-plugin`) into one `dev-tooling (major)` PR, never automerged |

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
