---
sources:
  S1:
    name: "プロダクトナレッジのリポジトリ設計書"
    url: "https://github.com/takechi-labs/jayt-knowledgebase-shared/blob/main/deliverable/プロダクトナレッジのリポジトリ設計書.md"
    checked: "2026-12-27"
---

# clone する場所の理由

[判断ファイル](../references/clone-placement.md)

## 答え方の理由

### 0. 判断全体

- （知見）「運用の手順」「制約」の節を写した。（出典：S1）

### 1. 親リポジトリは、1台に1か所だけ clone する

1. 記録なし

### 2. サブモジュールごと clone し、LFS と、commit の前のフックを入れる

1. 記録なし

### 3. プロジェクトからは、フォルダの直下に置いたリンクのフォルダで使う

1. 記録なし

### 4. 読めないサブモジュールがあると、サブモジュールごとの clone は、エラーで終わるものとして扱う

1. 記録なし

## 判断定数の理由

なし
