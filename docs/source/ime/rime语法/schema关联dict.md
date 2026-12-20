# schema 关联 dict

colating-cofang-rime-dict.dict.yaml  
```
## 通过：查询中介码ARBXz
# 输出上屏幕：输出字符或字符串
输出字符或字符串	ARBXz
```

colating-ime-standard.schema.yaml  
```
speller:
  alphabet: ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-.,;'`"']>
  delimiter: " _"
  auto_select: true
  algebra:
    ## 归档功能字母     小写
    # 1. 键盘输入：,Z
    # 2. 获得 dict.yaml中的查询中介码ARBXz
    - xform/ARBXz/,Z/
```
    
    
    
    
