# 需求文档

## 简介

为 KCST 输入法应用添加高性能的文件日志系统，支持将日志持久化到本地文件，便于问题排查和诊断。该系统需要在不影响应用性能的前提下，提供可靠的日志记录、自动管理和导出功能。

## 术语表

- **LogUtil**: 应用的日志工具类，提供统一的日志记录接口
- **FileLogger**: 文件日志记录器，负责将日志写入文件
- **LogQueue**: 日志队列，用于缓存待写入的日志条目
- **LogEntry**: 日志条目，包含时间戳、级别、标签、消息等信息
- **LogFile**: 日志文件，按日期命名的单个日志文件
- **LogArchive**: 日志归档，将日志文件打包为 ZIP 格式

## 需求

### 需求 1: 高性能日志写入

**用户故事:** 作为开发者，我希望日志系统能够高性能地处理大量日志写入，以便在不影响应用性能的情况下记录详细的运行信息。

#### 验收标准

1. WHEN 应用调用日志记录方法时，THE FileLogger SHALL 在独立的后台线程中处理日志写入操作
2. THE FileLogger SHALL 使用内存队列缓存日志条目，避免阻塞主线程
3. THE FileLogger SHALL 使用 BufferedWriter 批量写入日志，减少 I/O 操作次数
4. WHEN 日志队列达到指定大小（如 100 条）或超过指定时间（如 1 秒）时，THE FileLogger SHALL 批量刷新日志到文件
5. THE FileLogger SHALL 在应用退出时自动刷新所有待写入的日志

### 需求 2: 可配置的日志级别控制

**用户故事:** 作为开发者，我希望能够控制哪些级别的日志写入文件，以便根据需要调整日志详细程度和文件大小。

#### 验收标准

1. THE FileLogger SHALL 使用常量配置最低日志级别（DEBUG、INFO、WARN、ERROR）
2. WHEN 日志级别低于配置的最低级别时，THE FileLogger SHALL 不将该日志写入文件
3. THE FileLogger SHALL 默认只记录 WARN 和 ERROR 级别的日志

### 需求 3: 按日期分割日志文件

**用户故事:** 作为开发者，我希望日志文件按日期自动分割，以便更容易地定位和查看特定日期的日志。

#### 验收标准

1. THE FileLogger SHALL 为每一天创建一个独立的日志文件
2. THE FileLogger SHALL 使用格式 "kcst_log_YYYYMMDD.log" 命名日志文件
3. WHEN 日期变更时，THE FileLogger SHALL 自动切换到新的日志文件
4. THE FileLogger SHALL 将所有日志文件存储在应用私有目录的 "logs" 子目录中

### 需求 4: 单文件大小限制

**用户故事:** 作为开发者，我希望单个日志文件不超过指定大小，以便避免文件过大导致的性能问题。

#### 验收标准

1. THE FileLogger SHALL 限制单个日志文件的最大大小为 200MB
2. WHEN 当前日志文件大小接近 200MB 时，THE FileLogger SHALL 创建新的日志文件，文件名格式为 "kcst_log_YYYYMMDD_N.log"（N 为序号）
3. THE FileLogger SHALL 在写入前检查文件大小，避免超出限制
4. THE FileLogger SHALL 在文件切换时记录切换信息

### 需求 5: 自动清理过期日志

**用户故事:** 作为开发者，我希望系统自动清理过期的日志文件，以便控制日志占用的存储空间。

#### 验收标准

1. THE FileLogger SHALL 在启动时检查并删除超过 15 天的日志文件
2. THE FileLogger SHALL 在启动时检查日志总大小，当超过 1GB 时删除最早的日志文件直到总大小低于 1GB
3. THE FileLogger SHALL 每隔 6 小时自动执行一次日志清理任务
4. THE FileLogger SHALL 在删除日志文件前记录删除操作到新的日志文件中

### 需求 6: 结构化日志格式

**用户故事:** 作为开发者，我希望日志文件具有清晰的格式和完整的信息，以便快速理解和分析日志内容。

#### 验收标准

1. THE FileLogger SHALL 为每条日志记录时间戳，格式为 "yyyy-MM-dd HH:mm:ss.SSS"
2. THE FileLogger SHALL 为每条日志记录日志级别（D/I/W/E）
3. THE FileLogger SHALL 为每条日志记录标签（TAG）和方法名（如果提供）
4. THE FileLogger SHALL 为每条日志记录线程名称
5. THE FileLogger SHALL 使用格式 "[时间] [级别] [线程] TAG.method() --> 消息" 输出日志

