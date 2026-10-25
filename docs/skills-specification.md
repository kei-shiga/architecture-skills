# Skills 仕様 - C# + ASP.NET/Hosting + React アーキテクチャ定義・開発支援

---

## 概要

C# + ASP.NET（または Hosting Service）+ React 構成のプロジェクトにおいて、
以下を実現する Skills を作成する。

1. **セットアップ Skill**: 対話でアーキテクチャ・規約を確定し、設定ファイルへ保存する
2. **開発 Skills**: 保存された設定を前提に、各開発タスクを支援する。

```
<プロジェクトルート>/
├── .agents/
│   └── skills/
│       ├── architecture/                ← グループ: アーキテクチャ定義（手動起動）
│       │   ├── setup-project/           セットアップ（対話で確定・保存）
│       │   │   └── SKILL.md
│       │   └── update-project/          設定の変更・追記
│       │       └── SKILL.md
│       ├── backend/                     ← グループ: バックエンド実装支援（自動起動）
│       │   ├── add-feature/             機能追加（汎用）
│       │   │   ├── SKILL.md
│       │   │   └── references/
│       │   │       └── patterns.md
│       │   ├── create-api/              APIエンドポイント作成
│       │   │   └── SKILL.md
│       │   └── create-usecase/          ユースケース / サービス層作成
│       │       └── SKILL.md
│       ├── frontend/                    ← グループ: フロントエンド実装支援（自動起動）
│       │   ├── add-component/           コンポーネント追加
│       │   │   ├── SKILL.md
│       │   │   └── references/
│       │   │       └── patterns.md
│       │   ├── add-page/                ページ追加
│       │   │   └── SKILL.md
│       │   └── add-api-client/          APIクライアント追加
│       │       └── SKILL.md
│       ├── docs/                        ← グループ: ドキュメント整合（手動起動）
│       │   ├── spec-to-code/            仕様書 → 実装の差分補完
│       │   │   └── SKILL.md
│       │   └── code-to-spec/            実装 → 仕様書への反映
│       │       └── SKILL.md
│       ├── test/                        ← グループ: テスト支援（自動起動）
│       │   ├── test-backend/            C# テスト生成
│       │   │   └── SKILL.md
│       │   └── test-frontend/           React テスト生成
│       │       └── SKILL.md
│       └── review/                      ← グループ: コードレビュー（自動 or 手動）
│           ├── review-backend/          バックエンドレビュー
│           │   └── SKILL.md
│           └── review-frontend/         フロントエンドレビュー
│               └── SKILL.md
│
└── docs/
    ├── skills-specification.md          ← 本ファイル
    ├── research/
    │   └── agent-skills-research.md
    └── architecture/
        ├── project-config.md            ← 技術スタック・規約設定（setup-project が生成）
        ├── backend-layers.md            ← バックエンド レイヤー・ステレオタイプ定義（setup-project が生成）
        └── frontend-layers.md           ← フロントエンド レイヤー・ステレオタイプ定義（setup-project が生成）
```

---

## 設定ファイル群の構成

`setup-project` Skill は以下3ファイルを生成する。すべての開発 Skills はこれらを参照する。

| ファイル | 内容 |
|---|---|
| `docs/architecture/project-config.md` | 技術スタック・規約・テスト設定など「何を使うか」 |
| `docs/architecture/backend-layers.md` | レイヤー名・ステレオタイプ・命名規則・パスなど「どう構成するか」 |  
| `docs/architecture/frontend-layers.md` | フォルダ構造・ステレオタイプ・命名規則など「どう構成するか」 |

---

## 設定ファイル仕様（`docs/architecture/project-config.md`）

「何を使うか」の設定。フレームワーク・ツール・規約レベルの情報。

