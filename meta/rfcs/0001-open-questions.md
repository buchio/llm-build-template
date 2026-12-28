---
id: "0001"
title: "ビルドシステム設計における未決の検討課題バックログ"
status: open
date: 2026-12-22
---

# RFC 0001: 未決の検討課題バックログ

議論の中で出てきた未決論点をここに集約する。解決した項目は対応する ADR（`meta/decisions/`）に昇格させ、ここには「解決済み → ADR XXXX」と記録する。

## Forward Build（Layer 0〜4）に関する論点

### Q1. 対象システムの性質（UI / OS依存 vs コアロジック）
- **影響範囲**: Layer 0（Conformance Tests）、Layer 1（Target Profile）、Layer 4（検証戦略）
- **結論**: テンプレートでは対象システム（CLI / GUI / Web / OSネイティブ等）を限定しない。対象システム固有の性質（UI・対話性・OS固有API等）と、それに適合した Layer 4 外部検証ハーネス・検証境界は、各ターゲットの仕様（Layer 1）の一部として定義する → [ADR 0008](../decisions/0008-domain-agnostic-template-and-target-verification-profile.md)
- **実証メモ（2026-12-27 TessClone）**: コアロジック（対称群・Heesch 数学・マスター辺規則）は言語非依存 JSON 不変条件テスト（`run-conformance.mjs`）で決定論的に検証し、UI/描画は Headless ブラウザ撮影＋目視比較に分ける **2層検証** が機能した → [field report](../notes/2026-12-27-tessclone-field-report.md)。
- **ステータス**: `resolved`

### Q2. 仕様変更時の再生成戦略（Clean Rebuild vs Patch / Reconcile）
- **影響範囲**: Layer 1、Layer 2、Layer 3、Layer 4、コンテキスト設計
- **結論**: テンプレートでは方式を一律固定せず、Layer 1 でのデフォルト宣言＋変更種別／実行時指定による選択を許容する。その代わり「Layer 4 検証パス」「Lockfile への更新方式（`clean`/`patch`）・`executor` 記録」「いつでも Clean Rebuild しても Layer 4 を通せる状態（Rebuildability Invariant）」の3点を必須契約とする → [ADR 0009](../decisions/0009-flexible-regeneration-with-rebuildability-invariant.md)
- **ステータス**: `resolved`

### Q3. 仕様（Layer 0）の抽象度・形式化の許容ライン
- **影響範囲**: Layer 0、Layer 2、Layer 4、決定論的生成の範囲
- **結論**: テンプレートでは Layer 0 の記法・形式化度合い（自然言語中心か機械検証スキーマ併用か、IDL やサブ構成等）を強制せずプロジェクトへ委任する。テンプレートが固定するのは「ハッシュ対象境界の明確化」「Layer 4 での検証可能性」「言語・ターゲット非依存」の最小契約3点のみとし、`specs/schemas/`・`specs/conformance/` 等は参考構成例（非規範的）とする → [ADR 0010](../decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md)
- **ステータス**: `resolved`

### Q4. ツール拘束ポリシー（入出力契約のみ vs ツール固定）と決定タイミング
- **影響範囲**: Layer -1〜4、`tools/`、`AGENTS.md`
- **結論**: テンプレート段階では入出力契約・必須性質・`executor` 記録のみを固定し（Contract-First）、採用ツールは **ターゲット定義時に固定、ツール変更時はターゲットの寿命とする** → [ADR 0007](../decisions/0007-contract-first-and-target-bound-toolchain.md)（詳細経緯: [0004-tool-agnostic-phase-contracts.md](0004-tool-agnostic-phase-contracts.md)）
- **ステータス**: `resolved`

## Reverse Spec / Lifting（Layer -1）に関する論点

### Q5. Fork の運用形態（Hard Fork vs Tracking Fork）
- **影響範囲**: Layer -1 全体、`provenance.json`、`origin` メタデータ、`specs/` 構成
- **結論**: **Hard Fork を唯一の基本モデル** とし、Tracking Fork 用の継続同期・Spec 3-way merge 機構はテンプレートに含めない。最新 Upstream に追従したい場合は最新 SHA から再 Lifting（必要なら独自変更を再適用）で対応する。`provenance` は初回 Triage 用の一時証跡に留め、初回 Lifting 元の Upstream SHA（origin）のみ記録する → [ADR 0004](../decisions/0004-reverse-spec-lifting-and-triage.md)
- **ステータス**: `resolved`

