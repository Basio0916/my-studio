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
4. **pending_merge状態のタスクがある場合**: マージ確認後に後処理

詳細な実行プロトコルは `.claude/skills/my-studio/SKILL.md` を参照してください。

---

## PRモード: pending_merge 状態の処理

PRモード（`config.yml` の `git.merge_mode: pr`）で作成されたPRのマージ待ち処理。

### 検出

```
1. progress.yml の tasks[] を確認
2. status == "pending_merge" のタスクを検出
3. pending_merge タスクがある場合、マージ確認フローを実行
```

### マージ確認フロー

```markdown
## 🔀 PRマージ確認

以下のタスクがマージ待ち状態です:

| タスクID | タスク名 | PR URL | ステータス |
|---------|---------|--------|----------|
| T-01 | xxx | {pr_url} | pending_merge |
```

```bash
# 各 pending_merge タスクに対して:

# 1. PRの状態を確認
gh pr view {PR_NUMBER} --json state,mergedAt

# 2. 状態に応じた処理
if state == "MERGED":
    # マージ済み → 後処理実行
    echo "✅ {task_id} はマージ済みです。後処理を実行します。"

    # メインリポジトリに戻る
    cd {main_repo_path}

    # worktree削除
    git worktree remove .worktree/{task_slug}

    # ローカルブランチ削除（存在する場合）
    git branch -d feature/{task_slug} 2>/dev/null || true

    # progress.yml 更新
    tasks[{task_id}].status = "completed"
    tasks[{task_id}].merged = true
    tasks[{task_id}].merged_at = "{mergedAt}"

elif state == "OPEN":
    # まだオープン → スキップ
    echo "⏳ {task_id} のPRはまだオープンです。マージ後に再度 /my-studio:resume を実行してください。"

elif state == "CLOSED":
    # マージせずクローズ → ユーザーに確認
    AskUserQuestion({
      questions: [{
        question: "{task_id} のPRはマージせずにクローズされました。どうしますか？",
        header: "PR処理",
        options: [
          { label: "worktreeを削除", description: "タスクを破棄してworktreeを削除" },
          { label: "worktreeを残す", description: "worktreeを残して手動対応" }
        ]
      }]
    })
```

### 後処理完了後

```markdown
## ✅ PRマージ後処理完了

| タスクID | タスク名 | 結果 |
|---------|---------|------|
| T-01 | xxx | ✅ completed |
| T-02 | xxx | ⏳ pending_merge（PRオープン中） |

{完了タスク数}/{全タスク数} のタスクが完了しました。

### 次のステップ
- 全タスク完了: 次のフェーズに進みます
- 未完了あり: 残りのPRをマージ後、再度 /my-studio:resume を実行してください
```
