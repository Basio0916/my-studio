---
name: my-studio:resume
description: 中断したSpecを再開します。
---

# /my-studio:resume - 開発再開

このコマンドは中断した開発を再開します。

## 使用方法

```
/my-studio:resume <slug>
/my-studio:resume          # slug省略時は選択UI
```

例:
```
/my-studio:resume session-recovery
/my-studio:resume user-authentication
/my-studio:resume          # 仕掛中から選択
```

## 処理フロー

### ARGUMENTS（slug）が指定されている場合

```
1. .claude/skills/my-studio/specs/{slug}/progress.yml を Read で読み込む
2. 存在しない場合はエラーを表示
3. 存在する場合:
   a. current_phase を確認
   b. 完了済みフェーズの Spec ファイル（*.md）を読み込む
   c. 復帰サマリーを表示
   d. .claude/skills/my-studio/SKILL.md を読み込み、current_phase から処理を再開
```

### ARGUMENTS（slug）が省略された場合

```
1. Glob(".claude/skills/my-studio/specs/*/progress.yml") で全Specを取得
2. 各 progress.yml を Read で読み込む
3. status が "in_progress" のものをフィルタ
4. 仕掛中のSpecがない場合:
   → "仕掛中のSpecがありません。/my-studio:dev で新規開発を開始してください。" と表示
5. 仕掛中のSpecがある場合:
   → AskUserQuestion で選択させる

AskUserQuestion({
  questions: [{
    question: "再開するSpecを選択してください",
    header: "Spec選択",
    options: [
      { label: "{slug1}", description: "{name1} - {current_phase}フェーズ" },
      { label: "{slug2}", description: "{name2} - {current_phase}フェーズ" },
      ...
    ],
    multiSelect: false
  }]
})

6. 選択されたSlugで復帰処理を実行
```

## 復帰サマリー表示

```markdown
## 🔄 Spec復帰: {spec.name}

### 進捗状況
- **Slug**: {slug}
- **現在フェーズ**: {current_phase}
- **ステータス**: {status}

### 完了済みフェーズ
- requirements: ✅
- design: ✅
- implement: 🔄 (3/5 タスク完了)

### 未完了タスク（implementフェーズの場合）
| タスクID | タスク名 | ステータス |
|---------|---------|----------|
| T-04 | xxx | not_started |
| T-05 | xxx | not_started |

{current_phase} フェーズを続行します。
```

## 復帰後の処理

1. **フェーズ途中の場合**: そのフェーズの続きから
2. **implementフェーズの場合**:
   - tasks[].status を確認
   - "completed" でないタスクのみ実行
3. **承認待ちの場合**: 承認ゲートから再開

詳細な実行プロトコルは `.claude/skills/my-studio/SKILL.md` を参照してください。
