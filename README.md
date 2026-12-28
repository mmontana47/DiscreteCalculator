# DiscreteCalculator

A desktop app for drawing graphs and watching graph algorithms run on them step by step. Written in Java 21 with JavaFX.

<!-- Add a screenshot or GIF at docs/screenshot.png, then uncomment the line below:
![DiscreteCalculator running an algorithm on a graph](docs/screenshot.png)
-->

## Features

**Graph editor**

- Draw directed or undirected, weighted or unweighted graphs with the mouse
- Type vertices and edges in the Quick Input panel
- Generate cycles, complete graphs, complete bipartite graphs and random trees, or convert an undirected graph to its line graph
- Arrange vertices with a force-directed layout, run once or continuously while you edit
- Undo and redo, zoom and pan, custom colours, light and dark themes

**Algorithms**

| Category | Algorithms | Graph requirements |
| --- | --- | --- |
| Traversal | BFS, DFS | none |
| Shortest paths | Dijkstra | no negative weights |
| Shortest paths | Bellman-Ford (detects negative cycles) | none |
| Vertex and edge colouring | Greedy, backtracking | none |
| Strongly connected components | Tarjan, Kosaraju | directed |
| Ordering | Topological sort | directed, acyclic |

Edges without a weight count as weight 1. Animations can be played forwards or backwards, paused, stepped through one frame at a time, and sped up or slowed down.

## Getting started

You need JDK 21 and Maven.

```bash
git clone https://github.com/mmontana47/DiscreteCalculator.git
cd DiscreteCalculator
mvn clean javafx:run
```

To try it out:

1. Open the **Build** tab and create a graph, for example a random tree.
2. Open **Algorithms → Traversals → Run BFS**.
3. Click a starting vertex and use the playback controls.

### Quick Input

Press `Ctrl+I`, type one item per line and press `Enter`:

```text
1
1 2
2 3 2.5
```

This adds vertex `1`, the edge `1–2`, and the edge `2–3` with weight 2.5. Missing vertices are created automatically.

### Keyboard shortcuts

On macOS, use `Cmd` instead of `Ctrl`.

| Key | Action |
| --- | --- |
| `V` / `E` | Add vertex / add edge |
| `M` / `D` / `P` | Move / delete / paint |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+I` | Show or hide the side panel |
| `Ctrl+=` / `Ctrl+-` | Zoom in / zoom out |
| `Esc` | Close the side panel, or reset the view and stop the animation |

## File formats

| Format | Open | Save | Contents |
| --- | --- | --- | --- |
| JSON | yes | yes | Vertices, edges, weights, directions and vertex positions |
| TXT | yes | yes | Edge list with directions and optional weights |
| TikZ (`.tex`) | no | yes | Drawing for LaTeX, with colours, weights and edge directions |

The first line of a TXT file is `n m directed`: the number of vertices, the number of edges, and `1` for a directed graph or `0` otherwise. Each following line is one edge, `u v` or `u v weight`, with vertices numbered from 1. For example:

```text
3 2 1
1 2 2.5
2 3 1.0
```

TXT does not keep vertex names or positions. Use JSON if you need them.

## Project structure

The code follows the Model-View-Controller pattern. Packages are under `src/main/java/pl/edu/uj/discretecalculator`:

| Package | Contents |
| --- | --- |
| `model` | Graph, vertex and edge classes |
| `algorithm` | Algorithms and the results used to build their animations |
| `view` | Drawing, animation, layout, themes and undoable commands |
| `controller` | Main window and canvas logic |
| `io` | File import and export |

Sizes, colours, animation speed and layout parameters are set in `src/main/resources/app-config.json`.

## Authors

Michał Malik, Patryk Rosół and Michał Szargan. Built for the object-oriented programming course at the Jagiellonian University in Kraków, 2026.
