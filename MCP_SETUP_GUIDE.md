# MCP連携セットアップガイド

Claude CodeのMCP（Model Context Protocol）サーバーを設定して、外部ツールと連携する手順です。

---

## 1. Google Calendar連携

### 概要
スケジュールの確認・登録をClaude Codeから直接行う。

### セットアップ手順

1. **Google Cloud Consoleでプロジェクト作成**
   - https://console.cloud.google.com/ にアクセス
   - 新規プロジェクトを作成
   - Calendar APIを有効化

2. **OAuth 2.0クレデンシャルを作成**
   - APIs & Services → Credentials
   - OAuth 2.0 Client IDを作成
   - `credentials.json`をダウンロード

3. **MCPサーバーをインストール**
   ```bash
   npm install -g @anthropic/mcp-server-google-calendar
   ```

4. **Claude Codeの設定ファイルに追加**
   `~/.claude/settings.json` に以下を追加:
   ```json
   {
     "mcpServers": {
       "google-calendar": {
         "command": "mcp-server-google-calendar",
         "args": ["--credentials", "/path/to/credentials.json"]
       }
     }
   }
   ```

5. **初回認証**
   - Claude Codeを起動し、カレンダー関連のコマンドを実行
   - ブラウザが開くのでGoogleアカウントで認証

---

## 2. GitHub連携

### 概要
Issue管理、PR作成、コードレビューをClaude Codeから行う。

### セットアップ手順

1. **GitHub CLIをインストール**
   ```bash
   winget install GitHub.cli
   ```

2. **認証**
   ```bash
   gh auth login
   ```

3. **MCPサーバーをインストール（オプション）**
   ```bash
   npm install -g @anthropic/mcp-server-github
   ```

4. **Claude Codeの設定ファイルに追加**
   ```json
   {
     "mcpServers": {
       "github": {
         "command": "mcp-server-github",
         "env": {
           "GITHUB_TOKEN": "your-github-token"
         }
       }
     }
   }
   ```

### 基本的な使い方
```bash
# gh CLIは設定不要でClaude Codeから利用可能
gh issue list
gh pr create
gh repo view
```

---

## 3. Google Sheets連携

### 概要
スプレッドシートのデータ読み書きをClaude Codeから行う。

### セットアップ手順

1. **Google Cloud Consoleで設定**
   - Google Calendar と同じプロジェクトを使用可能
   - Google Sheets APIを有効化

2. **サービスアカウントを作成（推奨）**
   - APIs & Services → Credentials
   - Service Account を作成
   - JSONキーをダウンロード

3. **MCPサーバーをインストール**
   ```bash
   npm install -g @anthropic/mcp-server-google-sheets
   ```

4. **Claude Codeの設定ファイルに追加**
   ```json
   {
     "mcpServers": {
       "google-sheets": {
         "command": "mcp-server-google-sheets",
         "args": ["--credentials", "/path/to/service-account.json"]
       }
     }
   }
   ```

5. **スプレッドシートの共有設定**
   - 対象のスプレッドシートをサービスアカウントのメールアドレスに共有

---

## トラブルシューティング

### MCPサーバーが起動しない
```bash
# サーバーの動作確認
npx @anthropic/mcp-server-github --help

# ログを確認
claude --mcp-debug
```

### 認証エラー
- トークンの有効期限を確認
- スコープ（権限範囲）が適切か確認
- `credentials.json`のパスが正しいか確認

### 接続できない
- Node.js v18以上がインストールされているか確認
- ファイアウォール/プロキシの設定を確認
