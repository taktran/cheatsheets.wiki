Reset branch to origin version

    git reset --hard origin/[branch name]

Push remote

    git push origin newfeature

    # Push local branch to origin
    git push -u origin [local-branch-name]

Pull remote

    git checkout --track -b new_feature_name origin/new_feature_name

Add the following so you can just use `git push`, and view how many commits are ahead of origin/master

    git config --add branch.master.remote origin
    git config --add branch.master.merge refs/heads/master

Squash another branch into current branch

    git merge --squash [other-branch]
    # All changes staged but not committed

Delete all tags

    git tag -l | xargs git tag -d

Push empty commit message

    git commit --allow-empty -m "Some commit message"

Show diff of stash

    git stash show -p "stash@{1}"

## Track an existing branch

When you have a local branch that is also on `origin`

    git config --add branch.[local branch].remote origin
    git config --add branch.[local branch].merge refs/heads/[remote branch]

This generates in `.git/config`

    [branch "[local branch]"]
        remote = origin
        merge = refs/heads/[remote branch]