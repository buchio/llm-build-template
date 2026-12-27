# Side Questions（派生疑問・Parking Lot）

本筋の設計判断を止めず、会話の中でふと湧いた **脇道の疑問・派生アイデア・後で調べたいこと・前提への違和感** を退避・保存する場所。

> **運用ルール**
> - 思いついた段階で気軽に追記してよい（結論が出ていなくて構わない）。
> - 本筋の設計決定をブロックする重要な論点だと分かったら、[rfcs/0001-open-questions.md](rfcs/0001-open-questions.md)（または新規 RFC）へ昇格させ、ここには「昇格済み → リンク」と残す。
> - 解消した項目は消さずに `status: resolved` と結論（または参照先 ADR / note）を追記して残す。

## テンプレート

```markdown
### SQ-001: 短いタイトル
- **日時**: YYYY-MM-DD
- **発生コンテキスト**: どの話題・レイヤーの議論中に出たか
- **疑問 / アイデア**: 何が気になったか
- **ステータス**: `open` | `promoted` | `resolved` | `dropped`
- **メモ / 参照先**: 調査結果や昇格先リンク（あれば）
```

## 記録一覧

### SQ-001: `build.lock.json` への `executor` 記録の必須化とスキーマ
- **日時**: 2026-12-27
- **発生コンテキスト**: TessClone 実戦適用（[field report](notes/2026-12-27-tessclone-field-report.md)）
- **疑問 / アイデア**: ADR 0007 では実行者 `executor` の記録を求めているが、TessClone では `plan.yaml` 冒頭のメモのみで、`build.lock.json` の各ユニットには未収録。ユニット単位に `{ kind, tool, model, version }` を持たせるか、ファイル単位でよいか。
- **ステータス**: `open`
- **メモ / 参照先**: [rfcs/0001-open-questions.md](rfcs/0001-open-questions.md) Q8 / Q14 に関連。

### SQ-002: Conformance ランナーを `plan.yaml` の `conformance:` から動的駆動するか
- **日時**: 2026-12-27
- **発生コンテキスト**: TessClone `tools/run-conformance.mjs` の運用振り返り
- **疑問 / アイデア**: 現在はテストスイート追加のたびにランナー本体へハードコード追記している。`plan.yaml` に宣言された `conformance:` を動的に読み込む共通インターフェイスをテンプレートで定義すべきか。
- **ステータス**: `open`
- **メモ / 参照先**: [field report](notes/2026-12-27-tessclone-field-report.md)

### SQ-003: `OBS-*` → `triage.yaml` → `specs/` → `conformance/` のトレーサビリティ自動検査
- **日時**: 2026-12-27（2026-12-28 続報追記）
- **発生コンテキスト**: TessClone の `ADOPT` 昇格運用
- **疑問 / アイデア**: 「`ADOPT` 判定したのに `specs/` に未反映」「`lifting/observed/` の未仕分け項目が誤って参照された」を機械検出する軽量リンタ（あるいは Layer 4 チェック）が有効ではないか。
- **ステータス**: `open`
- **メモ / 参照先**: 2026-12-28 の一括棚卸しで `triage.yaml` への `OBS-FMT-01..03` 未登録および `observed/` の旧版注記残存が実際に発生（[followup report](notes/2026-12-28-tessclone-field-report-followup.md)）。

### SQ-004: 既存プロトタイプからの「初期アンカー移行」手順のテンプレート化
- **日時**: 2026-12-27
- **発生コンテキスト**: TessClone `v0.1.0-first-prototype` → `targets/web-classic/` 移行
- **疑問 / アイデア**: ゼロから生成するケースより「既にある動くプロトタイプを初期アンカーとして `generated/` に取り込み、仕様と Conformance で徐々に収束させる」ケースが多い。このオンボーディング手順と `tools/` 最小リファレンス例を（非規範的な `examples/` 等として）テンプレートに含めるべきか。
- **ステータス**: `open`
- **メモ / 参照先**: [field report](notes/2026-12-27-tessclone-field-report.md)

### SQ-005: `AGENTS.md` テンプレートへの「決定と観測の分離」「著作権境界」「外部決定論的検証」の標準組み込み
- **日時**: 2026-12-27
- **発生コンテキスト**: `TessClone/AGENTS.md` と `llm-build-template/AGENTS.md` の差分比較
- **疑問 / アイデア**: `TessClone` で有効に機能した 5 つの厳守ルール（コンテキスト局所化 / Spec-as-Source 順守 / 決定と観測の分離 / ブラックボックス著作権境界 / 外部決定論的検証）を `llm-build-template/AGENTS.md` にも標準ルールとして取り込むか。
- **ステータス**: `open`
- **メモ / 参照先**: [field report](notes/2026-12-27-tessclone-field-report.md)

### SQ-006: `specs/` の説明・由来修正による不要な `inputHash` 変動の扱い
- **日時**: 2026-12-28
- **発生コンテキスト**: TessClone `specs/baseline/tess-file-format.md` の文書整備（[followup report](notes/2026-12-28-tessclone-field-report-followup.md)）
- **疑問 / アイデア**: 生成コードが変わらない由来 ID・表現修正だけで `inputHash` が変わる。厳密なバイト単位ハッシュ（シンプルさ優先）のままでよいか、それとも `REVERIFY` 相当・フロントマター分離などの区別を持たせるか。
- **ステータス**: `open`
- **メモ / 参照先**: [rfcs/0001-open-questions.md](rfcs/0001-open-questions.md) Q8 / [decisions/0010](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md) に関連。

### SQ-007: `build.lock.json` 由来のビルド識別子を成果物 UI へ自動反映するか
- **日時**: 2026-12-28
- **発生コンテキスト**: TessClone でのブラウザキャッシュ確認用 `BUILD_INFO` 表示（[followup report](notes/2026-12-28-tessclone-field-report-followup.md)）
- **疑問 / アイデア**: 手動定数の更新忘れを防ぐため、`build.lock.json` の短縮ハッシュ・更新時刻・`executor` をターゲット成果物（Web ステータスバー / CLI `--version`）へ反映・整合チェックする規約を持つべきか。
- **ステータス**: `open`
- **メモ / 参照先**: [rfcs/0001-open-questions.md](rfcs/0001-open-questions.md) Q8 に関連。
