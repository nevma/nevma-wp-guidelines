# Nevma WordPress/WooCommerce Guidelines

Coding standards for AI-generated WordPress/WooCommerce code.

## Quick Start

Before starting a task, read the relevant guideline from `.claude/guidelines/` (finer-grained routing in `index.md`):

| Task | Read |
|------|------|
| **New plugin setup** | `00-new-plugin-workflow.md` (complete walkthrough) |
| Writing PHP classes | `03-modern-php.md` |
| Security (AJAX, REST, forms, SQL) | `04-security.md` |
| WooCommerce integration | `05-woocommerce.md` |
| Caching, async tasks, queries | `06-performance.md` |
| Frontend/Admin JavaScript | `07-javascript.md` |
| Block interactivity (data-wp-*) | `15-interactivity-api.md` |
| Local testing with Playground | `16-playground.md` |
| PHPDoc standards | `08-documentation.md` |
| Writing unit tests | `09-testing.md` |
| PHPStan configuration | `10-static-analysis.md` |
| Advanced patterns (DTOs, CLI, batched jobs, outbound API sync) | `12-advanced-patterns.md` |
| E2E testing (Playwright) | `14-e2e-testing.md` |
| CI/CD, PHPCS, quality gates | `17-quality-gates.md` |
| Activation, uninstall, DB migrations | `18-lifecycle-migrations.md` |
| Before commit/PR | `11-checklist.md` |

## Core Rules (Always Apply)

- **PHP 8.0+** minimum with `declare(strict_types=1)` in every file
- **Namespace**: `NVM\{Plugin}\` for all classes
- **Hooks**: `nvm/{plugin-slug}/` prefix
- **Security**: Sanitize input, escape output, verify nonces, check capabilities
- **No jQuery on frontend**: use vanilla JS with `fetch()`
- **Performance first**: Always set query limits, cache expensive operations, use Action Scheduler for heavy tasks (see `06-performance.md`)
- **Author**: `nevma` / `https://nevma.gr` in plugin headers

## Testing and Gates

No code is complete until its tests pass. Bug fixes start with a failing test (`09-testing.md`).

Before any commit, run local gates 1–4 from `17-quality-gates.md` (PHPCS, PHPStan, unit tests, coverage). Ask the user before running E2E tests, because they modify data in the test environment.

## Workflow

```
Write Code → Security Audit → Performance Review → Tests + Gates → Commit
```

Three review agents ship in `.claude/agents/`: `wordpress-security-auditor`, `wordpress-performance-optimizer`, `wp-unit-test-writer`. Their descriptions say when to use them. Use them proactively after writing significant code. A same-named agent in `~/.claude/agents/` takes precedence over the shipped one.
