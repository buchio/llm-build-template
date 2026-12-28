# メタ・アーキテクチャ全体像

> **ステータス**: 設計検証フェーズ（中核ADR 0001〜0011 はすべて `accepted`、詳細・運用論点 11件が `open`）  
> **最終更新**: 2026-12-28

定義ドキュメントをソースコード相当（Spec-as-Source）としつつ、LLMの非決定性による冪等性の欠如とコンテキスト枯渇を抑えるため、**各プラットフォームのソースコードを「検証済み・ロック済みのキャッシュ（中間生成物）」として扱う** ビルドテンプレートの全体構成。

既存システムを Fork して発展させる用途には、上流側に任意層として **Reverse Spec / Lifting 層（Layer -1、Hard Fork 前提）** を置く。

---

## 0. ユーザー非意識型エージェントワークフローと4つの入口（ADR 0011）

ユーザーは Layer -1〜4 や管理ファイルの構造を意識せず、自然言語でエージェントに依頼するだけ。エージェントが裏方で仕様・分離・差分判定・外部検証を回し、**4つの入口モードが共通の日常ループに合流する**（[ADR 0011](decisions/0011-user-facing-agent-workflow-and-four-entry-modes.md)）。

```mermaid
flowchart LR
    U["ユーザー (自然言語依頼・要所の承認のみ)"]
    M1["1. ゼロから作る (Greenfield)"]
    M2["2. ソースからFork (White-box Lifting)"]
    M3["3. 既存アプリの挙動参照 (Black-box / TessClone型)"]
    M4["4. UIプロトタイピング先行 (探索 -> アンカー移行)"]
    LOOP["共通の日常ループ: 仕様更新 -> 差分更新 -> 外部検証 -> ロック"]

    U --> M1 & M2 & M3 & M4
    M1 --> LOOP
    M2 -->|"Layer -1 Triage"| LOOP
    M3 -->|"観測 + 権利境界点検 -> 抽象仕様/合成テスト"| LOOP
    M4 -->|"試作反復 -> 昇格/初期アンカー登録"| LOOP
    LOOP -->|"平易な結果報告・他ターゲット反映提案"| U
```

※ モード 3 の公開規律 vs 手元検証の自由（**Q15**）、エージェント対話契約・サボり防止（**Q17**）、プロトタイプ汚染防止（**Q18**）の細部は [RFC 0001](rfcs/0001-open-questions.md) で継続検討中。

---

## 1. 全体アーキテクチャ（Layer -1 〜 Layer 4 と `meta/` 境界）

プラットフォームごとに Layer 1〜4 を完全独立させ、コード共有ではなく **Layer 0（Canonical Spec）のみを単一真実源** とする構造。`meta/` はビルド入力・ハッシュ計算の対象外として厳格に分離する（[ADR 0002](decisions/0002-multi-platform-code-isolation.md)・[ADR 0005](decisions/0005-meta-docs-isolation.md)）。

