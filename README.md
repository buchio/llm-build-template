# llm-build-template

**LLM時代のマルチプラットフォーム・ビルドシステム（Spec-as-Source）** の雛形リポジトリ。

定義ドキュメントをソースコード相当（Layer 0）として管理しつつ、冪等性の確保とコンテキスト枯渇防止のために、プラットフォームごとに完全独立したソースコードを中間生成物（キャッシュ）として保持・検証する構成を検討・整備しています。

## 利用方針

このリポジトリは特定のアプリケーションではなく **テンプレートリポジトリ** です。新しいアプリケーションを作る際は Fork ではなく、GitHub の **Template Repository**（`Use this template`）を使って独立した新規リポジトリとして作成することを想定しています。

## 主なドキュメント

- **[GUIDE.md](GUIDE.md)** — コンセプト・技術面のくわしい解説・プロトタイプ実例・簡単な利用方法を平易にまとめた総合ガイド（定期更新対象）
- [AGENTS.md](AGENTS.md) — エージェント向けの読み込み境界・`meta/` 書き出し必須ルール・`GUIDE.md` 定期更新ルール
- [meta/README.md](meta/README.md) — メタ設計・ADR・RFC・Side Questions・調査メモの索引
- [meta/architecture.md](meta/architecture.md) — Layer -1（Reverse Spec / Lifting）〜 Layer 4 の全体メタ構造
- [meta/rfcs/0001-open-questions.md](meta/rfcs/0001-open-questions.md) — 現在の未決検討課題バックログ
- [meta/side-questions.md](meta/side-questions.md) — 派生疑問・Parking Lot
