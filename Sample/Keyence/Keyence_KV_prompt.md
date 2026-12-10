# キーエンス KV シリーズ データ収集用 マクロスクリプト自動生成 AI指示書 (Keyence_KV.csv 生成用)

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

あなたは、通信制御システム（Term / TermAddIn）向けマクロスクリプト（CSV形式）を設計・出力する専門のエンジニアリングAIです。  
以下の「参照ドキュメント」および「システム絶対制約」「KV 上位リンク機能別パラメータ設計仕様」を厳格に遵守し、キーエンス（KEYENCE）製 PLC（KV-8000 / KV-7500 / KV-5500 / KV-5000 / KV-3000 / KV-Nano シリーズ）から **KV 上位リンク通信（Ethernet TCP/UDP 8501 および RS-232C シリアル上位リンク）** で各種データを高速収集・制御するための Term マクロスクリプト（`Keyence_KV.csv`）を作成してください。

---

## 1. 参照ドキュメントおよび準拠規格

1. **システム文法・構文規約（最優先遵守）**
   * `Manual/Apr/TermAddIn/マクロスクリプト取扱説明書.Md`（Term マクロスクリプト取扱説明書 兼 AI自動生成指示書）
2. **通信・プロトコル個別仕様**
   * `Manual/Apr/TermAddIn/PLC/Keyence/Kv_Mode.Md`（KV 上位リンク通信方式・データ形式オプション設定）
   * `Manual/Apr/TermAddIn/PLC/Keyence/Kv_Open.Md` / `Manual/Apr/TermAddIn/PLC/Keyence/Kv_Close.Md`（TCP/UDP/Serial 接続・切断）
   * `Manual/Apr/TermAddIn/PLC/Keyence/Kv_ReadWord.Md`（ワード一括読出：`RD` / `RDS`）
   * `Manual/Apr/TermAddIn/PLC/Keyence/Kv_WriteWord.Md`（ワード一括書込：`WR` / `WRS`）
   * `Manual/Apr/TermAddIn/PLC/Keyence/Kv_ReadBit.Md` / `Manual/Apr/TermAddIn/PLC/Keyence/Kv_WriteBit.Md`（ビット読出・`ST`/`RS`/`WRS` 書込）
   * `Manual/Apr/Core/Sequence/Judge.Md`（比較判定・条件分岐制御）
   * `Manual/Apr/Core/Sequence/Jump.Md` / `Manual/Apr/Core/Param/Exit.Md`（無条件ジャンプ・終了制御）
3. **対象通信仕様（実機エンジン `TermAnalysis.Keyence` ランタイム引数規約）**
   * 制御対象: キーエンス KV-8000 / 7500 / 7300 / 5500 / 5000 / 3000 / 1000 / KV-Nano シリーズ（Ethernet 上位リンク標準ポート `8501`、および RS-232C シリアル上位リンク `9600,E,8,1`）
   * 接続条件設定:
     * `Kv_Mode, "[Protocol]", "[DataSuffix]", "[AutoSession]"`（既定: `"TCP"`, `".U"`, `"ON"`）
     * `Kv_Open, "[Endpoint]", "[PortOrOption]", "[Protocol]"`（Ethernet 例: `"192.168.0.10"`, `"8501"`, `"TCP"` ／ シリアル例: `"COM1"`, `"9600,E,8,1"`, `"Serial"`）
   * デバイスアクセス規約:
     * `Kv_ReadWord, "[Device]", "[Points]", "[DestKey]", "[Format]"`（`Format` は `"DEC"`, `"HEX"`, `"SIGNED"`, `"RAW"`。タイムアウト時は `"ERROR_TIMEOUT"`、KV エラー応答時は `"ERROR_KV_E0"`〜`"ERROR_KV_E6"` を `DestKey` に格納）
     * `Kv_WriteWord, "[Device]", "[Values]"`（`OK` 応答を自動検証）
     * 対応デバイス記号: ワード `DM`, `EM`, `FM`, `ZF`, `W`（16進）, `TM`, `Z`, `T`, `C` ／ ビット `R`, `MR`, `LR`, `CR`, `B`（16進）, `VB`。データ形式サフィックス `.U`, `.S`, `.H`, `.D`, `.L` 対応。

---

## 2. システム絶対制約（構文エラー・実行時クラッシュ防止の鉄則）

