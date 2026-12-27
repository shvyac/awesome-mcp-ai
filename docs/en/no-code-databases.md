# No-code Databases & Database Management

[← Back to README](../../README.md)

Tools for managing SQL data without hand-writing SQL, plus per-database MCP servers and DBA tooling.

## No-code Databases (NocoDB-style)

Self-hostable Airtable alternatives that sit on top of SQL databases. For the five platforms marked "built-in MCP", MCP code was confirmed by searching each repository's source (not by reading documentation), so check the project docs for setup.

- [nocodb/nocodb](https://github.com/nocodb/nocodb) ![](https://shvyac.github.io/b/nocodb/nocodb.svg) - Self-hostable Airtable alternative over PostgreSQL/SQLite; built-in MCP (MCP service and tokens in source).
- [directus/directus](https://github.com/directus/directus) ![](https://shvyac.github.io/b/directus/directus.svg) - Turn a SQL database (Postgres, MySQL, SQLite, MSSQL) into a headless CMS and admin app; built-in MCP (OAuth service in source).
- [teableio/teable](https://github.com/teableio/teable) ![](https://shvyac.github.io/b/teableio/teable.svg) - AI spreadsheet on PostgreSQL; MCP-related OAuth components in source.
- [gristlabs/grist-core](https://github.com/gristlabs/grist-core) ![](https://shvyac.github.io/b/gristlabs/grist-core.svg) - Relational spreadsheet-database; MCP connect banner in the client.
- [baserow/baserow](https://github.com/baserow/baserow) ![](https://shvyac.github.io/b/baserow/baserow.svg) - No-code database and app builder on PostgreSQL; built-in MCP (MCP backend modules in source; official config repo [baserow/baserow-mcp](https://github.com/baserow/baserow-mcp) ![](https://shvyac.github.io/b/baserow/baserow-mcp.svg)).
- [supabase/mcp](https://github.com/supabase/mcp) ![](https://shvyac.github.io/b/supabase/mcp.svg) - Official Supabase MCP server (Postgres, auth, storage).
- [julien040/anyquery](https://github.com/julien040/anyquery) ![](https://shvyac.github.io/b/julien040/anyquery.svg) - One SQL interface for 60+ tools (Notion, Airtable, GitHub) exposed through MCP.
- [domdomegg/airtable-mcp-server](https://github.com/domdomegg/airtable-mcp-server) ![](https://shvyac.github.io/b/domdomegg/airtable-mcp-server.svg) - Airtable MCP server.
- [saltmd/salt.md](https://github.com/saltmd/salt.md) ![](https://shvyac.github.io/b/saltmd/salt.md.svg) - Docs, databases and realtime collaboration with an MCP server in one Go binary and one SQLite file.

## SQL Clients, Schema & API Generators

- [TabularisDB/tabularis](https://github.com/TabularisDB/tabularis) ![](https://shvyac.github.io/b/TabularisDB/tabularis.svg) - Desktop SQL workspace with built-in MCP server, SQL notebooks and visual EXPLAIN.
- [bytebase/dbhub](https://github.com/bytebase/dbhub) ![](https://shvyac.github.io/b/bytebase/dbhub.svg) - Token-conscious database MCP server for Postgres, MySQL, SQL Server, Oracle, MariaDB and SQLite.
- [dineug/erd-editor](https://github.com/dineug/erd-editor) ![](https://shvyac.github.io/b/dineug/erd-editor.svg) - ERD editor that agents can edit live over MCP.
- [pgplex/pgconsole](https://github.com/pgplex/pgconsole) ![](https://shvyac.github.io/b/pgplex/pgconsole.svg) - Minimal Postgres editor for speed, collaboration and AI (MCP server).
- [faucetdb/faucet](https://github.com/faucetdb/faucet) ![](https://shvyac.github.io/b/faucetdb/faucet.svg) - Turn any SQL database into a governed REST API with RBAC and MCP support.

## Per-database MCP Servers

- [timescale/pg-aiguide](https://github.com/timescale/pg-aiguide) ![](https://shvyac.github.io/b/timescale/pg-aiguide.svg) - MCP server and Claude plugin for Postgres skills and documentation.
- [designcomputer/mysql_mcp_server](https://github.com/designcomputer/mysql_mcp_server) ![](https://shvyac.github.io/b/designcomputer/mysql_mcp_server.svg) - Secure MCP server for MySQL.
- [mongodb-js/mongodb-mcp-server](https://github.com/mongodb-js/mongodb-mcp-server) ![](https://shvyac.github.io/b/mongodb-js/mongodb-mcp-server.svg) - Official MCP server for MongoDB and MongoDB Atlas.
- [redis/mcp-redis](https://github.com/redis/mcp-redis) ![](https://shvyac.github.io/b/redis/mcp-redis.svg) - Official Redis MCP server.
- [timescale/tiger-cli](https://github.com/timescale/tiger-cli) ![](https://shvyac.github.io/b/timescale/tiger-cli.svg) - Tiger Cloud CLI with an MCP server for production-level Postgres code.

## Monitoring, DBA & Governance

- [BetterDB-inc/monitor](https://github.com/BetterDB-inc/monitor) ![](https://shvyac.github.io/b/BetterDB-inc/monitor.svg) - Real-time monitoring, slowlog analysis and audit trails for Valkey and Redis.
- [erikdarlingdata/PerformanceMonitor](https://github.com/erikdarlingdata/PerformanceMonitor) ![](https://shvyac.github.io/b/erikdarlingdata/PerformanceMonitor.svg) - SQL Server and Postgres performance monitoring with an MCP server for AI analysis.
- [ashishsinha1602/schemagate](https://github.com/ashishsinha1602/schemagate) ![](https://shvyac.github.io/b/ashishsinha1602/schemagate.svg) - Text-to-SQL access control: gives the LLM only the tables the caller may read (row-level-security aware).
- [call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) ![](https://shvyac.github.io/b/call518/MCP-PostgreSQL-Ops.svg) - 30+ PostgreSQL DBA tools: performance, bloat, locks, autovacuum.
- [postgres-ai/postgresai](https://github.com/postgres-ai/postgresai) ![](https://shvyac.github.io/b/postgres-ai/postgresai.svg) - Postgres observability for humans and AI agents.
- [benseverndev-oss/goldenmatch](https://github.com/benseverndev-oss/goldenmatch) ![](https://shvyac.github.io/b/benseverndev-oss/goldenmatch.svg) - Entity resolution and master data management with 97 MCP tools (Postgres, DuckDB).
