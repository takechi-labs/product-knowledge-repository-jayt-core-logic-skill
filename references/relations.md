# リレーション

## 扱うこと

文書どうしを概念として結びつけるとき、どの名前で、どちらの文書に、どう書くか

## 答え方

### 0. 判断全体

元の文書を写す判断。リレーションは、文書どうしが、概念として結びついていることを表す（Notion のリレーションにあたる）。文の中で触れた文書やサイトへの案内は、リレーションにせず、本文のリンクとして、触れた所に書く。

### 1. リレーションは、決まった名前で、決まった側にだけ書く

| 書く文書 | 名前 | 指す相手 | 数 |
|---|---|---|---|
| Issue | `Project` | 関わる Project | いくつでも |
| Routine | `Project` | 関わる Project | いくつでも |
| Log | `Project` | 関わる Project | いくつでも |
| Log | `Issue` | 関わる Issue | いくつでも |
| Log | `Routine` | 関わる Routine | いくつでも |
| Log | `Deliverable` | 関わる Deliverable | いくつでも |
| Deliverable | `Project` | 使う Project | いくつでも |
| Deliverable | `前提` | 先に読む必要がある Deliverable | いくつでも |
| Project | `Parent item` | 親の Project | 1つ |

Project の側には、増えていく Issue・Routine・Log・Deliverable を並べない。Issue・Routine・Deliverable の側には、Log を並べない。

### 2. 「リレーション」の節を、最後の大見出しとして、本文の一番下に置く

本文の一番下に、最後の大見出しとして「リレーション」の節を置き、名前ごとに、相手へのリンクを並べる。

```markdown
（本文）

## リレーション

- Project
  - [備品の管理](../project/備品の管理.md)
- 前提
  - [棚卸しの手順](./棚卸しの手順.md)
```

- この節には、リレーションだけを書く。説明や、サイトへのリンクは書かない。
- 相手が無い名前は書かない。
- プロパティには書かない。

### 3. Project の「リレーション」の節には、その Project を指す文書の一覧を、Bases の表で置く

Project の「リレーション」の節には、その Project を指す Issue・Routine・Deliverable・Log の一覧を、Obsidian の Bases の表で置く。中身は、次のものをそのまま写す。文書が増えても、書き替えない。

````markdown
```base
views:
  - type: table
    name: Issue
    filters:
      and:
        - file.folder.endsWith("issue")
        - file.hasLink(this.file)
    order:
      - file.name
      - 状態
      - 進捗率
      - 重要度
      - 緊急度
  - type: table
    name: Routine
    filters:
      and:
        - file.folder.endsWith("routine")
        - file.hasLink(this.file)
    order:
      - file.name
      - 周期
      - 時間帯
      - 状態
  - type: table
    name: Deliverable
    filters:
      and:
        - file.folder.endsWith("deliverable")
        - file.hasLink(this.file)
    order:
      - file.name
      - 形式
      - 作成日
      - 重要度
  - type: table
    name: Log
    filters:
      and:
        - file.folder.endsWith("log")
        - file.hasLink(this.file)
    order:
      - file.name
      - 形式
      - 日時
    sort:
      - property: 日時
        direction: DESC
```
````

- 表に出るのは、`issue/`・`routine/`・`deliverable/`・`log/` の直下にあり、その Project へのリンクが本文のどこかにある文書。
- 表は Obsidian でだけ見られる。GitHub では、書いたコードのまま表示される。

### 4. リンクは、書いている文書からの相対パスで書き、空白を `%20` にする

本文のリンクも、リレーションも、標準の記法 `[文字](パス)` で書く。パスは、書いている文書からの相対パスで、拡張子まで書く。パスの中の空白は `%20` にする。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 書いている文書のフォルダと、結びつく相手の文書 | 対象の値 | ○ | 文章 | 判断できない |

## 計算

なし

## 道具

なし
