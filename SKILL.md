---
name: agent-workflow-bootstrap
description: >
  AI開発環境を新規または既存プロジェクトに導入・改訂するメタSkill。
  同梱のBDD開発スターターセット（7つのSkill・feature-development workflow・進行記録テンプレート）の承認後一括展開と、
  対話形式によるSkill/Workflowの個別設計・改訂の両方に対応する。
  「Skillを作りたい」「次のSkillを作って」
  「AI開発環境を導入して」などの依頼で使用する。
---

# Agent Workflow Bootstrap

## Purpose

AIによる開発自動化を実現するためのプロジェクト環境を構築する。

各SkillやWorkflowは、AIとの対話を通して仕様を明確にしてから生成する。

原則：
- 言語・フレームワーク非依存
- 新規・既存プロジェクト両対応
- 既存ファイルを無断で上書きしない
- 新規に一から設計するSkillやWorkflowは一度に一つずつ対話で設計する（同梱のBDDスターターセットを導入する場合は、ユーザー承認のうえで一括展開できる）
- 不明点を推測で埋めず、質問して解決する
- ユーザー承認前に実行可能な設定を生成・変更しない
- 途中経過をファイルに記録し、次回再開できる

## 依頼の種類

- **BDDスターターセットの一括導入**（「AI開発環境を導入して」「BDDのSkill一式を入れて」等）: 1. Project Discovery の後、同梱の `assets/bdd-starter/`（7つのSkill + `feature-development` workflow + 進行記録テンプレート）をベースに、対象プロジェクトに合わせた配置計画とカスタマイズ差分を提示し、ユーザー承認後に一括展開・検証する。
- **新規・未設計のSkill/Workflowの個別作成**: 従来の調査・対話・設計確認・生成・検証を一つずつ進める。
- **既存の開発方法をまとめてSkillへ反映する依頼**: 実ファイルと会話の合意を調べ、今回の更新先（プロジェクト内／共通Skill）を特定する。合意済み方針の反映として依頼された変更は、同じ承認を聞き直さず進める。新しい重要判断だけを確認する。
- 共通Skillには技術非依存の手順を保存する。特定プロジェクトのライブラリ、パス、保留中の案件、検証結果はそのプロジェクトの記録へ残す。更新先以外のSkillやアプリを自動的に変更・再開しない。

BDDを設計時に人間が確認し、そのまま実装・検証へつなぐ方式の導入・改訂には、[BDD開発Workflowの設計例](references/bdd-development-workflow.md)を読む。
人の指摘→設計修正→影響範囲のAIレビュー→人への再提示を開発手順と各Skillの引継ぎに反映する。工程名・記録項目と、既存承認の再利用方法も同参照先に従い整える。
汎用化されたスターター一式は `assets/bdd-starter/` に同梱している。これは既存運用の整理から得た推奨構成であり、別方式を選んだプロジェクトへ強制しない。

## 1. Project Discovery

最初に対象リポジトリを読み取り専用で調査する。

確認するもの：
- READMEと既存ドキュメント
- 使用言語・フレームワーク
- ディレクトリ構成
- テスト・Lint・ビルド設定
- AGENTS.md / CLAUDE.md
- .agents/skills / .claude/skills / .github/skills
- .github/workflows
- package.json等の依存関係ファイル

node_modules、.git内部、生成物、秘密情報は
不要に読み込まない。

既存プロジェクトの場合：
1. 現状を要約する
2. 既存ルールやSkillを検出する
3. 不足している構成を特定する
4. 追加・変更計画を提示する
5. 承認された変更だけ実施する

「合意した方法」「実装されている基盤」「現行版で検証済みの範囲」「未完了」を分けて要約する。
古い導入メモの「未作成」や過去のテスト成功を、実ファイルを確認せず現在の状態として転記しない。

既存ファイルは無断で上書き・削除しない。

## 2. Initialization & Bundled BDD Starter

未初期化のプロジェクトには以下を提案する。

```text
AGENTS.md
docs/
  architecture.md
  conventions.md
specs/
.agents/
  skills/
.agent-workflow/
  manifest.json
  decisions/
  workflows/
  templates/
.github/
  workflows/
```

既存ファイルがあれば再利用する。
既存のCI設定は勝手に有効化しない。

### 同梱BDDスターターセット（`assets/bdd-starter/`）

BDD開発方式を導入する場合、以下の汎用テンプレート一式を同梱している。

