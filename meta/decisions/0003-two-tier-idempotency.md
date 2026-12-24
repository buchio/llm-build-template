---
id: "0003"
title: "冪等性をキャッシュ冪等性と振る舞い冪等性の2段階で定義する"
status: accepted
date: 2026-12-22
supersedes: null
affects: ["Layer 0", "Layer 2", "Layer 4"]
---

# ADR 0003: 冪等性をキャッシュ冪等性と振る舞い冪等性の2段階で定義する

## 背景
LLM は確率的であり、同じ入力から毎回バイト完全一致するソースコードを出力することは原理的に期待できない。

## 決定
ビルドシステムの「冪等性」を次の2段階に再定義して担保する。

1. **キャッシュ冪等性（Layer 2: Lockfile）**
   - 入力ハッシュ（対象 Spec + 依存先公開契約 + Target Profile + 生成ツール/モデル識別子）が変化していないユニットは LLM を呼ばず、既存の生成コードをそのまま維持する。
2. **振る舞い冪等性（Layer 4: Verification）**
   - 再生成が発生した場合でも、決定論的スキーマ・型チェック・コンパイル・言語非依存 Conformance Test をすべてパスすれば「等価な生成物」とみなす。

## 結果・トレードオフ
- メリット: 非決定的な LLM を含みながら、実用的な再現性とプラットフォーム間の挙動一致を確保できる。
- 関連・未決事項: UI/OS依存部分の検証手段は [ADR 0008](0008-domain-agnostic-template-and-target-verification-profile.md) によりターゲット仕様（Layer 1）で定義する。Lockfile の具体スキーマやモデル更新時の再生成トリガー方針は [../rfcs/0001-open-questions.md](../rfcs/0001-open-questions.md)（Q8・Q14）を参照。
