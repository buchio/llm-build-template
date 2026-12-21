# 2026-12-22 初期検討メモ: LLM時代のマルチプラットフォーム・ビルドシステム

## このセッションで整理した内容

### 1. 出発点の要件
- 定義ドキュメントをソースコード相当（Spec-as-Source）としてアプリケーションを作成する。
- 冪等性の担保とコンテキスト枯渇防止のため、ソースコードを中間生成物（IR）として利用する。
- マルチプラットフォームで各環境に合った言語を採用し、プラットフォームごとにソースコードは完全に別・流用もほとんどしない。
- 既存システムを Fork して発展させる用途にも対応したい。
- 検討結果や未決課題を `meta/` に残し、書き出し忘れ防止に `AGENTS.md` を置く。

### 2. 導出した構造
- **Forward Build（Layer 0〜4）**: [../architecture.md](../architecture.md)、[../decisions/0001-spec-as-source-with-ir-cache.md](../decisions/0001-spec-as-source-with-ir-cache.md)、[../decisions/0002-multi-platform-code-isolation.md](../decisions/0002-multi-platform-code-isolation.md)
- **冪等性の2段階定義（提案）**: [../decisions/0003-two-tier-idempotency.md](../decisions/0003-two-tier-idempotency.md)
- **Reverse Spec / Lifting（Layer -1、提案）**: [../decisions/0004-reverse-spec-lifting-and-triage.md](../decisions/0004-reverse-spec-lifting-and-triage.md)
- **`meta/` 分離保存**: [../decisions/0005-meta-docs-isolation.md](../decisions/0005-meta-docs-isolation.md)

### 3. 調査で確認した既存ソリューション（2025〜2026年動向）
- **仕様駆動開発（SDD）系**:
  - **Tessl**: Spec-as-Source 思想（`specs/` を正とし、`@generate` / `@test` から生成コードを派生、手編集禁止）。レジストリ/Governance 領域へも拡張。
  - **GitHub Spec Kit**: `Constitution` → `Spec` → `Plan` → `Tasks` → `Implement` の標準化されたオープンソースCLI。
  - **OpenSpec**（Fission-AI）: 既存状態に対する Proposal / Delta 仕様で変更管理する軽量CLI。
  - **Kiro**（AWS）: EARS記法による要件定義 → 設計 → タスク分解 → 実装のIDE統合ワークフロー。
- **Reverse Engineering / 構造解析系**:
  - **OSS / 軽量**: Tree-sitter, SCIP / LSP, CodeQL, Joern, Characterization / Differential Testing。
  - **エンタープライズ / 専用事例**: CAST Imaging（MCP連携による構造コンテキスト提供）, vFunction, Morph by Modelcode, AWS Reverse Spec Flow。
- **決定論的契約・ビルド基盤**:
  - スキーマ/契約生成: TypeSpec, Protobuf, OpenAPI, JSON Schema, CUE。
  - ビルドDAG / キャッシュ: Bazel, Buck2, Nix（初期は `just` / `Task` / `Make` 等も選択肢）。

### 4. 結論（現時点）
全要件を単体で満たす完成品ツールはまだ存在しない。したがって、**薄いメタ・オーケストレーション層（Lockfile + 差分駆動 + 検証実行）と `meta/` の設計規律を自前で持ち、各層の要素技術は既存ソリューションを組み合わせる** 方向で検討を進める。

## 次に決めるべき事項
[../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md) の Q1〜Q9 を順に解消する（特に Q1・Q2・Q5・Q6 がスタック選定に直結）。
