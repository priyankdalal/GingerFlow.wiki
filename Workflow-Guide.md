# Workflow Guide

## Core concepts

- **Node**: a focused operation with declared inputs, outputs, configuration, and metadata.
- **Wire**: a typed connection from an output port to an input port.
- **Workflow**: a saved graph containing nodes, connections, configuration, variables, viewport state, notes, and custom-node definitions.
- **Executor**: the runtime that validates the graph and evaluates nodes in dependency order.

Workflows are directed graphs. A cycle is invalid unless it is represented by a node's explicit repeat behavior.

## Execution behavior

Before a run, GingerFlow validates the graph and computes a topological order. During execution it:

1. Propagates values through active connections.
2. Executes enabled nodes whose required inputs are available.
3. Marks affected downstream nodes stale for reevaluation.
4. Applies control signals and retry policy.
5. Publishes node and workflow status to the desktop and worker.

Important control signals include:

| Signal | Purpose |
| --- | --- |
| `__active_outputs__` | Selects which output ports are active. |
| `__stop_branch__` | Blocks the node's outgoing branch. |
| `__repeat_node__` | Schedules the node for another iteration. |
| `__enabled__` | Skips a node and blocks its outputs when false. |

Use the per-node **Max Iterations** setting to protect repeat workflows. A value of `0` means unlimited iterations where supported.

## Conditional routing

The `logic.if` node exposes:

| Output | Behavior |
| --- | --- |
| `true` | Active only when the condition is true. |
| `false` | Active only when the condition is false. |
| `out` | Always active and carries the boolean result. |

Connect branch-specific work to `true` or `false`. Connect consumers that need the result value to `out`.

## Streaming large files

Use bounded streaming nodes instead of passing an entire large file through one value:

```text
CSV Stream Read -> Stream Filter -> Stream Transform -> CSV Stream Write
```

The Stream category includes binary and CSV readers/writers plus transform, filter, and aggregate nodes. Streaming bounds the reader's memory use, but downstream nodes and plugins can still create large values.

## Reusable custom nodes

1. Select two or more connected nodes.
2. Choose **Club Selected Nodes...**.
3. Review the detected boundary inputs and outputs.
4. Name the custom node and confirm.

Custom definitions are embedded in `.fg` files under `custom_nodes`. Use **Unclub Node** to restore the inner graph. Unclub active instances before deleting a custom definition.

## Persistence

`.fg` files store node IDs and types, positions, connections, input defaults, configuration, variables, viewport state, notes, and custom-node definitions. Do not store credentials or sensitive payloads in workflow files.
