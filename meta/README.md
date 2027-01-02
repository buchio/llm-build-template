# `meta/` ディレクトリガイド

`meta/` は、**このリポジトリにおけるビルドシステム自体のメタ設計・意思決定・検討課題・調査メモ** を保存する場所です。
アプリケーションの正典仕様（将来配置する `specs/`）とは完全に分離し、ビルドの入力・ハッシュ計算の対象外として扱います。

## 構成

- [architecture.md](architecture.md) — 現在のメタ構造スナップショット（Layer -1〜4 の全体像と既存ソリューション対応表）
- [side-questions.md](side-questions.md) — 本筋以外の派生疑問・アイデア・後で調べたいことの退避場所（Parking Lot）
- `decisions/` — ADR（Architecture Decision Records）。合意済みの決定（`accepted`）、提案中（`proposed`）、却下・置換済み（`rejected` / `superseded`）
  - [0001-spec-as-source-with-ir-cache.md](decisions/0001-spec-as-source-with-ir-cache.md)
  - [0002-multi-platform-code-isolation.md](decisions/0002-multi-platform-code-isolation.md)
  - [0003-two-tier-idempotency.md](decisions/0003-two-tier-idempotency.md)
  - [0004-reverse-spec-lifting-and-triage.md](decisions/0004-reverse-spec-lifting-and-triage.md)
  - [0005-meta-docs-isolation.md](decisions/0005-meta-docs-isolation.md)
  - [0006-template-repository.md](decisions/0006-template-repository.md)
  - [0007-contract-first-and-target-bound-toolchain.md](decisions/0007-contract-first-and-target-bound-toolchain.md)
  - [0008-domain-agnostic-template-and-target-verification-profile.md](decisions/0008-domain-agnostic-template-and-target-verification-profile.md)
  - [0009-flexible-regeneration-with-rebuildability-invariant.md](decisions/0009-flexible-regeneration-with-rebuildability-invariant.md)
  - [0010-spec-format-delegation-and-minimal-layer0-contract.md](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md)
  - [0011-user-facing-agent-workflow-and-four-entry-modes.md](decisions/0011-user-facing-agent-workflow-and-four-entry-modes.md)
- `rfcs/` — 未決の検討課題・比較検討・設計提案
  - [0001-open-questions.md](rfcs/0001-open-questions.md) — 現在の未決論点バックログ
  - [0002-meta-auto-commit-strategy.md](rfcs/0002-meta-auto-commit-strategy.md) — `meta/` の自動コミットと履歴肥大化防止の折衷案
  - [0003-multi-repo-workspace-layout.md](rfcs/0003-multi-repo-workspace-layout.md) — git submodule なしのマルチrepo配置と `AGENTS.md` 共有
  - [0004-tool-agnostic-phase-contracts.md](rfcs/0004-tool-agnostic-phase-contracts.md) — テンプレート段階でのツール非拘束化（入出力契約のみ定義）
- `notes/` — 対話・ブレスト・調査ログの要約
  - [2026-12-22-initial-build-system-exploration.md](notes/2026-12-22-initial-build-system-exploration.md)
  - [2026-12-22-tool-agnostic-template-design.md](notes/2026-12-22-tool-agnostic-template-design.md)
  - [2026-12-22-concrete-workflow-sketch.md](notes/2026-12-22-concrete-workflow-sketch.md)
  - [2026-12-24-prototype-validation-plan.md](notes/2026-12-24-prototype-validation-plan.md)
  - [2026-12-27-guide-and-maintenance-rule.md](notes/2026-12-27-guide-and-maintenance-rule.md)
  - [2026-12-27-blackbox-app-field-report.md](notes/2026-12-27-blackbox-app-field-report.md)
  - [2026-12-28-blackbox-app-field-report-followup.md](notes/2026-12-28-blackbox-app-field-report-followup.md)
  - [2027-01-02-blackbox-app-field-report-part3.md](notes/2027-01-02-blackbox-app-field-report-part3.md)
  - [2027-01-02-blackbox-app-field-report-part4.md](notes/2027-01-02-blackbox-app-field-report-part4.md)
  - [2027-01-02-blackbox-app-field-report-part5.md](notes/2027-01-02-blackbox-app-field-report-part5.md)
  - [2026-12-28-user-facing-agent-workflow.md](notes/2026-12-28-user-facing-agent-workflow.md)

## ドキュメント運用ルール

### 昇格フロー
`side-questions.md` / `notes/`（疑問・探索） → `rfcs/`（選択肢比較・未決課題） → `decisions/`（確定: `accepted`） → `specs/`・`targets/*/profile.md`・`tools/`（実効化）

### ADR フロントマター規約（軽量 MADR 形式）
```yaml
---
id: "0001"
title: "短いタイトル"
status: accepted # proposed | accepted | rejected | superseded
date: 2026-12-22
supersedes: null
affects: ["Layer 0", "Layer 2"]
---
```

- **削除しない**: ボツ案や旧方針も消さず、`status: rejected` または `superseded`（と `superseded_by`）を付けて残す。将来の再検討（堂々巡り）を防ぐメモリになる。
- **ステータスを厳密にする**: ユーザーと合意した要件だけを `accepted` とし、提案段階の設計は `proposed` のままにする。
