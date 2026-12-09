# Dber

Editable, versionable, AI-readable entity-relationship diagrams for Laravel.

Dber turns a JSON (or YAML) file into the single source of truth for your
database schema. You can edit it with the visual inspector, by hand, or through
an AI agent, and the browser previews the diagram live. Primary keys, foreign
keys, cardinality, and pivot tables are derived from the schema itself, so there
is no second relation list to keep in sync.

![Dber diagram viewer](art/preview.png)

## Features

- A versionable schema file at `diagram-er/base.json`, designed to live in your
  project repository.
- Live preview at `/dber`; the diagram reloads when the file changes from the
  editor, a command, or an agent.
- Visual editor for tables, fields, foreign keys, and pivot tables, with
  conflict detection and `⌘S` / `Ctrl+S` saving.
- Contextual graph interactions: selecting a table highlights its relationships,
  hovering dims unrelated tables, and relationships have distinct colors,
  labels, and orthogonal routing.
- Unrelated tables grouped in a "No relations" tray that can be shown or hidden.
- Dark and light themes.
- Field types with length, precision, enum values, default, nullable, unique,
  unsigned, and auto-increment support.
- Lifecycle timestamps (`created_at`, `updated_at`, `deleted_at`) kept at the
  end of the field list; new tables include all three.
- Import from existing migrations with "Import migrations" or
  `php artisan dber:import`.
- Generate migrations and Eloquent models from the diagram with "Generate code"
  or `php artisan dber:generate`.
- Export the AI context, a Mermaid diagram, or canonical JSON.
- A global AI editing guide (`diagram-er/AGENTS.md`) and a JSON Schema
  (`diagram-er/schema.json`).
- No frontend dependencies: no npm, CDN, or build step.

## Requirements

- PHP 8.2+ (Laravel 13 requires PHP 8.3+)
- Laravel 10, 11, 12, or 13
- JSON (bundled with PHP)
- Optional YAML: `symfony/yaml` 6.4–8.x

Dber is intended to be installed as a development dependency.

## Installation

```bash
composer require huzzidiel/dber --dev
php artisan dber:install
```

The installer publishes:

```text
config/dber.php
diagram-er/base.json
diagram-er/schema.json
diagram-er/AGENTS.md
```

Start your application and open:

```text
http://localhost:8000/dber
```

The route prefix and domain are configurable.

## Configuration

Publish or update the configuration file:

```bash
php artisan vendor:publish --tag=dber-config
```

| Variable | Default | Purpose |
| --- | --- | --- |
| `DBER_ENABLED` | `true` in `local` | Registers the viewer routes. |
| `DBER_PATH` | `diagram-er/base.json` | Schema source file. |
| `DBER_EDITOR` | `true` | Allows saving from the browser. |
| `DBER_ROUTE_PREFIX` | `dber` | Route prefix. |
| `DBER_ROUTE_DOMAIN` | `null` | Optional route domain. |
| `DBER_POLL_INTERVAL` | `1500` | Milliseconds between file checks. |
| `DBER_MAX_SIZE` | `2097152` | Maximum schema file size in bytes. |
| `DBER_MIGRATIONS_PATH` | `database/migrations` | Directory scanned by `dber:import`. |

Routes use the `web` middleware by default. You can change it in
`dber.route.middleware`.

### Security

The viewer is enabled only in the `local` environment by default. The save
endpoint writes to the filesystem and does not include its own authentication.
If you enable Dber outside local, protect the route middleware:

```php
'middleware' => [
    'web',
    'auth',
],
```

You can also leave the viewer read-only:

```dotenv
DBER_EDITOR=false
```

Keep `DBER_ENABLED=false` in production unless you have protected the routes.

## The schema file

`diagram-er/base.json` is the source of truth. A minimal example:

```json
{
    "$schema": "./schema.json",
    "schema_version": 1,
    "name": "My application",
    "database": "mysql",
    "tables": {
        "users": {
            "model": "App\\Models\\User",
            "primary_key": ["id"],
            "fields": {
                "id": {
                    "type": "bigint",
                    "unsigned": true,
                    "auto_increment": true
                },
                "email": {
                    "type": "string",
                    "length": 255,
                    "unique": true
                }
            }
        },
        "orders": {
            "primary_key": ["id"],
            "fields": {
                "id": {
                    "type": "bigint",
                    "unsigned": true,
                    "auto_increment": true
                },
                "user_id": {
                    "type": "bigint",
                    "unsigned": true,
                    "references": {
                        "table": "users",
                        "field": "id",
                        "on_delete": "restrict"
                    }
                },
                "total": {
                    "type": "decimal",
                    "precision": 12,
                    "scale": 2,
                    "default": 0
                }
            }
        }
    }
}
```

