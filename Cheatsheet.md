### git
| COMMAND | ACTION |
|--------|---------|
|`git push origin HEAD`|Push current branch to same name on remote|
|`git branch -m [old name] [new name]`|Rename any branch|
|`git branch -m [new name]`|Rename current branch|
|`git remote prune origin`|Prune branches|
|`git rebase -i master`|Squash commits|
|`git rebase -p --onto [SHA]^ [SHA]`|Delete commit|
|`git cherry-pick [SHA of commit to cherry-pick]`|Cherry pick commit into current branch|
|`git reset --soft HEAD^`|Uncommit the last commit|
|`git reset -p [filename]`|Unstage hunks from file|
|`git checkout -- [filename]`<br>`git checkout [path/to/filename]`|Clear unstaged changes from file|
|`git clean -df`|Clear all unstaged directories and files| 
|`git stash`|Stash changes|
|`git stash list`|View list of stashed changes|
|`git stash apply [thing from list]`|Restore stashed change|
|`git stash drop`|Drop top stash|
|`git submodule add [url_to_repo] [repo]`|Add repo as submodule within a repo|
|`git submodule init`|Initialize existing submodules in repo|
|`git submodule update`|Downloads submodule repos|
|`git ls-files --stage`|Show staged submodules in index|
|`git rm --cached [repo]`|Unstage the repo from the index|
|`git commit --amend`|Change commit message|
|`git show-ref --tags`|Show all tags/refs|
|`git ls-remote --tags`|Show all tags/refs on remote|
|`git tag -a [deploy date and version]`|Create tag, eg. 20170118v1|
|`git push origin --tags`|Push tags to GitHub repo|
|`git tag -d 12345`|Delete local tag|
|`git push origin :refs/tags/12345`|Delete remote tag|
|`git diff master..[branch]`|View all code differences from master|
|`git diff --name-status master..[branch]`|View all files different from master|

### vim
| SHORTCUT | ACTION |
|--------|---------|
|1. <kbd>control</kbd>+<kbd>V</kbd><br>2. _Select text_<br>3. <kbd>C</kbd><br>4. _Type your changes_<br>5. <kbd>esc</kbd>|Replace column of text|
|<kbd>U</kbd>|Undo|
|<kbd>ctrl</kbd>+<kbd>R</kbd>|Redo|
|<kbd>shift</kbd>+<kbd>O</kbd>|Insert line above|
|<kbd>O</kbd>|Insert line below|
|<kbd>^</kbd> or <kbd>0</kbd>|Go to beginning of line|
|<kbd>shift</kbd>+<kbd>I</kbd>|Go to beginning of line and edit|
|<kbd>$</kbd>|Go to end of line|
|<kbd>shift</kbd>+<kbd>A</kbd>|Go to end of line and edit|
|1.  <kbd>D</kbd><kbd>D</kbd><br>2.  _Move cursor to line_<br>3a. <kbd>P</kbd> to paste line **after** cursor<br>3b. <kbd>shift</kbd>+<kbd>P</kbd> to paste line **before** cursor|Move line of text to different line|
|<kbd>C</kbd><kbd>S</kbd>`"``'`|`"Hello world!"` to `'Hello world!'`|
|<kbd>C</kbd><kbd>S</kbd>`'``<q>`|`'Hello world!'` to `<q>Hello world!</q>`|
|<kbd>D</kbd><kbd>S</kbd>`"`|`"Hello world!"` to `Hello world!`|
|1. Put cursor on `Hello`<br>2. <kbd>Y</kbd><kbd>S</kbd><kbd>I</kbd><kbd>W</kbd>`]` (iw is a text object)|`Hello world!` to `[Hello] world!`|
|`:help NERDTreeMappings`|Show all keyboard mappings|
|<kbd>T</kbd>|Open the selected file in a new tab|
|<kbd>I</kbd>|Open the selected file in a horizontal split window|
|<kbd>S</kbd>|Open the selected file in a vertical split window|
|<kbd>shift</kbd>+<kbd>I</kbd>|Toggle hidden files|
|<kbd>M</kbd>|Show the NERD Tree menu|
|<kbd>shift</kbd>+<kbd>R</kbd>|Refresh the tree, useful if files change outside of Vim|
|<kbd>?</kbd>|Toggle NERD Tree's quick help|
|<kbd>G</kbd><kbd>T</kbd>|Next tab (NERDTree)|
|<kbd>G</kbd><kbd>shift</kbd>+<kbd>T</kbd>|Previous tab (NERDTree)|

### sublime
|SHORTCUT|ACTION|
|---|---|
|<kbd>shift</kbd>+<kbd>command</kbd>+<kbd>space</kbd>|Select between *brackets*|
|<kbd>shift</kbd>+<kbd>command</kbd>+<kbd>K</kbd>|Select to open/closing tags|
|<kbd>control</kbd>+<kbd>D</kbd>|Select between tags|
|<kbd>control</kbd>+<kbd>shift</kbd>+<kbd>W</kbd>|Wrap line/selection with tag|



### terminal
| COMMAND | ACTION |
|---|---|
|`lsof -i tcp:9292`|list all processes running on port 9292|
|`mkdir -p ~/.vim/autoload ~/.vim/bundle && \`<br>`curl -LSso ~/.vim/autoload/pathogen.vim https://tpo.pe/pathogen.vim`|download pathogen|
|`rm -rf directoryname`|Delete directory and all its contents|
|`mv **/*.zip /path/to/single/target/directory`|Move file type to another directory|
|`kill %[JOB_ID]`|Kill job based on number|
|`fg %[JOB_ID]`|Bring job to foreground based on number|

|SHORTCUT|ACTION|
|---|---|
|`Control + W`|Deletes the word immediately before the cursor|
|`Alt + D`|Deletes character immediately after the cursor|
|`Control + A`|Moves cursor to the beginning of the line|
|`Control + E`|Moves cursor to the end of the line|
|`Control + U`|Clears the entirety of the line before the cursor|
|`Control + K`|Clears the line that appears after the cursor|
|`Command + K`<br>or<br>`Control + L`|Clears the entire Terminal screen|

