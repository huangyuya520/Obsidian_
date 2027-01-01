

## 配置项3：数据库日志记录
**“数据库日志记录”配置项（核心是 MySQL 的通用查询日志与慢查询日志）是绕过 `secure_file_priv` 限制实现文件写入的关键配置**

在常规认知中，将 `secure_file_priv` 设为 `NULL` 即可堵死数据库写文件通道，但该参数仅约束 `INTO OUTFILE`、`INTO DUMPFILE` 和 `LOAD_FILE()` 等导入导出函数，**并不限制数据库自身日志文件的输出路径**。一旦攻击者具备修改全局系统变量的权限，就可以将日志路径重定向到 Web 根目录，再通过执行包含恶意代码的查询语句，借由数据库写日志的机制落盘 Webshell。





### 一、核心风险配置项详解（以 MySQL 为主）

MySQL 存在多类日志，但在 GetShell 防护中，需要重点区分**运行时可动态修改**与**仅启动时只读**两类配置：

|**日志类型**|**核心配置项**|**运行时动态修改**|**受 secure_file_priv 限制**|**GetShell 风险等级**|
|---|---|---|---|---|
|**通用查询日志**|`general_log` / `general_log_file`|支持（`SET GLOBAL`）|**否**|**高（最常见）**|
|**慢查询日志**|`slow_query_log` / `slow_query_log_file`|支持（`SET GLOBAL`）|**否**|**高（更隐蔽）**|
|**日志输出目标**|`log_output`|支持（`SET GLOBAL`）|**否**|**中（决定是否落盘）**|
|**错误日志 / 二进制日志**|`log_error` / `log_bin_basename`|不支持（只读变量）|否|低（无法直接通过 SQL 改路径）|





#### 1. 通用查询日志（General Query Log）

- **`general_log`**：开关项，默认 `OFF`。开启（`ON`）后，MySQL 会将客户端发来的**每一条** SQL 语句（无论是否执行成功、是否耗时）完整记录下来。
    
- **`general_log_file`**：路径项，指定日志写入的绝对路径。
    
- **`log_output`**：决定日志输出去向，默认为 `FILE`（写入磁盘文件），也可设为 `TABLE`（写入 `mysql.general_log` 表）或 `NONE`。如果原本为 `TABLE`，攻击者只需同时将其改为 `FILE` 即可重新落盘。
    
- **滥用机制（原理复盘）**：攻击者通过 `SET GLOBAL` 将 `general_log_file` 指向 Web 目录下的脚本文件并开启日志，随后发送一条含脚本标签的普通查询语句（日志会将单引号内的载荷原样记录进目标文件），完成后再关闭日志并恢复路径以隐藏痕迹：

例：
```
-- 1. 查看当前日志配置状态
SHOW VARIABLES LIKE '%general%';

-- 2. 修改日志落盘路径并开启记录（需高权限且支持多语句或直连）
SET GLOBAL general_log_file = '/var/www/html/audit_test.php';
SET GLOBAL general_log = 'ON';

-- 3. 触发日志写入（SQL 语句本身会被原样记入上述文件）
SELECT '<?php /* payload placeholder */ ?>';

-- 4. 恢复配置，避免日志文件持续膨胀引发业务异常或告警
SET GLOBAL general_log = 'OFF';
```




#### 2. 慢查询日志（Slow Query Log）

- **`slow_query_log`**：开关项，默认 `OFF`，仅记录执行时间超过阈值的 SQL 语句。
    
- **`slow_query_log_file`**：路径项，同样支持运行时动态修改且不受 `secure_file_priv` 约束。
    
- **`long_query_time`**：时间阈值（单位秒，默认 10 秒）。
    
- **防御盲区特点**：在高并发生产库中，开启 `general_log` 会在几秒内写入海量杂乱 SQL，极易触发磁盘告警或导致目标文件过大、解析报错；而利用 `slow_query_log` 时，攻击者只需在查询中配合 `SLEEP()` 超过阈值（或降低当前会话的 `long_query_time`），即可**只把目标载荷精准写入文件**，体积极小且容易绕过只监控 `general_log` 的安全规则。

例：
```
-- 慢查询日志触发逻辑示意
SET GLOBAL slow_query_log_file = '/var/www/html/slow_test.php';
SET GLOBAL slow_query_log = 'ON';
SELECT '<?php /* payload placeholder */ ?>', SLEEP(11);
SET GLOBAL slow_query_log = 'OFF';
```




























例：

![](20270101_131658.jpg)









































































































