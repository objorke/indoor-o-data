# Indoor-O data

Example events from indoor orienteering, ready to open in two apps:

- [Indoor-O Route Analysis](https://github.com/objorke/indoor-o-route-analysis), for planning and checking courses
- [Indoor-O Training](https://github.com/objorke/indoor-o-training), for practising route choice

The data can also be a good source for research on indoor orienteering.

In December 2026 there are 26 events from Norway, Sweden and Italy, with 180 courses. 23 of the events have split times, without names.

## Open an example

| App | How |
|---|---|
| Route Analysis | **File menu → Examples**, then choose an event |
| Training | **Import**, then choose an event under *Import example* |

The apps read the files from the `main` branch of this repository, so you do not need to download anything. You can also download a file and open it in the app.

## What is here

| Folder | Content | Format |
|---|---|---|
| [`events/`](events) | One file per event: map, controls, courses, the graph of corridors and stairs, floors, split times | [event-format.md](docs/event-format.md) |
| [`training/`](training) | The same courses for the training app: the routes on every leg, with length and difficulty. Generated from the event files. | [training-format.md](docs/training-format.md) |
| [`docs/`](docs) | Description of the [file formats](docs/README.md), for people and AI agents | |

Both data folders have an `index.json` that lists the files ([index-format.md](docs/index-format.md)).

## Use in research

The event files hold three things together: the building as a graph over several floors, the courses, and how long the runners used on each leg. This makes it possible to study route choice, difficulty, running speed and the time stairs take. The [event format](docs/event-format.md#reading-it) has examples in Python and `jq`.

Keep this in mind:

- The graphs are drawn by hand from the maps. They can have errors, and distances are approximate.
- The difficulty points in the training files come from a model. They are not measurements.
- Split times tell how long a leg took, not which route the runner chose.
- Not all results belong to a course that is drawn here, and some split times are missing.
- The events are a selection, mostly from Norway and Sweden. They do not represent all indoor orienteering.
- State the commit or date you used. The files are corrected from time to time.

## License

The content has **different owners**. Only a part of it is free for any use, under [CC0 1.0](LICENSE-CC0-graph-and-analysis.txt).

| Content | Where | License |
|---|---|---|
| Graph and floors | `vertices`, `edges` and `polygons` in the event files | [CC0 1.0](LICENSE-CC0-graph-and-analysis.txt) |
| Analysis data | Routes, lengths and difficulty in the training files | [CC0 1.0](LICENSE-CC0-graph-and-analysis.txt) |
| Documentation | `docs/` and this file | [CC0 1.0](LICENSE-CC0-graph-and-analysis.txt) |
| Maps | The PDF inside the event files (`maps`) | Unknown. The rights may belong to the club, organizer or mapmaker. |
| Courses | `controls` and `courses` | Unknown. The rights may belong to the club or organizer. |
| Results | `splitResults` | Unknown. The rights may belong to the club or organizer. |
| Pictures | `eventImageUrl` in the event and training files | Unknown |

**CC0** means that the contributors give up their rights to these parts, as far as the law allows. You can copy, change and use them for anything, also commercially, without asking and without giving credit. We still appreciate a link to this repository, and in research a citation with the commit or date.

The graphs and floors are drawn on top of the maps. CC0 covers only the contributors' work, not any rights the mapmaker may have.

For the parts with an unknown license, ask the club, organizer or owner before you publish them again or use them for anything else than trying the apps. `eventUrl` in each file leads to the event's web page.

Do you own something here and want it changed, credited or removed? Please [open an issue](https://github.com/objorke/indoor-o-data/issues).

## Corrections

Found a missing passage, a wrong stair letter or another error? [Open an issue](https://github.com/objorke/indoor-o-data/issues) with the event and the place on the map. If you edit an event file yourself, see the [checklist](docs/event-format.md#checklist-for-edits). Never add names of runners.
