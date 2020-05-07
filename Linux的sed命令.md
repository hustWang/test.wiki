### 去除指定字符
```
cat hello.txt | sed 's/[()\-]//g'

去除()\-等等。
```
### 替换文字
```
将某个文件中的hello字符串替换为hi:
sed -i "s/hello/hi/g" test.txt

删除行首空格
sed -i 's/^ //g' test

删除行尾空格
sed -i 's/ $//g' test
```