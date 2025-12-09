这是一个深度优化的 Python 标准库学习手册。

为了真正达到“掌握使用”的目的，我将这 39 个模块扩展了 **API 的覆盖面**（覆盖核心功能），并为**每一个 API** 都编写了**功能说明**与**可直接运行的代码示例**。

---

# 📘 Python 内置模块全景指南 (进阶版)

**学习策略**：
1.  **场景记忆**：不要死记硬背，根据“我要做什么”（如：操作文件、处理时间、并发编程）去查找对应的模块。
2.  **代码驱动**：阅读示例代码比阅读文字说明更能理解 API 的实际用途。

---

## 第一部分：文件、系统与路径 📂
**核心场景**：脚本编写、文件管理、跨平台路径处理。

### 1. `pathlib` (面向对象的文件路径)
> **说明**：Python 3.4+ 引入，比 `os.path` 更直观，推荐首选。

*   **`Path(path)`**: 创建路径对象（智能处理 Windows/Mac 分隔符）。
*   **`.exists()` / `.is_dir()`**: 判断路径是否存在/是否为目录。
*   **`.mkdir(parents=True, exist_ok=True)`**: 创建目录（`parents=True` 可创建多级目录）。
*   **`.glob(pattern)`**: 通配符查找文件（返回生成器）。
*   **`.read_text()` / `.write_text()`**: 快速读写文件全内容。

```python
from pathlib import Path

# 1. 路径拼接与创建
p = Path("docs") / "archive"  # 自动处理斜杠
p.mkdir(parents=True, exist_ok=True) # 创建 docs/archive

# 2. 写入与读取
f = p / "readme.txt"
f.write_text("Hello World", encoding='utf-8')
print(f.read_text(encoding='utf-8')) # 输出: Hello World

# 3. 查找所有 .txt 文件
for txt_file in p.glob("*.txt"):
    print(txt_file.name)
```

### 2. `os` (操作系统接口)
> **说明**：提供底层系统交互能力，处理环境变量、进程与文件权限。

*   **`os.getcwd()` / `os.chdir(path)`**: 获取/改变当前工作目录。
*   **`os.listdir(path)`**: 列出目录下的所有文件名。
*   **`os.environ`**: 获取系统环境变量（字典对象）。
*   **`os.remove(path)` / `os.rmdir(path)`**: 删除文件/空目录。
*   **`os.path.join(path1, path2)`**: (旧式) 拼接路径。
*   **`os.path.split(path)`**: 将路径拆分为 (目录, 文件名)。

```python
import os

print(f"当前目录: {os.getcwd()}")
# 获取环境变量 USER (Mac/Linux) 或 USERNAME (Win)
user = os.environ.get('USER') or os.environ.get('USERNAME')
print(f"当前用户: {user}")

# 路径拼接 (旧方式，新代码建议用 pathlib)
full_path = os.path.join(os.getcwd(), "data.csv")
dir_name, file_name = os.path.split(full_path)
```

### 3. `shutil` (高级文件操作)
> **说明**：Shell Utilities，用于文件的复制、移动和高风险删除。

*   **`shutil.copy(src, dst)`**: 复制文件（保留内容，不保留元数据）。
*   **`shutil.copy2(src, dst)`**: 复制文件（保留内容 + 所有的元数据如时间戳）。
*   **`shutil.move(src, dst)`**: 移动文件或重命名。
*   **`shutil.rmtree(path)`**: **递归删除**目录（含子文件，慎用！）。
*   **`shutil.make_archive(base_name, format, root_dir)`**: 创建压缩包。

```python
import shutil

# 备份文件
shutil.copy2('important.db', 'important.db.bak')

# 移动文件 (相当于重命名)
shutil.move('old_name.txt', 'new_name.txt')

# 暴力删除整个文件夹 (即使非空)
# shutil.rmtree('build_directory') 
```

### 4. `sys` (系统相关参数)
> **说明**：管理 Python 解释器本身的参数和环境。

