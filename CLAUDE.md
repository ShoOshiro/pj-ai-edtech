# pj-oshietech-ai プロジェクト共通ルール

## プロジェクト概要

AI領域における人材育成を目的としたプロジェクトです。
研修用の教材を体系的に作成し、組織全体のAIリテラシー向上を支援します。

---

## プロジェクト推進の3層構造

このプロジェクトは以下の3層で推進します。各層にスキルが対応しています。

```
Layer 1: 企画
  → プロジェクトの目的・体制・スケジュール・成果物を対話で整理し文書化する

Layer 2: タスク化
  → 企画書をもとに、やるべきことを洗い出し・優先順位付け・管理する

Layer 3: 実行
  → タスク一覧の各タスクを対応スキルで実行し、成果物を出力する
```

---

## スキル一覧

### Layer 1: 企画

| スキル | 役割 | 呼び出し方 |
|--------|------|-----------|
| `project-plan` | プロジェクト企画書の作成・更新 | `/project-plan` |

### Layer 2: タスク化

| スキル | 役割 | 呼び出し方 |
|--------|------|-----------|
| `task-breakdown` | タスクの洗い出し・管理 | `/task-breakdown` |

### Layer 3: 実行

| スキル | 役割 | 呼び出し方 |
|--------|------|-----------|
| `plan-structure` | 全体計画の立案・カリキュラム設計 | `/plan-structure` |
| `research-tech-news` | AI技術・トレンドの調査・情報収集 | `/research-tech-news` |
| `create-content` | 研修教材・コンテンツの作成 | `/create-content` |
| `create-slide-prompt` | 教材からスライド生成ツール用プロンプトを作成 | `/create-slide-prompt` |

---

## スキル連携フロー

```
/project-plan（企画書を作成）
    ↓  project/charter/ に保存
/task-breakdown（タスクを洗い出し）
    ↓  project/tasks/ に保存
/plan-structure・/research-tech-news・/create-content（各タスクを実行）
    ↓  output/ に成果物を保存
/create-slide-prompt（教材からスライドプロンプトを生成）
    ↓  output/slide-prompts/ に保存
```

---

## ディレクトリ構成

```
pj-oshietech-ai/
├── CLAUDE.md                        ← 本ファイル（共通ルール）
├── .claude/
│   └── skills/
│       ├── project-plan/            ← Layer 1: 企画スキル
│       │   ├── SKILL.md
│       │   └── templates/
│       │       └── charter-template.md
│       ├── task-breakdown/          ← Layer 2: タスク化スキル
│       │   ├── SKILL.md
│       │   └── templates/
│       │       └── task-list-template.md
│       ├── plan-structure/          ← Layer 3: 全体計画スキル
│       ├── research-tech-news/      ← Layer 3: 調査スキル
│       ├── create-content/         ← Layer 3: コンテンツ作成スキル
│       └── create-slide-prompt/    ← Layer 3: スライドプロンプト生成スキル
├── project/                         ← プロジェクト管理ドキュメント
│   ├── charter/                     ← 企画書
│   └── tasks/                       ← タスク一覧
└── output/                          ← 実行成果物
    ├── plans/                       ← 全体計画書・カリキュラム
    ├── research/                    ← 調査レポート
    ├── contents/                    ← 研修教材・コンテンツ
    └── slide-prompts/               ← スライド生成ツール用プロンプト
```

---

## 出力先ルール

| 成果物の種類 | 出力先 |
|-------------|--------|
| 企画書 | `project/charter/` |
| タスク一覧 | `project/tasks/` |
| 全体計画書・カリキュラム | `output/plans/` |
| 調査レポート | `output/research/` |
| 研修教材・コンテンツ | `output/contents/` |
| スライド生成プロンプト | `output/slide-prompts/` |

---

## 共通ルール

### ファイル命名規則

#### output/ 配下の成果物

| 種別 | 命名規則 | 例 |
|------|---------|-----|
| コンテンツ教材 | `p<N>-c<M>_<テーマ名>.md` | `p1-c1_why-ai-now.md` |
| スライドプロンプト | `p<N>-c<M>_<テーマ名>-slide-prompt.md` | `p1-c1_why-ai-now-slide-prompt.md` |
| カリキュラム計画書 | `oshietech-curriculum.md`（固定・日付なし） | `oshietech-curriculum.md` |
| リサーチレポート | `YYYY-MM-DD_<テーマ名>.md` | `2026-02-24_ai-news-digest.md` |

> - `<N>` = フェーズ番号（1 / 2 / 3）
> - `<M>` = フェーズ内のコンテンツ番号（1 / 2 / 3 ...）
> - 対象レベル（beginner / intermediate / advanced）はファイル名に含めず、ファイル内部の「## 基本情報」に記載する
> - リサーチレポートは週次ニュースなど日付が識別子として機能するため、日付プレフィックスを維持する

#### project/ 配下のプロジェクト管理ドキュメント

- `<プロジェクト名>-<種別>.md` 形式（日付なし固定名）
- 例: `oshietech-charter.md` / `oshietech-tasks.md`
- 随時更新される生きたドキュメントのため日付は不要。作成日・更新日はファイル内部の「## 基本情報」に記載する

### 記述言語
- 原則として **日本語** で記述する
- コードサンプルのコメントは日本語を推奨

### 教材作成の基本方針
1. **対象者レベルを必ず明記する**（初級 / 中級 / 上級）
2. **学習目標を冒頭に記載する**
3. **実践的な演習やハンズオンを含める**
4. 教材テンプレートは `.claude/skills/create-content/templates/content-template.md` を使用する

---

## 対象者レベル定義

| レベル | 定義 |
|--------|------|
| 初級 | AIの基礎知識がない、またはほとんどない方 |
| 中級 | AIの概念を理解しており、ツール活用経験がある方 |
| 上級 | AIの開発・応用ができる方、技術的な深掘りを求める方 |