```mermaid
flowchart TD
    subgraph Meta["meta/ (ビルド対象外 / ハッシュ除外)"]
        M1["ADR / RFC / Notes / Architecture"]
    end

    subgraph Lifting["Layer -1: Reverse Spec / Lifting (任意・Hard Fork前提)"]
        U["Upstream Repo (Pin留めSHA)"]
        L1A["-1A: Structural Indexing (網羅性証跡)"]
        L1B["-1B: Behavioral Harvesting (Oracle実行)"]
        L1C["-1C: Reverse Spec Extraction (observed-spec + 一時provenance)"]
        L1D["-1D: Human Triage (ADOPT / DROP / DIVERGE)"]
        ORG["origin.json (初回Lifting元SHA記録)"]
        U --> L1A
        U --> L1B
        L1A --> L1C
        L1B --> L1C
        L1C --> L1D
        U -.-> ORG
    end

    subgraph Layer0["Layer 0: Canonical Spec (単一真実源 / 記法はプロジェクト委任)"]
        SPEC["Canonical Spec (What / 言語・ターゲット非依存)"]
        CONTRACT["検証可能な契約・テストベクター (形式不問)"]
    end

    subgraph TargetA["Target A (例: CLI / Rust) - 完全独立"]
        TA1["Layer 1: Target Profile A (性質 / 検証ハーネス / 固定ツール / Plan)"]
        TA2["Layer 2: build.lock.json (決定論的ハッシュ / 更新方式 / executor)"]
        TA3["Layer 3: Generated Code A (キャッシュ・手編集禁止)"]
        TA4["Layer 4: 外部検証器 A (ビルド / 型 / Conformance / 専用ハーネス)"]
        TA1 --> TA2
        TA2 -->|"キャッシュミス分のみ生成"| TA3
        TA3 --> TA4
        TA4 -->|"合格時Lock更新"| TA2
    end

    subgraph TargetB["Target B (例: Web / TypeScript) - 完全独立"]
        TB1["Layer 1: Target Profile B (性質 / 検証ハーネス / 固定ツール / Plan)"]
        TB2["Layer 2: build.lock.json (決定論的ハッシュ / 更新方式 / executor)"]
        TB3["Layer 3: Generated Code B (キャッシュ・手編集禁止)"]
        TB4["Layer 4: 外部検証器 B (ビルド / 型 / Conformance / E2Eハーネス)"]
        TB1 --> TB2
        TB2 -->|"キャッシュミス分のみ生成"| TB3
        TB3 --> TB4
        TB4 -->|"合格時Lock更新"| TB2
    end

    L1D -->|"昇格"| SPEC
    L1B -->|"Characterization Tests"| CONTRACT
    SPEC --> TA2
    SPEC --> TB2
    CONTRACT --> TA4
    CONTRACT --> TB4
```

---

## 2. テンプレート vs プロジェクト vs ターゲットの「契約と委任」境界

本テンプレートの中核思想である **Contract-First**（[ADR 0006](decisions/0006-template-repository.md)〜[0010](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md)）の責務境界。テンプレートは最小限の契約と不変条件のみを固定し、具体的な記法・対象ドメイン・ツール選定は下流へ委任する。

```mermaid
flowchart LR
    subgraph TPL["テンプレートが固定する最小契約 (llm-build-template)"]
        T1["ディレクトリ境界 (meta/ とビルド入力の分離)"]
        T2["Layer 0 最小契約: ハッシュ境界 / 検証可能性 / 言語非依存"]
        T3["Layer 2 必須性質: 決定論的ハッシュ計算 + 更新方式/executor記録"]
        T4["Layer 3 不変条件: 原則手編集禁止 + Clean Rebuild可能性"]
        T5["Layer 4 必須性質: 外部検証器による独立合否判定 (自己採点禁止)"]
        T6["Layer -1 契約 (使用時): Hard Fork前提 / 分類タグ / 一時provenance / origin SHA"]
    end

    subgraph PRJ["プロジェクト開始時に委任 (利用プロジェクト)"]
        P1["対象システムのドメイン (CLI / GUI / Web / OSネイティブ等)"]
        P2["Layer 0 の記法・形式化度合い (Markdown / スキーマ / IDL 等)"]
        P3["Layer -1 の利用有無・対象に応じた -1A/-1B 手段選定"]
        P4["再Liftingを見込む場合の baseline/divergences 分離有無"]
    end

    subgraph TGT["ターゲット定義時に固定 (Layer 1: targets/<target>/)"]
        G1["採用言語・設計イディオム・依存ライブラリ・Plan"]
        G2["ターゲット固有の性質 (UI / 対話性 / OS API) と検証境界"]
        G3["適合する Layer 4 検証ハーネス・アダプタ"]
        G4["採用ツール一式 (ツール変更は3段階バージョニング/寿命管理)"]
        G5["デフォルト再生成戦略 (clean / patch)"]
    end

    TPL -->|"契約を継承"| PRJ
    PRJ -->|"共通Specから分岐"| TGT
```

---

## 3. Forward Build の1サイクル（2段階冪等性と `clean` / `patch`）

[ADR 0003](decisions/0003-two-tier-idempotency.md)（キャッシュ冪等性＋振る舞い冪等性）および [ADR 0009](decisions/0009-flexible-regeneration-with-rebuildability-invariant.md)（再生成戦略の柔軟化＋Clean Rebuild 可能性の不変条件）に基づく実行フロー。

