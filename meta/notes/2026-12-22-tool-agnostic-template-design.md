# 2026-12-22 設計メモ: テンプレート段階でのツール非拘束化（Contract-First）

## 議論の要点
- ユーザーの問題提起: 「ビルドテンプレートの段階でツールを限定する理由はあるか。各フェーズの入出力のみ定義して、手段（最善のツール選定／性能の良い LLM 自身の直接作業）は実行時の LLM に任せるスタイルでよいのでは？」
- 整理した結論候補:
  - **「ツール名」を固定する理由は弱い**（ツールの陳腐化、LLM進化への追従阻害、対象アプリ未定段階での過剰適合）。
  - 一方で **「完全に無制約（入出力だけ）」にすると壊れる境界** がある:
    1. 検証の独立性（Layer 4 の自己採点バイアス防止）
    2. キャッシュ冪等性の決定論性（Layer 2 のハッシュ・差分判定）
    3. 大規模時の網羅性・コンテキスト枯渇（`-1A` の Recall）
    4. 成果物スキーマの相互運用性（セッション／モデルをまたぐ継続利用）
    5. 実行者の監査可能性（`executor` の記録）
    6. 環境汚染・セキュリティのガードレール
  - したがって、**「入出力契約＋必須性質（Invariant）＋`executor` 記録」を固定し、具体的な実行手段（ツール／LLM直接作業）は非拘束とする** 方針（[RFC 0004](../rfcs/0004-tool-agnostic-phase-contracts.md) の案C）が有力候補。

## 更新したドキュメント
- 新規: [../rfcs/0004-tool-agnostic-phase-contracts.md](../rfcs/0004-tool-agnostic-phase-contracts.md)
- 更新: [../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md)（Q4 をツール拘束ポリシーの論点へ更新しリンク）
- 更新: [../README.md](../README.md)（RFC 0004・本メモを索引に追加）

## 決定（2026-12-22 追記）
- テンプレートは入出力契約と必須性質のみを固定（Contract-First）する一方で、「現在できること」を定めるために実行側では一時的にツールを固定する。
- **ツールの決定タイミングと寿命**: **ターゲット（Layer 1）を定める際にツールも決定・固定し、ツールを変更するときはそのターゲットの寿命とする**（新ツール採用時は新ターゲットを作成）。
- [../decisions/0007-contract-first-and-target-bound-toolchain.md](../decisions/0007-contract-first-and-target-bound-toolchain.md) として `accepted` に昇格。
- [../rfcs/0004-tool-agnostic-phase-contracts.md](../rfcs/0004-tool-agnostic-phase-contracts.md) と [../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md) の Q4 を `resolved` に更新し、派生境界論点を **Q14** に登録。
- [../architecture.md](../architecture.md) を契約・性質ベース＆ターゲット固定ツール方針に更新。

## 追記: ターゲット単位の3段階バージョニング案（検討中）
- 「ツール変更を絶対に禁止するのではなく、変更度合いでターゲットのバージョン／寿命を分ける」案:
  - **Minor 変更**: 同一ツールのバージョンアップ（キャッシュ維持・差分更新寄り）
  - **Major 変更**: 互換性のある別ツールへの変更（系譜維持・全体再検証）
  - **別ターゲット作成**: 全く異なるツール（非互換）を採用する場合
- 議論ポイント:
  - 「互換性がある」の判定軸は Layer 0（全ターゲット共通）ではなく **Layer 1〜3（`plan.yaml` / `build.lock.json` / `generated/` の系譜）を引き継げるか** とすると明確。
  - 同一ツールでも破壊的メジャー変更や LLM モデル系列の交代を Minor に置くか Major に上げるかは要整理。
- 反映先: [../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md) の Q14（`open` のまま保持）。

## 朝の作業終了時点のまとめ（2026-12-22 07:36 JST）
- **確定事項**:
  - テンプレート段階では特定ツールを限定せず、入出力契約・必須性質・`executor` 記録のみを定義（Contract-First）。
  - ターゲット（Layer 1）定義時に採用ツールを固定。
  - ツール変更は3段階バージョニングで管理: **Minor**（同一ツールのバージョンアップ）/ **Major**（互換性のある別ツールへの変更）/ **別ターゲット作成**（全く異なるツール・非互換な変更）。
  - すべて [../decisions/0007-contract-first-and-target-bound-toolchain.md](../decisions/0007-contract-first-and-target-bound-toolchain.md)（`accepted`）に反映済み。
  - [../rfcs/0004-tool-agnostic-phase-contracts.md](../rfcs/0004-tool-agnostic-phase-contracts.md)・Q4 は `resolved` 化済み。
- **次回再開時の候補**:
  - [../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md) の Q14（同一ツールの破壊的更新・モデル世代変更の扱い、`patch` 段の有無、公開repo継続性、Layer -1 のツール寿命、旧ターゲット凍結規約）。
  - または [../rfcs/0002-meta-auto-commit-strategy.md](../rfcs/0002-meta-auto-commit-strategy.md)（Q10）・[../rfcs/0003-multi-repo-workspace-layout.md](../rfcs/0003-multi-repo-workspace-layout.md)（Q11・Q12）、提案中の ADR 0003 / 0004 の確定検討。
