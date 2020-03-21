### 统计文件大小总和
### find方式
`find ./ -name *.log|xargs du -ck // k表示kb，如果统计字节数，可以是 -cb`

### 查找某个时间段的日志
`sed -n '/起始时间/,/结束时间/p' all.log`

### 计算多行数值求和
`cat /tmp/1.log |awk '{sum+=$1} END {print sum}'`

### while循环计算1-100的和
```
#!/bin/bash
i=1
sum=0
while [ $i -le 100 ]
do
 let sum=sum+$i
 let i++
done
echo $sum
```