# Python Plugins

Python plugins extend GingerFlow without modifying or recompiling the core application. A plugin is a ZIP archive containing a root-level `plugin.json` manifest and Python implementations.

## Install a plugin

1. Open **View -> Plugin Manager**.
2. Choose **Install Plugin from ZIP...**.
3. Select the plugin archive.
4. Review the manifest and dependency installation result.
5. Find the new nodes in the Toolbox.

Installed plugins can be hot-loaded. Nodes already registered in the current process remain available until restart after an uninstall.

## ZIP layout

```text
my_plugin.zip
├── plugin.json
├── icons.json             # optional
├── nodes/
│   └── transform.py
└── requirements.txt       # optional
```

`plugin.json` must be at the archive root. Package the contents of the plugin directory, not the directory itself:

```powershell
Compress-Archive -Path my_plugin\* -DestinationPath my_plugin.zip
```

## Minimal manifest

```json
{
  "name": "example_plugin",
  "version": "1.0.0",
  "author": "Your Name",
  "description": "Example GingerFlow nodes",
  "nodes": [
    {
      "type": "example_plugin.upper",
      "display_name": "Uppercase",
      "category": "Example",
      "entry": "nodes/transform.py",
      "function": "run",
      "inputs": [
        { "name": "text", "type": "string", "required": true }
      ],
      "outputs": [
        { "name": "result", "type": "string" }
      ]
    }
  ]
}
```

The node type must be globally unique. See [`docs/plugin_development.md`](../docs/plugin_development.md) for the complete manifest, configuration, callback, streaming, cleanup, and runtime contracts.

## Runtime guidance

- Python nodes execute through a workflow-scoped worker session.
- A node timeout of `0` is appropriate only for intentionally long-running listeners.
- Use cancellation and cleanup hooks for sockets, files, databases, and subprocesses.
- Keep node inputs and outputs JSON-compatible and bounded where possible.
- Review `requirements.txt` before installation; dependencies execute in the configured Python environment.

## Trust and security

Plugins are executable code. Install only packages from trusted sources, review their Python code and dependencies, and check network calls, subprocesses, credentials, and file access before use.