### Q6. 解析対象の規模・言語・既存テストの充実度
- **影響範囲**: Layer -1A（解析器選定）、Layer -1B（Oracle化）
- **結論**: テンプレートでは解析対象の言語・規模・既存テストの充実度を限定せず、各プロジェクトの Lifting 入力条件に応じて `-1A`（構造解析手段）および `-1B`（既存テスト転用／ファジング／トレース採取 等）を選定する。テンプレートは網羅性証跡や Characterization Test Vectors の入出力契約のみを定義する → [ADR 0008](../decisions/0008-domain-agnostic-template-and-target-verification-profile.md)
- **実証メモ（2026-12-27 TessClone）**: ソースコード無し商用バイナリでも、エミュレータ UI 自動操作 + スクリーンショット採取の **ブラックボックス Oracle 型** が機能した。`lifting/backlog.md` で採取項目（P1〜P4・手順・完了条件）と **対象外（DROP）** を明示すると別セッション委譲が安定する → [field report](../notes/2026-12-27-tessclone-field-report.md)。
- **ステータス**: `resolved`

### Q7. `observed-spec` の粒度と人間レビュー（Triage）の負荷
- **影響範囲**: Layer -1C、Layer -1D
- **論点**: 条項と `provenance` が細かすぎると Upstream 変更で壊れやすくレビュー負荷も爆発する。粗すぎると再解析コストとコンテキスト量が増える。「公開シンボル / ファイル / テストケース単位」を起点に調整する。
- **ステータス**: `open`

## スキーマ・運用詳細に関する論点

### Q8. `build.lock.json` / `plan.yaml` / `provenance.json` / `triage.yaml` の具体フォーマット
- **影響範囲**: Layer -1、Layer 1、Layer 2、`tools/`
- **論点**: ハッシュ対象に含める要素（特に LLM モデルバージョン変更・プロンプトテンプレート変更時に全再生成を走らせるか、任意トリガーにするか）。
- **実証メモ（2026-12-27 TessClone）**: ゼロ依存で実際に回った最小スキーマ（`plan.yaml` の `units.{inputs,outputs,depends_on,conformance}`、`build.lock.json` の `{inputHash,outputHash,inputs,outputs}`、`triage.yaml` の `{id,decision,target_spec,note}`）を [field report](../notes/2026-12-27-tessclone-field-report.md) に記録。課題として、`build.lock.json` への `executor` 記録の欠落・手書き簡易 YAML パーサの制約が顕在化した。
- **ステータス**: `open`

### Q9. 生成コードの手動ホットフィックス／外部PRをどう扱うか
- **影響範囲**: Layer 2、Layer 3、Layer 4、`targets/` 外部公開運用
- **論点**: 原則編集禁止だが、緊急検証・デバッグや、`targets/` を外部公開した場合に外部コントリビュータからの PR が直接コードへ入ったときの検知・`specs/` 側への逆反映（Backport）フローをどうするか。
- **ステータス**: `open`

## `meta/` 運用・保存・公開境界に関する論点

### Q10. `meta/` の自動コミットと履歴肥大化防止の両立
- **影響範囲**: `meta/`、`AGENTS.md`、リポジトリ構成・Git運用
- **論点**: 正確性・再現性より保存を優先して自動コミットしたいが、`main` の履歴が爆発するのは避けたい。
- **詳細・選択肢**: [0002-meta-auto-commit-strategy.md](0002-meta-auto-commit-strategy.md)
- **ステータス**: `open`

### Q11. マルチリポジトリ配置（兄弟 vs 親ネスト）と `AGENTS.md` 共有方針
- **影響範囲**: リポジトリ構成、`AGENTS.md`、`meta/`、`specs/`、`targets/`
- **論点**: `git submodule` なしの別リポジトリ構成にする際、兄弟配置と親ワークスペース配下へのネスト配置のどちらを採用するか。また `AGENTS.md` をどう共有・分離するか。
- **詳細・選択肢**: [0003-multi-repo-workspace-layout.md](0003-multi-repo-workspace-layout.md)
- **ステータス**: `open`

### Q12. `targets/` のみ外部公開する場合の情報境界・管理ファイルの置き場
- **影響範囲**: Layer 1、Layer 2、Layer 3、Layer 4、`AGENTS.md`、公開リポジトリ構成
- **論点**: メタビルドシステム（親 / `meta/` / `specs/` / `lifting/` / `tools/`）を非公開にしたまま `targets/<platform>/` のみ外部公開する場合、以下をどう分離するか。
  - `profile.md` / `plan.yaml` / `build.lock.json` を公開repo外（非公開側）へ外出しするか
  - 公開repoの `AGENTS.md` を親から完全に切り離す（公開コントリビュータ向けにする）か
  - `specs/schemas/`・`specs/conformance/` 由来の成果物をどこまでネイティブ化して公開repoに含めるか
