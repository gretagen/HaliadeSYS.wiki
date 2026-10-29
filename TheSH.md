<img src="img/thesh.gif" alt="Thesh footage" width="600">

TheSH (TheSHell) is the main command line shell of HaliadeSYS, it is a lightweight standalone shell, created as an alternative to zsh, fish, and bash.
It was made for the user to be productive in a terminal, and allows the following :

- Command-on-bind shortcuts
- Custom layouts and themes
- Tab completion
- Typo detection
- Terminal Multiplexing

## Configuring thesh

Thesh can be configured at these locations :
 
- /etc/theshrc (system-wide) 
- ~/.theshrc (users)

To access the configuration, do ctrl + e inside your terminal.
You can either learn it's syntax inside the config, or learn with this guide.

### looks.

The default prompt looks like this :

```
[ user | hostname ] ~/current/dir >
```

This prompt is fully configurable, and it's what we call "looks" or "layout".
`layout` is an alias for `looks` (same template, either spelling works).

`looks` is a string of tokens and literal text. Whitespace between tokens is
ignored; non-space literal text (like `@`) is kept. Tokens:

| Token         | Expands to                          |
|---------------|-------------------------------------|
| `$USER`       | current user                        |
| `$HOSTNAME`   | hostname (uses `hostname-color`)    |
| `$SEPERATOR`  | separator glyph (see below)         |
| `$RIGHTWALL`  | right wall glyph                    |
| `$LEFTWALL`   | left wall glyph                     |
| `$PATH`       | current directory, `~` collapsed    |
| `$DIR`, `$PWD`| aliases of `$PATH`                  |
| `$CURSOR`     | cursor glyph (`$` by default)       |
| `$SPACER`     | exactly one literal space           |

Examples:

```sh
looks = "$USER@$HOSTNAME:$PATH $CURSOR"      # user@host:dir $
looks = "$RIGHTWALL $SPACER $USER $SPACER $SEPERATOR $SPACER $HOSTNAME $SPACER $LEFTWALL $SPACER $PATH $SPACER $CURSOR"
```

A lone `$` or an unknown `$TOKEN` renders literally, so `fee $10 + $TAX` shows `fee $10 + $TAX`.

### Prompt elements

| Key               | Default | Meaning                       |
|-------------------|---------|-------------------------------|
| `looks` / `layout`| —       | prompt template (see above)   |
| `rightwallstyle`  | `[`     | right wall glyph              |
| `leftwallstyle`   | `]`     | left wall glyph               |
| `seperatorstyle`  | `\|`    | separator glyph (sic: `SEPERATOR`) |
| `cursorstyle`     | `$`     | cursor glyph                  |

### Colors

| Key                | Element        |
|--------------------|----------------|
| `rightwall-color`  | right wall     |
| `leftwall-color`   | left wall      |
| `seperator-color`  | separator      |
| `hostname-color`   | hostname       |
| `path-color`       | directory      |
| `cursor-color`     | cursor glyph   |
| `user-color`       | `$USER`        |
| `guesser-color`    | ghost suggestion |
| `multiplexer-active-color` | focused pane's separator (default blue) |
| `multiplexer-inactive-color` | other panes' separators (default fg) |
| `textcolor`        | general text color: literals in the template and any element without a specific color |

`textcolor` is the fallback for every element that has no specific `…-color`
set, and for literal (non-token) text in the `looks` template. Elements with
their own color always win over it.

Available colors: `black red green yellow blue purple cyan white grey pink`,
each with a `bright-` variant (e.g. `bright-blue`), plus `default` and `none`:

* `default` — no color change: the element renders strictly in the terminal's
  default foreground (and breaks out of any color from the preceding element).
* `none` — no color code at all (the element inherits whatever is active).

Example: `path-color = 'green'`.

