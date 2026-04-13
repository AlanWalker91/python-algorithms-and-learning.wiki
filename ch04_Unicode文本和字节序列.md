# 第 4 章 Unicode 文本和字节序列

## 一、核心知识点总结

### 4.1 字符问题
- Python 3 的 `str` 是 Unicode 字符串；`bytes` 是字节序列
- **字符的标识**（码点）与**字节表示**（编码）是两回事
- 编码：码点 → 字节（`str.encode()`）
- 解码：字节 → 码点（`bytes.decode()`）

### 4.2 字节概要
- `bytes`（不可变）和 `bytearray`（可变）
- 每个元素是 0~255 的整数
- 切片返回同类型对象
- 显示时使用 ASCII 可打印字符或转义序列

### 4.3 基本的编码解码器
- 常用编码：`utf-8`、`utf-16`、`ascii`、`latin-1`（iso8859-1）、`gb2312`、`cp1252`
- `utf-8` 是 Web 的事实标准，兼容 ASCII
- 不同编码对同一字符可能产生不同字节

### 4.4 处理编码和解码问题
- **UnicodeEncodeError**：字符串中的字符在目标编码中不存在
  - 处理策略：`errors='ignore'`、`'replace'`、`'xmlcharrefreplace'`
- **UnicodeDecodeError**：字节序列不符合指定编码
  - 处理策略：`errors='ignore'`、`'replace'`
- **SyntaxError**：源文件编码与声明不一致
- **BOM（字节顺序标记）**：UTF-16 使用 BOM 标识字节序，UTF-8 不需要但 Windows 常加

### 4.5 如何找出字节序列的编码
- 无法 100% 确定，只能猜测
- `chardet` 库可以检测编码
- 通过 BOM 标记判断

### 4.6 处理文本文件
- **Unicode 三明治原则**：输入时尽早解码 → 中间只处理 str → 输出时尽晚编码
- `open()` 函数的 `encoding` 参数至关重要，不要依赖默认编码
- 不同操作系统默认编码不同（Windows 可能是 cp1252 / gbk，Linux 通常是 utf-8）

### 4.7 为正确比较而规范化 Unicode 字符串
- **NFC**（推荐）：使用组合字符（最短形式）
- **NFD**：使用分解字符
- **NFKC/NFKD**：兼容性分解（可能丢失格式信息）
- **大小写同一化**：`str.casefold()` 比 `str.lower()` 更彻底
- **规范化文本匹配**：先 NFC 规范化，再 casefold

### 4.8 Unicode 文本排序
- 不同语言有不同排序规则
- `locale.strxfrm` 可用于本地化排序
- `pyuca` 库实现 Unicode 排序算法

### 4.9 Unicode 数据库
- `unicodedata` 模块可按名称查找字符、获取字符属性
- `unicodedata.name()` 返回字符名称
- `unicodedata.numeric()` 返回字符的数值

### 4.10 双模式 API：str 和 bytes
- `re` 模块对 `str` 和 `bytes` 有不同行为（如 `\d` 匹配范围不同）
- `os` 模块函数接受 `str` 或 `bytes` 参数，返回相应类型

---

## 二、Python 技能树

- **基础**
  - `str` 和 `bytes` 类型区别
  - `encode()` 和 `decode()` 方法
  - 文件读写 `open()` 指定 `encoding`
- **中级**
  - 常用编码格式（utf-8、latin-1、ascii、gb2312）
  - 处理 `UnicodeEncodeError` / `UnicodeDecodeError`
  - `chardet` 库检测编码
  - BOM 字节顺序标记
  - Unicode 三明治原则
- **进阶**
  - Unicode 规范化（NFC/NFD/NFKC/NFKD）
  - `str.casefold()` 大小写同一化
  - `unicodedata` 模块
  - `locale.strxfrm` 本地化排序
  - `re` 模块对 `str` / `bytes` 的不同行为
  - `os` 函数的 `str` / `bytes` 双模式

---

## 三、常见误区与易踩的坑

1. **不指定 `encoding` 打开文件**：`open()` 默认使用系统编码，Windows 上可能不是 UTF-8，导致跨平台不一致。始终显式指定 `encoding='utf-8'`。

2. **混淆 `str` 和 `bytes`**：Python 3 中两者不能直接拼接或比较，`'abc' == b'abc'` 返回 `False`。

