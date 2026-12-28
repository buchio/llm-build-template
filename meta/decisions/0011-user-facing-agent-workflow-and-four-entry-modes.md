---
id: "0011"
title: "ユーザー非意識型エージェントワークフローと4つの入口モードを中核コンセプトとする"
status: accepted
date: 2026-12-28
supersedes: null
affects: ["Layer -1", "Layer 0", "Layer 1", "Layer 2", "Layer 3", "Layer 4", "AGENTS.md", "tools/"]
---

# ADR 0011: ユーザー非意識型エージェントワークフローと4つの入口モードを中核コンセプトとする

## 背景
- Layer -1〜4 の内部構造（`specs/`・`plan.yaml`・`build.lock.json`・ハッシュ判定等）を前提にワークフローを描くと、「人間がテンプレートの規約やコマンドを理解して操作する」体験のように見えてしまう課題があった。
- 実際の利用像では、**ユーザーはテンプレート内部の詳細を理解せず、自然言語でエージェントに「こんなアプリが欲しいので `llm-build-template` を使って」と依頼するだけ** である。
- また、実戦適用（[非公開ケース A レポート](../notes/2026-12-27-blackbox-app-field-report.md) / [続報](../notes/2026-12-28-blackbox-app-field-report-followup.md)）と UI 開発の要求を踏まえると、開発の入口は「ゼロから仕様を書く」「ソースコードを Fork する」の 2 択だけではなく、より多様な進め方を包摂する必要がある。

## 決定
1. **エージェント裏方モデル（User-Facing Agent Workflow）を中核コンセプトとする**
   - `llm-build-template` は「人間が覚えるビルドツール」ではなく、**「エージェントを規律づける裏方契約＋最小の決定論的検証基盤」** として設計する。
   - ユーザーは自然言語での意図伝達・要所の判断（承認ゲート）のみを担い、仕様ファイル管理・差分判定・独立ビルド・外部検証はエージェントが裏方で回す。
2. **4 つの入口モードを第一級のワークフローとして扱う**
   - 次の 4 パターンを標準的な入口とし、状況に応じた組み合わせと、共通の「日常の仕様変更・差分更新・外部検証ループ」への合流を前提に設計する。
     1. **ゼロから作る（Greenfield）**: 対話で要件・テスト例を整理して `specs/` を立ち上げる。
     2. **ソースから Fork（White-box Lifting）**: `upstream/` を入力に Layer -1（Hard Fork 前提: [ADR 0004](0004-reverse-spec-lifting-and-triage.md)）を回して昇格する。
     3. **既存アプリの挙動を参考にする（Black-box Reference）**: ソース無しでも操作・画面・入出力・保存往復の差分プローブ等で観測し、抽象仕様＋自作の合成テストへ昇格する。
     4. **触りながら決める（UI / 体験プロトタイピング先行）**: 高速に試作品を作って対話で磨き、固まった段階で仕様・テストを吸い上げて初期アンカーとしてロック登録する。

## 結果・トレードオフ
- **メリット**:
  - ユーザーの学習コストを極小化しつつ、Spec-as-Source・プラットフォーム分離・決定論的検証の規律を維持できる。
  - 実戦適用（Case A）で確認されたパターン（ブラックボックス Oracle・初期アンカー移行・2層検証）がテンプレートの中心思想として一貫する。
- **未決事項・重要な二律背反（継続検討）**:
  - **公開テンプレートとしての規律 vs 手元検証の自由（[RFC 0001](../rfcs/0001-open-questions.md) Q15）**: モード 3（既存アプリ参照）を公開テンプレートで扱う際、単なる丸コピー用途への悪用を抑止する規律と、手元での自由な検証体験をどう両立させるか。
  - **実行メカニズム細部（Q16）**: `plan.yaml` 更新トリガー・`public_api_hash` 抽出・Layer 2/4 スクリプト委譲境界。
  - **エージェント対話契約・規律維持（Q17）**: 承認ゲートの粒度・平易な報告フォーマット・エージェントが `specs/` 更新をサボって `generated/` を直接直す事故の防止。
  - **プロトタイプ昇格・汚染防止（Q18）**: 探索フェーズの置き場、`specs/` / `profile.md` / 破棄対象への 3 分類 Triage、移行タイミング。

## 関連
- 整理メモ: [2026-12-28-user-facing-agent-workflow.md](../notes/2026-12-28-user-facing-agent-workflow.md)
- 実戦知見: [2026-12-27-blackbox-app-field-report.md](../notes/2026-12-27-blackbox-app-field-report.md), [2026-12-28-blackbox-app-field-report-followup.md](../notes/2026-12-28-blackbox-app-field-report-followup.md)
- 関連 ADR: [ADR 0004](0004-reverse-spec-lifting-and-triage.md), [ADR 0007](0007-contract-first-and-target-bound-toolchain.md), [ADR 0008](0008-domain-agnostic-template-and-target-verification-profile.md), [ADR 0009](0009-flexible-regeneration-with-rebuildability-invariant.md), [ADR 0010](0010-spec-format-delegation-and-minimal-layer0-contract.md)
