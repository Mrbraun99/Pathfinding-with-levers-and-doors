# Pathfinding with Levers and Doors <sup>[Live Demo](https://mrbraun99.github.io/Pathfinding-with-levers-and-doors/)</sup>

Grid-based shortest-path solver where doors are controlled by levers wired through combinational logic gates (AND, OR, NOT). You can build maps in the interactive level editor, wire circuits with automatic gate orientation, and step through the computed solution.

<img src="assets/gif/main.gif" alt="Pathfinding with levers and doors demo" width="480" />

<table>
  <tr><td><strong>Domain</strong></td><td>Pathfinding, Combinational Logic</td></tr>
  <tr><td><strong>Algorithm</strong></td><td>Dijkstra's Algorithm, Topological Sort, BFS Cycle Detection</td></tr>
  <tr><td><strong>Data Structures</strong></td><td>Binary Min-Heap, Waypoint Graph, Directed Acyclic Graph</td></tr>
  <tr><td><strong>Stack</strong></td><td>Vanilla JS, p5.js</td></tr>
</table>

### ⚙️ How It Works

1. **Waypoint Graph:** Precomputes shortest paths around static walls between the start, finish, doors, and levers, so those fixed distances between points of interest can be reused throughout the search without recalculating grid paths.
2. **Circuit Evaluation:** Topologically sorts the `AND`, `OR`, and `NOT` gates into a flat dependency order so the solver can quickly evaluate which doors are open for any lever combination.
3. **Dijkstra Search:** Each lever combination forms its own layer of the waypoint graph with a set of open doors. Using a binary min-heap, Dijkstra either walks along open paths inside the active layer or pulls a lever to switch into another layer until it reaches the goal.
