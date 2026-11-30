# Proposal: naming conventions for repos, plugins and files

Status: draft for discussion.

## Summary

1. Repo names use lowercase letters and hyphens.
2. Plugins use the `classic-<name>` slug and repo name.
3. New files use lowercase names.
4. "ClassicPress" stays the written name in docs, READMEs, the website and marketing.

## Why

Mixed case makes names hard to guess.
Today the organization has `ClassicPress-APIs`, `ClassicPress-release`, `Documentation-Issue-Tracker`, `classicpress-seo` and `cp-pepper`.
Case matters for clone folders, scripts and paths on Linux, and GitHub URLs ignore it.
Most new repos already use lowercase names: `classicpress-seo`, `classicpress-directory-integration`, `cp-pepper`, `docker-images`, `release-builder`, `nightly-builder` and `dev-workflows`.
This proposal writes down that habit, so that every new repo follows it.

## Repo names

New repos use lowercase letters, digits and hyphens.
For example: `release-builder`, `docker-images`, `site-docs`.

Existing repos keep their names until someone works on them.
Before a rename, check that nothing depends on the old name.
GitHub redirects a renamed repo, but some uses need a check:

- Release download URLs that code or other repos use.
- Reusable workflows and actions that other repos call by name.
- Links in docs, the website and the forums.

Do not make a new repo with the old name of a renamed repo.
That stops the GitHub redirect.

These 15 repos are not archived and use capitals today:

| Repo | Last commit by a person |
|---|---|
| `ClassicPress` | Active |
| `ClassicPress-APIs` | Active |
| `ClassicPress-Coding-Standards` | Active |
| `ClassicPress-Migration-Plugin` | Active |
| `ClassicPress-release` | Active |
| `ClassicPress-Design` | Stale |
| `ClassicPress-e2e` | Stale |
| `ClassicPress-OAuth` | Stale |
| `ClassicPress-Themes` | Stale |
| `ClassicPress-v1` | Stale |
| `Directory` | Stale |
| `Discourse-API-Proxy` | Stale |
| `Discourse-easy-footer` | Stale |
| `Documentation-Issue-Tracker` | Stale |
| `Redirects` | Stale |

"Stale" means no commit by a person on the default branch for 18 months.
Rename the stale repos when we decide to keep or archive them.
Rename the core `ClassicPress` repo last, or not at all.
Its URLs already work in lowercase, so a rename changes only how the name looks.

## Plugin names

ClassicPress plugins use `classic-<name>` for the slug, the folder and the repo.
For example: `classic-commerce`, `classic-seo`, `classic-cache`, `classic-forms`.

`classic-<name>` is shorter than `classicpress-<name>`, and clearer than `cp-<name>` or `cc-<name>`.
`classic-commerce` already uses this form.

| Repo today | Proposed |
|---|---|
| `classic-commerce` | No change |
| `classicpress-seo` | `classic-seo` |
| `cp-pepper` | `classic-pepper` |
| `cc-compat-woo` | `classic-commerce-woo-compat` |
| `classicpress-directory-integration` | `classic-directory-integration` |

The plugin slug is the folder name on every site that uses the plugin.
A new slug is a new plugin for the update system, so a slug rename needs a migration plan.
For a plugin that is already in use, rename the repo first, and change the slug only with that plan.

Before a new plugin uses a `classic-<name>` slug, check that WordPress.org has no plugin with the same slug.
WordPress.org already has plugins such as `classic-editor` and `classic-widgets`.
Set the `Update URI` header in every plugin, so that a plugin with the same slug on WordPress.org cannot replace it in an update.

Exception: the migration plugin runs on WordPress sites before they become ClassicPress sites.
Its name can keep "ClassicPress", because WordPress users search for that word.

## File names

New files use lowercase letters, digits, hyphens and dots.

These files keep their current names:

- Standard root files that tools expect: `README.md`, `LICENSE`, `CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`.
- Files that ClassicPress core inherits from WordPress, for example the test files in `tests/phpunit`.
  A rename makes every future WordPress backport harder.

## Written name

Use "ClassicPress", with a capital C and a capital P, in READMEs, docs, the website, plugin headers and marketing.
Use the lowercase form only in names that machines use: repos, slugs, folders, files and URLs.
