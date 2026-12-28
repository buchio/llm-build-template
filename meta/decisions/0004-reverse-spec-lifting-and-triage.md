---
id: "0004"
title: "Fork用途における Reverse Spec / Lifting 層と Triage 分離"
status: accepted
date: 2026-12-24
supersedes: null
affects: ["Layer -1", "Layer 0"]
---

# ADR 0004: Fork用途における Reverse Spec / Lifting 層と Triage 分離（Hard Fork 前提）

## 背景
- 既存システムを Fork して発展させる場合、既存コードからそのまま Canonical Spec を一発生成すると、元言語の都合・歴史的ワークアラウンド・暗黙のバグが混入し、マルチプラットフォーム化で破綻する。
- 一方で、Upstream 更新を差分追従する Tracking Fork（`provenance` 逆引き＋Spec レイヤ 3-way merge）は機構が複雑で未検証であり、テンプレート段階から必須・標準機能として抱えると過剰設計になりやすい（[RFC 0001](../rfcs/0001-open-questions.md) Q5）。

## 決定
1. **任意層としての Layer -1（Reverse Spec / Lifting）と4フェーズ分離**
   - 既存システムを Fork する場合に限り、Forward Build（Layer 0〜4）の手前に **Layer -1（Reverse Spec / Lifting）** を置き、以下の4フェーズに分離する。
   - **-1A Structural Indexing**: AST・コールグラフ・依存DAG・外部I/O境界を抽出し、網羅性証跡を付す（対象規模・言語に応じて決定論的解析を優先しつつ手段はプロジェクト選択 → [ADR 0007](0007-contract-first-and-target-bound-toolchain.md)・[ADR 0008](0008-domain-agnostic-template-and-target-verification-profile.md)）。
   - **-1B Behavioral Harvesting**: 既存システムを Oracle として入出力フィクスチャ（Characterization Test Vectors）を採取する（既存テスト転用／ファジング／トレース採取等は対象に応じて選定）。
   - **-1C Reverse Spec Extraction**: 依存DAGの葉からボトムアップに `observed-spec` を抽出する。各条項に分類タグ（`CONTRACT` / `QUIRK` / `IMPL_DETAIL` / `UNKNOWN`）と `provenance` を付与する。
   - **-1D Triage & Promotion**: 人間が各条項を `ADOPT` / `DROP` / `DIVERGE` に仕分け、Layer 0（`specs/`）へ昇格させる。
2. **Hard Fork を唯一の基本モデルとする（Tracking Fork 機構はテンプレートに含めない）**
   - Layer -1 は **Hard Fork（1回 Lifting＋Triage して Layer 0 を起こしたら Upstream から切り離す）** を基本モデルとする。
   - 後日 Upstream の最新版に追従したくなった場合は、複雑な差分マージ機構（`provenance` 逆引き・Spec 3-way merge）は用いず、**最新の Upstream から再 Lifting（最初に戻る）し、必要であれば独自変更を再適用する** ことで対応する。
   - これにより、`provenance` は初回 Triage で人間が根拠を確認するための一時証跡に留め、継続保守コストを負わない。
   - ただし出自追跡・再 Lifting・個別 Cherry-pick の起点として、**初回 Lifting 元の Upstream SHA（origin メタデータ）** を記録する。また再 Lifting 時の独自変更再適用を容易にしたいプロジェクトでは、`baseline/` と `divergences/` の分離管理を任意運用として採ってよい。

## 結果・トレードオフ
- **メリット**:
  - 実装詳細や歴史的バグの汚染を防ぎつつ、未検証で重い Tracking Fork 同期機構をテンプレートから排除し、構造をシンプルに保てる。
  - [ADR 0007](0007-contract-first-and-target-bound-toolchain.md)（世代交代）および [ADR 0009](0009-flexible-regeneration-with-rebuildability-invariant.md)（Clean Rebuild 可能性）の「複雑な差分維持よりクリーンに作り直す」思想と一貫する。
- **トレードオフ**:
  - 大規模 Upstream に対して高頻度（例: 毎週）で継続追従したい場合は、毎回再 Lifting・再 Triage するコストが高くなる。高頻度 Tracking が実案件で必要になった段階で、別途プロジェクト固有拡張または新規 ADR として検討する。
- **実戦からの補足（2026-12-27 非公開ケース A — [field report](../notes/2026-12-27-blackbox-app-field-report.md)）**:
  - **ブラックボックス Oracle 型**: ソースコードが存在しないバイナリ（商用/レガシーアプリ）でも、エミュレータ実行・UI 自動操作・証跡ID（`provenance`）で同じ -1A〜-1D 構造が機能した。
  - **著作権・再配布境界**: バイナリ・ディスクイメージ・抽出リソース・生スクリーンショット・実出力サンプルは Git 管理対象外とし、`lifting/` にはテキスト要約と証跡IDのみを置く（EULA・クリーンルーム境界・商標・外部LLM送信等の追加懸念は [RFC 0001 Q15](../rfcs/0001-open-questions.md) で継続検討）。
  - **採取バックログ（`lifting/backlog.md`）**: `UNKNOWN` 項目を優先度・手順・完了条件付きで切り出し、スコープ外（`DROP` 予定）を冒頭に明示すると探索の発散を抑えられる。
- **関連・未決事項**: `observed-spec` の粒度と人間レビュー負荷は [../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md) の Q7、成果物フォーマット詳細は Q8、権利関係・クリーンルーム境界は Q15 で継続検討する。
