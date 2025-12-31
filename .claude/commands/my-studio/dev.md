---
name: my-studio:dev
description: my-studioを用いた仕様駆動開発を開始します。
---

# /my-studio:dev - 開発開始

このコマンドは my-studio フレームワークを使った開発を開始します。

## 実行手順

1. `.claude/skills/my-studio/SKILL.md` を Read で読み込む
2. `.claude/skills/my-studio/config.yml` を Read で読み込む
3. ユーザーからタスク内容を受け取る（ARGUMENTSがあればそれを使用）
4. Slug を生成（英語翻訳）
5. `.claude/skills/my-studio/specs/{slug}/` ディレクトリを作成
6. `progress.yml` を初期化
7. Phase 1: 要件定義 を開始

## 使用方法

```
/my-studio:dev <タスク内容>
```

例:
```
/my-studio:dev ユーザー認証機能を追加
/my-studio:dev API のレート制限を実装
```

## 処理フロー

```
ARGUMENTS が指定されている場合:
  → そのままタスクとして使用
  → Slug 生成
  → 開発開始

ARGUMENTS が空の場合:
  → AskUserQuestion でタスク内容を確認
  → Slug 生成
  → 開発開始
```

## 初期化処理

```yaml
# specs/{slug}/progress.yml の初期状態
spec:
  name: "{タスク名}"
  slug: "{slug}"
  created_at: "{ISO8601}"
  updated_at: "{ISO8601}"

status: in_progress
current_phase: requirements

phases:
  requirements:
    status: in_progress
  design:
    status: not_started
  implement:
    status: not_started
  test:
    status: not_started
  complete:
    status: not_started

tasks: []
decisions: []
```

詳細な実行プロトコルは `.claude/skills/my-studio/SKILL.md` を参照してください。