```mermaid
sequenceDiagram
    participant Up as "Layer 0: Spec / Layer 1: Profile"
    participant Lock as "Layer 2: Lockfile (決定論的)"
    participant Gen as "LLM / Generator"
    participant Code as "Layer 3: Generated Code"
    participant Ver as "Layer 4: 外部検証器"

    Up->>Lock: 入力集合 (対象Spec + 依存公開契約 + Profile + executor)
    Lock->>Lock: ユニットごとに入力ハッシュを算出・比較

    alt キャッシュヒット (入力ハッシュ一致)
        Lock-->>Code: 生成スキップ (既存コード維持 = キャッシュ冪等性)
    else キャッシュミス (差分あり / 強制clean指定)
        alt patch モード (通常差分更新)
            Lock->>Gen: Spec差分 + Profile + 既存コード
            Gen->>Code: 局所パッチ適用
        else clean モード (ユニット単位ゼロ再生成)
            Lock->>Gen: Spec + 依存公開契約 + Profile (既存コード非参照)
            Gen->>Code: クリーン再生成
        end
        Code->>Ver: ビルド / 型検査 / リンタ / Conformance Test / ターゲット固有ハーネス
        alt Layer 4 合格 (振る舞い冪等性 OK)
            Ver-->>Lock: 検証成功レポート
            Lock->>Lock: build.lock.json 更新 (入出力ハッシュ / clean|patch / executor)
        else Layer 4 不合格
            Ver-->>Gen: 失敗ログをフィードバック (リトライまたは人間介入)
            Note over Up,Ver: Clean Rebuild で通らない場合は Spec / Profile の記述不足とみなし上流を補完
        end
    end
```

---

## 4. ターゲットとツールのライフサイクル（3段階バージョニング & Target Lifetime）

[ADR 0007](decisions/0007-contract-first-and-target-bound-toolchain.md) における「ターゲット定義時のツール固定」と「変更度合いに応じた3段階管理」の状態遷移。細部境界（破壊的更新・モデル世代交代・公開repo継続性など）は [RFC 0001](rfcs/0001-open-questions.md) の **Q14** で検討中。

```mermaid
stateDiagram-v2
    [*] --> Defined: ターゲット定義 (Layer 1 性質 / ハーネス / ツール一式を固定)
    Defined --> Active: 初回ビルド & Layer 4 合格

    Active --> Active: Spec変更による通常ビルド (clean / patch)
    Active --> MinorUpdate: 同一ツールのバージョンアップ (Minor)
    Active --> MajorUpdate: 互換な別ツールへ変更 (Major)
    Active --> NewTarget: 非互換な別ツールを採用 (Target Lifetime)

    MinorUpdate --> Active: キャッシュ原則維持 / 差分ユニット更新・再検証
    MajorUpdate --> Active: plan/lock/codeの系譜継承 + Layer 4 全体再検証

    state "世代交代 (同一 Layer 0 から新ターゲット構築)" as NewTarget {
        [*] --> BuildNew: 新ターゲット作成 & ゼロから生成
        BuildNew --> DiffTest: 新旧ターゲット並行比較 (Differential Testing)
        DiffTest --> Switchover: 検証合格・切り替え
    }

    NewTarget --> Archived: 旧ターゲット凍結 (Read-Only / Archive)
    Archived --> [*]
```

---

## 5. Reverse Spec / Lifting フロー（Hard Fork 前提 & 再 Lifting 追従）

[ADR 0004](decisions/0004-reverse-spec-lifting-and-triage.md) および [ADR 0008](decisions/0008-domain-agnostic-template-and-target-verification-profile.md) に基づく任意層 Layer -1 のフロー。複雑な差分マージ（Tracking Fork）は持たず、最新 Upstream へ追従したい場合は **最初に戻る（再 Lifting）** ことでシンプルさを保つ。