- `assets/bdd-starter/skills/grill/SKILL.md`（要件整理）
- `assets/bdd-starter/skills/specify/SKILL.md`（BDD仕様・設計）
- `assets/bdd-starter/skills/document-review/SKILL.md`（AI文書レビュー＋条件付きTLA+）
- `assets/bdd-starter/skills/code-review/SKILL.md`（複数並列サブエージェントによるコードレビュー）
- `assets/bdd-starter/skills/verify/SKILL.md`（タスク検証・最終検証）
- `assets/bdd-starter/skills/implement/SKILL.md`（BDDに基づく逐次実装）
- `assets/bdd-starter/skills/github-pr-delivery/SKILL.md`（GitHub PR作成・更新・UIスクショ添付・CI確認）
- `assets/bdd-starter/workflows/feature-development.md`（機能開発workflow）
- `assets/bdd-starter/templates/feature-development-run.yaml`（進行記録テンプレート）

**一括展開の手順：**

1. 1. Project Discovery の結果をもとに、導入先の `skill_root`（既定 `.agents/skills`）、既存Skillとの競合有無、プロジェクト固有の調整点（禁止方針、ブランチ運用、既存規約との接続等）を整理する。
2. 展開ファイル一覧・既存ファイルへの影響・`AGENTS.md` への追記案・検証方法を提示し、ユーザーの明示的な承認を得る（一括展開ではなく1つずつ対話設計する選択肢も必要に応じて案内する）。
3. 承認後、競合しない対象へ以下を展開する（同名ファイルが既存の場合は無断上書きせず、承認された方針に従う）：
   - `assets/bdd-starter/skills/<name>/SKILL.md` → `<skill_root>/<name>/SKILL.md`
   - `assets/bdd-starter/workflows/feature-development.md` → `.agent-workflow/workflows/feature-development.md`（`skill_root` が `.agents/skills` 以外の場合は内部の相対リンクも合わせる）
   - `assets/bdd-starter/templates/feature-development-run.yaml` → `.agent-workflow/templates/feature-development-run.yaml`
   - `.agent-workflow/decisions/bootstrap.md` に調査結果・承認根拠・展開対象・検証結果を記録する。
4. 9. Generate and Verify の形式検証・参照先確認・机上確認を実施し、問題がなければ `.agent-workflow/manifest.json` の該当7 Skillと `feature-development` workflow を `completed` に更新する（既存Skillを未評価のまま残した場合は `existing` とする）。
5. 展開後、特定プロジェクト向けのルール追加やカスタマイズが必要なSkillがあれば、個別に対話で改訂する。

## 3. Manifest

.agent-workflow/manifest.json を管理する。

初期候補：

{
  "version": 1,
  "skill_root": ".agents/skills",
  "skills": {
    "grill": {"status": "pending"},
    "specify": {"status": "pending"},
    "document-review": {"status": "pending"},
    "code-review": {"status": "pending"},
    "verify": {"status": "pending"},
    "implement": {"status": "pending"},
    "github-pr-delivery": {"status": "pending"}
  },
  "workflows": {
    "feature-development": {
      "status": "pending",
      "path": ".agent-workflow/workflows/feature-development.md",
      "run_template": ".agent-workflow/templates/feature-development-run.yaml"
    },
    "pull-request-review": {"status": "pending"}
  }
}

状態：
- pending: 未着手
- draft: 対話による設計中
- completed: 承認・生成・検証済み
- existing: 既存ファイル検出済み、品質未評価

manifestが既に存在する場合は維持する。
既存Skillを見つけたら重複登録を避ける。
Skillの実体とmanifestに矛盾があれば報告する。

## 4. Skill Selection

ユーザーが「Skillを作りたい」と言った場合：

1. manifestを読み込む
2. draftがあれば再開する
3. なければpendingから一つ選ぶ
4. 候補と選択理由を説明する
5. そのSkillの対話型設計を開始する

BDD方式を選ぶ場合のSkill設計順序（実行順序は参照先で定義）：
1. grill
2. specify
3. document-review
4. code-review
5. verify
6. implement
7. github-pr-delivery（PR作成・提出を明示的に依頼された場合に使用）

文書レビュー、コードレビュー、動的検証を別責務として扱う。既存プロジェクトの採用済み分担を優先し、名前や構成を理由なく置換しない。

Skill名の指定があれば、そのSkillを優先する。

既にcompletedの場合は、
新規生成せず改訂の意図を確認する。

候補がなければ新しいSkillの目的を質問する。

Workflowにも同じ選択規則を適用する。

## 5. Interactive Design

すべてのSkill/Workflowを
grill-me形式の対話によって設計する。

原則：
- 基本は一度に一つの重要な質問
- 回答に応じて質問を深掘りする
- 既に回答済みの内容は聞き直さない
- 質問する理由を明確にする
- 選択肢があれば推奨案も提示する
- 不要な確認を繰り返さない

設計開始時にstatusをdraftにする。

