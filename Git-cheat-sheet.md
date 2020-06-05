# Git cheat sheet

## Goal

Get some cheat notes for useful git commands

## Summary

[List local branches](#list-local-branches)

[Get status of current branch](#get-status-of-current-branch)

[Create a new branch](#create-a-new-branch)

[Commit and push changes](#commit-and-push-changes)

[Amend latest commit](#amend-latest-commit)

[Squash commits](#squash-commits)

[Rebase current branch](#rebase-current-branch)

[Reset local branch to remote](#reset-local-branch-to-remote)

[Checkout file from another revisions or commit or branch](#checkout-file-from-another-revisions-or-commit-or-branch)

## List local branches

```
git branch
```

## Get status of current branch

```
git status
```

## Create a new branch

1. Checkout develop branch
```
git checkout develop
```

2. Pull latest modifications
```
git pull
```

3. Create your new branch
```
git checkout -b feat/my_feature
```
or
```
git checkout -b fix/my_fix
```

## Commit and push changes

1. add files to tracking
```
git add .
```
2. commit and add a message
```
git commit -m "feat(my_feature): explain the goal of your feature"
```
or
```
git commit -m "fix(my_fix): explain the goal of your fix"
```

*you can also group step 1 and 2 with `git commit -am "bla bla bla"`*

3. push your changes on the remote tracking
```
git push
```

## Amend latest commit

**Warning! this modification overrides commit history and is not allowed on develop and master**

1. On your `feat` or `fix` branch add your modifications to tracking

```
git add .
```

2. Amend your commit

to include modifications and change commit message do
```
git commit --amend
```

to include modifications without change commit message do
```
git commit --amend --no-edit
```

3. Push force

**As you changed the latest commit, you must override remote by forcing push => not allowed on develop and master**

```
git push -f
```

## Squash commits

**Warning! this modification overrides commit history and is not allowed on develop and master**

1. Get commit count between target branch (ex: `develop`) and yours. Pull requests tells you.

2. Start squash

From here let's suppose that we want to squash 5 commits

```
git rebase -i HEAD~5
```

3. Squash todo list

rebase command should open an editor as VI, vim or other.

keep `pick` in front of the first commit

replace `pick` by `s` or `squash` in front of the other ones (from 2 to 5)

*in VI type on `i` key to enter in "insert" mode*

```
pick 01234 feat(aaa): bla
pick 12345 feat(bbb): bla bla
pick 67890 feat(bbb): bla bla bla
pick 23456 feat(bbb): bla bla bla bla
pick 34567 feat(bbb): bla bla bla bla bla
```
should become
```
pick 01234 feat(aaa): bla
s 12345 feat(bbb): bla bla
s 67890 feat(bbb): bla bla bla
s 23456 feat(bbb): bla bla bla bla
s 34567 feat(bbb): bla bla bla bla bla
```

One done, save modifications 

**Notice:** on VI type on `Escape`, `:` `w` `q`, `Enter`

4. Commit message

Once modifications are saved a second editor should open with all commit messages.

Replace all commit messages by a more comprehensive single one

**Notice:** on VI double tap on `d` key to delete a full line

One done save again.

5. Verification

Check your 5 commits became a single one

```
git status
```

you should get a message like "1 and 5 commits".

**Warning ! Git tells you to do a git pull. DON'T DO IT ! It will cancel everything you did**

5. Push force

**As you changed the commit history, you must override remote by forcing push => not allowed on develop and master**

To send your squash on remote got
```
git push -f
```

All done !

## Rebase current branch

To retrive latest merged changes on develop you can just rebase your current branch

1. Start by saving your changes. Be sure to commit all changed files on your branch.

2. Synchronize your local repository with the remote

```
git fetch
```

3. Start rebasing

```
git rebase origin/develop
```

4. If you get some conflict files, manage conflicts manually file by file. If not go to 7.

5. Add managed conflict files to version control

```
git add .
```

6. Continue the rebase

```
git rebase --continue
```

7. If you get some conflict files return to 4. else you're all done

8. If your branch was already pushed on the remote you will have to force push because your local history and the remote one have diverged

```
git push -f
```

## Reset local branch to remote

Let's assume you're working on a branche names `feat/unicorn`and you'v already pushed it to origin.

If you want to discard all changes and commits between your local branch and the remote one you can reset it

```
git reset --hard origin/feat/unicorn
```

## Checkout file from another revisions or commit or branch

```
git checkout <revision> -- <filePath>
```