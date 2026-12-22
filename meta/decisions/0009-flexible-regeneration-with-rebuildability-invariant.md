---
id: "0009"
title: "再生成戦略はターゲット・変更種別で選択可とし、Clean Rebuild可能性を不変条件とする"
status: accepted
date: 2026-12-22
supersedes: null
affects: ["Layer 1", "Layer 2", "Layer 3", "Layer 4"]
---

# ADR 0009: 再生成戦略はターゲット・変更種別で選択可とし、Clean Rebuild可能性を不変条件とする

## 背景
- [RFC 0001](../rfcs/0001-open-questions.md) の Q2 では、仕様（Layer 0）変更によりキャッシュミスしたユニットの更新方式として、**Clean Rebuild（ユニット単位のゼロ再生成）** と **Patch / Reconcile（既存生成コードを渡して差分更新）** のどちらを採るかが論点になっていた。
- Clean Rebuild はドリフト防止に強い反面、微小修正でも差分が大きくなりやすく厳格なモジュール境界を要求する。一方 Patch / Reconcile は局所修正のコストと変更ノイズが小さい反面、暗黙の手癖や死んだコードが蓄積するリスクがある。
- [ADR 0007](0007-contract-first-and-target-bound-toolchain.md)・[ADR 0008](0008-domain-agnostic-template-and-target-verification-profile.md) の Contract-First 方針に照らせば、テンプレート段階で再生成アルゴリズムを単一方式に縛る必要はない。

## 決定
テンプレートでは再生成方式を一律固定せず、以下の3つの契約を必須とする。

1. **再生成方式の選択委譲（Layer 1 / 実行時）**
   - 通常のデフォルト方式（`clean` / `patch`）は各ターゲットの仕様（Layer 1: `profile.md` 等）で宣言する。
   - 変更種別（微小修正は `patch`、契約変更や定期刷新は `clean` など）や実行時指定（強制クリーン再生成）による切り替えを許容する。
2. **検証と Lockfile 記録の義務（Layer 2 / Layer 4）**
   - `clean` / `patch` のどちらで更新した場合も、外部検証器による **Layer 4 検証のパス** を必須とする。
   - Layer 2（`build.lock.json`）に、直近の **更新方式（`clean` / `patch`）・入力ハッシュ・`executor`** を記録する。
3. **Clean Rebuild 可能性の原則（Rebuildability Invariant）**
   - 普段の運用を `patch` で回してよいが、生成コード（Layer 3）に Spec（Layer 0）および Target Profile（Layer 1）外の暗黙仕様を逃がしてはならない。
   - **任意のタイミングで対象ユニットを Clean Rebuild しても Layer 4 を通せる状態** を維持する。Clean Rebuild で検証に通らない場合は、生成コードの不具合ではなく **Spec / Target Profile / Conformance Test の記述不足** とみなして上流を補完する。

## 結果・トレードオフ
- **メリット**:
  - 日常の小規模変更は Patch による低ノイズ・低コストな更新ができつつ、Clean Rebuild 可能性を不変条件にすることで Spec-as-Source（[ADR 0001](0001-spec-as-source-with-ir-cache.md)）の純度を保てる。
  - [ADR 0007](0007-contract-first-and-target-bound-toolchain.md) の「別ターゲット作成（世代交代）」とも完全に整合する（いつでもゼロから再構築できる前提が保たれる）。
- **トレードオフ**:
  - Patch 運用を長く続けると暗黙仕様が混入し気づきにくくなるため、定期的または節目（契約変更・リリース前等）に Clean Rebuild 検証を走らせる運用規律が望ましい。

## 関連
- 解決した論点: [RFC 0001](../rfcs/0001-open-questions.md) の Q2
- 関連 ADR: [ADR 0001](0001-spec-as-source-with-ir-cache.md), [ADR 0003](0003-two-tier-idempotency.md), [ADR 0007](0007-contract-first-and-target-bound-toolchain.md), [ADR 0008](0008-domain-agnostic-template-and-target-verification-profile.md)
