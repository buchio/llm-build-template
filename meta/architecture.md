# メタ・アーキテクチャ全体像

> **ステータス**: ドラフト（中核要件は `accepted`、詳細構造は `proposed` を含む）  
> **最終更新**: 2026-12-24

定義ドキュメントをソースコード相当（Spec-as-Source）としつつ、LLMの非決定性による冪等性の欠如とコンテキスト枯渇を抑えるため、**各プラットフォームのソースコードを「検証済み・ロック済みのキャッシュ（中間生成物）」として扱う** ビルドシステムの全体構成。

さらに、既存システムを Fork して発展させる用途に対応するため、上流側に **Reverse Spec / Lifting 層（Layer -1）** を置く。

## 全体データフロー（Layer -1 〜 Layer 4）

```mermaid
flowchart TD
    subgraph Lifting["Layer -1: Reverse Spec / Lifting (Fork元がある場合)"]
        U["Upstream Repo (Pin留めSHA)"]
        P1["-1A: Structural Indexing (決定論的抽出 / ツール不問)"]
        P2["-1B: Behavioral Harvesting (既存システムをOracle化)"]
        P3["-1C: Reverse Spec Extraction (ボトムアップLLM要約)"]
        OBS["Observed Spec (+分類タグ + provenance)"]
        DIV["-1D: Triage / Fork Policy (Adopt / Drop / Diverge)"]
        U --> P1
        U --> P2
        P1 --> P3
        P2 --> P3
        P3 --> OBS
        OBS --> DIV
    end

    subgraph Forward["Layer 0-4: Multi-Platform Forward Build"]
        L0["Layer 0: Canonical Spec (What / 単一真実源)"]
        L0T["Schemas / Conformance Tests (言語非依存の契約)"]
        L1A["Layer 1: Target Profile A (How / 独立)"]
        L1B["Layer 1: Target Profile B (How / 独立)"]
        L2["Layer 2: Spec-to-Code Lockfile (ハッシュ / DAG)"]
        L3A["Layer 3: Generated Src A (中間生成物)"]
        L3B["Layer 3: Generated Src B (中間生成物)"]
        L4["Layer 4: Native Build & Test (決定論的検証)"]

        L0 --> L2
        L1A --> L2
        L1B --> L2
        L2 -->|"差分ユニットのみLLM生成"| L3A
        L2 -->|"差分ユニットのみLLM生成"| L3B
        L3A --> L4
        L3B --> L4
        L0T --> L4
    end

    DIV --> L0
    P2 -->|"Characterization Tests"| L0T
```

## レイヤー責務

| レイヤー | 名前 | 役割 | 決定性 |
| :--- | :--- | :--- | :--- |
| **Layer -1A** | Structural Indexing | AST・依存DAG・コールグラフ・外部I/O境界を抽出し、網羅性証跡を付す（対象言語・規模・解析手段はプロジェクト条件に応じて選定 → [ADR 0008](decisions/0008-domain-agnostic-template-and-target-verification-profile.md)） | 決定論的（優先） |
| **Layer -1B** | Behavioral Harvesting | 既存システムを Oracle として実行し、入出力フィクスチャ（Characterization Test Vectors）を採取（既存テスト転用／ファジング／トレース採取等の手段は対象に応じて選定 → [ADR 0008](decisions/0008-domain-agnostic-template-and-target-verification-profile.md)） | 動的実行 |
| **Layer -1C** | Reverse Spec Extraction | 依存DAGの葉からボトムアップに `observed-spec` を生成。`CONTRACT` / `QUIRK` / `IMPL_DETAIL` / `UNKNOWN` と `provenance` を付与 | LLM（非決定的） |
| **Layer -1D** | Triage & Promotion | 人間が `ADOPT` / `DROP` / `DIVERGE` を仕分け、Layer 0 に昇格（Hard Fork 前提・最新追従時は再 Lifting → [ADR 0004](decisions/0004-reverse-spec-lifting-and-triage.md)） | 人間判断 |
| **Layer 0** | Canonical Spec | アプリの単一真実源（言語・ターゲット非依存で、ハッシュ対象境界が明確かつ Layer 4 で検証可能な契約）。記法・形式化度合いはプロジェクト委任（[ADR 0010](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md)）。再 Lifting を見込む場合は `baseline/` と `divergences/` 分離も可（任意） | 正典（Git管理） |
| **Layer 1** | Target Profile | ターゲット固有の性質（UI・対話性・OS固有API等）、言語イディオム・設計方針・依存ライブラリ・写像計画（Plan）、**適合する Layer 4 検証ハーネスと検証境界**（[ADR 0008](decisions/0008-domain-agnostic-template-and-target-verification-profile.md)）、および**採用する固定ツール一式**（[ADR 0007](decisions/0007-contract-first-and-target-bound-toolchain.md)） | 規約（Git管理） |
| **Layer 2** | Spec-to-Code Lockfile | 入力ハッシュ（Spec + 依存公開契約 + Target Profile + `executor` 情報）・出力ハッシュ・直近の更新方式（`clean`/`patch`）・検証状態を保持し、差分ユニットだけ再生成を指示（[ADR 0009](decisions/0009-flexible-regeneration-with-rebuildability-invariant.md)） | 決定論的 |
| **Layer 3** | Generated Source Code | プラットフォーム別の完全独立ソースコード。後段コンパイラの入力兼・次回差分ビルドのアンカー（原則手編集禁止、いつでも Clean Rebuild 可能な状態を維持 → [ADR 0009](decisions/0009-flexible-regeneration-with-rebuildability-invariant.md)） | キャッシュ固定 |
| **Layer 4** | Deterministic Verification | 外部の決定論的検証器によるコンパイル・型検査・リンタ・Conformance Test 実行（自己採点禁止） | 決定論的 |

