# 第 18 章 with、match 和 else 块

## 一、核心知识点总结

### 18.1 上下文管理器和 with 块
- **`with` 语句**：确保资源的正确获取和释放
- **上下文管理器协议**：实现 `__enter__` 和 `__exit__`
  - `__enter__`：进入 with 块时调用，返回值绑定到 `as` 变量
  - `__exit__(exc_type, exc_val, exc_tb)`：退出时调用，即使有异常
  - `__exit__` 返回 `True` 表示抑制异常
- **常见上下文管理器**：文件对象、锁、数据库连接、decimal 精度设置

### 18.2 contextlib 包
- **`@contextmanager`**：用生成器函数创建上下文管理器
  - `yield` 之前是 `__enter__` 逻辑
  - `yield` 之后是 `__exit__` 逻辑
  - `yield` 的值绑定到 `as` 变量
- **其他工具**：
  - `closing()`：为没有 `close()` 协议的对象添加上下文管理
  - `suppress(*exceptions)`：抑制指定异常
  - `redirect_stdout` / `redirect_stderr`：重定向输出
  - `ExitStack`：管理动态数量的上下文管理器

### 18.3 案例分析：lis.py 中的模式匹配
- 使用 `match/case` 实现 Scheme 语言解释器
- 模式匹配处理不同形式的 S-表达式
- 演示了序列模式、映射模式和 OR 模式的综合使用

### 18.4 if 语句之外的 else 块
- **`for/else`**：循环正常完成（未被 `break` 中断）时执行 `else`
- **`while/else`**：同上
- **`try/else`**：`try` 块没有异常时执行 `else`（`except` 之后、`finally` 之前）

---

## 二、Python 技能树

- **基础**
  - `with` 语句打开文件
  - `try/except/finally` 异常处理
- **中级**
  - 上下文管理器协议（`__enter__`/`__exit__`）
  - `@contextmanager` 装饰器
  - `for/else`、`try/else` 语法
  - `contextlib.suppress()`
- **进阶**
  - 自定义上下文管理器类
  - `ExitStack` 管理动态上下文
  - `match/case` 综合模式匹配
  - OR 模式、卫语句
  - `__exit__` 异常处理和抑制

---

## 三、常见误区与易踩的坑

1. **`for/else` 的语义误解**：`else` 在循环**未被 break 中断时**执行，而非"循环没有执行"。

2. **`with` 不等于 `try/finally`**：上下文管理器可以在 `__exit__` 中抑制异常（返回 True），`finally` 不能。

3. **`@contextmanager` 必须有 yield**：生成器必须恰好 yield 一次。没有 yield 或 yield 多次都会出错。

4. **`__exit__` 返回 True 的风险**：抑制异常可能隐藏 bug，应谨慎使用。

5. **`as` 变量不是 `__enter__` 的调用者**：`with open(f) as file` 中 `file` 是 `__enter__()` 的返回值，不一定是上下文管理器本身。

6. **`try/else` 中不应包含可能出错的代码到 try 中**：`else` 块用于放置只在 try 成功时执行的代码，使异常处理更精确。

7. **`match/case` 中的变量绑定**：case 中的裸名称（非点号限定）会被当作捕获变量而非常量匹配。

---

## 四、10 道面试题

**Q1：上下文管理器协议包含哪些方法？**
> `__enter__()` 和 `__exit__(exc_type, exc_val, exc_tb)`。前者在进入 with 块时调用，后者在退出时调用（无论是否有异常）。

**Q2：`@contextmanager` 装饰器如何工作？**
> 将生成器函数转为上下文管理器。yield 前的代码等同于 `__enter__`，yield 后的代码等同于 `__exit__`，yield 的值绑定到 as 变量。

**Q3：`for/else` 中 `else` 何时执行？**
> 当 for 循环正常完成（没有被 break 中断）时执行。如果循环被 break 中断，else 不执行。

**Q4：`try/else` 中 `else` 的作用是什么？**
> try 块没有抛出异常时执行 else 块。将"只在成功时执行"的代码放在 else 中，使异常处理更精确。

**Q5：`__exit__` 返回 True 有什么效果？**
> 抑制异常，with 块后的代码继续执行。不返回 True 或返回假值则异常继续传播。

**Q6：`contextlib.ExitStack` 有什么用？**
> 管理动态数量的上下文管理器。可以在运行时添加上下文管理器，全部在退出时按 LIFO 顺序清理。

**Q7：`contextlib.suppress()` 的用途？**
> 抑制指定类型的异常。`with suppress(FileNotFoundError): os.remove('temp')` 如果文件不存在不报错。

**Q8：with 语句和 try/finally 有什么区别？**
> with 更简洁，可以通过 `__exit__` 返回值抑制异常；上下文管理器可复用。try/finally 更通用但更冗长。

**Q9：`match/case` 中 OR 模式如何使用？**
> 用 `|` 连接多个模式：`case 'quit' | 'exit' | 'q': ...`。任一模式匹配即执行该分支。

**Q10：如何在 `@contextmanager` 中处理异常？**
> 在 yield 处用 try/except 包裹：`try: yield value except Exception: handle() finally: cleanup()`。

---

## 五、实际开发应用场景

1. **资源管理**：文件、网络连接、数据库连接、锁的自动获取和释放。

2. **临时状态修改**：临时修改精度设定、环境变量、工作目录，退出时自动恢复。

3. **事务管理**：数据库事务的开始/提交/回滚。

4. **测试固件**：`@contextmanager` 创建测试前后的 setup/teardown 逻辑。

5. **协议解析**：`match/case` 解析不同格式的消息或命令（如解释器、路由器）。

6. **搜索与验证**：`for/else` 在搜索循环中检测"未找到"的情况。
