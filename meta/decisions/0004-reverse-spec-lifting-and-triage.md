---
id: "0004"
title: "Fork用途における Reverse Spec / Lifting 層と Triage 分離"
status: proposed
date: 2026-12-22
supersedes: null
affects: ["Layer -1", "Layer 0"]
---

# ADR 0004: Fork用途における Reverse Spec / Lifting 層と Triage 分離

## 背景
既存システムを Fork して発展させる場合、既存コードからそのまま Canonical Spec を一発生成すると、元言語の都合・歴史的ワークアラウンド・暗黙のバグが混入し、マルチプラットフォーム化で破綻する。

## 提案
Forward Build（Layer 0〜4）の手前に **Layer -1（Reverse Spec / Lifting）** を置き、以下の4フェーズに分離する。

1. **-1A Structural Indexing（決定論的）**: AST・コールグラフ・依存DAG・外部I/O境界の抽出（LLM不使用）
2. **-1B Behavioral Harvesting（動的解析）**: 既存システムを Oracle として入出力フィクスチャ（Characterization Test Vectors）を採取
3. **-1C Reverse Spec Extraction（LLM）**: 依存DAGの葉からボトムアップに `observed-spec` を抽出。各条項に分類タグ（`CONTRACT` / `QUIRK` / `IMPL_DETAIL` / `UNKNOWN`）と `provenance` を付与
4. **-1D Triage & Promotion（人間判断）**: 各条項を `ADOPT` / `DROP` / `DIVERGE` に仕分け、Upstream 由来仕様（`specs/baseline/`）と Fork 独自差分（`specs/divergences/`）を分離して Layer 0 に昇格

## 結果・トレードオフ
- メリット: 実装詳細の汚染を防ぎつつ、Tracking Fork 時はコードの `git merge` ではなく **Spec レイヤの 3-way merge** で追従可能になる。
- 未決事項: Hard Fork か Tracking Fork か、`provenance` の粒度、既存テストの充実度に応じた Oracle 化コストは [../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md) で継続検討。
