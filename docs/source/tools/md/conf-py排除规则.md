# conf.py/ exclude_patterns 格式

在 Sphinx 的 exclude_patterns 里，路径是相对于 source_dir（默认就是项目根，也就是 conf.py 所在目录）来匹配的，底层用的是类似 pathlib / fnmatch 扩展 glob 的规则（** 表示“跨任意层级目录”）。

exclude_patterns = ["**/drafts/**"]

- "**/drafts/**" 的含义

    **/ 前缀 = 在 source_dir 下任意层级
    后面 drafts/** = 那个 drafts 目录里的所有内容
    ✅ 排除所有位置的 drafts 目录：
        drafts/a.md
        blog/drafts/x.md
        docs/guide/drafts/y.rst
        a/b/c/drafts/z.md

等价于：“不管 drafts 藏在哪一层，只要目录名叫 drafts，整棵子树都别构建”。
