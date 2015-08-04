# Emacs cheatsheet

Action            | Keys
----------------- | --------------
Cancel command    | C-g
Run any command   | M-x


## Open, closing, saving files

Action            | Keys
----------------- | --------------
Open a file       | C-x C-f
Save a file       | C-x C-s
Close buffer      | C-x k
Create new buffer | C-x b


## Kill-ring operations

Action            | Keys
----------------- | --------------
Set mark          | C-spc
Copy              | M-w
Kill (cut)        | C-w
Yank (paste)      | C-y


## Splitting and joining windows

("Frame" = the OS window; "window" = a pane within that window)

Action                       | Keys
---------------------------- | --------------
Close window                 | C-x 0
Expand window to fill frame  | C-x 1
Split window vertically      | C-x 2
Split window horizontally    | C-x 3
Focus next window            | C-x o


## Paredit

Action               | Keys
-------------------- | --------------
Insert parens        | (
Slurp                | C-right
Barf                 | C-left


## Cider

Action                           | Keys
-------------------------------- | --------------
Start REPL                       | M-x cider-jack-in
Eval last expression in bufffer  | C-x C-e
Set namespace of REPL            | C-c M-n
Compile & run                    | C-c C-k
History (in REPL)                | C-up and C-down
Close stack trace & go back      | q
