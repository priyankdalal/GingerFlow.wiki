# GingerFlow

GingerFlow is a desktop visual workflow engine for building, executing, packaging, and reusing data workflows.

Build a workflow by connecting typed nodes on a canvas, inspect every execution, turn proven sections into reusable custom nodes, and run workflows from the desktop or a headless worker.

## Explore the wiki

- [Getting Started](Getting-Started)
- [Workflow Guide](Workflow-Guide)
- [Python Plugins](Plugins)
- [Development](Development)
- [Troubleshooting](Troubleshooting)
- [Responsible Use](Responsible-Use)

## What GingerFlow provides

- Visual Qt 6 node editor with pan, zoom, minimap, notes, regions, and undo/redo.
- Validated directed acyclic graph (DAG) execution with conditional routing, repeats, retries, and cancellation.
- Built-in nodes for logic, arithmetic, strings, data, files, streaming, archives, databases, networking, images, email, and utilities.
- Custom-node clubbing for packaging connected subflows as reusable nodes.
- Bounded-memory file and CSV streaming pipelines.
- ZIP-packaged Python plugins that can be installed without rebuilding the application.
- A standalone worker for headless runs, scripts, CI jobs, and service-style workflows.
- Execution timeline, output previews, process statistics, tracing, and crash logging.

## Important links

- [Project README](../README.md)
- [Plugin development reference](../docs/plugin_development.md)
- [Development guide](../development.md)
- [HTML application documentation](../docs/documentation/welcome.html)
