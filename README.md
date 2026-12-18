# Laravel Admin Panel Prototype

A Laravel 10 prototype with an application shell and a `packages/` directory. Application routes live in `routes/web.php`; frontend templates and assets live in `resources/`.

## Setup status

The Composer manifest declares PHP 8.1+ and an admin-panel dependency from a separate VCS repository. The root manifest currently uses the same package name as that dependency, so Composer configuration needs review before treating this as an installable package. No deployment or production install is verified.
