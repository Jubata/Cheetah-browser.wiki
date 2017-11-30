The Cheetah master branch contains commits from two sources: Chromium and Cheetah.  
In order to apply Cheetah commits to Chromium release branch we need to make 3 way merge. Evidently we need to use common ancestor between (merged) master Chromium and master Cheetah commits.
### Common ancestor
`git merge-base chromium/master origin/master`

### Exact merge
Unfortnatelly git merge doesn't allow to use custom common ancestor, so we will use internal command `merge-recursive`. You may prefer another [[strategy|https://git-scm.com/docs/git-merge#_merge_strategies]].  
The following code demonstrate merge to Chromium release 62.0.3202.84.
```
git fetch chromium --tags
git checkout 62.0.3202.84
git merge-recursive $(git merge-base chromium/master cheetah/master) -- 62.0.3202.84 cheetah/master
```
The code will put all changes in one merge commit. No separate Cheetah commits will not be created.  
For more details see [[git-merge.sh|https://github.com/git/git/blob/master/contrib/examples/git-merge.sh]] 