## 予定ディレクトリ構成（参考フル構成例）

※ `specs/` 配下の細分化（`schemas/`・`conformance/` 等）は非規範的な参考例であり、記法・形式化度合いはプロジェクトごとに決定する（[ADR 0010](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md)）。

```text
.
├── AGENTS.md                 # エージェント向け読み込み・meta書き出し必須ルール
├── meta/                     # 【ビルド対象外】メタ設計・ADR・RFC・メモ
│   ├── README.md
│   ├── architecture.md
│   ├── decisions/
│   ├── rfcs/
│   └── notes/
├── upstream/                 # Layer -1 入力 (Fork元 / 参照専用 / SHA固定 / 任意)
├── lifting/                  # Layer -1 作業層 (Hard Fork 前提 / 任意)
│   ├── index/                # -1A: 依存DAG・コールグラフ・I/O境界
│   ├── traces/               # -1B: 採取した入出力フィクスチャ
│   ├── observed/             # -1C: observed-spec + provenance (初回Triage用一時証跡)
│   ├── triage.yaml           # -1D: ADOPT / DROP / DIVERGE 判定台帳
│   └── origin.json           # 初回 Lifting 元の Upstream SHA 等
├── specs/                    # Layer 0: Canonical Spec (ビルド入力 / 内部構成は参考例)
│   ├── constitution.md
│   ├── baseline/             # Upstream 由来 (任意: 再Liftingを見込む場合の分離例)
│   ├── divergences/          # Fork 独自の改変・拡張 (任意)
│   ├── schemas/              # 機械検証可能な契約 (任意・形式不問)
│   ├── conformance/          # 言語非依存の共通テストベクター (任意・形式不問)
│   └── changes/              # 変更提案 (OpenSpec流 Delta)
├── targets/                  # Layer 1-4: プラットフォーム別に完全分離
│   └── <platform>/
│       ├── profile.md        # 言語イディオム・制約・ライブラリ選定
│       ├── plan.yaml         # specs -> 生成ユニットの写像と依存DAG
│       ├── build.lock.json   # Layer 2: ハッシュ・検証状態
│       └── generated/        # Layer 3: 中間生成物 (原則編集禁止)
└── tools/                    # メタ・ビルドライバ (ハッシュ検知・DAG実行・検証の接着剤)
```

## 既存ソリューションとの対応（非規範的・参考候補）

テンプレート自体は特定ツールを拘束しない（[ADR 0007](decisions/0007-contract-first-and-target-bound-toolchain.md)）。以下はターゲット定義時（Layer 1）に選定する際の参考候補であり、時代やLLM性能に応じて差し替え・LLM直接作業も許容する。

| 層・用途 | 候補となる既存ソリューション / 思想 |
| :--- | :--- |
| Spec-as-Source 思想 | Tessl（`@generate` / `@test`、生成コード不可侵の考え方） |
| Spec / Plan / Tasks 分離 | GitHub Spec Kit |
| Delta（差分）変更管理 | OpenSpec（Fission-AI） |
| 構造化された要件記法 | EARS 記法（Kiro 等で採用） |
| 決定論的な契約生成 | TypeSpec / Protobuf / OpenAPI / JSON Schema / CUE |
| ビルドDAG・増分実行・キャッシュ | Bazel / Buck2 / Nix（軽量初期構成なら `just` / `Task` / `Make`） |
| -1A 構造解析・グラフ抽出 | Tree-sitter / SCIP / LSP / CodeQL / Joern（エンタープライズ参考: CAST Imaging, vFunction） |
| -1B 振る舞い証跡化 | Characterization Testing / Differential Testing |
| -1C Reverse Spec 参考事例 | AWS Reverse Spec Flow, Morph by Modelcode |