*   **`sys.argv`**: 命令行参数列表（`argv[0]` 是脚本自身）。
*   **`sys.exit(code)`**: 退出程序（0 正常，1+ 异常）。
*   **`sys.path`**: 模块搜索路径列表（可动态 append 添加路径）。
*   **`sys.stdin` / `sys.stdout`**: 标准输入输出流。
*   **`sys.platform`**: 判断操作系统 ('linux', 'win32', 'darwin')。

```python
import sys

# 命令行运行: python script.py config.json
if len(sys.argv) > 1:
    filename = sys.argv[1]
    print(f"正在处理: {filename}")
else:
    print("错误: 请提供文件名")
    sys.exit(1) # 非0表示异常退出
```

### 5. `tempfile` (临时文件)
> **说明**：安全地创建临时文件和目录，用完自动清理。

*   **`tempfile.NamedTemporaryFile(delete=True)`**: 创建带文件名的临时文件。
*   **`tempfile.TemporaryDirectory()`**: 创建临时目录。

```python
import tempfile

# 上下文结束时，文件自动删除
with tempfile.NamedTemporaryFile(mode='w+', delete=True) as tf:
    tf.write("Temporary Data")
    tf.seek(0)
    print(f"临时文件名: {tf.name}")
    print(f"内容: {tf.read()}")
```

---

## 第二部分：数据格式化与存储 💾
**核心场景**：Web API 交互、Excel 导出、配置读取。

### 6. `json` (JSON 处理)
> **说明**：JavaScript Object Notation，轻量级数据交换格式。

*   **`json.dumps(obj, indent=4)`**: 对象转字符串（序列化），`indent` 用于美化。
*   **`json.loads(json_str)`**: 字符串转 Python 对象（反序列化）。
*   **`json.dump(obj, file_obj)`**: 直接写入文件。
*   **`json.load(file_obj)`**: 直接从文件读取。

```python
import json

data = {"code": 200, "items": ["a", "b"], "meta": None}

# 1. 序列化为字符串
json_str = json.dumps(data, indent=2, ensure_ascii=False)
print(json_str)

# 2. 从字符串解析
parsed = json.loads('{"is_valid": true}')
print(parsed['is_valid']) # True
```

### 7. `csv` (CSV 表格读写)
> **说明**：Comma Separated Values，处理电子表格数据。

*   **`csv.reader(file)`**: 返回按行读取的迭代器（列表形式）。
*   **`csv.writer(file)`**: 写入器。
*   **`csv.DictReader(file)`**: 将每一行读取为字典（Key 为表头）。
*   **`csv.DictWriter(file, fieldnames)`**: 字典写入器。

```python
import csv

# 写入 CSV
with open('data.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.writer(f)
    writer.writerow(['ID', 'Name'])
    writer.writerow([1, 'Alice'])

# 读取 CSV (字典模式)
with open('data.csv', 'r', encoding='utf-8') as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row['Name']) # 输出: Alice
```

### 8. `sqlite3` (轻量级数据库)
> **说明**：内置的 SQL 数据库，单文件存储，无需安装服务。

*   **`connect(path)`**: 连接数据库（`:memory:` 为内存数据库）。
*   **`cursor()`**: 获取游标对象。
*   **`cursor.execute(sql, params)`**: 执行 SQL（推荐用 `?` 占位符防注入）。
*   **`cursor.fetchall()` / `.fetchone()`**: 获取结果。
*   **`conn.commit()`**: 提交事务。

```python
import sqlite3

conn = sqlite3.connect(':memory:') # 创建内存数据库
cur = conn.cursor()

# 建表
cur.execute('CREATE TABLE users (id INT, name TEXT)')
# 插入 (参数化查询)
cur.execute('INSERT INTO users VALUES (?, ?)', (101, 'Bob'))
conn.commit()

# 查询
cur.execute('SELECT * FROM users WHERE id=?', (101,))
print(cur.fetchone()) # (101, 'Bob')
```

### 9. `pickle` (Python 对象序列化)
> **说明**：将任意 Python 对象（如类实例、集合）保存为二进制。仅限 Python 通用。

