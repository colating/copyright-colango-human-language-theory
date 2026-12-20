# 管控文件的命名与gitignore规则

## 管控文件的命名规则

三级尾缀命名法： xxx_NOT-GIT_NOT-OPEN_NOT-BUILD

- 文件名字段说明
_NOT-GIT：文件只保存在本地，控制 xdev 的上传行为。
_NOT-OPEN：控制 xstart 的发布行为。禁止文件在 xstart 公开分支中发布。
_NOT-BUILD：控制 sphinx 的构建行为。

- 控制文件
1. xdev/.gitignore ：_NOT-GIT 只有这个元数据有效。文件只保存在本地。
2. xstart/.gitignore ：_NOT-GIT ，_NOT-OPEN ，_NOT-BUILD 同时有效。
3. conf.py/ exclude_patterns ： _NOT-BUILD，默认会 git上传；需要额外的 _NOT-GIT ，_NOT-OPEN 来控制上传行为。

- conf.py/ exclude_patterns 格式

exclude_patterns = [
    "**/*_NOT-BUILD*/**",
]


- .gitignore







