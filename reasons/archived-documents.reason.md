---
sources:
  S1:
    name: "プロダクトナレッジのリポジトリ設計書"
    url: "https://github.com/takechi-labs/jayt-knowledgebase-shared/blob/main/deliverable/プロダクトナレッジのリポジトリ設計書.md"
    checked: "2026-12-28"
---

# 古くなった文書の理由

[判断ファイル](../references/archived-documents.md)

## 答え方の理由

### 0. 判断全体

- （知見）「古くなった文書」と「Obsidian の設定」の節を写した。（出典：S1）

### 1. 古くなった知識のせいで、読むと間違える文書を、同じフォルダの中の `_archived/` に移す

1. （知見）「古くなった文書」の節は、検索と AIエージェントが、古くなった情報を読まないようにするためとしている。（出典：S1）

### 2. `_archived/` は、`project/`・`routine/`・`deliverable/` の中にだけ置く

1. 記録なし

### 3. 移すかは、人が決める

1. 記録なし

### 4. AIエージェントは、指示があるまで、`_archived/` の中を読まず、検索の対象にもしない

1. 記録なし

### 5. 移したら、その文書へのリンクと、その文書の中のリンクを、同じ変更で直す

1. 記録なし

### 6. `_archived/` の文書へのリレーションは、残す

1. （根拠）作成者が、残すと決めた。人が、何を置き換えたのかをたどれるようにする。（決定日：2026-12-28）

### 7. Obsidian の「Excluded files」に、`_archived/` のフォルダを、パスの頭から書いて足す

1. （知見）AIエージェントが、同じ語を書いた文書を `deliverable/` と `deliverable/_archived/` に置き、Obsidian の検索で試した。`_archived/` とだけ足すと、2件とも出た。`deliverable/_archived/` と足すと、`deliverable/` の1件だけが出た。（実測：2026-12-28〜2026-12-28・2件）

## 判断定数の理由

なし