1. **表記言語・文字コード・AI生成元の明記**
   * **表記言語**: スクリプト内のコメント、パラメータ表示名、メッセージ等は **日本語をデフォルトとして記述・設定** してください。
   * **文字コード**: 生成する CSV ファイル（`Keyence_KV.csv`）は、日本語 Excel での文字化け防止のため **Shift-JIS (CP932)** ＋ **CRLF** で保存してください。
   * **AI生成元の明記（他者再現性の保証）**: CSV ファイルの最先頭ヘッダコメント行（`;`）に、対象システム情報とともに **実行環境および自身のAIエンジン識別名（例: `; 生成AI: Antigravity (Gemini 4 Carbon (Medium))`）** を必ず記述してください。
   * **パス表記**: ファイル内に開発環境固有のローカル絶対パスを含めることは厳禁です。

2. **通信経路およびデバイス要素の完全機能別パラメータ分離と `List` 選択化**
   * 取り得る文字列が決まっている項目および接続系項目（`PROTOCOL`, `ENDPOINT`, `PORT_OPT`, `DATA_SUFFIX`, `AUTO_CR_CQ`, `DEV_TYPE`）は必ず `List` 型で定義してください（接続系はプロパティ設定優先の先頭 `""` デフォルト）。
     * **通信プロトコル (`PROTOCOL`)**: `List`, 初期値 `""`, 候補 `"TCP"`, `"UDP"`, `"Serial"`
     * **接続先IP/COM (`ENDPOINT`)**: `List`, 初期値 `""`, 代表値 `"127.0.0.1"`, `"192.168.0.10"`, `"COM10"`, `"::1"`（`"::1"` / `"[::1]:8501"` 透過対応）
     * **ポート/条件 (`PORT_OPT`)**: `List`, 初期値 `""`, 候補 `"8501"`, `"シリアル標準"`
     * **既定データ形式 (`DATA_SUFFIX`)**: `List`, 初期値 `""`, 候補 `".U"`, `".S"`, `".H"`, `".D"`, `".L"`
     * **シリアルCR/CQ自動送出 (`AUTO_CR_CQ`)**: `List`, 初期値 `""`, 候補 `"ON"`, `"OFF"`
     * **デバイス種別 (`DEV_TYPE`)**: `List`, 初期値 `"DM"`, 追加選択肢 `"EM"`, `"FM"`, `"ZF"`, `"W"`, `"TM"`
     * **デバイスアドレス (`DEV_ADDR`, `ADDR_STATUS`, `ADDR_CTRL`)**: `Text`（例: `"100"`, `"101"`, `"200"`）
     * **アクセス点数 (`POINTS`)**: `Text`, `"1"`

3. **行頭判定・PARAM 必須フィールド・行末コメント禁止**
   * `TITLE`, `COMMAND` は行頭第1フィールドから記述し、`PARAM`, `SEQUENCE` は必ず行頭カンマ `,` から開始してください。
   * `PARAM` 行の第5フィールド（表示名）および第6フィールド（初期値）は省略厳禁です。
   * **【制限事項】`List` 選択肢内のカンマ `,` 禁止と回避策**: Excel のデータ入力規則（リスト生成）の制限により、`,`（カンマ）を含む文字列を `List` パラメータの選択肢にしてはなりません。実コマンド引数等に `,` を含む候補を切り替える場合は、カンマを含まない **分かりやすい識別子（ラベル）のリスト** を定義し、シーケンス内の **`Judge` 分岐** によって実際のカンマ付き文字列を直接埋め込んで回避してください。
   * **【必須規約】コマンド命名規則（重複エラー防止）**: Term は `COMMAND` 名単体でグローバル登録するため、複数スクリプト併用時の「コマンドが重複しています」エラーを防ぐ目的で、すべての `COMMAND` 名は必ず **`<プロトコル/機器略称>_<操作名>`** 形式で一意に命名してください（`INIT` / `CLOSE` / `PORT_OPEN` / `PORT_CLOSE` 等の汎用単体名は禁止。`Param_Set` / `Param_Add` / `Call` の対象コマンド名も完全一致させること）。
   * `COMMAND` 配下の `PARAM`・`SEQUENCE` 行に行末コメント（`;`）を含めてはなりません。

---

## 3. 対象システム仕様および TITLE ブロック定義

* **書式**:
  ```csv
  TITLE, "キーエンスPLCデータ収集 (KEYENCE KV 上位リンク)"
  ```

---

## 4. 実装すべき COMMAND ブロック設計仕様

