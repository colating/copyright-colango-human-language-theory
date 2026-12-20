# MyST Glossary & Index

https://mystmd.org/guide/glossaries-and-terms#term-glossary

在 ablog场景，由于自带了索引功能。如果用户在使用相同的索引方法，会出现错误：
WARNING: more than one target found for 'myst' cross-reference 博弈五元递减随机主庄制: could be :std:ref:`Abcde` or :std:term:`Abcde` [myst.xref_ambiguous]
**解决:**
需要使用索引别名。

````
{index}`single: foo`

{index}`pair: container; push`

{index}`triple: module; search; path`

{index}`see: citations; bibliographies`

{index}`seealso: citations; bibliographies`

```{toctree}
:maxdepth: 2


genindex
```
````


# glossary.md（主术语表·单一真源）

````
# Glossary

:::{glossary}
MyST
: Markedly Structured Text，基于 Markdown 的 Sphinx 解析扩展。

Sphinx
: Python 文档生成器，MyST 的运行宿主。

term
: 在 `glossary` 中定义、正文用 `{term}`xxx`` 引用的词条。

genindex
: Sphinx 自动生成的通用索引页。

deflist
: MyST 扩展，提供 `Term\n: definition` 语法，glossary 必需。
:::

<!-- 别名/同义词路由：不新开定义，只补索引 -->
::{index}`Markedly Structured Text <MyST>`
::{index}`parser; MyST <MyST>`
:::{index}
see: Myst; MyST
pair: Markdown; MyST
:::


九、构建 & CI 校验
bash

# 本地
sphinx-build -b html docs docs/_build/html

# CI（术语拼错直接红）
sphinx-build -W --keep-going -b html docs docs/_build/html

-W 会把 term not in glossary 升级为 error，防止有人写 {term}Mystt``。

````










