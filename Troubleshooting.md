# Troubleshooting

## A plugin is rejected

Check that:

- `plugin.json` is at the ZIP root.
- The manifest is valid UTF-8 JSON.
- Every `entry` path is relative to the plugin root.
- Node type IDs are unique and match the manifest's plugin name.
- Required inputs, outputs, and function names are present.

Install the plugin again after correcting the archive.

## A workflow does not run

Check the output console and timeline for the first failed node. Then verify:

- The graph has no cycle.
- Required inputs are connected or have valid defaults.
- Port types are compatible.
- Conditional branches are connected to the intended output.
- Repeat limits and retry settings are appropriate.
- External paths, URLs, credentials, and database drivers are available.

## A workflow becomes unresponsive

Use bounded streaming nodes for large files and add a `Delay` node of at least 500 ms in fast loops. Stop or cancel long-running listeners and inspect plugin cleanup behavior.

## Worker failures

Run the worker directly with the workflow path to isolate desktop UI issues:

```powershell
gingerflow_worker.exe path\to\workflow.fg
```

Review the worker output and generated crash logs. Python plugin failures are isolated from the desktop process, but the workflow may still fail if a plugin's required runtime or dependency is missing.
