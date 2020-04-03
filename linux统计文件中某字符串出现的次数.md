### 统计数量和去重
```
cat check_info.log.2017-09-20 | awk -F '(txt=|&client)' '{print $2}'| sort | uniq -c

awk 命令中 -F 指定每一行的分隔符 在这里 '(txt=|&client)‘是分隔符，它是一个正则表达式。意义是，用’txt=‘或’&client’ 作为分隔符
```

### 按重复次数排序
```
cat check_info.log.2017-09-20 | sort | uniq -c | sort -nr
```