# 2026-12-27 作業メモ: 総合ガイド（`GUIDE.md`）の作成と定期更新ルール化

## 実施内容
- トップレベルに [`GUIDE.md`](../../GUIDE.md) を新規作成。
  - コンセプト（なぜ必要か・身近なたとえ・4原則）
  - 確定済み ADR 0001〜0010 と未決論点（Q7〜Q12・Q14）の切り分け
  - 技術面の平易な解説（Layer -1〜4、2段階冪等性、`clean`/`patch` と Rebuildability Invariant、Contract-First と 3段階管理、Layer 0 最小契約3点、Hard Fork 前提の Lifting、`meta/` 分離、用語ミニ辞典）
  - 独立プロトタイプ `buchio/llm-build-proto`（`calc`: Go + Python、`tools/build.py`）の検証実例
  - 簡単な利用方法（Template Repository からの始め方・普段の変更サイクル・Fork 時手順・最小ルール5つ）
  - 更新・メンテナンス方針（同期対象・チェックリスト・定期実行の仕組み）
- [`README.md`](../../README.md) の「主なドキュメント」先頭に `GUIDE.md` へのリンクを追加。
- [`AGENTS.md`](../../AGENTS.md) にセクション「3. `GUIDE.md` の定期更新・同期ルール」を追加し、変更時確認・定期チェック・基準コミット更新ルールを明記。
- Antigravity の定期タスク（cron: `0 9 * * 1` / `Asia/Tokyo`、毎週月曜 09:00 JST）を設定し、`GUIDE.md` の基準コミット以降の差分チェック・更新を自動実行できるようにした。

## 参照基準（作成時点）
- `buchio/llm-build-template`: `e7d54ca`（`GUIDE.md` 作成前の HEAD）
- `buchio/llm-build-proto`: `97032a5`

## 補足
- `GUIDE.md` の設置先は、[ADR 0005](../decisions/0005-meta-docs-isolation.md) で `docs/meta/` を避けて並列性を優先した方針に合わせ、トップレベル `GUIDE.md` を採用。
- 既存の未決論点（Q7〜Q12・Q14）のステータス変更はなし。
