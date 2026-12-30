# SQLHealthMonitor

A local-only, read-only ASP.NET Core Web API (.NET 10) and static dashboard for monitoring SQL Server database states and allocated file sizes using ADO.NET (`Microsoft.Data.SqlClient`).

![SQL Server Health Monitor Dashboard](dashboard-preview.png)

## Features
- **Connection Check:** `/api/health/connection` verifies SQL Server instance availability.
- **Metadata Overview:** `/api/health/databases` queries `sys.databases` and `sys.master_files` to return database names, online statuses, and allocated size in MB.
- **Lightweight UI:** Static HTML/CSS/JS dashboard served from `wwwroot` with zero external frontend dependencies.

## Local Setup & Permissions
- **Security Notice:** This prototype is strictly for **local development** and includes no authentication. Do not deploy publicly.
- **SQL Permissions:** Connects to `master` using Windows Authentication (`Integrated Security=True`). The local Windows login requires `VIEW ANY DATABASE` (or ownership/`db_datareader` access on specific databases) to read metadata from `sys.databases` and `sys.master_files`.
- **Configuration:** Update `ConnectionStrings:SqlServer` in `appsettings.json` with your local SQL Server instance name (e.g., `localhost` or `.\SQLEXPRESS`).