### Global rules

1. `tables` is an object keyed by the physical table name.
2. `fields` is an object keyed by the physical column name.
3. `primary_key` is always an array, including for composite keys.
4. A foreign key is declared once, on the referencing field, inside
   `references`. The inverse relationship is derived automatically.
5. A one-to-one relationship is a foreign key with `unique: true`.
6. A many-to-many relationship uses a pivot table with `"pivot": true`, at least
   two foreign keys, and normally a composite primary key.
7. `created_at`, `updated_at`, and `deleted_at` are explicit fields. There are
   no hidden conventions. Lifecycle timestamps stay at the end of the field list.
8. New tables created in the viewer include `created_at`, `updated_at`, and
   `deleted_at`.
9. `description` is optional and intended for humans only.
10. Table and column names use `snake_case`.
11. Composite indexes are declared under `indexes`.

### Derived relationships

- `orders.user_id.references` pointing to `users.id` derives a one-to-many
  relationship from `users` to `orders`.
- If the foreign key is also `unique`, the relationship is one-to-one.
- A table with `"pivot": true` and two foreign keys derives a many-to-many
  relationship between the referenced tables.
- A reference from a table to itself draws a self-relationship.

Pivot tables are visible on the canvas by default. The "Show unrelated tables"
toggle only groups tables that do not participate in any relationship.

Polymorphic relationships (`morphTo`, `morphMany`) are not represented with real
foreign keys; keep `model_type` and `model_id` without a foreign key on
`model_id`.

### Field types

`bigint`, `integer`, `mediumint`, `smallint`, `tinyint`, `string`, `char`,
`text`, `mediumtext`, `longtext`, `boolean`, `decimal`, `float`, `double`,
`date`, `datetime`, `timestamp`, `time`, `year`, `json`, `uuid`, `ulid`,
`binary`, `enum`, `set`.

| Property | Purpose |
| --- | --- |
| `type` | Required canonical type. |
| `length` | `string`, `char`, `binary`. |
| `precision`, `scale` | `decimal`, `float`, `double`. |
| `nullable` | The column accepts `NULL`. |
| `unique` | Unique constraint. |
| `unsigned` | Unsigned numeric column. |
| `auto_increment` | Auto-increment integer, normally the primary key. |
| `default` | Scalar default. Omit the key when there is no default. |
| `values` | Allowed values for `enum` and `set`. |
| `references` | Target `table`, `field`, optional `on_delete` and `on_update`. |

Referential actions: `cascade`, `restrict`, `set_null`, `no_action`,
`set_default`.

`diagram-er/schema.json` describes the format and enables autocomplete and
validation in editors such as VS Code. The schema file references it through
`"$schema"`.

### YAML support

JSON works without extra dependencies. To use YAML:

```bash
composer require symfony/yaml --dev
```

Set `DBER_PATH=diagram-er/base.yml`, run `php artisan dber:install`, and Dber
will convert the example to YAML. The configured file can use `.json`, `.yaml`,
or `.yml`.

## Usage

### Viewer and editor

Open `/dber` (or your configured route).

- **Sidebar**: search by table, field, type, or referenced table.
- **Canvas**: drag tables, zoom with the wheel, pan with the background, and
  click a table to open its inspector. The selected table and its relationships
  are highlighted; hovering dims unrelated tables. Relationships have distinct
  colors and labels and can be selected with a click. "Auto arrange" and
  "Arrange vertical" reorder the diagram; "Fit view" frames it.
- **Inspector**: edit the table, fields, primary key, flags, and foreign keys.
  It also shows derived relationships and the delete area. Field cards are
  collapsed by default.
- **Insert field**: use "+ Insert field" between fields to insert at that
  position. Lifecycle timestamps stay at the end.
- **Add relation**: create a foreign key or, for many-to-many, a pivot table.
- **Show unrelated tables**: group tables without relationships in a
  "No relations" tray at the bottom of the canvas, or hide the tray.
- **Theme**: switch between dark and light themes. The preference is stored in
  `localStorage`.
- **Save**: write the file to disk while preserving the canonical format. `⌘S`
  or `Ctrl+S` also saves.
- **Undo/redo**: `⌘Z` / `⇧⌘Z` outside an input, or the toolbar buttons.
- **Export**: download the AI context, the Mermaid diagram, or the JSON, or copy
  the AI context to the clipboard.

