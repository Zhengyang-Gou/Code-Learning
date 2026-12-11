# 01 - Python 基础与输入输出

## 1.0 输入与输出

输出，可用逗号隔开，输出多个值

```python
print('hello,world')
print('hello,world','moon')
print('200+300=',200+300)
```

输入

```python
name = input('请输入你的名字：')
print('你好，',name)
```

## 1.1 数据类型和变量

整数：

Python可以处理任意大小的整数，当然包括负整数，在程序中的表示方法和数学上的写法一模一样，例如：100，-8080，0，等等

计算机由于使用二进制，所以，有时候用十六进制表示整数比较方便，十六进制用0x前缀和0-9，a-f表示，例如：0xff00，0xa5b4c3d2，等等

对于很大的数，例如10000000000，很难数清楚0的个数。Python允许在数字中间以_分隔，因此，写成10_000_000_000和10000000000是完全一样的。十六进制数也可以写成0xa1b2_c3d4

浮点数：

浮点数可以用数学写法，如1.23，3.14，-9.01，等等。但是对于很大或很小的浮点数，就必须用科学计数法表示，把10用e替代，1.23x109就是1.23e9，或者12.3e8，0.000012可以写成1.2e-5，等等

字符串：

字符串是以单引号'或双引号"括起来的任意文本，比如'abc'，"xyz"等等。请注意，''或""本身只是一种表示方式，不是字符串的一部分，因此，字符串'abc'只有a，b，c这3个字符。如果'本身也是一个字符，那就可以用""括起来

转义字符\可以转义很多字符，比如\n表示换行，\t表示制表符，字符\本身也要转义，所以\\表示的字符就是\

```python
print('I\'m \"OK\"!')
print('\\\n\\')
```

```text
# 输出
I'm "OK"!
\
\
```

Python还允许用r''表示''内部的字符串默认不转义

```python
print(r'\\\t\\')
```

```text
# 输出
\\\t\\
```

为了简化，Python允许用'''...'''的格式表示多行内容

```python
print('''line1
... line2
... line3''')
```

```text
# 输出
line1
line2
line3
```

布尔值：

布尔值和布尔代数的表示完全一致，一个布尔值只有True、False两种值
布尔值可以用and、or和not运算

```python
print('5 > 3 is', 5 > 3)
print('False and True is', False and True)
```

空值：

空值是Python里一个特殊的值，用None表示。None不能理解为0，因为0是有意义的，而None是一个特殊的空值

变量：

变量不仅可以是数字，还可以是任意数据类型。
变量在程序中就是用一个变量名表示了，变量名必须是大小写英文、数字和_的组合，且不能用数字开头

```python
a = 123 # a是整数
print(a)
a = 'ABC' # a变为字符串
print(a)
```

```python
a = 'ABC'
b = a
a = 'XYZ'
print(b)
```

常量：

常量就是不能变的变量，通常用全部大写的变量名表示常量

## 1.2 字符串与编码

在计算机内存中，统一使用Unicode编码，当需要保存到硬盘或者需要传输的时候，就转换为UTF-8编码

在最新的Python 3版本中，字符串是以Unicode编码的

Python提供了ord()函数获取字符的整数表示，chr()函数把编码转换为对应的字符

```python
print(ord('A'))
print(chr(66))
print('\u4e2d\u6587')
```

```text
# 输出
65
B
中文
```

如果要在网络上传输，或者保存到磁盘上，就需要把str变为以字节为单位的bytes
为了避免乱码问题，应当始终坚持使用UTF-8编码对str和bytes进行转换

```python
s = 'ABC'
b = s.encode('utf-8')
print(b)
c = b'ABC'
s1 = c.decode('utf-8')
print(s1)
```

格式化

%运算符就是用来格式化字符串的。在字符串内部，%s表示用字符串替换，%d表示用整数替换，有几个%?占位符，后面就跟几个变量或者值，顺序要对应好

如果你不太确定应该用什么，%s永远起作用，它会把任何数据类型转换为字符串

有些时候字符串里面的%是一个普通字符，这个时候就需要转义，用%%来表示一个%

%d	整数
%f	浮点数
%s	字符串
%x	十六进制整数

```python
print('%02d-%03d' % (3, 1))
print('%.5f' % 3.1415926)
print('Age: %s. Gender: %s' % (25, True))
print('Growth rate: %.1f %%' % 7.5)
```

```text
# 输出
03-001
3.14159
Age: 25. Gender: True
Growth rate: 7.5 %
```

另一种格式化字符串的方法是使用字符串的format()方法

```python
print('Hello, {0}, 成绩提升了 {1:.1f}%'.format('小明', 17.125))
```

```text
# 输出
Hello, 小明, 成绩提升了 17.1%
```

最后一种格式化字符串的方法是使用以f开头的字符串，称之为f-string

