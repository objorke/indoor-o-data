# File formats

| Files | Format | What they hold |
|---|---|---|
| `events/<date>-<name>.json` | [event-format.md](event-format.md) | An indoor orienteering event: map, controls, courses, the graph of corridors and stairs, floors, results |
| `training/<date>-<name>-training.json` | [training-format.md](training-format.md) | The same courses for the training app: the routes on every leg, with length and difficulty |
| `events/index.json`, `training/index.json` | [index-format.md](index-format.md) | The list of files in the folder |

The event files are the source. The training files are generated from them.

```
events/2026-03-08-Fossum-inne-o.json                 made and edited by people
        │  generated
        ▼
training/2026-03-08-Fossum-inne-o-training.json      do not edit by hand
```

## Common to all files

- JSON (UTF-8), indented by two spaces. Names contain letters such as `å`, `ø` and `ö`, also file names: percent-encode them in URLs.
- File names start with the event date, `YYYY-MM-DD`. A training file has the name of its event file plus `-training`.
- An optional field that has no value is left out. It is not `null`, except for missing times in `legSeconds`.
- Unknown fields may occur. Ignore them when reading, and keep them when writing.
- No file has a version number or a schema. These pages describe the files as they are.

## Terms

| Term | Meaning |
|---|---|
| Control | A point to visit. Its id is usually the code on the control unit, such as `"31"`. |
| Course | Start, controls and finish, in order |
| Leg | The part of a course between two points. A course with N controls has N + 1 legs. |
| Class | A group of runners, such as `H21`. Several classes can run the same course. |
| Stair letter | The letter by a stair on the map, sometimes with a number (`A`, `B2`). Upper case means up, lower case means down. |
| Route | The stairs taken on a leg, in order. `Ab` is up stair A, then down stair B. |
| Difficulty | Points for a leg or route. 0 is trivial, and 100 is about as hard as a very hard leg. |

## Tools

- [Indoor-O Route Analysis](https://github.com/objorke/indoor-o-route-analysis) reads and writes event files.
- [Indoor-O Training](https://github.com/objorke/indoor-o-training) reads training files.
