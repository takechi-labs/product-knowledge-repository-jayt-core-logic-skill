---
sources:
  S1:
    name: "プロダクトナレッジのリポジトリ設計書"
    url: "https://github.com/takechi-labs/jayt-knowledgebase-shared/blob/main/deliverable/プロダクトナレッジのリポジトリ設計書.md"
    checked: "2026-12-27"
---

# Git LFS と Obsidian の設定の理由

[判断ファイル](../references/attachment-setup.md)

## 答え方の理由

### 0. 判断全体

- （知見）「Git LFS の設定」「Obsidian の設定」「制約」の節を写した。（出典：S1）

### 1. 画像と資料（HTML を除く）の実体は、Cloudflare R2 に置き、リポジトリごとに分ける

1. 記録なし

### 2. 画像と資料の拡張子を、大きさに関わらず LFS の対象にする

1. （知見）「Git LFS の設定」の節は、HTML を対象にしないのは、変更の差分を読めるようにするためとしている。（出典：S1）

### 3. 鍵は `.lfsconfig` に入れて配る

1. 記録なし

### 4. Obsidian の「Files and links」を、決まった値にする

1. 記録なし

### 5. LFS で管理する画像と資料は、GitHub の画面では表示されないものとして扱う

1. 記録なし

## 判断定数の理由

なし
