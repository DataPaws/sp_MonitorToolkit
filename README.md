# sp_MonitorToolkit

A collection of free SQL Server monitoring stored procedures from [DataPaws](https://datapawsconsulting.com).

Each procedure has its own folder containing the script and its documentation.

## Procedures

| Procedure | What it does | Version | Requirements |
|---|---|---|---|
| [sp_MonitorPermissionErrors](sp_MonitorPermissionErrors/) | Monitors and alerts on permission errors and login failures using Extended Events | v1.0.0 | SQL Server 2016+, Database Mail |
| [sp_MonitorServiceBroker](sp_MonitorServiceBroker/) | Alerts when Service Broker is disabled and can optionally re-enable it | v1.0.2 | SQL Server 2017+ |
| [sp_MonitorTableTriggers](sp_MonitorTableTriggers/) | Alerts when table triggers are disabled, missing, or cannot be checked | v1.1.0 | SQL Server 2017+, Database Mail |

## In development

These are placeholders and are not ready to install.

| Procedure | Planned purpose |
|---|---|
| [sp_MonitorAvailabilityGroup](sp_MonitorAvailabilityGroup/) | Availability Group monitoring |
| [sp_MonitorDiskSpace](sp_MonitorDiskSpace/) | Disk space monitoring |
| [sp_MonitorQueryStore](sp_MonitorQueryStore/) | Query Store monitoring and settings recommendations |
| [sp_MonitorSysadmin](sp_MonitorSysadmin/) | Changes to sysadmin role membership |
| [sp_MonitorTempDB](sp_MonitorTempDB/) | TempDB sizing and usage |

## Installation

Open the procedure's `.sql` file and run it in the database where you keep your DBA tools. Some scripts begin with `USE [DBAdmin]`; change it if your database has a different name. See each folder's README for parameters and examples.

## License

[MIT](LICENSE)
