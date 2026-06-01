# Agent Society Map

A zero-build-dependency browser-based visualization dashboard for observing
multi-agent societies in real time.

Open index.html in any modern browser and watch autonomous agents interact,
communicate, consume energy, form relationships, and self-organize.
No server, no build step, no dependencies required.

## Features

- **Live canvas visualization** — agents move, cluster, and form visible
  relationships in a force-directed layout
- **No build step** — a single index.html that works from file:// or any
  static server
- **Built-in demo data** — open the page and it immediately shows 100 agents
  with realistic simulated behavior
- **Real-time updates** — supports SSE event streams, HTTP polling, and
  JSON snapshot injection
- **Agent detail panel** — click any agent to see energy, status, task,
  memory, recent tool calls, and relationship map
- **Relationship edges** — visual links between connected agents
- **Group coloring** — agents are color-coded by functional groups
- **Timeline scrubber** — step through saved snapshots

## Quick Start

1. Open index.html in any modern browser (Chrome, Firefox, Safari, Edge).
2. Click any agent circle to see their detailed state.
3. Use the timeline scrubber at the bottom.
4. Toggle auto-focus to follow active agents.

No install, no server, no dependencies.

## Loading Your Own Data

### From a JSON file (static mode)

  python3 -m http.server 8080
  # Then open: http://localhost:8080/?data=data/society-current.json

The JSON needs a snapshots array with agents, relations, and worldState.

### From a live API

  ?data=/api/society/snapshot&events=/api/society/events

### Via JavaScript injection

  <script>window.SOCIETY_DATA_ENDPOINTS = ['/api/society/snapshot'];</script>

## Project Structure

```
agent-society-map/
  index.html           # Application shell
  app.js               # Canvas rendering and UI logic (3536 lines)
  styles.css           # All styles (1337 lines)
  society-current.json # Built-in example snapshot
  README.md            # This file
  LICENSE              # MIT
```

## Use Cases

- Multi-agent system research
- Coordination experiment visualization
- Education and demonstration
- Game AI debugging

## Requirements

A modern web browser with Canvas and ES6 support.

No build tools, no package managers, no backend.

## License

MIT
