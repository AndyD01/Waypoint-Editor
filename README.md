# NOUZEN Waypoint Editor
A single file, browser-based tool for placing navigation waypoints and docking points on a ROS 2 occupancy grid map, chaining them into routes, and exporting a patrol mission as YAML.

Built for the NOUZEN intralogistics AMR (ROS 2 Jazzy). Loads the `map.yaml` + `map.pgm` pair produced by `slam_toolbox` / `nav2_map_server` and converts pixel positions to real world coordinates using the standard ROS map origin convention.

🔗 **Try the tool:** [Waypoint Editor](https://andyd01.github.io/Waypoint-Editor/)
---

## Features

- Loads standard ROS 2 maps (`map.yaml` + `map.pgm`, both `P5` binary and `P2` ascii PGM).
- Pixel to metric conversion using `resolution` and `origin` read directly from the YAML.
- Two waypoint types: `nav` (navigation goal) and `dock` (docking action).
- Per point orientation (`yaw`), set by dragging or with preset buttons.
- Rename any point, edit its coordinates numerically, and it moves on the map instantly.
- Multiple routes through the same points, each with its own colour.
- Drag and drop reordering of steps, route reversal, closed loop toggle, auto orientation along travel direction.
- Import `docks.yaml` to autocomplete `dock_id` from your dock plugin names.
- Save and reload the full layout as a `.nzlayout.json` working file.
- Export the mission as YAML, in two shapes (see Export formats).
- Undo / redo, metric grid, snapping, origin marker.
- Runs fully offline. No build step, no server, no dependencies.

---

## Running it

Open `index.html` in any modern browser. That is all. It works from a `file://` path, no server required.

If your browser blocks local file access for some reason, serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```

---

## Loading a map

Export a map from your robot the usual way:

```bash
ros2 run nav2_map_server map_saver_cli -f my_map
```

This produces `my_map.yaml` and `my_map.pgm`. In the app, either drag both files anywhere onto the window, or click **Încarcă harta** and select both together.

The app reads `resolution` and `origin` from the YAML. Pixel `(px, py)` is converted to world coordinates as:

```
x = origin_x + px * resolution
y = origin_y + (height - py) * resolution
```

The Y axis is flipped because image rows count downward while the map frame counts upward. Map rotation (`origin[2]`) is read and displayed but not applied, since `slam_toolbox` always writes `0` here. A warning appears if it is non zero.

### Verifying coordinates

Hover any point and read the `x, y` readout at the bottom left. Compare it with the same physical spot in RViz. The origin marker (red / green cross) should sit exactly on the map frame origin. If those line up, every exported coordinate is correct.

---

## Tools

| Tool | Shortcut | What it does |
|------|----------|--------------|
| Select / move | `V` | Select and drag points. Shift drags the view, Ctrl multi selects. |
| Pan | `H` | Move the view. |
| NAV point | `1` | Click the map to drop a navigation waypoint. |
| DOCK point | `2` | Click the map to drop a docking point. |
| Set orientation | `R` | Drag from a point in the heading direction. |
| Chain | `C` | Click points in order to build a route. |
| Lasso | `M` | Drag a box to select multiple points. |
| Delete | `X` | Click a point to remove it. |

Other keys: `Ctrl+Z` / `Ctrl+Shift+Z` undo and redo, `Ctrl+A` select all, `Delete` remove selected, `F` fit view, scroll to zoom, double click a point to open its inspector.

---

## How routes work

A route **is** the sequence. The line drawn between points is just the visual representation of their order, not a trajectory. The robot does not follow the drawn line; Nav2 plans its own path. The line only tells you "after A, go to B".

This is why you need at least one route before you can export: the points alone carry no ordering, and the exported `sequence` is exactly that ordering.

- The same point can appear in several routes, or more than once in one route.
- A point that is in no route is not exported.
- Reorder steps from the Routes panel by dragging them, or redraw with the Chain tool.

---

## Point properties

Click a point to open the inspector.

Navigation points carry `name`, `x`, `y`, `yaw`, and `wait`. Docking points carry `name`, `dock_id`, and `dwell_time`; their `x`, `y`, `yaw` are shown for placement on the map but the real docking pose comes from the AprilTag, so they are not exported for docks. The `dock_id` should match the name of the dock plugin on the robot.

---

## Export formats

The export dialog offers two shapes, switchable in place. In both, a route must exist before you can export, because the exported sequence is the ordering of the points. Building a route with the Chain tool automatically adds the intermediate connecting lines between consecutive points, and that same order is what gets written out.

### `sequence` (flat, single route)

One route, coordinates inline. This matches the original mission format and is read by `patrol_loop.py` without changes.

```yaml
patrol:
  max_loops: 0
  start_behavior: nearest
  default_retries: 1
  undock_method: action
  undock_distance: 0.40
  undock_speed: 0.10

  sequence:
    - {name: WAYPOINT_1, type: nav, x: 2.40, y: 1.10, yaw: 0.0000, wait: 1.0}
    - {name: HOME, type: dock, dock_id: Home, dwell_time: 10}
    - {name: WAYPOINT_2, type: nav, x:-1.80, y: 2.60, yaw: 1.5708, wait: 1.0}
    - {name: WAYPOINT_3, type: nav, x:-1.80, y:-2.30, yaw: 3.1416, wait: 1.0}
```

### Routes (multiple routes, named waypoints)

Waypoints are defined once under `waypoints`, and each route references them by name. This allows several routes through the same points, but requires a parser change on the robot side.

```yaml
patrol:
  max_loops: 0
  start_behavior: nearest
  default_retries: 1
  undock_method: action
  undock_distance: 0.40
  undock_speed: 0.10

  waypoints:
    WAYPOINT_1: {type: nav, x: 2.40, y: 1.10, yaw: 0.0000, wait: 1.0}
    HOME:       {type: dock, dock_id: Home, dwell_time: 10}
    WAYPOINT_2: {type: nav, x:-1.80, y: 2.60, yaw: 1.5708, wait: 1.0}

  routes:
    - name: perimeter
      loop: true
      sequence:
        - WAYPOINT_1
        - HOME
        - WAYPOINT_2
```

---

## Layout files

**Save layout** writes a `.nzlayout.json` containing everything: map reference, all points, all routes, and the patrol config. Reopen it later with **Deschide layout** to continue where you left off. This is the working file; the YAML is the deliverable for the robot.

---

## Importing dock definitions

**Import docks.yaml** reads the dock plugin names from your dock database file and offers them as autocomplete suggestions in the `dock_id` field. Positions of the docks live in that other file; this app only references them by name.

---

## License

Apache License 2.0.
