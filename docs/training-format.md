# Training format

`training/<date>-<name>-training.json` holds the courses of one event for the training app. For every leg it lists the routes a runner can take, with length and difficulty. There is no map in it.

These files are **generated** from the [event files](event-format.md). Do not edit them by hand: change the event file and generate again. The same event and the same version of the tool always give the same file.

Terms such as leg, route and stair letter are explained in the [overview](README.md#terms).

## Example

A complete file, with one course of two controls. It is generated from the example in [event-format.md](event-format.md#example).

```json
{
  "eventId": "5a0c1f4e-7d0b-4c0a-9d53-2f6f0a1b7c10",
  "eventName": "Example event",
  "eventDate": "2026-03-08",
  "country": "norway",
  "eventUrl": "https://example.org/event",
  "stairs": ["A", "B"],
  "difficultyScoringModel": "alpha@0.2",
  "courses": [
    {
      "id": "c1",
      "courseName": "Easy",
      "classNames": ["Open"],
      "controls": 2,
      "floors": [1, 1, 2, 2],
      "validRoutes": [
        [
          { "route": "-", "length": 10, "difficulty": 0 },
          { "route": "Ab", "length": 60, "difficulty": 25 },
          { "route": "Ba", "length": 60, "difficulty": 25 }
        ],
        [{ "route": "A", "length": 12, "difficulty": 15 }, { "route": "B", "length": 38, "difficulty": 19 }],
        [
          { "route": "-", "length": 23, "difficulty": 8 },
          { "route": "aB", "length": 37, "difficulty": 25 },
          { "route": "bA", "length": 63, "difficulty": 29 }
        ]
      ]
    }
  ]
}
```

Read the second leg (`validRoutes[1]`, control 31 to 32) like this: control 31 is on floor 1 (`floors[1]`) and control 32 on floor 2 (`floors[2]`). The shortest route takes stair A up and is 12 m. Stair B also leads there, and is 38 m.

## Event

| Field | Type | Required | Meaning |
|---|---|---|---|
| `eventId` | string | yes | `id` of the event file |
| `eventName` | string | yes | Name of the event |
| `eventDate` | string | yes | `YYYY-MM-DD` |
| `country` | string | yes | `"norway"`, `"sweden"` or `""` |
| `eventUrl` | string | no | Web page of the event |
| `eventImageUrl` | string | no | Picture of the event: a URL or an embedded image (`data:image/…;base64,…`), which can be large |
| `mapUrl` | string | no | Where to download the map |
| `stairs` | string[] | yes | All stair letters in the building, upper case and sorted. Empty when there are no stairs. |
| `difficultyScoringModel` | string | yes | The model behind the difficulty points, as `name@version` |
| `courses` | Course[] | yes | The courses, in the order of the event file |

## Course

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | `id` of the course in the event file |
| `courseName` | string | yes | Name of the course |
| `classNames` | string[] | no | Classes that run the course |
| `controls` | integer | yes | Number of controls, without start and finish. A control visited twice counts twice. |
| `floors` | integer[] | yes | Floor of each point: start, controls, finish |
| `validRoutes` | Route[][] | yes | The routes of each leg, in running order |

The lengths of the lists belong together:

```
floors.length      = controls + 2
validRoutes.length = controls + 1
leg i runs from floors[i] to floors[i + 1], and its routes are validRoutes[i]
```

A course with no controls, start or finish is the exception: all three are empty or 0.

## Route

| Field | Type | Required | Meaning |
|---|---|---|---|
| `route` | string | yes | The stairs taken, as a [route code](#route-code). `"-"` when no stair is used. |
| `length` | integer | yes | Metres to run, rounded. Stairs themselves count as 0 m. |
| `difficulty` | integer | no | Points for this route, rounded. All files here have it. |

- The routes of a leg are sorted by length, so **the first is the shortest**.
- Each route code occurs once per leg. When several ways use the same stairs, only the shortest is listed.
- A leg has at most 50 routes. When it has exactly 50, there may be longer ones that are not listed. "Not in the list" therefore does not mean "impossible".
- `length` 0 with route `"-"` can mean that no route was found.

## Route code

The stair letters in the order they are taken, without separators:

| Part | Meaning |
|---|---|
| Upper case letter | Up that stair |
| Lower case letter | Down that stair |
| Letter with digits | One stair whose name has a number: `B2` is up, `b2` is down |
| The same letter again | The next flight of the same stair: `AAA` is up stair A three floors |
| `-` | No stair, alone in the code |

`JJJddd` is up stair J three floors, then down stair D three floors. To split a code into stairs, use the regular expression `[A-Za-z]\d*`.

Do not work out the floor from the letters. Some letters connect two parts of the map on the same floor, for example between buildings (Herkules Indoor 2026). Use `floors`.

## Good to know

- Compare `difficulty` only between files with the same `difficultyScoringModel`.
- `floors` is 1 for a point that is outside all floor areas of the event file.
- An old file can have a field `exportTime`. It is no longer written. Ignore it.

## Reading it

List the shortest route of every leg of a course:

```bash
jq -r '.courses[] | select(.courseName == "Lett") | .validRoutes | to_entries[]
  | "leg \(.key + 1): \(.value[0].route), \(.value[0].length) m"' training/2026-03-08-Fossum-inne-o-training.json
```

Count the legs that reach the limit of 50 routes, in Python:

```python
import json

event = json.load(open("training/2026-03-08-Fossum-inne-o-training.json", encoding="utf-8"))
for course in event["courses"]:
    full = sum(len(leg) == 50 for leg in course["validRoutes"])
    print(course["courseName"], f"{full} of {len(course['validRoutes'])} legs")
```
