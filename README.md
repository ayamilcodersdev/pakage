# Laravel Admin Panel Prototype

![Stack](https://img.shields.io/badge/Stack-PHP%20%2F%20Laravel-0552df?style=flat-square) ![Project type](https://img.shields.io/badge/Project%20type-Admin%20panel%20prototype-0f3cb0?style=flat-square)

[Walkthrough](#step-by-step-walkthrough) · [Project map](#project-map) · [Scope](#scope-and-limitations)

---

A Laravel 10 prototype with an application shell and a `packages/` directory. Application routes live in `routes/web.php`; frontend templates and assets live in `resources/`.

## Setup status

The Composer manifest declares PHP 8.1+ and an admin-panel dependency from a separate VCS repository. The root manifest currently uses the same package name as that dependency, so Composer configuration needs review before treating this as an installable package. No deployment or production install is verified.


## Step-by-step walkthrough

1. Open `composer.json` and compare the root package name to the admin-panel dependency before installing anything.
2. Review `packages/` and the VCS dependency to establish which source is intended.
3. Trace routes from `routes/web.php` into the relevant code under `app/` and inspect views in `resources/`.
4. Once the self-dependency is resolved in an isolated branch, validate Composer and exercise the app against a local database only.

## Project map

| Path | Role |
| --- | --- |
| `composer.json` | Dependency and project metadata |
| `packages/` | Package-level code |
| `routes/` | Application route definitions |
| `resources/` | Views and frontend assets |

## Scope and limitations

> [!NOTE]
> The root package identity currently collides with a required dependency. Installation is not documented as working.
