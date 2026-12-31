# KEYENCE OPC UA PLC・HMI サンプル

C# の OPC UA クライアントとキーエンスの PLC・HMI を組み合わせた、FA 情報連携の汎用検証サンプルです。実案件から独立したプロジェクトで、配布対象は構造体版です。

- **PC 状態監視**は Windows の時刻、指定した Windows サービスの稼働状態、ストレージの接続状態を PLC に送信します。PLC は Heartbeat で通信異常を検出し、HMI に受信状態を表示します。
- **CSV マスタ取り込み**は CSV の内容を PLC のマスタへ反映し、HMI に取り込み件数、更新結果、マスタデータを表示します。

C# の実装、インストーラー、アプリの設定は関連リポジトリを参照してください。 [mono-lib-opcua-client](https://github.com/mono-tec/mono-lib-opcua-client)

## 必要な環境

- Windows と、対象プロジェクトに対応する KV STUDIO・VT STUDIO を用意します。 [KV-X サポート](https://www.keyence.co.jp/support/user/controls/kv-x/) · [KV-8000 マニュアル](https://www.keyence.co.jp/support/user/controls/plc/manual/) · [VT STUDIO サポート](https://www.keyence.co.jp/support/user/controls/hmi/)
- PLC は KV-X500 シミュレータまたは KV-8000 実機を使用します。
- C# 側は確認する機能に応じて導入します。 [PcStatusMonitor の導入手順](https://github.com/mono-tec/mono-lib-opcua-client/blob/main/samples/PcStatusMonitor/README.md) · [MonoMaint OPC UA の導入手順](https://github.com/mono-tec/mono-lib-opcua-client/blob/main/samples/MonoMaintOpcUa/README.md)

## サンプルファイル

| ファイル | 用途 |
| --- | --- |
| [plc/OPCUA_Sample_KVX_Struct.kpzx](plc/OPCUA_Sample_KVX_Struct.kpzx) | KV-X500 シミュレータ用の PLC プロジェクト |
| [plc/OPCUA_Sample_KV8000_Struct.kpzx](plc/OPCUA_Sample_KV8000_Struct.kpzx) | KV-8000 実機用の PLC プロジェクト |
| [hmi/OPCUA_Sample_VT_Struct.vfx](hmi/OPCUA_Sample_VT_Struct.vfx) | **Status Monitor** と **OPC UA Master Monitor** を収録した HMI プロジェクト |
| [csv/master-normal.csv](csv/master-normal.csv) | 7件のマスタ取込用 CSV |
| [csv/master-1000.csv](csv/master-1000.csv) | 1,000件のマスタ取込用 CSV |

## 導入と動作確認

1. GitHub の **Code → Download ZIP** で取得し、作業フォルダに展開します。PLC プロジェクトは KV STUDIO の ZIP 形式の圧縮プロジェクト（`.kpzx`）で管理しています。
2. KV STUDIO で検証環境に合う `.kpzx` を開き、求められた場合は作業フォルダに展開します。OPC UA サーバーの使用設定、ポート、公開変数のアクセス権限を確認します。KV-X500 ではシミュレータを起動します。KV-8000 のユニット設定と実機接続は C# 側の手順を参照してください。 [KV-8000 実機の設定](https://github.com/mono-tec/mono-lib-opcua-client/blob/main/plc/Keyence/KV8000/README.md#kv-8000-実機の設定)
3. VT STUDIO で `.vfx` を開き、接続先が検証対象の PLC と一致することを確認します。シミュレータで確認するときは VT シミュレータを起動します。
4. 下表の設定で C# アプリを接続します。`BrowseVariables` で名前空間 URI `urn:KEYENCE:PLC:OpcUaServer` の `stOpcUaReceive` と `stOpcUaSend` を確認します。PC 状態監視は `stOpcUaReceive.stPcMonitor`、マスタ取込は送受信それぞれの `stMasterImport` を使います。マスタの更新完了と更新状態は `stOpcUaSend` 側の読取専用メンバーです。 [BrowseVariables の使い方](https://github.com/mono-tec/mono-lib-opcua-client/blob/main/samples/BrowseVariables/README.md)
5. **Status Monitor** で PC 最終受信時刻、通信状態、設定した監視項目を確認します。PcStatusMonitor の定期タスクを使用する場合は、初期設定を済ませてから有効にします。 [PcStatusMonitor の動作確認](https://github.com/mono-tec/mono-lib-opcua-client/blob/main/samples/PcStatusMonitor/README.md)
6. MonoMaint OPC UA の **CSV マスタ取り込み** で7件の CSV を読み込み、プレビューを確認して転送します。HMI の **OPC UA Master Monitor** に件数とマスタデータが表示され、更新状態が `2`（更新完了）になることを確認します。1,000件の CSV も同じ手順で確認できます。 [マスタ取込の動作確認](https://github.com/mono-tec/mono-lib-opcua-client/blob/main/samples/MonoMaintOpcUa/README.md)

## OPC UA 接続とセキュリティ

| 検証環境 | 接続先の例 | モード／ポリシー／認証 | `AllowUnencryptedLoopback` |
| --- | --- | --- | --- |
| 同じ PC のシミュレータ | `opc.tcp://localhost:4840` | `None / None / Anonymous` | `true` |
| KV-8000 実機 | `opc.tcp://<PLC_IP>:4840` | `SignAndEncrypt / Basic256Sha256 / UserName` | `false` |

非暗号化通信は同じ PC 内のシミュレータ検証に限ります。実機では環境に合わせた IP アドレスと認証情報を使用し、対象 PLC の証明書を各アプリの信頼ストアに登録します。証明書の登録、バックアップ、復元の詳細は C# 側を参照してください。 [実機接続と PKI の保守](https://github.com/mono-tec/mono-lib-opcua-client/blob/main/plc/Keyence/KV8000/README.md#kv-8000-実機の設定)

## 検証結果

C# 側に記録されている確認範囲を示します。

| 環境 | 確認済み |
| --- | --- |
| KV-X500 シミュレータと VT STUDIO | PcStatusMonitor の1分周期送信、PC 時刻と監視状態の HMI 表示、Heartbeat 更新、送信停止後の通信異常表示 |
| KV-8000 実機 | PcStatusMonitor の暗号化・ユーザー認証による接続。MonoMaint OPC UA の Windows サービス起動、同方式での接続、1,000件の転送、更新状態 `2` と HMI の件数・先頭5件の表示 |

KV-8000 実機での PcStatusMonitor のデータ送信と HMI 反映、および KV-X500 での構造体版マスタ転送は、参照した記録では未確認です。検証時の KV STUDIO・VT STUDIO のバージョンも確認事項です。 [PC 状態監視の検証記録](https://github.com/mono-tec/mono-lib-opcua-client/blob/main/docs/verification/pc-status-monitor.md) · [構造体移行とマスタ転送の検証記録](https://github.com/mono-tec/mono-lib-opcua-client/blob/main/docs/verification/structured-release.md)

## ライセンス

[MIT License](LICENSE)
