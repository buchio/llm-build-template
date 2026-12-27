# 2026-12-28: TessClone 実戦適用 続報（バイナリ解析・Divergence 撤回・Lockfile 運用）

[前回レポート（2026-12-27 / `30fa867`）](2026-12-27-tessclone-field-report.md) の後、**TessClone**（`/home/buchio/Source/TessClone`、`v0.3.0`〜`v0.3.3` / コミット `dada6a4`〜`d3a85e1`）をさらに進めて得られた追加知見をまとめる。

> **注記**: 本メモは実戦での観測・検証ログであり、ここに記載した改善候補を勝手に `accepted` にするものではない。テンプレート規約への反映は RFC / ADR を通じて合意後に昇格する。

---

## 1. 新しく有効性が実証されたパターン

### 1.1 ブラックボックス Oracle の「差分ラウンドトリップ・プローブ」（バイナリ形式解析）
- ソースコード・逆コンパイル無しで、対象アプリの **Save / Save As… / Open…** を往復させるだけで独自バイナリ形式（`tsVWTess` / Big-Endian TLV）を実用レベルまで解析できた。
  - **1要素差分化（Differential Probe）**: フラグ・ロック・グループ階層・曲線制御点などを **1回に1要素だけ** 変えて保存し、TLV 差分を比較することで、未初期化バイトを含む特殊表現（例: `Float96` ゼロセンチネル `w0 === 0x8003`）や型の二重用途（`0x0d` が bool 兼 uint8 周期）まで誤認なく特定できた。
  - **合成 Conformance ベクターによる著作権境界の両立**: 実機出力ファイル（`.tess`）はリポジトリ外に隔離し、`specs/conformance/tess-format-vectors.json` には **100% 自作の合成テストベクター** のみをコミットすることで、権利配慮と決定論的回帰テスト（24/24 PASS）を両立した。

### 1.2 `DIVERGE` の撤回と `baseline/` への再合流（ADR 0004 分離運用の実証）
- 一度 `specs/divergences/web-enhancements.md` に切り出していた独自仕様（Heesch 新規作成時の背景ガイド表示）を、ユーザー方針変更で実機準拠に戻した。
- **`specs/baseline/` と `specs/divergences/` を物理ファイルで分けていた** ため、`divergences/` の1項目を削除し `baseline/` 側へ実機仕様（`HQ-01`）を昇格させるだけで、履歴的にも設計的にも汚染なく撤回できた。

### 1.3 ゼロ依存 Headless ブラウザ視覚検証（Layer 4B の軽量パターン）
- Playwright 等を導入しなくても、**ローカル HTTP サーバー + `google-chrome --headless=new --remote-debugging-port` + Node 22 標準 `WebSocket`（CDP）** の数十行スクリプトだけで、DOM 状態アサーション・`Runtime.exceptionThrown` ゼロ確認・連番スクリーンショット撮影を完結できた。
- 数値・DOM テストだけでは気づきにくい見た目上の差（初期選択エッジの見え方や結合部のシャープさ等）を実画像で素早く確認できる。

### 1.4 成果物へのビルド識別子埋め込み（配信・キャッシュ乖離の防止）
- Web ターゲット等でブラウザキャッシュにより旧生成物を見続ける事故を防ぐため、UI（ステータスバー・About ダイアログ）にバージョン・基準コミット・更新時刻を表示する仕組みが有効だった。

---

## 2. 実践で見えた追加ギャップ・論点

1. **「仕様の誤記・由来整理」による `inputHash` 変動（ADR 0010 / Q8 関連）**
   - `specs/baseline/tess-file-format.md` の由来 ID や型説明を現状に合わせて追記した際、生成コードは1行も変わっていないのに `build.lock.json` のハッシュが変化し、ロック更新が必要になった。
   - 今後「コメント/由来メタデータと機械契約の分離」を行うか、それとも「仕様ファイル変更＝必ず再確認＆再ロック」という単純さを維持するかは検討の余地がある（→ [SQ-006](../side-questions.md)）。
2. **`lifting/`・`triage.yaml`・`observed/` の同期漏れが実際に発生（SQ-003 の実証）**
   - 実装・`specs/` 昇格をテンポよく進める過程で、`triage.yaml` への `OBS-FMT-01`〜`03` 未登録、`observed/` 内の古い「要修正」注記・旧種数メモの残存、`ROADMAP.md` のバージョン遅れが実際に発生し、後日まとめて一括棚卸しする手間が生じた。
   - **→ [SQ-003](../side-questions.md) の軽量トレーサビリティ検査（`ADOPT` 昇格漏れ・旧版表記残りの検出）の価値が実戦で裏付けられた。**
3. **ビルド識別子の `build.lock.json` との自動連動（SQ-007）**
   - 現状は `app.js` 内の手動定数（`BUILD_INFO`）を更新している。`build.lock.json` の短縮ハッシュ・更新時刻等をビルド/ロック時に自動参照・検証できれば、更新忘れを防げる。

---

## 3. 関連ドキュメント
- [2026-12-27-tessclone-field-report.md](2026-12-27-tessclone-field-report.md)
- [../side-questions.md](../side-questions.md)（SQ-003, SQ-006, SQ-007）
- [../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md)（Q8, Q15）
- [../decisions/0004-reverse-spec-lifting-and-triage.md](../decisions/0004-reverse-spec-lifting-and-triage.md)
- [../decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md](../decisions/0010-spec-format-delegation-and-minimal-layer0-contract.md)
