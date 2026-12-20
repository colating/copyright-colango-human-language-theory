# git 彻底清空远程分支的所有内容和历史

```
git fetch origin
git checkout main
git pull --ff-only        # 确保本地和远程一致
 
# 备份（后悔药）
git branch backup-main main
 
# 造孤儿分支：无父提交、无历史
git checkout --orphan clean-main
git rm -rf .              # 取消跟踪所有文件
git clean -fdx            # 删掉工作区残留（含 ignored）
 
# 可选：只留一个占位文件
echo "# Empty" > README.md
git add README.md
git commit -m "chore: reset main to empty root"
 
# 用新根替换本地 main
git branch -D main
git branch -m clean-main main
 
# 强推覆盖远程 main（分支名不变）
git push --force-with-lease origin main
# 如果 lease 因保护/缓存报错，再用：
# git push --force origin main
```
