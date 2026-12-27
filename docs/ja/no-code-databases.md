# ノーコードデータベース・データベース管理

[← README に戻る](../../README.ja.md)
SQL を手書きせずに SQL データを管理するツールと、データベース別の MCP サーバー、DBA ツール。

## ノーコードデータベース(NocoDB 型)
SQL データベースの上で動くセルフホスト可能な Airtable 代替。「MCP 内蔵」と記したプラットフォームについては、ドキュメントではなく各リポジトリのソースを検索して MCP コードを確認しました。セットアップは各プロジェクトのドキュメントを確認してください。

- [nocodb/nocodb](https://github.com/nocodb/nocodb) ![](https://shvyac.github.io/b/nocodb/nocodb.svg) - PostgreSQL/SQLite 上のセルフホスト可能な Airtable 代替。MCP 内蔵(ソース内に MCP サービスとトークンあり)。
- [directus/directus](https://github.com/directus/directus) ![](https://shvyac.github.io/b/directus/directus.svg) - SQL データベース(Postgres、MySQL、SQLite、MSSQL)をヘッドレス CMS と管理アプリに変換。MCP 内蔵(ソース内に OAuth サービスあり)。
- [teableio/teable](https://github.com/teableio/teable) ![](https://shvyac.github.io/b/teableio/teable.svg) - PostgreSQL 上の AI スプレッドシート。ソース内に MCP 関連の OAuth コンポーネントあり。
- [gristlabs/grist-core](https://github.com/gristlabs/grist-core) ![](https://shvyac.github.io/b/gristlabs/grist-core.svg) - リレーショナルなスプレッドシート型データベース。クライアントに MCP 接続バナーあり。
- [baserow/baserow](https://github.com/baserow/baserow) ![](https://shvyac.github.io/b/baserow/baserow.svg) - PostgreSQL 上のノーコードデータベース/アプリビルダー。MCP 内蔵(ソース内に MCP バックエンドモジュールあり。公式設定リポジトリ [baserow/baserow-mcp](https://github.com/baserow/baserow-mcp) ![](https://shvyac.github.io/b/baserow/baserow-mcp.svg))。
- [supabase/mcp](https://github.com/supabase/mcp) ![](https://shvyac.github.io/b/supabase/mcp.svg) - Supabase 公式 MCP サーバー(Postgres、認証、ストレージ)。
- [julien040/anyquery](https://github.com/julien040/anyquery) ![](https://shvyac.github.io/b/julien040/anyquery.svg) - 60 以上のツール(Notion、Airtable、GitHub)を MCP で公開する単一の SQL インターフェース。
- [domdomegg/airtable-mcp-server](https://github.com/domdomegg/airtable-mcp-server) ![](https://shvyac.github.io/b/domdomegg/airtable-mcp-server.svg) - Airtable MCP サーバー。
- [saltmd/salt.md](https://github.com/saltmd/salt.md) ![](https://shvyac.github.io/b/saltmd/salt.md.svg) - ドキュメント、データベース、リアルタイム共同編集と MCP サーバーを、単一の Go バイナリと SQLite ファイル 1 つに集約。

## SQL クライアント・スキーマ・API ジェネレータ

- [TabularisDB/tabularis](https://github.com/TabularisDB/tabularis) ![](https://shvyac.github.io/b/TabularisDB/tabularis.svg) - MCP サーバー、SQL ノートブック、ビジュアル EXPLAIN を内蔵したデスクトップ SQL ワークスペース。
- [bytebase/dbhub](https://github.com/bytebase/dbhub) ![](https://shvyac.github.io/b/bytebase/dbhub.svg) - Postgres・MySQL・SQL Server・Oracle・MariaDB・SQLite 向けの、トークン消費に配慮したデータベース MCP サーバー。
- [dineug/erd-editor](https://github.com/dineug/erd-editor) ![](https://shvyac.github.io/b/dineug/erd-editor.svg) - エージェントが MCP 経由でライブ編集できる ERD エディタ。
- [pgplex/pgconsole](https://github.com/pgplex/pgconsole) ![](https://shvyac.github.io/b/pgplex/pgconsole.svg) - 速度・コラボレーション・AI(MCP サーバー)に対応したミニマルな Postgres エディタ。
- [faucetdb/faucet](https://github.com/faucetdb/faucet) ![](https://shvyac.github.io/b/faucetdb/faucet.svg) - 任意の SQL データベースを、RBAC と MCP 対応のガバナンスされた REST API に変換。

## データベース別 MCP サーバー

- [timescale/pg-aiguide](https://github.com/timescale/pg-aiguide) ![](https://shvyac.github.io/b/timescale/pg-aiguide.svg) - Postgres のスキルとドキュメントを提供する MCP サーバー兼 Claude プラグイン。
- [designcomputer/mysql_mcp_server](https://github.com/designcomputer/mysql_mcp_server) ![](https://shvyac.github.io/b/designcomputer/mysql_mcp_server.svg) - MySQL 用のセキュアな MCP サーバー。
- [mongodb-js/mongodb-mcp-server](https://github.com/mongodb-js/mongodb-mcp-server) ![](https://shvyac.github.io/b/mongodb-js/mongodb-mcp-server.svg) - MongoDB と MongoDB Atlas の公式 MCP サーバー。
- [redis/mcp-redis](https://github.com/redis/mcp-redis) ![](https://shvyac.github.io/b/redis/mcp-redis.svg) - Redis 公式 MCP サーバー。
- [timescale/tiger-cli](https://github.com/timescale/tiger-cli) ![](https://shvyac.github.io/b/timescale/tiger-cli.svg) - 本番レベルの Postgres コード向け MCP サーバーを備えた Tiger Cloud CLI。

## 監視・DBA・ガバナンス

- [BetterDB-inc/monitor](https://github.com/BetterDB-inc/monitor) ![](https://shvyac.github.io/b/BetterDB-inc/monitor.svg) - Valkey と Redis のリアルタイム監視、スローログ分析、監査証跡。
- [erikdarlingdata/PerformanceMonitor](https://github.com/erikdarlingdata/PerformanceMonitor) ![](https://shvyac.github.io/b/erikdarlingdata/PerformanceMonitor.svg) - AI 分析用 MCP サーバーを備えた SQL Server/Postgres のパフォーマンス監視。
- [ashishsinha1602/schemagate](https://github.com/ashishsinha1602/schemagate) ![](https://shvyac.github.io/b/ashishsinha1602/schemagate.svg) - Text-to-SQL のアクセス制御: 呼び出し元が読めるテーブルだけを LLM に渡す(行レベルセキュリティ対応)。
- [call518/MCP-PostgreSQL-Ops](https://github.com/call518/MCP-PostgreSQL-Ops) ![](https://shvyac.github.io/b/call518/MCP-PostgreSQL-Ops.svg) - 30 以上の PostgreSQL DBA ツール: パフォーマンス、ブロート、ロック、autovacuum。
- [postgres-ai/postgresai](https://github.com/postgres-ai/postgresai) ![](https://shvyac.github.io/b/postgres-ai/postgresai.svg) - 人間と AI エージェントのための Postgres オブザーバビリティ。
- [benseverndev-oss/goldenmatch](https://github.com/benseverndev-oss/goldenmatch) ![](https://shvyac.github.io/b/benseverndev-oss/goldenmatch.svg) - 97 の MCP ツールを持つエンティティ解決/マスターデータ管理(Postgres、DuckDB)。
