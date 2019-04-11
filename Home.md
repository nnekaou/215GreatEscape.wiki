Welcome to the 215GreatEscape wiki!

# When Starting a New Branch
 - `git pull`
 - `git checkout master`
 - `git branch new_branch_name`
 - `git checkout new_branch_name`
 - Start working
## When Done Working
 - `git add *`
 - `git commit -m <a nice message>`
 - `git push`
    - If the branch is new then this will fail. Use this command instead:
    - `git push --set-upstream origin new_branch_name`

# Whenever You Sit Down
 - `git pull` to get the latest changes
 - Check your branch with `git status`