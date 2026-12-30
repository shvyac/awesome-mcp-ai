# Awesome MCP AI

AI エージェント向けの Model Context Protocol (MCP) リポジトリのキュレーションリストです。

[English README](README.md)

**掲載基準**

- ★ 100 以上のスター
- 直近 3 か月以内に push があること(2026-09-25 以降の push)
- MCP に実際に関連していること(サーバー、クライアント、SDK、ゲートウェイ、MCP ネイティブなツール)
- 例外(新しい分野やニッチな分野。スター基準を下げるが、3 か月以内の push は必須):
  - [ArtCraft エコシステム](docs/ja/images-video-audio.md#artcraft-エコシステム例外-100-未満): スター数不問
  - [CAE・工学シミュレーション](docs/ja/cae-engineering-simulation.md): ★ 10 以上
  - [計測・計測機器](docs/ja/measurement-instruments.md): ★ 1 以上
  - [コンプライアンス・GRC・ISMS](docs/ja/security.md#コンプライアンスgrcisms): ★ 10 以上
  - [Entra ID・ID管理・エンドポイント](docs/ja/security.md#entra-idid管理エンドポイント): ★ 10 以上

スナップショット日: 2026-10-31、最終更新: 2026-12-25(GitHub API のデータによる)。
注: 「push」はいずれかのブランチへの最新の push を指し、最新コミットのほぼ代用になります。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [SDK・フレームワーク・学習](docs/ja/sdks-frameworks-learning.md)
- [Awesome リスト・ディレクトリ](docs/ja/awesome-lists-directories.md)
- [コーディング・開発者ツール](docs/ja/coding-developer-tools.md)
- [ブラウザ・Web・スクレイピング](docs/ja/browser-web-scraping.md)
- [画像・動画・音声の操作](docs/ja/images-video-audio.md)
  - [画像・デザイン](docs/ja/images-video-audio.md#画像デザイン)
  - [動画](docs/ja/images-video-audio.md#動画)
  - [音声・サウンド](docs/ja/images-video-audio.md#音声サウンド)
  - [オールインワン・クリエイティブスタジオ](docs/ja/images-video-audio.md#オールインワンクリエイティブスタジオ)
  - [ArtCraft エコシステム(例外: ★100 未満)](docs/ja/images-video-audio.md#artcraft-エコシステム例外-100-未満)
- [3D・CAD・ゲームエンジン・シミュレーション](docs/ja/3d-cad-game-engines-simulation.md)
  - [3D・Blender](docs/ja/3d-cad-game-engines-simulation.md#3dblender)
  - [CAD・3D プリント](docs/ja/3d-cad-game-engines-simulation.md#cad3d-プリント)
  - [ゲームエンジン](docs/ja/3d-cad-game-engines-simulation.md#ゲームエンジン)
- [CAE・工学シミュレーション](docs/ja/cae-engineering-simulation.md)
- [計測・計測機器](docs/ja/measurement-instruments.md)
  - [計測機器制御・試験装置](docs/ja/measurement-instruments.md#計測機器制御試験装置)
  - [ロジックアナライザ・組込みデバッグ](docs/ja/measurement-instruments.md#ロジックアナライザ組込みデバッグ)
  - [LabVIEW](docs/ja/measurement-instruments.md#labview)
  - [データ収集・センサ・産業用プロトコル](docs/ja/measurement-instruments.md#データ収集センサ産業用プロトコル)
- [ノート・ナレッジベース](docs/ja/note-taking-knowledge-bases.md)
  - [Obsidian・Markdown Vault](docs/ja/note-taking-knowledge-bases.md#obsidianmarkdown-vault)
  - [Notion](docs/ja/note-taking-knowledge-bases.md#notion)
  - [Zotero・Logseq・Joplin・Apple Notes](docs/ja/note-taking-knowledge-bases.md#zoterologseqjoplinapple-notes)
- [Microsoft 365](docs/ja/microsoft-365.md)
  - [Graph・管理](docs/ja/microsoft-365.md#graph管理)
  - [Teams・Outlook・カレンダー](docs/ja/microsoft-365.md#teamsoutlookカレンダー)
  - [Excel・Office 文書](docs/ja/microsoft-365.md#exceloffice-文書)
  - [OneDrive・SharePoint・Dataverse](docs/ja/microsoft-365.md#onedrivesharepointdataverse)
- [セキュリティ](docs/ja/security.md)
  - [SOC・SIEM・脅威インテリジェンス](docs/ja/security.md#socsiem脅威インテリジェンス)
  - [OSINT](docs/ja/security.md#osint)
  - [攻撃的セキュリティ・脆弱性スキャン](docs/ja/security.md#攻撃的セキュリティ脆弱性スキャン)
  - [リバースエンジニアリング・マルウェア解析](docs/ja/security.md#リバースエンジニアリングマルウェア解析)
  - [MCP・エージェントセキュリティ](docs/ja/security.md#mcpエージェントセキュリティ)
  - [コンプライアンス・GRC・ISMS](docs/ja/security.md#コンプライアンスgrcisms)
  - [Entra ID・ID管理・エンドポイント](docs/ja/security.md#entra-idid管理エンドポイント)
- [ノーコードデータベース・データベース管理](docs/ja/no-code-databases.md)
  - [ノーコードデータベース(NocoDB 型)](docs/ja/no-code-databases.md#ノーコードデータベースnocodb-型)
  - [SQL クライアント・スキーマ・API ジェネレータ](docs/ja/no-code-databases.md#sql-クライアントスキーマapi-ジェネレータ)
  - [データベース別 MCP サーバー](docs/ja/no-code-databases.md#データベース別-mcp-サーバー)
  - [監視・DBA・ガバナンス](docs/ja/no-code-databases.md#監視dbaガバナンス)
- [データベース・検索・RAG](docs/ja/database-search-rag.md)
- [メモリ・コンテキスト](docs/ja/memory-context.md)
- [エージェント基盤・ゲートウェイ・クライアント](docs/ja/agent-platforms.md)
- [クラウド・DevOps](docs/ja/cloud-devops.md)
- [生産性・ナレッジ](docs/ja/productivity-knowledge.md)
- [分野別アプリ](docs/ja/domain-apps.md)
- [貢献方法](#貢献方法)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## 貢献方法
掲載する場合は上記の掲載基準を満たすリポジトリのみとし、スター数も併記してください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