```python
r = 2.5
s = 3.14 * r ** 2
print(f'The area of a circle with radius {r} is {s:.2f}')
```

## 1.3 list & tuple

Python内置的一种数据类型是列表：list, list是一种有序的集合，可以随时添加和删除其中的元素

```python
classmates = ['Michael', 'Bob', 'Tracy']
print(classmates)
print(len(classmates)) #元素个数
print(classmates[0])
print(classmates[-1]) #最后一个元素
classmates.append('Adam')
print(classmates)
classmates.insert(1, 'Jack') #插入到索引为1的位置
print(classmates)
classmates.pop(2) #删除索引为2的元素
print(classmates)
classmates[1] = 'Sarah' #把索引为1的元素替换成Sarah
print(classmates)
```

list里面的元素的数据类型也可以不同，list元素也可以是另一个list

```python
L = ['Apple', 123, True]
s = ['python', 'java', ['asp', 'php'], 'scheme']
print(s[2][1]) #获取子列表的元素
```

```text
# 输出
php
```

tuple和list非常类似，但是tuple一旦初始化就不能修改

```python
classmates = ('Michael', 'Bob', 'Tracy')
print(classmates)
t = (1)
print(t)
t = (1,)
print(t)
```

## 1.4 条件判断

```python
s = input('birth: ')
birth = int(s) #将字符串转换为整数
if birth < 2000:
    print('00前')
elif birth == 2000:
    print('00年')
else:
    print('00后')
```

```text
# 输出
00前
```

## 1.5 模式匹配

当我们用if ... elif ... elif ... else ...判断时，会写很长一串代码，可读性较差，可用match语句改写

```python
score = 'bjb'
match score:
    case 'A':
        print('score is A.')
    case 'B':
        print('score is B.')
    case 'C':
        print('score is C.')
    case _: # _表示匹配到其他任何情况
        print('score is ???.')
```

```text
# 输出
score is ???.
```

复杂匹配：match语句除了可以匹配简单的单个值外，还可以匹配多个值、匹配一定范围，并且把匹配后的值绑定到变量

```python
age = 9

match age:
    case x if x < 10: # 变量匹配，并判断条件
        print(f'< 10 years old: {x}')
    case 10:
        print('10 years old.')
    case 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 :
        print('11~18 years old.')
    case 19:
        print('19 years old.')
    case _:
        print('not sure.')
```

```text
# 输出
< 10 years old: 9
```

匹配列表：match语句还可以匹配列表

```python
args = ['gcc', 'hello.c', 'world.c', 'test.c']
# args = ['clean']
# args = ['gcc']

match args:
    # 如果仅出现gcc，报错:
    case ['gcc']:
        print('gcc: missing source file(s).')
    # 出现gcc，且至少指定了一个文件:
    case ['gcc', file1, *files]: # 使用*把剩余的所有参数都收集到files变量中
        print('gcc compile: ' + file1 + ', ' + ', '.join(files))
    # 仅出现clean:
    case ['clean']:
        print('clean')
    case _:
        print('invalid command.')
```

```text
# 输出
gcc compile: hello.c, world.c, test.c
```

## 1.6 循环

Python的循环有两种，一种是for...in循环

```python
sum = 0
for x in range(101): # 生成0到100的整数序列
    sum = sum + x
print(sum)
```

第二种循环是while循环，只要条件满足，就不断循环，条件不满足时退出循环

```python
sum = 0
n = 99
while n > 0:
    sum = sum + n
    n = n - 2
print(sum)
```

在循环中，break语句可以提前退出循环

```python
n = 1
while n <= 100:
    if n > 3: # 当n = 4时，条件满足，执行break语句
        break # break语句会结束当前循环
    print(n)
    n = n + 1
print('END')
```

在循环过程中，也可以通过continue语句，跳过当前的这次循环，直接开始下一次循环

```python
n = 0
while n < 10:
    n = n + 1
    if n % 2 == 0: # 如果n是偶数，执行continue语句
        continue # continue语句会直接继续下一轮循环，后续的print()语句不会执行
    print(n)
```

```text
# 输出
1
3
5
7
9
```

## 1.7 dict 和 set

```python
d = {'Michael': 95, 'Bob': 75, 'Tracy': 85}
print(d['Michael']) # 通过key取value
d['Jack'] = 90 # 添加key-value对
print(d)
print('Thomas' in d) # 检查key是否存在
print(d.get('Thomas')) # 如果key不存在，返回None
print(d.get('Thomas', -1)) # 如果key不存在，返回-1
print(d.pop('Bob')) # 删除key对应的项，并返回value
print(d)
```

```python
s = {1, 2, 3}
print(s)
s = set([1, 2, 3]) # 通过list创建set
print(s)
s = {1, 1, 2, 2, 3, 3} # 重复元素在set中自动被过滤
print(s)
s.add(6)
print(s)
s.remove(6) # 删除元素6
print(s)
```
