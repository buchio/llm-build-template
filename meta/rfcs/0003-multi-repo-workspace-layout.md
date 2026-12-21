---
id: "0003"
title: "git submodule なしのマルチリポジトリ配置と AGENTS.md 共有"
status: open
date: 2026-12-22
affects: ["Repository Structure", "AGENTS.md", "meta/", "specs/", "targets/"]
---

# RFC 0003: git submodule なしのマルチリポジトリ配置と `AGENTS.md` 共有

## 背景・要件
- [RFC 0002](0002-meta-auto-commit-strategy.md) の延長として、`meta/` をはじめ各層を **`git submodule` なしの別リポジトリ** に分ける案が有力になってきた。
- 検討したい2つの論点:
  1. **兄弟リポジトリ（フラット配置）** にするか、**親プロジェクトリポジトリ配下に `.gitignore` でネスト配置** するか。
  2. リポジトリをまたいで **`AGENTS.md` を同期** したい場合、運用で無理なくカバーできるか。

## 配置案の比較

| 観点 | 兄弟リポジトリ（フラット） | 親repo ＋ 配下にネスト（`.gitignore` 管理） |
| :--- | :--- | :--- |
| エージェントの作業ルート | 複数フォルダ or `../meta/` 相対参照が必要 | 親フォルダ1つで全体を俯瞰・制御可能 |
| `AGENTS.md` の配置 | 各repoにコピー or repo外リンクが必要 | 親に1枚置けば全サブrepoへ階層適用可能 |
| 各repoの独立性 | ◎ | ◎（親の `.gitignore` で無視すれば履歴分離） |
| 新規環境構築 | 別途セットアップ手段が必要 | 親を clone → `repos.yaml` / `bootstrap` で一括展開 |
| Git 誤操作リスク | 低 | 低〜中（親の `.gitignore` 設定漏れに注意） |

### 想定レイアウト（親リポジトリ案）
```text
<project>/                        # 親リポジトリ（薄いワークスペース repo）
├── .gitignore                    # meta/, specs/, targets/*, upstream/, lifting/ を ignore
├── AGENTS.md                     # 共通ルールの単一真実源
├── repos.yaml                    # サブrepo定義（URL / デフォルトブランチ / 役割）
├── bootstrap.sh                  # 未cloneサブrepoの取得・同期（軽量）
├── meta/                         # 独立 repo（自動コミット可）
├── specs/                        # 独立 repo（Layer 0）
├── upstream/                     # 独立 repo（Fork元・参照専用）
├── lifting/                      # 独立 repo（Layer -1）
└── targets/
    └── <platform>/               # 独立 repo（Layer 1〜4）
```

## `AGENTS.md` 共有・同期の選択肢

1. **階層読み込みに任せる（同期ゼロ / 最推奨）**
   - 親 `AGENTS.md` に共通ルール（ディレクトリ境界、`meta/` 書き出し必須ルール等）を集約。
   - 各サブrepoの `AGENTS.md` にはそのrepo固有の差分ルールだけを書く。
   - 注意: サブrepo単体をワークスペースルートとして開いた場合や単体 clone した場合は親の `AGENTS.md` が見えない。
2. **親を正としたブロック生成・差分チェック（単独利用も必要な場合）**
   - 親の `bootstrap` / `sync-agents` スクリプトで、各サブrepoの `AGENTS.md` 内の `<!-- BEGIN SHARED --> ... <!-- END SHARED -->` のみを上書き同期する（または「親の `AGENTS.md` を参照」という薄いスタブだけ置く）。
   - 手作業のコピペ同期はドリフトするため避ける。
3. **シンボリックリンク（非推奨寄り）**
   - Windows やサブrepo単体 clone 時に壊れやすく、マルチプラットフォーム前提と相性が悪い。

## 公開境界（`targets/` のみ外部公開するケース）

メタビルドシステム（親repo / `meta/` / `specs/` / `lifting/` / `tools/`）を非公開のまま、**`targets/<platform>/` の各リポジトリだけを外部公開**する可能性を想定する。

この前提は「**親ワークスペース配下に `.gitignore` でネスト配置する独立 repo 構成**」と非常に相性が良い。一方で、以下の境界設計が必須になる。

1. **公開repoにメタ情報を残さない**
   - `targets/<platform>/` 内に非公開の `meta/`・`specs/`・`lifting/`・親repoの存在、ローカルパス、内部ファイル名を書かない。
   - **重要**: `profile.md` / `plan.yaml` / `build.lock.json`（仕様ハッシュや内部写像を含む管理ファイル）は、公開repoの中ではなく **非公開側（例: `build-state/<platform>/` や親repo / `meta/` と同列のプライベートrepo）へ外出し**する選択肢が有力。
   - 公開repo上の `GENERATED FROM SPEC` コメントや CI も、外部から見て不自然でない形（あるいは付けない）にする。
2. **`AGENTS.md` の分離（同期ではなく別人格化）**
   - 親の `AGENTS.md`（`meta/` 書き出しルール等）は **非公開の内部ルール** なので、公開 `targets/<platform>/` には絶対に同期しない。
   - 公開 `targets/<platform>/` に `AGENTS.md` を置く場合は、**外部コントリビュータ＆エージェント向けの公開repo単体ルール**（言語イディオム・ビルド/テスト手順・コーディング規約）だけを書く。
3. **単独完結性**
   - 公開 `targets/<platform>/` は、`specs/` や親repoなしでも単体で `clone`・ビルド・テストが完結する必要がある。
   - `specs/conformance/` や `specs/schemas/` を公開repoにそのまま含めるか、言語ネイティブのテスト／型定義として生成して配置するかは要検討。
4. **外部 PR・Issue の逆反映（Backport）**
   - 外部コントリビュータが公開repoのソースコードを直接修正した場合、「その変更を非公開の `specs/` に Backport し、他プラットフォームへも反映する（あるいはターゲット固有修正として `profile` 相当へ吸収する）」ワークフローが必要になる（[0001-open-questions.md](0001-open-questions.md) の Q9 参照）。

## 備考（現時点のワークスペース事実）
- 2026-12-22 時点の確認では、初期作業ディレクトリ（`next-generation-shell/`）自体は独立した `.git` を持たず親の Git ルート（`/home/buchio`）配下にあったため、同日中にテンプレート雛形を `llm-build-template`（`git@github.com:buchio/llm-build-template.git`）として独立 repo 化した（[ADR 0006](../decisions/0006-template-repository.md)）。

## 判断に必要な情報
1. サブrepo（特に `targets/<platform>/` や `specs/`）を **単独で開いたり外部公開・別環境で単体 clone したりする予定** があるか。
2. `meta/` と `specs/` と `targets/` のリモートリポジトリを **いつ・どこまで分割作成するか**（最初から全分割か、まず `meta/` だけ分離するか）。
3. 親 `AGENTS.md` を同期対象にするか、それとも **公開repo向けと非公開ワークスペース向けで役割を完全分離** するか。
4. `build.lock.json` / `plan.yaml` / `profile.md` を公開 `targets/` に置くか、非公開側に外出しするか。
