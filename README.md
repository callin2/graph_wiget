# graph_wiget

This TypeScript widget displays graphs in a browser using Cytoscape.js.
Open the [hosted examples](https://callin2.github.io/graph_wiget/) and select
**simple** to see two nodes and an edge alongside the [example code](test/index.html).
GitHub Pages serves `gh-pages`. The local instructions below describe `dev`,
which has a smaller example menu.

## Run the examples locally

1. Install Node.js with npm. Run `npm install` in the repository root.
   The project uses webpack 3
   and does not specify a supported Node.js version.
2. Run `npm start` and open the local URL printed by `http-server` in Chrome.
   The [example menu](index.html) loads external scripts, including jQuery,
   so keep internet access available.
3. Select an example to check it manually. `package.json` defines no `test` script.

## Rebuild after source changes

The simple example loads the checked-in `dist/GraphWidget.js`. On `dev`,
`npm run build` runs webpack once to write `dist/GraphWidget.js` and
`dist/OperationWidget.js`. Run it again after editing the TypeScript sources.
On `master`, the same command keeps watching for changes (`-w`).

## API documentation

Run `npm run docs` to generate TypeDoc HTML from `src/`. With `npm start`
running, open `/docs/index.html` on the local server.

## UML test

The original [Pegmatite](https://github.com/callin2/pegmatite) Chrome extension
was for previewing PlantUML blocks like the one below. TypeDoc runs independently.

```uml
@startuml
[*] --> State1
State1 --> [*]
State1 : this is a string
State1 : this is another string

State1 -> State2
State2 --> [*]
@enduml
```
