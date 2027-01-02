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
- **発生コンテキスト**: 非公開ケース A 実戦適用（[field report](notes/2026-12-27-blackbox-app-field-report.md)）
- **疑問 / アイデア**: ADR 0007 では実行者 `executor` の記録を求めているが、ケース A では `plan.yaml` 冒頭のメモのみで、`build.lock.json` の各ユニットには未収録。ユニット単位に `{ kind, tool, model, version }` を持たせるか、ファイル単位でよいか。
- **ステータス**: `open`
- **メモ / 参照先**: [rfcs/0001-open-questions.md](rfcs/0001-open-questions.md) Q8 / Q14 に関連。

### SQ-002: Conformance ランナーを `plan.yaml` の `conformance:` から動的駆動するか
- **日時**: 2026-12-27
- **発生コンテキスト**: 非公開ケース A `tools/run-conformance.mjs` の運用振り返り
- **疑問 / アイデア**: 現在はテストスイート追加のたびにランナー本体へハードコード追記している。`plan.yaml` に宣言された `conformance:` を動的に読み込む共通インターフェイスをテンプレートで定義すべきか。
- **ステータス**: `open`
- **メモ / 参照先**: [field report](notes/2026-12-27-blackbox-app-field-report.md)

### SQ-003: `OBS-*` → `triage.yaml` → `specs/` → `conformance/` のトレーサビリティ自動検査
- **日時**: 2026-12-27（2026-12-28 続報追記）
- **発生コンテキスト**: 非公開ケース A の `ADOPT` 昇格運用
- **疑問 / アイデア**: 「`ADOPT` 判定したのに `specs/` に未反映」「`lifting/observed/` の未仕分け項目が誤って参照された」を機械検出する軽量リンタ（あるいは Layer 4 チェック）が有効ではないか。
- **ステータス**: `open`
- **メモ / 参照先**: 2026-12-28 の一括棚卸しで `triage.yaml` への一部項目未登録および `observed/` の旧版注記残存が発生（[followup report](notes/2026-12-28-blackbox-app-field-report-followup.md)）。2027-01-02 にも参考リファレンス文書の旧説明（Z 順・矢印形状・辺規則順・旧ビット仕様）残存が再発（[part 3](notes/2027-01-02-blackbox-app-field-report-part3.md)）。

### SQ-004: 既存プロトタイプからの「初期アンカー移行」手順のテンプレート化
- **日時**: 2026-12-27
- **発生コンテキスト**: 非公開ケース A 初期プロトタイプ → `targets/<target>/` 移行
- **疑問 / アイデア**: ゼロから生成するケースより「既にある動くプロトタイプを初期アンカーとして `generated/` に取り込み、仕様と Conformance で徐々に収束させる」ケースが多い。このオンボーディング手順と `tools/` 最小リファレンス例を（非規範的な `examples/` 等として）テンプレートに含めるべきか。
- **ステータス**: `open`
- **メモ / 参照先**: [field report](notes/2026-12-27-blackbox-app-field-report.md)

### SQ-005: `AGENTS.md` テンプレートへの「決定と観測の分離」「著作権境界」「外部決定論的検証」の標準組み込み
- **日時**: 2026-12-27
- **発生コンテキスト**: 非公開ケース A 側 `AGENTS.md` と `llm-build-template/AGENTS.md` の差分比較
- **疑問 / アイデア**: ケース A で有効に機能した 5 つの厳守ルール（コンテキスト局所化 / Spec-as-Source 順守 / 決定と観測の分離 / ブラックボックス著作権境界 / 外部決定論的検証）を `llm-build-template/AGENTS.md` にも標準ルールとして取り込むか。
- **ステータス**: `open`
- **メモ / 参照先**: [field report](notes/2026-12-27-blackbox-app-field-report.md)。2027-01-02 に「微調整スキップ」「`specs/` と `generated/` の並列編集」という形骸化が発生し、禁止事項＋報告義務を明文化した（[part 3 §1.6](notes/2027-01-02-blackbox-app-field-report-part3.md)）。

