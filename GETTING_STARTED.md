# はじめに - AI Management System 使い方ガイド

## クイックスタート

### 1. プロフィールを設定する
まず `00_context/memories/profile.md` を編集して、基本情報を入力してください。
```
00_context/memories/profile.md を開いて自分の情報を記入
```

### 2. ビジネス情報を登録する
`00_context/memories/business-data.md` に事業の基本情報を入力してください。

### 3. 戦略分析を実行する
```
/strategy-analysis [分析したいテーマ]
```

---

## ディレクトリ構成

```
ai-management/
├── 00_context/           # コンテキスト情報
│   └── memories/         # 永続的なメモリファイル（8ファイル）
├── 01_agents/            # エージェント定義
│   └── strategy-team/    # 戦略分析チーム（5エージェント）
├── 02_skills/            # スキルコマンド定義
├── 03_outputs/           # 出力ファイル
│   └── strategy-reports/ # 戦略分析レポート
├── DAILY.md              # 日報テンプレート
├── GETTING_STARTED.md    # このファイル
├── MCP_SETUP_GUIDE.md    # MCP連携設定ガイド
└── README.md             # システム概要
```

## メモリファイルの使い方

メモリファイルはAIがコンテキストとして参照する情報です。情報を充実させるほど、より的確な分析が得られます。

| ファイル | 用途 | 優先度 |
|---------|------|--------|
| `profile.md` | 自分の情報・目標 | 高 |
| `business-data.md` | 事業の基本データ | 高 |
| `strategy.md` | 戦略方針・意思決定ログ | 中 |
| `clients.md` | クライアント情報 | 中 |
| `style.md` | 出力スタイルの好み | 低 |
| `ideas.md` | アイデアの蓄積 | 低 |
| `learning.md` | 学びの記録 | 低 |
| `tools.md` | ツール・環境情報 | 低 |

## 戦略分析チームの使い方

### 基本的な流れ
1. `/strategy-analysis` コマンドでテーマを指定
2. 5つのエージェントが順次分析を実行
3. 最終レポートが `03_outputs/strategy-reports/` に出力

### エージェントの役割
1. **問い設計** - テーマを分析可能な問いに構造化
2. **市場調査** - 市場・競合情報の収集
3. **定量分析** - 数値に基づく仮説検証
4. **戦略設計** - 戦略オプションの立案
5. **批判的レビュー** - 盲点とリスクの指摘

### 使用例
```
/strategy-analysis 新規SaaS事業の参入戦略
/strategy-analysis 来期の価格改定
/strategy-analysis 採用戦略の見直し
```

## 日報の使い方

`DAILY.md` のテンプレートを毎日コピーして使用してください。
蓄積した日報はAIが参照して、傾向分析や振り返りに活用できます。

## MCP連携

外部ツールと連携することで、より強力なワークフローが構築できます。
詳細は `MCP_SETUP_GUIDE.md` を参照してください。

- **Google Calendar**: スケジュール管理
- **GitHub**: コード・Issue管理
- **Google Sheets**: データ管理・分析