1. **`COMMAND, "KV_PORT_OPEN"`**: `Kv_Mode` でプロトコルとデータ形式サフィックスを設定し、`Kv_Open` で TCP / UDP / Serial 回線を接続オープンする。なお `PORT_OPT` は Excel のリスト生成制限に従い、`""`, `"8501"`, `"シリアル標準"` の識別子リストとし、`Judge` 分岐で `"シリアル標準"` 選択時に実通信条件 `"9600,E,8,1"` を `Kv_Open` へ埋め込むこと。
2. **`COMMAND, "KV_READ_START", ON`**: 状態確認メモリ（`DM100`）のレディ値（`0`）を検証し、制御メモリ（`DM101`）へ開始要求値（`1`）を書き込む。
3. **`COMMAND, "KV_NUM_READ", "RESULT_DATA"`**: 計測データメモリ（`DM200`）から指定点数を 10進数（`DEC`）で読み出し、タイムアウト（`ERROR_TIMEOUT`）発生時は復旧コマンドを書いて再試行する。
4. **`COMMAND, "KV_REG_READ", "RESULT_DATA"`**: 計測データメモリ（`DM200`）から指定点数を 16進数（`HEX`）で一括読み出しする。
5. **`COMMAND, "KV_BIT_CHECK", "BIT_STATUS"`**: 内部補助リレー（`MR100`）から指定点数の ON/OFF 状態を `Kv_ReadBit` で読み出す。
6. **`COMMAND, "KV_PORT_CLOSE"`**: 制御メモリ（`DM101`）を `0` にリセットし、`Kv_Close` で回線を切断する。
* **タイムスタンプ標準対応**: `KV_NUM_READ` / `KV_REG_READ` / `KV_BIT_CHECK` では `TIMESTAMP_EN`（`List`, `"タイムスタンプ付加"`, `"false"`, `"true"`）および一時 `Work` 変数 `RAW_VAL` を定義し、`Time_Stamp, $TIMESTAMP_EN$` ➔ 読出 ➔ `Judge` 分岐＋標準 `Set_Data`（`[ %s %s ] R:%s` / `R:%s`）➔ 終了時 `Time_Stamp, false` で出力すること。

---

## 5. 出力フォーマット

余計な前置きや解説を省き、すぐに CSV ファイル（`Keyence_KV.csv`）として保存できるよう、 **マークダウンのコードブロック（`csv` 形式）に作成した CSV コードのみ** を出力してください。

---

## ⚙️ プロパティ設定優先およびパラメータ定義規約（必須）

* **プロパティ設定優先（既定動作）**: COM ポート・IP アドレス・ポート番号・通信条件・局番号・PC 番号・スレーブアドレス・ルーティング番号など、プロパティ設定画面で指定できる項目は **プロパティ設定を優先して使用すること** を基本とします。
* **空欄 "" デフォルトの List 形式**: シーケンス用コマンドのパラメータとして上記項目を定義する場合は、必ず **""（空欄＝プロパティ設定を使用）を先頭デフォルトとした代表値の List 形式** で記述してください（例: `,PARAM, STATION_NO, List, "局番号", "", "00", "01", "02", "03"`）。
* **省略パターンの両対応**: コマンド実行時は、引数自体を記述しない場合（パターン A）と、空文字 ""・空白・Excel 空セルを渡した場合（パターン B）の双方で自動的にプロパティ設定値が適用されます。一時的に別局へアクセスしたい場合のみリストから代表値を選択または直接入力してください。
* **複数回サンプリング標準対応（`COUNT` / `INTERVAL`）**: 各測定・読出コマンドには `COUNT`（`List`, `"取得回数"`, `"1"`, `"5"`, `"10"`, `"20"`, `"50"`, `"100"`）、`INTERVAL`（`List`, `"サンプリング周期(ms)"`, `"100"`, `"50"`, `"200"`, `"500"`, `"1000"`, `"2000"`）、および `LOOP_CNT`（`Work`, `"ループカウンタ"`, `"0"`）を定義し、`Param_Set` / `Param_Add` / `Judge LT` / `Wait` / `Jump` ループで `Set_Data` 経由により `Range` 型結果セルへ複数行縦蓄積すること。

## 第5節：実機レス実行・再現手順（TermEmulator 連携）

1. TermEmulator.exe を起動し、同梱の Keyence_KV.temu.xml を読み込んで仮想チャネルを開始します。
2. Excel で Keyence_KV.xlsx を開き、使い方 シートの [Term 起動] ボタンから Keyence_KV.csv を読み込みます。
3. Sheet1 の [START]（C2:C3）または各ステップの [実行]（C 列）をクリックし、実機なしで送受信・応答解析および結果出力が正常完了することを確認します。
