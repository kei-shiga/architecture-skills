# Agent Skills 調査結果

調査日時: 2026-04-20  
調査対象: Cursor (Agent Skills) および Antigravity の Skills 作成方法

---

## 1. Agent Skills とは

Agent Skills は、AIエージェントに専門的な能力を付与するためのオープンスタンダードです。

- **公式仕様サイト**: https://agentskills.io
- **Cursor 公式ドキュメント**: https://cursor.com/docs/skills

Skills は以下の特性を持ちます：

| 特性 | 説明 |
|---|---|
| Portable（ポータブル） | Agent Skills 標準に対応する任意のエージェントで動作する |
| Version-controlled（バージョン管理） | ファイルとしてリポジトリで管理できる |
| Actionable（アクション可能） | スクリプト・テンプレート・参照資料を含められる |
| Progressive（プログレッシブ） | 必要な時だけリソースをロード。コンテキスト効率が高い |

---

## 2. Skill ディレクトリのパス

### 重要：Cursor と Antigravity は同じパスを共有できる

両ツールとも **Agent Skills オープンスタンダード**に対応しているため、
**同一のディレクトリを参照します**。

#### プロジェクトレベル（推奨）

| パス | スコープ | 備考 |
|---|---|---|
| `.agents/skills/` | プロジェクト | **最新の推奨パス** |
| `.cursor/skills/` | プロジェクト | 後方互換性あり |

#### ユーザーレベル（グローバル）

| パス | スコープ | 備考 |
|---|---|---|
| `~/.agents/skills/` | 全プロジェクト共通 | **最新の推奨パス** |
| `~/.cursor/skills/` | 全プロジェクト共通 | 後方互換性あり |

> **補足**: 互換性のため `.claude/skills/`、`.codex/skills/`、  
> `~/.claude/skills/`、`~/.codex/skills/` も参照される。

---

## 3. Skill の構造

各 Skill は **フォルダ単位** で管理します。  
フォルダ内に `SKILL.md` を配置することが必須です。

### 最小構成

```
.agents/
└── skills/
    └── my-skill/       ← スキル名フォルダ（name フィールドと一致させる）
        └── SKILL.md    ← 必須
```

### フル構成

```
.agents/
└── skills/
    └── deploy-app/
        ├── SKILL.md          ← 必須: メタデータ（YAML）+ 指示（Markdown）
        ├── scripts/          ← 任意: エージェントが実行できるスクリプト
        │   ├── deploy.sh
        │   └── validate.py
        ├── references/       ← 任意: オンデマンドで読み込む参照ドキュメント
        │   └── REFERENCE.md
        └── assets/           ← 任意: テンプレート・画像・データ等
            └── config-template.json
```

---

## 4. SKILL.md のフォーマット

```markdown
---
name: my-skill
description: スキルの説明。いつ使うかを明確に書く（エージェントが自動判断に使用）。
license: MIT                     # 任意
compatibility:                   # 任意: 動作環境要件
metadata:                        # 任意: 追加メタデータ（key-value）
  version: "1.0"
disable-model-invocation: false  # true にすると /skill-name でのみ起動
---

# スキル名

エージェントへの詳細な指示。

## When to Use（使用タイミング）

- このスキルを使う状況...
- このスキルが役立つシーン...

## Instructions（手順）

- ステップバイステップの手順
- ドメイン固有の規約
- ベストプラクティス
- 必要であれば ask questions ツールでユーザーに確認すること
```

### Frontmatter フィールド一覧

| フィールド | 必須 | 説明 |
|---|---|---|
| `name` | **必須** | スキルID。小文字・数字・ハイフンのみ。フォルダ名と一致させること |
| `description` | **必須** | スキルの説明と使用タイミング。エージェントの自動判断に使用 |
| `license` | 任意 | ライセンス名またはライセンスファイルへの参照 |
| `compatibility` | 任意 | 動作環境要件（システムパッケージ、ネットワーク等） |
| `metadata` | 任意 | 任意のkey-valueメタデータ |
| `disable-model-invocation` | 任意 | `true` でエージェント自動起動を無効化（スラッシュコマンドのみ） |

---

## 5. スキルの起動方法

| 方法 | 説明 |
|---|---|
| **自動起動** | エージェントがコンテキストを判断して自動的に適用 |
| **手動起動** | チャットで `/スキル名` とタイプして明示的に起動 |

