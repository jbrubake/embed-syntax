# embed-syntax

Embed-syntax is a Vim plugin that simplifies applying different syntax
highlighting to regions of a file

Simply `call EmbedSyntax(FILETYPE, START, END, [GROUP])` to highlight a region
between `START` and `END` using syntax highlighting rules for `FILETYPE`.

`START` and `END` will be higlighted using `GROUP`. *SpecialComment* will be
used by default.

## Ackowledgements

The original
[TextEnableCodeSnip](https://vim.fandom.com/wiki/Different_syntax_highlighting_within_regions_of_a_file)
function.
