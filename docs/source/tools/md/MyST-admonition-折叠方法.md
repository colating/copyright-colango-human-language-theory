# MyST admonition 折叠方法

`````
# 1
pip install sphinx-togglebutton
# 2
extensions = [
    "myst_parser",
    "sphinx_togglebutton",   # 关键：提供折叠 JS/CSS
]
myst_enable_extensions = ["colon_fence"]


# 方法 1
:::{admonition} 点击展开：排查步骤
:class: dropdown warning

1. 看日志
2. 重启服务
:::

# 方法 2
:::{dropdown} 点击展开：配置说明
:class: tip

```python
x = 1
:::

::::{dropdown} 外层可折叠
:::{note}
里面还能套 note
:::
::::


常见坑

    没装 sphinx_togglebutton → dropdown 类不会报错但点不动，页面上是静态框
    :class: dropdown 和标题之间空了一行 → class 被吞进正文，折叠失效
    用三反引号 ```{admonition} 包内层 ::: → 提前闭合，折叠区被截断（继续用 :::: 外层）
    老版 sphinx-togglebutton 要手动加 JS；新版 pip 装完在 html_static 自动注入，不用配
    想全局所有 admonition 默认可折叠 → 别硬改，每个写 :class: dropdown 最可控



`````










