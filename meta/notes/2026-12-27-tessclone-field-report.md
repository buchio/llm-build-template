# 2026-12-27: TessClone 実戦適用フィードバック（Field Report）

`llm-build-template` 方式（Layer -1〜4）を最初の実プロジェクト **TessClone**（`/home/buchio/Source/TessClone` / `buchio/jtess` commit `30fa867`, 対象: Classic Mac OS 9 商用アプリ Tess 1.75 PowerPC）に適用して回した際の実践知見・有効だったパターン・残ギャップをまとめる。

> **注記**: 本メモは実戦での観測・検証ログであり、ここに記載した設計案を勝手に `accepted` にするものではない。テンプレート規約への反映は RFC / ADR を通じて合意後に昇格する。

---

## 1. 有効だったパターン

### 1.1 ブラックボックス Oracle 型 Lifting（ソース無しバイナリ対応）
- 想定（ADR 0004）は `upstream/` にソースコードがある Fork だったが、**ソースが存在しない商用バイナリ**でも Layer -1 の 4 フェーズ構造がそのまま機能した。
  - **-1A Structural Indexing**: ソース AST の代わりに、メニュー構成・パレット構成・ファイル構成・証跡目録（`lifting/traces/index.md`）を索引化。
  - **-1B Behavioral Harvesting**: エミュレータ（SheepShaver）＋ UI 自動操作（Wayland + XWayland では `XTest` ではなく `libX11` `XSendEvent` のウィンドウ直接送信）＋ スクリーンショット採取（`XGetImage`、`XImage.data` は `c_void_p` で受ける・座標はピクセル色走査で安定化）で動的 Oracle 化。
  - **-1C Reverse Spec Extraction**: `lifting/observed/tess-1.75.md` に `CONTRACT` / `QUIRK` / `IMPL_DETAIL` / `UNKNOWN` タグ＋`provenance`（証跡ID）付きで記録。あわせて人間が参照しやすいよう観測事実のみの `lifting/reference-manual.md` を補助ドキュメントとして分離整備した。
  - **-1D Triage**: `lifting/triage.yaml` で `ADOPT` / `DROP` / `DIVERGE` に仕分けし、`specs/baseline/` と `specs/divergences/` へ昇格。
- **著作権・再配布境界の明文化**: 実機バイナリ・ディスクイメージ・抽出リソース・生スクリーンショット・実出力サンプルは Git 管理対象外（`.gitignore`）とし、リポジトリには **テキスト要約と証跡IDの対応のみ** を残す運用が安全かつ再現性を両立できた。

### 1.2 `lifting/backlog.md` による採取タスク分割とスコープ外明示
- `UNKNOWN` や詳細未確認の領域を、**優先度（P1〜P4）× 関連 `OBS-*` ID × 手順 × 完了条件** のチェックリストとして `lifting/backlog.md` に切り出すことで、別セッション／別エージェントへ綺麗に委譲して `CAP-01`〜`CAP-14` まで完走できた。
- 冒頭に **「対象外（採取しないもの）」**（印刷、旧式フォーマット、署名機能、登録機能など）を明示したことで、実機探索の深追い・コンテキスト肥大化を防げた。

### 1.3 既存プロトタイプの「初期アンカー移行」パス
- 最初に雑に作った動作プロトタイプ（`v0.1.0-first-prototype`）を捨てずに、**`targets/web-classic/generated/` の初期アンカーとして取り込み `build.lock.json` で固定**した。
- その後、`lifting/` → `specs/` → `specs/conformance/` の順で差分を確定し、Conformance テストが検出した実バグ（例: `F₁¹/F₁³`・`W₁¹/W₁²`・`W₂¹/W₂³` の表記取り違え、Rosette の Orbifold 表記、Heesch 26種→29種、マスター辺規則、`p6m` すべり鏡映軸）を **1ユニットずつ修正・再ロック** できた。
- 教訓: ゼロからの生成だけでなく、「**既存コード → 初期アンカー登録 → 仕様・テスト先行修正 → 差分収束**」は極めて実用的なオンボーディング経路。

