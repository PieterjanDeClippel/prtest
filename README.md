# Description
- Create a branch with several commits
- Create a pull-request on github
- Checkout to the main branch again
- Squash merge the branch (when the feature-branch is up-to-date)

    git merge --squash feature-branch
    git commit -m "Feature 1"
    git push

- Close the pull-request