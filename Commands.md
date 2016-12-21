# Implemented commands

## Mode

- `Esc`: enter command mode (gives focus to the vim widget)

## Cursor movement

- `[n]h`, `[n]j`, `[n]k`, `[n]l`: move cursor left, down, up, right `n` times
- `[n]w`: move to the next word `n` times
- `[n] `: move cursor to the right `n` times
- `$`: move to end of line
- `0`: move to start of line
- `nG`, `:n`: go to line number `n`

## Insertion

- `i` / `a`: Start editing before / after the cursor
- `I` / `A`: start editing at the beginning / ending of the line
- `o` / `O`: insert a new line before / after the current line

## Editing

- `[n]u`: Undo modifications `n` times

## Deletion

- `[n]dd`: cut `n` lines including the current line
- `[n]D`: cut `n-1` lines after the current line
- `[n]dw`: cut `n` words
- `[n]cw`: cut `n` words and start editing

## Copy

- `[n]yy`: copy `n` lines
- `[n]yw`: copy `n` words
- `y$`: copy until end of line
- `p`: paste line below current line, paste characters after cursor
- `P`: paste line above current line, paste characters before cursor

## Files

- `:w`: save current file
- `:q`: close current file
- `ZZ`, `:wq`: save and close current file
- `:n`: create new file
- `:e`: reload current file
- `:e .`: choose file to open


# Wishlist

(To be removed, see [#1](https://github.com/spyder-ide/spyder-vim/issues/1))

Current list of requested vim commands are : 

- %

- {    [count] paragraphs backward
- }    [count] paragraphs forward

- gg    Goto line [count], default first line, on the first non-blank character.

- G    Goto line [count], default last line, on the first non-blank character
- $    To the end of the line and [count - 1] lines downward
- 0    To the first character of the line (exclusive)
- :$    ?
- :^    ?
- :r [!]    ?
- yy/Y    Yank [count] lines [into register x]
- p    Put the text [from register x] after the cursor [count] times
- m{a-zA-Z}    Set mark {a-zA-Z} at cursor position (does not move the cursor, this is not a motion command).
- "
- Shift+V
- Ctrl+V
- A (CAPITAl) and I (capital) in *+V modes
- :s
- &
-q / "macro" bindings
-gU
-gu
-ga
-[number] dd
-f
-F
-*
-/
-:hls