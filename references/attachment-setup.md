# Git LFS と Obsidian の設定

## 扱うこと

画像と資料を置けるように、リポジトリとPCを用意するとき、Git LFS と Obsidian をどう設定するか

## 答え方

### 0. 判断全体

元の文書を写す判断。

### 1. 画像と資料（HTML を除く）の実体は、Cloudflare R2 に置き、リポジトリごとに分ける

画像と資料（HTML を除く）の実体は、GitHub ではなく Cloudflare R2 に置く。親リポジトリと取引先用のリポジトリに、それぞれ `.gitattributes` と `.lfsconfig` を置き、R2 のバケットも1つずつ分ける。

### 2. 画像と資料の拡張子を、大きさに関わらず LFS の対象にする

`.gitattributes` で、画像の拡張子（`avif`・`bmp`・`gif`・`jpeg`・`jpg`・`png`・`webp`）と、資料の拡張子（`pdf`・`pptx`・`docx`・`xlsx`）を、大きさに関わらず LFS の対象にする。ファイルを足す前に設定する。HTML は、対象にしない。ここに無い形式のファイルを置くときは、先に、その拡張子を `.gitattributes` に足す。

### 3. 鍵は `.lfsconfig` に入れて配る

鍵は `.lfsconfig` に入れて配る。取引先も、自分用のリポジトリの画像と資料を書き換え・削除できる。信用関係を前提に、これを受け入れる。

### 4. Obsidian の「Files and links」を、決まった値にする

貼り付けた画像や資料が `file/` に入り、標準の記法で書かれるように、各自のPCで1回だけ、Settings の「Files and links」を次のとおりにする。

| 設定 | 値 |
|---|---|
| Default location for new attachments | In subfolder under current folder |
| Subfolder name | `file` |
| New link format | Path from current file（古い版と公式ヘルプでは Relative path to file） |
| Use `[[Wikilinks]]` | オフ |

### 5. LFS で管理する画像と資料は、GitHub の画面では表示されないものとして扱う

LFS で管理する画像と資料は、GitHub の画面では表示されない。Obsidian か、clone したフォルダで見る。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 用意するリポジトリか、PC | 対象の値 | ○ | 文章 | 判断できない |

## 計算

なし

## 道具

なし
