# 画像・動画・音声の操作

[← README に戻る](../../README.ja.md)
画像・動画・音声の生成、編集、解析、処理をエージェントに行わせる MCP サーバーとツール。

## 画像・デザイン

- [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract) ![](https://shvyac.github.io/b/Manavarya09/design-extract.svg) - Web サイトのデザインシステム(トークン、Figma 変数、Tailwind)を MCP サーバーで抽出。
- [glincker/thesvg](https://github.com/glincker/thesvg) ![](https://shvyac.github.io/b/glincker/thesvg.svg) - MCP で検索できるオープンな SVG ブランド/クラウドアイコンライブラリ。
- [jau123/MeiGen-AI-Design-MCP](https://github.com/jau123/MeiGen-AI-Design-MCP) ![](https://shvyac.github.io/b/jau123/MeiGen-AI-Design-MCP.svg) - 最新の AI モデルでインスピレーション探しと画像・動画の作成。
- [marvkr/better-design](https://github.com/marvkr/better-design) ![](https://shvyac.github.io/b/marvkr/better-design.svg) - デザインシステム MCP サーバーと shadcn/ui レジストリ。
- [shaongitbd/doory](https://github.com/shaongitbd/doory) ![](https://shvyac.github.io/b/shaongitbd/doory.svg) - オープンソースでセルフホスト可能な Canva 代替。リアルタイム共同編集と MCP サーバーを備える。

## 動画

- [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) ![](https://shvyac.github.io/b/kajisho5/ffmpeg-skill.svg) - カット・字幕・リフレーム・書き出し用のローカル FFmpeg ツール 42 個と MCP サーバー。
- [jordanrendric/claude-video-vision](https://github.com/jordanrendric/claude-video-vision) ![](https://shvyac.github.io/b/jordanrendric/claude-video-vision.svg) - Claude に動画を見せて理解させる(フレーム抽出と音声解析)。
- [xixihhhh/clipforge](https://github.com/xixihhhh/clipforge) ![](https://shvyac.github.io/b/xixihhhh/clipforge.svg) - EC 向けのオープンソース AI ショート動画ジェネレータ(MCP 対応)。

## 音声・サウンド

- [MiniMax-AI/MiniMax-MCP](https://github.com/MiniMax-AI/MiniMax-MCP) ![](https://shvyac.github.io/b/MiniMax-AI/MiniMax-MCP.svg) - MiniMax 公式 MCP: 音声合成、ボイスクローン、画像・動画生成。
- [kanaworksai-hue/audio-studio-mcp](https://github.com/kanaworksai-hue/audio-studio-mcp) ![](https://shvyac.github.io/b/kanaworksai-hue/audio-studio-mcp.svg) - ローカルで動く AI BGM/効果音生成(Stable Audio 3)。クラウドも API キーも不要。

## オールインワン・クリエイティブスタジオ

- [artokun/comfyui-mcp](https://github.com/artokun/comfyui-mcp) ![](https://shvyac.github.io/b/artokun/comfyui-mcp.svg) - ComfyUI 用の MCP サーバー兼エージェント: 画像・動画・音声、178 ツール。
- [guaardvark/guaardvark](https://github.com/guaardvark/guaardvark) ![](https://shvyac.github.io/b/guaardvark/guaardvark.svg) - ローカルの動画・画像・音楽・音声生成を備えたセルフホスト AI スタジオ(MCP サーバー付き)。

## ArtCraft エコシステム(例外: ★100 未満)
[ArtCraft](https://github.com/storytold/artcraft) ![](https://shvyac.github.io/b/storytold/artcraft.svg) は AI による画像・動画制作のためのオープンソース「アーティスト向け IDE」です。その周辺に Rust 製の「Craft」アプリ群があり、以下のサードパーティ製プロジェクトが MCP・CLI・スキルを通じてエージェントから使えるようにしています。いずれも 2026 年に作成され最近も更新されていますが、大半は ★100 未満のため、初期段階のものとして扱ってください。
ホストアプリ(storytold 公式リポジトリ、Apache-2.0、初期アルファ。PhotoCraft・VectorCraft・FigCraft・DesignCraft・SoundCraft・CADCraft の README には MCP サーバー内蔵の記載あり。その他は未検証):
[PhotoCraft](https://github.com/storytold/photocraft) ![](https://shvyac.github.io/b/storytold/photocraft.svg) (写真編集) · [LightCraft](https://github.com/storytold/lightcraft) ![](https://shvyac.github.io/b/storytold/lightcraft.svg) (RAW 現像) · [VectorCraft](https://github.com/storytold/vectorcraft) ![](https://shvyac.github.io/b/storytold/vectorcraft.svg) (ベクターアート) · [FilmCraft](https://github.com/storytold/filmcraft) ![](https://shvyac.github.io/b/storytold/filmcraft.svg) (動画編集) · [EffectCraft](https://github.com/storytold/effectcraft) ![](https://shvyac.github.io/b/storytold/effectcraft.svg) (モーショングラフィックス) · [PdfCraft](https://github.com/storytold/pdfcraft) ![](https://shvyac.github.io/b/storytold/pdfcraft.svg) (PDF 閲覧・編集) · [WordCraft](https://github.com/storytold/wordcraft) ![](https://shvyac.github.io/b/storytold/wordcraft.svg) (ワープロ) · [GridCraft](https://github.com/storytold/gridcraft) ![](https://shvyac.github.io/b/storytold/gridcraft.svg) (表計算) · [DeckCraft](https://github.com/storytold/deckcraft) ![](https://shvyac.github.io/b/storytold/deckcraft.svg) (プレゼンテーション) · [FigCraft](https://github.com/storytold/figcraft) ![](https://shvyac.github.io/b/storytold/figcraft.svg) (UI デザイン・プロトタイピング) · [DesignCraft](https://github.com/storytold/designcraft) ![](https://shvyac.github.io/b/storytold/designcraft.svg) (ページレイアウト・DTP) · [CADCraft](https://github.com/storytold/cadcraft) ![](https://shvyac.github.io/b/storytold/cadcraft.svg) (2D CAD、DWG/DXF) · [SoundCraft](https://github.com/storytold/soundcraft) ![](https://shvyac.github.io/b/storytold/soundcraft.svg) (DAW) · [AniCraft](https://github.com/storytold/anicraft) ![](https://shvyac.github.io/b/storytold/anicraft.svg) (2D アニメーション) · [TextureCraft](https://github.com/storytold/texturecraft) ![](https://shvyac.github.io/b/storytold/texturecraft.svg) (3D テクスチャペイント) · [MaterialCraft](https://github.com/storytold/materialcraft) ![](https://shvyac.github.io/b/storytold/materialcraft.svg) (ノードベースのマテリアル) · [Craft Launcher](https://github.com/storytold/craft-launcher) ![](https://shvyac.github.io/b/storytold/craft-launcher.svg) (アプリの導入・起動)
MCP サーバー、ゲートウェイ、スキル:

- [storytold/craft-anything](https://github.com/storytold/craft-anything) ![](https://shvyac.github.io/b/storytold/craft-anything.svg) - 公式。Web サイト・アプリ・ゲームを解析ツールで調べ、コーディングエージェントに作り直させるエンジン。全ツールが CLI サブコマンドかつ MCP ツール(初期アルファ)。
- [storytold/craft-skills](https://github.com/storytold/craft-skills) ![](https://shvyac.github.io/b/storytold/craft-skills.svg) - 公式。Craft アプリの開発・利用に使うエージェント向け共有スキル集。
- [herdodp/snapgent-connector](https://github.com/herdodp/snapgent-connector) ![](https://shvyac.github.io/b/herdodp/snapgent-connector.svg) - 多数のアプリを MCP でつなぐチャットボットコネクタ。
- [theCosmicCrafter/artcraft-mcp](https://github.com/theCosmicCrafter/artcraft-mcp) ![](https://shvyac.github.io/b/theCosmicCrafter/artcraft-mcp.svg) - ArtCraft 用の Rust 製 MCP サーバー。
- [devsolux/storytold](https://github.com/devsolux/storytold) ![](https://shvyac.github.io/b/devsolux/storytold.svg) - 13 個のヘッドレス Craft MCP アプリ(写真、ベクター、動画、RAW、音声、モーションなど)を操作する Claude Code/Codex プラグイン。
- [kjranyone/artcraft-agent-skills](https://github.com/kjranyone/artcraft-agent-skills) ![](https://shvyac.github.io/b/kjranyone/artcraft-agent-skills.svg) - CLI・MCP・GUI ブリッジで FilmCraft(動画編集)と EffectCraft(モーショングラフィックス/VFX)を操作するスキル。
- [xiewg1987/artcraft-command-bridge](https://github.com/xiewg1987/artcraft-command-bridge) ![](https://shvyac.github.io/b/xiewg1987/artcraft-command-bridge.svg) - 13 個すべての Craft アプリ向けの単一 MCP サーバー(799 ツールを 5 ツールに集約)。
- [jw2122-kiwi/artcraft-mcp](https://github.com/jw2122-kiwi/artcraft-mcp) ![](https://shvyac.github.io/b/jw2122-kiwi/artcraft-mcp.svg) - 13 個の Craft アプリを 1 つの HTTP エンドポイントにまとめる MCP ゲートウェイ。
- [GadatheGod/artcraft-mcp-unified-router](https://github.com/GadatheGod/artcraft-mcp-unified-router) ![](https://shvyac.github.io/b/GadatheGod/artcraft-mcp-unified-router.svg) - 動的ツール探索を備えた統合 MCP ルーター。
- [Shin-seong-su/artcraft-mcp](https://github.com/Shin-seong-su/artcraft-mcp) ![](https://shvyac.github.io/b/Shin-seong-su/artcraft-mcp.svg) - ChatGPT からローカルの ArtCraft アプリを操作(macOS インストーラ、ベータ)。
- [kosecom/art-cli](https://github.com/kosecom/art-cli) ![](https://shvyac.github.io/b/kosecom/art-cli.svg) - CLI と stdio MCP による Hermes 向け ArtCraft 連携(Windows/macOS)。
- [dnviti/artcraft-skills](https://github.com/dnviti/artcraft-skills) ![](https://shvyac.github.io/b/dnviti/artcraft-skills.svg) - skills.sh でインストールできる ArtCraft アプリ向けコミュニティスキル。
- [lznnnnn1998/dsh-artcraft](https://github.com/lznnnnn1998/dsh-artcraft) ![](https://shvyac.github.io/b/lznnnnn1998/dsh-artcraft.svg) - Craft アプリ(CADCraft、GridCraft、SoundCraft など)を操作する 12 個の DSH プラグイン。
- [verdulife/pi-artcraft](https://github.com/verdulife/pi-artcraft) ![](https://shvyac.github.io/b/verdulife/pi-artcraft.svg) - FigCraft と VectorCraft をセッションごとに切り替え、MCP を接続する Pi パッケージ。
- [joaoalvesmarrucho/patio-artcraft](https://github.com/joaoalvesmarrucho/patio-artcraft) ![](https://shvyac.github.io/b/joaoalvesmarrucho/patio-artcraft.svg) - 公式 MCP ルート経由で VectorCraft を操作するスキル。
- [anton-belkin/aitocraft](https://github.com/anton-belkin/aitocraft) ![](https://shvyac.github.io/b/anton-belkin/aitocraft.svg) - GridCraft・WordCraft・DeckCraft でドキュメントを開く単一の MCP コネクタ。
- [esanchma/mcp-trigger](https://github.com/esanchma/mcp-trigger) ![](https://shvyac.github.io/b/esanchma/mcp-trigger.svg) - ツール呼び出し時にだけ ArtCraft デスクトップアプリを起動する stdio MCP サーバー。
- [MGrunwald42/safecraft-mcp](https://github.com/MGrunwald42/safecraft-mcp) ![](https://shvyac.github.io/b/MGrunwald42/safecraft-mcp.svg) - サンドボックス内で MCP 経由の ArtCraft ツールを実行。
- [xouel/artcraft-ai-bridge](https://github.com/xouel/artcraft-ai-bridge) ![](https://shvyac.github.io/b/xouel/artcraft-ai-bridge.svg) - Windows 上で FigCraft・PhotoCraft・GridCraft をつなぐ C#/WPF 製 MCP ブリッジ。
- [kleinhansda/artcraft-mcp-ha](https://github.com/kleinhansda/artcraft-mcp-ha) ![](https://shvyac.github.io/b/kleinhansda/artcraft-mcp-ha.svg) - VectorCraft・PhotoCraft・PdfCraft をリモート MCP サーバーとして公開する Home Assistant アドオン。