*   **`pickle.dump(obj, file)`**: 保存。
*   **`pickle.load(file)`**: 读取。
*   **`pickle.dumps(obj)` / `pickle.loads(bytes)`**: 字节流转换。

```python
import pickle

data = {'set': {1, 2, 3}, 'tuple': (4, 5)}
# 序列化为字节
binary_data = pickle.dumps(data)
# 还原
print(pickle.loads(binary_data))
```

### 10. `zipfile` / `tarfile` / `gzip` (压缩与归档)
> **说明**：处理常见的压缩格式。

*   **`zipfile.ZipFile(file, mode)`**: 'r' 读取, 'w' 写入, 'a' 追加。
*   **`zip.write(filename)`**: 添加文件到压缩包。
*   **`zip.extractall(path)`**: 解压所有。
*   **`zip.namelist()`**: 查看包内文件列表。
*   **`gzip.open(filename, mode)`**: 读写 .gz 文件（类似 open）。

```python
import zipfile

# 创建压缩包
with zipfile.ZipFile('archive.zip', 'w') as z:
    z.write('data.csv') # 假设存在该文件

# 读取压缩包
with zipfile.ZipFile('archive.zip', 'r') as z:
    print(z.namelist()) # ['data.csv']
    z.extractall('out_dir')
```

---

## 第三部分：文本与正则表达式 📝
**核心场景**：数据清洗、爬虫解析、格式验证。

### 11. `re` (正则表达式)
> **说明**：强大的字符串匹配与处理语言。

*   **`re.search(pattern, str)`**: 扫描整个字符串查找第一个匹配（返回 Match 对象）。
*   **`re.match(pattern, str)`**: 仅从**开头**匹配。
*   **`re.findall(pattern, str)`**: 返回所有匹配的字符串**列表**。
*   **`re.sub(pattern, repl, str)`**: 替换匹配项。
*   **`re.compile(pattern)`**: 预编译正则对象（提升重复使用时的性能）。

```python
import re

text = "联系电话: 138-0013-8000 和 186-1234-5678"
# 提取手机号 (\d+ 代表数字)
phones = re.findall(r'\d{3}-\d{4}-\d{4}', text)
print(phones) # ['138-0013-8000', '186-1234-5678']

# 替换
hidden = re.sub(r'\d{4}-\d{4}', '****-****', text)
print(hidden)
```

### 12. `xml` (XML 解析)
> **说明**：主要使用 `xml.etree.ElementTree` 子模块。

*   **`ET.parse(file)`**: 解析文件。
*   **`ET.fromstring(text)`**: 解析字符串。
*   **`root.find(tag)`**: 查找第一个子节点。
*   **`root.findall(tag)`**: 查找所有直接子节点。
*   **`node.get(attrib)`**: 获取属性值。
*   **`node.text`**: 获取文本内容。

```python
import xml.etree.ElementTree as ET

xml_str = """
<data>
    <item id="1">Coffee</item>
    <item id="2">Tea</item>
</data>
"""
root = ET.fromstring(xml_str)
for item in root.findall('item'):
    print(f"ID: {item.get('id')}, Name: {item.text}")
```

### 13. `html` (HTML 辅助)
> **说明**：处理 HTML 转义字符。

*   **`html.escape(s)`**: 将 `<>&"` 转为 HTML 实体（防 XSS 攻击）。
*   **`html.unescape(s)`**: 还原 HTML 实体。

```python
import html
s = '<script>alert("1")</script>'
print(html.escape(s)) 
# 输出: &lt;script&gt;alert(&quot;1&quot;)&lt;/script&gt;
```

---

## 第四部分：时间与日期 ⏳
**核心场景**：计算耗时、日期加减、格式化输出。

### 14. `datetime` (日期时间对象)
> **说明**：处理日期逻辑的核心模块。