```mermaid
flowchart TD
    UP["Upstream Repo (Pin留めSHA)"] --> P1A["-1A: Structural Indexing (決定論的優先 / 網羅性証跡)"]
    UP --> P1B["-1B: Behavioral Harvesting (既存テスト転用 / ファジング / トレース)"]
    UP -.->|"初回SHA記録"| ORG["origin.json"]

    P1A --> P1C["-1C: Reverse Spec Extraction (依存DAGの葉からボトムアップLLM要約)"]
    P1B --> P1C

    P1C --> OBS["observed-spec (CONTRACT / QUIRK / IMPL_DETAIL / UNKNOWN + 一時provenance)"]
    OBS --> P1D["-1D: Human Triage (人間による仕分け)"]

    P1D -->|"ADOPT"| L0["Layer 0: Canonical Spec"]
    P1D -->|"DIVERGE (改変・拡張)"| L0
    P1D -->|"DROP"| DROP["破棄 (triage.yaml に判定記録のみ残す)"]
    P1B -->|"Characterization Test Vectors"| L0

    L0 -.->|"後日Upstream最新へ追従したくなった場合: 最新SHAから再Liftingし独自変更を再適用"| UP
```

---

## 6. レイヤー責務一覧

| レイヤー | 名前 | 役割 | 決定性 | 主な根拠 ADR |
| :--- | :--- | :--- | :--- | :--- |
| **Layer -1A** | Structural Indexing | AST・依存DAG・コールグラフ・外部I/O境界を抽出し、網羅性証跡を付す（対象言語・規模・解析手段はプロジェクト条件に応じて選定） | 決定論的（優先） | [0004](decisions/0004-reverse-spec-lifting-and-triage.md), [0008](decisions/0008-domain-agnostic-template-and-target-verification-profile.md) |
| **Layer -1B** | Behavioral Harvesting | 既存システムを Oracle として実行し、入出力フィクスチャ（Characterization Test Vectors）を採取（手段は対象に応じて選定） | 動的実行 | [0004](decisions/0004-reverse-spec-lifting-and-triage.md), [0008](decisions/0008-domain-agnostic-template-and-target-verification-profile.md) |
| **Layer -1C** | Reverse Spec Extraction | 依存DAGの葉からボトムアップに `observed-spec` を生成。`CONTRACT` / `QUIRK` / `IMPL_DETAIL` / `UNKNOWN` と一時 `provenance` を付与 | LLM（非決定的） | [0004](decisions/0004-reverse-spec-lifting-and-triage.md) |
| **Layer -1D** | Triage & Promotion | 人間が `ADOPT` / `DROP` / `DIVERGE` を仕分け、Layer 0 に昇格（Hard Fork 前提・最新追従時は再 Lifting） | 人間判断 | [0004](decisions/0004-reverse-spec-lifting-and-triage.md) |
| **Layer 0** | Canonical Spec | アプリの単一真実源（言語・ターゲット非依存で、ハッシュ対象境界が明確かつ Layer 4 で検証可能な契約）。記法・形式化度合いはプロジェクト委任 | 正典（Git管理） | [0001](decisions/0001-spec-as-source-with-ir-cache.md), [0010](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md) |
| **Layer 1** | Target Profile | ターゲット固有の性質（UI・対話性・OS固有API等）、言語イディオム・設計方針・依存ライブラリ・Plan、適合する Layer 4 検証ハーネスと検証境界、固定ツール一式、デフォルト再生成戦略 | 規約（Git管理） | [0002](decisions/0002-multi-platform-code-isolation.md), [0007](decisions/0007-contract-first-and-target-bound-toolchain.md), [0008](decisions/0008-domain-agnostic-template-and-target-verification-profile.md), [0009](decisions/0009-flexible-regeneration-with-rebuildability-invariant.md) |
| **Layer 2** | Spec-to-Code Lockfile | 入力ハッシュ（Spec + 依存公開契約 + Target Profile + `executor`）・出力ハッシュ・直近更新方式（`clean`/`patch`）・検証状態を保持し、差分ユニットだけ再生成を指示 | 決定論的 | [0001](decisions/0001-spec-as-source-with-ir-cache.md), [0003](decisions/0003-two-tier-idempotency.md), [0009](decisions/0009-flexible-regeneration-with-rebuildability-invariant.md) |
| **Layer 3** | Generated Source Code | プラットフォーム別の完全独立ソースコード。後段コンパイラの入力兼・次回差分ビルドのアンカー（原則手編集禁止、いつでも Clean Rebuild 可能な状態を維持） | キャッシュ固定 | [0001](decisions/0001-spec-as-source-with-ir-cache.md), [0002](decisions/0002-multi-platform-code-isolation.md), [0009](decisions/0009-flexible-regeneration-with-rebuildability-invariant.md) |
| **Layer 4** | Deterministic Verification | 外部の決定論的検証器によるコンパイル・型検査・リンタ・Conformance Test・ターゲット固有ハーネス実行（自己採点禁止） | 決定論的 | [0003](decisions/0003-two-tier-idempotency.md), [0007](decisions/0007-contract-first-and-target-bound-toolchain.md), [0008](decisions/0008-domain-agnostic-template-and-target-verification-profile.md) |

