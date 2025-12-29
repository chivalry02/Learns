# 实现计划

- [x] 1. 创建核心数据模型和配置
  - 创建 LogLevel 枚举类，定义日志级别（DEBUG、INFO、WARN、ERROR）
  - 创建 LogEntry 数据类，封装日志条目信息（时间戳、级别、线程名、标签、方法名、消息）
  - 实现 LogEntry.format() 方法，按照指定格式输出日志字符串
  - 创建 FileLoggerConfig 对象，定义所有配置常量（队列容量、批量大小、文件大小限制等）
  - _需求: 1.1, 2.1, 6.1, 6.2, 6.3, 6.4, 6.5_

- [x] 2. 实现 LogFileManager 文件管理器
  - 创建 LogFileManager 类，接收日志目录作为参数
  - 实现 getCurrentLogFile() 方法，获取或创建当前日志文件
  - 实现 createNewLogFile() 方法，根据日期和序号创建新日志文件
  - 实现文件命名逻辑（kcst_log_YYYYMMDD.log 和 kcst_log_YYYYMMDD_N.log）
  - 实现 shouldRotateFile() 方法，检查是否需要切换文件（日期变更或大小超限）
  - 实现 getAllLogFiles() 方法，获取所有日志文件并按日期排序
  - 实现 getTotalSize() 方法，计算所有日志文件的总大小
  - 实现 cleanupOldLogs() 方法，删除超过 15 天或总大小超过 1GB 的日志文件
  - _需求: 3.1, 3.2, 3.3, 3.4, 4.1, 4.2, 4.3, 5.1, 5.2, 5.4_

- [x] 3. 实现 FileLogger 核心控制器
- [x] 3.1 实现 FileLogger 单例和初始化
  - 创建 FileLogger 单例对象
  - 实现 init(context) 方法，初始化日志目录和归档目录
  - 创建日志目录和归档目录（如果不存在）
  - 初始化 LogFileManager 实例
  - 实现异常处理，初始化失败时禁用文件日志并记录到 Logcat
  - _需求: 9.1, 10.1, 10.5_

- [x] 3.2 实现日志队列和入队逻辑
  - 创建 LinkedBlockingQueue 作为日志队列，容量为 1000
  - 实现 log(level, tag, method, msg) 方法
  - 实现日志级别过滤逻辑（低于 MIN_FILE_LOG_LEVEL 的日志不入队）
  - 创建 LogEntry 对象并记录当前时间戳和线程名
  - 实现非阻塞入队逻辑（使用 offer 方法）
  - 队列满时记录警告到 Logcat 并丢弃日志
  - _需求: 1.2, 2.1, 2.2, 2.3, 7.2, 7.4_

- [x] 3.3 实现后台写入线程
  - 创建 LogWriterThread 内部类，继承 Thread
  - 实现线程主循环，使用 poll 方法从队列中取出日志（超时 1 秒）
  - 实现日志写入逻辑，使用 BufferedWriter 写入日志
  - 实现批量刷新逻辑（队列大小达到 100 或超过 1 秒）
  - 实现线程退出时刷新所有待写入日志
  - 实现异常捕获，避免线程崩溃
  - _需求: 1.1, 1.3, 1.4, 7.1, 7.3, 9.4_

- [x] 3.4 实现文件切换和写入重试
  - 实现 checkAndRotateFile() 方法，检查日期变更和文件大小
  - 实现 rotateFile() 方法，关闭当前文件并创建新文件
  - 实现 initWriter(file) 方法，创建 BufferedWriter（8KB 缓冲区）
  - 实现 closeWriter() 方法，安全关闭 BufferedWriter
  - 实现 writeWithRetry() 方法，最多重试 3 次
  - 实现磁盘空间检查逻辑（小于 10MB 时禁用文件日志）
  - 实现文件大小缓存，避免频繁调用 file.length()
  - 记录文件切换信息到 Logcat
  - _需求: 3.3, 4.1, 4.2, 4.3, 4.4, 9.2, 9.3_