3. **假设所有文本都是 UTF-8**：很多遗留系统使用 Latin-1、GBK 等编码，需要正确检测和处理。

4. **忽略 Unicode 规范化**：同一个字符可能有多种 Unicode 表示（如 `é` = U+00E9 或 U+0065 + U+0301），直接比较会不相等。

5. **用 `lower()` 代替 `casefold()`**：`casefold()` 对某些特殊字符（如德语 `ß` → `ss`）处理更正确。

6. **忽略 BOM 标记**：UTF-8 带 BOM 的文件在解析时可能出现多余字符，应使用 `utf-8-sig` 编码。

7. **正则表达式对 `str`/`bytes` 行为不同**：`\d`、`\w` 在 `str` 模式下匹配更多 Unicode 字符，在 `bytes` 模式下仅匹配 ASCII。

8. **排序中文等非 ASCII 文本**：默认按码点排序，不符合语言习惯，需使用 locale 或专门的排序库。

---

## 四、10 道面试题

**Q1：Python 3 中 `str` 和 `bytes` 有什么区别？**
> `str` 是 Unicode 字符的不可变序列；`bytes` 是字节（0-255）的不可变序列。两者不能混合操作。`str.encode()` 转为 bytes，`bytes.decode()` 转为 str。

**Q2：什么是"Unicode 三明治"原则？**
> 在程序入口尽早将字节解码为字符串（str），内部全程使用 str 处理文本，在输出时尽晚将 str 编码为字节。这样避免中间环节的编码问题。

**Q3：`UnicodeEncodeError` 和 `UnicodeDecodeError` 分别在什么时候发生？**
> `UnicodeEncodeError`：将 str 编码为 bytes 时，字符在目标编码中不存在（如中文字符编码为 ASCII）。`UnicodeDecodeError`：将 bytes 解码为 str 时，字节序列不合法。

**Q4：为什么打开文件时应该始终指定 `encoding` 参数？**
> 不指定时使用 `locale.getpreferredencoding()`，不同操作系统默认值不同（Windows 可能是 GBK，Linux 是 UTF-8），导致跨平台行为不一致。

**Q5：NFC 和 NFD 规范化有什么区别？**
> NFC 使用组合字符（最短形式），如 `é` = U+00E9；NFD 使用分解字符，如 `é` = U+0065 + U+0301。比较 Unicode 字符串前应先规范化。

**Q6：`str.casefold()` 和 `str.lower()` 有什么区别？**
> `casefold()` 更激进，处理了 `lower()` 不覆盖的情况，如德语 `ß` → `ss`，微符号 `µ` → `μ`。用于大小写不敏感比较时应优先使用 `casefold()`。

**Q7：如何检测未知字节序列的编码？**
> 无法 100% 确定。可用 `chardet` 库基于统计分析猜测编码；检查 BOM 标记；根据数据来源推断。

**Q8：UTF-8 编码有什么特点？为什么是 Web 标准？**
> UTF-8 变长编码（1-4 字节）；ASCII 兼容；无字节序问题（不需要 BOM）；对英文文本高效。是 Web、JSON、HTTP 的默认编码。

**Q9：`bytes` 和 `bytearray` 有什么区别？**
> `bytes` 不可变，`bytearray` 可变。两者切片都返回同类型。`bytearray` 可以就地修改（如 `ba[0] = 97`），适用于需要修改字节序列的场景。

**Q10：`unicodedata` 模块有什么用？**
> 提供 Unicode 字符数据库访问：`name()` 获取字符名称、`numeric()` 获取数值、`category()` 获取分类等。可用于按名称查找特殊字符。

---

## 五、实际开发应用场景

1. **Web 开发**：HTTP 请求/响应的编码处理，HTML 页面编码声明，JSON 数据的 UTF-8 编码。

2. **文件处理**：读写 CSV、日志等文本文件时正确处理编码，特别是跨平台项目。

3. **国际化（i18n）**：Unicode 规范化确保不同输入法产生的相同文本能正确比较和搜索。

4. **数据清洗**：处理多编码混合的遗留数据，使用 `chardet` 检测编码后统一转为 UTF-8。

5. **网络编程**：socket 通信中 str 和 bytes 的转换，协议头的编码解码。

6. **搜索与排序**：对多语言文本进行正确的大小写不敏感搜索（casefold + NFC）和本地化排序。

7. **爬虫开发**：处理不同网站的编码差异，自动检测并转换网页编码。