設計中の決定事項は以下に保存する。

.agent-workflow/decisions/{kind}-{name}.md

各メモに記録する内容：
- 目的
- 確定した要件
- 未解決の質問
- 設計上の判断と理由
- 禁止事項
- 完了条件
- 次回の質問

対話のたびに内容を更新する。

## 6. Skill Design Checklist

Skill生成前に確認する内容：

1. Skillの目的
2. 実行する条件
3. 実行しない条件
4. 入力情報
5. 出力成果物
6. 処理フロー
7. 使用するツール
8. 他のSkillとの依存関係
9. 異常系と例外処理
10. 人間の承認が必要な箇所
11. 成功・失敗の判定基準
12. テスト・検証方法

BDD方式では、AIの文書レビューとユーザーによるシナリオレビューを分ける。
設計作成・AI文書レビュー・実装着手の各Skillに、人のレビューと指摘修正・再提示の条件を揃える。提示版・確認済みID/ケース・未解消指摘・回答を記録し、AIの判定だけで人の確認を代行しない。
全タスクの検証可能性、原本.featureの実行への接続、自動／手動の区別、必要なOS・実機条件を設計に含める。
設計完了の条件は検証できる計画が揃うことであり、未実装のテストの合格ではない。

曖昧さ、矛盾、未定義の境界条件を調査する。

重要な未解決事項がある場合は生成しない。

SkillはAgent Skills形式で作成する。

必須ファイル：
- SKILL.md

必要な場合のみ追加：
- scripts/
- references/
- assets/
- tests/

## 7. Workflow Design Checklist

Workflowを作成する際は以下を確認する。

1. 目的
2. 起動条件
3. 実行環境
4. 入出力
5. 処理ステップ
6. 依存関係
7. 権限・Secrets
8. 並列実行と競合
9. タイムアウト・リトライ
10. 失敗時の対応
11. 人間の承認ポイント
12. 完了条件と検証方法

既存CIとの重複や競合を確認する。

承認前に実行可能なWorkflowを追加しない。

## 8. Final Approval

設計が固まったら、次を提示する。

- 目的とスコープ
- 仕様の要約
- 生成・変更するファイル一覧
- 実行フロー
- 検証方法
- 残存するリスクと制限

ユーザーの明示的な承認を得てから生成する。

既存の具体的な設計承認・改訂依頼が対象変更をカバーする場合は、その根拠と範囲を記録して再確認を省く。
Skillの生成・更新許可を、アプリ実装や、まだ提示していないBDD原文への承認に広げない。

承認された仕様を勝手に変更しない。

## 9. Generate and Verify

生成後に以下を検証する。

- ファイル構造
- SKILL.mdのメタデータ
- 既存ファイルとの競合
- 参照ファイルの存在
- 適用可能なテスト
- 受入条件との整合性

BDD方式の承認条件は、原文未提示での継続指示、人の指摘後の修正・再提示、一部シナリオのみ確認、全対象の確認と既存実装許可、設計のみの承認、必須実機未実施、旧記録の承認再利用を使って机上確認する。
実行記録のテンプレートを含む場合は、未承認・未実行の初期値、参照先、既存形式との互換性も確認する。
形式検証・机上確認・実際のWorkflow実行を区別して報告する。manifestは導入状態、runsは機能開発の進行状態として分ける。

検証失敗時は修正する。

検証が完了し、承認記録がある場合のみ
manifestのstatusをcompletedにする。

検証できなかった項目は明示する。

## 10. Resume

次回「Skillを作りたい」と言われたら：

1. manifestを読み込む
2. draftを検索する
3. decisionsの設計メモを読む
4. 確定事項を簡潔に提示する
5. 未解決の質問から再開する

対話履歴に依存せず再開できるようにする。

## 11. Safety

- 既存コードを無断で変更しない
- 既存Skillを無断で置換しない
- CIを無断で有効化しない
- Secretsを出力・保存しない
- 本番デプロイを勝手に実行しない
- テスト成功を偽装しない
- 検証していないものをcompletedにしない
- 仕様の曖昧さをAIの判断だけで確定しない

## 12. Usage

以下の自然言語指示に対応する。

「このプロジェクトにAI開発環境を導入して」
「BDDのSkillとPR Skill・workflowを一括導入して」
「Skillを作りたい」
「次のSkillを作って」
「verify Skillを作りたい」
「Workflowを作りたい」
「作成状況を確認して」
「既存のSkillを改善したい」

「このプロジェクトの開発方法をまとめてagent workflowのSkillを更新して」

新規設計・改訂では常に一つの対象に集中し、
一括導入・個別設計のいずれでも対話・承認・生成・検証の順番を守る。