- **詳細**: [0003-multi-repo-workspace-layout.md](0003-multi-repo-workspace-layout.md)
- **ステータス**: `open`

### Q13. テンプレートリポジトリの命名と再利用方式（Template vs Fork）
- **影響範囲**: リポジトリ構成、GitHub運用
- **結論**: リポジトリ名を `llm-build-template`（`git@github.com:buchio/llm-build-template.git`）とし、Fork ではなく GitHub Template Repository として運用する → [ADR 0006](../decisions/0006-template-repository.md)
- **ステータス**: `resolved`

### Q14. ターゲット寿命をトリガーする「ツール変更」の細部境界と世代移行・公開repo対応
- **影響範囲**: Layer -1、Layer 1、Layer 2、Layer 3、公開リポジトリ構成
- **論点**: [ADR 0007](../decisions/0007-contract-first-and-target-bound-toolchain.md) で「Minor（同一ツール更新）/ Major（互換な別ツール）/ 別ターゲット（非互換な別ツール）」の3段階を確定した。実運用に向けて以下の細部を決める必要がある。
  1. **細部の判定基準**:
     - 同一ツールでも破壊的メジャー変更や LLM の別モデル世代変更を Minor に留めるか、Major / 別ターゲットに寄せるか。
     - パッチ版（`patch`）を別途設けるか、上記3段に留めるか。
     - 「互換性がある」の具体的判定基準（`plan.yaml` / `build.lock.json` / `generated/` の系譜継承の定義）。
  2. **外部公開リポジトリとの切り分け**: [RFC 0003](0003-multi-repo-workspace-layout.md)（Q12）で `targets/<platform>/` を外部公開する場合、内部のターゲット寿命（世代交代）が来るたびに公開repoを新規作成するのか、公開repoの URL は維持して中身を移行するのか（Minor / Major は同一 repo 継続しやすい）。
  3. **Layer -1（Lifting）のツール寿命**: ターゲット外の Layer -1 で使う解析ツールはどの単位（例: Lifting 実行世代 / Upstream 同期単位）で固定・更新するか。
  4. **旧ターゲットの扱い**: 新旧の並行比較（Differential Testing）期間・凍結（archive / read-only）手順・ドキュメント上の命名規約（例: `<platform>-<gen>`）。
- **ステータス**: `open`

## 権利関係・コンプライアンスに関する論点

### Q15. Lifting / 再実装における権利関係・クリーンルーム境界・LLM 入力ポリシー
- **影響範囲**: Layer -1、Layer 0（`specs/`）、Layer 3（`generated/`）、公開リポジトリ運用、`AGENTS.md`
- **背景**: 商用・プロプライエタリな既存システムを対象にブラックボックス Oracle 型 Lifting を行う際、バイナリ等を Git 管理外にするだけでは解消しない法的・権利上のリスクがある（以下は法的助言ではなく設計論点の整理）。
- **論点**:
  1. **著作権・表現分離**: バイナリ・抽出アセット・生スクリーンショット・実出力サンプルの除外に加え、**`observed-spec` / `specs/` における機能（Idea）と文言・図案・チュートリアル素材（Expression）の分離基準**。
  2. **EULA / 解析手法の境界**: 「UI 操作・入出力観測のみ」に留めるか、「静的解析・リソース/バイナリ解析」まで許可するか（対象ソフトの EULA と適用法の確認が必要）。
  3. **クリーンルーム運用の要否**: 解析担当エージェント（Layer -1）と実装担当エージェント（Layer 1〜3）のコンテキストを完全に分離する運用をテンプレート標準にすべきか。
  4. **クラウド LLM への入力境界**: 抽出リソース・スクリーンショット・ドキュメント断片を外部 LLM API に投入する際の契約・保持・学習利用リスク。
  5. **商標・ブランド・ルック＆フィール**: 公開時のリポジトリ名・アプリ名・ロゴ・OS外観模倣・デモデータの扱い（誤認混同の回避）。