- [x] 3.5 实现生命周期管理方法
  - 实现 enable() 和 disable() 方法，控制文件日志开关
  - 实现 shutdown() 方法，停止后台线程并关闭文件
  - 实现 flush() 方法，立即刷新所有待写入日志
  - 实现 isEnabled() 方法，查询文件日志状态
  - 实现 getCurrentLogFile() 方法，获取当前日志文件
  - 实现 getTotalLogSize() 方法，获取日志总大小
  - 实现 getLogFiles() 方法，获取所有日志文件列表
  - 实现 getLogDirectory() 方法，获取日志目录
  - 实现 clearAllLogs() 方法，删除所有日志文件
  - _需求: 1.5, 10.2, 10.3, 10.4_

- [x] 4. 实现定时清理任务
  - 创建 Handler 用于定时任务调度
  - 实现 startCleanupScheduler() 方法，启动定时清理任务（6 小时间隔）
  - 在 FileLogger.init() 中调用 startCleanupScheduler()
  - 在 FileLogger.init() 中执行初始清理（调用 cleanupOldLogs()）
  - 实现 stopCleanupScheduler() 方法，停止定时任务
  - 在 FileLogger.shutdown() 中调用 stopCleanupScheduler()
  - _需求: 5.1, 5.2, 5.3_

- [x] 5. 实现 LogArchiver 归档工具
  - 创建 LogArchiver 单例对象
  - 实现 archiveSingleFile(logFile, outputDir) 方法，打包单个日志文件为 ZIP
  - 实现 archiveMultipleFiles(logFiles, outputDir, zipFileName) 方法，批量打包日志文件
  - 实现 archiveByDateRange(logDir, startDate, endDate, outputDir) 方法，根据日期范围打包
  - 实现日期提取逻辑，从文件名中提取日期字符串
  - 使用 ZipOutputStream 和 BufferedOutputStream 优化写入性能
  - 使用协程（withContext(Dispatchers.IO)）在 IO 线程执行
  - 实现异常处理，返回 Result<File>
  - _需求: 8.1, 8.2, 8.3, 8.4, 8.5, 9.5_

- [x] 6. 集成到 LogUtil
  - 在 LogUtil.d() 方法中添加 FileLogger.log() 调用
  - 在 LogUtil.i() 方法中添加 FileLogger.log() 调用
  - 在 LogUtil.w() 方法中添加 FileLogger.log() 调用
  - 在 LogUtil.e() 方法中添加 FileLogger.log() 调用，包含异常堆栈信息
  - 在 LogUtil.printLongLog() 方法中添加 FileLogger.log() 调用
  - 确保 Logcat 输出和文件日志同时工作
  - _需求: 1.1, 2.1_

- [x] 7. 集成到 Application
  - 在 BaseApplication.onCreate() 中调用 FileLogger.init(this)
  - 注册 ActivityLifecycleCallbacks，在 onActivityPaused 时调用 FileLogger.flush()
  - 实现应用退出时调用 FileLogger.shutdown()（如果有退出逻辑）
  - _需求: 10.1, 10.3, 10.4_

- [x] 8. 添加 FileLogger 公共接口方法
  - 在 FileLogger 中添加 archiveSingleLog(logFile) 方法，调用 LogArchiver
  - 在 FileLogger 中添加 archiveLogsByDateRange(startDate, endDate) 方法，调用 LogArchiver
  - 确保归档文件存储在 logs/archives 目录
  - 返回归档文件的路径
  - _需求: 8.1, 8.2, 8.3, 8.4, 8.5_


- [x] 9. 实现 LogUploader 日志上传工具
- [x] 9.1 实现设备信息获取
  - 在 base/src/main/java/cn/kuaishang/kcst/base/log/ 目录创建 LogUploader.kt
  - 定义常量 UPLOAD_URL = "http://download.kuaishang.cn/cslogs/up.php"
  - 定义常量 FILE_PARAM_NAME = "pLog"
  - 实现 getDeviceInfoForFileName() 私有方法，返回 Pair<compId, imei>
  - 使用 SharedPrefUtil 获取设备序列号（键名需要根据实际项目确定）
  - 使用 SharedPrefUtil 获取公司 ID（键名需要根据实际项目确定）
  - 当设备序列号不存在时，使用 "unknown_imei" 作为默认值
  - 当公司 ID 不存在时，使用空字符串作为默认值
  - 处理获取信息时的异常，记录警告日志
  - _需求: 12.1, 12.2, 12.3, 12.4, 12.5_