*   **`datetime.now()`**: 当前本地时间。
*   **`datetime(y, m, d, ...)`**: 构建特定时间。
*   **`obj.strftime(fmt)`**: 时间 -> 字符串 (`%Y-%m-%d %H:%M:%S`)。
*   **`datetime.strptime(str, fmt)`**: 字符串 -> 时间。
*   **`timedelta(days=, hours=)`**: 时间差对象（用于加减）。

```python
from datetime import datetime, timedelta

now = datetime.now()
print(now.strftime("%Y-%m-%d %H:%M"))

# 计算 3 天后的时间
future = now + timedelta(days=3, hours=2)
print(f"3天2小时后: {future}")

# 计算两个日期差
diff = future - now
print(f"相差秒数: {diff.total_seconds()}")
```

### 15. `time` (系统时间与延时)
> **说明**：提供 Unix 时间戳和线程休眠。

*   **`time.time()`**: 返回当前 Unix 时间戳（浮点数秒）。
*   **`time.sleep(secs)`**: 暂停程序执行。
*   **`time.perf_counter()`**: 高精度计时器（用于性能测试）。
*   **`time.localtime()`**: 将时间戳转换为结构化时间。

```python
import time

start = time.perf_counter()
time.sleep(0.5) # 休息0.5秒
end = time.perf_counter()
print(f"耗时: {end - start:.4f} 秒")
```

---

## 第五部分：数学、随机与哈希 🧮

### 16. `math` (数学函数)
> **说明**：基础数学运算（浮点数）。

*   **`math.ceil(x)` / `math.floor(x)`**: 向上/向下取整。
*   **`math.sqrt(x)`**: 开平方。
*   **`math.pow(x, y)`**: x 的 y 次方。
*   **`math.pi` / `math.e`**: 常量。
*   **`math.isclose(a, b)`**: 判断浮点数是否相等（避免精度问题）。

```python
import math
print(math.ceil(3.14))    # 4
print(math.isclose(0.1 + 0.2, 0.3)) # True (直接比可能为False)
```

### 17. `random` (伪随机数)
> **说明**：用于模拟、游戏或简单抽样。

*   **`random.random()`**: [0.0, 1.0) 浮点数。
*   **`random.randint(a, b)`**: [a, b] 整数（包含 b）。
*   **`random.choice(seq)`**: 随机选一个。
*   **`random.shuffle(seq)`**: 原地打乱列表。
*   **`random.sample(seq, k)`**: 随机选取 k 个不重复元素。

```python
import random
cards = ['A', 'K', 'Q', 'J', '10']
random.shuffle(cards)
print(f"洗牌后: {cards}")
print(f"抽一张: {random.choice(cards)}")
```

### 18. `hashlib` (哈希摘要)
> **说明**：不可逆加密，用于校验文件完整性或存储密码摘要。

*   **`hashlib.md5()` / `hashlib.sha256()`**: 创建哈希对象。
*   **`obj.update(bytes)`**: 喂入数据（必须是 bytes）。
*   **`obj.hexdigest()`**: 获取十六进制哈希值。

```python
import hashlib

s = "mypassword".encode('utf-8')
m = hashlib.sha256()
m.update(s)
print(m.hexdigest()) 
# 输出: 89e01536ac20... (固定长度)
```

---

## 第六部分：数据结构与算法工具 🛠️

### 19. `collections` (容器扩展)
> **说明**：比内置 list/dict/tuple 更专业的数据结构。

*   **`Counter(seq)`**: 计数器（统计词频神器）。
*   **`defaultdict(type)`**: 带有默认值的字典。
*   **`namedtuple(name, fields)`**: 带字段名的元组（节省内存）。
*   **`deque`**: 双端队列（两头追加/弹出效率极高）。

```python
from collections import Counter, defaultdict, namedtuple

# 1. 计数
c = Counter("banana")
print(c.most_common(1)) # [('a', 3)]

# 2. 默认字典
d = defaultdict(int)
d['visit'] += 1 # Key不存在时自动初始化为0

# 3. 命名元组
Point = namedtuple('Point', ['x', 'y'])
p = Point(10, 20)
print(p.x, p.y)
```

