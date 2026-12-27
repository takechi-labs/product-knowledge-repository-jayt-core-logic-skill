# clone する場所

## 扱うこと

親リポジトリを手元で使うとき、どこに何か所 clone し、プロジェクトからどう使うか

## 答え方

### 0. 判断全体

元の文書を写す判断。

### 1. 親リポジトリは、1台に1か所だけ clone する

親リポジトリは、メンバーのPCと共有サーバーに、それぞれ1か所だけ clone する。プロジェクトのフォルダごとに clone しない。どのプロジェクトからも、その1か所を読み書きする。

### 2. サブモジュールごと clone し、LFS と、commit の前のフックを入れる

```powershell
git lfs install
git clone --recurse-submodules https://github.com/{組織名}/{チーム名}-knowledgebase-shared.git
cd {チーム名}-knowledgebase-shared
git submodule foreach "git switch main"
cp .githooks/pre-commit .git/hooks/pre-commit
```

- 最後の行は、LFS に入れ忘れた大きなファイルを、commit の前に止めるフックを入れる。
- 画像や資料のファイルが開けなければ、`git lfs pull` を実行して、実体を取る。

### 3. プロジェクトからは、フォルダの直下に置いたリンクのフォルダで使う

プロジェクトから親リポジトリを使うときは、プロジェクトのフォルダの直下に、clone した所を指すリンクのフォルダを置く。中身は1か所のまま、プロジェクトの中のフォルダとして読み書きできる。

Windows（ジャンクション）：

```powershell
New-Item -ItemType Junction -Path {チーム名}-knowledgebase-shared -Target {clone した所の絶対パス}
```

Mac・Linux（シンボリックリンク）：

```bash
ln -s {clone した所の絶対パス} {チーム名}-knowledgebase-shared
```

プロジェクトを git で管理しているなら、`.gitignore` に `/{チーム名}-knowledgebase-shared` と書く。

### 4. 読めないサブモジュールがあると、サブモジュールごとの clone は、エラーで終わるものとして扱う

読めないサブモジュールが1つでもある人が `--recurse-submodules` で clone すると、エラーで終わる。社内のメンバーが全リポジトリを読める設定なら、起きない。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 使うPCと、プロジェクトのフォルダ | 対象の値 | ○ | 文章 | 判断できない |

## 計算

なし

## 道具

なし
