# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in
this repository.

## What this repository is

AvanzOSC's `project-addons` repository for **Odoo 18.0**: a small, flat collection of
addons extending projects and tasks, one per top-level directory, with no shared Python
package.

Manifests use `version` `18.0.x.y.z`, `license` AGPL-3 and `author` "AvanzOSC". The
`README.rst` at the addon root is written by hand (no addon has OCA-style `readme/`
fragments, so the `oca-gen-addon-readme` hook does not generate it): edit it directly
when the addon's behaviour changes. Python files start with
`# Copyright <year> <Name> - AvanzOSC` and the AGPL-3 license line.

## External dependencies

- OCA: `project_task_default_stage` (project).
- AvanzOSC: `sale_project_usability` (sale-addons).

## Architecture

The addons are independent of each other.

- `project_sale_usability` adds customer invoice and refund totals to the project. It
  finds the invoice lines with an SQL condition on the `analytic_distribution` JSON
  keys, using the project's analytic account (`account_id`).
- `project_task_estimated_cost` adds cost, subtotal and profit to tasks. It redefines
  `sale_line_product_id` and `sale_line_product_uom_qty`, which come from
  `sale_project_usability`, as stored, editable computed fields (`related=False`), so
  changes to those fields in `sale-addons` affect it. Its `post_init_hook` fills in the
  cost of the existing tasks.
- `project_task_type_merge` merges the task stages that have the same name, moving their
  tasks and projects to a single stage and **deleting the duplicates**. This runs in the
  `post_init_hook`, so installing the addon changes existing data, and can be run again
  from a menu. Personal stages (with `user_id`) are never touched.
- `project_milestone_usability` and `project_purchase_usability` mostly extend views;
  the second one is `auto_install`.

## Lint and format

CI runs pre-commit on every PR; locally it only runs on `git commit` after
`pre-commit install`. It follows the OCA setup (`.pre-commit-config.yaml`): ruff (lint
and format, config in `.ruff.toml`, py310, isort sections `odoo` / `odoo.addons`),
pylint-odoo (`.pylintrc` optional checks, `.pylintrc-mandatory` blocking), prettier with
the XML plugin, eslint, the OCA module and `.po` checks, and whool (generates each
addon's `pyproject.toml`).

```bash
pre-commit run --files <addon>/path/to/file.py   # lint specific files
pre-commit run --all-files                       # whole repo (slow)
```

If ruff-format or prettier rewrite files during `git commit`, the commit is aborted:
review the changes, `git add` them again and recommit. `en.po` files are forbidden;
translations go in `i18n/<lang>.po` plus the regenerated `i18n/<addon>.pot`.

## Tests

Tests are Odoo `TransactionCase` classes in `<addon>/tests/`, run through Odoo itself;
there is no standalone test runner. For addons without tests, installing or updating the
addon is still the minimum check, as it validates views and data:

```bash
# Install the addon with its tests in a scratch database
odoo -c <odoo.conf> -d <test_db> -i <addon> --test-enable --stop-after-init
# Single test class or method (Odoo test tags)
odoo -c <odoo.conf> -d <test_db> -u <addon> --test-tags /<addon>:TestClass.test_method --stop-after-init
```

The `addons_path` must include this repo, the OCA dependencies and the sibling AvanzOSC
repos. `odoo` is `odoo-bin` when running from a source checkout.

CI (`.github/workflows/test.yml`) runs against both Odoo and OCB 18.0 (`oca-ci` py3.10
containers) on PRs to `18.0*` and pushes to `18.0`, and **only tests the addons
changed** in the diff. `.github/scripts/ci_prepare_addons.py` resolves dependencies
(this repo → cloned sibling AvanzOSC repos → Odoo core → OCA wheels via pip), skips
addons whose dependencies cannot be found (Enterprise/private) and exports `TEST_ADDONS`
/ `DEP_ADDONS`. The run fails on any `ERROR` or `CRITICAL` line in the Odoo log, not
only on failing tests, so even an addon without tests gets an install check. To run it
for specific addons, use the workflow's manual `workflow_dispatch` with a
comma-separated `addons` list.

## Git conventions

- Work for one addon happens on a branch named `18.0-<addon>`, pushed to a personal
  fork; PRs target `18.0`.
- Commit subjects are `[TAG] <addon>: <summary>`, with `TAG` one of `ADD`, `IMP`, `FIX`,
  `MIG`, `REF`, and **no** `[18.0]` version prefix, even though older commits in the
  history use `[18.0][TAG]`. Use `ci` as the scope for workflow changes.
- PR titles **do** carry the target version: `[18.0][TAG] <addon>: <summary>`.
- When a change needs data migration, bump the manifest `version` and add
  `migrations/<version>/pre-migration.py` / `post-migration.py` (usually with
  `openupgradelib`, declared in `external_dependencies`, or plain SQL). Odoo only runs
  scripts for versions above the installed one.