```markdown
# プロジェクト設定

## バックエンド

- **フレームワーク**: ASP.NET Core Web API / Minimal API / Worker Service
- **言語バージョン**: C# 14 / .NET 10 など
- **プロジェクト構成**: Clean Architecture / Vertical Slice / Layered Architecture など
- **データアクセス**: EF Core / Dapper / なし
- **認証方式**: JWT / Cookie / Entra ID / なし

## フロントエンド

- **フレームワーク**: Vite + React / Next.js
- **言語**: TypeScript / JavaScript
- **スタイリング**: CSS Modules / Tailwind CSS / MUI など
- **状態管理**: Zustand / Redux / Context API / なし

## プロジェクト構成

- **ソリューション名**: MyProject
- **ディレクトリ構造**:
  - バックエンド: `src/Backend/`
  - フロントエンド: `src/Frontend/`

## コーディング規約

- **命名規則（バックエンド）**: PascalCase（クラス）/ camelCase（変数）
- **命名規則（フロントエンド）**: PascalCase（コンポーネント）/ camelCase（変数）
- **コメント言語**: 日本語 / 英語

## テスト

- **バックエンド**: xUnit / NUnit / MSTest
- **フロントエンド**: Vitest / Jest
- **カバレッジレベル**: C0（ステートメント）/ C1（ブランチ）/ C2（条件）
- **カバレッジ目標値**: 80% など（数値目標、「なし」も可）
- **対象スコープ**: ユニットテストのみ / 統合テスト含む / E2E含む

## その他

- **コンテナ**: Docker使用 / 不使用
- **CI/CD**: GitHub Actions / なし
```

---

## レイヤー定義ファイル仕様（`docs/architecture/backend-layers.md`）

「どう構成するか」の定義。レイヤー名・ステレオタイプ・命名規則・配置パスを記載する。

```markdown
# バックエンド レイヤー定義

## レイヤー構成

| レイヤー名 | 別名（参考） | 役割 | 配置パス |
|---|---|---|---|
| Domain | Core | エンティティ・値オブジェクト・ドメインサービス | `src/Backend/Domain/` |
| Application | UseCase | ユースケース・DTOs・インターフェース定義 | `src/Backend/Application/` |
| Infrastructure | Repository / Persistence | DBアクセス・外部API・EF Core実装 | `src/Backend/Infrastructure/` |
| Presentation | Api / WebApi | Controller / Minimal API / ミドルウェア | `src/Backend/Api/` |

## ステレオタイプ定義

| ステレオタイプ | 所属レイヤー | 命名規則 | 例 |
|---|---|---|---|
| Entity | Domain | `<名前>` | `User`, `Order` |
| Value Object | Domain | `<名前>` | `Email`, `Money` |
| Repository Interface | Application | `I<名前>Repository` | `IUserRepository` |
| Repository 実装 | Infrastructure | `<名前>Repository` | `UserRepository` |
| UseCase / Handler | Application | `<動詞><名前>UseCase` | `CreateUserUseCase` |
| Controller | Presentation | `<名前>Controller` | `UsersController` |
| DTO | Application | `<名前>Request` / `<名前>Response` | `CreateUserRequest` |

## レイヤー間の依存ルール

- Domain → 依存なし（最内層）
- Application → Domain のみ参照可
- Infrastructure → Application / Domain を参照可
- Presentation → Application のみ参照可（Infrastructure は参照禁止）
```

> **テンプレート**: アーキテクチャパターンに応じたテンプレートを提示し、ユーザーがレイヤー名・配置パスをカスタマイズできる形にする。

---

## レイヤー定義ファイル仕様（`docs/architecture/frontend-layers.md`）

```markdown
# フロントエンド レイヤー定義

## 構成

| レイヤー名 | 役割 | 配置パス |
|---|---|---|
| pages | ルートコンポーネント | `src/pages/` |
| features | 機能単位のまとまり（任意） | `src/features/<機能名>/` |
| components | 再利用可能なUIコンポーネント | `src/components/` |
| hooks | カスタムフック | `src/hooks/` |
| api | APIクライアント | `src/api/` |
| store | 状態管理 | `src/store/` |

## ステレオタイプ定義

| ステレオタイプ | 命名規則 | 例 |
|---|---|---|
| Page | `<名前>Page.tsx` | `UserListPage.tsx` |
| Component | `<名前>.tsx` | `UserCard.tsx` |
| Custom Hook | `use<名前>.ts` | `useUserList.ts` |
| API Client | `<名前>Api.ts` | `userApi.ts` |
| Store | `<名前>Store.ts` | `userStore.ts` |
```

---

## Skill 仕様詳細

---

### 【1】setup-project（プロジェクト初期設定）

**役割**: 対話でアーキテクチャ・規約を順番に確認し、`docs/architecture/project-config.md` を生成・更新する。

