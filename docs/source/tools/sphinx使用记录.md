# Sphinx使用记录

MyST Syntax Reference  https://myst-parser.readthedocs.io/en/v0.17.2/syntax/reference.html#myst-syntax-reference   

CN

https://studynotes.readthedocs.io/zh/main/struct/MyST/syntax-guide.html   
https://brucekomike.github.io/robotics/92-markdown/index.html

rst-to-myst  
https://rst-to-myst.readthedocs.io/en/latest/

Use the rst-to-myst CLI or the MySTyc interactive web interface.
​
## 目录树 toctree

统一使用 md语法：采用 MyST 语法，淘汰掉 rst语法。

**采用 MyST md 语法**

````  
```{toctree}
:glob:
:maxdepth: 2
:hidden:
:caption: 思想草稿目录 @Copyright

/idea/index-other-idea
```

```{toctree}
:maxdepth: 2
:hidden:
:caption: 通用语言文字创造理论 @Copyright

Clgo 通用语文原理 </clgo-language_theory/index>  
```  

注：
':hidden:' 影响左侧目录列表中，:caption: 内容的显示。
- 没有 :hidden:，则 :caption: 的内容不现实出来 。

````

---

**淘汰掉 rst语法**

rst `.. toctree::` 的目录结构

在主 index文件中：

````  
```{eval-rst}

.. toctree::
   :glob:
   :maxdepth: 2
   :caption: 自定义目录标题

   /dir/index
```  
````

由于 /dir/index 在子目录下，因此：
- 当在 /dir/index中有可用标题时，RTD左侧菜单将显示之。
- 当在 /dir/index中没有可用标题时，RTD左侧菜单将显示在 /dir/index中索引的下一级标题。

## MyST 原生 ​​html​​ 指令

MyST 支持 ​​{raw}​​ 指令，也支持 ​​{include}​​。

如果 snippet.html 是纯 HTML  
````    
```{raw} html
:file: path/to/your/snippet.html
```    
````

如果 ​​snippet.html​​ 里其实是 MyST / Markdown + HTML：  
```  
{include} path/to/your/snippet.html
```

直接内联 HTML（内容很短时）

```
    <div class="my-snippet">
      Hello from HTML
    </div>  
```  
MyST 默认允许原始 HTML 通过。

用 ​​raw​​ 块（内容写在文档里）    
````
```{raw} html
<div>inline html</div>
```
````