- **選択肢**:
  - 案A: 最小ルール（`AGENTS.md` に「バイナリ/アセット非コミット」「公開前に固有名称・素材を点検」のみ記載）
  - 案B: クリーンルーム標準化（Layer -1 と Layer 1〜3 の担当/コンテキスト分離を必須契約にし、許可される解析手法をプロジェクト冒頭で宣言するチェックリストを設ける）
  - 案C: プロジェクト種別（OSS Fork / 自社旧システム / 商用ブラックボックス再実装）ごとに権利ポリシーテンプレートを分ける
  - **案D（2026-12-28 追記・有力候補）: 二段構え分離（Private Sandbox × Public Promotion Gate）＋ `Intent` 切替**
    1. **フェーズ分離**: 手元の観測・検証領域（`lifting/` ローカル隔離）では探索の自由度を高く保つ一方、`specs/`・`generated/`・外部公開 repo へ **昇格・公開する瞬間だけ厳格ゲート**（バイナリ/生スクショ/実出力の除外、機能［Idea］と表現［Expression］の分離、合成テストベクター限定、名称/アイコン/トレードドレス点検）をかける。
    2. **本体と踏み込んだレシピの分離**: 公開テンプレート本体には「汎用的な観測アダプタ契約（-1A/-1B の抽象インターフェース）」と「公開前チェック・Intended Use / Non-Goals」だけを置き、特定商用ソフト向けの具体的な解析レシピや回避手順は同梱しない。
    3. **`Intent` と公開有無の初回宣言**: モード 3（既存アプリ参照）開始時に目的（相互運用／学習・私的検証／自社資産移行 等）と公開有無を確認する。「私的検証のみ」は誤流出防止（`.gitignore` 隔離・注意書き）を優先して探索を妨げず、「公開・配布あり」は最初から厳格モード（クリーンルーム文脈分離・丸コピー抑止）を適用する。
- **トレードオフ・現実的な限界（案Dでも消えない制約）**:
  - プロンプト／`AGENTS.md` 上の規律は善意のユーザーへの安全柵・抑止力としては効くが、悪意あるユーザーによる規約書き換え・回避を技術的に完全阻止することはできない。
  - 「アイデアか表現か」や EULA 解釈の白黒を自動判定することは不可能であり、最終判断と法的責任は人間にある。
  - 手元での自由な検証であっても、クラウド LLM API へ著作物を送るリスクや EULA 制約は別途残る（ローカル LLM 利用や入力範囲判断が必要）。
  - 「最初は私的検証」で進めた後に公開へ切り替える場合の **遡及サニタイズ（Retroactive Sanitization）** 手順のコストをどう抑えるか（最初から隔離・抽象化しておけば軽減できる）。
- **コアの二律背反（2026-12-28 ユーザー提起）**: 本テンプレートを **公開** するにあたり、「既存アプリ参照フロー（[ADR 0011](../decisions/0011-user-facing-agent-workflow-and-four-entry-modes.md) のモード 3）で**単なるパクリ目的の悪用を抑止する規律**」と「**手元での検証時には制限なく自由に試せる体験**」をどう両立させるか。
- **判断に必要な情報**: テンプレートの Intended Use / Non-Goals の明文化方針、公開テンプレートに同梱するチェック機構の重さ、案D の「`Intent` に応じたモード切替」を標準化するか。
- **参照**: [2026-12-27-tessclone-field-report.md](../notes/2026-12-27-tessclone-field-report.md) 第3節, [2026-12-28-user-facing-agent-workflow.md](../notes/2026-12-28-user-facing-agent-workflow.md), [ADR 0011](../decisions/0011-user-facing-agent-workflow-and-four-entry-modes.md)
- **ステータス**: `open`

## ワークフロー・UX・プロトタイピング昇格に関する論点

※ 中核コンセプト（ユーザー非意識型エージェントワークフロー＋4つの入口モード）は [ADR 0011](../decisions/0011-user-facing-agent-workflow-and-four-entry-modes.md) で `accepted`。以下は細部・実装仕様の未決論点。

### Q16. 仕様変更→ターゲット反映の実行メカニズム（Plan 更新・公開契約抽出・起動主体）
- **影響範囲**: Layer 1、Layer 2、Layer 3、`tools/`、`AGENTS.md`
- **論点**: 仕様変更をターゲットへ反映する具体手順を詰める中で、次の 3 点の決定が必要になった（詳細トレース: [2026-12-22-concrete-workflow-sketch.md](../notes/2026-12-22-concrete-workflow-sketch.md)）。
  1. **起動・オーケストレーション主体**:
     - **A. CLI ドライバ主導**: スクリプト（`tools/`）がハッシュ計算→LLM API 呼び出し→検証実行までを一貫制御する。
     - **B. コーディングエージェント主導**: 対話エージェントが、決定論的な Layer 2 スクリプト（dirty 判定）と Layer 4 コマンド（検証）を呼び出しながら、Layer 3 のコード生成だけを自分で実行する。
  2. **`plan.yaml` の更新トリガー（Plan Reconcile）**: 仕様変更によって新規ユニット追加や依存関係変更が必要になったとき、誰がどのタイミングで `plan.yaml` の更新要否を判定・反映するか。
  3. **依存先「公開契約（`public_api_hash`）」の抽出方式**: ユニット間の連鎖再生成を正確に判定するため、公開インターフェースを明示的な契約ファイルとして管理するか、言語別パーサで自動抽出するか、単純に依存先ソースファイル全体のハッシュで代用するか。
