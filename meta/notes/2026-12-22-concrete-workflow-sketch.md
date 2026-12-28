# 具体的なワークフロー試案（作業手順スケッチ）

> **日時**: 2026-12-22  
> **ステータス**: ドラフト（現時点の ADR / RFC を前提とした想定手順。未確定要素を含む）  
> **前提**: [architecture.md](../architecture.md), [ADR 0001〜0007](../decisions/), [RFC 0001](../rfcs/0001-open-questions.md)  
> **追補（2026-12-28）**: 作成後に `origin/main` で [ADR 0003](../decisions/0003-two-tier-idempotency.md)・[ADR 0004](../decisions/0004-reverse-spec-lifting-and-triage.md)（Hard Fork のみ・Phase 5 は対象外）・[ADR 0008](../decisions/0008-domain-agnostic-template-and-target-verification-profile.md)・[ADR 0009](../decisions/0009-flexible-regeneration-with-rebuildability-invariant.md)（Q2 解決）・[ADR 0010](../decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md)（Q3 解決）が確定済み。また「ユーザーはテンプレ内部を知らず自然言語で依頼するだけ」の視点に立った続編（ブラックボックス参照型・UI プロトタイピング先行を含む）は [2026-12-28-user-facing-agent-workflow.md](2026-12-28-user-facing-agent-workflow.md) を参照。旧メモ内の未決論点 Q15 は `origin/main` で権利関係に採番されたため、起動方式等の論点は **Q16** に繰り下げた。

## 1. 全体像：開発者の立ち位置

このワークフローでは、**人間が直接編集するのは「仕様・設計方針・仕分け判断（Layer -1D / 0 / 1）」だけ** であり、各プラットフォームのソースコード（`targets/<target>/generated/`）は原則 **コンパイル中間物のように自動生成＆検証される** ものとして扱う。

イメージしやすいよう、以下では例として **「ある CLI ツールを `rust-cli` と `ts-cli` の 2 ターゲットにビルドする」** ケースを想定して手順を書き下す。

---

## 2. フェーズ別の作業手順

### Phase 0: プロジェクト作成（1回だけ）
1. **人間**: GitHub の `llm-build-template` から「Use this template」で対象アプリ用のリポジトリを作成する（[ADR 0006](../decisions/0006-template-repository.md)）。
2. **人間**: 開始方針を選ぶ。
   - ゼロから新規開発 → **Phase 1A** へ
   - 既存リポジトリを Fork して発展 → **Phase 1B（Layer -1）** へ

---

### Phase 1A: ゼロから仕様を作る場合（新規開発）
1. **人間 → LLM**: 作りたいアプリの要件・制約を対話で伝える。
2. **LLM**: Layer 0 の正典仕様（`specs/`）のドラフトを生成する。
   - `specs/constitution.md`（不変の原則・セキュリティ・非機能要件）
   - `specs/baseline/`（または機能別 Spec: 振る舞い・入出力・エッジケース）
   - `specs/schemas/`（データ構造・プロトコル・設定スキーマ等）
   - `specs/conformance/`（言語非依存の入出力テストベクター群）
3. **人間（レビュー関門）**: `specs/` の中身をレビューし、曖昧な仕様や抜けを修正して確定・コミットする。

---

### Phase 1B: 既存システムを Fork して始める場合（Layer -1 → Layer 0）
1. **人間**: Fork 元リポジトリの特定コミット SHA を `upstream/` に配置（または参照固定）し、`lifting/sync.lock.json` に記録する。
2. **解析実行（`-1A: Structural Indexing`）**:
   - **実行者**: 静的解析ツール（または小規模なら LLM ＋網羅性チェック）
   - **作業**: `upstream/` のモジュール一覧・依存 DAG・コールグラフ・外部 I/O 境界を抽出し、`lifting/index/` に書き出す。
3. **振る舞い採取（`-1B: Behavioral Harvesting`）**:
   - **実行者**: テストランナー / スクリプト / LLM が用意したハーネス
   - **作業**: `upstream/` の既存システムを実際に動かし（Oracle 化）、入力と出力のペアを `lifting/traces/` に保存する。
