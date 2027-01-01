# Event format

`events/<date>-<name>.json` holds one indoor orienteering event: the map, controls and courses, a graph of where one can walk, and the results. The names follow [IOF XML 3.0](https://github.com/international-orienteering-federation/datastandard-v3) where it has them, written in camelCase. The graph, floors and routes are extensions.

Terms such as control, leg and stair letter are explained in the [overview](README.md#terms).

> **Most of a file is the map.** `maps[].image.encodedData` is a whole PDF, up to 7 MB, and `eventImageUrl` can be an embedded picture. Leave both out before you print a file or give it to a language model. See [Reading it](#reading-it).

## Structure

```
event
├── id, name, startTime, country, links
├── raceCourses[0]             always one
│   ├── maps[]                 scale, PDF, coordinates          → Map
│   ├── controls[]             points to visit, with position   → Control
│   ├── courses[]              controls in order                → Course
│   ├── classAssignments[]     which class runs which course    → Class assignment
│   ├── vertices[], edges[]    where one can walk               → Graph
│   ├── polygons[]             floors                           → Floor
│   ├── directions[]           one-way signs and closed areas   → Direction
│   └── customRoutes[]         drawn routes                     → Custom route
└── splitResults               split times per class            → Results
```

`classAssignments`, `directions`, `customRoutes` and `splitResults` are missing in some files. `polygons` can be empty.

What refers to what:

| From | To |
|---|---|
| `courses[].controls[].controlId` | `controls[].id` |
| `courses[].mapId` | `maps[].id`. If none matches, use the first map. |
| `edges[].from`, `edges[].to` | `vertices[].id` **or** `controls[].id` |
| `classAssignments[].courseName` | `courses[].name` (the name, not the id) |
| `customRoutes[].courseId` | `courses[].id` |
| `customRoutes[].legs[].path[].nodeId` | `vertices[].id` or `controls[].id` |
| `splitResults.classes[].className` | `classAssignments[].className` |
| `splitResults.classes[].controlCodes[]` | `controls[].id`, when the control is drawn |

## Example

A small but complete event on two floors. Floor 1 is drawn on the left half of the map and floor 2 on the right half. Stairs A and B connect them. The map has no PDF.

```json
{
  "id": "5a0c1f4e-7d0b-4c0a-9d53-2f6f0a1b7c10",
  "name": "Example event",
  "startTime": { "date": "2026-03-08" },
  "country": "norway",
  "eventUrl": "https://example.org/event",
  "raceCourses": [
    {
      "maps": [
        {
          "id": "map-1",
          "scale": 500,
          "image": { "url": "example.pdf", "width": 200, "height": 100 },
          "mapPositionTopLeft": { "x": 0, "y": 0 },
          "mapPositionBottomRight": { "x": 200, "y": 100 },
          "layout": "horizontal"
        }
      ],
      "controls": [
        { "id": "S1", "type": "start", "mapPosition": { "x": 10, "y": 50 } },
        { "id": "31", "type": "control", "mapPosition": { "x": 30, "y": 50 } },
        { "id": "32", "type": "control", "mapPosition": { "x": 134, "y": 50 } },
        { "id": "F1", "type": "finish", "mapPosition": { "x": 180, "y": 50 } }
      ],
      "courses": [
        {
          "id": "c1",
          "name": "Easy",
          "controls": [
            { "controlId": "S1", "type": "start" },
            { "controlId": "31" },
            { "controlId": "32" },
            { "controlId": "F1", "type": "finish" }
          ],
          "mapId": "map-1",
          "targetDifficulty": "yellow"
        }
      ],
      "classAssignments": [{ "className": "Open", "courseName": "Easy", "numberOfCompetitors": 1 }],
      "vertices": [
        { "id": "1001", "x": 40, "y": 50 },
        { "id": "1002", "x": 80, "y": 50 },
        { "id": "1003", "x": 120, "y": 50 },
        { "id": "1004", "x": 160, "y": 50 }
      ],
      "edges": [
        { "from": "S1", "to": "31", "label": "" },
        { "from": "31", "to": "1001", "label": "" },
        { "from": "1001", "to": "1002", "label": "" },
        { "from": "1001", "to": "1003", "label": "A", "reverseLabel": "a", "ignoreLength": true },
        { "from": "1002", "to": "1004", "label": "B", "reverseLabel": "b", "ignoreLength": true },
        { "from": "1003", "to": "32", "label": "" },
        { "from": "32", "to": "1004", "label": "" },
        { "from": "1004", "to": "F1", "label": "", "oneWay": true }
      ],
      "polygons": [
        {
          "id": "floor-1",
          "points": [{ "x": 0, "y": 0 }, { "x": 100, "y": 0 }, { "x": 100, "y": 100 }, { "x": 0, "y": 100 }],
          "level": 1,
          "elevation": 3,
          "origin": { "x": 0, "y": 0 }
        },
        {
          "id": "floor-2",
          "points": [{ "x": 100, "y": 0 }, { "x": 200, "y": 0 }, { "x": 200, "y": 100 }, { "x": 100, "y": 100 }],
          "level": 2,
          "elevation": 6,
          "origin": { "x": 80, "y": 0 }
        }
      ]
    }
  ],
  "splitResults": {
    "source": "winsplits",
    "downloadedAt": "2026-03-09T18:00:00Z",
    "anonymized": true,
    "classes": [
      {
        "className": "Open",
        "controlCodes": ["31", "32"],
        "competitors": [{ "place": 1, "totalSeconds": 31, "legSeconds": [5, 12, 14] }]
      }
    ]
  }
}
```

[training-format.md](training-format.md#example) shows the training file generated from it.

## Event

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | UUID. It never changes, so versions of the same event can be matched. |
| `name` | string | yes | Name of the event |
| `startTime` | object | yes | `date` as `YYYY-MM-DD`, and optionally `time` as `10:00:00+01:00` |
| `country` | string | yes | `"norway"`, `"sweden"` or `""` for others |
| `raceCourses` | object[] | yes | Always one element, with the fields below |
| `eventUrl` | string | no | Web page of the event, often in Eventor |
| `eventImageUrl` | string | no | Picture: a URL or an embedded image (`data:image/…;base64,…`) |
| `mapDownloadUrl` | string | no | Where to download the map |
| `splitResultsUrl` | string | no | Web page with the split times |
| `splitResults` | object | no | The split times, see [Results](#results) |
| `difficultyScoringModel` | string | no | Model for difficulty points, as `name@version`. Without it, or when the model is unknown, the app uses its default. |

## Coordinates

Every position is `x` and `y` in **map coordinates**: millimetres on the printed map. Controls, vertices, floors, directions and georeference points all use the same system.

- The distance in metres between two points on the same part of the map is `hypot(dx, dy) × scale / 1000`. On a map in 1:500, 10 mm are 5 m.
- The origin and the direction of Y differ between files. `mapPositionTopLeft` and `mapPositionBottomRight` tell which: when Y is larger at the bottom, Y points down, else up.
- The floors lie **side by side** on the map. Two points close to each other on the map can be on different floors, and a point right above another in the building is somewhere else on the map. Use [Floor](#floor) to know the floor.

## Map

`raceCourses[0].maps[]`. All files here have one map.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | no | UUID |
| `scale` | number | yes | 500 means 1:500 |
| `image` | object | yes | The PDF, see below |
| `mapPositionTopLeft` | {x, y} | yes | Map coordinates of the top left corner of the document |
| `mapPositionBottomRight` | {x, y} | no | Map coordinates of the bottom right corner of the document |
| `layout` | string | yes | How pages are placed: `"horizontal"` side by side, `"vertical"` below each other, `"pages"` one at a time |
| `pageCount` | integer | no | Number of pages, 1 when missing |
| `pageTransformMode` | string | no | `"automatic"` (default): the corners apply to the whole document. `"manual"`: every page has its own. |
| `pageTransforms` | object[] | no | For `"manual"`: `topLeft` and `bottomRight` of each page, as `{x, y}` |
| `georeference` | object | no | `points`: exactly two, each with `map` as `{x, y}` and the same spot as `geo` with `latitude` and `longitude` (WGS84) |
| `saveEncoded` | boolean | no | Whether the app embeds the PDF when saving |

`image`:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `encodedData` | string | no | The PDF in base64, without a `data:` prefix |
| `width`, `height` | number | no | Size of the first page in mm |
| `url` | string | no | Name of the PDF file it was made from. Not a working link. |

From map coordinates to millimetres on the document, per axis:

```
mm = (position − topLeft) / (bottomRight − topLeft) × size of the document
```

The document is the pages together, as given by `layout` and `pageCount`. In `"manual"` mode it is one page, with the corners of that page.

## Control

`raceCourses[0].controls[]`. Holds every start, control and finish in the event.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | The control code, such as `"31"`. In some files the controls are numbered in another way. |
| `type` | string | yes | `"start"`, `"control"` or `"finish"` |
| `mapPosition` | {x, y} | yes | Centre of the circle |
| `mapText` | string | no | Text to print instead of the number |

A control is also a node in the [graph](#graph).

## Course

`raceCourses[0].courses[]`

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | UUID |
| `name` | string | yes | Name, used by the class assignments |
| `controls` | object[] | yes | Start, controls and finish in running order, see below |
| `mapId` | string | no | Often empty or without a match. Then the first map applies. |
| `numberOfCompetitors` | integer | no | Number of runners, for traffic analysis |
| `targetDifficulty` | string | no | The level it is meant for: `"white"`, `"yellow"`, `"orange"`, `"purple"` or `"black"`, from easy to hard |

`controls[]` in a course:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `controlId` | string | yes | `id` of the control. The same control can occur several times. |
| `type` | string | no | As for the control. When it is missing, use the type of the control. Write it at least for the start and finish. |
| `mapText` | string | no | Number or text to print on this course |
| `mapExchange` | string | no | `"change"`: the runner takes a new map here. `"flip"`: the runner turns the map over. |

**A start in the middle of a course** is not a stop. It marks where the next part of the map begins. Remove every start except the first before you count controls or legs.

## Class assignment

`raceCourses[0].classAssignments[]`

| Field | Type | Required | Meaning |
|---|---|---|---|
| `className` | string | yes | Name of the class |
| `courseName` | string | yes | `name` of its course |
| `numberOfCompetitors` | integer | no | Number of runners in the class |

## Graph

The graph tells where one can walk. The **nodes** are all `vertices` and all `controls`. The two share one set of ids.

`raceCourses[0].vertices[]` has `id` (string), `x` and `y`.

`raceCourses[0].edges[]`:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `from`, `to` | string | yes | Ids of two nodes |
| `label` | string | yes | Stair letter for the direction `from` → `to`. `""` when it is not a stair. |
| `reverseLabel` | string | no | Stair letter for the direction `to` → `from` |
| `oneWay` | boolean | no | `true`: only from `from` to `to` |
| `ignoreLength` | boolean | no | `true`: the length is 0. Used for stairs, and for connections between parts of the map. |
| `length` | number | no | Metres, set by hand. It comes before `ignoreLength` and the calculated length. |

- **An edge is a stair when `label` is not empty.** Such an edge is one flight. In all files here `label` is upper case and leads up, and `reverseLabel` is the same letter in lower case and leads down. A stair over several floors is several edges with the same letter.
- **The length of an edge** is `length` if it is set, else 0 if `ignoreLength` is `true`, else the distance between its ends in metres.
- **Lines that cross on the map are not connected.** Two edges are connected only when they share a node.
- A few edges without a label also have `ignoreLength`. They continue a corridor from one part of the map to another.
- A few stairs connect places on the same floor, for example two buildings. The floor of a node comes from the floors below, not from the letters.

## Floor

`raceCourses[0].polygons[]`. Each polygon is the area of the map where one floor, or a part of it, is drawn.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | |
| `points` | {x, y}[] | yes | Outline. The last point connects to the first. |
| `holes` | {x, y}[][] | no | Areas inside that do not belong to the floor |
| `level` | integer | yes | Floor number. It can be 0 or negative. |
| `elevation` | number | no | Height in metres. When it is missing, use 3 m per level. |
| `origin` | {x, y} | no | A point that lies exactly above or below the `origin` of the other floors. Use it to place the floors on top of each other. |

The floor of a node is the `level` of the polygon it lies in. Nodes outside all polygons have no known floor. The app then uses 0, and 1 in the training files.

## Direction

`raceCourses[0].directions[]`. Signs and closed areas that the course planner has drawn on the map (ISInOM symbols). They are **only drawings**: routes follow the graph, so a one-way passage must also be `oneWay` there. One file has this list today.

All have `id` and `kind` (strings). The rest depends on `kind`:

| `kind` | Other fields |
|---|---|
| `uncrossable`, `oob-boundary`, `oob-area-boundary` | `points` ({x, y}[]), a line. `closed` (boolean, optional) joins the ends. |
| `oob-area` | `points`, an area that is out of bounds. `outline` (boolean, optional, default `true`) |
| `one-way` | `points`, in the direction of travel. `style`: `"single"` or `"line"` |
| `compulsory-crossing`, `compulsory-switch`, `compulsory-one-way-switch`, `map-flip-point` | `position` ({x, y}) and `rotation` in degrees, clockwise |

## Custom route

`raceCourses[0].customRoutes[]`. A route on a course that someone has drawn, such as the way the course planner chose.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `id`, `name` | string | yes | |
| `courseId` | string | yes | `id` of the course |
| `className` | string | no | The class the route was run in |
| `description` | string | no | Free text about the whole route, which can have line breaks |
| `video` | object | no | `filename`: name of a video of the run. The video itself is not in the file |
| `legs` | object[] | yes | `fromControlId`, `toControlId`, `path` and, when there is one, `description`: free text about the leg, which can have line breaks |
| `timestamp` | string | no | When it was made (ISO 8601) |

`path[]` holds the points of the leg, from control to control. Points that follow each other are not always neighbours in the graph: take the shortest way between them.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `nodeId` | string | yes | A vertex or control |
| `legTime` | number | no | Seconds from the start of the leg |
| `estimated` | boolean | no | `true`: the time is worked out by the app |
| `videoTime` | number | no | Seconds from the start of the video when the runner is at this point |
| `tags` | array of strings | no | The runner's own tags on the point, such as "Wrong turn" |

## Results

`splitResults` holds the split times of all classes.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `source` | string | yes | `"winsplits"` or `"iof-xml"` |
| `url` | string | no | Where they were downloaded from |
| `fileName` | string | no | The file they were read from |
| `downloadedAt` | string | yes | ISO 8601 |
| `anonymized` | boolean | yes | `true`: no names or clubs. This is so in all files here. |
| `classes` | object[] | yes | See below |

`classes[]`:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `className` | string | yes | Name of the class |
| `controlCodes` | string[] | yes | Controls in running order, without start and finish |
| `competitors` | object[] | yes | See below |

`competitors[]`:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `place` | integer | no | Missing when the runner has no valid result |
| `totalSeconds` | number | no | Time for the whole course |
| `legSeconds` | (number or null)[] | yes | Seconds on each leg. `null` when a time is missing. |

```
legSeconds.length = controlCodes.length + 1
legSeconds[0]     = start to the first control
legSeconds[i]     = controlCodes[i − 1] to controlCodes[i]
the last          = the last control to the finish
```

- Do **not** add names, clubs or other personal data. This repository is public.
- Some files have results for more courses than they have drawn. Then some `controlCodes` are not in `controls`.
- Class names are matched without regard to case and spaces at the ends. A class without an assignment can be matched to a course by its control codes.

## Fields from older versions

These occur in some files. They have no meaning now, so do not use or add them.

| Field | Use instead |
|---|---|
| `edges[].type`, `edges[].levelChange` | `label` and `polygons` |
| `edges[].edgeLength` | The calculated length, or `length` |
| `controls[].level`, `controls[].extensions` | `polygons` |
| `maps[].image.fileReference` | `url` |

## Checklist for edits

- Every `controlId`, `from`, `to` and `nodeId` exists. When you rename a control, change it in the courses, edges and custom routes too.
- No control and vertex have the same id.
- When you rename a course, change `courseName` in the class assignments too.
- `id` of the event and of the courses is unchanged.
- There are no names of runners in the results.
- Generate the [training file](training-format.md) again.

## Reading it

Show a file without the map and the picture:

```bash
jq 'del(.raceCourses[].maps[].image.encodedData, .eventImageUrl)' events/2026-03-08-Fossum-inne-o.json
```

List the courses with level and number of points, including start and finish:

```bash
jq -r '.raceCourses[0].courses[] | "\(.name): \(.targetDifficulty // "-"), \(.controls | length) points"' events/2026-03-08-Fossum-inne-o.json
```

Build the graph and measure an edge, in Python:

```python
import json
from math import hypot

event = json.load(open("events/2026-03-08-Fossum-inne-o.json", encoding="utf-8"))
race = event["raceCourses"][0]
scale = race["maps"][0]["scale"]
nodes = {v["id"]: v for v in race["vertices"]}
nodes.update({c["id"]: c["mapPosition"] for c in race["controls"]})

def metres(edge):
    if "length" in edge:
        return edge["length"]
    if edge.get("ignoreLength"):
        return 0
    a, b = nodes[edge["from"]], nodes[edge["to"]]
    return hypot(a["x"] - b["x"], a["y"] - b["y"]) * scale / 1000

graph = {}  # node id -> [(next node id, metres, stair letter or "")]
for e in race["edges"]:
    graph.setdefault(e["from"], []).append((e["to"], metres(e), e["label"]))
    if not e.get("oneWay"):
        graph.setdefault(e["to"], []).append((e["from"], metres(e), e.get("reverseLabel") or e["label"]))

print(len(nodes), "nodes,", sum(1 for e in race["edges"] if e["label"]), "flights of stairs")
```
