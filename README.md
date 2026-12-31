# Component library

Real parts for designs of machines: motors, batteries, propellers, sensors, frames and more. SimLAB reads them, and so can
anything else that reads TOML. A component does not say which design it is for: its numbers decide where it fits.

Each component is a folder:

```
electrics/motors/drone/<name>/
  part.toml          its name, sources and all numbers, the newest
  versions/1.toml    the numbers of version 1, never changed again
```

The first folder is the module of SimLAB that explains how it works. The folders below that only keep order.
Designs find a component by its whole place in here, so do not move or rename one. A project says in its `design.toml` which ones
belong together in a group to choose from, also by their place. It can also set numbers of a component there, for itself only.
Nothing in here changes then.

- Every number says its unit and how far to trust it: `measured`, `independent`, `maker`, `shop` or `estimate`.
- A number that nobody published is an estimate and says so, or it is in `gaps`.
- The version goes up when a number, a shape or the material changes, not for a new model or note. The panel Component library of
  SimLAB makes one with "Create version 2". Projects choose which version they use.
- `model` is a file in the asset library, such as `models/components/<its place in here>.glb`. A component works without it.

## Adding one

Use "Import" in the panel Component library of SimLAB, and choose its folder, or a folder with many of them.

- A `model.glb` beside its `part.toml` goes to the asset library.
- When nothing is missing, it gets version 1. Else SimLAB says what is missing, and no design can use it yet.
- A component that is here already is never written over.

You can also put its folder in here yourself. SimLAB shows it within a second or so, and it gets version 1 in the same way.

## Getting only some of them

This library can stay where it is, for example on another disk, while SimLAB lists what is in it:

1. Choose its folder with "Import" in the panel Component library, and then "Only list them". `"libraries": { "from": "..." }` in `config.json` of SimLAB does the same.
2. Press "Get" beside a component. SimLAB copies it with its versions, its type and its 3D model, and checks each file.

The models come from `models/` in that folder, or from `asset-library` beside it. For now this works with a folder, not with an address.

`./simlab --catalogue <this folder>` writes `catalogue.toml`: all components with the size and SHA-256 of each file. SimLAB reads it in
place of the folders. Write it again whenever something in here changes. While a file has a mistake, no list is written.

## Types

`types/` has one file for each type of component. There is no fixed list: a new file is a new type. How a type works is code in a
module of SimLAB. Until one explains a new type, a design can have its components, but SimLAB cannot simulate that design.

```toml
type = "motor"            # the word that part.toml says
name = "Motor"
help = "Turns a propeller, a wheel or a joint."

[[field]]
key = "kv"                # its name in part.toml
name = "KV"               # its name on the screen
takes = "number"          # text, number, numbers, table, material or shape
unit = "rpm/V"
need = true               # without it no design can use the component

[[filter]]                # "at most so much" in the panel Component library
name = "Weight"
unit = "g"
of = ["mass"]
```

`types/component.toml` says what every component has.

A propeller model turns anticlockwise, seen from above. SimLAB draws its mirror image where it turns clockwise.
