This is a community-contributed page which documents Markdown setups of popular sites.

TODO

## GitHub

[Official documentation](https://help.github.com/articles/github-flavored-markdown).

`--tables --fenced-code --autolink --strikethrough --disable-intra-emphasis`

Note: GitHub renders quotes differently from Hoedown’s `--quote` extension.

 Markup                 | GFW                           | Hoedown
------------------------|-------------------------------|------------------------------------
 `"standalone quote"`   | `<q>standalone quote</q>`     | `<p><q>standalone quote</q></p>`
 `"quote" in paragraph` | `<p>"quote" in paragraph</p>` | `<p><q>quote</q> in paragraph</p>`
