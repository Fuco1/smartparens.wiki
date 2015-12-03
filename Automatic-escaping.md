> Autoescaping has been removed from smartparens, these features are no longer present in versions newer than 1.6.3

1. [Escaping nested quotes inside empty strings](#escaping-nested-quotes-inside-empty-strings)
2. [Escaping quotes when wrapping with a quote pair](#escaping-quotes-when-wrapping-with-a-quote-pair)
3. [Escaping quotes before closing pair](#escaping-quotes-before-closing-pair)

If `sp-autoescape-string-quote` is enabled, all quotes (by this string delimiters are understood) are escaped if the point is within a string. The quote pair, if auto inserted, is escaped as well.

If you want automatic deletion of escaped quote, you need to add it as a new pair definition with `sp-add-pair`. For example, both `"` and `\"` need to be defined as pairs (these two are included by default as they are by far the most common).

Some example situations:

* `"a|sd"`, user hits `"`, result: `"a\"|sd"`
* `"some | word"`, user hits `"`, result: `"some \"|\" word"`
* `"some | word"`, user types `\"`, result: `"some \"|\" word"` (the quote is not escaped again)

It's best if you try these features during actual editing to see if you like it or not. Please post suggestions and heuristics for making this even more pleasant (for example heuristics that guess if I want to close the un-closed string, such as `"Do i want to insert quote here or escape|`). If you find any suspicious behavior do not hesitate to report it.

<a name="escaping-nested-quotes-inside-empty-strings" />
# Escaping nested quotes inside empty strings

You can specify a list of modes where the quotes aren't escaped if the string is empty. This is useful in modes such as `python-mode`, where `"""|"""` is used to input multi-line strings. Therefore, pressing `"` three times would result in `"""|"""` instead of `"\"\"|\"\""`. Use `M-x customize-variable sp-autoescape-string-quote-if-empty` to add the modes.

<a name="escaping-quotes-when-wrapping-with-a-quote-pair" />
# Escaping quotes when wrapping with a quote pair

If you select a region where both ends are inside a string and wrap it with quotes, the quotes are automatically escaped (the `><` characters mark beginning and end of the region respectively):

    "here is some >|long< string"   -> "here is some \"|long\" string"
    "youcan>quote<|insidewordstoo"  -> "youcan\"quote\"|insidewordstoo"

If you select a region where both ends are *not* inside a string and wrap it with quotes, all unescaped quotes inside the region are automatically escaped.

    >This is "some" text<|              -> "This is \"some\" text"|
    >"also" works "with" more words<|   -> "\"also\" works \"with\" more words"|

<a name="escaping-quotes-before-closing-pair" />
# Escaping quotes before closing pair

Sometimes is it desirable not to automatically escape the string quote. One such situation is when you are looking at the closing pair and at the same time are inside a string. If you insert a closing pair, 99% of the time you want to close the string and not continue past the closing pair. Consider this situation:

    {"this", "is", "array", "of", "words|}

If you hit `"` here, the expected result is

    {"this", "is", "array", "of", "words"|}

instead of

    {"this", "is", "array", "of", "words\"|\"}

This behavior is **enabled** by default. If you want to disable it, use `M-x customize-variable sp-autoinsert-quote-if-followed-by-closing-pair` and set it to `t`.
