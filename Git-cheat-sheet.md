# Git cheat sheet

## Goal

Get some cheat notes for useful git commands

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

to inclide modifications without change commit message do
```
git commit --amend --not-edit
```

3. Push force

**As you changed the latest commit, you must override remote by forcing push => not allowed on develop and master**

```
git push -f
```