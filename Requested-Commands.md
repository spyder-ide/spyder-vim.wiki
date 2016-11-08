Welcome to the spyder-vim wiki!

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