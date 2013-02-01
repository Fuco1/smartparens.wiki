> This article is describing a LEGACY feature. You should update your smartparens installation and use the most recent version

1. [Adding pairs](#adding-pairs)
2. [Removing pairs](#removing-pairs)
3. [Default pairs](#default-pairs)
4. [Mode-dependent custom pairs](#mode-dependent-custom-pairs)

<a name="adding-pairs" />
# Adding pairs

To define new pair, you use the `sp-add-pair` function. Example:

```scheme
(sp-add-pair "\{" "\}") ;; latex literal brackes (included by default)
(sp-add-pair "@@" ";")  ;; what is this I have no idea...
(sp-add-pair "$" "$")   ;; latex inline math mode. Pairs can have same opening and closing string
```

Pairs defined by this function are used both for wrapping and auto insertion. However, you can disable certain pairs for auto insertion and only have them for wrapping, or other way. This is achieved of setting the pair's [[permissions|Auto pairing 167]] to allow or disable certain operations in certain contexts.

> *Note:* Prior to commit 121, `sp-add-pair` accepted as an optional argument list of modes where the pair should be banned. This is now **deprecated** and you should not use this. Instead, set appropriate permissions for the pair.

Pairs have to be **prefix-free**, that means no opening pair should be a prefix of some other pair. This is reasonable and in fact necessary for correct function. For example, with autoinsertion of pair `"("  ")"` and pair `"(/"  "/)"` (which has as a prefix the one paren version), the program wouldn't know you might want to insert the longer version and simply inserts `(|)`. This can techincally be fixed with "look-ahead" and then backward alteration of input text, but it will be confusing and probably not very useful anyway. If such functionality will ever get implemented, it will be disabled by default.

<a name="removing-pairs" />
# Removing pairs

You can remove pairs by calling `sp-remove-pair`. This will also automatically delete any assigned [[permissions!|Auto pairing 167]] This command is mostly only useful for debugging or removing built-in pairs.

```scheme
(sp-remove-pair "\{")
(sp-remove-pair "'")
```

<a name="default-pairs" />
# Default pairs

Since some pairs are so common that virtually every user would insert them, smartparens comes with a list of global default pairs. At the moment, this list includes:

```scheme
("\\\\(" . "\\\\)") ;; emacs regexp parens
("\\{"   . "\\}")   ;; latex literal braces in math mode
("\\("   . "\\)")   ;; capture parens in regexp in various languages
("\\\""  . "\\\"")  ;; escaped quotes in strings
("/*"    . "*/")    ;; C-like multi-line comment
("\""    . "\"")    ;; string double quotes
("'"     . "'")     ;; string single quotes/character quotes
("("     . ")")     ;; parens (yay lisp)
("["     . "]")     ;; brackets
("{"     . "}")     ;; braces (a.k.a. curly brackets)
("`"     . "'")     ;; latex strings. tap twice for latex double quotes
```

<a name="mode-dependent-custom-pairs" />
# Mode-dependent custom pairs

Sometimes, a globally defined pair is not appropriate for certain major modes. You can redefine globally defined pairs to have different definition in specific major modes. For example, globally defined pair \`' is used in `emacs-lisp-mode` for links in comments and in `LaTeX-mode` for quotes. However, in `markdown-mode`, a pair \`\` is used instead to insert inline code. Since they share the opening sequence (the "trigger"), it's impossible to have both defined globally at the same time. Therefore, it is desired to redefine this global pair to this new value locally.

That is accompilshed by using this function:

```scheme
(sp-add-local-pair "`" "`" 'markdown-mode) ;; adds `` as a local pair in markdown-mode
```

This command should *only* be used to overload the global definitions. If you want to add a new pair that should only activate in a specific mode, define it as global and set the [[permissions|Auto pairing 167]] to only auto pair it in this specific mode. The "global" in global pair should be understood as "default definition" and "local pairs" are simply overloaded versions. If there is no default definition, there's nothing to overload.

Local pairs can be removed by caling `sp-remove-local-pair` to restore the original global definition:

```scheme
(sp-remove-local-pair "`" 'markdown-mode)
```

**Important**: this function only removes the pairs you have previously added using `sp-add-local-pair`, if you ever want to revert the change. It does not remove/disable a global pair in the specified mode. If you want to disable some pair in specific modes, set its permissions accordingly.
