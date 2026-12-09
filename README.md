<div align="center">

# codemap

**Your code base as a city you can walk through.**

Every file a floor, every group of files a building, every tier of the architecture a platform:
the city shows what the code is, how it hangs together, who knows it and where to review first.

One static HTML page. Nothing to install for the reader, nothing to serve.

<img src="docs/images/hero.jpg" alt="compas_timber as a city: buildings on the domain platform, pipes between them, the application platform hovering above" width="100%">

<sub><i>compas_timber, mapped. The domain tier is the large platform; application floats above it, data and integration below.</i></sub>

</div>

---

## Reading the city

<img src="docs/images/anatomy.jpg" alt="One building with its parts labelled: floors, warning signs, garden, podium, pins, hatched roof, bus, signpost, bikes" width="100%">

| | |
|---|---|
| **Platform** | A tier: presentation, application, domain, data, integration. Each file is sorted by what its code uses (UI, HTTP or a command line, nothing but logic, storage, another program's API); where the code shows nothing, its path decides. |
| **Building** | A room: files that depend on each other and change together (*by dependencies*, Louvain), or the folders they are filed in (*by folders*). Switching moves every file from one to the other, and the panel says how far the two agree. |
| **Floor** | A file, as tall as its lines, the biggest at the bottom; coloured by language, folder, recent change, duplication, complexity or age. |
| **Pipe** | A dependency, routed along the streets: grey one way, red where each uses the other; yellow beads flow the way a change spreads. Navy dashed cables under the glass are files that only *change* together. |
| **Podium** | Every building stands on one; pipes of the same tier run into it, and its terrace carries the garden, the bins, the cone, the signpost, the bus and the bikes. |

### What stands on it

<table>
<tr>
<td align="center" width="12.5%"><img src="docs/images/icons/garden-1.png" width="72"><br><b>Garden</b><br><sub>tests reach it</sub></td>
<td align="center" width="12.5%"><img src="docs/images/icons/docs-4.png" width="72"><br><b>Signpost</b><br><sub>a blade per documented quarter</sub></td>
<td align="center" width="12.5%"><img src="docs/images/icons/todo-todo.png" width="72"><br><b>Warning signs</b><br><sub>TODO, FIXME, HACK</sub></td>
<td align="center" width="12.5%"><img src="docs/images/icons/bus-1.png" width="72"><br><b>Bus</b><br><sub>one person wrote ⅔ of it</sub></td>
<td align="center" width="12.5%"><img src="docs/images/icons/bus-0.png" width="72"><br><b>Out of service</b><br><sub>…and has left</sub></td>
<td align="center" width="12.5%"><img src="docs/images/icons/bikes.png" width="72"><br><b>Bikes</b><br><sub>people at work, last 6 months</sub></td>
<td align="center" width="12.5%"><img src="docs/images/icons/build.png" width="72"><br><b>Crane</b><br><sub>most recent churn</sub></td>
<td align="center" width="12.5%"><img src="docs/images/icons/smoke-1.png" width="72"><br><b>Smoke</b><br><sub>top crime-scene suspect</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/images/icons/magic-2.png" width="72"><br><b>Pins</b><br><sub>magic values</sub></td>
<td align="center"><img src="docs/images/icons/dup.png" width="72"><br><b>Hatching</b><br><sub>much copied code</sub></td>
<td align="center"><img src="docs/images/icons/swallowed.png" width="72"><br><b>Rubbish bin</b><br><sub>a swallowed error</sub></td>
<td align="center"><img src="docs/images/icons/violation.png" width="72"><br><b>Cone</b><br><sub>a layer violation</sub></td>
<td align="center"><img src="docs/images/icons/maze-2.png" width="72"><br><b>Maze</b><br><sub>average complexity</sub></td>
<td align="center"><img src="docs/images/icons/classes.png" width="72"><br><b>Lit windows</b><br><sub>a class each</sub></td>
<td align="center"><img src="docs/images/icons/glass-05.png" width="72"><br><b>Glass wall</b><br><sub>abstract code</sub></td>
<td align="center"><img src="docs/images/icons/kit-network.png" width="72"><br><b>Dish</b><br><sub>calls the network</sub></td>
</tr>
</table>

Also on the roofs: a water tank (storage), a billboard (UI), a lit door (command line), a lattice mast (a server).
Ribbed containers are generated files. Code that runs inside Rhino, Grasshopper, Revit, Archicad or Blender is wired
by cable to that program's factory beside its tier; every web address the code names is a satellite circling the city.

---

## Many ways to look

<table>
<tr>
<td width="33%"><img src="docs/images/pits.jpg" alt="The pits form"><br><b>Pits.</b> The same rooms dug below the platform, as deep as their code, one band per file.</td>
<td width="33%"><img src="docs/images/night.jpg" alt="The city at night"><br><b>Night.</b> A slider from dawn to night, or <i>Auto</i> with your clock. After dark the windows and the warning lights come on.</td>
<td width="33%"><img src="docs/images/roads.jpg" alt="Roads and paths"><br><b>Roads.</b> Each person's path joins the buildings they wrote, a bike riding along it. The pipes fade out to make room.</td>
</tr>
</table>

Top, axonometric, perspective and front views; a cross-section slider through the tiers; find a room or a file
(<kbd>/</kbd>); a replay where each file appears when it last changed; a class diagram per room (ELK). Every toolbar
button has a key; the <kbd>?</kbd> explains every symbol.

## Who knows the code

<img src="docs/images/panel-scenes.png" alt="A bus stop with the bus factor, a bus naming its owner, and a row of bikes; the city's bus station and bike racks" width="100%">

From `git log`: the lines each person added and removed in each file. Moves and reformats are capped so they
make no owner, and bots are left out.

- The **bus factor** of a building is the fewest people who wrote more than half of it.
- Where one person wrote two thirds or more, a **bus** waits at the back of the building. It runs grey and *out of service* once that person has not committed for a year.
- A **bike** stands out front for each person who changed the building in the last six months. Point at the bikes and their riders' paths appear.
- An **Owners** switch colours each floor by its main author's share: blue for shared, amber for one person, grey for someone who has left.

People are letters (A, B, …, by how much of the code each changed). Use `--author-names` to show their names.

## The panel and the screens

<table>
<tr>
<td width="34%" valign="top"><img src="docs/images/panel.jpg" alt="The building panel"><br><b>A building's panel.</b> Its elevation with a Floors / Tests / Docs / Owners switch, an inspection report, its neighbourhood, its unfinished work, who knows it, and its logbook.</td>
<td width="66%" valign="top"><img src="docs/images/crime.jpg" alt="The crime scene"><br><b>Crime scene.</b> Changes × complexity, after Tornhill: the rooms to review first, with the evidence against each.<br><br><img src="docs/images/coupling.jpg" alt="The coupling matrix"><br><b>Coupling.</b> Who uses whom, ordered down the stack, so dependencies that go back up, the cycles and the hidden coupling stand out.</td>
</tr>
</table>

---

## How it works

```mermaid
flowchart LR
  repo[(Repository)] --> ts[tree-sitter<br/>syntax of every file]
  repo --> git[git log<br/>history, authors]
  repo -. optional .-> scip[SCIP indexers<br/>Pyright · TypeScript · Roslyn]
  ts --> model{{model}}
  git --> model
  scip --> model
  model --> rooms[rooms<br/>Louvain or folders]
  rooms --> layout[tiers, plots, streets]
  layout --> page[[index.html<br/>three.js city]]
```

- **Syntax** (every language): [tree-sitter](https://tree-sitter.github.io) parses each file; size, functions,
  complexity (McCabe), parameters, magic values, swallowed errors, TODO comments, documentation and clones (a rolling
  hash over runs of 60 tokens, each spanning 5 lines or more) are counted on the syntax trees.
- **References, resolved** where a compiler-grade indexer covers the language (`[index]` in the config): the
  [SCIP](https://github.com/sourcegraph/scip) indexers [scip-python](https://github.com/sourcegraph/scip-python)
  (Pyright), [scip-typescript](https://github.com/sourcegraph/scip-typescript) and
  [scip-dotnet](https://github.com/sourcegraph/scip-dotnet) (Roslyn; Windows-only target frameworks allowed, so a
  Revit add-in indexes on Linux) record every definition and reference with the symbol it means.
- **References, matched by name** elsewhere: imports resolved to files, and names one file defines that another uses.
  Good hints, not proof; the page always says how much of the code is resolved and how much rests on names.
- **Tests** are read, never mapped: a test reaches a file it imports, or one holding a base class of what it imports.
  This is reach, not line coverage.
- **History**: churn, co-change, hotspots, age and ownership from `git log`.
- **Layout**: Louvain communities and spring layouts (networkx) with fixed seeds, so the city stays put while the code
  does.

Languages: Python, C#, C++, TypeScript, JavaScript.

## Use it

### As a GitHub Action

```yaml
jobs:
  codemap:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0          # the history: churn, co-change, hotspots, owners
      - uses: gramaziokohler/codemap@main
        with:
          config: .github/codemap.toml
          out: codemap
      - uses: actions/upload-artifact@v4
        with:
          name: codemap
          path: codemap/
```

Inputs: `config` (default `codemap.toml`), `root` (default `.`), `out` (default `codemap`), `json` (optional, the
model as JSON), `index` (default `true`: run the indexers in `[index]`), `setup` (default `true`: run the `[index]`
setup commands first). Output: `page`, the path of `index.html`.

### Locally

```sh
uv run codemap.py --config path/to/codemap.toml --root path/to/repo --out /tmp/map
open /tmp/map/index.html
```

`uv` reads the dependencies from the script's header (tree-sitter-language-pack, networkx, numpy).

| Option | |
|---|---|
| `--index` | run the indexers in `[index]` (through `npx`, Node 18+; for C#, `dotnet`, the .NET 8 SDK) |
| `--setup` | with `--index`: run the `[index]` setup commands first, as the action does |
| `--scip PATH[=FOLDER]` | read an index made beforehand |
| `--json PATH` | also write the model as JSON |
| `--author-names` | name the people in the map (by default, letters) |

### The config

See [examples/codemap.toml](examples/codemap.toml): `title`, `rooms` (how many to aim for), `include` and `exclude`
(globs), `generated` (counted, not judged), `[anchors]` (pull a component toward a side), `[tiers]` (a file's tier by
hand) and `[index]` (which folders to index, and how to set them up).

## Vendored

three.js r146 with OrbitControls (MIT) and elkjs 0.9.3 (EPL-2.0), embedded in every page; their licences are in
`vendor/`.
