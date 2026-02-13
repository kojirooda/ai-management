# AI Management System

Claude Codeを活用したAI駆動の経営・戦略分析システム。

## 概要

5つの専門エージェントがチームとして連携し、ビジネス課題に対する包括的な戦略分析を提供します。

## 戦略分析チーム

| # | エージェント | 役割 |
|---|------------|------|
| 1 | 問い設計 | 課題を構造化された問いに変換 |
| 2 | 市場調査 | 市場・競合情報を収集・整理 |
| 3 | 定量分析 | 数値データに基づく仮説検証 |
| 4 | 戦略設計 | 実行可能な戦略オプションを立案 |
| 5 | 批判的レビュー | 盲点・リスク・バイアスを指摘 |

## クイックスタート

```bash
# 1. メモリファイルにプロフィール・事業情報を記入
# 2. 戦略分析を実行
/strategy-analysis [テーマ]
```

詳細は [GETTING_STARTED.md](GETTING_STARTED.md) を参照してください。

## ディレクトリ構成

```
ai-management/
├── 00_context/memories/    # メモリファイル（8ファイル）
├── 01_agents/strategy-team/ # エージェント定義（5ファイル）
├── 02_skills/              # スキルコマンド定義
├── 03_outputs/             # 分析レポート出力先
├── DAILY.md                # 日報テンプレート
├── GETTING_STARTED.md      # 使い方ガイド
├── MCP_SETUP_GUIDE.md      # MCP連携設定ガイド
└── README.md               # このファイル
```

## MCP連携

外部ツールとの連携に対応しています。設定方法は [MCP_SETUP_GUIDE.md](MCP_SETUP_GUIDE.md) を参照。

- Google Calendar
- GitHub
- Google Sheets
