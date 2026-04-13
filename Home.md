# 《流畅的 Python（第2版）》学习笔记

> 基于 [巴西] Luciano Ramalho 著《Fluent Python, 2nd Edition》整理
> 每章包含：核心知识点总结 | Python 技能树 | 常见误区 | 10 道面试题 | 实际应用场景

---

## 第一部分：数据结构

| 章节 | 主题 | 核心关键词 |
|------|------|-----------|
| [第 1 章](ch01_Python数据模型) | Python 数据模型 | 特殊方法、dunder methods、数据模型 |
| [第 2 章](ch02_丰富的序列) | 丰富的序列 | 列表推导式、切片、元组、deque |
| [第 3 章](ch03_字典和集合) | 字典和集合 | dict、set、defaultdict、哈希表 |
| [第 4 章](ch04_Unicode文本和字节序列) | Unicode 文本和字节序列 | 编码解码、UTF-8、规范化 |
| [第 5 章](ch05_数据类构建器) | 数据类构建器 | namedtuple、NamedTuple、@dataclass |
| [第 6 章](ch06_对象引用可变性和垃圾回收) | 对象引用、可变性和垃圾回收 | 引用、拷贝、GC、weakref |

## 第二部分：函数即对象

| 章节 | 主题 | 核心关键词 |
|------|------|-----------|
| [第 7 章](ch07_函数是一等对象) | 函数是一等对象 | 高阶函数、lambda、callable、partial |
| [第 8 章](ch08_函数中的类型提示) | 函数中的类型提示 | 渐进式类型、TypeVar、Protocol、Mypy |
| [第 9 章](ch09_装饰器和闭包) | 装饰器和闭包 | 闭包、nonlocal、lru_cache、singledispatch |
| [第 10 章](ch10_使用一等函数实现设计模式) | 使用一等函数实现设计模式 | 策略模式、命令模式、函数替代类 |

## 第三部分：类和协议

| 章节 | 主题 | 核心关键词 |
|------|------|-----------|
| [第 11 章](ch11_符合Python风格的对象) | 符合 Python 风格的对象 | __repr__、__hash__、@property、__slots__ |
| [第 12 章](ch12_序列的特殊方法) | 序列的特殊方法 | __getitem__、切片、鸭子类型 |
| [第 13 章](ch13_接口协议和抽象基类) | 接口、协议和抽象基类 | ABC、Protocol、鸭子类型、虚拟子类 |
| [第 14 章](ch14_继承) | 继承：瑕瑜互见 | MRO、混入类、super()、多重继承 |
| [第 15 章](ch15_类型提示进阶) | 类型提示进阶 | TypedDict、@overload、型变、Generic |
| [第 16 章](ch16_运算符重载) | 运算符重载 | __add__、__radd__、NotImplemented |

## 第四部分：控制流

| 章节 | 主题 | 核心关键词 |
|------|------|-----------|
| [第 17 章](ch17_迭代器生成器和经典协程) | 迭代器、生成器和经典协程 | yield、yield from、itertools、惰性求值 |
| [第 18 章](ch18_with_match和else块) | with、match 和 else 块 | 上下文管理器、contextlib、模式匹配 |
| [第 19 章](ch19_Python并发模型) | Python 并发模型 | GIL、线程、进程、协程 |
| [第 20 章](ch20_并发执行器) | 并发执行器 | ThreadPoolExecutor、ProcessPoolExecutor、Future |
| [第 21 章](ch21_异步编程) | 异步编程 | asyncio、async/await、事件循环 |

## 第五部分：元编程

| 章节 | 主题 | 核心关键词 |
|------|------|-----------|
| [第 22 章](ch22_动态属性和特性) | 动态属性和特性 | __getattr__、@property、cached_property |
| [第 23 章](ch23_属性描述符) | 属性描述符 | __get__、__set__、覆盖型/非覆盖型描述符 |
| [第 24 章](ch24_类元编程) | 类元编程 | type、元类、__init_subclass__、__prepare__ |
