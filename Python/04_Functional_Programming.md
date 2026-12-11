# 04 - 函数式编程

变量可以指向函数，函数名同样也是变量

```python
f = abs
print(f(-10))
```

高阶函数就是能接收其他函数作为参数，或者把函数作为返回值的函数

```python
def add(x, y, f):
    return f(x) + f(y)

print(add(-5, 6, abs))
```

## 4.1 高阶函数

map:

map函数接收两个参数，一个是函数，一个是Iterable，map将传入的函数依次作用到序列的每个元素，并把结果作为新的Iterator返回

```python
def f(x):
    return x * x
r = map(f, [1, 2, 3, 4, 5])
print(list(r))
```

reduce:

reduce把结果继续和序列的下一个元素做累积计算，其效果就是：reduce(f, [x1, x2, x3, x4]) = f(f(f(x1, x2), x3), x4)

```python
from functools import reduce
def add(x, y):
    return x + y
print(reduce(add, [1, 3, 5, 7, 9]))
```

```python
DIGITS = {'0': 0, '1': 1, '2': 2, '3': 3, '4': 4, '5': 5, '6': 6, '7': 7, '8': 8, '9': 9}

def str2int(s):
    def fn(x, y):
        return x * 10 + y
    def char2num(s):
        return DIGITS[s]
    return reduce(fn, map(char2num, s))
print(str2int('12345'))
```

Practice: 利用map函数，把用户输入的不规范的英文名字，变为首字母大写，其他小写的规范名字。输入：['adam', 'LISA', 'barT']，输出：['Adam', 'Lisa', 'Bart']

```python
def normalize(name):
    return name[0].upper() + name[1:].lower()
L1 = ['adam', 'LISA', 'barT']
L2 = list(map(normalize, L1))
print(L2)
```

Practice: 利用map和reduce编写一个str2float函数，把字符串'123.456'转换成浮点数123.456

```python
from functools import reduce

DIGITS = {'0': 0, '1': 1, '2': 2, '3': 3, '4': 4, '5': 5, '6': 6, '7': 7, '8': 8, '9': 9, '.': -1}
def str2float(s):
    def fn(x, y):
        if y == -1:
            fn.point = 1
            return x
        if hasattr(fn, 'point'):
            fn.point = fn.point * 0.1
            return x + y * fn.point
        else:
            return x * 10 + y
    def char2num(s):
        return DIGITS[s]
    return reduce(fn, map(char2num, s))
print(str2float('123.456'))
```

filter:

和map不同，filter把传入的函数依次作用于每个元素，然后根据返回值是True还是False决定保留还是丢弃该元素

```python
def is_odd(n):
    return n % 2 == 1

list(filter(is_odd, [1, 2, 4, 5, 6, 9, 10, 15]))
print(list(filter(is_odd, [1, 2, 4, 5, 6, 9, 10, 15])))
```

Practice:
  
回数是指从左向右读和从右向左读都是一样的数，例如12321，909。请利用filter筛选出回数：

```python
def is_palindrome(n):
    s = str(n)
    return s == s[::-1] # 回文数
print(list(filter(is_palindrome, range(1, 200))))
```

sorted:

```python
print(sorted([36, 5, -12, 9, -21]))
print(sorted([36, 5, -12, 9, -21], key=abs)) # 按绝对值排序
print(sorted(['bob', 'about', 'Zoo', 'Credit'], key=str.lower)) # 忽略大小写排序
print(sorted(['bob', 'about', 'Zoo', 'Credit'], key=str.lower, reverse=True)) # 反向排序
```

Practice:

L = [('Bob', 75), ('Adam', 92), ('Bart', 66), ('Lisa', 88)],分别按名字和成绩排序

```python
L = [('Bob', 75), ('Adam', 92), ('Bart', 66), ('Lisa', 88)]

def by_name(t):
    return t[0]
def by_score(t):
    return t[1]
L2 = sorted(L, key=by_name)
print(L2)   
L2 = sorted(L, key=by_score, reverse=True)
print(L2)
```

## 4.2 返回函数

高阶函数除了可以接受函数作为参数外，还可以把函数作为结果值返回

```python
def lazy_sum(*args):
    def sum():
        ax = 0
        for n in args:
            ax = ax + n
        return ax
    return sum
f = lazy_sum(1, 3, 5, 7, 9) #调用 f = lazy_sum(1, 3, 5, 7, 9) 时，返回的不是求和结果，而是 sum 函数对象
print(f()) #调用 f() 才真正计算结果
```

闭包：

内部函数 sum 引用了外部函数 lazy_sum 的参数和局部变量，当 lazy_sum 返回 sum 时，相关参数和变量都保存在返回的函数中

返回函数不要引用任何循环变量，或者后续会发生变化的变量

```python
def count():
    fs = []
    for i in range(1, 4):
        def f():
             return i * i
        fs.append(f)
    return fs

f1, f2, f3 = count()
print(f1()) 
print(f2()) 
print(f3())
```

nonlocal：

在 Python 中，如果你在函数内部对一个变量进行赋值（如 n = n + 1），Python 会默认这个变量是当前函数作用域的“局部变量”，但在闭包中，nonlocal 的作用是告诉 Python 解释器，“这个变量不在我的局部作用域里，去外层嵌套函数的作用域里找它，并且我要修改它。

```python
def createCounter():
    n = 0
    def counter():
        nonlocal n  # 声明：我要修改的是外层函数的变量 n
        n = n + 1
        return n
    return counter
counterA = createCounter()
print(counterA())
print(counterA())
```

## 4.3 匿名函数

没有函数名，主要用于实现简单的逻辑，通常是作为高阶函数（如 map, filter, sorted）的参数出现的

lambda 参数: 表达式

```python
square = lambda x: x * x
print(square(5))
```

```python
print(list(map(lambda x: x * x, [1, 2, 3, 4, 5])))

students = [('Bob', 75), ('Adam', 92), ('Bart', 66), ('Lisa', 88)]
sorted_students = sorted(students, key=lambda s: s[1], reverse=True)
print(sorted_students)
```

```python
L = [1,2,3,4,5,6,7,8,9,10]
new_l = list(filter(lambda x: x % 2 ==1, L))
print(new_l)
```

## 4.4 装饰器

```python
import functools

def log(func):
    @functools.wraps(func) # 保留原函数的名称和文档等信息
    def wrapper(*args, **kw): #接受任意参数的函数
        print(f'开始调用{func.__name__}()')
        return func(*args, **kw)
    return wrapper

@log # 装饰器写法
def now():
    print('2026-1-15')

now()
```

装饰器本身有时候也需要传递参数

```python
def log(text):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kw):
            print(f'[{text}] {func.__name__} is running...')
            return func(*args, **kw)
        return wrapper
    return decorator

@log('INFO')
def hello():
    print("Hello World!")

hello()
```

## 4.5 偏函数

```python
def int2(x, base=2):
    return int(x, base)
print(int2('10010'))
```

可以用如下方法创建新的函数 int2

```python
import functools
int2 = functools.partial(int, base=2)
print(int2('10010'))
```
