Reset branch to origin version

    git reset --hard origin/[branch name]

Push remote

    git push origin newfeature

Pull remote

    git checkout --track -b new_feature_name origin/new_feature_name

Add the following so you can just use ‘git push’, and view how many commits are ahead of origin/master

    git config --add branch.master.remote origin
    git config --add branch.master.merge refs/heads/master