4. **仕様の逆抽出（`-1C: Reverse Spec Extraction`）**:
   - **実行者**: LLM（依存 DAG の葉からボトムアップに分割実行）
   - **作業**: `lifting/index/` と `lifting/traces/` を根拠に、`lifting/observed/` へ現状仕様（`observed-spec`）を書き出す。
   - 各条項には分類タグ（`CONTRACT` / `QUIRK` / `IMPL_DETAIL` / `UNKNOWN`）と元コード箇所（`provenance`）が付く。
5. **仕分けと昇格（`-1D: Triage & Promotion`）【最重要の人間関門】**:
   - **人間**: `lifting/triage.yaml`（または生成された一覧）を見て、各条項に判定を付ける。
     - `ADOPT`: そのまま引き継ぐ仕様 → `specs/baseline/` へ昇格
     - `DROP`: 元実装のクセ・バグ・不要機能 → 捨てる
     - `DIVERGE`: Fork 先で意図的に仕様を変える部分 → `specs/divergences/` へ記述
   - 合わせて、採用するテストベクターを `specs/conformance/` に昇格・コミットする。

---

### Phase 2: ターゲット追加と初回ビルド（Layer 1 〜 Layer 4）
例: まず `targets/rust-cli/` を立ち上げる。

1. **ターゲット定義（Layer 1: Tool Binding）**:
   - **人間 ＋ LLM**: `targets/rust-cli/profile.md` を作成する。
     - 言語・ランタイム・設計イディオム・許可する依存クレート
     - **このターゲットで固定するツール一式**（コンパイラ版、リンタ、フォーマッタ、テストランナー、ビルド補助ツール、使用 LLM / 実行系方針 → [ADR 0007](../decisions/0007-contract-first-and-target-bound-toolchain.md)）
   - **LLM → 人間承認**: `targets/rust-cli/plan.yaml` を作成する。
     - `specs/` の各仕様を、Rust 側のどの生成ユニット（モジュール単位）に分割し、どの依存順（DAG）で生成するか、各ユニットの公開契約は何かを定義する。
2. **差分判定（Layer 2: Lockfile Check）**:
   - **実行者**: 決定論的スクリプト / ビルドライバ
   - **作業**: `plan.yaml` の各ユニットについて `hash(対象Spec + 依存先公開契約 + profile.md + executor情報)` を算出。初回は `build.lock.json` が空なので全ユニットが「未生成（dirty）」と判定される。
3. **ユニット別コード生成（Layer 3: Code Generation）**:
   - **実行者**: LLM
   - **作業**: 依存 DAG の葉（依存のない基盤ユニット）から順に 1 ユニットずつ `targets/rust-cli/generated/` に生成する。
   - **コンテキスト局所化**: LLM に渡すのは「対象ユニットの Spec」「依存先ユニットの公開インターフェースだけ」「`targets/rust-cli/profile.md`」のみ。他ターゲット（`ts-cli` 等）や `meta/` は絶対に見せない。
4. **決定論的検証（Layer 4: Verification）**:
   - **実行者**: 外部の決定論的検証器（例: `cargo check` / `cargo clippy` / `cargo test` ＋ `specs/conformance/` 実行アダプタ）
   - **作業**: コンパイル・型検査・リンタ・全 Conformance Test を実行。
   - 失敗時はエラー出力を LLM に返して該当ユニットを修正 → 再度 Layer 4 を実行（**LLM の自己採点は禁止、外部検証器の全パスのみ合格**）。
5. **ロック確定（Layer 2 更新）**:
   - 全検証パス後、入力ハッシュ・生成物ハッシュ・`executor` 情報・検証ステータスを `targets/rust-cli/build.lock.json` に記録し、生成物と一緒にコミットする。
6. **別ターゲット展開**:
   - `targets/ts-cli/` を追加するときは、同じ `specs/` に対して Step 1〜5 を独立して繰り返す（`targets/rust-cli/` は参照しない）。

---

