---
id: "0010"
title: "Layer 0の記法・形式化度合いはプロジェクトへ委任し、テンプレートは最小契約のみ固定する"
status: accepted
date: 2026-12-24
supersedes: null
affects: ["Layer 0", "Layer 2", "Layer 4"]
---

# ADR 0010: Layer 0の記法・形式化度合いはプロジェクトへ委任し、テンプレートは最小契約のみ固定する

## 背景
- [RFC 0001](../rfcs/0001-open-questions.md) の Q3 では、Layer 0（Canonical Spec）を自然言語（構造化 Markdown / EARS 記法等）中心にするか、データ構造・プロトコル・契約に機械検証可能なスキーマ（Protobuf / JSON Schema / OpenAPI / TypeSpec / CUE 等）をどこまで必須導入するかが論点になっていた。
- 自然言語のみを強制するとプラットフォーム間の解釈ブレが増える一方、特定 IDL や固定的なサブ構成をテンプレートで必須化すると対象ドメインや言語への過剰適合・陳腐化を招く。
- [ADR 0007](0007-contract-first-and-target-bound-toolchain.md)〜[ADR 0009](0009-flexible-regeneration-with-rebuildability-invariant.md) で一貫して採用している Contract-First 原則に照らせば、Layer 0 の記述形式や形式化度合いもテンプレートでは固定しないのが自然である。

## 決定
1. **記法・形式化度合いのプロジェクト委任**
   - テンプレート段階では、Layer 0（`specs/`）の記述形式（自然言語 Markdown 中心か、機械検証スキーマを併用するか、どの IDL / 記法 / ディレクトリ細分化を採るか）を強制しない。
   - [architecture.md](../architecture.md) に記載されている `specs/schemas/`・`specs/conformance/` 等のサブ構成は、必須レイアウトではなく **参考構成例（非規範的）** として扱う。
2. **テンプレートが固定する Layer 0 の最小契約（3点）**
   - **ハッシュ対象境界の明確化**: ビルド入力となる Layer 0 の範囲が明確に定義でき、Layer 2 で決定論的に変更検知できること（`meta/` 等のビルド対象外領域と分離されていること）。
   - **検証可能性（Verifiability）**: Layer 4（外部検証器／Conformance Test）によってマルチプラットフォーム間の振る舞い一致を客観的に検証できること（テストベクター、機械検証スキーマ、仕様由来の自動検証など手段はプロジェクト自由）。
   - **言語・ターゲット非依存**: 特定プラットフォーム固有の実装都合・言語イディオム（How）を Layer 0 に持ち込まないこと（それらは Layer 1 へ分離する）。

## 結果・トレードオフ
- **メリット**:
  - [ADR 0007](0007-contract-first-and-target-bound-toolchain.md)〜[ADR 0009](0009-flexible-regeneration-with-rebuildability-invariant.md) と完全に一貫し、テンプレートが特定ドメイン・特定 IDL に縛られず長寿命を保てる。
  - 小規模アプリでは軽量な Markdown＋テストベクターから始め、プロトコル厳格性が必要なアプリでは Protobuf / JSON Schema / CUE 等を導入するなど、プロジェクト規模と性質に応じた最適な形式化レベルを選べる。
- **トレードオフ**:
  - 仕様の書き方がプロジェクトに委ねられるため、抽象的すぎてプラットフォーム間で解釈が割れた場合は、Layer 4 の Conformance 検証失敗や Clean Rebuild 検証（[ADR 0009](0009-flexible-regeneration-with-rebuildability-invariant.md)）を通じてプロジェクト側で仕様・契約の解像度を上げる運用規律が必要になる。

## 関連
- 解決した論点: [RFC 0001](../rfcs/0001-open-questions.md) の Q3
- 関連 ADR: [ADR 0001](0001-spec-as-source-with-ir-cache.md), [ADR 0003](0003-two-tier-idempotency.md), [ADR 0007](0007-contract-first-and-target-bound-toolchain.md), [ADR 0008](0008-domain-agnostic-template-and-target-verification-profile.md), [ADR 0009](0009-flexible-regeneration-with-rebuildability-invariant.md)