- [x] 9.2 实现文件名日期提取
  - 实现 extractDateFromFileName(fileName) 私有方法
  - 使用正则表达式匹配 "kcst_log_YYYYMMDD.log" 或 "kcst_log_YYYYMMDD_N.log" 格式
  - 提取并返回日期字符串（YYYYMMDD）
  - 如果匹配失败，返回 null
  - _需求: 11.2_

- [x] 9.3 实现日志打包和上传
  - 实现 uploadLogsByDateRange(startDate, endDate) 方法
  - 使用 withContext(Dispatchers.IO) 在 IO 线程执行
  - 调用 getDeviceInfoForFileName() 获取设备信息
  - 生成 ZIP 文件名格式: "{compId}{imei}_YYYYMMDD_YYYYMMDD.zip"
  - 查找日期范围内的日志文件（使用 extractDateFromFileName）
  - 如果没有找到日志文件，返回 Result.failure
  - 创建 archives 目录（如果不存在）
  - 使用 ZipOutputStream 打包日志文件
  - 记录打包完成的日志（文件名、大小）
  - 使用 Fuel.upload() 上传文件到固定 URL
  - 添加表单参数 "pLog=true"
  - 使用 FileDataPart 添加文件，参数名为 "pLog"
  - 使用 awaitStringResponseResult() 等待响应
  - 处理 Result.Success 和 Result.Failure 两种情况
  - 记录上传成功或失败的日志
  - 在 finally 块中删除 ZIP 文件（无论成功或失败）
  - 记录删除文件的结果
  - _需求: 11.1, 11.2, 11.3, 11.4, 11.5, 11.6, 11.7, 11.8, 12.6_

- [x] 10. 集成日志上传到 FileLogger
  - 在 FileLogger 中添加 uploadLogs(startDate, endDate) 方法
  - 实现方法内部调用 LogUploader.uploadLogsByDateRange()
  - 在 FileLogger 中添加 uploadRecentLogs(days) 方法
  - 实现日期计算逻辑，计算最近 N 天的日期范围
  - 使用 SimpleDateFormat("yyyyMMdd", Locale.getDefault()) 格式化日期
  - 调用 uploadLogs() 方法上传日志
  - _需求: 11.1_

- [ ] 11. 在 AboutActivity 添加"日志上传"菜单项
  - 在 createMenuSection() 方法的"反馈"菜单项后添加分割线
  - 在分割线后添加"日志上传"菜单项（isLast = true）
  - 点击"日志上传"时打开日志上传对话框
  - _需求: 11.1_

- [ ] 12. 创建日志上传对话框 LogUploadDialog
- [ ] 12.1 创建对话框基础结构
  - 在 bu/src/main/java/cn/kuaishang/kcst/bu/ui/dialog/ 目录创建 LogUploadDialog.kt
  - 继承 AlertDialog 或使用 Dialog
  - 设置对话框标题为"日志上传"
  - 设置对话框宽度为屏幕宽度的 85%
  - 设置圆角背景
  - _需求: 11.1_

- [ ] 12.2 实现日期范围选择 UI
  - 添加"开始日期"选择器（DatePicker 或日期选择按钮）
  - 添加"结束日期"选择器（DatePicker 或日期选择按钮）
  - 添加快捷选项按钮组：当天、最近7天、最近15天、全部
  - 点击快捷选项时自动设置开始和结束日期
  - 使用 Splitties DSL 构建 UI
  - _需求: 11.1_

- [ ] 12.3 实现上传逻辑和进度显示
  - 添加"上传"按钮和"取消"按钮
  - 点击"上传"时验证日期范围（开始日期不能晚于结束日期）
  - 显示上传进度对话框（ProgressDialog 或自定义加载视图）
  - 使用协程调用 FileLogger.uploadLogs(startDate, endDate)
  - 处理上传成功：显示 Toast 提示"日志上传成功"
  - 处理上传失败：显示 Toast 提示错误信息
  - 上传完成后关闭对话框
  - _需求: 11.1, 11.7, 11.8_
