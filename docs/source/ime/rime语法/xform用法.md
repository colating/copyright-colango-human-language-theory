# xform用法

定製指南 https://github.com/rime/home/wiki/RimeWithSchemata#%E5%AE%9A%E8%A3%BD%E6%8C%87%E5%8D%97   
```
    - xform/^zh/A/            # 替換聲母鍵，用大寫以防與原有的字母混淆
```

detenele.schema.yaml.yml  
```
     # 韻母/介音還原
    - xform/iu/iou/
    # ============================================================
    # 2. 嚴格映射
    # ============================================================
    - xform/ang/F/
    - xform/ing/JG/    
```

terra_pinyin.schema.yaml.yml  
```
  comment_format:
    - xform ([aeiou])(ng?|r)([1234]) $1$3$2
    - xform ([aeo])([iuo])([1234]) $1$3$2
    - xform a1 ā
    - xform a2 á  
```