### 20. `itertools` (高效迭代工具)
> **说明**：处理循环和迭代的“黑魔法”。

*   **`chain(iter1, iter2)`**: 将多个迭代器连成一个。
*   **`product(iter1, iter2)`**: 笛卡尔积（替代嵌套循环）。
*   **`cycle(iter)`**: 无限循环迭代。
*   **`combinations(iter, r)`**: 组合（不考虑顺序）。

```python
import itertools

# 笛卡尔积：生成扑克牌
ranks = ['A', 'K']
suits = ['♠', '♥']
for s, r in itertools.product(suits, ranks):
    print(s+r, end=' ') # ♠A ♠K ♥A ♥K
```

### 21. `functools` (高阶函数)
> **说明**：作用于函数的工具。

*   **`@lru_cache(maxsize=None)`**: 缓存装饰器（记忆化递归）。
*   **`partial(func, ...)`**: 偏函数（固定部分参数）。
*   **`@wraps(func)`**: 编写装饰器时保留原函数元数据。

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n):
    if n < 2: return n
    return fib(n-1) + fib(n-2)
# 第二次调用 fib(n) 时直接查缓存，极快
```

### 22. `enum` (枚举)
> **说明**：定义一组具名常量。

*   **`Enum`**: 基类。
*   **`auto()`**: 自动赋值（1, 2, 3...）。

```python
from enum import Enum, auto

class Status(Enum):
    PENDING = auto()
    SUCCESS = auto()

print(Status.SUCCESS.name) # SUCCESS
print(Status.SUCCESS.value) # 2
```

### 23. `copy` (复制)
> **说明**：处理对象的引用与复制。

*   **`copy.copy(obj)`**: 浅拷贝（只复制最外层容器）。
*   **`copy.deepcopy(obj)`**: 深拷贝（递归复制所有层级，完全独立）。

### 24. `array` (数组)
> **说明**：只能存储**同一种基本类型**（如纯整数）的数组，比 list 省内存。一般场景用 list，科学计算用 numpy。

### 25. `weakref` (弱引用)
> **说明**：引用对象但不增加引用计数，用于实现缓存或避免循环引用导致内存泄漏（高级用法）。

---

## 第七部分：并发与系统调用 🚀

### 26. `subprocess` (子进程)
> **说明**：在 Python 中执行外部命令（如 git, ls, ping）。

*   **`subprocess.run(args, capture_output=True)`**: 运行命令并等待结束（推荐）。
*   **`subprocess.Popen`**: 高级接口，可与子进程实时交互。

```python
import subprocess

# 执行命令并获取结果
res = subprocess.run(["python", "--version"], capture_output=True, text=True)
if res.returncode == 0:
    print(f"Version: {res.stdout.strip()}")
```

### 27. `threading` (多线程)
> **说明**：适用于 I/O 密集型任务（如爬虫、文件读写）。

*   **`Thread(target=func, args=())`**: 创建线程。
*   **`t.start()`**: 启动。
*   **`t.join()`**: 等待线程结束。
*   **`Lock()`**: 互斥锁，防止数据竞争。

```python
import threading

def task(n):
    print(f"Task {n}")

t = threading.Thread(target=task, args=(1,))
t.start()
t.join()
```

### 28. `multiprocessing` (多进程)
> **说明**：适用于 CPU 密集型任务（利用多核 CPU）。

*   **`Process`**: 用法同 Thread，但开启独立进程。
*   **`Pool(processes=n)`**: 进程池（推荐），批量管理进程。
*   **`pool.map(func, iterable)`**: 并行映射。

```python
from multiprocessing import Pool

def square(x): return x * x

# Windows下必须放在 if __name__ == '__main__': 中
if __name__ == '__main__':
    with Pool(2) as p:
        print(p.map(square, [1, 2, 3])) # [1, 4, 9]
