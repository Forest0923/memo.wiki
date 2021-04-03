- [Cancel `git add`](#cancel-git-add)
- [Cancel `git commit`](#cancel-git-commit)
- [View previous commit](#view-previous-commit)

## Cancel `git add`

```sh
git reset
# or
git reset <file>
```

## Cancel `git commit`

```sh
# Reset contents 
git reset <tag> --hard

# Reset commit and keep changes
git reset <tag> --soft
```

## View previous commit

```sh
git checkout <tag>
```