---

## 7. 確定済み ADR サマリー（全10件 `accepted`）

| ADR | 決定の要点 |
| :--- | :--- |
| [0001](decisions/0001-spec-as-source-with-ir-cache.md) | 定義ドキュメントを正（Spec-as-Source）とし、ソースコードは検証・ロック済みの中間生成物（キャッシュ）として扱う |
| [0002](decisions/0002-multi-platform-code-isolation.md) | マルチプラットフォームでソースコードを完全分離し、コード流用ではなく Layer 0 仕様のみを共有する |
| [0003](decisions/0003-two-tier-idempotency.md) | 冪等性を「キャッシュ冪等性（Layer 2）」と「振る舞い冪等性（Layer 4）」の2段階で担保する |
| [0004](decisions/0004-reverse-spec-lifting-and-triage.md) | Fork 用途は任意の Layer -1（`-1A`〜`-1D`）＋ Hard Fork 前提（追従時は再 Lifting、origin SHA 記録）とする |
| [0005](decisions/0005-meta-docs-isolation.md) | ビルドシステム自体の検討・ADR・RFC はトップレベル `meta/` に分離し、ビルド入力・ハッシュ対象外とする |
| [0006](decisions/0006-template-repository.md) | 本リポジトリを `llm-build-template` として GitHub Template Repository で再利用運用する |
| [0007](decisions/0007-contract-first-and-target-bound-toolchain.md) | テンプレートは入出力契約と必須性質のみ固定し、ツールはターゲット定義時に固定・3段階（Minor/Major/別ターゲット）で寿命管理する |
| [0008](decisions/0008-domain-agnostic-template-and-target-verification-profile.md) | テンプレートは対象システムの種類・言語・規模・既存テストを限定せず、性質と検証ハーネスはターゲット・Lifting 仕様で定義する |
| [0009](decisions/0009-flexible-regeneration-with-rebuildability-invariant.md) | 再生成方式（`clean`/`patch`）はターゲット・変更種別で選択可とし、Layer 4 検証・Lock 記録・Clean Rebuild 可能性を必須契約とする |
| [0010](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md) | Layer 0 の記法・形式化度合いはプロジェクト委任とし、ハッシュ境界・検証可能性・言語非依存の最小契約3点のみ固定する |

---

## 8. 検証ポイント: 残っている未決論点マップ（8件 `open`）

アーキテクチャのどの接続点がまだ未確定かの一覧（詳細: [RFC 0001](rfcs/0001-open-questions.md)）。

