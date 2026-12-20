# MyST Markdown 插件 & 扩展语法

## MyST

```
搜索方法说明 </tools/search>**此处的右侧，这里不允许有空格**
```

```
pip install myst-parser  
  extensions = ["myst_parser"]
```

pip install myst-parser

pip install linkify-it-py

# 5.4. 可选的 MyST 扩展语法

````
```myst_enable_extensions = [
    # 用于解析美元$和$$封装的数学和LaTeX 数学公式解析
    "dollarmath","amsmath",
    # 定义列表
    "deflist",
    # 冒号的代码围栏
    "colon_fence",
    # HTML 警告
    "html_admonition",
    # HTML 图像
    "html_image",
    # 智能引号与替换件
    "smartquotes","replacements",
    # 链接
    "linkify",
    # 替换
    "substitution",
    # 任务列表
    "tasklist"
]
```
````
  
- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media


3.3.3.6.1. 带有标题的图片

通过添加"colon_fence"到myst_enable_extensions（在 sphinx conf.py 配置文件中），我们可以组合上述两种扩展语法，以创建figure名为figure-md.

`````
:::{figure-md} fig-target
:class: myclass

<img src="img/fun-fish.png" alt="fishy" class="bg-primary mb-1" width="200px">

This is a caption in **Markdown**
:::
`````

````
# https://myst-parser.readthedocs.io/en/latest/syntax/images_and_figures.html

```{image} img/fun-fish.png
:alt: fishy
:class: bg-primary
:width: 200px
:align: center
```
````





