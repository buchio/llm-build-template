# 2026-12-24 検証計画メモ: 最小稼働プロトタイプによる実地検証

## 経緯
- ADR 0001〜0010 を確定し、[../architecture.md](../architecture.md) を 5 本の Mermaid 図付きで整理した時点で、机上設計が壮大になりすぎていることを認識。
- 残りの詳細論点（Q7〜Q12・Q14）を机上で詰め続ける前に、**別ディレクトリの独立試作リポジトリで最小の稼働プロトタイプを動かし、実体験から設計・スキーマを発展させる**方針へ切り替えた。

## プロトタイプ仕様（MVP）
- **配置場所**: `/home/antigravity/llm-build-proto`（`llm-build-template` とは完全分離した独立 Git リポジトリ）
- **検証スコープ**: Forward Build コアのみ（Layer 0 → 1 → 2 → 3 → 4、Layer -1 は対象外）
- **題材**: 3ユニット依存 DAG（`lexer` → `parser` → `eval`）を持つ小型式評価 CLI `calc`
- **ターゲット（完全独立・2言語）**: Go + Python
- **実地検証シナリオ**:
  1. 初回ビルド（両ターゲット生成 → Layer 4 共通 Conformance Test 全通過 → `build.lock.json` 確定）
  2. 無変更再実行（全ユニット キャッシュヒット＝生成スキップ）
  3. 局所 Spec 変更（1ユニットのみキャッシュミス → `patch` 更新 → Layer 4 検証 → Lock 更新）
  4. 生成コードの手編集検知（出力ハッシュ不一致の検知）
  5. 強制 Clean Rebuild（既存コード非参照の再生成でも Layer 4 を全通過できることの確認）

## 検証後に持ち帰るフィードバック対象
- Q8（`build.lock.json` / `plan` の最小スキーマ・ハッシュ対象）
- Q9（生成コード手編集の検知と扱い）
- Q11・Q12・Q14 の実運用上の肌感

## 実地検証の結果と発見（2026-12-24 実施）
`/home/antigravity/llm-build-proto` で 5 シナリオすべてを稼働確認済み（コミット `eee1d84` → `97032a5`）。

- **確認できたこと**:
  1. 初回ビルド: Go（`go vet`/`go test`/`go build`）と Python（`compileall`/`unittest`）の完全独立2実装が共通 Conformance Test 17/17 を通過し、`build.lock.json` 確定後の `plan` で全 6 ユニット `[HIT]`。
  2. 局所 Spec 変更（`specs/units/eval.md` へ `overflow error` 追加＋`cases.json` 1件追加）: 両ターゲットとも `lexer` / `parser` は `[HIT]` のまま **`eval` のみ `[MISS] (specs changed)`** を検知。パッチ前 `verify` は 17/18 で期待通り失敗。
  3. 混在更新（ADR 0009 実証）: Go の `eval` は `clean`（ゼロ再生成）、Python の `eval` は `patch`（局所更新）で対応し、両ターゲット 18/18 PASS・Lock に `last=clean` / `last=patch` と `executor` を記録。
  4. 手編集検知（Q9 実証）: `targets/python/generated/calc_pkg/lexer.py` にコメントを1行追加したところ、`plan` が即座に `[DIRTY] lexer -> manual edit detected (output hash mismatch)` を検知。
- **動かして見えた新たな気づき（Q8 設計へのフィードバック）**:
  1. **Conformance Test 単独変更時の状態（`REVERIFY`）**: `cases.json` のみ更新した場合、ユニットの `specs` に入っていないと `plan` 上は `[HIT]` に見えてしまう。ターゲット単位で `conformance_hash` を Lockfile に持ち、変更時は「再生成ではなく Layer 4 再検証が必要（`REVERIFY`）」と出すのが自然。
  2. **ユニット外の土台ファイル（`scaffold`）**: `go.mod` や `calc_pkg/__init__.py` のように特定ユニットに属さない共通土台ファイルも、ハッシュ管理対象に含めるか明示境界が必要。
  3. **JSON + 標準ライブラリのみの軽快さ**: `plan.json` + Python 標準ライブラリ単一スクリプト（約250行）だけで外部依存ゼロ・完全決定論的ハッシュ計算が成立した。

