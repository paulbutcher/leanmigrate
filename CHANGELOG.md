# Changelog

## [0.9.1] - 2026-12-03

`leanmigratePostgres` moves to leanpostgres 0.10.0, which fixes several crashes and error reports and always uses UTF-8 as the client encoding.

## [0.9.0] - 2026-11-24

Breaking: `leanmigratePostgres` moves to leanpostgres 0.9.0 and lean-json 0.4.0; consumers that require either directly must move to those releases.

## [0.8.0] - 2026-11-23

Breaking: move to Lean `v4.36.0`; consumers must use the `leanprover/lean4:v4.36.0` toolchain.

## [0.7.0] - 2026-10-27

Migrations may be read from directories in addition to `dir`, through `Config.includeDirs`, so an application can apply a library's migrations alongside its own.

## [0.6.1] - 2026-10-20

Chore: bump dependencies.

## [0.6.0] - 2026-09-02

`migrate` is safe to run concurrently: a migration is claimed in the bookkeeping table before it is applied, so a caller that loses the race waits for the winner and then succeeds.

## [0.5.2] - 2026-08-31

Chore: update dependencies.

## [0.5.1] - 2026-08-29

The build treats warnings as errors.

## [0.5.0] - 2026-08-20

Move to the Lean module system.

## [0.4.0] - 2026-08-16

- Tests move to a package of their own, so a consumer resolves neither them nor the tools they need
- Theorems covering migration id parsing and padding

## [0.3.1] - 2026-08-06

Suppress the Postgres notice from creating the `schema_migrations` table.

## [0.3.0] - 2026-08-04

A Postgres migration file may contain several statements.

## [0.2.0] - 2026-08-03

Split into separate `leanmigrateSqlite` and `leanmigratePostgres` packages, so a project fetches only the driver it uses.

## [0.1.0] - 2026-08-02

Initial release.
