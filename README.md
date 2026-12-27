# product-knowledge-repository-jayt-core-logic-skill

チームのプロダクトナレッジを、GitHub のリポジトリでどう管理するかについて、作成者固有の判断を答える core-logic スキル。
リポジトリの分け方と権限、どのフォルダに書くか、ファイル名・プロパティ・本文の節・リレーション、見出し・リンク・タグの書き方、画像と資料の置き方、公開する文章の扱いを答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex/)

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/takechi-labs/product-knowledge-repository-jayt-core-logic-skill.git .claude/skills/product-knowledge-repository-jayt-core-logic-skill
```

## セットアップ

なし

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接頼むときも、`/product-knowledge-repository-jayt-core-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/product-knowledge-repository-jayt-core-logic-skill この議事録は、どのフォルダに、どんなファイル名で置く？」
- 「/product-knowledge-repository-jayt-core-logic-skill この問題の文書に、プロパティとリレーションを付けて」
- 「/product-knowledge-repository-jayt-core-logic-skill 取引先に見せる資料は、どこに置く？」