### SQ-006: `specs/` の説明・由来修正による不要な `inputHash` 変動の扱い
- **日時**: 2026-12-28
- **発生コンテキスト**: 非公開ケース A `specs/baseline/` 配下の仕様書整備（[followup report](notes/2026-12-28-blackbox-app-field-report-followup.md)）
- **疑問 / アイデア**: 生成コードが変わらない由来 ID・表現修正だけで `inputHash` が変わる。厳密なバイト単位ハッシュ（シンプルさ優先）のままでよいか、それとも `REVERIFY` 相当・フロントマター分離などの区別を持たせるか。
- **ステータス**: `open`
- **メモ / 参照先**: [rfcs/0001-open-questions.md](rfcs/0001-open-questions.md) Q8 / [decisions/0010](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md) に関連。

### SQ-007: `build.lock.json` 由来のビルド識別子を成果物 UI へ自動反映するか
- **日時**: 2026-12-28
- **発生コンテキスト**: 非公開ケース A でのブラウザキャッシュ確認用 `BUILD_INFO` 表示（[followup report](notes/2026-12-28-blackbox-app-field-report-followup.md)）
- **疑問 / アイデア**: 手動定数の更新忘れを防ぐため、`build.lock.json` の短縮ハッシュ・更新時刻・`executor` をターゲット成果物（Web ステータスバー / CLI `--version`）へ反映・整合チェックする規約を持つべきか。
- **ステータス**: `open`
- **メモ / 参照先**: [rfcs/0001-open-questions.md](rfcs/0001-open-questions.md) Q8 に関連。

### SQ-008: Git 外隔離「実コーパス＋Side-by-Side 比較」の Layer 4B 標準パターン化
- **日時**: 2027-01-02
- **発生コンテキスト**: 非公開ケース A の実作品コーパス互換検証（[part 3](notes/2027-01-02-blackbox-app-field-report-part3.md)）
- **疑問 / アイデア**: 合成 Conformance ベクターが全通過していても、実コーパスでは未観測ビット・旧版互換・破損ノード等の盲点が大量に見つかる。著作権境界を守ってリポジトリ外に隔離した実コーパスと Oracle 出力の Side-by-Side コンタクトシート比較を、Layer 4B の推奨ワークフローとして整理すべきか。
- **ステータス**: `open`
- **メモ / 参照先**: [2027-01-02-blackbox-app-field-report-part3.md](notes/2027-01-02-blackbox-app-field-report-part3.md)

### SQ-009: Layer 0 の自己完結性（Self-Containment）チェックリスト
- **日時**: 2027-01-02
- **発生コンテキスト**: 非公開ケース A の他プラットフォーム実装に向けたドキュメント同期（[part 3](notes/2027-01-02-blackbox-app-field-report-part3.md)）
- **疑問 / アイデア**: 「`specs/` 単体（既存 `targets/` や Oracle 非参照）で再実装できるか？」を点検するチェックリスト（座標系規約・描画定数/アルファ/Z 順・ヒット判定優先順・正典シードデータ表・初期要素と通常要素の共通モデル）を設けるべきか。
- **ステータス**: `open`
- **メモ / 参照先**: [decisions/0009](decisions/0009-flexible-regeneration-with-rebuildability-invariant.md) / [decisions/0010](decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md) に関連。

### SQ-010: 摂動・不変条件ベース Conformance テストの推奨パターン
- **日時**: 2027-01-02
- **発生コンテキスト**: 非公開ケース A のプリセット群ペアリング検証（[part 3](notes/2027-01-02-blackbox-app-field-report-part3.md)）
- **疑問 / アイデア**: 静的データ表の一致検証に加え、幾何・物理・数学系仕様では「合成摂動を入力して対称性・連続性・閉合誤差などの不変条件を確認する」テストを Layer 4 の定番パターンとしてテンプレート文書で推奨するか。
- **ステータス**: `open`
- **メモ / 参照先**: [2027-01-02-blackbox-app-field-report-part3.md](notes/2027-01-02-blackbox-app-field-report-part3.md)

