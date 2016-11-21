### git
| COMMAND | ACTION |
|--------|---------|
|`git branch -m [old name] [new name]`|Rename any branch|
|`git branch -m [new name]`|Rename current branch|
|`git remote prune origin`|Prune branches|
|`git rebase -i master`|Squash commits|
|`git stash`|Stash changes|
|`git stash list`|View list of stashed changes|
|`git stash apply [the thing from list]`|Restore stashed change|
|`git stash drop`|Drop top stash|

### vim
| COMMAND | ACTION |
|--------|---------|
|<kbd>control</kbd>+<kbd>V</kbd><br>_Select text_<br><kbd>C</kbd><br>_Type your changes_<br><kbd>esc</kbd>|Replace column of text|
|<kbd>shift</kbd>+<kbd>O</kbd>|Insert line above|
|<kbd>O</kbd>|Insert line below|
|<kbd>^</kbd> or <kbd>0</kbd>|Go to beginning of line|
|<kbd>shift</kbd>+<kbd>I</kbd>|Go to beginning of line and edit|
|<kbd>$</kbd>|Go to end of line|
|<kbd>shift</kbd>+<kbd>A</kbd>|Go to end of line and edit|
|<kbd>D</kbd><kbd>D</kbd><br>_Move cursor to line_<br><kbd>P</kbd> to paste line **after** cursor<br><kbd>shift</kbd>+<kbd>P</kbd> to paste line **before** cursor|Move line of text to different line|

### terminal
| COMMAND | ACTION |
|---|---|
|`lsof -i tcp:9292`|list all processes running on port 9292|