# Guidelines Index

Quick reference for which guideline to load based on your task.

## By Task Type

| What You're Doing | Files to Read |
|-------------------|---------------|
| **Starting a new plugin** | `00-new-plugin-workflow.md` (full walkthrough) |
| **Adding a new class/service** | `03-modern-php.md` |
| **Writing AJAX handler** | `04-security.md` (AJAX section) |
| **Creating REST endpoint** | `04-security.md` (REST section) |
| **Working with forms** | `04-security.md` (nonces, sanitization) |
| **Custom database queries** | `04-security.md` (SQL section), `06-performance.md` |
| **Activation / uninstall / migrations** | `18-lifecycle-migrations.md` |
| **WooCommerce products/orders** | `05-woocommerce.md` |
| **Adding caching** | `06-performance.md` |
| **Background/async tasks** | `06-performance.md` (Action Scheduler), `12-advanced-patterns.md` §7 (resilient batched jobs) |
| **Syncing data to an external API** | `12-advanced-patterns.md` §7–8, `06-performance.md` (HTTP API) |
| **Frontend JavaScript** | `07-javascript.md` (vanilla JS section) |
| **Admin JavaScript** | `07-javascript.md` (jQuery section) |
| **Block interactivity** | `15-interactivity-api.md` |
| **Local testing/demos** | `16-playground.md` |
| **Writing unit tests** | `09-testing.md` |
| **Integration tests (wp-phpunit)** | `09-testing.md` (Integration section) |
| **Coverage / mutation testing** | `09-testing.md` (Coverage & Infection sections) |
| **E2E tests (Playwright)** | `14-e2e-testing.md` |
| **Accessibility testing** | `14-e2e-testing.md` (axe section) |
| **Setting up PHPStan** | `10-static-analysis.md` |
| **CI/CD, PHPCS, quality gates** | `17-quality-gates.md` |
| **Automation & Scoping** | `13-automation-tooling.md` |
| **Pre-commit review** | `11-checklist.md` |

## By File

| File | Covers |
|------|--------|
| `00-new-plugin-workflow.md` | Step-by-step new plugin creation guide |
| `01-technical-setup.md` | PHP version, naming conventions, plugin registry |
| `02-architecture.md` | Directory structure, Plugin class, composer.json |
| `03-modern-php.md` | PHP 8.0/8.1/8.2 features, strict typing |
| `04-security.md` | Input/output, nonces, AJAX, REST, SQL |
| `05-woocommerce.md` | CRUD, HPOS + block compatibility, gateways (classic + block), checkout fields, shipping, emails, settings, webhooks, logging |
| `06-performance.md` | Caching, Action Scheduler, query optimization, HTTP API, profiling |
| `07-javascript.md` | Vanilla JS, jQuery admin, data passing |
| `08-documentation.md` | PHPDoc standards |
| `09-testing.md` | PHPUnit, Brain Monkey patterns, integration tests (wp-phpunit), coverage gates, mutation testing |
| `10-static-analysis.md` | PHPStan level 8, strict/deprecation rules, baseline hygiene, typing WP dynamics |
| `11-checklist.md` | Pre-generation verification with mandatory test execution |
| `12-advanced-patterns.md` | DTOs, Value Objects, RBAC, Middleware, resilient batched jobs, outbound sync (change hashes, coalesced updates), requirement validators |
| `13-automation-tooling.md` | Composer scoping (PHP-Scoper), phpcbf, Prettier |
| `14-e2e-testing.md` | Playwright E2E, Store API tests, accessibility (axe), visual regression |
| `15-interactivity-api.md` | WordPress Interactivity API, directives, stores |
| `16-playground.md` | WordPress Playground CLI, blueprints, testing |
| `17-quality-gates.md` | PHPCS (WPCS 3.4) + PHPCompatibilityWP, CI pipeline, Plugin Check, QIT, release gate |
| `18-lifecycle-migrations.md` | Activation/deactivation, schema versioning, migration runner, dbDelta rules, uninstall.php |

## Common Combinations

**Full new plugin**: 01 → 02 → 03 → 11

**Adding secure endpoint**: 04 → 06 → 11

**Adding tested feature**: 03 → 09 → 11