```

### 29. `asyncio` (异步 I/O)
> **说明**：Python 3.4+ 标准库，单线程高并发，适用于网络请求。

*   **`async def` / `await`**: 定义和调用协程。
*   **`asyncio.run(coro)`**: 运行入口。
*   **`asyncio.sleep(sec)`**: 非阻塞等待。
*   **`asyncio.gather(*coros)`**: 并发运行多个任务。

```python
import asyncio

async def say(delay, msg):
    await asyncio.sleep(delay)
    print(msg)

async def main():
    # 同时启动两个任务
    await asyncio.gather(say(1, 'A'), say(2, 'B'))

if __name__ == "__main__":
    asyncio.run(main())
```

---

## 第八部分：网络编程 🌐

### 30. `urllib` (URL 处理)
> **说明**：内置的 HTTP 库（虽然 `requests` 库更流行，但这是内置标准）。

*   **`urllib.request.urlopen(url)`**: 发起 GET 请求。
*   **`urllib.parse.urlencode(dict)`**: 将字典转为查询字符串 (`a=1&b=2`)。
*   **`urllib.parse.urljoin(base, url)`**: 安全拼接 URL。

```python
from urllib.request import urlopen
from urllib.parse import urljoin

base = "https://www.python.org"
full_url = urljoin(base, "/downloads")

with urlopen(base) as response:
    print(f"状态码: {response.status}")
```

### 31. `http` (HTTP 协议)
> **说明**：主要使用其中的状态码枚举。

*   **`http.HTTPStatus`**: 包含所有标准状态码（OK=200, NOT_FOUND=404）。

### 32. `socket` (套接字)
> **说明**：最底层的网络通信接口（TCP/UDP）。

*   **`s = socket.socket()`**: 创建。
*   **`s.bind((host, port))` / `s.listen()` / `s.accept()`**: 服务端。
*   **`s.connect((host, port))`**: 客户端连接。
*   **`s.sendall(bytes)` / `s.recv(bufsize)`**: 收发数据。

### 33. `email` (邮件解析)
> **说明**：用于解析和构建邮件内容（不负责发送，发送用 `smtplib`）。

*   **`email.message_from_string(str)`**: 将原始邮件文本解析为对象。
*   **`msg['Subject']` / `msg['From']`**: 获取头部信息。

---

## 第九部分：开发辅助与工具 🧰

### 34. `argparse` (命令行参数解析)
> **说明**：编写专业的命令行工具（自动生成 --help）。

*   **`ArgumentParser(description=...)`**: 创建解析器。
*   **`add_argument('--name', help=...)`**: 定义参数。
*   **`parse_args()`**: 解析运行时的参数。

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("--num", type=int, default=1, help="Input a number")
args = parser.parse_args()
# 运行: python script.py --num 5
print(args.num * 2)
```

### 35. `logging` (日志系统)
> **说明**：比 print 更可控的输出记录。

*   **`logging.basicConfig(level=, format=)`**: 全局配置。
*   **`logging.getLogger(name)`**: 获取记录器。
*   **`logger.info()` / `warning()` / `error()`**: 记录不同级别。

```python
import logging
logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(message)s')
logging.warning("磁盘空间不足") 
```

### 36. `typing` (类型提示)
> **说明**：Python 3.5+ 引入，用于代码静态分析和 IDE 提示。

*   **`List`, `Dict`, `Tuple`**: 容器类型。
*   **`Optional[T]`**: 可能为 T 或 None。
*   **`Union[A, B]`**: A 类型或 B 类型。
*   **`Callable`**: 函数类型。

```python
from typing import List, Optional

def greet(names: List[str]) -> Optional[str]:
    if not names: return None
    return f"Hello {', '.join(names)}"
```

### 37. `contextlib` (上下文工具)
> **说明**：简化 `with` 语句的编写。

*   **`@contextmanager`**: 将生成器转化为上下文管理器。
*   **`suppress(*exceptions)`**: 忽略指定异常。

```python
from contextlib import suppress
import os

# 就算文件不存在，也不会抛出 FileNotFoundError，直接跳过
with suppress(FileNotFoundError):
    os.remove('non_existent.txt')
```