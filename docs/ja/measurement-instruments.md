# 計測・計測機器

[← README に戻る](../../README.ja.md)
物理計測、試験装置、組込みデバッグ、産業用プロトコル向けの MCP サーバー。分野が非常に新しく(ほぼ全てが 2026 年に登場)、スター基準は ★1 以上です。粗削りな部分があることを想定してください。

## 計測機器制御・試験装置

- [lagerdata/lager](https://github.com/lagerdata/lager) ![](https://shvyac.github.io/b/lagerdata/lager.svg) - ハードウェアテスト自動化: ノート PC や CI から実機の計測器や組込みターゲットを操作。
- [Anai-Guo/LabAgent](https://github.com/Anai-Guo/LabAgent) ![](https://shvyac.github.io/b/Anai-Guo/LabAgent.svg) - GPIB/PyVISA 計測器(Keithley、Lakeshore)向け 46 種の測定テンプレートを持つ AI ラボアシスタント。
- [mrn2se/AgenticWebInstrumentControl](https://github.com/mrn2se/AgenticWebInstrumentControl) ![](https://shvyac.github.io/b/mrn2se/AgenticWebInstrumentControl.svg) - 安価な USB オシロスコープ/ロジックアナライザの Web・AI エージェント・SCPI 制御。
- [techmanual-ai/lablink-mcp](https://github.com/techmanual-ai/lablink-mcp) ![](https://shvyac.github.io/b/techmanual-ai/lablink-mcp.svg) - VISA/SCPI、SSH、REST、シリアル経由のラボ機器向け統合 MCP サーバー。
- [sandraschi/oscilloscope-mcp](https://github.com/sandraschi/oscilloscope-mcp) ![](https://shvyac.github.io/b/sandraschi/oscilloscope-mcp.svg) - USB PC オシロスコープ用 FastMCP サーバー。
- [reinhardjvv/labrat](https://github.com/reinhardjvv/labrat) ![](https://shvyac.github.io/b/reinhardjvv/labrat.svg) - ラボ自動化(計測器制御、SCPI)のためのユニバーサルインターフェース。
- [mabl/pyMSO5000](https://github.com/mabl/pyMSO5000) ![](https://shvyac.github.io/b/mabl/pyMSO5000.svg) - Rigol MSO5000 オシロスコープ用 Python クライアントと MCP サーバー。
- [KenosInc/dwf-mcp-server](https://github.com/KenosInc/dwf-mcp-server) ![](https://shvyac.github.io/b/KenosInc/dwf-mcp-server.svg) - Digilent Analog Discovery 3(スコープ、信号発生器、ロジック解析)用 MCP サーバー。
- [fengbihe/ScopeBridge](https://github.com/fengbihe/ScopeBridge) ![](https://shvyac.github.io/b/fengbihe/ScopeBridge.svg) - Web UI、オフライン音声、MCP ツールを備えたローカルオシロスコープワークベンチ。
- [mp911de/siglent-scpi-mcp](https://github.com/mp911de/siglent-scpi-mcp) ![](https://shvyac.github.io/b/mp911de/siglent-scpi-mcp.svg) - Siglent オシロスコープ用 MCP サーバー(TCP 上の SCPI)。
- [sandraschi/spectrum-analyzer-mcp](https://github.com/sandraschi/spectrum-analyzer-mcp) ![](https://shvyac.github.io/b/sandraschi/spectrum-analyzer-mcp.svg) - RTL-SDR と TinySA 向けスペクトラムアナライザ MCP。
- [BonBear/open-ps3005d](https://github.com/BonBear/open-ps3005d) ![](https://shvyac.github.io/b/BonBear/open-ps3005d.svg) - Velleman PS3005D ラボ電源を MCP サーバーで制御。

## ロジックアナライザ・組込みデバッグ

- [Clifford-Swartz/peripheral-pretender](https://github.com/Clifford-Swartz/peripheral-pretender) ![](https://shvyac.github.io/b/Clifford-Swartz/peripheral-pretender.svg) - ロジックアナライザのタイムライン、フォールトインジェクション、MCP を備えた Microchip ボードの QEMU デジタルツイン。
- [YaoIsAI/SerialRUN](https://github.com/YaoIsAI/SerialRUN) ![](https://shvyac.github.io/b/YaoIsAI/SerialRUN.svg) - Modbus・PLC・CAN・I2C/SPI に対応し、MCP サーバーを備えたシリアルポートデバッグアシスタント。
- [keyuraghao/chipwhisperer-studio](https://github.com/keyuraghao/chipwhisperer-studio) ![](https://shvyac.github.io/b/keyuraghao/chipwhisperer-studio.svg) - スコープ・ロジックアナライザ・MCP サーバーを備えた ChipWhisperer のサイドチャネル/フォールトインジェクションスタジオ。
- [Kyin-code/KDock](https://github.com/Kyin-code/KDock) ![](https://shvyac.github.io/b/Kyin-code/KDock.svg) - 組込み向け AI エージェント基盤: シリアル/ネットワーク I/O、書込み、スコープ、ロジックアナライザツール。
- [KenosInc/sigrok-mcp-server](https://github.com/KenosInc/sigrok-mcp-server) ![](https://shvyac.github.io/b/KenosInc/sigrok-mcp-server.svg) - sigrok-cli によるシグナルキャプチャとプロトコルデコードの AI ロジックアナライザ制御。
- [sandraschi/logic-analyzer-mcp](https://github.com/sandraschi/logic-analyzer-mcp) ![](https://shvyac.github.io/b/sandraschi/logic-analyzer-mcp.svg) - sigrok バックエンドを使う USB ロジックアナライザ MCP。
- [ling99LL/ag32-logic-analyzer](https://github.com/ling99LL/ag32-logic-analyzer) ![](https://shvyac.github.io/b/ling99LL/ag32-logic-analyzer.svg) - AG32VF303 上の 4 チャネルロジックアナライザ(信号発生器と MCP サーバー付き)。
- [controlpaths/tramuntana](https://github.com/controlpaths/tramuntana) ![](https://shvyac.github.io/b/controlpaths/tramuntana.svg) - 組込みシステムのデバッグ(SPI/I2C/UART、スコープ、ロジックアナライザ)用オープンハードウェアツール(MCP サーバー付き)。

## LabVIEW

- [Zuehlke/labview-mcp](https://github.com/Zuehlke/labview-mcp) ![](https://shvyac.github.io/b/Zuehlke/labview-mcp.svg) - AI を LabVIEW に接続。
- [JanGoebel/LabVIEW-MCP-Server-Toolkit](https://github.com/JanGoebel/LabVIEW-MCP-Server-Toolkit) ![](https://shvyac.github.io/b/JanGoebel/LabVIEW-MCP-Server-Toolkit.svg) - LabVIEW から MCP サーバーをホストするためのツールキット。
- [chinayuren2022-2025/labview-native-mcp](https://github.com/chinayuren2022-2025/labview-native-mcp) ![](https://shvyac.github.io/b/chinayuren2022-2025/labview-native-mcp.svg) - Windows 向けネイティブ LabVIEW 2021 VI スクリプティング MCP(COM 経由で VI の作成・配線・実行)。
- [abcdefghkang/labview-vi-mcp](https://github.com/abcdefghkang/labview-vi-mcp) ![](https://shvyac.github.io/b/abcdefghkang/labview-vi-mcp.svg) - LabVIEW Native MCP サーバー経由の LabVIEW VI 開発と HMI 復元スキル。
- [kostandrey/labview-mcp](https://github.com/kostandrey/labview-mcp) ![](https://shvyac.github.io/b/kostandrey/labview-mcp.svg) - 自己駆動型 LabVIEW コード生成の初期概念実証。
- [JorgenSteen/labview-mcp-skills](https://github.com/JorgenSteen/labview-mcp-skills) ![](https://shvyac.github.io/b/JorgenSteen/labview-mcp-skills.svg) - LabVIEW MCP を効果的に使うためのスキル集。
- [LYXLCF/-LabVIEW-CSM-MCP-Server](https://github.com/LYXLCF/-LabVIEW-CSM-MCP-Server) ![](https://shvyac.github.io/b/LYXLCF/-LabVIEW-CSM-MCP-Server.svg) - LabVIEW CSM(Communicable State Machine)ブロックダイアグラム用 MCP サーバー。

## データ収集・センサ・産業用プロトコル

- [stixez/droid-mcp](https://github.com/stixez/droid-mcp) ![](https://shvyac.github.io/b/stixez/droid-mcp.svg) - センサやカメラを含む 157 のデバイスツールを公開する Android SDK と MCP サーバー。
- [nobrega8/modbench](https://github.com/nobrega8/modbench) ![](https://shvyac.github.io/b/nobrega8/modbench.svg) - デバイステストとレジスタデバッグ用のクロスプラットフォーム Modbus TCP/RTU クライアント(MCP サーバートピック)。
- [daqifi/daqifi-core](https://github.com/daqifi/daqifi-core) ![](https://shvyac.github.io/b/daqifi/daqifi-core.svg) - MCP サーバー付き DAQiFi ワイヤレスデータ収集デバイス向け公式 .NET SDK。
- [Sgh1107/FieldLink-Modbus-DataAcquisition](https://github.com/Sgh1107/FieldLink-Modbus-DataAcquisition) ![](https://shvyac.github.io/b/Sgh1107/FieldLink-Modbus-DataAcquisition.svg) - MCP 対応の Qt6 産業用 Modbus データ収集プラットフォーム(TCP/RTU、MQTT、アラーム)。
