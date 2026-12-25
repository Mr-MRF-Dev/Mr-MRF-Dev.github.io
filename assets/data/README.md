# Portfolio data

## Projects

`projects.json` drives the **Projects** section on the homepage. Edit it directly — no build step, no code changes needed. The site re-reads this file on every page load.

## Fields

| Field         | Type    | Required | Notes                                                                                                                                                                                                                                                                                                                            |
| ------------- | ------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`        | string  | yes      | Card title.                                                                                                                                                                                                                                                                                                                      |
| `description` | string  | yes      | Full project summary, shown in the project details dialog.                                                                                                                                                                                                                                                                       |
| `image`       | string  | no       | Preview image URL shown on the card and in the details dialog. Leave `""` to use an auto-generated gradient cover with the project's initials; replace it with a real screenshot when available.                                                                                                                                      |
| `liveUrl`     | string  | no       | Link to a live demo. Leave `""` if there isn't one.                                                                                                                                                                                                                                                                              |
| `repoUrl`     | string  | yes      | Link to the source code.                                                                                                                                                                                                                                                                                                         |
| `category`    | string  | no       | Used by the project filters and shown in the details dialog (e.g. `Web`, `AI & Data`, `Systems`, `Desktop & Tools`). Defaults to `Other`.                                                                                                                                            |
| `stars`       | number  | no       | Shown in the details dialog. Defaults to `0` if omitted.                                                                                                                                                                                                                                                                         |
| `tags`        | array   | no       | Short tech-stack labels shown on the card and in the details dialog.                                                                                                                                                                                                                                                            |
| `size`        | string  | no       | Bento size: `"1x1"`, `"2x1"`, `"1x2"`, or `"2x2"`. Defaults to `"1x1"`.                                                                                                                                                                                                                                                    |
| `featured`    | boolean | no       | Includes the project in the Featured filter and labels it in the details dialog.                                                                                                                                                                                                                                                  |

## Sizing the grid

The layout is a 4-column "bento" grid on desktop:

- `1x1` — a square tile.
- `2x1` — twice as wide, same height.
- `1x2` — twice as tall, same width.
- `2x2` — a large feature tile, twice as wide and tall.

On tablets, the grid drops to 2 columns; on phones, all project cards become full-width and single-row for easier browsing.

Order in the JSON array is the order cards are placed into the grid (the grid uses `dense` packing to place cards into available columns).

## Adding a project

Copy an existing entry, update the fields, and save. There's no cap on how many projects you can list, but keeping it to your best/most representative work usually makes for a stronger "Selected work" section than showing everything.

## Skills

`skills.json` drives the **Skills** section. Add or edit categories and their skill details in the JSON file; no HTML or JavaScript changes are needed. All categories appear together in a responsive grid. Skill descriptions start hidden; use the plus button in a category heading to reveal or hide that category's details.

Each entry in the top-level array represents one category:

| Field      | Type   | Required | Notes |
| ---------- | ------ | -------- | ----- |
| `icon`        | string | no       | Short label displayed beside the category heading (e.g. `FE`). Defaults to `SK`. |
| `subtitle`    | string | no       | Small category label above the title. |
| `title`       | string | no       | Category heading. Defaults to `Skills`. |
| `description` | string | no       | Short summary of the category focus. |
| `skills`      | array  | yes      | Skill entries displayed in the category list. |

Each object in `skills` has a `name` string, optional `mark` and `description`, and a `proficiency` number from `0` to `100`. The mark is a short decorative label beside the skill name. Values outside that range are clamped when displayed. The description adds context below the skill name; the percentage appears as a compact score badge.
