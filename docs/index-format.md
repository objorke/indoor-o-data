# Index format

`events/index.json` and `training/index.json` list the files in their folder. The apps read them to show the examples.

## Example

```json
[
  {
    "title": "Fossum inne-o 2026",
    "url": "./2026-03-08-Fossum-inne-o.json",
    "date": "2026-03-08",
    "country": "norway"
  }
]
```

## Fields

The file is an array, sorted by date.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `url` | string | yes | The file, relative to the index file. An absolute `https://` URL also works. |
| `title` | string | no | Name to show. It may differ from the name inside the file, for example by adding the year. |
| `date` | string | no | Date of the event, `YYYY-MM-DD` |
| `country` | string | no | `norway`, `sweden`, `italy`, … in lower case |

All entries here have all four fields.

## Good to know

- Resolve `url` against the URL of the index file. File names can contain `å`, `ø` and `ö`.
- `country` can have values that the event format does not allow. Villa Pisani is `italy` here and `""` in its event file.
- An app skips an entry without a usable `url`.

## Adding an event

1. Put the event file in `events/`, and add an entry to `events/index.json`.
2. Generate the training file. Its entry in `training/index.json` has the same date and country, and `-training` added to the file name.

## Reading it

List the events in Norway:

```bash
jq -r '.[] | select(.country == "norway") | "\(.date)  \(.title)"' events/index.json
```
