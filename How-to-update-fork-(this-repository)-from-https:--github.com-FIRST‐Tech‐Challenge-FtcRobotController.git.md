Documented by [FTC documentation - obtaining the latest software](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/android_studio/fork_and_clone_github_repository/Fork-and-Clone-From-GitHub.html#obtaining-the-latest-software)

Add the parent of your team’s fork as a remote of your local clone

`git remote add upstream https://github.com/FIRST-Tech-Challenge/FtcRobotController.git`

verify with

`git remote -v`

Perform fetch & merge of upstream (the official repo, not the fork) and push to fork

```
git fetch upstream
git merge upstream/master
```

Before pushing to the master branch of the fork, disable the branch protection (if using a non-admin account) under Settings

```
git push origin master
```

Update the TeamCode branches, e.g. competition-2025-01-kingston

```
git checkout <branch>
git merge master
git push
```