- **メモ**: [ADR 0011](../decisions/0011-user-facing-agent-workflow-and-four-entry-modes.md) により、ユーザーはテンプレ内部を意識せず自然言語で依頼する前提が確定した。これに伴い「1. 起動主体」は **B（コーディングエージェント主導）** が基本線になるが、Layer 2/4 を決定論的スクリプトへ委譲する境界設計が残論点。
- **ステータス**: `open`

### Q17. ユーザー非意識型 UX におけるエージェントの対話契約・承認ゲート・規律維持
- **影響範囲**: `AGENTS.md`、`tools/`、Layer -1〜4 全体の運用体験
- **論点**: [ADR 0011](../decisions/0011-user-facing-agent-workflow-and-four-entry-modes.md) を実効化するため、**エージェントを規律づける裏方契約** として以下をどう定めるか。
  1. **承認ゲートの粒度**: 毎工程で止めず、どの節目だけユーザーに確認を求めるか（例: 初回方針、曖昧な仕様解釈、Fork/参照アプリの仕分け、権利境界確認・`Intent` 宣言、別ターゲット開始、非互換な作り直し）。
  2. **平易な報告フォーマット**: 専門用語（Layer 2 / DAG / Lockfile 等）をユーザーに露出せず、何を変えたか・他ターゲットへの未反映差分・検証結果だけをどう伝えるか。
  3. **エージェントの「サボり」防止**: 雑な修正依頼を受けたとき、`specs/` や `conformance/` の更新を飛ばして `generated/` を直接書き換えてしまう事故を、`AGENTS.md` の指示だけでなく機械的チェックでどう防ぐか。
- **詳細**: [2026-12-28-user-facing-agent-workflow.md](../notes/2026-12-28-user-facing-agent-workflow.md)
- **ステータス**: `open`

### Q18. プロトタイピング先行（UI 探索型）から正規ビルドへの昇格・汚染防止ルール
- **影響範囲**: Layer 0（`specs/`）、Layer 1（`targets/*/profile.md`）、Layer 2（`build.lock.json`）、Layer 3（`generated/`）、Layer 4B（視覚検証）
- **背景**: 独自 UI のように触りながら仕様を固めたいケースでは、最初から厳格な `specs/` を書くより先に高速な試作品を作って反復する流れが自然である。TessClone では試作品（`v0.1.0-first-prototype`）を初期アンカーとして `generated/` に移行・収束させるパスが実戦で有効だった（[2026-12-27-tessclone-field-report.md](../notes/2026-12-27-tessclone-field-report.md) 1.3節）。
- **論点**:
  1. **探索フェーズの置き場**: 試作品を最初から `targets/<target>/generated/` に置くか、一時的な `prototype/`（または別ブランチ）で作って固まった後に初期アンカー昇格させるか。
  2. **プロトタイプ汚染の防止**: 試作品に含まれる仮実装・場当たり的なクセが `specs/` に誤混入するのをどう防ぐか（例: 昇格時に「仕様化する体験／`profile.md` に逃がす見た目方針／捨てる仮実装」を Triage する簡易手順）。
  3. **昇格タイミングの判定**: 「いつ探索モードを切り上げてロック・Clean Rebuild 可能性（[ADR 0009](../decisions/0009-flexible-regeneration-with-rebuildability-invariant.md)）の規律へ移行するか」をエージェントがどう提案・実行するか。
- **選択肢**:
  - 案A: 最小ルール（`AGENTS.md` に「試作品が固まったら初期アンカーとしてロックし、`specs/` へ逆整理する」方針のみ記載）
  - 案B: 明示的な `prototype → anchor` 昇格チェックリスト（`specs/` 対象 / `profile.md` 対象 / 破棄対象 の3分類と Layer 4A/4B 接続）をテンプレート標準フローに組み込む
- **詳細**: [2026-12-28-user-facing-agent-workflow.md](../notes/2026-12-28-user-facing-agent-workflow.md)
- **ステータス**: `open`