| 未決論点 | 該当図・レイヤー | 決めるべきこと |
| :--- | :--- | :--- |
| **Q7** | 図5（`-1C` → `-1D`） | `observed-spec` の粒度と初回人間 Triage の負荷対策を委任＋ガイドラインにするか |
| **Q8** | 図1・図3（Layer 1 / 2 / -1） | `build.lock.json` / `plan.yaml` / `triage.yaml` / `origin.json` 等の具体スキーマ・ハッシュ対象要素 |
| **Q9** | 図1・図3（Layer 3 → Layer 0） | 生成コードへの手動ホットフィックス／外部PRが入った際の検知と `specs/` への逆反映（Backport）フロー |
| **Q10** | 図1（`meta/`） | `meta/` の自動コミットと `main` 履歴肥大化防止の折衷案（[RFC 0002](rfcs/0002-meta-auto-commit-strategy.md)） |
| **Q11** | 図1（全体 repo 構成） | `git submodule` なしのマルチrepo配置（兄弟 vs 親ネスト）と `AGENTS.md` 共有方針（[RFC 0003](rfcs/0003-multi-repo-workspace-layout.md)） |
| **Q12** | 図1（`targets/` 公開境界） | `targets/<platform>/` のみ外部公開する場合の管理ファイル外出し・`AGENTS.md` 分離・単独完結性（[RFC 0003](rfcs/0003-multi-repo-workspace-layout.md)） |
| **Q14** | 図4（ターゲット寿命） | Minor / Major / 別ターゲットの細部境界（破壊的更新・モデル世代・`patch` 段有無）、公開repo URL 継続性、Layer -1 ツール寿命、旧ターゲット凍結規約 |
| **Q15** | 図1・図5（Layer -1 / 0 / 3・公開境界） | 権利関係・表現分離・EULA/解析境界・**公開規律（丸コピー抑止）vs 手元検証の自由の二律背反**（案D: 二段ゲート＋`Intent`切替） |
| **Q16** | 図1・図3（Layer 1 / 2 / 3・`tools/`） | 仕様変更→ターゲット反映の実行メカニズム（起動主体・`plan.yaml` 更新トリガー・`public_api_hash` 抽出方式） |
| **Q17** | 全体 UX（`AGENTS.md`・`tools/`） | ユーザー非意識型 UX のエージェント対話契約（承認ゲート粒度・平易報告・`specs/` 更新サボり防止） |
| **Q18** | 図1（Layer 0 / 1 / 2 / 3 / 4B） | プロトタイピング先行（UI 探索型）の置き場・`prototype → anchor` 昇格チェック・プロトタイプ汚染防止 |

---

## 9. 予定ディレクトリ構成（参考フル構成例）

※ `specs/` 配下の細分化（`schemas/`・`conformance/` 等）は非規範的な参考例であり、記法・形式化度合いはプロジェクトごとに決定する（[ADR 0010](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md)）。またマルチリポジトリ分割・外部公開境界の配置は **Q11・Q12** で継続検討中。

```text
.
├── AGENTS.md                 # エージェント向け読み込み・meta書き出し必須ルール
├── meta/                     # 【ビルド対象外】メタ設計・ADR・RFC・メモ
│   ├── README.md
│   ├── architecture.md
│   ├── side-questions.md
│   ├── decisions/
│   ├── rfcs/
│   └── notes/
├── upstream/                 # Layer -1 入力 (Fork元 / 参照専用 / SHA固定 / 任意)
├── lifting/                  # Layer -1 作業層 (Hard Fork 前提 / ブラックボックス Oracle 共通 / 任意)
│   ├── README.md             # Oracle 環境・著作権境界（バイナリ/生証跡は Git 管理外）
│   ├── backlog.md            # 未採取項目の優先度・手順・完了条件とスコープ外明示（任意）
│   ├── index/                # -1A: 依存DAG・コールグラフ・I/O境界
│   ├── traces/               # -1B: 採取した入出力フィクスチャ（生証跡が非公開の場合は index.md のみ）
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
│       ├── profile.md        # 性質・言語イディオム・検証ハーネス・固定ツール・更新戦略
│       ├── plan.yaml         # specs -> 生成ユニットの写像と依存DAG
│       ├── build.lock.json   # Layer 2: ハッシュ・更新方式・executor・検証状態
│       └── generated/        # Layer 3: 中間生成物 (原則編集禁止)
└── tools/                    # メタ・ビルドライバ (ハッシュ検知・DAG実行・検証の接着剤)
```

---

## 10. 既存ソリューションとの対応（非規範的・参考候補）

テンプレート自体は特定ツールを拘束しない（[ADR 0007](decisions/0007-contract-first-and-target-bound-toolchain.md)）。以下はターゲット定義時（Layer 1）や Lifting 時に選定する際の参考候補であり、時代やLLM性能に応じて差し替え・LLM直接作業も許容する。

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