### 1.4 数学的不変条件（Invariant）ベースの Conformance ベクター
- 出力が膨大なドメインでは、全描画結果のピクセル比較だけでなく、**言語非依存の JSON テストベクターに不変条件を落とす**手法が非常に強かった。
  - 例（対称群）: 総数（24+7+17=48）、表記対応（Fejes Tóth / IUC / Orbifold）、単位胞変換数、`det = ±1` の等長性・向き保存性、ジェネレータトグル点灯マトリクス（24/24）。
  - 例（Heesch 29種）: 辺数・記号・対称群、**エッジペアリング対合性（`pair[pair[i]] === i`）**、マスター辺本数と `C` 半辺数。

### 1.5 UI / 対話アプリの 2 層検証（Q1 への実証）
- **Layer 4A（決定論的コア検証）**: `node tools/run-conformance.mjs` で数学・変換・データ契約を終了コード判定。
- **Layer 4B（視覚・対話検証）**: Headless ブラウザ撮影＋目視比較でレイアウト・描画バグ（`[hidden]` 上書き、Z-fighting、重なり等）を検出。

### 1.6 実戦で使えた最小ゼロ依存スキーマ（Q8 への実証例）
※ 非規範的な参考例（ADR 0007 によりテンプレート自体はツール・形式を強制しない）。

**`targets/<target>/plan.yaml`**
```yaml
target: web-classic
version: 1
executor:
  kind: llm-agent
  note: Initial anchor migrated from v0.1.0-first-prototype
units:
  symmetry:
    inputs:
      - specs/constitution.md
      - specs/baseline/symmetry-groups.md
      - specs/schemas/symmetry-groups.schema.json
      - specs/conformance/symmetry-vectors.json
      - targets/web-classic/profile.md
    outputs:
      - targets/web-classic/generated/js/symmetry.js
    depends_on: []
    conformance: [symmetry]
```

**`targets/<target>/build.lock.json`**
```json
{
  "target": "web-classic",
  "version": 1,
  "units": {
    "symmetry": {
      "inputHash": "<sha256>",
      "outputHash": "<sha256>",
      "inputs": { "specs/...": "<sha256>" },
      "outputs": { "targets/web-classic/generated/js/symmetry.js": "<sha256>" }
    }
  },
  "updatedAt": "2026-12-27T..."
}
```

**`lifting/triage.yaml`**
```yaml
version: 1
source: "Tess 1.75 (PowerPC) via SheepShaver oracle"
entries:
  - id: OBS-SYM-03
    decision: ADOPT # ADOPT | DROP | DIVERGE
    target_spec: specs/baseline/symmetry-groups.md
    note: "..."
```

---

## 2. 実践で見えたギャップ・改善候補

1. **`build.lock.json` に `executor` 情報が未収録**（ADR 0007 との整合）
   - 現状は `plan.yaml` 冒頭の自由記述メモのみ。どの LLM / モデル / ツール版で各ユニットが生成・検証されたかを `build.lock.json` に残す最小スキーマが未定義。
2. **Layer 4 検証ランナーと `plan.yaml` の乖離**
   - `tools/run-conformance.mjs` は `plan.yaml` の `conformance:` 配列を動的解釈せず、テスト種別をスクリプト内にハードコードしている。
3. **YAML パーサの制約**
   - `check-lock.mjs` は依存ゼロのため `plan.yaml` のインデント固定サブセットを手書きパースしている（`conformance: [symmetry]` 等のインライン配列に拡張する際やコメント付き行で壊れやすい）。
4. **`OBS-*` ID トレーサビリティの自動検査が未整備**
   - `lifting/observed/` → `lifting/triage.yaml` → `specs/` → `specs/conformance/` の参照漏れ（`ADOPT` 済みなのに `specs/` 未反映、またはテスト未接続）を機械検出するチェックがあると安心。
5. **単一ターゲット段階での `specs/` 更新漏れ防止**
   - `lifting/observed/` に採取済み事実が増えても、`triage.yaml` で `ADOPT` 昇格して初めて `specs/` が正になるという原則を `AGENTS.md` に明文化しておくと、未仕分け項目の誤採用を防ぎやすかった。
   - **→ TessClone 側の `AGENTS.md` に追加した 5 つの厳守ルール（コンテキスト局所化 / Spec-as-Source 順守 / 決定と観測の分離 / ブラックボックス著作権境界 / 外部決定論的検証）はテンプレート側にも汎用化しやすい。**

---

