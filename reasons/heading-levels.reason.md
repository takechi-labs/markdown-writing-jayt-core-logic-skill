---
sources:
  S1:
    name: "Google Markdown style guide"
    url: "https://google.github.io/styleguide/docguide/style.html"
    checked: "2026-12-24"
  S2:
    name: "markdownlint: MD025"
    url: "https://github.com/DavidAnson/markdownlint/blob/main/doc/md025.md"
    checked: "2026-12-24"
  S3:
    name: "CommonMark Spec"
    url: "https://github.com/commonmark/commonmark-spec/blob/master/spec.txt"
    checked: "2026-12-24"
  S4:
    name: "GitHub Docs: Style guide"
    url: "https://docs.github.com/en/contributing/style-guide-and-content-model/style-guide"
    checked: "2026-12-24"
  S5:
    name: "Wikipedia: Help:Section"
    url: "https://en.wikipedia.org/wiki/Help:Section"
    checked: "2026-12-24"
  S6:
    name: "Obsidian Release notes"
    version: "0.16.0"
    url: "https://github.com/obsidianmd/obsidian-help/blob/master/Release%20notes/v0.16.0.md"
    checked: "2026-12-24"
  S7:
    name: "GitHub Docs: Adding or editing wiki pages"
    url: "https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages"
    checked: "2026-12-24"
---

# 題と大見出しの階層の理由

[判断ファイル](../references/heading-levels.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. 題は、本文の先頭に「# 」で1つだけ書く

1. （根拠）「# 」をいくつ使うかに毎回迷っていたので、作成者が、広く使われている書き方に揃えると決めた。（決定日：2026-12-24）
2. （知見）「Use a single H1 heading」の節は、H1 を文書の題として1つだけ使い、続く見出しを H2 以下にするよう勧めている。（出典：S1）
3. （知見）1行目が H1 の文書に、2つ目の H1 があると違反にする。H1 は文書の題であり、題は1つしか無いことを理由に挙げている。（出典：S2）
4. （知見）GitHub でスターの多い上位100件のうち、README.md を取れた96件では、H1 が1つのものが64件、2つ以上が9件、無いものが23件だった。（実測：2026-12-24〜2026-12-24・96件）
5. （知見）仕様に frontmatter の定めは無い。（出典：S3）
6. （知見）`title:` だけの frontmatter を付けた文書を、CommonMark の変換器（Python の commonmark）で HTML にすると、横線と「title: …」という H2 になった。（実測：2026-12-24〜2026-12-24・1件）

### 2. 大見出しは、いつでも「## 」から始める

1. （根拠）作成者が指示した。（決定日：2026-12-24）
2. （知見）「ATX headings」の節は、「# 」の数で見出しの階層が決まることだけを定め、H1 の数を制限していない。（出典：S3）
3. （知見）「Headers」の節は、記事の見出しを H2 から始めるよう定めている。題は frontmatter の `title` が持つ。（出典：S4）
4. （知見）題がページ名として本文の外にある wiki でも、レベル1の見出しを使わないよう求めている。節の見出しが、ページの題と同じ大きさになるため。（出典：S5）
5. （知見）題がファイル名にある Obsidian の公式ヘルプ（英語版）では、184件のうち182件が、本文に H1 を持たなかった。（実測：2026-12-24〜2026-12-24・184件）
6. （知見）GitHub の19個のリポジトリの wiki では、680ページのうち、H1 が無いものが454、1つが140、2つ以上が86だった。全ページに H1 が無く、474ページと突出して多かった1つのリポジトリは除いた。（実測：2026-12-24〜2026-12-24・680件）

### 3. 題を別に表示する場所に置く文書では、「# 」の題を省く

1. （根拠）AIエージェントがこの例外を示したあと、作成者が、判断をスキルにするよう指示した。（決定日：2026-12-24）
2. （知見）ファイル名を、本文の一番上に題として表示する（Inline Title）。本文にもファイル名と同じ見出しがあると、重複して見えることがあると断っている。（出典：S6）
3. （知見）「About wiki filenames」の節は、ファイル名が wiki のページの題を決めるとしている。（出典：S7）

## 判断定数の理由

なし
