# Colating IME

## “colating-fonts字库”更新。
（1）将“/usr/share/fonts/colating-fonts”目录下的所有文件（包括文件夹）删除。
（2）将共享文件夹“colating-ime+font-update- x.x.x-x /colating-fonts- x.x.x-x”下的字体文件拷贝到“/usr/share/fonts/colating-fonts”目录下。
（3）在LX终端里，进入“/usr/share/fonts/colating-fonts”目录，并依次运行以下3条命令：

```
mkfontscale
mkfontdir  // 这两条命令是生成字体的索引信息
fc-cache   //更新字体缓存
```
（4）完成。


```{eval-rst}

.. toctree::
   :glob:
   :maxdepth: 2

   字体安装/*
   字库与输入法设计/*
   rime语法/*

```