## 3. 権利関係・クリーンルーム上の懸念事項

商用・プロプライエタリな既存アプリをブラックボックス Oracle 型 Lifting で再実装する際、**Git 管理対象外にするだけでは解消しない論点** が存在する（以下は法的助言ではなく、設計・運用上のリスク整理）。

1. **著作権（アセット・文書・表現）**
   - バイナリ・ディスクイメージ・抽出リソース（画像/`cicn`/HTML/ドキュメント）・生スクリーンショット・実機が出力したサンプルファイル等は複製物にあたり、リポジトリへのコミットや再配布を避ける必要がある。
   - **仕様化（`lifting/observed/` → `specs/`）の表現境界**: ドキュメントや画面文言・UI 配置の逐語コピーは避け、**機能・数学的契約・状態遷移（Idea）** を自分の言葉で抽象化して記述する。
   - 数学的対象（平面対称群 48 種、Heesch–Kienzle 28/29 型など）自体は一般的な事実・理論だが、特定ソフト独自の分類順序・図案・サンプル作品（例: チュートリアル図案やデモプリセット）の再現には注意が必要。
2. **EULA / ライセンス（解析・逆コンパイル・エミュレーション）**
   - 商用ソフトや評価版の EULA にリバースエンジニアリング・逆アセンブル・逆コンパイル禁止条項、あるいはエミュレーション/譲渡条件の制限が含まれる場合がある。
   - **解析手法の境界**: 「操作・観測（UI 自動操作・入出力比較）」に留めるのか、「バイナリ内の文字列・リソース解析」まで踏み込むのかでリスクが変わるため、事前にスコープ方針を明記する必要がある（実務上はクリーンルーム設計で **解析担当** と **実装担当** を分けることが検討対象になる）。
3. **LLM への入力（外部送信・秘密/著作物の取り扱い）**
   - 抽出リソース・スクリーンショット・逆コンパイル断片・独自ドキュメントをクラウド LLM API へ投入する行為自体が、契約上・著作権上のリスクやログ保持・学習利用ポリシーとの抵触を生む可能性がある。
4. **商標・ブランド・ルック＆フィール**
   - 元アプリ名・会社名・ロゴ・固有のアプリアイコン・特徴的な名称を公開リポジトリ名・UI・ドキュメントに使うと商標・不正競争上の懸念が生じる可能性がある（例: 互換表記であっても誤認混同を避ける）。
   - 特定の OS 外観（例: クラシック Mac OS 9 風テーマ）の模倣は、実装の `targets/<target>/profile.md`（Layer 1）に隔離し、公開前にトレードドレス・固有アセット混入がないか点検する。
5. **公開範囲と `targets/` の切り分け**
   - 非公開の `lifting/`・`meta/` と、公開する `targets/`（[RFC 0003](../rfcs/0003-multi-repo-workspace-layout.md) Q12）を分けることで、証跡や参照資料の意図しない流出リスクを抑えられる一方、生成物（デモプリセット・文言・アイコン・コード）が汚染されていないかの最終チェックが必要。
6. **実務上の推奨チェック（未確定・RFC 0001 Q15 で検討）**
   - 対象ソフトのライセンス／EULA と配布方針（私的利用か公開 OSS か商用か）の確認
   - 「UI/入出力のブラックボックス観測のみ」か「静的解析込み」かの境界宣言
   - 解析役と実装役の分離（クリーンルーム運用の要否）
   - 公開リポジトリでの名称・ロゴ・チュートリアル素材・スクリーンショットの差し替え方針
   - 必要に応じて法務専門家への確認

---

## 4. 関連ドキュメント
- [../architecture.md](../architecture.md)
- [../decisions/0004-reverse-spec-lifting-and-triage.md](../decisions/0004-reverse-spec-lifting-and-triage.md)
- [../decisions/0007-contract-first-and-target-bound-toolchain.md](../decisions/0007-contract-first-and-target-bound-toolchain.md)
- [../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md)（Q1, Q6, Q8, Q14, Q15）
- [../side-questions.md](../side-questions.md)（SQ-001〜SQ-005）
- 続報: [2026-12-28-tessclone-field-report-followup.md](2026-12-28-tessclone-field-report-followup.md)（バイナリ差分プローブ・Divergence 撤回・Lockfile 運用）
