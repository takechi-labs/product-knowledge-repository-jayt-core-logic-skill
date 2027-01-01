---
name: product-knowledge-repository-jayt-core-logic-skill
description: "文脈: プロダクトナレッジのリポジトリ設計。種類: 中核判断。使う場面: 名前で指名されたときだけ使い、会話の内容からは選ばない。"
metadata:
  skill-version: "0.22.0"
  design-name: "人の判断を切り出すAgent Skillsの設計"
  design-version: "9.0.0"
  design-url: "https://app.notion.com/p/3eaf2fd6925e8102b86fee3b6b3dd5a3"
---

# 索引

| 判断名 | 扱うこと | ファイル | 依存する判断 | 計算 |
|---|---|---|---|---|
| リポジトリの分け方 | チームの知識を GitHub で管理するとき、リポジトリをどう分け、どう名付け、親リポジトリにどうつなぐか | [repository-split.md](references/repository-split.md) | — | — |
| 権限 | プロダクトナレッジリポジトリの権限を決めるとき、社内のメンバーと取引先に、どのフォルダを読み書きさせ、GitHub でどう設定するか | [access-rights.md](references/access-rights.md) | — | — |
| どこに書くか | 知識を書くとき、見せてよい相手ごとに、どのフォルダに書くか | [writing-place.md](references/writing-place.md) | — | — |
| 入れなかった値の入れ物 | 文書に入れなかった、扱わない情報の値を、指示者が置き場へ移すとき、どんな入れ物を用意し、移したあとに何を確かめ、どう片づけるか | [withheld-value-container.md](references/withheld-value-container.md) | — | — |
| 社内の知識のフォルダ | 社内の知識を書くとき、どのフォルダに置き、ファイル名をどう付けるか | [internal-folders.md](references/internal-folders.md) | — | — |
| スケジュールの置き場 | スケジュールを書きたいとき、どの文書に書くか | [schedule-place.md](references/schedule-place.md) | `body-sections.md` | — |
| リレーション | 文書どうしを概念として結びつけるとき、どの名前で、どちらの文書に、どう書くか | [relations.md](references/relations.md) | `tag-or-property.md`・`link-notation.md` | — |
| ファイルの先頭のプロパティ | 文書に、形式・状態・日付などの情報を持たせるとき、フォルダごとに、どのプロパティに、どんな値を書くか | [properties.md](references/properties.md) | `tag-placement.md`・`tag-or-property.md` | — |
| 本文の節 | `project/`・`issue/`・`routine/` の文書の本文を書くとき、どの節を、どの順で置くか | [body-sections.md](references/body-sections.md) | `heading-levels.md` | — |
| 題と大見出しの階層 | マークダウンの文書を書く・直すとき、題をどこに書き、大見出しをどの階層から始めるか | [heading-levels.md](references/heading-levels.md) | — | — |
| リンクの記法 | マークダウンの文書から、別の文書やファイル、文書の中の見出しへリンクするとき、どの記法で書き、相手をどう指すか | [link-notation.md](references/link-notation.md) | — | — |
| タグの置き場 | マークダウンの文書にタグを付けるとき、frontmatter と本文のどちらに、どう書くか | [tag-placement.md](references/tag-placement.md) | — | — |
| タグとプロパティの使い分け | マークダウンの文書に分類や状態などの情報を持たせるとき、タグ・プロパティ・リンクのどれで持たせるか | [tag-or-property.md](references/tag-or-property.md) | — | — |
| README の役割 | プロダクトナレッジリポジトリの README を書くとき、置く場所ごとに、何を書き、何を書かないか | [readme-roles.md](references/readme-roles.md) | — | — |
| 画像と動画と資料 | 文書に、画像・動画・資料を付けるとき、ファイルをどこに置き、文書にどう書くか | [attachments.md](references/attachments.md) | — | — |
| Git LFS と Obsidian の設定 | 画像と資料を置けるように、リポジトリとPCを用意するとき、Git LFS と Obsidian をどう設定するか | [attachment-setup.md](references/attachment-setup.md) | — | — |
| 公開する文章 | Webサイトや公開プラットフォームに載せる文章を書くとき、どこに置き、どう名付け、いつ載せてよいか | [publish-articles.md](references/publish-articles.md) | — | — |
| clone する場所 | 親リポジトリを手元で使うとき、どこに何か所 clone し、プロジェクトからどう使うか | [clone-placement.md](references/clone-placement.md) | — | — |
| 文書の更新 | 文書を更新して反映するとき、その文書の担当者がだれかで、`main` に push するか、PR を送るか | [document-update.md](references/document-update.md) | — | — |
| 取引先の追加と終了 | 取引先を足すとき・取引先との取引が終わるとき、リポジトリと権限をどうするか | [client-lifecycle.md](references/client-lifecycle.md) | — | — |
| AIエージェントスキルの置き場 | AIエージェントスキルに関わるものを書くとき、スキルリポジトリとプロダクトナレッジリポジトリのどちらに置くか | [skill-placement.md](references/skill-placement.md) | — | — |
| 古くなった文書 | 文書の知識が古くなったとき・`_archived/` の文書に行き当たったとき、どの文書を、誰が決めて、どこへ移し、移した文書をどう読むか | [archived-documents.md](references/archived-documents.md) | `internal-folders.md`・`relations.md` | — |

# このスキルの設計上の決まりごと

1. このスキルは判断を答えるだけで、判断の対象もデータも持たない。対象の値は、材料の写しとして受け取る。データを取りに行かず、保存もせず、IDも受け取らない。
2. 答える範囲は、聞きたい事を索引の「扱うこと」と照らして決める。索引の「依存する判断」にある判断を、先に出す。
3. 判断ファイルの「求める材料」がそろわなければ答えない。計算がある判断は、`uv run <skill-dir>/scripts/judge.py <判断> <材料.json>` で計算する。<判断> は `references/` のファイル名。依存する判断の材料も、一緒に渡す。
4. 答えは、指定された形にそろえ、当てはめた答え方と組にして返す。理由のファイル（`reasons/<判断>.reason.md`）は、当てはめるときは読まず、判断を足す・直すときと、指示者に理由を聞かれたときだけ読む。
5. 中核判断は、判断ファイルで答えられなければ、一般論で答えず「判断が無い」と返す。「未決」に当たったら、未決であることと、決めるまでの暫定の扱いを含める。一般的な業務知識は、判断ファイルに無いことを一般知識で補ってよい。
