Markdown syntaxe are _slitly_ different depending on what platform your using it.
For instance Github use it's own variation of _Markdown-here_, which itself is a variant of Markdown.

## Identing list items

You need **3 white-spaces** before the character to indent (_tab in_) a list item.

### `<ul>` Unordered List

```
* Item 1
   * Item 1.a
      * Item 1.a.1
   * Item 1.b
* Item 2
```

* Item 1
   * Item 1.a
      * Item 1.a.1
   * Item 1.b
* Item 2

### `<ol>` Ordered List

You paste **the same** «`1. `» **at EVERY LINES**. The rendring engine will apply the proper number to each items.

```
1. Item 1
   1. Item 1.a
      1. Item 1.a.1
   1. Item 1.b
1. Item 2
```

1. Item 1
   1. Item 1.a
      1. Item 1.a.1
   1. Item 1.b
1. Item 2

### `<table>` Data tables

Markdown do allow some basic HTML tags like the `<h4>` in the following example.

```
thead/tr1/th1 | thead/tr1/th2
:---: | ---
tbody/tr1/td1 | tbody/tr1/td2
`:---:` <h4>Center aligned</h4> 050 bytes lôrem ïpsum dolor encore cinquante bytes | `---` <h4>Left aligned within `<tbody>` only</h4> 050 bytes lôrem ïpsum dolor encore cinquante bytes
tbody/tr3/td1 | tbody/tr3/td2
tbody/tr4/td1 | tbody/tr4/td2
```
thead/tr1/th1 | thead/tr1/th2
:---: | ---
tbody/tr1/td1 | tbody/tr1/td2
`:---:` <h4>Center aligned</h4> 050 bytes lôrem ïpsum dolor encore cinquante bytes | `---` <h4>Left aligned within `<tbody>` only</h4> 050 bytes lôrem ïpsum dolor encore cinquante bytes
tbody/tr3/td1 | tbody/tr3/td2
tbody/tr4/td1 | tbody/tr4/td2

# Useful links

* [Embed **YouTube** videos in Markdown File](https://gist.github.com/bitsurgeon/acd769ae3236c48a433e0acb11784c2e)
* [Mastering Github Markdown](https://guides.github.com/features/mastering-markdown/) : A guide specifically for Github's syntaxe.
* [Markdown Syntax](https://daringfireball.net/projects/markdown/syntax) : John Gruber's document is a major reference.
* [Awesome Markdown](https://github.com/mundimark/awesome-markdown) : A collection of awesome markdown goodies (libraries, services, editors, tools, cheatsheets, etc.) by Adam Pritchard.
* [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#code) by Adam Pritchard.

# Markdown tools

* [Markdown PDF](https://github.com/alanshaw/markdown-pdf) : Node module that converts Markdown files to PDFs.
* [Typora.io](https://www.typora.io/) : An open sourced Markdown editor standalone software supported on Linux, Mac & Windows. Read more : [_Typora.io Tips and Tricks_](/martindubenet/wed-dev/wiki/app-•-Typora.io-for-Markdown).
* [Mardown-Here Live Demo](https://markdown-here.com/livedemo.html)