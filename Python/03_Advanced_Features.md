# 03 - 高级特性

## 3.1 切片

```python
L = ['Michael', 'Sarah', 'Tracy', 'Bob', 'Jack']
print(L[0], L[1], L[2]) 
print(L[0:3])
print(L[:3])
print(L[1:4])
```

```python
L = list(range(100))
print(L[:10])      # 前10个数
print(L[-10:])     # 后10个数
print(L[10:20])   # 10-20的数
print(L[:10:2])   # 前10个数，每2个取一个
print(L[::5])     # 所有数，每5个取一个
print(L[:])       # 原样复制一个list
```

```python
def trim(s):
    start = 0
    while start < len(s) and s[start] == ' ':
        start += 1
    
    end = len(s)
    while end > start and s[end - 1] == ' ':
        end -= 1
    return s[start:end]
print(trim('  hello  '))
print(trim('hello  '))
```

## 3.2 迭代

```python
for ch in 'ABC':
    print(ch)
```

如何判断一个对象是否可以迭代？

```python
from collections.abc import Iterable
print(isinstance('abc', Iterable))
print(isinstance([1,2,3], Iterable))    
print(isinstance(123, Iterable)) # 整数不可迭代
```

如何迭代索引和元素本身？

```python
for i, value in enumerate(['A', 'B', 'C']):
    print(i, value)
```

Practice:

使用迭代查找一个list中最小和最大值，并返回一个tuple

```python
def findMinAndMax(L):
    if len(L) == 0:
        return (None, None)
    min = L[0]
    max = L[0]
    for x in L:
        if x < min:
            min = x
        if x > max:
            max = x
    return (min, max)
print(findMinAndMax([7, 1, 3, 9, 5]))
```

## 3.3 列表生成式

```python
print([x * x for x in range(1, 11)])
print([x * x for x in range(1, 11) if x % 2 == 0])
print([m + n for m in 'ABC' for n in 'XYZ'])
d = {'x': 'A', 'y': 'B', 'z': 'C' }
print([k + '=' + v for k, v in d.items()])
```

在一个列表生成式中，for前面的if ... else是表达式，而for后面的if是过滤条件，不能带else

```python
print([x * x for x in range(1, 11)])
print([x * x if x % 2 == 0 else -x for x in range(1,11)])
```

Practice:

```python
L1 = ['Hello', 'World', 18, 'Apple', None]
L2 = [s.lower() for s in L1 if isinstance(s, str)]
print(L2)
```

## 3.4 生成器

保存算法，不保存结果，且一次性，不支持下标

```python
g = (x * x for x in range(10))
for n in g:
    print(n)
```

```python
def fib(max):
    n, a, b = 0, 0, 1
    while n < max:
        yield b # 生成器函数
        a, b = b, a + b
        n += 1
    return 'done'
for x in fib(6):
    print(x)
```

Practice:

```python
def triangles():
    L = [1]
    while True:
        yield L
        L = [1] + [L[i] + L[i + 1] for i in range(len(L) - 1)] + [1]
n = 0
results = []
for t in triangles():
    results.append(t)
    n = n + 1
    if n == 10:
        break

for t in results:
    print(t)

if results == [
    [1],
    [1, 1],
    [1, 2, 1],
    [1, 3, 3, 1],
    [1, 4, 6, 4, 1],
    [1, 5, 10, 10, 5, 1],
    [1, 6, 15, 20, 15, 6, 1],
    [1, 7, 21, 35, 35, 21, 7, 1],
    [1, 8, 28, 56, 70, 56, 28, 8, 1],
    [1, 9, 36, 84, 126, 126, 84, 36, 9, 1]
]:
    print('测试通过!')
else:
    print('测试失败!')
```

## 3.5 迭代器

可以被next()函数调用并不断返回下一个值的对象称为迭代器：Iterator

可以使用isinstance()判断一个对象是否是Iterator对象

```python
from collections.abc import Iterator
print(isinstance((x for x in range(10)), Iterator))
print(isinstance([], Iterator))
print(isinstance({}, Iterator))
print(isinstance(123, Iterator))
```

生成器都是Iterator对象，但list、dict、str虽然是Iterable，却不是Iterator

把list、dict、str等Iterable变成Iterator可以使用iter()函数

```python
print(isinstance(iter([]), Iterator))
```
