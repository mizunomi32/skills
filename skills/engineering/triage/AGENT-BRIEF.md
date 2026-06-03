# エージェントブリーフの書き方

エージェントブリーフとは、issueが `ready-for-agent` に移るときにGitHub issueへ投稿される構造化されたコメントです。これはAFKエージェントが作業の拠り所とする、権威ある仕様です。元のissue本文と議論はコンテキストであり、エージェントブリーフが契約です。

## 原則

### 正確さよりも耐久性

issueは数日から数週間 `ready-for-agent` に留まることがあります。その間にコードベースは変化します。ファイルがリネーム・移動・リファクタされても有用であり続けるようにブリーフを書きます。

- **すべき**: インターフェース、型、振る舞いの契約を記述する
- **すべき**: エージェントが探したり変更したりすべき具体的な型、関数シグネチャ、設定の形状を挙げる
- **すべきでない**: ファイルパスを参照する — 陳腐化する
- **すべきでない**: 行番号を参照する
- **すべきでない**: 現在の実装構造がそのまま残ると仮定する

### 手順ではなく振る舞いで

**どう** 実装するかではなく、システムが **何を** すべきかを記述します。エージェントはコードベースを新たに調査し、自分で実装上の判断をします。

- **良い:** "The `SkillConfig` type should accept an optional `schedule` field of type `CronExpression`"
- **悪い:** "Open src/types/skill.ts and add a schedule field on line 42"
- **良い:** "When a user runs `/triage` with no arguments, they should see a summary of issues needing attention"
- **悪い:** "Add a switch statement in the main handler function"

### 完全な受け入れ基準

エージェントは、いつ完了したかを知る必要があります。すべてのエージェントブリーフには、具体的でテスト可能な受け入れ基準が必要です。各基準は独立して検証可能であるべきです。

- **良い:** "Running `gh issue list --label needs-triage` returns issues that have been through initial classification"
- **悪い:** "Triage should work correctly"

### 明示的なスコープ境界

スコープ外を明示します。これにより、エージェントが過剰実装したり、隣接機能について勝手な仮定を置いたりするのを防げます。

## テンプレート

```markdown
## Agent Brief

**Category:** bug / enhancement
**Summary:** one-line description of what needs to happen

**Current behavior:**
Describe what happens now. For bugs, this is the broken behavior.
For enhancements, this is the status quo the feature builds on.

**Desired behavior:**
Describe what should happen after the agent's work is complete.
Be specific about edge cases and error conditions.

**Key interfaces:**
- `TypeName` — what needs to change and why
- `functionName()` return type — what it currently returns vs what it should return
- Config shape — any new configuration options needed

**Acceptance criteria:**
- [ ] Specific, testable criterion 1
- [ ] Specific, testable criterion 2
- [ ] Specific, testable criterion 3

**Out of scope:**
- Thing that should NOT be changed or addressed in this issue
- Adjacent feature that might seem related but is separate
```

## 例

### 良いエージェントブリーフ（bug）

```markdown
## Agent Brief

**Category:** bug
**Summary:** Skill description truncation drops mid-word, producing broken output

**Current behavior:**
When a skill description exceeds 1024 characters, it is truncated at exactly
1024 characters regardless of word boundaries. This produces descriptions
that end mid-word (e.g. "Use when the user wants to confi").

**Desired behavior:**
Truncation should break at the last word boundary before 1024 characters
and append "..." to indicate truncation.

**Key interfaces:**
- The `SkillMetadata` type's `description` field — no type change needed,
  but the validation/processing logic that populates it needs to respect
  word boundaries
- Any function that reads SKILL.md frontmatter and extracts the description

**Acceptance criteria:**
- [ ] Descriptions under 1024 chars are unchanged
- [ ] Descriptions over 1024 chars are truncated at the last word boundary
      before 1024 chars
- [ ] Truncated descriptions end with "..."
- [ ] The total length including "..." does not exceed 1024 chars

**Out of scope:**
- Changing the 1024 char limit itself
- Multi-line description support
```

### 良いエージェントブリーフ（enhancement）

```markdown
## Agent Brief

**Category:** enhancement
**Summary:** Add `.out-of-scope/` directory support for tracking rejected feature requests

**Current behavior:**
When a feature request is rejected, the issue is closed with a `wontfix` label
and a comment. There is no persistent record of the decision or reasoning.
Future similar requests require the maintainer to recall or search for the
prior discussion.

**Desired behavior:**
Rejected feature requests should be documented in `.out-of-scope/<concept>.md`
files that capture the decision, reasoning, and links to all issues that
requested the feature. When triaging new issues, these files should be
checked for matches.

**Key interfaces:**
- Markdown file format in `.out-of-scope/` — each file should have a
  `# Concept Name` heading, a `**Decision:**` line, a `**Reason:**` line,
  and a `**Prior requests:**` list with issue links
- The triage workflow should read all `.out-of-scope/*.md` files early
  and match incoming issues against them by concept similarity

**Acceptance criteria:**
- [ ] Closing a feature as wontfix creates/updates a file in `.out-of-scope/`
- [ ] The file includes the decision, reasoning, and link to the closed issue
- [ ] If a matching `.out-of-scope/` file already exists, the new issue is
      appended to its "Prior requests" list rather than creating a duplicate
- [ ] During triage, existing `.out-of-scope/` files are checked and surfaced
      when a new issue matches a prior rejection

**Out of scope:**
- Automated matching (human confirms the match)
- Reopening previously rejected features
- Bug reports (only enhancement rejections go to `.out-of-scope/`)
```

### 悪いエージェントブリーフ

```markdown
## Agent Brief

**Summary:** Fix the triage bug

**What to do:**
The triage thing is broken. Look at the main file and fix it.
The function around line 150 has the issue.

**Files to change:**
- src/triage/handler.ts (line 150)
- src/types.ts (line 42)
```

これが悪い理由:
- カテゴリがない
- 説明が曖昧（"the triage thing is broken"）
- 陳腐化するファイルパスと行番号を参照している
- 受け入れ基準がない
- スコープ境界がない
- 現在と望ましい振る舞いの記述がない