### SQ-011: Layer 0 先行変更（並列編集禁止）の機械ゲート化
- **日時**: 2027-01-02
- **発生コンテキスト**: 非公開ケース A で「`AGENTS.md` に原則を書いても微調整スキップ・同一ターン並列編集が発生した」失敗（[part 3 §1.6](notes/2027-01-02-blackbox-app-field-report-part3.md)）
- **疑問 / アイデア**: 文章上のルールだけでなく、`targets/*/generated/` を変更するコミット／PR で `specs/` 差分または明示的な `[no-spec-change]` 宣言を要求する軽量チェック（pre-commit / CI / agent hook）および、エージェントが Layer 0 完了前に生成物へ触れないようガードする仕組みをテンプレートへ組み込むべきか。
- **ステータス**: `open`
- **メモ / 参照先**: `SQ-005` / [2027-01-02-blackbox-app-field-report-part3.md](notes/2027-01-02-blackbox-app-field-report-part3.md)。続く 13 連続 PR（第4報 6 PR + 第5報 7 PR）ではルール運用のみで逸脱ゼロを達成（[part 4 §1.1](notes/2027-01-02-blackbox-app-field-report-part4.md)、[part 5 §1.1](notes/2027-01-02-blackbox-app-field-report-part5.md)）。

### SQ-012: 公開プレビュー形式＋埋め込みメタデータ方式の標準パターン化
- **日時**: 2027-01-02
- **発生コンテキスト**: 非公開ケース A の標準保存形式刷新（独自 JSON → 名前空間付き `<metadata>` + CDATA JSON 埋め込み SVG、レガシー形式は読込専用、[part 4 §1.2](notes/2027-01-02-blackbox-app-field-report-part4.md)）
- **疑問 / アイデア**: 編集系アプリにおける「プレビュー可能な公開形式＋埋め込みメタデータ（`DOMParser` 安全読込・クリーン出力トグル・DOM 非依存の純粋ユニットによる Conformance 往復検証）」をテンプレートの推奨設計パターン（またはガイド記事）としてまとめるべきか。
- **ステータス**: `open`
- **メモ / 参照先**: [2027-01-02-blackbox-app-field-report-part4.md](notes/2027-01-02-blackbox-app-field-report-part4.md)

### SQ-013: 静的 Web ターゲットの公開ゲート・モバイル実機検証チェックリスト
- **日時**: 2027-01-02
- **発生コンテキスト**: 非公開ケース A の GitHub Pages 公開および iPhone / 低身長画面での実測検証（[part 4 §1.4](notes/2027-01-02-blackbox-app-field-report-part4.md)、[part 5 §1.3・§1.5](notes/2027-01-02-blackbox-app-field-report-part5.md)）
- **疑問 / アイデア**: 静的 Web ターゲット向けに、① CI デプロイ前検証ゲート直結（成果物のみ配信）、② 固定高バー破綻・スクロールバー幅・ダイアログページング、③ iOS Safari `-webkit-user-select` / `-webkit-touch-callout` 抑止、④ 単指仮操作とマルチタッチの衝突ロールバック、`pointercancel` 処理、**2 本指回転のデフォルト OFF（トグル化）**、⑤ `Web Share API` 段階導入、⑥ **ローカル検証サーバーの `Cache-Control: no-store` 必須化**、をまとめた非拘束チェックリストを `GUIDE.md` 等へ追加するか。
- **ステータス**: `open`
- **メモ / 参照先**: [2027-01-02-blackbox-app-field-report-part4.md](notes/2027-01-02-blackbox-app-field-report-part4.md) / [2027-01-02-blackbox-app-field-report-part5.md](notes/2027-01-02-blackbox-app-field-report-part5.md)

### SQ-014: UI 表現と内部モデル／実動作の整合チェック観点
- **日時**: 2027-01-02
- **発生コンテキスト**: 非公開ケース A の公開後ドッグフーディング（[part 5 §1.2・§1.4](notes/2027-01-02-blackbox-app-field-report-part5.md)）
- **疑問 / アイデア**: 編集系アプリで頻発する① 動的アイコンと描画／ヒット判定／エクスポートの未連動、② `input` イベント中の即クランプ＋上書きによる入力破綻（小範囲は `<select>`、連続値は確定時正規化）、③ 回転追従しない操作ハンドル、④ メニュー表記と未配線ショートカットのヘルプ混入、⑤ 破壊的操作前の署名比較型 dirty 判定、を `specs/baseline/` 作成・レビュー時の標準チェックリストへ組み込むか。
- **ステータス**: `open`
- **メモ / 参照先**: [2027-01-02-blackbox-app-field-report-part5.md](notes/2027-01-02-blackbox-app-field-report-part5.md)

