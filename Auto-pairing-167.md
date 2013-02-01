> This article is describing a LEGACY feature. You should update your smartparens installation and use the most recent version

1. [Mode permissions](#mode-permissions)
    1. [Global permissions](#global-permissions)
    2. [Local permissions](#local-permissions)
2. [Permissions based on context around point](#permissions-based-on-context-around-point)
3. [User-defined predicates for auto pairing](#user-defined-predicates-for-auto-pairing)

Autopairing of each pair can be enabled or disabled by variety of permissions. This page describes the various permissions you can set to advice smartparens when it is desirable to auto insert the pair and when it's not.

All the smartparens permissions functions follow the same naming conventions (modifiers are applied in order as they are mentioned here):

* Functions that add a permission start with `sp-add`.
* Functions that remove a permission start with `sp-remove`.
* Functions that manipulate global permissions have specific modifier.
* Functions that manipulate local permissions have `-local-` modifier. Local means "major mode specific".
* Functions that add bans have `-ban-` modifer.
* Functions that add allows have `-allow-` modifer.
* After these comes the "what" part, that is the type of permission that is modified. Currently, only `-insert-pair-` permission exist.
* At the end, a specific context can be further specified. Permissions can now funciton globally in buffer (no modifier), `-in-code` when this permissions is tested only when point is in code and `-in-string` when the permissions is tested only when point is in string.

Code and string enviroments only make sense in programming modes that provide a "string semantics". All common programming modes support this.

In the following sections, "banning" or "allowing" a pair means the pair's auto insertion.

For **additional changes** to behaviour of autopairing, see `M-x customize-group smartparens` for available options. This mostly includes enabling and disabling various heuristics to handle special cases.

<a name="mode-permissions" />
# Mode permissions

The most basic permission is to enable or disable a pair based on active major mode. Smartparens recognizes 4 permission levels associated with major modes. The list and the basic order of evaluation follows:

1. Globally allowed - each pair is by default allowed in every major mode.
2. Locally banned - specific pair won't auto-pair in specific major modes (for example ' pairing in lisp-related modes).
3. Globally banned - specific pair won't auto-pair globally (= disabled in all major modes). The same pair can still be used for wrapping.
4. Locally allowed - specific pair only auto-pairs in specific major modes. In other modes, it will be *disabled automatically*.

Each of the "next" levels overrides the previous, so if you for example locally ban a pair and than locally allow it, the latter will take precedence.

<a name="global-permissions" />
## Global permissions

You can globally ban pairs with function `sp-add-ban-insert-pair`:

```scheme
(sp-add-ban-insert-pair "(") ;; globaly disable () pair -- you should never do this!
```

This function is mostly useful if you add "unusual" pairs, like letters or letter combinations you want to use for wrapping (since the wrapping detection is only tested with active selection) but you don't wish to auto insert them automatically during typing.

You can remove a global ban using function `sp-remove-ban-insert-pair`.

<a name="local-permissions" />
## Local permissions

You can add local bans for a pair with `sp-add-local-ban-insert-pair` function:

```scheme
(sp-add-local-ban-insert-pair "'" '(inferior-emacs-lisp-mode))  ;; disable '' pair in ielm
(sp-add-local-ban-insert-pair "\{" '(markdown-mode c-mode))     ;; disable \{\} in markdown-mode and c-mode
```

You can remove local bans with `sp-remove-local-ban-insert-pair` function. If called with no argument, remove all the modes.

```scheme
(sp-remove-local-ban-insert-pair "'") ;; re-enable '' in all the modes -- that is, remove all the bans
(sp-remove-local-ban-insert-pair "\{" '(markdown-mode)) ;; re-enable \{\} in markdown mode, keep the rest of the bans
```

Similar functions work for the allow list. They are called `sp-add-local-allow-insert-pair` and `sp-remove-local-allow-insert-pair`. The calling conventions are the same.

You should use the allow permissions if you only want to allow a pair in specific list of major modes, not the function `sp-add-local-pair`, which does **not** provide this functionality (see [[pair management|pair management 167]] for the description).

<a name="permissions-based-on-context-around-point" />
# Permissions based on context around point

In addition to the mode restrictions, you can also disable all or specific pairs only inside comments and strings (strings from now on) or only in code (everything except strings). Note that this is mostly only useful in programming modes, as the "text modes" usually don't provide string semantics.

For example, the `'  '` pair is really annoying inside strings, since it's used as apostrophe in English and other languages. Likewise, \`' is annoying inside lisp code (backtick is used in macros), but is used in emacs lisp documentation.

By default, auto-pairing is allowed in both strings and code. The order of evaluation is as follows:

1. Allowed in this mode? (see ban/allow mechanics above).
2. Locally banned in strings - specific pair won't auto-pair in strings in specific major modes.
3. Globally banned in strings - specific pair will never auto-pair in strings.
4. Locally allowed in strings - specific pair will only auto-pair in strings in specific major modes.

The same hierarchy works for banning/allowing auto insertion in code. Note that if you set the same permission in strings and also in code, then the result is same as if you applied the permission to the major-mode itself:

```scheme
;; now, [] pair is never inserted in rst-mode!
(sp-add-local-ban-insert-pair-in-string "[" 'rst-mode)
(sp-add-local-ban-insert-pair-in-code "[" 'rst-mode)
```

You might therefore consider setting the permission by the regular major mode ban/allow mechanism, it will make for cleaner configuration.

The functions used to set these permissions are:

```scheme
(sp-add-local-ban-insert-pair-in-string open &rest modes)
(sp-add-local-allow-insert-pair-in-string open &rest modes)
(sp-remove-local-ban-insert-pair-in-string open &rest modes)
(sp-remove-local-allow-insert-pair-in-string open &rest modes)

(sp-add-local-ban-insert-pair-in-code open &rest modes)
(sp-add-local-allow-insert-pair-in-code open &rest modes)
(sp-remove-local-ban-insert-pair-in-code open &rest modes)
(sp-remove-local-allow-insert-pair-in-code open &rest modes)
```

The calling conventions are the same as with regular ban/allow functions.

<a name="user-defined-predicates-for-auto-pairing" />
# User-defined predicates for auto pairing

In addition to all the permissions and options that are bundled with spartparens, users can add their own predicates to further fine-tune the behaviour of auto insertion. Smartparens provide a "hook" named `sp-autoinsert-inhibit-functions` which is tested after all the built-in tests. All the functions you add to this hook should be of two arguments which smartparens will supply: first is the current opening pair, second is boolean value specifying if point is inside string or comment or not.

The return value should be `t` if you wish to **inhibit** the insertion and `nil` otherwise. If *any* of the supplied functions return `t`, insertion is cancelled.

The following example function disable auto insertion of ' pair if it is preceeded by character from word constituent or symbol constituent symbol class, but not if the character is 'r' or 'u' and the point is in code. In that case we want to kick in a "special" behaviour of `python` raw or unicode strings and quote the following text.

```scheme
(defun my-test-if-preceeding-is-word (open-pair in-string)
  (when (string= open-pair "'")
    (save-excursion
      (backward-char 1)
      (cond
       ((and (not in-string)
             (memq (preceding-char) '(?r ?u)))
        nil)
       (t (looking-back "\\\\sw\\\\|\\\\s_"))))))
```

**Note**: the effect of this example can be achieved with the regular ban-in-string and ban methods (you can ban the pair in text modes you use, and ban it in strings globally). The most common text modes are already disabled by default.

You can supply any number of similar functions.