### Phase 3: 日常の機能追加・仕様変更ループ（もっとも頻度の高い作業）
例: 「コマンド引数に `--format json` を追加し、出力形式の仕様を変更したい」

1. **人間 → LLM（仕様変更）**:
   - コードではなく `specs/` を変更する（必要に応じて `specs/changes/` に変更案を作成してレビューしてからマージ）。
   - 対応するスキーマ（`specs/schemas/`）と共通テストベクター（`specs/conformance/`）も同時に追加・更新する。
2. **ビルド実行（ターゲット単位で独立）**:
   - まず `targets/rust-cli` に対してビルドを起動する。
   - **Layer 2（決定論的差分検知）**: 全ユニットの入力ハッシュを再計算し、`build.lock.json` と比較する。
     - 影響のないユニット（例: 設定パーサ・ファイルI/O等）→ **キャッシュヒット（LLM を呼ばず既存コード維持）**
     - 影響があるユニット（例: CLI引数パーサ・出力フォーマッタ等）→ **dirty（再生成対象）**
   - **Layer 3（差分ユニットのみ LLM 生成）**: dirty ユニットだけを依存順に再生成する（Clean Rebuild か Patch かは未決 → RFC 0001 Q2）。
   - **Layer 4（全体検証）**: ビルド・型検査・リンタ・全 Conformance Test（新規追加した `--format json` のテスト含む）を実行する。
   - **Layer 2 更新**: 合格したら `build.lock.json` を更新し、`specs/` と合わせて（または PR 単位で）コミットする。
3. **他ターゲットへの横展開**:
   - `targets/ts-cli` でも同じビルドコマンド／手順を実行する。同じ `specs/` と `conformance/` を通ることで、Rust 版と TS 版の振る舞い一致（振る舞い冪等性）が担保される。

---

### Phase 4: ツール／モデル更新・世代交代（[ADR 0007](../decisions/0007-contract-first-and-target-bound-toolchain.md)）
1. **Minor 変更（例: 同一コンパイラやリンタの小アップデート）**:
   - `profile.md` のツール版を更新 → 既存キャッシュは原則維持、必要に応じ Layer 4 再検証。
2. **Major 変更（例: 互換な別テストランナー等への切替）**:
   - `profile.md` を更新 → `plan.yaml` / `generated/` の系譜を維持しつつ Layer 4 全体再検証を必須化。
3. **非互換なツール刷新（Target Lifetime）**:
   - `targets/rust-cli` は編集せず、新しく `targets/rust-cli-v2` を作成して Phase 2 と同様に `specs/` からビルドする。
   - 同じ `specs/conformance/` や Differential Testing で新旧を比較し、移行できたら旧ターゲットを凍結・アーカイブする。

---

### Phase 5: Upstream 追従（Tracking Fork の場合のみ・未決: Q5）
1. `upstream/` の SHA を新コミットへ進める。
2. `git diff` から変更されたシンボルを特定し、`lifting/observed/` の `provenance` を逆引きして影響する仕様条項だけ `-1C` を再抽出する。
3. 人間が差分を Triage（`-1D`）し、`specs/baseline/` を更新する（`specs/divergences/` との衝突があれば人間が解消）。
4. 以降は **Phase 3（日常の仕様変更ループ）** と全く同じフローで各ターゲットへ反映する。

---

## 3. この手順を描くことで見えてきた「次に詰めるべきポイント」

ワークフローを具体化すると、現時点で「手触り」を決める重要な未決事項がはっきり見えてくる。

1. **起動インターフェース（誰がどう叩くのか）**:
   - 人間がコマンド（例: `build target rust-cli`）を叩いて裏で LLM を呼ぶ形か、対話型エージェント（Antigravity / Claude Code 等）に「`rust-cli` をビルドして」と指示し、エージェントが Layer 2 スクリプト（ハッシュ判定）と Layer 4 検証コマンドを呼び出しながら Layer 3 を自分で書く形か。
2. **再生成のやり方（RFC 0001 Q2）**:
   - Phase 3 で dirty になったユニットを「白紙から作り直す（Clean Rebuild）」か「既存コードを渡して差分修正（Patch）」するか。