---

## 6. Skills の確認方法（Cursor）

1. Cursor Settings を開く（`Ctrl+Shift+J`）
2. **Rules** へ移動
3. Skills は「**Agent Decides**」セクションに表示される

---

## 7. GitHub からの Skills インストール

1. Cursor Settings → Rules を開く
2. Project Rules セクションで **「Add Rule」** をクリック
3. **「Remote Rule (Github)」** を選択
4. GitHub リポジトリ URL を入力

---

## 8. Rules からの移行（Cursor 2.4+）

チャットで `/migrate-to-skills` コマンドを実行すると、既存の Rules/Commands を Skills へ自動移行できる。

### 移行対象

- **Dynamic rules**: `alwaysApply: false` でグロブパターンなしの Rules → 通常の Skill へ
- **Slash commands**: ユーザー・ワークスペースレベルのコマンド → `disable-model-invocation: true` の Skill へ

### 移行非対象

- `alwaysApply: true` の Rules
- 特定のグロブパターンを持つ Rules
- ユーザー Rules（ファイルシステム外）

---

## 9. Skills の確認方法（Antigravity）

Antigravity には **Skills を一覧表示する専用 UI はありません**。  
スキルはファイルシステムで管理するため、以下のディレクトリを直接確認します。

### 確認するパス

| スコープ | パス |
|---|---|
| プロジェクト | `<プロジェクトルート>/.agents/skills/` |
| グローバル（Windows） | `C:\Users\<ユーザー名>\.gemini\antigravity\skills\` |
| グローバル（Mac/Linux） | `~/.gemini/antigravity/skills/` |

### 確認手順

1. 上記パスのフォルダを開く
2. 各サブフォルダを確認する（各フォルダが1つの Skill）
3. フォルダ内に `SKILL.md` が存在すれば正しくインストールされている

### Skill の動作確認

- 会話開始時に Antigravity が自動的にスキルを検出・ロードする
- チャットで `/` を入力すると利用可能なスキルの一覧が表示される場合がある
- 自然言語でタスクを指示すると、説明文に合致するスキルが自動適用される

---

## 10. Skills のインストール方法（Antigravity）

### 方法 1: 手動インストール（ファイル配置）

最も基本的な方法。スキルフォルダを適切なディレクトリに配置するだけです。

**プロジェクトスコープの場合:**
```
<プロジェクトルート>/.agents/skills/<スキル名>/SKILL.md
```

**グローバルスコープの場合（Windows）:**
```
C:\Users\<ユーザー名>\.gemini\antigravity\skills\<スキル名>\SKILL.md
```

### 方法 2: GitHub リポジトリからクローン

コミュニティが公開している Skills コレクションを利用する方法。

```bash
# グローバルスキルフォルダへ移動
cd C:\Users\<ユーザー名>\.gemini\antigravity\skills\

# リポジトリをクローン（または個別フォルダをコピー）
git clone https://github.com/<リポジトリURL>
```

### 方法 3: npm インストーラーを使用

一部のコレクションは npm ベースのインストーラーを提供しています。

```bash
# 例: Antigravity Awesome Skills の場合
npx install-antigravity-skills
```

### コミュニティ Skills リポジトリ（参考）

| リポジトリ | 内容 |
|---|---|
| `rmyndharis/antigravity-skills` | 汎用スキルコレクション |
| `guanyang/antigravity-skills` | 開発支援スキルコレクション |
| `krishnakanthb13/antigravity_global_skills` | グローバルスキルコレクション |
| `agent-memory-systems/antigravity-awesome-skills` | npm インストーラー付きコレクション |

---

## 11. Skills の起動方法（Antigravity）

| 方法 | 説明 |
|---|---|
| **自動起動** | タスクの内容と `description` が一致するとエージェントが自動適用 |
| **スラッシュコマンド** | チャットで `/スキル名` とタイプして明示的に起動 |
| **自然言語** | 「〇〇スキルを使って」と明示的に指示する |

---

## 12. 参考リンク

- Agent Skills 公式: https://agentskills.io
- Cursor 公式ドキュメント: https://cursor.com/docs/skills
- Quickstart: https://agentskills.io/skill-creation/quickstart
- Best practices: https://agentskills.io/skill-creation/best-practices
