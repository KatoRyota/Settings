## AGENTS.md — 開発エージェント向け最重要ガイドライン

### 調査の優先順位
- まず `README*`、ルートマニフェスト、ワークスペース設定、ロックファイルを読む。
- 次にビルド・テスト・リンティング・フォーマッター・型チェック・コード生成設定、CIワークフロー、pre-commit/タスクランナー。
- 既存の指示ファイル (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, `.cursorrules`, `.github/copilot-instructions.md`) も確認。
- アーキテクチャ不明なら代表的なコードファイル（システム構成を説明するファイル）を少数選んで inspect する。

### 高信号事実
- 開発コマンドは正確に記述する（例: `git commit -m "変更内容の分析を含む日本語文"`）。
- Tampermonkey スクリプト (`Chrome/Auto_Scroll_Search-like_Finder_for_Tampermonkey-8.3.0.js`) からテストの一件実行方法。
- CopyQ 各 `.ini` ファイル。
- モノレポ構造：`VSCode/settings.json`、`VSCode/keybindings.json`、`CopyQ/*.ini` が独立したスクリプト集合。
- リリースは `scripts/release.sh VERSION` で。
- Rust バイナリ・TypeScript プラグインのビルド手順は文書にあるが、現地のビルドコマンドは把握していないため「ビルドしてからコミット」を実行する必要がある。

### 開発・リリース
- 修正後、Rust バイナリと TypeScript プラグインをビルドしてからコミット。
- リリースは `scripts/release.sh VERSION` を実行（`VERSION` 引数でバージョン番号を渡す）。
- `git commit -m "詳細な変更内容の分析を含む日本語文"` を必ず使用（外部エディタ待機タイムアウト防止）。

### コマンド形式
- すべてのスクリプトは INI 形式 `[Command]`, `Command=...` に準拠（Rule #21）。
- ファイル名は短く簡潔（例: `クリップボード_サニタイズして貼り付け.ini`）。
- Windows パスは `/c/Users/kator/repo/Settings/CopyQ/...` の形で絶対パスに記述（Rule #25）。

### ツール使用
- コード調査はシェルコマンド (`shell`) ではなく AFT ツール（`opencode` など）を優先（Rule #15）。
- `explore` エージェントと `general` エージェントはベンチマーク比較のため禁止（Rule #16）。

### ネットワーク・タイムアウト
- Git 通信のタイムアウトはネットワーク不安定性による可能性が高い → 接続安定性、プロキシー/VPN、ホストインフラを確認（Rule #67）。

### 応答言語
- ルール #28 に従い、言語指定がない限り日本語。

### CopyQ スクリプト
- INI 形式 `[Command]`, `Command=...` に準拠（Rule #21）。
- 名前は短く簡潔。Windows 命令 `/c/Users/kator/repo/Settings/CopyQ/` から実行（Rule #77）。
- 検証は公式ドキュメント（CopyQ wiki/GitHub/フォーラム）で、モデル学習データは使用しない（Rule #76）。

### Ollama モデル設定
- `opencode.jsonc` の `model.model` は `gemma4:e2b-128k`（最新）。`providers.ollama.baseURL: http://127.0.0.1:11434/v1`。

### 環境・パス
- Windows 経路は `/c/Users/kator/repo/...` の形で記述（Rule #25）。
- VSCode の `favorites.disablePreviewWarning: true`, `favorites.showListSeparator: false` などは反映されている。

### コミット
- `-m` フラグ必須、変更内容の分析を本文に含める（Rule #60, #88）。日本語で書かせる。

### テスト・インフラ
- リンクされたサービス・スナップショットは不明（高コストな統合テストスイートは避ける）。外セ션でベンチマークランナーを実行（Rule #29: 外セ션でベンチマークランナーを実行）。

### 監視
- 外部ネットワーク障害時はローカルアプリ/LLM ログにヒントがない場合、プロキシー/ホストインフラに限定して調査（Rule #67）。

### 重要なルールまとめ
- ルール #28: 言語指定がない限りすべてのユーザー応答は日本語。
- ルール #15: シェルコマンド (`shell`) は避け、AFT ツールを優先。
- ルール #16: `explore` と `general` エージェントはベンチマーク比較のため禁止。
- ルール #21: 最終スクリプトは特定の INI 形式 `[Command]`, `Command=...` に準拠。
- ルール #25: OS互換性のために Unixスタイルのパス（例: `/c/Users/...`）を使用。
- ルール #60: `git commit` を実行する際は `-m` フラグ付きの詳細な日本語文を提供する。
- ルール #74: ネットワーク障害のデバッグスコープはローカルアプリ/LLM ログに直接の手がかりがない場合、外部要因に限定。
- ルール #76: CopyQ 操作は公式ドキュメントで検証、学習データは使用しない。
- ルール #89: プロジェクトの厳格なルール（特に「学習データに基づく回答は信頼性が低いため、利用を禁止する」）を最優先で遵守。
