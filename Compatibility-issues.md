> These issues have now been fixed.

List of modes/packages with compatibility issues

1. [sp-delete-selection-mode](#sp-delete-selection-mode)
2. [auto-complete](#auto-complete)
3. [org-cua-dwim](#org-cua-dwim)

<a name="sp-delete-selection-mode" />
# sp-delete-selection-mode

(smartparens internal, after 30. nov. 2012, commit 70. If you have newer version of SP, this is irrelevant)

The functionality provided by `sp-delete-selection-mode` is now automatic. That means, if you use `cua-mode` with `cua-delete-selection` or `delete-selection-mode`, smartparens detect this automatically and adjust the wrapping operations to handle these modes. You do not need to run any special smartparens command (like `sp-turn-on-delete-selection-mode`) nor to disable the original selection modes.

If the original selection modes are disabled, smartparens respect that setting instead.

Both `sp-turn-on/off-delete-selection-mode` functions are now **removed**. Variable `sp-delete-selection-mode` is removed as well.

Therefore, please remove all the calls to these functions from your configuration and replace them with either `(setq delete-selection-mode t)` or `(setq cua-delete-selection t)` (cua sets this to `t` by default).

To learn more about how this is achieved internally, you can read the article [[Hooks-and-advices-smartparens-modify]].

<a name="auto-complete" />
# auto-complete

There are some problems with auto-complete mode when cancelling the pop-up selection using some closing pair trigger. More investigation is needed now. If you are able to figure out what is going on, please reply. See [Issue #2](https://github.com/Fuco1/smartparens/issues/2)

<a name="org-cua-dwim" />
# org-cua-dwim

There is a bug (or a feature?) in `org-cua-dwim` that handles active selections in a strange way, incompatible with smartparens. This advice should fix the most obvious problems:

```scheme
(defadvice cua-delete-region (around smartparens-org-dwim-fix-active-region activate)
  "Fix the smartparens/org-cua-dwim interaction."
  (if (interactive-p)
      (if (region-active-p)
          ad-do-it
        (if (eq major-mode 'org-mode)
            (org-delete-backward-char (or (ad-get-arg 0) 1))
          (delete-backward-char (or (ad-get-arg 0) 1))))
    ad-do-it))
```

For more information please read the [Issue #16](https://github.com/Fuco1/smartparens/issues/16) on the tracker.
