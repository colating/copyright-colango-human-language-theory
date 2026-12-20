# myst语法

## 图片

- 放在 _static目录下的图片，只能使用英文。 \
  好像：sphinx要对中文文件名进行转码处理；但是，这个目录下的文件又禁止被修改。于是，造成链接失败。
- 在非 _static目录下，可以用中文。


Figures (images with captions)
````
## 图片底部可带文字说明
:::{figure-md}
![fishy](img/fun-fish.png){width=200px}

This is a caption in __*Markdown*__
:::

## 图片不带文字说明
```{image} img/fun-fish.png
:alt: fishy
:class: bg-primary
:width: 200px
:align: center
```
````





