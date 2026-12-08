# codemap

A spatial map of a code base, to see what the code is and where to review first. One static HTML page, nothing to
serve.

- **Platforms** are the classic tiers (presentation, application, domain, data, integration), stacked. Each file is
  sorted into one by what its code uses (UI, HTTP or a command line, nothing but logic, storage, another program's
  API); where the code shows nothing, its path decides; `[tiers]` in the config overrides both. A platform's size comes
  in steps and grows with the files on it.
- **Rooms**, two ways. *By dependencies*: files of a tier that depend on each other and change together (Louvain).
  *By folders*: the folders the code is filed in, a big folder split into its sub-folders. Switching moves every file
  from one to the other; the panel says how far the two agree and where they do not.
- **Pits** below each room, as deep as its code, one band per file; corridors and tubes for coupling; pins, hatching
  and rubbish bins for magic values, duplication and swallowed errors; traffic cones for layer violations; hotspots,
  cycles, clones.
- **Views**: top, axonometric, perspective, front; a cross-section slider; a class diagram per room (ELK).
- **Time of day**: a slider from dawn to night, or Auto (your clock); at night the page turns dark and the city lights
  up.
- **City elements**, each tied to the code: cranes (most recent churn), smoke (top crime-scene suspects), a glass curtain wall (abstract rooms), a roof kit (network big dish, storage tank, UI billboard, CLI door) and prefab containers (generated files), signposts (documentation: the share of public functions over 3 lines and classes that carry a docstring, or a `///` or `/** */` comment above them in C#, C++ and TypeScript; private names and property setters are not counted; a blade per documented quarter on the terrace's front-right corner, and a Docs switch in the panel that colours each floor by its file's share), warning signs (TODO, FIXME/XXX and HACK comments, read from the comments only: a striped sign per marker on the file's floor, yellow and black for a TODO, red and white for a FIXME or HACK; a building's panel lists what each says), and gardens (what the tests reach: a lawn along the left side of each building's podium, a stretch per file, green where a test imports the file or a class deriving from it, bare paving where none does, and a row of tall trees on the green; rubbish bins for swallowed errors on the right side, closer the better tested). Test files are read for this only, never mapped: exclude patterns that only name tests (`tests/*`, `*/test_*.py`) do not keep them out, and a Python test file counts only if it holds `test…` functions. This is reach, not line coverage. In the buildings form each building stands on a podium, the garden on its terrace, and the pipes of its tier run into the podium. In the panel, a Floors / Tests switch over the skyline and over a building's elevation colours each floor by the tests that reach its file; the elevation grows the building's garden
- **Who knows the code**, from `git log` (lines added and removed per person and file, at most 300 per commit and file so a move or a reformat makes no owner; bots left out; names as `.mailmap` gives them), shown only where more than one person wrote the code: a bus at the back of a building's right side where one person wrote two thirds of it or more, its board naming them, grey and out of service when that person has not committed for a year; a bike along the front, from the signpost, for each person who changed the building in the last six months (both counted back from the newest commit). Pointing at a building's bikes, or at a bike in the panel, lays the streets at the podium's height (the pipes ghosted) and each rider's path along them, in their colour, joining the buildings they wrote (2% of the lines or more); a Roads button in the toolbar (W) shows everyone's. The building's panel gives the bus factor (the fewest people who wrote more than half of it) and who wrote each file; an Owners switch colours each floor by its main author's share. People are letters (A, B, … by how much of the code each changed); `--author-names` puts their names in the map and its JSON.
- **Plug-ins**: code that calls a host program (Rhino, Grasshopper, Revit, Archicad, Blender; recorded per file as `hosts`) is wired by cable to that host's factory, on a small platform beside its tier
- **Network**: per networked file, whether it calls out, serves or holds a live connection, and the outside hosts it names (`net`); each host a satellite orbiting over the city, the calling rooms' dishes tracking it; a server a lattice mast
- **Screens** beside the map (tabs at the top): a *crime scene* (changes × complexity, after Tornhill) ranking the
  rooms to review first, with the evidence against each; and a *coupling* matrix ordered down the stack, so the
  dependencies that go back up, the cycles and the hidden coupling stand out. A ? explains every number.

Languages: Python, C#, C++, TypeScript, JavaScript (tree-sitter). Everything is derived anew on each run, with fixed
seeds; nothing is pinned.

## What the analysis rests on

- **Syntax** (every language): [tree-sitter](https://tree-sitter.github.io) parses each file; size, functions,
  complexity (McCabe: decisions per function), parameters, magic values, swallowed errors and clones (a rolling hash
  over runs of 60 tokens that keep their names, only literals blanked, each spanning 5 lines or more; counted in
  copied lines) are counted on the syntax trees.
- **References, resolved** where a compiler-grade indexer covers the language (`[index]` in the config): the
  [SCIP](https://github.com/sourcegraph/scip) indexers [scip-python](https://github.com/sourcegraph/scip-python)
  (Pyright), [scip-typescript](https://github.com/sourcegraph/scip-typescript) (the TypeScript compiler) and
  [scip-dotnet](https://github.com/sourcegraph/scip-dotnet) (Roslyn; each project restored, Windows-only target
  frameworks allowed, so a Revit add-in indexes on Linux) record every definition and every reference with the
  symbol it means. Which file depends on which, which class derives
  from or uses which, come from those; nothing is guessed by name.
- **References, matched by name** elsewhere: imports resolved to files, and names one file defines that another uses
  (only names defined in at most two files). Good hints, not proof: a common name can link the wrong file.
- **History**: `git log` for recent changes, what changes together (co-change) and hotspots.
- **Rooms and layout**: Louvain communities and spring layouts (networkx), with fixed seeds and a fixed order.

The page says how much of the code is resolved (overall, per room, a *Resolved* column), so it is always clear which
numbers rest on the compiler and which on names. C++ (scip-clang) is next.

## As a GitHub Action

```yaml
jobs:
  codemap:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0          # the history: churn, co-change, hotspots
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

## Locally

```sh
uv run codemap.py --config path/to/codemap.toml --root path/to/repo --out /tmp/map
open /tmp/map/index.html
```

`uv` reads the dependencies from the script's header (tree-sitter-language-pack, networkx, numpy). With `--index` the
indexers in `[index]` run through `npx` (Node 18 or newer) and, for C#, `dotnet` (the .NET 8 SDK), on the
environments already there; `--setup` runs the
`[index]` setup commands first, as the action does. `--scip PATH[=FOLDER]` reads an index made beforehand. `--author-names` names the people in the map (by default, letters).

## The config

See [examples/codemap.toml](examples/codemap.toml): `title`, `rooms` (how many to aim for), `include` and `exclude`
(globs), `generated` (counted, not judged), `[anchors]` (pull a component toward a side), `[tiers]` (a file's
tier by hand) and `[index]` (which folders to index, and how to set them up).

## Vendored

three.js r146 with OrbitControls (MIT) and elkjs 0.9.3 (EPL-2.0), embedded in every page; their licences are in
`vendor/`.
