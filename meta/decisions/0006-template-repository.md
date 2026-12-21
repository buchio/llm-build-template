---
id: "0006"
title: "ビルドシステム雛形を Template Repository（llm-build-template）として運用する"
status: accepted
date: 2026-12-22
supersedes: null
affects: ["Repository Structure", "GitHub Workflow"]
---

# ADR 0006: ビルドシステム雛形を Template Repository（`llm-build-template`）として運用する

## 背景
初期の設計検討をアプリ名（`next-generation-shell`）の作業ディレクトリで始めていたが、実際に構築しているのは特定アプリではなく **再利用可能なビルドシステムの雛形** である。

## 決定
- リポジトリ名を **`llm-build-template`**（`git@github.com:buchio/llm-build-template.git`）として独立 Git リポジトリ化する。
- 個別アプリケーションを作成する際は、履歴を引きずる Fork ではなく **GitHub Template Repository（別リポジトリとしてコピー作成）** を利用する。

## 結果・トレードオフ
- メリット: 雛形と各アプリの Git 履歴・責務が綺麗に分離される。
- 補足: テンプレート側の変更を既存アプリへ自動反映する仕組みは持たない（必要なタイミングで選択的に取り込む）。