### 需求 7: 保证日志顺序一致性

**用户故事:** 作为开发者，我希望日志文件中的日志顺序与实际发生顺序一致，以便准确追踪问题发生的时间线。

#### 验收标准

1. THE FileLogger SHALL 使用单线程的写入队列处理所有日志写入操作
2. THE FileLogger SHALL 在日志条目入队时记录时间戳，确保时间准确性
3. THE FileLogger SHALL 按照日志入队的顺序写入文件
4. THE FileLogger SHALL 使用线程安全的队列实现，避免并发问题

### 需求 8: 日志文件打包导出

**用户故事:** 作为开发者，我希望能够将日志文件打包为 ZIP 格式，以便方便地分享和传输日志文件。

#### 验收标准

1. THE FileLogger SHALL 提供方法打包单个日志文件为 ZIP 格式
2. THE FileLogger SHALL 提供方法根据日期范围批量打包多个日志文件为 ZIP 格式
3. THE FileLogger SHALL 将打包后的 ZIP 文件存储在应用私有目录的 "logs/archives" 子目录中
4. THE FileLogger SHALL 使用格式 "kcst_logs_YYYYMMDD_YYYYMMDD.zip" 命名批量打包的文件
5. THE FileLogger SHALL 在打包完成后返回 ZIP 文件的路径

### 需求 9: 异常处理和容错

**用户故事:** 作为开发者，我希望日志系统在遇到错误时能够优雅地处理，以便不影响应用的正常运行。

#### 验收标准

1. WHEN 日志目录创建失败时，THE FileLogger SHALL 禁用文件日志功能并记录错误到 Logcat
2. WHEN 日志文件写入失败时，THE FileLogger SHALL 重试最多 3 次，失败后丢弃该日志条目
3. WHEN 磁盘空间不足时，THE FileLogger SHALL 停止写入并记录警告到 Logcat
4. THE FileLogger SHALL 捕获所有异常，避免崩溃影响应用
5. THE FileLogger SHALL 在遇到严重错误时自动禁用文件日志功能

### 需求 10: 初始化和生命周期管理

**用户故事:** 作为开发者，我希望日志系统能够正确初始化和清理资源，以便避免资源泄漏。

#### 验收标准

1. THE FileLogger SHALL 在应用启动时通过 Application.onCreate() 初始化
2. THE FileLogger SHALL 提供方法允许启用或禁用文件日志功能
3. THE FileLogger SHALL 在应用进入后台时刷新所有待写入的日志
4. THE FileLogger SHALL 在应用退出时关闭所有文件句柄和线程
5. THE FileLogger SHALL 使用单例模式，确保全局只有一个实例

### 需求 11: ZIP 日志文件上传

**用户故事:** 作为开发者，我希望能够将打包后的日志文件上传到服务器，以便进行远程问题诊断和分析。

#### 验收标准

1. THE FileLogger SHALL 提供方法上传指定日期范围的日志文件到服务器
2. THE FileLogger SHALL 在上传前自动打包日志文件为 ZIP 格式，文件名包含公司 ID 和设备序列号
3. THE FileLogger SHALL 使用 multipart/form-data 格式上传 ZIP 文件到固定 URL "http://download.kuaishang.cn/cslogs/up.php"
4. THE FileLogger SHALL 将 ZIP 文件作为 "pLog" 参数上传
5. THE FileLogger SHALL 在上传请求中包含 "pLog=true" 表单参数
6. THE FileLogger SHALL 在上传成功或失败后自动删除本地 ZIP 文件
7. THE FileLogger SHALL 在上传成功后记录服务器响应结果到日志
8. THE FileLogger SHALL 在上传失败时记录错误码和错误信息到日志

### 需求 12: 日志上传设备信息

**用户故事:** 作为开发者，我希望日志文件名包含设备和用户信息，以便在服务器端区分不同设备的日志。

#### 验收标准

1. THE FileLogger SHALL 从 SharedPreferences 获取设备序列号（IMEI）
2. THE FileLogger SHALL 从 SharedPreferences 获取公司 ID（compId）
3. THE FileLogger SHALL 使用格式 "{compId}-{imei}_YYYYMMDD_YYYYMMDD.zip" 命名上传的日志文件
4. WHEN 设备序列号不存在时，THE FileLogger SHALL 使用 "unknown_imei" 作为默认值
5. WHEN 公司 ID 不存在时，THE FileLogger SHALL 使用空字符串作为默认值
6. THE FileLogger SHALL 在打包日志前获取设备信息
