This is the guideline of how to merge your local changes with remote project branch. 

In order to merge between different branches, we only need to sync **/Assets** and **/ProjectSettings** under project directory, and ignore other automatic generated files(See [gitignore](https://github.com/ScreenBasedSimulator/mergeTest/blob/master/.gitignore) file for more information). Besides, we also need to set up our merge tool to let unity handle conflicts from different users.

### Step 1: Install p4merge
open this link and download p4merge [https://www.perforce.com/product/components/perforce-visual-merge-and-diff-tools](https://www.perforce.com/product/components/perforce-visual-merge-and-diff-tools)
 
![](https://github.com/wangyifu/wangyifu.github.com/blob/master/screenshot.png)

Open p4v.dmg, drag P4Merge to Applications

### Step 2: Setting Environment
open your project directory
`run  vim .git/config`

append following code in this file:
```
    [merge]
    tool = unityyamlmerge
    [mergetool "unityyamlmerge"]
    trustExitCode = false
    cmd = '<path to UnityYAMLMerge>' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"
```
remember to replace `<path to UnityYAMLMerge>` with the path of UnityYAMLMerge tool. (on my computer it is `/Applications/Unity/Unity.app/Contents/Tools/UnityYAMLMerge`).

Open finder
Applications -> Unity -> Right Click Unity -> Show Package Contents -> Contents ->  Tools
replace mergespecfile.txt with this file: 
[https://gist.github.com/wangyifu/ab6b6aaa55edeb6a6618](https://gist.github.com/wangyifu/ab6b6aaa55edeb6a6618)

### Step 4: Merge
After you made some changes on local branch: 
```
git add .
git commit -m “your commit log”
git pull origin master
git mergetool
```

git will try to merge automatically, if there is still a conflict, p4merge will open. Choose the version you want and save the file.