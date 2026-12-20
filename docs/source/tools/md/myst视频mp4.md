# MyST Markdown 插件 & 扩展语法

https://mystmd.org/guide/figures#videos

````
# https://mystmd.org/guide/figures#videos

:::{figure} ./xx.mp4
:width: 100%

An embedded video with a caption!
:::

:::{figure} http://127.0.0.1:8000/xx.mp4
:width: 100%

An embedded video with a caption!
:::



# MyST 的 iframe 是 Jupyter Book 自带的扩展指令，不是 MyST 核心语法。纯 myst-parser（Sphinx）、mystmd、VitePress、Docusaurus 默认都不认它，所以直接报 Unknown directive type: 'iframe'。
# jupyter-book build .

:::{iframe} https://www.youtube.com/embed/F3st8X0L1Ys
:width: 100%
Get up and running with MyST in Jupyter!
:::

# 直接嵌入 html语法
<iframe width="100%" height="400"
  src="https://www.bilibili.com/video/BV1AmQzBLEew"
  frameborder="0" allowfullscreen></iframe>
````









