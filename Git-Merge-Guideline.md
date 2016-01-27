This is the guideline of how to merge your local changes with remote github branch.

### Step 1: Install p4merge
open this link and download p4merge [https://www.perforce.com/product/components/perforce-visual-merge-and-diff-tools](https://www.perforce.com/product/components/perforce-visual-merge-and-diff-tools)
 
![](https://doc-0o-54-docs.googleusercontent.com/docs/securesc/0ra2r8ccrhift1h76e7splmjjirv8hct/evmthbdq5as5bmaov4h6vuqjmjqbct3j/1453917600000/04461109425129954756/04461109425129954756/0B8_EiNFQwm1vXy1HTmwwS3NBcVk?e=view)

After downloaded, open p4v.dmg, drag P4Merge to Applications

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

git will try to merge automatically, if there is still conflict, p4merge will open. Choose the version you want and save the file.