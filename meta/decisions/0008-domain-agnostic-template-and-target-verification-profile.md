---
id: "0008"
title: "テンプレートは対象システムを限定せず、性質と検証手段はターゲット・Lifting仕様で定義する"
status: accepted
date: 2026-12-22
supersedes: null
affects: ["Layer -1", "Layer 0", "Layer 1", "Layer 4"]
---

# ADR 0008: テンプレートは対象システムを限定せず、性質と検証手段はターゲット・Lifting仕様で定義する

## 背景
- [RFC 0001](../rfcs/0001-open-questions.md) の Q1（対象システムの性質: UI / OS依存 vs コアロジック）および Q6（Layer -1 解析対象の規模・言語・既存テストの充実度）では、対象アプリの特性によって検証ハーネスや解析手段が大きく変わる点が論点になっていた。
- しかし本リポジトリ（`llm-build-template`）は特定アプリ向けの設計ではなく再利用可能なテンプレートであり（[ADR 0006](0006-template-repository.md)）、[ADR 0007](0007-contract-first-and-target-bound-toolchain.md) で「テンプレートは入出力契約と必須性質のみを定義する（Contract-First）」と決定している。
- 同じアプリケーションであっても、プラットフォームごとに UI 形態・対話性・OS固有API などの性質が異なることは自然であるため、テンプレート段階で対象システムを限定する理由はない。

## 決定
1. **対象システムの非限定（Domain-Agnostic Template）**
   - テンプレート段階では、対象システムの種類（CLI / GUI / Web / モバイル / OSネイティブ / バックエンド等）、規模、採用言語、既存テストの充実度を限定しない。
2. **Forward Build（Layer 0 / Layer 1 / Layer 4）の責務分離（Q1 解決）**
   - **Layer 0（Canonical Spec）**: プラットフォーム横断の振る舞い・状態遷移・データ契約・抽象受入条件（What）を定義する。
   - **Layer 1（Target Profile）**: 対象システムのターゲット固有の性質（UI形態、対話性、OS固有API・シグナル、非機能制約など）を **ターゲットの仕様の一部** として明記し、あわせて **Layer 0 の契約をそのターゲットで検証するための外部検証ハーネス（Layer 4 の実行手段・アダプタ・検証可能な境界）** をセットで定義する。
   - **テンプレートが固定する契約**: 特定種類のハーネスを強制せず、「ターゲット仕様（Layer 1）で対象性質に応じた外部検証手段（Layer 4）と検証境界を明示すること」のみを必須とする。
3. **Reverse Spec / Lifting（Layer -1）の責務分離（Q6 解決）**
   - 解析対象システムの言語・規模・既存テストの充実度はテンプレートで前提を置かず、**各プロジェクトの Lifting 入力条件** として扱う。
   - 構造解析手段（`-1A`: 決定論的解析器の選定や規模に応じた使い分け）および振る舞い採取手段（`-1B`: 既存テスト転用 / ファジング / 実行トレース採取 等）は、そのプロジェクトの対象特性に応じて決定する。
   - **テンプレートが固定する契約**: `-1A` の網羅性証跡、`-1B` の Characterization Test Vectors、`-1C` の分類タグ（`CONTRACT` / `QUIRK` / `IMPL_DETAIL` / `UNKNOWN`）と `provenance` の入出力契約のみを必須とする。

## 結果・トレードオフ
- **メリット**:
  - [ADR 0007](0007-contract-first-and-target-bound-toolchain.md) の Contract-First 原則と完全に一貫し、テンプレートの適用範囲と寿命を広く保てる。
  - 同一アプリ内で「CLI ターゲット」「Web GUI ターゲット」「OSネイティブターゲット」など性質の異なるターゲットを無理なく併存させられる。
  - 既存テストが薄い／特殊な言語のレガシーシステムを Fork する場合も、テンプレート構造を変えずにプロジェクト側の `-1A` / `-1B` 手段選定で吸収できる。
- **トレードオフ**:
  - UI や OS 固有 API など自動検証が難しい領域を持つターゲットでは、どこまでを自動検証（決定論的ハーネス）し、どこを境界外とするかを各ターゲットの `profile.md` で丁寧に定義する責務が生じる。
  - テンプレート側では「各フェーズの契約定義（`profile.md` に書くべき必須項目など）」を明確にしておく必要がある。

## 関連
- 解決した論点: [RFC 0001](../rfcs/0001-open-questions.md) の Q1・Q6
- 関連 ADR: [ADR 0003](0003-two-tier-idempotency.md), [ADR 0004](0004-reverse-spec-lifting-and-triage.md), [ADR 0006](0006-template-repository.md), [ADR 0007](0007-contract-first-and-target-bound-toolchain.md)