3. **人間レビューの負担配分（RFC 0001 Q3, Q7）**:
   - `specs/` と `conformance/` を毎回どこまで厳密に書くか（細かすぎると仕様作成が重くなり、粗すぎると生成がブレる）。
4. **最初の最小プロトタイプ（Dogfooding 対象）**:
   - まずは **Phase 1A → Phase 2 → Phase 3** の最小ループ（Fork なし・小さな題材・2ターゲット）を 1 周手で回してみると、各ファイルの具体スキーマ（Q8）や詰まりどころが一気に明確になる。

---

## 4. 深掘り：仕様変更 → ターゲット反映の具体トレース（最小例）

例: テキスト集計 CLI `wc-lite` に `--format json` を追加するケース。

### 4.1 ファイル構成の前提（仕様を機能単位で分け、`plan.yaml` で写像する）
- `specs/`（Layer 0）
  - `specs/counter.md`（行数・単語数カウント仕様）
  - `specs/formatter.md`（出力フォーマット仕様）
  - `specs/cli.md`（引数・オプション仕様）
  - `specs/conformance/cases.json`（言語非依存の `{ args, stdin, stdout, exit_code }` 集）
- `targets/rust-cli/`（Layer 1〜3）
  - `plan.yaml`: ユニットと Spec・依存関係の対応表
    - `counter`: inputs=`[specs/counter.md]`, deps=`[]`, files=`[generated/src/counter.rs]`
    - `formatter`: inputs=`[specs/formatter.md]`, deps=`[counter]`, files=`[generated/src/formatter.rs]`
    - `cli`: inputs=`[specs/cli.md]`, deps=`[counter, formatter]`, files=`[generated/src/cli.rs]`
  - `build.lock.json`: 前回検証成功時の各ユニットの `input_hash` / `public_api_hash` / `output_hash` / `executor` / `verified`

### 4.2 変更の伝播ステップ
1. **Layer 0 編集**: `specs/cli.md`、`specs/formatter.md`、`specs/conformance/cases.json` を更新（`specs/counter.md` は無変更）。
2. **Plan 確認（必要時のみ）**: 新ユニット追加や依存エッジ追加が必要なら `plan.yaml` を更新（今回は既存ユニット範囲内の変更なので不要）。
3. **Layer 2（決定論的ハッシュ計算）**:
   - `counter`: 入力ハッシュ一致 → **SKIP**（LLM 呼ばず `src/counter.rs` 維持）
   - `formatter`: `specs/formatter.md` 変更でハッシュ不一致 → **DIRTY**
   - `cli`: `specs/cli.md` 変更（および依存先 `formatter` の変更）でハッシュ不一致 → **DIRTY**
4. **Layer 3（DAG 順に 1 ユニットずつ LLM 生成）**:
   - 先に `formatter` を生成（渡す入力: `profile.md` + `specs/formatter.md` + `counter` の公開契約のみ）。
   - `formatter` の公開契約（関数シグネチャ等）が変わった場合、その新契約を `cli` の入力に含めて `cli` を生成（`src/counter.rs` の中身は渡さない）。
   - 補足: 仮に `specs/cli.md` 自体が無変更でも、`formatter` の公開契約ハッシュが変われば `cli` は自動的に dirty になり連鎖更新される。逆に内部実装だけ変わって公開契約が不変なら `cli` はスキップできる。
5. **Layer 4（外部検証器で合否判定）**:
   - `cargo build` / `cargo clippy` / `cargo test` ＋ `targets/rust-cli/` 内の薄いテストハーネスで `specs/conformance/cases.json` を実行。
   - 失敗時はエラー出力を LLM に返して修正 → 再検証（外部検証器の終了コード 0 のみ合格）。
6. **Layer 2 更新**: 合格後、`build.lock.json` に新ハッシュと `executor` を記録してコミット。
7. **他ターゲット反映**: `targets/ts-cli/` 側でも同じ `specs/` と `cases.json` に対して手順 2〜6 を完全独立に実行する（`rust-cli` のコードは一切見ない）。

