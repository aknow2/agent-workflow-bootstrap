# agent-workflow-bootstrap

AIコーディングエージェントによる開発ワークフローを、新規または既存プロジェクトへ段階的・安全に導入するためのメタSkill（Agent Skills形式）です。

同梱の **BDD開発スターターセット（7つのSkill + 機能開発Workflow + 進行記録テンプレート）** をユーザー承認のうえで一括展開できるほか、プロジェクト固有のSkill/Workflowを対話形式で一つずつ設計・改訂することにも対応しています。

## 特徴

- **言語・フレームワーク非依存**: 既存のテスト基盤・規約・ブランチ運用を尊重し、無断で上書きしません。
- **人間によるBDD・設計レビューを組み込んだ開発フロー**: AI文書レビューと人間のシナリオ確認を分離し、指摘→修正→影響範囲の再レビュー→再提示のループを明示的に管理します。
- **不要実装・承認範囲超過の抑止**: 設計レビュー・実装・コードレビューの各段階で、本番呼出元の実在確認・既存モデルとの突合・`base..HEAD` 横断重複チェックを行います。
- **複数独立サブエージェントによるコードレビュー**: 実装担当とは独立した読み取り専用サブエージェントによる並列レビューと、一次情報照合に基づく優先度判定（`P0`〜`P3`）を規定しています。
- **条件付き形式検証（TLA+）**: 非同期イベント順序逆転・排他制御・複雑な状態遷移など高リスク設計に対して、TLCによる反例探索を適用できます。
- **承認と進行状態の分離記録**: Skill導入状態（`manifest.json`）と機能開発の進行・承認・検証記録（`runs/<topic>.yaml`）を分けて管理し、会話履歴に依存せず再開できます。

## リポジトリ構成

```text
.
├── SKILL.md                                     # メタSkill本体（調査・承認・展開・対話設計手順）
├── references/
│   ├── bdd-development-workflow.md              # BDD開発Workflowの設計リファレンス
│   └── bdd-run-record-template.yaml             # 進行記録テンプレート（参照用）
└── assets/
    └── bdd-starter/                             # プロジェクトへ展開する汎用スターターセット
        ├── skills/
        │   ├── grill/SKILL.md                   # 要件整理（実ファイル調査＋一問ずつの対話）
        │   ├── specify/SKILL.md                 # BDD仕様・設計（spec/plan/tasks/原本.feature）
        │   ├── document-review/SKILL.md         # AI文書レビュー＋条件付きTLA+反例探索
        │   ├── code-review/SKILL.md             # 複数独立サブエージェントによる静的コードレビュー
        │   ├── verify/SKILL.md                  # タスク検証・最終検証（証拠と未実施の厳密記録）
        │   ├── implement/SKILL.md               # 承認済みBDDに基づく1タスクずつの逐次実装
        │   └── github-pr-delivery/SKILL.md      # GitHub PR作成・更新・UIスクショ添付・CI確認
        ├── workflows/
        │   └── feature-development.md           # 機能開発Workflow定義
        └── templates/
            └── feature-development-run.yaml     # 機能ごとの進行記録テンプレート
```

## インストール

### Skills CLI を使う場合

```bash
npx skills add aknow2/agent-workflow-bootstrap
```

### 手動で配置する場合

このリポジトリをエージェントのSkillディレクトリ（例: `~/.agents/skills/agent-workflow-bootstrap` またはプロジェクトの `.agents/skills/agent-workflow-bootstrap`）へクローンします。

```bash
git clone https://github.com/aknow2/agent-workflow-bootstrap.git ~/.agents/skills/agent-workflow-bootstrap
```

## 使い方

対象プロジェクトを開いた状態で、エージェントへ自然言語で指示します。

### 1. 同梱スターターセットの一括導入

```text
このプロジェクトにAI開発環境を導入して
```
または
```text
BDDのSkillとPR Skill・workflowを一括導入して
```

エージェントがまずリポジトリを読み取り専用で調査し、既存の構成・競合有無・展開ファイル一覧を提示します。承認後に `.agents/skills/`（7つのSkill）と `.agent-workflow/`（`workflows/feature-development.md`, `templates/feature-development-run.yaml`, `manifest.json`, `decisions/bootstrap.md`）へ展開・検証します。

### 2. 個別のSkill / Workflow設計・改訂

```text
Skillを作りたい
```
```text
既存のSkillを改善したい
```

## BDD開発Workflowの概要

```text
要件整理 (grill)
  → BDD設計 (specify)
  → AI文書レビュー (document-review / 条件付きTLA+)
  → 人間のBDD・設計レビュー (指摘→修正→再レビュー→再提示)
  → 設計確定・実装許可
  → 逐次実装・タスク検証 (implement + verify)
  → 並列コードレビュー (code-review)
  → 最終検証 (verify)
  → （明示的な依頼時）PR作成・提出 (github-pr-delivery)
```

## License

MIT License — 詳細は [LICENSE](LICENSE) を参照してください。
