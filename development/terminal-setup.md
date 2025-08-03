# ターミナル設定関連プロンプト

## Wezterm Claude Code設定

### 目的
WeztermでClaude Codeを快適に使用するための設定を生成する

### プロンプト
```
WeztermでClaude Codeを使用するための最適な設定ファイル（~/.wezterm.lua）を作成してください。

**必要な機能:**
1. Shift+Enterで改行入力を可能にする
2. Claude Codeのタスク完了通知用にシステムベル音を有効化
3. 複数行コード入力の快適性を向上させる

**追加要件:**
- [必要に応じて追加の要件を記載]

以下のフォーマットで設定ファイルを出力してください：

```lua
local wezterm = require 'wezterm'
local config = {}

-- 設定内容をここに記載

return config
```

設定後の使用方法と注意点も含めて説明してください。
```

### 使用例
新しい開発環境セットアップ時やWezterm設定の最適化

### 設定例
```lua
local wezterm = require 'wezterm'
local config = {}

-- システムベル音を有効化（Claude Codeのタスク完了通知用）
config.audible_bell = "SystemBeep"

-- Shift+Enterで改行を送信
config.keys = {
  {
    key = 'Enter',
    mods = 'SHIFT',
    action = wezterm.action.SendString('\n')
  },
}

return config
```

## ターミナル環境診断

### 目的
現在のターミナル環境がClaude Codeに最適化されているかを確認する

### プロンプト
```
以下のターミナル環境について、Claude Code使用時の最適化状況を診断してください：

**環境情報:**
- ターミナル: [iTerm2/Wezterm/VSCode Terminal/Terminal.app]
- OS: [macOS/Linux/Windows]
- シェル: [zsh/bash/fish]

**確認項目:**
1. 複数行入力対応（Shift+Enter設定）
2. 通知機能の有効性
3. Claude Code互換性
4. パフォーマンス最適化

**診断結果として以下を提供してください:**
- 現在の対応状況（完全対応/部分対応/未対応）
- 推奨設定変更
- 具体的な設定手順
- 代替ソリューション

**期待する出力形式:**
## 診断結果
- 総合評価: [A/B/C/D]
- 対応状況: [詳細]

## 推奨改善点
1. [改善項目1]
2. [改善項目2]

## 設定手順
[具体的な手順]
```

### 使用例
新規環境セットアップ前の事前確認や既存環境の改善

## Claude Code初期設定ガイド

### 目的
Claude Codeの初期設定を段階的に案内する

### プロンプト
```
Claude Codeを初めて使用するユーザー向けに、以下の環境での初期設定ガイドを作成してください：

**対象環境:**
- OS: [macOS/Linux/Windows]
- ターミナル: [使用ターミナル名]
- 開発言語: [主要言語]

**設定項目:**
1. Claude Codeインストール
2. 認証設定
3. ターミナル最適化
4. 基本的な使用方法
5. よく使う機能の紹介

**出力形式:**
各ステップについて以下を記載：
- 目的
- 具体的な手順（コマンド含む）
- 確認方法
- トラブルシューティング

初心者でも理解できるよう、スクリーンショットの説明も含めてください。
```

### 使用例
チーム内でのClaude Code導入時やオンボーディング資料作成