```yaml
name: setup-project
description: |
  新規プロジェクトの初期設定を行う。バックエンド・フロントエンドの
  技術スタック、認証方式、コーディング規約などを対話で確定し、
  docs/architecture/project-config.md に保存する。
  「プロジェクト設定」「初期設定」「アーキテクチャ定義」などと指示された際に使用。
disable-model-invocation: true  # 明示的に /setup-project で起動
```

**対話フロー**:

### フェーズ①: 基本設定（技術スタック・規約）

1. バックエンドフレームワーク（Web API / Minimal API / Worker Service / gRPC）
2. .NET バージョン
3. プロジェクトアーキテクチャ（Clean Architecture / Vertical Slice / Layered Architecture）
4. データアクセス（EF Core / Dapper / なし）
5. 認証方式（JWT / Cookie / Entra ID / なし）
6. フロントエンド（Vite+React / Next.js / なし）
7. フロントエンド言語（TypeScript / JavaScript）
8. スタイリング方法
9. 状態管理
10. テストフレームワーク（バックエンド / フロントエンド）
11. テストカバレッジレベル（C0: ステートメント / C1: ブランチ / C2: 条件）
12. カバレッジ数値目標（例: 80% / なし）
13. テストスコープ（ユニットのみ / 統合テスト含む / E2E含む）
14. コメント言語（日本語 / 英語）
15. Docker 使用有無

→ 完了後、`docs/architecture/project-config.md` を生成・保存する。

### フェーズ②: レイヤー定義（ステレオタイプ・命名規則・パス）

> フェーズ①のアーキテクチャ選択に基づき、テンプレートを提示してユーザーがカスタマイズする。

**バックエンド**:
- a. 各レイヤーの名前を確認・追切（デフォルトテンプレートを表示し構成を質問）
- b. 各ステレオタイプの命名規則を確認・追切
- c. レイヤー間の依存ルールを確認

**フロントエンド**:
- d. フォルダ構成と各レイヤーの名前を確認・追切
- e. 各ステレオタイプの命名規則を確認・追切

→ 完了後、`docs/architecture/backend-layers.md` および
`docs/architecture/frontend-layers.md` を生成・保存する。

---

### グループ: backend（バックエンド実装支援）

#### backend/add-feature

```yaml
name: add-feature
description: |
  C# バックエンドに新機能を追加する。docs/architecture/project-config.md の
  設定に従い、命名規則・レイヤー構成・コーディング規約を遵守したコードを生成する。
  「バックエンドに〇〇を追加」「〇〇機能を実装」などと指示された際に使用。
```

#### backend/create-api

```yaml
name: create-api
description: |
  C# Web API のエンドポイントを作成する。Minimal API / Controller の選択・
  認証方式・命名規則は docs/architecture/project-config.md に従う。
  「APIを追加」「エンドポイントを作成」などと指示された際に使用。
```

#### backend/create-usecase

```yaml
name: create-usecase
description: |
  C# のユースケースクラス / サービス層を作成する。
  docs/architecture/project-config.md のアーキテクチャ構成に従う。
  「ユースケースを追加」「サービスを実装」などと指示された際に使用。
```

---

### グループ: frontend（フロントエンド実装支援）

#### frontend/add-component

```yaml
name: add-component
description: |
  React コンポーネントを追加する。docs/architecture/project-config.md の
  スタイリング・命名規則・状態管理設定に従う。
  「コンポーネントを作成」「〇〇のUIを追加」などと指示された際に使用。
```

#### frontend/add-page

```yaml
name: add-page
description: |
  React のページ（ルート）を追加する。ルーティング設定・レイアウト・
  APIクライアントとの接続を含めて生成する。
  「ページを追加」「〇〇画面を作成」などと指示された際に使用。
```

#### frontend/add-api-client

```yaml
name: add-api-client
description: |
  バックエンド API を呼び出す fetch / axios クライアントコードを生成する。
  「APIクライアントを追加」「〇〇APIを呼び出す処理を作成」などと指示された際に使用。
```

---

### グループ: docs（ドキュメント整合）

#### docs/spec-to-code

```yaml
name: spec-to-code
description: |
  仕様書（Markdown）に記載されているが実装されていない機能を検出し、
  実装コードを生成・補完する。仕様と実装の差分を埋める際に使用。
  「仕様に沿って実装して」「未実装の機能を確認して」などと指示された際に使用。
disable-model-invocation: true
```