![Table and relationship editor](art/editor.png)

![Light theme](art/light.png)

Table positions are stored in the browser's `localStorage`. They are not written
into the schema file, so the JSON remains portable and versionable.

Each load includes a hash of the file. If the file changed on disk before
saving, the server responds with `409` and the browser offers **Reload from
disk** or **Overwrite file**. Invalid schemas are never written: validation
failures return `422` with the issues and keep the original file.

### Import from migrations

Dber can build the diagram from your existing migrations without running them or
touching the database.

In the viewer toolbar, click **Import migrations**. Review the generated schema
in the editor and click **Save**. From the command line:

```bash
php artisan dber:import
php artisan dber:import --dry-run
php artisan dber:import --keep-extra
php artisan dber:import --path=database/migrations
```

The importer:

1. Reads `database/migrations/*.php` in filename order and analyzes only the
   `up()` method.
2. Applies `Schema::create`, `Schema::table`, `Schema::drop`,
   `Schema::dropIfExists`, and `Schema::rename`, including columns, indexes,
   foreign keys, `timestamps`, `softDeletes`, `rememberToken`, and `morphs`.
3. Merges the result with the current schema, preserving `model`,
   `description`, `name`, and `database`. Columns no longer present in the
   migrations are removed unless `--keep-extra` is used.
4. Validates the resulting schema with the same rules used when saving.

The parser is static: dynamic constructs, composite foreign keys, and some named
indexes are reported as warnings and skipped. It does not execute SQL.

### Generate migrations and models

In the toolbar, click **Generate code**. Review the summary and confirm to create
or update the files. From the command line:

```bash
php artisan dber:generate
php artisan dber:generate --dry-run
php artisan dber:generate --only-migrations
php artisan dber:generate --only-models
```

Migrations:

- If a table has no migration, creates `create_<table>_table`.
- If the table already exists but the diagram has new fields, creates an
  additional `add_<fields>_to_<table>_table` migration.
- Only adds missing columns. It does not rename, modify, or drop existing
  columns; make those changes in the migration manually.
- Never overwrites existing migrations.

Models:

- Creates missing models in `app/Models`.
- Merges existing models by updating `$fillable` and `$casts`, and adding
  `SoftDeletes`, `$table`, `$primaryKey`, or `$timestamps` only when missing.
- `$fillable` excludes the primary key and lifecycle timestamps; `$casts` are
  derived from the schema types.
- Custom model logic is preserved.
- Pivot tables do not generate models.

Review the plan with `--dry-run` before writing files.

### AI agents

`diagram-er/AGENTS.md` explains how an agent should read and update the schema.
Point your agent to that file before it touches `base.json`:

```text
Read diagram-er/AGENTS.md and diagram-er/base.json.
Add a subscriptions table related to users, with an enum plan and timestamps.
Then run php artisan dber:validate.
```

`diagram-er/schema.json` is the format contract for editors and agents.

Generate the AI context with:

```bash
php artisan dber:export context
php artisan dber:export context --path=diagram-er/CONTEXT.md
```

The Markdown includes statistics, tables, fields, types, defaults, references,
and derived relationships. It is always generated from the schema and is not
stored inside the JSON. It is also available at `GET /dber/context.md`.

Recommended workflow:

1. Read `diagram-er/AGENTS.md` and `diagram-er/base.json`.
2. Modify only the configured schema file.
3. Run `php artisan dber:validate`.
4. Fix any validation errors.
5. Open `/dber` to see the result live.

## Commands

```bash
php artisan dber:install
php artisan dber:install --force
php artisan dber:validate
php artisan dber:export context
php artisan dber:export mermaid
php artisan dber:export json
php artisan dber:export context --path=diagram-er/CONTEXT.md
php artisan dber:import
php artisan dber:import --dry-run
php artisan dber:import --keep-extra
php artisan dber:import --path=database/migrations
php artisan dber:generate
php artisan dber:generate --dry-run
php artisan dber:generate --only-migrations
php artisan dber:generate --only-models
```

`dber:validate` exits with a non-zero code when there are errors. Warnings do
not block saving, but they usually indicate a design mistake.

## Support

If Dber saves you time, you can support its development:

[![Buy Me a Coffee QR code](bmc_qr.png)](https://buymeacoffee.com/huzzidieldd)

[buymeacoffee.com/huzzidieldd](https://buymeacoffee.com/huzzidieldd)

## License

MIT. See [LICENSE.md](LICENSE.md).
