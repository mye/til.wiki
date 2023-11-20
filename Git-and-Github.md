`rebase -i` is fine

`commit --fixup` and `rebase --autosquash -i` is better

squashing all commits down into one is sometimes good

you can live in the "queued diffs" world right up until you need to "curate" the queued commits into something that can be considered for incorporation into the develop branch. Make a branch, put all the related commits into it in order, and adequately test that branch before sumbitting it. If changes are requested, you choose whether to work by rebasing that branch, or work on your develop branch and then re-curate those commits.


[Stacked Diffs versus Pull Requests](https://news.ycombinator.com/item?id=18119570)


[getcord/spr: Submit pull requests for individual, amendable, rebaseable commits to GitHub](https://github.com/getcord/spr)

```

protected_branch='develop'
current_branch=$(git symbolic-ref HEAD | sed -e 's,.*/\(.*\),\1,')

if [ "$current_branch" = "$protected_branch" ]; then
    echo "You are trying to push to $protected_branch, which is not allowed."
    exit 1
fi

```
