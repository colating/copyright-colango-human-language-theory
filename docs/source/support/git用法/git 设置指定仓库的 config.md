# git 设置指定仓库的 config

```
git config --local user.name myname "YourName"  
git config --local user.email myemail "noreply@local"  

# 当前仓库的 .git/config。防止 SSH 客户端尝试使用其他已加载的密钥\（如 ssh-agent 中的密钥\）
git config --local core.sshCommand "ssh -i ~/.ssh/id_ed25519_github -o IdentitiesOnly=yes"


# 测试指定密钥是否有效
# 用环境变量，临时生效
GIT_SSH_COMMAND="ssh -i ~/.ssh/id_rsa_custom" git ls-remote origin

```






