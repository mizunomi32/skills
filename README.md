# skills

mizunomi32 のエージェントスキル集。スキルは `skills/` 配下のバケットフォルダに分類しています。Claude Code のプラグインとして利用できます。

## インストール

Claude Code 内で、このリポジトリをマーケットプレイス（名前: `skills`）として追加し、プラグイン `mizunomi32-skills` をインストールします。

```
/plugin marketplace add mizunomi32/skills
/plugin install mizunomi32-skills@skills
```

インストール後、登録された18スキルが Claude Code で利用可能になります（`engineering` / `productivity` / `misc` バケット）。`personal` と `in-progress` のスキルは配布対象外です。

### 更新

マーケットプレイスのカタログを更新してから、プラグインを最新版に更新します。

```
/plugin marketplace update skills
/plugin update mizunomi32-skills@skills
```

### アンインストール

```
/plugin uninstall mizunomi32-skills@skills
```

### ローカルでの動作確認

リポジトリを clone 済みなら、パスから直接マーケットプレイスを追加できます。

```
claude plugin marketplace add ./
claude plugin install mizunomi32-skills@skills
```

または一時的に読み込んで試すだけなら次のように起動します。

```
claude --plugin-dir /path/to/skills
```

## Engineering

コード作業で日常的に使うスキル。

- **[diagnose](./skills/engineering/diagnose/SKILL.md)** — 難しいバグやパフォーマンス回帰のための規律ある診断ループ: 再現 → 最小化 → 仮説立案 → 計測 → 修正 → 回帰テスト。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)** — 既存のドメインモデルに照らして計画を問い詰め、用語を研ぎ澄まし、`CONTEXT.md` とADRをその場で更新する問い詰めセッション。
- **[triage](./skills/engineering/triage/SKILL.md)** — トリアージロールからなる状態機械を通じてissueをトリアージする。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)** — `CONTEXT.md` のドメイン言語と `docs/adr/` の決定を踏まえ、コードベースの深化の機会を見つける。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)** — 他のengineeringスキルが利用するリポジトリごとの設定（issueトラッカー、トリアージラベルの語彙、ドメインドキュメントの構成）をスキャフォールドする。
- **[tdd](./skills/engineering/tdd/SKILL.md)** — red-green-refactorループによるテスト駆動開発。垂直スライス1つずつで機能を構築したりバグを修正したりする。
- **[to-issues](./skills/engineering/to-issues/SKILL.md)** — あらゆる計画・仕様・PRDを、垂直スライスを使って独立して着手可能なGitHub issueに分解する。
- **[to-prd](./skills/engineering/to-prd/SKILL.md)** — 現在の会話コンテキストをPRDにまとめ、GitHub issueとして提出する。
- **[zoom-out](./skills/engineering/zoom-out/SKILL.md)** — エージェントにズームアウトを指示し、不慣れなコードセクションについてより広いコンテキストや高レベルの視点を示させる。
- **[prototype](./skills/engineering/prototype/SKILL.md)** — 使い捨てのプロトタイプを作って設計を肉付けする。状態やビジネスロジックの問いには実行可能なターミナルアプリを、UIの問いには1つのルートから切り替えられる複数の大胆に異なるUIバリエーションを作る。

## Productivity

コード固有ではない、汎用ワークフローツール。

- **[caveman](./skills/productivity/caveman/SKILL.md)** — 超圧縮コミュニケーションモード。無駄を削りトークン使用量を約75%削減しつつ、技術的正確さを完全に保つ。
- **[grill-me](./skills/productivity/grill-me/SKILL.md)** — 判断ツリーの全分岐が解消されるまで、計画や設計について徹底的に問い詰めてもらう。
- **[handoff](./skills/productivity/handoff/SKILL.md)** — 現在の会話を引き継ぎドキュメントに圧縮し、別のエージェントが作業を続行できるようにする。
- **[write-a-skill](./skills/productivity/write-a-skill/SKILL.md)** — 適切な構造・段階的開示・バンドルされたリソースを備えた新しいスキルを作成する。

## Misc

残しているがほとんど使わないツール。

- **[git-guardrails-claude-code](./skills/misc/git-guardrails-claude-code/SKILL.md)** — 危険な git コマンド (push, reset --hard, clean など) を実行前にブロックする Claude Code フックをセットアップする。
- **[migrate-to-shoehorn](./skills/misc/migrate-to-shoehorn/SKILL.md)** — テストファイルを `as` 型アサーションから @total-typescript/shoehorn へ移行する。
- **[scaffold-exercises](./skills/misc/scaffold-exercises/SKILL.md)** — セクション、問題、解答、解説を含む演習ディレクトリ構造を作成する。
- **[setup-pre-commit](./skills/misc/setup-pre-commit/SKILL.md)** — lint-staged、Prettier、型チェック、テストを含む Husky の pre-commit フックをセットアップする。
