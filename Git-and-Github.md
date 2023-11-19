`rebase -i` is fine

`commit --fixup` and `rebase --autosquash -i` is better

squashing all commits down into one is sometimes good

I think I agree with what the author is saying, by and large, but it doesn't matter: if it's a mental model that works for you, you can live in the "stacked diffs" world right up until you need to "curate" all your commits into something that can be considered for incorporation into the parent project.

Then you still need to make a branch, put all the related commits into it in order, and adequately test that branch before sumbitting it.

At that point, if changes are requested, you can make a choice about whether to work by rebasing that branch, or work on your "master" branch and then re-curate those commits. Now, working in the stacked diffs world seems like more work, but you do you.

[Stacked Diffs versus Pull Requests](https://news.ycombinator.com/item?id=18119570)


[getcord/spr: Submit pull requests for individual, amendable, rebaseable commits to GitHub](https://github.com/getcord/spr)


