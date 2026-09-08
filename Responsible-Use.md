# Responsible Use

GingerFlow can read, transform, move, delete, upload, download, execute, and transmit data depending on the workflow and plugins used.

Before running a workflow:

- Review every node, connection, path, URL, credential, command, repeat setting, and listener.
- Test with representative non-production data and keep backups.
- Use least-privilege credentials and protect secrets outside workflow files and logs.
- Install only trusted plugins and review their dependencies and permissions.
- Plan cancellation, recovery, monitoring, and resource limits for long-running workflows.
- Confirm privacy, retention, licensing, security, export-control, and compliance requirements.

The core application does not currently send workflow data, file contents, credentials, execution payloads, plugin data, or telemetry to the GingerFlow developer. Workflows and plugins may still communicate with APIs, databases, FTP servers, email services, cloud services, or other external systems that the workflow owner configures.

Review [`docs/license_compliance_checklist.md`](https://github.com/priyankdalal/GingerFlow/blob/main/docs/license_compliance_checklist.md) before distributing builds or adding dependencies.
