# markdown-writing-jayt-core-logic-skill

マークダウンの文書をどう書くかについて、作成者固有の判断を答える core-logic スキル。
題と大見出しの階層、リンクの記法、タグの置き場、タグとプロパティの使い分けを答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex/)

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/takechi-labs/markdown-writing-jayt-core-logic-skill.git .claude/skills/markdown-writing-jayt-core-logic-skill
```

## セットアップ

なし

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接頼むときも、`/markdown-writing-jayt-core-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/markdown-writing-jayt-core-logic-skill この手順書の見出しの階層を直して」
- 「/markdown-writing-jayt-core-logic-skill Obsidian に置くノートに、題の見出しは要る？」
- 「/markdown-writing-jayt-core-logic-skill このノートの `[[ ]]` のリンクを直して」
- 「/markdown-writing-jayt-core-logic-skill この議事録に、タグとプロパティを付けて」
- 「/markdown-writing-jayt-core-logic-skill この議事録に、関わる案件とのリレーションを書いて」