#### docs/code-to-spec

```yaml
name: code-to-spec
description: |
  実装済みのコードを解析し、仕様書（Markdown）へ内容を反映・更新する。
  実装が先行しドキュメントが追いついていない場合に使用。
  「実装内容をドキュメントに反映して」「仕様書を更新して」などと指示された際に使用。
disable-model-invocation: true
```

> **注意**: どのファイルを仕様書とみなすかは `docs/architecture/project-config.md` に
> 「仕様書パス」として記録しておく（今後追記予定）。

---

### グループ: test（テスト支援）

#### test/test-backend

```yaml
name: test-backend
description: |
  C# のテストコードを生成する。docs/architecture/project-config.md の
  テストフレームワーク・カバレッジレベル（C0/C1/C2）・スコープ設定に従う。
  「テストを追加」「バックエンドのテストを書いて」などと指示された際に使用。
```

**カバレッジレベルの対応**:

| レベル | 対応内容 |
|---|---|
| C0（ステートメント） | 全命令文を1回以上実行するテストを生成 |
| C1（ブランチ） | 全分岐（if/else/switch）の真偽両方を網羅するテストを生成 |
| C2（条件） | 複合条件の各条件の真偽を組み合わせたテストを生成 |

#### test/test-frontend

```yaml
name: test-frontend
description: |
  React のテストコードを生成する。docs/architecture/project-config.md の
  テストフレームワーク・カバレッジレベル・スコープ設定に従う。
  「フロントエンドのテストを追加」「コンポーネントテストを書いて」などと指示された際に使用。
```

---

### グループ: review（コードレビュー）

#### review/review-backend

```yaml
name: review-backend
description: |
  C# バックエンドコードのレビューを行う。命名規則・アーキテクチャ準拠・
  セキュリティ・パフォーマンスの観点でフィードバックする。
  「バックエンドをレビューして」「コードを確認して」などと指示された際に使用。
```

#### review/review-frontend

```yaml
name: review-frontend
description: |
  React フロントエンドコードのレビューを行う。コンポーネント設計・
  パフォーマンス・アクセシビリティの観点でフィードバックする。
  「フロントエンドをレビューして」「Reactのコードを確認して」などと指示された際に使用。
```

---

## Skill グループ一覧

| グループ | Skill | 起動 | 役割 |
|---|---|---|---|
| architecture | setup-project | 手動 | 対話でアーキテクチャ確定・保存 |
| architecture | update-project | 手動 | プロジェクト設定の変更・追記 |
| backend | add-feature | 自動 | バックエンド機能追加（汎用） |
| backend | create-api | 自動 | APIエンドポイント作成 |
| backend | create-usecase | 自動 | ユースケース / サービス層作成 |
| frontend | add-component | 自動 | コンポーネント追加 |
| frontend | add-page | 自動 | ページ（ルート）追加 |
| frontend | add-api-client | 自動 | APIクライアント追加 |
| docs | spec-to-code | 手動 | 仕様書 → 実装の差分補完 |
| docs | code-to-spec | 手動 | 実装 → 仕様書への反映 |
| test | test-backend | 自動 | C# テスト生成 |
| test | test-frontend | 自動 | React テスト生成 |
| review | review-backend | 自動 | バックエンドコードレビュー |
| review | review-frontend | 自動 | フロントエンドコードレビュー |

---

## 開発フロー（運用イメージ）

```
1. /setup-project を実行
   ↓ 対話でアーキテクチャ・テスト設定等を確定
   ↓ docs/architecture/project-config.md を生成

2. 開発時（自動起動）
   ↓ 「バックエンドにユーザー管理機能を追加して」→ backend/add-feature
   ↓ 「テストを書いて」→ test/test-backend（C1カバレッジで生成）
   ↓ 「コードをレビューして」→ review/review-backend

3. ドキュメント整合時（手動起動）
   ↓ /spec-to-code → 仕様書の未実装部分を補完
   ↓ /code-to-spec → 実装内容を仕様書に反映

4. 設定変更時（手動起動）
   ↓ /update-project → 設定を対話で変更
```

---

<!-- 以降、仕様が確定しだい追記 -->
