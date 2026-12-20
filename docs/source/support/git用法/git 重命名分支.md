# git 重命名分支

如果当前就在要改名的分支上：‌

git branch -m <新分支名>

示例：将当前分支 feat/login 改为 feat/user-auth

git branch -m feat/user-auth

**总结流程图** \
1. git branch -m <新名> （本地改名）
2. git push -u origin <新名> （推送新分支）
3. git push origin --delete <旧名> （删除远程旧分支）
4. git remote prune origin （清理本地缓存）

